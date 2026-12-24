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

# Tiempo de ejecución

## Concepto de eficiencia

Un algoritmo es, ante todo, un conjunto de operaciones que resuelven un
problema. Ejecutar esas operaciones requiere recursos: tiempo de CPU,
memoria, accesos a disco, ancho de banda de red si el algoritmo está
distribuido, etc. Llamamos **eficiencia** de un algoritmo a la cantidad de
recursos que consume para resolver un problema, expresada en función del
**tamaño de la entrada**. En esta asignatura nos centraremos casi
exclusivamente en el tiempo de ejecución, que denotaremos $t$, dejando en
un segundo plano otros recursos como la memoria principal.

## El modelo RAM

Un ordenador real es un sistema enormemente complejo: tiene varios núcleos,
cachés en distintos niveles, predicción de saltos, *pipelines* de
instrucciones... Si quisiéramos analizar el tiempo de un algoritmo
teniendo en cuenta todos esos detalles, el análisis sería inviable y,
peor aún, dependería del procesador concreto sobre el que se ejecutara.
Necesitamos, por tanto, un modelo simplificado que capture lo esencial del
coste computacional sin atarnos a los detalles de una máquina concreta. En
esta asignatura usaremos el **modelo RAM con un único procesador**.

```{admonition} Modelo RAM con un único procesador
:class: note
En este modelo:

1. Las instrucciones se ejecutan una detrás de otra, sin concurrencia.
2. Cada instrucción simple tiene un coste constante.
3. En un array, el acceso aleatorio (leer o escribir `A[i]` para cualquier
   `i`) se considera una instrucción simple y tarda un tiempo constante,
   independiente de `i` y del tamaño del array.
```

El modelo RAM es una simplificación deliberada: ignora cachés, ignora que
sumar dos enteros de 64 bits no cuesta exactamente lo mismo que comparar
dos punteros, ignora la posibilidad de ejecutar instrucciones en paralelo.
A cambio, nos da un marco en el que "contar instrucciones" tiene sentido
matemático preciso, y en el que el resultado del análisis no depende del
ordenador donde se ejecute el programa.

### Ejemplo: producto de matrices

Veamos el modelo en acción con el producto de dos matrices cuadradas de
tamaño $n\times n$:

```{code-cell}
#include <iostream>
#include <vector>
using namespace std;

int main_demo1() {
    int n = 3;
    vector<vector<int>> A = {{1, 2, 3}, {4, 5, 6}, {7, 8, 9}};
    vector<vector<int>> B = {{9, 8, 7}, {6, 5, 4}, {3, 2, 1}};
    vector<vector<int>> C(n, vector<int>(n, 0));

    for (int i = 0; i < n; ++i) {
        for (int k = 0; k < n; ++k) {
            for (int j = 0; j < n; ++j) {
                C[i][j] += A[i][k] * B[k][j];
            }
        }
    }

    cout << "C = A * B =" << endl;
    for (int i = 0; i < n; ++i) {
        for (int j = 0; j < n; ++j) {
            cout << C[i][j] << " ";
        }
        cout << endl;
    }
    return 0;
}

main_demo1();
```

Para analizar el tiempo de este código en el modelo RAM nos centramos en
el triple bucle, líneas 11 a 14 de la celda. Llamamos $c_k$ al coste
constante de la línea $k$ y contamos **exactamente** cuántas veces se
ejecuta cada una en función de $n$. (El resto de la celda solo prepara un
ejemplo e imprime el resultado; no forma parte del algoritmo.)

La clave está en las cabeceras de los bucles. La comprobación `i < n` se
evalúa con `i` valiendo $0, 1, \dots, n-1$ (y entonces se entra en el
cuerpo) y una vez más con `i` valiendo $n$, que es la comprobación que
falla y hace salir del bucle. Es decir:

```{admonition} Regla: la cabecera de un bucle se evalúa una vez más que su cuerpo
:class: tip
Si un bucle hace $m$ iteraciones y termina de forma normal (porque su
condición se hace falsa), su cabecera se evalúa $m+1$ veces: una por cada
iteración más la comprobación final que provoca la salida.
```

Aplicando la regla nivel a nivel: la cabecera del bucle de la línea 11
se evalúa $n+1$ veces; el bucle de la línea 12 se ejecuta entero $n$ veces
(una por cada `i`), y cada vez su cabecera se evalúa $n+1$ veces; el de la
línea 13 se ejecuta entero $n^2$ veces, y así sucesivamente:

| Línea | Coste | Veces |
|:-----:|:-----:|:-----:|
| 11 | $c_{11}$ | $n+1$ |
| 12 | $c_{12}$ | $n(n+1)$ |
| 13 | $c_{13}$ | $n^2(n+1)$ |
| 14 | $c_{14}$ | $n^3$ |

Sumando coste $\times$ número de veces,

$$t(n) = c_{11}(n+1) + c_{12}\,n(n+1) + c_{13}\,n^2(n+1) + c_{14}\,n^3,$$

y agrupando por potencias de $n$,

$$t(n) = (c_{13}+c_{14})\,n^3 + (c_{12}+c_{13})\,n^2 + (c_{11}+c_{12})\,n + c_{11}.$$

El tiempo es, por tanto, un polinomio de la forma $t(n)=an^3+bn^2+cn+d$,
y el término que domina cuando $n$ crece es el de $n^3$. Fíjate en que la
comprobación final de cada bucle solo añade términos de grado menor: si
la hubiéramos olvidado y hubiéramos contado $n$, $n^2$ y $n^3$ veces,
habríamos llegado al mismo término dominante. Aun así, conviene contar
bien desde el principio, porque es la única forma de obtener la
expresión exacta del tiempo.

Este ejemplo ilustra dos ideas importantes. La primera es que el tiempo
depende del **tamaño de entrada**, y que ese tamaño depende del problema
concreto que se estudie: aquí es el lado $n$ de las matrices, pero en el
problema de ordenar un array sería el número de elementos, en un
algoritmo sobre árboles (como los vistos en AED1) el número de nodos, y en
un algoritmo sobre grafos el número de vértices $|V|$ o de aristas $|E|$.
La segunda es que las constantes $c_i$ son precisamente las que absorben
todo lo que el modelo RAM no quiere modelar explícitamente: la velocidad
del procesador, el compilador usado, el lenguaje de programación... Todos
esos **factores externos al algoritmo** quedan encapsulados en constantes,
y lo que de verdad nos interesa —cómo crece $t$ con $n$— queda expresado
en la parte no constante de la fórmula.

## Caso mejor y caso peor

En el ejemplo del producto de matrices el número de instrucciones
ejecutadas dependía únicamente de $n$: daba igual qué números contuvieran
las matrices, el número de sumas y productos era siempre el mismo. Pero
esto no es así en general. Consideremos el siguiente algoritmo de
**búsqueda con centinela**, que busca un valor `x` en un array `A` de
tamaño $n$ colocando una copia de `x` al final del array (el "centinela")
para no tener que comprobar en cada iteración si nos hemos salido de los
límites del array:

```{code-cell}
#include <iostream>
#include <vector>
using namespace std;

int busquedaCentinela(vector<int>& A, int x) {
    int n = A.size() - 1;   // la última posición se reserva para el centinela
    A[n] = x;                // colocar el centinela
    int i = 0;
    while (A[i] != x) {
        i = i + 1;
    }
    return i;
}

int main_demo2() {
    // Caso mejor: x está en la posición 0
    vector<int> A1 = {42, 5, 8, 1, 9, 0};
    cout << "Caso mejor, posicion encontrada: " << busquedaCentinela(A1, 42) << endl;

    // Caso peor: x no está en el array (se encuentra solo en el centinela)
    vector<int> A2 = {5, 8, 1, 9, 3, 0};
    cout << "Caso peor, posicion encontrada (centinela): " << busquedaCentinela(A2, 100) << endl;
    return 0;
}

main_demo2();
```

¿Cuánto tiempo consume este algoritmo? La respuesta es: depende. Depende,
como antes, del tamaño de entrada $n$, pero también depende de los
**datos de entrada concretos**: de qué haya en `A` y de qué valor sea
`x`. Para un mismo $n$, hay entradas que hacen que el algoritmo termine
casi inmediatamente y entradas que lo obligan a recorrer todo el array.
Esto nos lleva a definir, para cada tamaño de entrada $n$, dos funciones
que acotan el tiempo entre los dos extremos posibles:

- $t_m(n)$: el tiempo en el **caso mejor**, es decir, el tiempo que tarda
  el algoritmo con la entrada de tamaño $n$ que menos tiempo requiere.
- $t_M(n)$: el tiempo en el **caso peor**, el tiempo que tarda el
  algoritmo con la entrada de tamaño $n$ que más tiempo requiere.

En la búsqueda con centinela, el caso mejor ocurre cuando `x` está en la
posición 0 de `A`: el cuerpo del bucle `while` no llega a ejecutarse ni
una sola vez. Llamando $c_k$ al coste de la línea $k$ de la celda
(la función ocupa las líneas 5 a 13), en el caso mejor:

| Línea | Coste | Veces |
|:-----:|:-----:|:-----:|
| 6 | $c_6$ | $1$ |
| 7 | $c_7$ | $1$ |
| 8 | $c_8$ | $1$ |
| 9 | $c_9$ | $1$ |
| 10 | $c_{10}$ | $0$ |
| 12 | $c_{12}$ | $1$ |

de modo que $t_m(n) = c_6 + c_7 + c_8 + c_9 + c_{12} = a$, una constante que
no depende de $n$: el caso mejor tarda lo mismo sea cual sea el tamaño
del array.

El caso peor ocurre cuando `x` no está en `A` (y por tanto solo se
encuentra en el centinela que acabamos de colocar en la posición $n$):
el cuerpo del bucle se ejecuta $n$ veces, una por cada posición
recorrida antes de llegar al centinela, y la condición, una vez más:

| Línea | Coste | Veces |
|:-----:|:-----:|:-----:|
| 6 | $c_6$ | $1$ |
| 7 | $c_7$ | $1$ |
| 8 | $c_8$ | $1$ |
| 9 | $c_9$ | $n+1$ |
| 10 | $c_{10}$ | $n$ |
| 12 | $c_{12}$ | $1$ |

de modo que

$$t_M(n) = c_6 + c_7 + c_8 + c_9(n+1) + c_{10}\,n + c_{12} = (c_9+c_{10})\,n + (c_6+c_7+c_8+c_9+c_{12}) = bn + a',$$

que ahora sí crece linealmente con $n$.

```{admonition} OJO: no confundir "caso mejor" con "$n$ pequeño"
:class: warning
El caso mejor y el caso peor **no** son "cuando $n$ es pequeño" y "cuando
$n$ es grande". Son, para un $n$ **fijo**, los extremos que se obtienen al
variar los *datos* de entrada. $t_m(n)$ y $t_M(n)$ son ambas funciones de
$n$; de hecho, en el ejemplo anterior, para cualquier $n$ (grande o
pequeño) existen entradas que dan el caso mejor y entradas que dan el
caso peor.
```

Gráficamente, el caso mejor de la búsqueda con centinela es una recta
horizontal (constante, $t_m(n)=a$) y el caso peor es una recta creciente
($t_M(n) = a+bn$); el tiempo real de cualquier ejecución concreta cae en
algún punto entre ambas rectas. Reproducimos esta gráfica de forma
completamente análoga a la de las diapositivas originales en el cuaderno
siguiente,
[Tiempo de ejecución: gráfica](01-tiempo-ejecucion-grafica.md).

## Caso promedio

Entre el caso mejor y el caso peor hay un tercer valor de interés: el
**tiempo promedio**, que se obtiene promediando el tiempo sobre todas las
entradas posibles de tamaño $n$, ponderadas por su probabilidad.

```{admonition} Definición: tiempo promedio
:class: note
El tiempo promedio $t_p(n)$ es el tiempo esperado asumiendo que los datos
de entrada siguen una cierta distribución de probabilidad. Formalmente,

$$
t_p(n) = \mathbb{E}_{I\sim D_n}[t(I)] = \sum_{I \in \mathcal{I}_n} t(I)\, P_{D_n}(I),
$$

donde $D_n$ es una distribución de probabilidad sobre el conjunto
$\mathcal{I}_n$ de todas las entradas de tamaño $n$. Normalmente se asume
que todas las entradas de tamaño $n$ son equiprobables.
```

Es importante no confundir el tiempo promedio con la media aritmética
entre $t_m(n)$ y $t_M(n)$: son conceptos distintos, y en general
$t_p(n) \neq \frac{t_m(n)+t_M(n)}{2}$. Lo que sí se cumple siempre, por
definición, es que el tiempo promedio queda comprendido entre los dos
extremos:

$$t_m(n) \leq t_p(n) \leq t_M(n).$$

(Retomaremos esta relación de forma gráfica en el capítulo de
[análisis experimental](04-analisis-experimental.md), donde veremos un
esquema de cómo se sitúan $t_m(n)$, $t_p(n)$ y $t_M(n)$ unas respecto a
otras.)

Calculemos, como ilustración, el caso promedio de la búsqueda con
centinela. Supongamos que tenemos $n$ elementos distintos
$a_0,\dots,a_{n-1}$ repartidos en el array de manera que cada permutación
es igualmente probable, y que buscamos un elemento $x$ que está realmente
en el array con probabilidad $p$.

Si $x$ está en el array, cada una de las $n$ posiciones es igualmente
probable como posición de $x$:

$$P(x \text{ en la posición } 0) = P(x \text{ en la posición } 1) = \dots = P(x \text{ en la posición } n-1) = \frac{1}{n}.$$

La posición esperada de $x$ es entonces

$$
\sum_{i=0}^{n-1} P(x \text{ en la posición } i)\cdot i
= \sum_{i=0}^{n-1} \frac{1}{n}\cdot i
= \frac{1}{n}\sum_{i=0}^{n-1} i
= \frac{1}{n}\cdot \frac{(n-1)n}{2}
= \frac{n-1}{2},
$$

es decir, la mitad del array. Si $x$ está en el array, el tiempo promedio
condicionado a ese suceso es entonces

$$t_{p,\, x \text{ en array}}(n) = c_6 + c_7 + c_8 + c_9\left(\frac{n-1}{2}+1\right) + c_{10}\left(\frac{n-1}{2}\right) + c_{12},$$

simplemente sustituyendo, en las tablas de conteo que ya obtuvimos antes,
la posición donde se detiene el bucle por su valor esperado
$\frac{n-1}{2}$: si `x` está en la posición $i$, el cuerpo del `while` se
ejecuta $i$ veces y su condición $i+1$. Si $x$ no está en el array, ya sabemos que el
comportamiento es exactamente el del caso peor. Combinando ambos casos
según la probabilidad $p$ de que $x$ esté realmente en el array,

$$t_p(n) = p\cdot t_{p,\,x\text{ en array}}(n) + (1-p)\cdot t_M(n).$$

Como se aprecia, calcular el tiempo promedio con precisión exige conocer
(o suponer) una distribución de probabilidad sobre las entradas, y el
cálculo se complica rápidamente incluso en algoritmos sencillos como este.
Por esa razón, en esta asignatura nos centraremos sobre todo en el caso
mejor y el caso peor (salvo alguna excepción puntual): el caso promedio es
en general mucho más difícil de calcular, y además suele tener un
comportamiento asintótico *parecido* al del caso peor, por lo que su
aportación adicional es limitada frente al esfuerzo de calcularlo con
precisión.

## Cómo contar instrucciones

Antes de pasar a ejemplos completos, conviene fijar un procedimiento
sistemático. Dado un algoritmo, los pasos recomendados son:

1. Entender qué hace el algoritmo (y, en la medida de lo posible, qué
   problema resuelve).
2. Identificar el tamaño de entrada (el tamaño del array, el número de
   nodos de un árbol, etc.).
3. Identificar si existe distinción entre caso mejor y caso peor, y bajo
   qué condiciones sobre los datos se da cada uno.
4. Contar instrucciones, línea a línea, hasta llegar a una expresión
   completa (aunque sea larga y poco elegante) en función de $n$.
5. Agrupar constantes y simplificar esa expresión.

Para el paso 4, el modelo RAM nos dice que cada instrucción o línea con
tiempo de ejecución constante aporta una constante al total (una
constante distinta para cada línea). En estos apuntes las celdas de
código tienen las líneas numeradas, y llamamos $c_k$ al coste de la
línea $k$. La forma más ordenada de hacerlo es
construir, como en el producto de matrices, una **tabla con tres
columnas**: la línea, su coste y el número de veces que se ejecuta. El
tiempo es la suma, fila a fila, de coste $\times$ veces. Al rellenar la
columna "Veces" conviene tener presentes unas pocas reglas:

- **Cabeceras de bucle.** Si un bucle hace $m$ iteraciones y termina de
  forma normal, su condición se evalúa $m+1$ veces.
- **Salida anticipada.** Si se sale del bucle mediante un `return` (o un
  `break`), no hay comprobación final: la condición se evalúa tantas
  veces como iteraciones se han empezado.
- **Bucles anidados.** Si el número de iteraciones del bucle interno
  depende del índice del externo, el número de veces es un sumatorio. Por
  ejemplo, si para cada $i$ el bucle interno hace $i$ iteraciones, su
  cabecera se evalúa $\sum_i (i+1)$ veces y su cuerpo $\sum_i i$ veces.
- **Líneas que dependen de los datos.** Si una línea (por ejemplo, el
  cuerpo de un `if`) se ejecuta o no según el contenido de la entrada,
  llamamos $k$ al número de veces que se ejecuta y lo acotamos
  ($0\leq k\leq k_{\max}$). El mejor y el peor caso corresponden,
  típicamente, a los extremos de ese intervalo.
- **Llamadas a funciones.** Una llamada no tiene, en general, coste
  constante: su coste es el de la propia instrucción **más** el tiempo de
  la función llamada. Conviene calcular primero el tiempo de las
  funciones que no llaman a ninguna otra, e ir sustituyéndolo en el
  conteo de las que sí las llaman.

Los bucles se cuentan de forma natural expresándolos como un sumatorio,
con los límites del sumatorio iguales a los límites del bucle. Las
siguientes identidades, que usaremos constantemente, permiten resolver
esos sumatorios en forma cerrada:

$$
\sum_{i=1}^{n} k = kn
\qquad
\sum_{i=a}^{b} k = k(b-a+1)
\qquad
\sum_{i=1}^{n} i = \frac{n(n+1)}{2}
$$

$$
\sum_{i=a}^{b} r^{i} = \frac{r^{b+1}-r^{a}}{r-1}
\qquad
\sum_{i=1}^{n} i^{2} = \frac{n(n+1)(2n+1)}{6} \approx \int_{0}^{n} i^{2}\, di = \frac{n^{3}}{3}
$$

## Ejercicios de repaso

### Fibonacci iterativo

Consideremos la siguiente implementación iterativa del $n$-ésimo número
de Fibonacci:

```{code-cell}
#include <iostream>
using namespace std;

int fibonacci(int n) {
    if (n == 0 || n == 1)
        return n;
    int fnm2 = 0;   // F(n-2)
    int fnm1 = 1;   // F(n-1)
    int fn;
    for (int i = 2; i <= n; ++i) {
        fn = fnm1 + fnm2;
        fnm2 = fnm1;
        fnm1 = fn;
    }
    return fn;
}

int main_demo3() {
    for (int n = 0; n <= 10; ++n) {
        cout << "fibonacci(" << n << ") = " << fibonacci(n) << endl;
    }
    return 0;
}

main_demo3();
```

Analicemos su tiempo de ejecución, llamando $c_k$ al coste de la línea
$k$ de la celda. Para $n=0$ o $n=1$, el algoritmo devuelve el resultado
directamente en las líneas 5 y 6: el tiempo es constante, independiente
de $n$. Para $n\geq 2$, el bucle `for` de la línea 10 recorre
$i=2,3,\dots,n$, es decir, hace $n-1$ iteraciones; como termina de forma
normal, su cabecera se evalúa una vez más, $n$ veces en total (la última
con `i` valiendo $n+1$). La declaración de la línea 9 (`int fn;`) no
inicializa nada, así que no tiene coste en ejecución:

| Línea | Coste | Veces |
|:-----:|:-----:|:-----:|
| 5 | $c_5$ | $1$ |
| 7 | $c_7$ | $1$ |
| 8 | $c_8$ | $1$ |
| 10 | $c_{10}$ | $n$ |
| 11 | $c_{11}$ | $n-1$ |
| 12 | $c_{12}$ | $n-1$ |
| 13 | $c_{13}$ | $n-1$ |
| 15 | $c_{15}$ | $1$ |

Sumando todo, para $n\geq 2$,

$$t(n) = c_5 + c_7 + c_8 + c_{10}\,n + (c_{11}+c_{12}+c_{13})(n-1) + c_{15},$$

y agrupando por potencias de $n$,

$$t(n) = \underbrace{(c_{10}+c_{11}+c_{12}+c_{13})}_{b}\, n + \underbrace{(c_5+c_7+c_8-c_{11}-c_{12}-c_{13}+c_{15})}_{a} = bn + a.$$

Nótese que esta fórmula no depende en absoluto de los *valores* que haya
en el array o de ningún otro dato de entrada: el número de iteraciones
del bucle depende únicamente de $n$. Por eso en este algoritmo
$t_m(n) = t_M(n) = a+bn$: no hay distinción entre caso mejor y caso peor,
el tiempo (lineal en $n$) es siempre el mismo para un $n$ dado.

### Subsecuencia contigua creciente más larga

Consideremos ahora el siguiente algoritmo, que calcula la longitud de la
subsecuencia contigua estrictamente creciente más larga dentro de un
array:

```{code-cell}
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;

int longestIncreasingContiguous(vector<int>& A, int n) {
    int mejor = 1;
    for (int i = 0; i < n; ++i) {
        int len = 1;
        int j = i + 1;
        while (j < n && A[j] > A[j - 1]) {
            ++len;
            mejor = max(mejor, len);
            ++j;
        }
    }
    return mejor;
}

int main_demo4() {
    vector<int> decreciente = {9, 7, 5, 3, 1};
    vector<int> creciente = {1, 3, 5, 7, 9};
    vector<int> mixto = {1, 2, 5, 3, 4, 4, 8, 9, 10};

    cout << "Caso mejor (array decreciente): "
         << longestIncreasingContiguous(decreciente, decreciente.size()) << endl;
    cout << "Caso peor (array creciente): "
         << longestIncreasingContiguous(creciente, creciente.size()) << endl;
    cout << "Caso mixto: "
         << longestIncreasingContiguous(mixto, mixto.size()) << endl;
    return 0;
}

main_demo4();
```

A diferencia del ejemplo anterior, aquí el número de instrucciones
ejecutadas sí depende de los datos, no solo de $n$: el bucle `while`
interno se ejecuta un número de veces variable, que depende de cuántos
elementos consecutivos van creciendo a partir de cada posición `i`.
Llamemos $k_i$ al número de iteraciones del `while` para cada `i`. Como
`j` empieza en `i+1` y no puede pasar de `n-1`, sabemos que
$0 \leq k_i \leq n-1-i$. El `while` siempre termina de forma normal, así
que su condición se evalúa $k_i+1$ veces. Llamando $c_k$ al coste de la
línea $k$ de la celda:

| Línea | Coste | Veces |
|:-----:|:-----:|:-----:|
| 7 | $c_7$ | $1$ |
| 8 | $c_8$ | $n+1$ |
| 9 | $c_9$ | $n$ |
| 10 | $c_{10}$ | $n$ |
| 11 | $c_{11}$ | $\sum_{i=0}^{n-1} (k_i+1)$ |
| 12 | $c_{12}$ | $\sum_{i=0}^{n-1} k_i$ |
| 13 | $c_{13}$ | $\sum_{i=0}^{n-1} k_i$ |
| 14 | $c_{14}$ | $\sum_{i=0}^{n-1} k_i$ |
| 17 | $c_{17}$ | $1$ |

En el **caso mejor**, el array está ordenado de manera estrictamente
decreciente. Entonces, para cualquier posición `i`, la condición
`A[j] > A[j-1]` con `j = i+1` es falsa desde el primer momento (el
elemento siguiente es siempre menor, nunca mayor), así que $k_i=0$ para
todo `i`: el `while` termina tras comprobar la condición una única vez,
sin ejecutar nunca su cuerpo. Por tanto

$$t_m(n) = c_7 + c_8(n+1) + c_9\,n + c_{10}\,n + c_{11}\,n + c_{17} = (c_8+c_9+c_{10}+c_{11})\,n + (c_7+c_8+c_{17}) = an + b,$$

lineal en $n$.

En el **caso peor**, el array está ordenado de manera estrictamente
creciente. Ahora, para cada posición inicial `i`, la condición
`A[j] > A[j-1]` es cierta para todo `j` desde `i+1` hasta `n-1`, así que
el `while` hace el máximo de iteraciones, $k_i = n-1-i$. Sumando sobre
todas las posiciones iniciales,

$$
\sum_{i=0}^{n-1} k_i = \sum_{i=0}^{n-1} (n-1-i) = \sum_{k=0}^{n-1} k = \frac{n(n-1)}{2},
\qquad
\sum_{i=0}^{n-1} (k_i+1) = \frac{n(n-1)}{2} + n = \frac{n(n+1)}{2},
$$

(sustituyendo $k=n-1-i$, que recorre los mismos valores que $i$ en orden
inverso), y llevando estos valores a la tabla obtenemos

$$
t_M(n) = c_7 + c_8(n+1) + c_9\,n + c_{10}\,n + c_{11}\,\frac{n(n+1)}{2} + (c_{12}+c_{13}+c_{14})\,\frac{n(n-1)}{2} + c_{17},
$$

y agrupando por potencias de $n$,

$$
t_M(n) = \frac{c_{11}+c_{12}+c_{13}+c_{14}}{2}\,n^2 + \left(c_8+c_9+c_{10}+\frac{c_{11}-c_{12}-c_{13}-c_{14}}{2}\right)n + (c_7+c_8+c_{17}),
$$

es decir, $t_M(n) = a'n^2 + b'n + d'$, cuadrático en $n$. Intuitivamente, cuando el array crece monótonamente el
algoritmo se ve obligado, para cada posición inicial `i`, a recorrer casi
todo el resto del array antes de descubrir que la secuencia se ha roto (lo
cual, en un array creciente, nunca ocurre hasta llegar al final); esa
repetición de recorridos casi completos, una vez por cada una de las $n$
posiciones iniciales, es justamente lo que produce el término cuadrático.
La salida del programa sobre el caso mixto muestra un valor intermedio,
coherente con que en ese caso el algoritmo hace más trabajo que en el caso
mejor pero menos que en el caso peor.
