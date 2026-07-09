---
jupytext:
  text_representation:
    extension: .md
    format_name: myst
kernelspec:
  name: xcpp20
  display_name: C++20
  language: cpp
---

# El subarray de suma máxima

Cerramos el tema con un cuarto problema, distinto en espíritu de los
tres anteriores: no se trata de multiplicar ni de ordenar, sino de
encontrar una subestructura óptima dentro de un array.

```{admonition} Problema del subarray de suma máxima
:class: note
Dado un array $A$ de enteros (que pueden ser negativos), encontrar el
subarray contiguo cuya suma de elementos sea máxima.
```

Un ejemplo ayuda a fijar ideas. Con

$$
A = [-2,\ 1,\ -3,\ 4,\ -1,\ 2,\ 1,\ -5,\ 4],
$$

el subarray de suma máxima es $[4, -1, 2, 1]$ (posiciones $3$ a $6$),
con suma $6$: cualquier otro subarray contiguo, se compruebe a mano o
por fuerza bruta, suma menos que eso. Nótese que el problema no es
trivial precisamente porque hay números negativos: si todos los
elementos fueran positivos, la respuesta sería siempre el array
completo, y no habría nada que decidir.

## Fuerza bruta

La solución más directa consiste en probar **todos** los subarrays
posibles: para cada posible inicio $i$, ir extendiendo el final $j$ y
acumulando la suma, actualizando el mejor resultado visto hasta el
momento.

```{code-cell}
#include <iostream>
#include <vector>
#include <climits>
using namespace std;

struct Resultado { int suma; int inicio; int fin; };

Resultado maxSubArrayFuerzaBruta(const vector<int>& A) {
    int n = A.size();
    int mejorSuma = INT_MIN;
    int mejorInicio = 0;
    int mejorFin = 0;
    for (int i = 0; i < n; i++) {
        int suma = 0;
        for (int j = i; j < n; j++) {
            suma += A[j];
            if (suma > mejorSuma) {
                mejorSuma = suma;
                mejorInicio = i;
                mejorFin = j;
            }
        }
    }
    return {mejorSuma, mejorInicio, mejorFin};
}

int main_demo1() {
    vector<int> A = {-2, 1, -3, 4, -1, 2, 1, -5, 4};
    Resultado R = maxSubArrayFuerzaBruta(A);
    cout << "Suma maxima = " << R.suma
         << ", subarray = A[" << R.inicio << ".." << R.fin << "] = [";
    for (int i = R.inicio; i <= R.fin; i++) cout << A[i] << (i < R.fin ? ", " : "");
    cout << "]\n";
    return 0;
}

main_demo1();
```

El bucle exterior recorre los $n$ posibles inicios, y para cada uno el
bucle interior recorre hasta $n$ posibles finales: en total,
$\Theta(n^2)$. El reto, como en los capítulos anteriores, es mejorar
este orden con Divide y Vencerás.

## La idea de Divide y Vencerás

Dividimos el array $A[p..q]$ por la mitad, en la posición $m =
\lfloor (p+q)/2 \rfloor$. La observación clave es que el subarray de
suma máxima de $A[p..q]$ tiene que estar en exactamente una de estas
tres situaciones:

1. **Completamente en la mitad izquierda**, $A[p..m]$.
2. **Completamente en la mitad derecha**, $A[m+1..q]$.
3. **Cruzando la frontera**, es decir, empieza en la mitad izquierda y
   termina en la mitad derecha (pasa forzosamente por las posiciones $m$
   y $m+1$).

Las dos primeras opciones se resuelven recursivamente, aplicando el
mismo algoritmo sobre cada mitad. La tercera opción —el subarray que
cruza la frontera— no es un subproblema del mismo tamaño, sino que hay
que calcularla explícitamente: es la parte de "combinar" del esquema
DyV. Vamos a ver primero el análisis de tiempo, y después el código.

Si llamamos $t(n)$ al tiempo del algoritmo sobre un array de tamaño $n$,
las dos llamadas recursivas cuestan $2t(n/2)$, y calcular la mejor
solución que cruza la frontera —como veremos enseguida— cuesta
$\Theta(n)$. Por tanto:

$$
t(n) = 2\,t(n/2) + \Theta(n).
$$

Aplicando el teorema maestro con $a=2$, $b=2$, $c=1$:

$$
t(n) \in \Theta(n \log n).
$$

Ya hemos mejorado el $\Theta(n^2)$ de la fuerza bruta. Veamos ahora cómo
se calcula, en tiempo lineal, la mejor solución que cruza la frontera.

## Combinar: la mejor solución que cruza la frontera

Cualquier subarray que cruce la frontera entre $A[p..m]$ y $A[m+1..q]$
se puede describir como la unión de dos trozos: un sufijo de $A[p..m]$
(que termina justo en $m$) y un prefijo de $A[m+1..q]$ (que empieza
justo en $m+1$). Para maximizar la suma total, basta con maximizar cada
trozo **por separado**: el mejor sufijo que termina en $m$, por un
lado, y el mejor prefijo que empieza en $m+1$, por otro, y sumar ambos
resultados. Esto se puede calcular con dos barridos lineales, uno hacia
cada lado a partir de la frontera:

```{code-cell}
Resultado maxFrontera(vector<int>& A, int p, int m, int q) {
    // mejor suma hacia la izquierda (sufijo de A[p..m] que termina en m)
    int suma = 0; int sumaIzquierda = INT_MIN; int indiceIzq = m;
    for (int i = m; i >= p; i--) {
        suma += A[i];
        if (suma > sumaIzquierda) {
            sumaIzquierda = suma;
            indiceIzq = i;
        }
    }
    // mejor suma hacia la derecha (prefijo de A[m+1..q] que empieza en m+1)
    suma = 0; int sumaDerecha = INT_MIN; int indiceDer = m + 1;
    for (int i = m + 1; i <= q; i++) {
        suma += A[i];
        if (suma > sumaDerecha) {
            sumaDerecha = suma;
            indiceDer = i;
        }
    }
    return {sumaIzquierda + sumaDerecha, indiceIzq, indiceDer};
}

int main_demo2() {
    vector<int> A = {-2, 1, -3, 4, -1, 2, 1, -5, 4};
    // frontera entre A[0..3] y A[4..8]
    Resultado R = maxFrontera(A, 0, 3, 8);
    cout << "Mejor solucion cruzando la frontera (m=3): suma=" << R.suma
         << ", A[" << R.inicio << ".." << R.fin << "]\n";
    return 0;
}

main_demo2();
```

Cada uno de los dos barridos recorre, como mucho, $m - p + 1$ o
$q - m$ posiciones respectivamente, y $ (m-p+1) + (q-m) \le n$, así que
`maxFrontera` cuesta $\Theta(n)$, tal como habíamos anticipado en el
análisis de tiempo.

## El algoritmo completo

Juntando las tres fases —dividir por la mitad, resolver cada mitad
recursivamente, y combinar comparando las tres opciones (izquierda,
derecha, frontera)— obtenemos `maxSubArray`:

```{code-cell}
Resultado maxSubArray(vector<int>& A, int p, int q) {
    if (p == q) return {A[p], p, q};          // caso base
    int m = (p + q) / 2;                       // dividir
    // subproblemas, resueltos recursivamente
    Resultado Rizq   = maxSubArray(A, p, m);
    Resultado Rder   = maxSubArray(A, m + 1, q);
    // combinar: examinar la frontera y elegir la mejor opcion
    Resultado Rfront = maxFrontera(A, p, m, q);
    if (Rizq.suma >= Rder.suma && Rizq.suma >= Rfront.suma)
        return Rizq;
    else if (Rder.suma >= Rizq.suma && Rder.suma >= Rfront.suma)
        return Rder;
    else
        return Rfront;
}

int main_demo3() {
    vector<int> A = {-2, 1, -3, 4, -1, 2, 1, -5, 4};

    Resultado fb = [&A]() {
        int n = A.size(), mejorSuma = INT_MIN, mejorInicio = 0, mejorFin = 0;
        for (int i = 0; i < n; i++) {
            int suma = 0;
            for (int j = i; j < n; j++) {
                suma += A[j];
                if (suma > mejorSuma) { mejorSuma = suma; mejorInicio = i; mejorFin = j; }
            }
        }
        return Resultado{mejorSuma, mejorInicio, mejorFin};
    }();

    Resultado dyv = maxSubArray(A, 0, (int)A.size() - 1);

    cout << "Fuerza bruta: suma=" << fb.suma  << " A[" << fb.inicio  << ".." << fb.fin  << "]\n";
    cout << "DyV:          suma=" << dyv.suma << " A[" << dyv.inicio << ".." << dyv.fin << "]\n";
    cout << "Subarray de suma maxima: [";
    for (int i = dyv.inicio; i <= dyv.fin; i++) cout << A[i] << (i < dyv.fin ? ", " : "");
    cout << "]\n";
    return 0;
}

main_demo3();
```

Como confirma la salida, `maxSubArray` encuentra exactamente la misma
solución que la fuerza bruta —suma $6$, subarray $[4,-1,2,1]$— pero en
$\Theta(n\log n)$ en lugar de $\Theta(n^2)$.

```{admonition} Y con programación dinámica...
:class: note
Este problema admite todavía una solución mejor: con *programación
dinámica* (tema 4) se puede resolver en $\Theta(n)$, con un único
recorrido del array. No vamos a desarrollar esa solución aquí —la
veremos con detalle cuando lleguemos a ese
[tema 4](../tema4-programacion-dinamica/index.md)—, pero conviene tenerla
en mente: es un buen ejemplo de que Divide y Vencerás, aunque potente,
no siempre da la última palabra sobre la complejidad de un problema.
```
