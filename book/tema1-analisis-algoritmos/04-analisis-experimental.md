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

# Análisis experimental

## Por qué y cuándo

Todo el tema hasta ahora ha sido análisis **teórico**: dado el código de
un algoritmo, deducimos matemáticamente que $t(n)\in\Theta(f(n))$ para
alguna función $f$. El análisis experimental es el complemento
necesario de ese estudio teórico: consiste en estudiar el comportamiento
de un algoritmo a partir de **mediciones empíricas**, obtenidas
ejecutándolo realmente sobre entradas de tamaño creciente, con el
objetivo de observar cómo crece su tiempo en la práctica.

¿Por qué merece la pena hacerlo, si ya tenemos el análisis teórico? Por
varias razones. Primero, cuando dos algoritmos tienen el mismo orden
exacto $\Theta(f(n))$, el análisis teórico no permite distinguir cuál es
más rápido en la práctica —las constantes ocultas por la notación $\Theta$
sí importan cuando se trata de elegir una implementación concreta—, y ahí
la medición experimental es la única herramienta disponible. Segundo, es
habitual usar el análisis experimental para **validar** un resultado
teórico: si hemos demostrado que un algoritmo es $\Theta(n\log n)$, es
tranquilizador comprobar que las mediciones reales encajan con esa
predicción. Y tercero, hay situaciones en las que el análisis teórico es
sencillamente muy complejo, o directamente desconocido (algoritmos
heurísticos, código con comportamiento difícil de modelar), y el análisis
experimental es la única vía práctica para hacerse una idea de su
eficiencia.

## De la teoría a un modelo ajustable

Cuando probamos $t(n)\in\Theta(f(n))$, lo que estamos afirmando,
informalmente, es que

$$t(n) = a\,f(n) + h(n),$$

donde $h(n)$ es un término de menor orden que $f(n)$: para $n$
suficientemente grande, el crecimiento de $t(n)$ está dominado por el
término $a\,f(n)$, y la contribución de $h(n)$ se vuelve cada vez más
irrelevante en términos relativos. Como aproximación razonable para
tamaños de entrada grandes, podemos sustituir $h(n)$ por una constante
$b$:

$$t(n) \approx a\,f(n) + b.$$

El problema es que, en la práctica, no conocemos ni $a$ ni $b$: solo
disponemos de mediciones concretas $(n_i, t(n_i))$, obtenidas ejecutando
de verdad el algoritmo. Encontrar los valores de $a$ y $b$ que mejor
expliquen esas mediciones es, precisamente, el problema de la
**regresión**.

## Metodología de regresión

El procedimiento que seguiremos consta de cuatro pasos.

En primer lugar, medimos $(n_i, t(n_i))$ para una serie de tamaños $n_i$
suficientemente grandes, elegidos con **espaciado multiplicativo**:
$n_i = n_0 \cdot c^i$, con $c>1$ constante (por ejemplo, $n_0=1000$,
$c=2$, dando $n=1000, 2000, 4000, 8000,\dots$). En segundo lugar,
entrenamos un modelo de regresión sobre los puntos
$(f(n_i), t(n_i))$ —o varios modelos, uno por cada función $f(n)$
candidata que queramos comparar— ajustando una recta $t\approx a\,f(n)+b$
por mínimos cuadrados. En tercer lugar, calculamos el **coeficiente de
determinación** $R^2$ de cada ajuste, que debe acercarse a 1 cuanto mejor
sea la hipótesis $f(n)$:

$$
R^2 = 1 - \frac{\displaystyle\sum_{i=1}^{k}\bigl(t(n_i) - (a\,f(n_i)+b)\bigr)^2}{\displaystyle\sum_{i=1}^{k}\bigl(t(n_i) - \overline{t}\bigr)^2},
\qquad \overline{t} = \frac{1}{k}\sum_{i=1}^{k} t(n_i).
$$

El numerador de la fracción mide cuánto error queda sin explicar tras el
ajuste (la suma de residuos al cuadrado); el denominador mide la
variabilidad total de los datos respecto a su media. Cuando el ajuste es
perfecto, el numerador es 0 y $R^2=1$; cuando el modelo no explica nada
mejor que la media constante, $R^2\to0$. Por último, comparamos
visualmente las gráficas $(n_i, t(n_i))$ frente a $(n_i, a f(n_i)+b)$ para
cada candidata, lo que suele hacer evidente a simple vista cuál de las
hipótesis describe mejor el crecimiento observado.

## Ejemplo: ¿es mergesort $\Theta(n\log n)$ en la práctica?

En el capítulo anterior demostramos, mediante el teorema maestro y el
teorema de eliminación de la condición, que mergesort es
$t(n)\in\Theta(n\log n)$. Vamos a comprobarlo
experimentalmente siguiendo exactamente el procedimiento anterior:
mediremos el tiempo real que tarda una implementación en C++ de mergesort
para tamaños crecientes, y compararemos dos hipótesis: $f(n)=n\log_2 n$
(la que predice la teoría) frente a $f(n)=n^2$ (una hipótesis
deliberadamente incorrecta, para que el contraste sea visible).

El primer paso es escribir el código fuente de un programa en C++ que
ordene un array aleatorio de tamaño `n` (recibido como argumento de línea
de comandos) y mida su propio tiempo de ejecución con
`chrono::high_resolution_clock`, imprimiendo el resultado en
milisegundos. Escribimos ese código como una cadena de texto desde
Python y lo guardamos en un fichero temporal:

```{code-cell}
import textwrap
from pathlib import Path

cpp_source = textwrap.dedent(r"""
    #include <iostream>
    #include <vector>
    #include <random>
    #include <chrono>
    using namespace std;

    void merge(vector<int>& a, int left, int mid, int right) {
        vector<int> tmp;
        tmp.reserve(right - left + 1);
        int i = left, j = mid + 1;
        while (i <= mid && j <= right) {
            if (a[i] <= a[j]) tmp.push_back(a[i++]);
            else tmp.push_back(a[j++]);
        }
        while (i <= mid) tmp.push_back(a[i++]);
        while (j <= right) tmp.push_back(a[j++]);
        for (int k = left; k <= right; ++k) a[k] = tmp[k - left];
    }

    void mergesort(vector<int>& a, int left, int right) {
        if (left >= right) return;
        int mid = left + (right - left) / 2;
        mergesort(a, left, mid);
        mergesort(a, mid + 1, right);
        merge(a, left, mid, right);
    }

    int main(int argc, char** argv) {
        int n = atoi(argv[1]);
        unsigned seed = argc > 2 ? static_cast<unsigned>(atoi(argv[2])) : 42u;
        mt19937 gen(seed);
        uniform_int_distribution<int> dist(0, 1000000000);

        vector<int> a(n);
        for (auto& x : a) x = dist(gen);

        auto start = chrono::high_resolution_clock::now();
        mergesort(a, 0, n - 1);
        auto end = chrono::high_resolution_clock::now();

        double ms = chrono::duration<double, milli>(end - start).count();
        cout << ms << endl;
        return 0;
    }
""")

scratch_dir = Path("/tmp/mergesort_bench")
scratch_dir.mkdir(exist_ok=True)
src_path = scratch_dir / "mergesort_bench.cpp"
exe_path = scratch_dir / "mergesort_bench"
src_path.write_text(cpp_source)
print(f"Fuente escrita en {src_path}")
```

El segundo paso es compilar ese fuente con optimizaciones (`-O2`), tal y
como se compilaría cualquier programa en producción:

```{code-cell}
import subprocess

result = subprocess.run(
    ["g++", "-O2", "-std=c++20", "-o", str(exe_path), str(src_path)],
    capture_output=True, text=True,
)
if result.returncode != 0:
    print(result.stderr)
    raise RuntimeError("Fallo al compilar el benchmark de mergesort")
print("Compilado correctamente.")
```

El tercer paso es ejecutar el binario para una serie de tamaños con
espaciado multiplicativo ($n_i = 2000\cdot 2^i$), repitiendo cada medición
varias veces y quedándonos con la **mediana** para reducir el efecto del
ruido (procesos en segundo plano, variabilidad del sistema operativo,
etc., como se comenta más abajo):

```{code-cell}
import statistics

ns = [2000 * 2**i for i in range(8)]
tiempos = []

for n in ns:
    mediciones = []
    for rep in range(5):
        out = subprocess.run(
            [str(exe_path), str(n), str(rep)],
            capture_output=True, text=True,
        )
        mediciones.append(float(out.stdout.strip()))
    mediana = statistics.median(mediciones)
    tiempos.append(mediana)
    print(f"n={n:>7}  mediciones(ms)={['%.3f' % t for t in mediciones]}  mediana={mediana:.3f} ms")
```

Con las mediciones ya en mano, el cuarto paso es ajustar los dos modelos
candidatos con `numpy.polyfit` (que resuelve exactamente el ajuste por
mínimos cuadrados de una recta) y calcular su $R^2$ con la fórmula que
vimos antes:

```{code-cell}
import numpy as np

ns_arr = np.array(ns, dtype=float)
t_arr = np.array(tiempos, dtype=float)

f_nlogn = ns_arr * np.log2(ns_arr)
f_n2 = ns_arr ** 2

def ajustar(f, t):
    a, b = np.polyfit(f, t, 1)
    pred = a * f + b
    ss_res = np.sum((t - pred) ** 2)
    ss_tot = np.sum((t - np.mean(t)) ** 2)
    r2 = 1 - ss_res / ss_tot
    return a, b, r2

a1, b1, r2_nlogn = ajustar(f_nlogn, t_arr)
a2, b2, r2_n2 = ajustar(f_n2, t_arr)

print(f"Modelo t(n) ≈ a·n·log2(n) + b:  a={a1:.6g}  b={b1:.6g}  R^2={r2_nlogn:.6f}")
print(f"Modelo t(n) ≈ a·n^2 + b:        a={a2:.6g}  b={b2:.6g}  R^2={r2_n2:.6f}")
```

Los números confirman la predicción teórica: el ajuste con
$f(n)=n\log_2 n$ obtiene un $R^2$ muchísimo más cercano a 1 que el ajuste
con $f(n)=n^2$, es decir, explica mucho mejor la variabilidad de los
datos medidos. Por último, representamos gráficamente los puntos medidos
junto con ambas curvas ajustadas, para hacer ese contraste visible:

```{code-cell}
import matplotlib.pyplot as plt

n_fino = np.linspace(ns_arr.min(), ns_arr.max(), 400)
curva_nlogn = a1 * n_fino * np.log2(n_fino) + b1
curva_n2 = a2 * n_fino**2 + b2

fig, ax = plt.subplots(figsize=(7.5, 5))

ax.scatter(ns_arr, t_arr, color="black", zorder=5, label="mediciones (mediana de 5 repeticiones)")
ax.plot(n_fino, curva_nlogn, color="#4c72b0", linewidth=2,
        label=rf"ajuste $a\,n\log_2 n + b$ ($R^2={r2_nlogn:.4f}$)")
ax.plot(n_fino, curva_n2, color="#c44e52", linewidth=2, linestyle="--",
        label=rf"ajuste $a\,n^2 + b$ ($R^2={r2_n2:.4f}$)")

ax.set_xlabel("tamaño de entrada $n$")
ax.set_ylabel("tiempo (ms)")
ax.set_title("Mergesort real: tiempo medido vs. modelos ajustados")
ax.legend(loc="upper left", frameon=False)
ax.spines["top"].set_visible(False)
ax.spines["right"].set_visible(False)

fig.tight_layout()
plt.show()
```

La curva $a\,n\log_2 n + b$ pasa prácticamente sobre los puntos medidos en
todo el rango de tamaños, mientras que la curva $a\,n^2+b$, aunque
también consigue un $R^2$ razonablemente alto en este rango concreto de
$n$ (dos hipótesis polinómicas suelen parecerse bastante cuando el rango
de $n_i$ no abarca varios órdenes de magnitud adicionales), se ajusta
visiblemente peor. Si extendiéramos el experimento a tamaños de entrada
mucho mayores, la diferencia entre ambos modelos se haría todavía más
marcada, ya que $n^2$ acabaría creciendo muchísimo más rápido que la
curva real. En cualquier caso, con los datos ya medidos aquí,
el $R^2$ del modelo $n\log_2 n$ es sistemáticamente mayor que el de
$n^2$, tal y como predice el análisis teórico del capítulo anterior:
mergesort es efectivamente $\Theta(n\log n)$, no solo sobre el papel sino
también en una implementación real.

## El caso mejor, peor y promedio, revisitados

El experimento anterior mide, para cada $n$, el tiempo sobre una entrada
generada aleatoriamente: lo que en el fondo estamos aproximando es el
tiempo **promedio** $t_p(n)$, no el caso mejor ni el caso peor. Conviene
recordar, como vimos en el primer capítulo del tema, que estas tres
funciones están siempre relacionadas por

$$t_m(n) \leq t_p(n) \leq t_M(n),$$

una relación puramente teórica (no depende de ninguna medición) que se
representa esquemáticamente así:

```{figure} figures/promedio.png
:width: 60%
:alt: Relación entre el tiempo en el caso mejor, promedio y peor
Relación esquemática entre $t_m(n)$, $t_p(n)$ y $t_M(n)$: el tiempo
promedio siempre queda comprendido entre el caso mejor y el caso peor,
pero no tiene por qué situarse en su punto medio. A diferencia de la
gráfica de mergesort de más arriba, esta es una relación teórica general,
no una medición.
```

## Consideraciones prácticas

Para terminar, conviene tener presentes varias precauciones a la hora de
hacer (o de interpretar) un análisis experimental como el anterior.

En un ordenador real, las mediciones están sujetas a **ruido**: efectos de
caché, interferencias del sistema operativo, otros procesos ejecutándose
en segundo plano, etc. Para mitigarlo, como hemos hecho arriba, conviene
repetir varias veces la medición para cada $n_i$ y quedarse con la
mediana (más robusta frente a valores atípicos que la media aritmética).

También es preferible usar **espaciado multiplicativo** ($n_i=n_0c^i$) en
lugar de aditivo ($n_i = n_0+c\cdot i$): el primero cubre varios órdenes
de magnitud con relativamente pocos puntos, y mantiene una razón
$n_{i+1}/n_i=c$ constante entre medición y medición, mientras que con
espaciado aditivo esa razón tiende a 1 a medida que $n_i$ crece,
concentrando los puntos en una región poco informativa del rango.

Es importante recordar, además, que el tiempo medido depende de la
**implementación concreta** utilizada —del lenguaje, del compilador, de
las estructuras de datos elegidas— y no solo del algoritmo en abstracto:
dos implementaciones distintas del mismo algoritmo, con el mismo orden
teórico, pueden dar tiempos medidos bastante distintos.

Por último, y quizá lo más importante: el análisis experimental **no
demuestra** cotas asintóticas — ninguna cantidad finita de mediciones
puede probar una afirmación sobre el comportamiento cuando $n\to\infty$.
Lo que sí permite es **descartar** hipótesis claramente incorrectas (si
$R^2$ es bajo, la $f(n)$ propuesta probablemente no es la correcta) y
**validar**, con razonable confianza, demostraciones teóricas obtenidas
por otras vías —como hemos hecho aquí con mergesort—, además de ser
imprescindible cuando la demostración teórica no está disponible o es
demasiado compleja.
