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

# Ordenación: MergeSort, QuickSort y selección

El tercer problema que abordamos con Divide y Vencerás es, seguramente,
el más clásico de todos los que aparecen en un curso de algoritmia: dado
un array de $n$ elementos $A = [a_0, a_1, \dots, a_{n-1}]$, ordenarlo
(de forma creciente, por convenio). A diferencia de los dos capítulos
anteriores, aquí no vamos a partir de un algoritmo iterativo "ingenuo"
que Divide y Vencerás mejora de forma directa, sino que vamos a comparar
dos algoritmos DyV distintos —mergesort y quicksort— que dividen el
problema de maneras casi opuestas, y que tienen propiedades
complementarias. Terminaremos el capítulo con un problema muy
relacionado: encontrar el elemento que ocuparía una posición concreta en
el array ordenado, sin necesidad de ordenarlo entero.

## Punto de partida: ordenación iterativa

Antes de entrar en DyV, recordemos brevemente el enfoque iterativo más
directo, para tener una referencia con la que comparar. La idea de la
**ordenación por selección** es sencilla: en cada posición $i$, buscar
el elemento mínimo del subarray $A[i..n-1]$ y colocarlo ahí,
intercambiándolo con lo que hubiera en la posición $i$.

```{code-cell}
#include <iostream>
#include <vector>
using namespace std;

void imprimir(const vector<int>& a) {
    cout << "[";
    for (size_t i = 0; i < a.size(); i++) {
        cout << a[i];
        if (i + 1 < a.size()) cout << ", ";
    }
    cout << "]\n";
}

void selectionSort(vector<int>& a) {
    int n = a.size();
    if (n < 2) return;

    for (int i = 0; i < n - 1; ++i) {
        int min_idx = i;
        for (int j = i + 1; j < n; ++j) {
            if (a[j] < a[min_idx]) {
                min_idx = j;
            }
        }
        if (min_idx != i) {
            swap(a[i], a[min_idx]);
        }
    }
}

int main_demo1() {
    vector<int> a = {5, 2, 9, 1, 5, 6, 3};
    cout << "Antes:   "; imprimir(a);
    selectionSort(a);
    cout << "Despues: "; imprimir(a);
    return 0;
}

main_demo1();
```

El bucle exterior recorre las $n$ posiciones, y por cada una el bucle
interior busca el mínimo entre los elementos restantes: en total,
$\Theta(n^2)$. Es un algoritmo correcto y muy fácil de entender, pero su
orden cuadrático lo hace impracticable para arrays grandes. Hay que
mejorarlo con Divide y Vencerás.

## MergeSort

### Idea

La estrategia de mergesort es la aplicación más directa posible del
esquema DyV a la ordenación:

1. Dividir el array en dos mitades de tamaño (aproximadamente) igual.
2. Ordenar la mitad izquierda recursivamente.
3. Ordenar la mitad derecha recursivamente.
4. **Combinar** los dos resultados ordenados en un único array ordenado.

Las tres primeras fases son directas; la que requiere algo de cuidado es
la de combinar, porque ahí es donde reside todo el trabajo "no
recursivo" del algoritmo.

### La combinación: mezcla con dos punteros

Combinar dos arrays *ya ordenados* $L$ y $R$ en un único array ordenado
se puede hacer en tiempo lineal, sin comparar cada elemento de $L$ con
cada elemento de $R$. La idea es llevar dos punteros, uno para cada
array:

- Un puntero $i$ que recorre el array izquierdo $L$.
- Un puntero $j$ que recorre el array derecho $R$.
- En cada paso, comparamos $L[i]$ con $R[j]$, insertamos el menor de los
  dos en el array resultado, y avanzamos únicamente el puntero del
  elemento que acabamos de insertar.

Como en cada paso insertamos un elemento y avanzamos un puntero, y hay
$|L| + |R|$ elementos en total, el proceso completo cuesta
$\Theta(|L| + |R|)$:

```{code-cell}
#include <iostream>
#include <vector>
using namespace std;

vector<int> merge(const vector<int>& L, const vector<int>& R) {
    vector<int> A;
    size_t i = 0, j = 0;
    while (i < L.size() && j < R.size()) {
        if (L[i] <= R[j]) {
            A.push_back(L[i]); i++;
        } else {
            A.push_back(R[j]); j++;
        }
    }
    while (i < L.size()) { A.push_back(L[i]); i++; }
    while (j < R.size()) { A.push_back(R[j]); j++; }
    return A;
}

int main_demo2() {
    vector<int> L = {2, 5, 8, 9};
    vector<int> R = {1, 3, 4, 7};
    vector<int> A = merge(L, R);
    cout << "merge([2,5,8,9], [1,3,4,7]) = [";
    for (size_t k = 0; k < A.size(); k++) cout << A[k] << (k + 1 < A.size() ? ", " : "");
    cout << "]\n";
    return 0;
}

main_demo2();
```

### El algoritmo completo

Con la mezcla ya resuelta, `mergeSort` es la aplicación literal del
esquema DyV: caso base para arrays de tamaño $0$ o $1$ (que ya están
ordenados), y en caso contrario dividir por la mitad, ordenar cada mitad
recursivamente, y mezclar:

```{code-cell}
vector<int> mergeSort(const vector<int>& A) {
    int n = (int)A.size();
    if (n <= 1) return A;

    int mid = n / 2;
    vector<int> L(A.begin(), A.begin() + mid);
    vector<int> R(A.begin() + mid, A.end());
    L = mergeSort(L);
    R = mergeSort(R);
    return merge(L, R);
}

int main_demo3() {
    vector<int> a = {5, 2, 9, 1, 5, 6, 3};
    cout << "Antes:   "; imprimir(a);
    vector<int> b = mergeSort(a);
    cout << "Despues: "; imprimir(b);
    return 0;
}

main_demo3();
```

### Orden de mergesort

El coste no recursivo tiene dos componentes: la mezcla, que ya vimos
que cuesta $\Theta(l+r)$ donde $l$ y $r$ son los tamaños de los
subarrays mezclados —y como $l + r = n$, esto es $\Theta(n)$—; y la
copia de subvectores al dividir, que también es $\Theta(n)$. Sumando el
trabajo recursivo sobre las dos mitades, obtenemos

$$
t(n) = 2\,t(n/2) + \Theta(n).
$$

Por el teorema maestro ($a=2$, $b=2$, $c=1$, y $n^{\log_2 2}=n^1$ del
mismo orden que $f(n)=\Theta(n)$, caso intermedio con un factor
logarítmico extra):

$$
t(n) \in \Theta(n \log n).
$$

Este orden $\Theta(n\log n)$ es válido en **todos los casos** —mejor,
peor y promedio—, porque la división de mergesort siempre parte el
array exactamente por la mitad, independientemente de los valores que
contenga. Esta es una propiedad muy valiosa que, como veremos a
continuación, quicksort no comparte.

## QuickSort

### Idea

QuickSort divide el array de una manera completamente distinta a
mergesort: en lugar de partirlo por la mitad de las *posiciones*, lo
particiona según los *valores*, eligiendo un elemento pivote y
reorganizando el array de modo que todos los elementos menores o
iguales que el pivote queden a su izquierda, y todos los mayores queden
a su derecha:

$$
(\le \text{pivote}) \quad\Big|\quad \text{pivote} \quad\Big|\quad (> \text{pivote}).
$$

Una vez colocado el pivote en su posición definitiva (que ya es la
posición que le corresponde en el array ordenado), basta con ordenar
recursivamente la parte izquierda y la parte derecha: no hace falta
ninguna fase de combinar, porque el propio particionado ya deja el array
"casi" ordenado alrededor del pivote.

### La partición

La función `pivote` implementa este particionado. Elige un índice
aleatorio entre `left` y `right` como candidato a pivote (usar un pivote
aleatorio, en lugar de siempre el primero o el último elemento, es
importante por razones que veremos enseguida), lo mueve al principio del
subarray, y después usa dos punteros que avanzan uno desde la izquierda
y otro desde la derecha, intercambiando elementos mal colocados hasta
que se cruzan; en ese momento, coloca el pivote en su posición
definitiva:

```{code-cell}
#include <iostream>
#include <vector>
#include <random>
using namespace std;

// ordena el pivote y devuelve su posicion definitiva
int pivote(vector<int>& arr, int left, int right, mt19937& rng) {
    uniform_int_distribution<int> dist(left, right);
    int pivot_index = dist(rng);

    swap(arr[left], arr[pivot_index]);  // mover pivote al inicio
    int pivot = arr[left];

    int i = left + 1;
    int j = right;

    while (true) {
        // avanzar i mientras encuentre elementos <= pivote
        while (i <= right && arr[i] <= pivot) {
            i++;
        }
        // retroceder j mientras encuentre elementos > pivote
        while (arr[j] > pivot) {
            j--;
        }
        if (i < j) {
            swap(arr[i], arr[j]);
        } else {
            break;
        }
    }
    // colocar el pivote en su posicion definitiva
    swap(arr[left], arr[j]);
    return j;
}

int main_demo4() {
    vector<int> a = {5, 2, 9, 1, 5, 6, 3};
    mt19937 rng(1);
    int pos = pivote(a, 0, (int)a.size() - 1, rng);
    cout << "Array tras particionar: [";
    for (size_t k = 0; k < a.size(); k++) cout << a[k] << (k + 1 < a.size() ? ", " : "");
    cout << "]\n";
    cout << "El pivote quedo en la posicion " << pos << ", con valor " << a[pos] << "\n";
    return 0;
}

main_demo4();
```

### El algoritmo completo

Con la partición resuelta, `quick_sort` es, otra vez, la aplicación
directa del esquema: particionar y ordenar recursivamente las dos
partes resultantes.

```{code-cell}
void quick_sort(vector<int>& arr, int left, int right, mt19937& rng) {
    if (left < right) {
        int pi = pivote(arr, left, right, rng);
        quick_sort(arr, left, pi - 1, rng);
        quick_sort(arr, pi + 1, right, rng);
    }
}

int main_demo5() {
    vector<int> a = {5, 2, 9, 1, 5, 6, 3};
    cout << "Antes:   "; imprimir(a);
    mt19937 rng(42);
    quick_sort(a, 0, (int)a.size() - 1, rng);
    cout << "Despues: "; imprimir(a);
    return 0;
}

main_demo5();
```

### Análisis de tiempo: por qué el pivote lo decide todo

A diferencia de mergesort, el tiempo de quicksort **depende de los
datos**, y no solo del tamaño de la entrada. Si el particionado deja
$n_l$ elementos a la izquierda del pivote y $n_r$ a la derecha (con
$n_l + n_r = n - 1$), el tiempo es

$$
t(n) = t(n_l) + t(n_r) + \Theta(n),
$$

donde el término $\Theta(n)$ es el coste de la propia función `pivote`
(recorre todo el subarray una vez). El reparto entre $n_l$ y $n_r$
depende de dónde caiga el pivote, y ahí es donde se juega todo:

- **Peor caso:** el pivote cae siempre en el primer o el último lugar
  (es decir, siempre elegimos, sin querer, el elemento mínimo o máximo
  del subarray). Entonces uno de los dos subproblemas tiene tamaño $0$ y
  el otro tamaño $n - 1$:
  $$
  t(n) = t(n-1) + \Theta(n) \in \Theta(n^2).
  $$
- **Mejor caso:** el pivote cae aproximadamente en el centro del
  subarray en cada partición:
  $$
  t(n) = 2\,t(n/2) + \Theta(n) \in \Theta(n \log n).
  $$

Estos dos casos extremos se pueden demostrar formalmente (no lo vamos a
hacer aquí), pero lo verdaderamente interesante de quicksort es su
**tiempo esperado o promedio**, que resulta ser también
$\Theta(n\log n)$, a pesar de que el peor caso sea cuadrático. La razón
intuitiva es la siguiente: como el pivote se escoge de manera aleatoria
y uniforme entre las $n$ posiciones del subarray, cada posición
$0,1,\dots,n-1$ tiene la misma probabilidad $1/n$ de ser la posición
final del pivote. La posición esperada del pivote es entonces

$$
\sum_{i=0}^{n-1} P(p \text{ en la posición } i)\cdot i
= \sum_{i=0}^{n-1} \frac{1}{n}\cdot i
= \frac{1}{n}\cdot \frac{(n-1)n}{2}
= \frac{n-1}{2}.
$$

Es decir: la posición esperada del pivote es, aproximadamente, el centro
del array. Esto sugiere —de manera informal, sin ser todavía una
demostración rigurosa— que el comportamiento *típico* de quicksort se
parece al del mejor caso:

$$
t_p(n) \approx 2\,t_p(n/2) + \Theta(n) \in \Theta(n \log n).
$$

```{admonition} Nota
:class: warning
Este argumento sobre la posición esperada del pivote es una
justificación intuitiva, no una demostración formal de que el tiempo
*esperado* de quicksort sea $\Theta(n\log n)$ (la demostración rigurosa
requiere un argumento de esperanza sobre la suma de comparaciones a lo
largo de toda la ejecución, y queda fuera del alcance de este curso).
El resultado, en cualquier caso, es cierto: el tiempo esperado de
quicksort con pivote aleatorio es $\Theta(n\log n)$.
```

### QuickSort frente a MergeSort

Con ambos algoritmos ya analizados, podemos compararlos directamente:

| Propiedad | QuickSort | MergeSort |
|---|---|---|
| Mejor caso | $\Theta(n \log n)$ | $\Theta(n \log n)$ |
| Caso esperado | $\Theta(n \log n)$ | $\Theta(n \log n)$ |
| Peor caso | $\Theta(n^2)$ | $\Theta(n \log n)$ |

A primera vista, mergesort parece estrictamente mejor: garantiza
$\Theta(n\log n)$ en el peor caso, mientras que quicksort puede
degradarse a $\Theta(n^2)$. Y sin embargo, en la práctica, **quicksort
suele ser más rápido** que mergesort para la inmensa mayoría de las
entradas reales. Hay varias razones estructurales para ello:

- Quicksort es **in situ** (*in-place*): reordena el array original
  usando solo un puñado de variables auxiliares, mientras que mergesort,
  tal como lo hemos implementado (y como se implementa habitualmente),
  necesita memoria adicional para construir los subarrays y el resultado
  de cada mezcla.
- Quicksort tiene mejor **localidad de caché**: trabaja siempre sobre el
  mismo array, intercambiando elementos in situ, lo que aprovecha mejor
  las líneas de caché del procesador; mergesort constantemente crea y
  copia vectores nuevos.
- La constante oculta detrás del $\Theta(n\log n)$ de quicksort suele
  ser, en la práctica, menor que la de mergesort: las comparaciones e
  intercambios del particionado son operaciones muy baratas y
  predecibles para el hardware.

Esta es una lección importante y recurrente en todo el curso: dos
algoritmos con el mismo orden asintótico pueden tener rendimientos muy
distintos en la práctica, por razones que la notación $\Theta$, por
diseño, no captura.

## El problema de selección

Hay un problema muy relacionado con la ordenación que se puede resolver
sin ordenar el array entero, reutilizando la idea de partición de
quicksort.

```{admonition} Problema de selección
:class: note
Dado un array de $n$ enteros y una posición $s \le n-1$, devolver el
entero $r$ que ocuparía la posición $s$ si el array estuviera ordenado.
```

Por ejemplo, con $A = [7, 2, 9, 4, 1, 6]$ y $s = 2$: si ordenamos el
array obtenemos $[1, 2, 4, 6, 7, 9]$, y el elemento que ocupa la
posición $s=2$ (contando desde $0$) es $r = 4$. Un caso de uso
particularmente importante de este problema es encontrar la
**mediana** del array, que corresponde a $s = \lfloor n/2 \rfloor$
(aproximadamente).

### Solución ingenua

La solución más directa es ordenar el array entero y devolver el
elemento en la posición $s$:

$$
t(n) \in \Theta(n \log n).
$$

Es correcta, pero parece excesiva: estamos pagando el coste de ordenar
*todo* el array solo para leer *un* elemento de él.

### Solución basada en el pivote

La alternativa, en el mismo espíritu que la búsqueda binaria, es usar la
función `pivote` de quicksort para descartar, en cada paso, una de las
dos mitades del array, sin necesidad de ordenar la otra:

1. Ejecutar `pivote` sobre el subarray actual, obteniendo la posición
   final $p$ del pivote.
2. Comparar $s$ con $p$: si $s = p$, hemos terminado, el pivote *es* el
   elemento buscado.
3. Si $s < p$, el elemento buscado está a la izquierda del pivote:
   repetir el proceso solo sobre esa mitad.
4. Si $s > p$, está a la derecha: repetir el proceso solo sobre esa
   mitad.

```{code-cell}
int seleccion_pivote(vector<int>& arr, int left, int right, int s, mt19937& rng) {
    int pi = pivote(arr, left, right, rng);
    if (pi == s) {
        return arr[s];
    } else if (pi > s) {
        return seleccion_pivote(arr, left, pi - 1, s, rng);
    } else { // pi < s
        return seleccion_pivote(arr, pi + 1, right, s, rng);
    }
}

int main_demo6() {
    vector<int> A = {7, 2, 9, 4, 1, 6};
    int s = 2;
    mt19937 rng(42);
    int r = seleccion_pivote(A, 0, (int)A.size() - 1, s, rng);
    cout << "A = [7, 2, 9, 4, 1, 6], s = " << s << "\n";
    cout << "El elemento en la posicion s (orden creciente) es: r = " << r << "\n";
    return 0;
}

main_demo6();
```

El resultado es $r = 4$, exactamente el que anticipábamos ordenando el
array a mano.

### Análisis de tiempo

Cada llamada descarta una de las dos mitades y solo sigue explorando la
otra, de tamaño $n_p$ (el tamaño del lado donde cayó $s$ respecto al
pivote):

$$
t(n) = t(n_p) + \Theta(n).
$$

Nótese la diferencia clave con quicksort: aquí solo hay **una** llamada
recursiva (no dos), porque en cuanto sabemos en qué mitad está $s$,
podemos ignorar la otra por completo, igual que en la búsqueda binaria.

- **Peor caso:** el pivote escoge siempre el mínimo del subarray (es
  decir, $n_p = n-1$) y además $s$ resulta ser siempre la última
  posición restante. Entonces
  $$
  t(n) = t(n-1) + \Theta(n) \in \Theta(n^2).
  $$
- **Mejor caso:** el pivote acierta a la primera ($p = s$ en la primera
  llamada), y el algoritmo termina en $\Theta(n)$.
- **Caso promedio/esperado:** se puede demostrar que $t_p(n) \in
  \Theta(n)$.

```{admonition} Sobre el caso promedio
:class: warning
La demostración formal de que el caso promedio es $\Theta(n)$ queda
fuera del alcance de este curso, pero la intuición es la misma que en
quicksort: como el pivote se elige uniformemente al azar, en promedio
cada llamada recursiva reduce el tamaño del subarray por un factor
constante (no solo lo reduce en $1$, como en el peor caso). Esto da
lugar a una serie geométrica de trabajo —$\Theta(n) + \Theta(n/c) +
\Theta(n/c^2) + \dots$ para alguna constante $c>1$— cuya suma total sigue
siendo $\Theta(n)$, en lugar de $\Theta(n\log n)$ como en quicksort
(donde, recordemos, hay *dos* llamadas recursivas en cada nivel en lugar
de una sola).
```

Que el caso promedio de la selección sea lineal, frente a los
$\Theta(n\log n)$ que cuesta ordenar el array entero, confirma la
intuición inicial: para encontrar un único elemento de una posición
concreta, no hace falta pagar el precio de ordenar todo el array.
