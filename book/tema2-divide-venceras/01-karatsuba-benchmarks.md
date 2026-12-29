---
jupytext:
  text_representation:
    extension: .md
    format_name: myst
kernelspec:
  name: python3
  display_name: Python 3
  language: python
---

# Karatsuba en la práctica: midiendo el caso base

En el capítulo anterior dejamos dos preguntas abiertas que la teoría, por
sí sola, no puede responder: ¿a partir de qué tamaño $n$ empieza
Karatsuba a ganarle de verdad al algoritmo iterativo, si bajamos la
recursión hasta $n_0=1$? Y, si en vez de bajar hasta $n_0=1$ usamos un
caso base iterativo a partir de un umbral $n_0$, ¿qué valor de $n_0$
conviene elegir? Ambas preguntas son, por su propia naturaleza,
empíricas: dependen de constantes ocultas en la notación $\Theta$ que
solo se manifiestan midiendo tiempos reales de ejecución. En este
capítulo vamos a diseñar y ejecutar esos dos experimentos, con datos
medidos en el momento en que se compila este libro, no con cifras
pegadas de antemano.

## Metodología

En lugar de reimplementar los algoritmos en Python (lo cual introduciría
un intérprete de por medio y falsearía por completo las comparaciones de
tiempo), vamos a hacer lo mismo que haría cualquier persona que quisiera
medir el rendimiento real de un programa en C++: escribir el código
fuente en C++, compilarlo con las opciones de optimización habituales
y cronometrar su ejecución con `std::chrono`. Python actúa aquí
únicamente como **orquestador**: genera el código fuente, invoca al
compilador, ejecuta el binario resultante con distintos parámetros por
línea de órdenes, recoge el tiempo que el propio programa en C++ imprime
por la salida estándar, y finalmente dibuja los resultados.

Para que las mediciones sean baratas de repetir en un rango amplio de
tamaños, representamos los enteros largos con dígitos en **base
$10^4$** en lugar de base $10$: cada posición del vector guarda un
número entre $0$ y $9999$ (cuatro cifras decimales), lo que reduce en un
factor $4$ la longitud de los vectores necesarios para representar un
número de un cierto número de cifras decimales, sin cambiar en nada la
estructura algorítmica. Llamaremos $n$ a la longitud de estos vectores
(el número de "dígitos" en base $10^4$).

La implementación de Karatsuba que usamos aquí es la misma recurrencia
de tres multiplicaciones del capítulo anterior, pero reescrita para
operar sobre *punteros* en lugar de copiar subvectores en cada llamada:
$A_0$ y $A_1$ son simplemente offsets dentro del array original de $A$,
no copias nuevas. Esto elimina un sobrecoste de reserva de memoria que,
aunque no cambia el orden asintótico, sí es lo bastante grande como para
desplazar de forma importante el punto de cruce con el algoritmo
iterativo; nos interesa medir el comportamiento del *algoritmo*, no el
coste incidental de una implementación deliberadamente ingenua como la
del capítulo anterior (que se escribió así por claridad, no por
eficiencia).

```{code-cell}
import os
import shutil
import subprocess
import sys
import tempfile
import time

import matplotlib.pyplot as plt
import numpy as np
```

## El programa en C++

El siguiente texto es el código fuente completo del programa que vamos a
compilar. Admite dos modos por línea de órdenes: `iter n` mide el
algoritmo iterativo sobre dos enteros aleatorios de $n$ dígitos (base
$10^4$); `kara n n0` mide Karatsuba con umbral de caso base $n_0$ sobre
la misma pareja de enteros (rellenados con ceros hasta la siguiente
potencia de $2$, como exige la recurrencia). Ambos modos imprimen por
`cout` únicamente el tiempo transcurrido, en segundos.

```{code-cell}
CPP_SOURCE = r"""
#include <bits/stdc++.h>
using namespace std;
using Clock = chrono::steady_clock;

typedef vector<int> Big;
const long long BASE = 10000; // cada "digito" representa 4 cifras decimales

Big randomBig(int n, mt19937_64& rng) {
    uniform_int_distribution<long long> dist(0, BASE - 1);
    Big A(n);
    for (int i = 0; i < n; i++) A[i] = (int)dist(rng);
    if (A[n - 1] == 0) A[n - 1] = 1;
    return A;
}

void trim(Big& A) { while (A.size() > 1 && A.back() == 0) A.pop_back(); }
Big pad(Big A, size_t n) { A.resize(n, 0); return A; }

Big add(const int* A, int nA, const int* B, int nB) {
    size_t n = max(nA, nB);
    Big C(n + 1, 0);
    for (int i = 0; i < nA; i++) C[i] += A[i];
    for (int i = 0; i < nB; i++) C[i] += B[i];
    long long carry = 0;
    for (size_t i = 0; i < C.size(); i++) {
        long long t = C[i] + carry;
        C[i] = (int)(t % BASE);
        carry = t / BASE;
    }
    trim(C);
    return C;
}

Big sub(const int* A, const int* B, int n) {
    Big C(n, 0);
    long long borrow = 0;
    for (int i = 0; i < n; i++) {
        long long x = (long long)A[i] - borrow - B[i];
        if (x < 0) { x += BASE; borrow = 1; } else borrow = 0;
        C[i] = (int)x;
    }
    return C;
}

int compareSpan(const int* A, const int* B, int n) {
    for (int i = n - 1; i >= 0; i--)
        if (A[i] != B[i]) return A[i] > B[i] ? 1 : -1;
    return 0;
}

Big shiftBase(const Big& A, int k) {
    Big C(k, 0);
    C.insert(C.end(), A.begin(), A.end());
    return C;
}

Big multiplicar_iterativo(const int* A, int n, const int* B, int m) {
    Big C(n + m, 0);
    for (int i = 0; i < n; i++) {
        long long carry = 0;
        for (int j = 0; j < m; j++) {
            long long total = C[i + j] + (long long)A[i] * B[j] + carry;
            C[i + j] = (int)(total % BASE);
            carry = total / BASE;
        }
        int k = i + m;
        while (carry) {
            long long total = C[k] + carry;
            C[k] = (int)(total % BASE);
            carry = total / BASE;
            k++;
        }
    }
    trim(C);
    return C;
}

// Karatsuba con caso base ajustable (n0). Trabaja sobre punteros (spans)
// para no copiar A0/A1/B0/B1 en cada nivel: solo las diferencias con
// signo (A1-A0), (B0-B1) necesitan un vector nuevo.
Big karatsuba(const int* A, const int* B, int n, int n0) {
    if (n <= n0) return multiplicar_iterativo(A, n, B, n);
    int mid = n / 2;
    const int* A0 = A;       const int* A1 = A + mid;
    const int* B0 = B;       const int* B1 = B + mid;

    Big m1 = karatsuba(A1, B1, n - mid, n0);
    Big m3 = karatsuba(A0, B0, mid, n0);

    int signoA = compareSpan(A1, A0, mid);
    Big diffA = (signoA >= 0) ? sub(A1, A0, mid) : sub(A0, A1, mid);
    int signoB = compareSpan(B0, B1, mid);
    Big diffB = (signoB >= 0) ? sub(B0, B1, mid) : sub(B1, B0, mid);

    Big m2 = karatsuba(diffA.data(), diffB.data(), mid, n0);
    bool m2Neg = (signoA * signoB) < 0;

    Big midSum = add(m1.data(), m1.size(), m3.data(), m3.size());
    if (m2Neg) {
        size_t L = max(midSum.size(), m2.size());
        Big a = pad(midSum, L), b = pad(m2, L);
        midSum = sub(a.data(), b.data(), L);
    } else {
        midSum = add(midSum.data(), midSum.size(), m2.data(), m2.size());
    }

    Big result = m3;
    Big shiftedMid = shiftBase(midSum, mid);
    result = add(result.data(), result.size(), shiftedMid.data(), shiftedMid.size());
    Big shifted1 = shiftBase(m1, 2 * mid);
    result = add(result.data(), result.size(), shifted1.data(), shifted1.size());
    return result;
}

int main(int argc, char** argv) {
    string mode = argv[1];
    int n = atoi(argv[2]);
    mt19937_64 rng(42);
    Big A = randomBig(n, rng), B = randomBig(n, rng);

    if (mode == "iter") {
        auto t0 = Clock::now();
        Big C = multiplicar_iterativo(A.data(), n, B.data(), n);
        auto t1 = Clock::now();
        cout << chrono::duration<double>(t1 - t0).count() << endl;
    } else if (mode == "kara") {
        int n0 = atoi(argv[3]);
        size_t p2 = 1;
        while (p2 < (size_t)n) p2 *= 2;
        Big Ap = pad(A, p2), Bp = pad(B, p2);
        auto t0 = Clock::now();
        Big C = karatsuba(Ap.data(), Bp.data(), (int)p2, n0);
        auto t1 = Clock::now();
        cout << chrono::duration<double>(t1 - t0).count() << endl;
    }
    return 0;
}
"""
```

Compilamos ese código con `g++ -O2` (el mismo nivel de optimización que
usaría cualquier compilación en modo *release*), en un directorio
temporal que limpiaremos al final:

```{code-cell}
tmpdir = tempfile.mkdtemp(prefix="karatsuba_bench_")
src_path = os.path.join(tmpdir, "bench.cpp")
exe_path = os.path.join(tmpdir, "bench")

with open(src_path, "w") as f:
    f.write(CPP_SOURCE)

t0 = time.time()
proc = subprocess.run(
    ["g++", "-O2", "-std=c++20", "-o", exe_path, src_path],
    capture_output=True, text=True,
)
assert proc.returncode == 0, proc.stderr
print(f"Compilado en {time.time() - t0:.2f} s")


def medir(modo, n, n0=None):
    """Ejecuta el binario compilado y devuelve el tiempo (en segundos)
    que él mismo ha medido internamente con std::chrono."""
    args = [exe_path, modo, str(n)]
    if n0 is not None:
        args.append(str(n0))
    out = subprocess.run(args, capture_output=True, text=True, check=True)
    return float(out.stdout.strip())
```

## Experimento 1: Karatsuba ($n_0=1$) contra el algoritmo iterativo

El primer experimento reproduce la comparación que motivó toda la
discusión del caso base: hacemos crecer $n$ por potencias de $2$, desde
números pequeños hasta números de más de $65000$ dígitos en base
$10^4$ (más de $250\,000$ cifras decimales), y medimos el tiempo de cada
algoritmo. En Karatsuba fijamos $n_0=1$, es decir, la recursión baja
hasta multiplicar dígitos sueltos, sin ningún atajo iterativo.

```{code-cell}
ns = [256, 512, 1024, 2048, 4096, 8192, 16384, 32768, 65536]

t_iter = [medir("iter", n) for n in ns]
t_kara = [medir("kara", n, 1) for n in ns]

print(f"{'n':>8}  {'iterativo (s)':>15}  {'karatsuba n0=1 (s)':>20}")
for n, ti, tk in zip(ns, t_iter, t_kara):
    quien = "karatsuba" if tk < ti else "iterativo"
    print(f"{n:>8}  {ti:>15.5f}  {tk:>20.5f}   ({quien} gana)")
```

Dibujamos ambas curvas en escala log-log, que es la forma natural de
comparar dos leyes potenciales: en esta escala, $\Theta(n^2)$ y
$\Theta(n^{\log_2 3})$ son rectas, con pendiente $2$ y
$\log_2 3\approx 1{,}585$ respectivamente, y el punto de cruce entre las
dos curvas medidas es precisamente el $n$ a partir del cual Karatsuba
compensa su desventaja de constante:

```{code-cell}
ns_arr = np.array(ns, dtype=float)
t_iter_arr = np.array(t_iter)
t_kara_arr = np.array(t_kara)

# estimamos el punto de cruce por interpolación lineal en escala log-log
# del cociente t_kara / t_iter (buscamos donde el cociente vale 1)
log_ns = np.log2(ns_arr)
ratio = t_kara_arr / t_iter_arr
cruce_n = None
for i in range(len(ns) - 1):
    if ratio[i] >= 1 and ratio[i + 1] < 1:
        frac = (ratio[i] - 1) / (ratio[i] - ratio[i + 1])
        cruce_log_n = log_ns[i] + frac * (log_ns[i + 1] - log_ns[i])
        cruce_n = 2 ** cruce_log_n
        break

fig, ax = plt.subplots(figsize=(7, 5))

color_iter = "#2a78d6"
color_kara = "#e34948"

ax.loglog(ns_arr, t_iter_arr, marker="o", markersize=6, linewidth=1.8,
          color=color_iter, label="Iterativo, $\\Theta(n^2)$")
ax.loglog(ns_arr, t_kara_arr, marker="o", markersize=6, linewidth=1.8,
          color=color_kara, label="Karatsuba $n_0=1$, $\\Theta(n^{\\log_2 3})$")

if cruce_n is not None:
    ax.axvline(cruce_n, color="#898781", linewidth=1.2, linestyle="--")
    ax.annotate(f"cruce  $n \\approx {cruce_n:,.0f}$",
                xy=(cruce_n, ax.get_ylim()[0]),
                xytext=(6, 8), textcoords="offset points",
                fontsize=9, color="#52514e")

ax.set_xlabel("$n$ (dígitos en base $10^4$)")
ax.set_ylabel("tiempo (s)")
ax.set_title("Karatsuba ($n_0=1$) frente al algoritmo iterativo")
ax.grid(True, which="both", color="#e1e0d9", linewidth=0.6)
ax.spines["top"].set_visible(False)
ax.spines["right"].set_visible(False)
ax.spines["left"].set_color("#c3c2b7")
ax.spines["bottom"].set_color("#c3c2b7")
ax.legend(frameon=False, loc="upper left")
fig.tight_layout()
plt.show()

if cruce_n is not None:
    print(f"Punto de cruce estimado: n ≈ {cruce_n:,.0f}")
else:
    print(f"Sin punto de cruce en el rango medido (hasta n = {ns[-1]:,})")
```

Los números confirman exactamente lo que anticipaba el análisis
teórico del capítulo anterior: para $n$ pequeño el algoritmo iterativo
gana con holgura (Karatsuba con $n_0=1$ paga en cada nivel de recursión
un sobrecoste de reservas de memoria y llamadas a función que el bucle
doble, sencillísimo y muy amigable con la caché, no tiene). Solo cuando
$n$ crece lo suficiente —en nuestras mediciones, decenas de miles de
dígitos en base $10^4$— el exponente asintóticamente mejor de Karatsuba
($\log_2 3 \approx 1{,}585$ frente a $2$) termina por compensar esa
desventaja de constante. Este es precisamente el fenómeno que hace que,
en la práctica, nadie implemente Karatsuba con $n_0=1$: conviene cortar
la recursión antes y resolver los subproblemas pequeños con el algoritmo
iterativo. La pregunta de *dónde* cortarla es el segundo experimento.

## Experimento 2: barrido del umbral $n_0$

Fijamos ahora un tamaño $n$ grande (pero moderado, para que el barrido
completo sea barato) y medimos el tiempo de Karatsuba con caso base
híbrido —iterativo para subproblemas de tamaño $\le n_0$, recursivo por
encima— para distintos valores de $n_0$:

```{code-cell}
n_fijo = 16384
n0s = [1, 2, 4, 8, 16, 32, 64, 128, 256, 512, 1024, 2048, 4096]

t_n0 = [medir("kara", n_fijo, n0) for n0 in n0s]

print(f"{'n0':>6}  {'tiempo (s)':>12}")
for n0, t in zip(n0s, t_n0):
    print(f"{n0:>6}  {t:>12.5f}")
```

```{code-cell}
n0s_arr = np.array(n0s, dtype=float)
t_n0_arr = np.array(t_n0)
i_mejor = int(np.argmin(t_n0_arr))
n0_optimo = n0s[i_mejor]

fig, ax = plt.subplots(figsize=(7, 5))
color_n0 = "#4a3aa7"

ax.semilogx(n0s_arr, t_n0_arr, marker="o", markersize=6, linewidth=1.8,
            color=color_n0, base=2)
ax.scatter([n0_optimo], [t_n0_arr[i_mejor]], s=70, facecolor="none",
           edgecolor="#0b0b0b", linewidth=1.4, zorder=5)
ax.annotate(f"mínimo en $n_0={n0_optimo}$",
            xy=(n0_optimo, t_n0_arr[i_mejor]),
            xytext=(10, 10), textcoords="offset points", fontsize=9,
            color="#52514e")

ax.set_xlabel("$n_0$ (umbral de caso base)")
ax.set_ylabel("tiempo (s)")
ax.set_title(f"Barrido de $n_0$ con $n={n_fijo}$ fijo")
ax.grid(True, which="both", color="#e1e0d9", linewidth=0.6)
ax.spines["top"].set_visible(False)
ax.spines["right"].set_visible(False)
ax.spines["left"].set_color("#c3c2b7")
ax.spines["bottom"].set_color("#c3c2b7")
fig.tight_layout()
plt.show()

print(f"n0 óptimo (empírico) en este barrido: {n0_optimo}")
```

La curva tiene justo la forma de "valle" que predecía la fórmula
$\alpha \approx d\,n_0^{0{,}415} + 2c/n_0^{0{,}585}$ del capítulo
anterior: para $n_0$ pequeño domina el segundo sumando (demasiados
niveles de recursión de Karatsuba, cada uno pagando el sobrecoste de
constante $2c$); para $n_0$ grande domina el primero (subproblemas
demasiado grandes resueltos con el algoritmo iterativo, de orden
cuadrático). En medio hay una región de valores de $n_0$ —de nuevo,
decenas— donde ambos efectos están equilibrados y el tiempo total es
mínimo. Es exactamente ese equilibrio el que, en una biblioteca real de
aritmética de precisión arbitraria, se determina en tiempo de
compilación (o incluso en tiempo de ejecución, adaptándose al
hardware) mediante mediciones como las de este capítulo.

```{code-cell}
shutil.rmtree(tmpdir)
```

```{admonition} Qué nos llevamos de este capítulo
:class: important
- El orden asintótico de Karatsuba, $\Theta(n^{\log_2 3})$, es una
  propiedad matemática que no depende de la implementación. Pero *cuándo*
  esa ventaja asintótica se traduce en un programa más rápido depende
  por completo de las constantes ocultas, y esas constantes solo se
  conocen midiendo.
- Elegir bien el caso base ($n_0$) puede suponer, para un tamaño de
  entrada fijo, la diferencia entre ser la opción más lenta o la más
  rápida disponible.
- Este patrón —algoritmo asintóticamente mejor con un caso base afinado
  empíricamente— reaparece en el resto de la asignatura, y es la razón
  de que la práctica de la programación competitiva y del diseño de
  bibliotecas numéricas dedique tanto esfuerzo a "constant factors" que
  la teoría de la complejidad, por diseño, ignora.
```
