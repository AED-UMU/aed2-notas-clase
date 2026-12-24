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

# Ecuaciones de recurrencia

## Por qué aparecen

Hasta ahora hemos analizado algoritmos iterativos, donde contar
instrucciones se reduce a resolver sumatorios. Pero es muy habitual que un
algoritmo se apoye en procedimientos auxiliares, haga llamadas recursivas
o reduzca progresivamente el tamaño del problema. En esos casos, el
tiempo $t(n)$ no se puede escribir directamente como una suma cerrada:
se expresa de forma natural en función de $t(n-1)$, $t(n-2)$,
$t(\lceil n/2\rceil)$, etc., es decir, mediante una **ecuación de
recurrencia**.

Veámoslo con un ejemplo sencillo: un algoritmo que imprime todas las
secuencias binarias de longitud $n$.

```{code-cell}
#include <iostream>
#include <string>
using namespace std;

void binary_strings(int n, string prefix = "") {
    if (n == 0) {
        cout << prefix << endl;
        return;
    }
    binary_strings(n - 1, prefix + "0");
    binary_strings(n - 1, prefix + "1");
}

int main_demo1() {
    cout << "Todas las cadenas binarias de longitud 3:" << endl;
    binary_strings(3);
    return 0;
}

main_demo1();
```

Al medir su tiempo de ejecución, el caso base ($n=0$) tiene coste
constante (imprimir y devolver), y el caso recursivo ($n>0$) hace un
trabajo constante propio (la comprobación del `if`, la construcción de
las dos cadenas) más **dos** llamadas recursivas sobre un problema de
tamaño $n-1$:

$$
t(n)=
\begin{cases}
c_2+c_3+c_4, & \text{si } n = 0,\\[2pt]
c_2 + 2\,t(n-1), & \text{si } n > 0.
\end{cases}
$$

Esta es ya una ecuación de recurrencia: para conocer $t(n)$ necesitamos
conocer $t(n-1)$, que a su vez depende de $t(n-2)$, y así sucesivamente
hasta llegar al caso base. El resto de este capítulo desarrolla las
técnicas para resolver este tipo de ecuaciones y obtener, a partir de
ellas, el orden asintótico de $t(n)$.

Dos ejemplos más que reaparecerán a lo largo del capítulo son el cálculo
recursivo de Fibonacci,

```cpp
int fibonacci_recursive(int n) {
    if (n == 0 || n == 1) {
        return n;
    }
    return fibonacci_recursive(n - 1) + fibonacci_recursive(n - 2);
}
```

cuyo tiempo se expresa en función de $t(n-1)$ **y** $t(n-2)$ a la vez, y
el algoritmo de ordenación por mezcla (*mergesort*),

```cpp
void mergesort(vector<int>& a, int left, int right) {
    if (left >= right) {
        return;
    }
    int mid = left + (right - left) / 2;
    mergesort(a, left, mid);
    mergesort(a, mid + 1, right);
    merge(a, left, mid, right); // funcion de la forma an + b
}
```

cuyo tiempo se expresa en función de $t(n/2)$: aquí el problema no se
reduce en una unidad en cada llamada, sino que se **divide a la mitad**.
Estos dos patrones —restar una constante al tamaño, o dividirlo por una
constante— dan lugar a las dos grandes familias de recurrencias que
estudiaremos: $t(n)=at(n-b)+C$ y $t(n)=at(n/b)+f(n)$.

## Ecuaciones $t(n) = at(n-b) + C$

```{admonition} Teorema
:class: note
Sea $t(n)=at(n-b)+C$, con caso base $t(n)\in\Theta(1)$ para $n\le n_0$, y
$a,b,C$ constantes con $a\geq0$ y $b>0$. Entonces:

- Si $a>1$: $t(n)\in\Theta\!\left(a^{n/b}\right)$.
- Si $a=1$: $t(n)\in\Theta(n)$.
- Si $0<a<1$: $t(n)\in\Theta(1)$.
```

```{dropdown} Demostración (método de expansión)
El **método de expansión** consiste en sustituir repetidamente la
definición de $t$ en sí misma, hasta reconocer un patrón:

$$
\begin{aligned}
t(n) &= at(n-b)+C \\
     &= a\bigl(at(n-2b)+C\bigr)+C = a^2t(n-2b)+aC+C \\
     &= a^3t(n-3b)+a^2C+aC+C \\
     &\ \ \vdots \\
     &= a^kt(n-kb)+C\sum_{i=0}^{k-1}a^i.
\end{aligned}
$$

Esta expansión llega al caso base cuando $n-kb\le n_0$; el primer $k$
para el que esto ocurre es
$\hat k=\left\lceil\dfrac{n-n_0}{b}\right\rceil \in \Theta(n)$
(es lineal en $n$ porque $b$ y $n_0$ son constantes).

**Caso $a=1$.** El sumatorio se simplifica a $\sum_{i=0}^{k-1}1 = k$, así
que $t(n) = t(n-kb) + Ck$. Sustituyendo $k=\hat k$,

$$t(n) = \underbrace{t(n-\hat k b)}_{\Theta(1),\text{ caso base}} + C\hat k = \Theta(1) + C\cdot\Theta(n) \in \Theta(n).$$

**Caso $a\neq1$, $a>1$.** El sumatorio geométrico vale
$\sum_{i=0}^{k-1}a^i = \dfrac{a^k-1}{a-1}$, así que
$t(n) = a^kt(n-kb) + C\dfrac{a^k-1}{a-1}$. Sustituyendo $k=\hat k$, y
usando que $a^{\hat k}\in\Theta(a^{n/b})$ (ya que $\hat k\in\Theta(n/b)$ y
$a$ es una constante mayor que 1),

$$
t(n) = \Theta(1)\cdot a^{\hat k} + C\frac{a^{\hat k}-1}{a-1} = \Theta\!\left(a^{n/b}\right),
$$

porque el segundo término, $C\frac{a^{\hat k}-1}{a-1}$, es también
$\Theta(a^{\hat k})=\Theta(a^{n/b})$ (para $a>1$, $a^{\hat k}$ domina a la
constante $-1$ del numerador).

**Caso $a\neq1$, $0<a<1$.** Aquí, al crecer $n$, $\hat k\to\infty$ y por
tanto $a^{\hat k}\to0$ (ya que $0<a<1$), de modo que

$$\frac{a^{\hat k}-1}{a-1}\ \longrightarrow\ \frac{0-1}{a-1}=\frac{1}{1-a},$$

una constante. Por tanto $t(n) = \Theta(1)a^{\hat k} + C\dfrac{a^{\hat k}-1}{a-1} \to C'$ para una constante $C'$, es decir, $t(n)\in\Theta(1)$: el tiempo se estabiliza y deja de crecer con $n$.
```

Este teorema tiene aplicación inmediata en los dos ejemplos que hemos
visto. El algoritmo `binary_strings` de la sección anterior tiene
$t(n)=2t(n-1)+c_2$ para $n>0$, es decir, $a=2$ y $b=1$; como $a=2>1$, el
teorema nos dice que $t(n)\in\Theta\!\left(2^{n/1}\right)=\Theta(2^n)$: es
exponencial, algo bastante intuitivo si se piensa que hay exactamente
$2^n$ cadenas binarias distintas de longitud $n$, y el algoritmo las
genera (e imprime) todas.

Veamos ahora un ejemplo con $a=1$: la búsqueda lineal recursiva.

```{code-cell}
#include <iostream>
#include <vector>
using namespace std;

int busqueda_lineal_recursiva(const vector<int>& arr, int x, int n) {
    if (n == 0) {
        if (arr[0] == x) return 0;
        else return -1;
    }
    if (arr[n] == x) return n;
    return busqueda_lineal_recursiva(arr, x, n - 1);
}

int main_demo2() {
    vector<int> arr = {5, 8, 1, 9, 3, 7};
    int n = arr.size() - 1;   // n = 5, ultimo indice valido

    cout << "Buscando 7 (encontrado en la primera llamada): "
         << busqueda_lineal_recursiva(arr, 7, n) << endl;
    cout << "Buscando 5 (esta en la posicion 0, peor caso): "
         << busqueda_lineal_recursiva(arr, 5, n) << endl;
    cout << "Buscando 100 (no esta, tambien peor caso): "
         << busqueda_lineal_recursiva(arr, 100, n) << endl;
    return 0;
}

main_demo2();
```

Cada llamada recursiva reduce el problema en una unidad ($n\to n-1$) y
hace una comprobación de coste constante antes de decidir si recurre o
no: por tanto $t(n)=t(n-1)+C$ en el peor caso (cuando no se encuentra el
elemento en la posición actual), es decir, $a=1$, $b=1$. El teorema nos
dice entonces que el peor caso de este algoritmo es $t_M(n)\in\Theta(n)$,
como cabía esperar de una búsqueda lineal.

## Ecuaciones $t(n) = at(n/b) + f(n)$: árbol de recurrencias

El segundo patrón habitual —como en `mergesort`— no resta una cantidad
constante al tamaño del problema en cada llamada, sino que lo **divide**.
Estudiaremos recurrencias de la forma

$$
t(n)=
\begin{cases}
\Theta(1), & \text{si } n \le n_0,\\
a\,t\!\left(\dfrac{n}{b}\right) + f(n), & \text{si } n > n_0,
\end{cases}
$$

con $a\geq1$ entero, $b>1$ entero, y $f$ el trabajo adicional que se hace
en cada llamada (fuera de las llamadas recursivas). El **árbol de
recurrencias** es una técnica informal, pero muy intuitiva, para
determinar el orden asintótico de $t(n)$.

Para simplificar, asumamos primero $n_0=1$ (cambiar $n_0$ solo afecta a la
altura del árbol en una cantidad acotada, no a su comportamiento
asintótico, como veremos después). Dibujamos un árbol cuya raíz representa
la llamada original, con coste propio $f(n)$; esa raíz se ramifica en $a$
hijos, cada uno correspondiente a una llamada recursiva sobre un problema
de tamaño $n/b$ y con coste propio $f(n/b)$; cada uno de esos hijos, a su
vez, se ramifica en $a$ hijos de tamaño $n/b^2$, y así sucesivamente. La
altura del árbol es $\approx\log_b n$ (el número de veces que hay que
dividir $n$ entre $b$ para llegar a 1), y en el último nivel hay
$\approx a^{\log_b n} = n^{\log_b a}$ hojas, cada una de coste $\Theta(1)$.

El coste total del árbol es la suma de los costes de todos los niveles.
En el nivel $j$ (contando la raíz como nivel 0) hay $a^j$ nodos, cada uno
de tamaño $n/b^j$ y coste propio $f(n/b^j)$, así que el coste del nivel
$j$ es $a^j f(n/b^j)$. Sumando sobre todos los niveles internos y añadiendo
el coste de las hojas,

$$
t(n) \approx \Theta\!\left(n^{\log_b a}\right) + \sum_{j=0}^{\log_b n - 1} a^j\, f\!\left(\frac{n}{b^j}\right).
$$

Si en vez de $n_0=1$ tomamos un $n_0$ arbitrario (pero constante), el
trabajo en las hojas pasa a ser
$\Theta\!\left(\left(\frac{n}{n_0}\right)^{\log_b a}\right)$ y el trabajo
en los niveles internos es
$\sum_{j=0}^{h-1} a^j f\!\left(\frac{n}{b^j}\right)$ con
$h=\left\lceil\log_b\!\left(\frac{n}{n_0}\right)\right\rceil$; como $n_0$
es una constante, $\left(\frac{n}{n_0}\right)^{\log_b a} \in
\Theta\!\left(n^{\log_b a}\right)$ y $h\in\Theta(\log_b n)$, de modo que el
comportamiento asintótico es exactamente el mismo que con $n_0=1$. Por
esta razón, en la práctica podemos olvidarnos del caso base y trabajar
siempre con la fórmula simplificada

$$
t(n) \approx \Theta\!\left(n^{\log_b a}\right) + \sum_{j=0}^{\log_b n-1} a^j\, f\!\left(\frac{n}{b^j}\right).
$$

**Ejemplo (mergesort).** Para `mergesort`, asumiendo $n=2^k$, cada
llamada divide el problema en dos mitades exactas ($a=2$, $b=2$) y hace un
trabajo de mezcla lineal, $f(n)=C_1n+C_2$. Aplicando la fórmula anterior
se obtiene $t(n)\in\Theta(n\log n\mid n=2^k)$ (lo comprobaremos con más
precisión enseguida mediante el teorema maestro). Fíjate en la condición:
la recurrencia $t(n)=2t(n/2)+f(n)$ solo describe el mergesort cuando las
dos mitades son iguales, y eso solo ocurre en todos los niveles de la
recursión si $n$ es potencia de 2. Más adelante veremos cómo quitar esa
condición.

## Teorema maestro

El árbol de recurrencias siempre funciona, pero resolver el sumatorio a
mano puede ser tedioso. El **teorema maestro** resume el resultado de ese
sumatorio en tres casos, según quién "gane" entre el crecimiento debido a
la recursión ($n^{\log_b a}$, el trabajo en las hojas) y el crecimiento
debido al trabajo adicional $f(n)$.

```{admonition} Teorema maestro
:class: note
Supongamos que $t(n)$ satisface $t(n)=at\!\left(\dfrac{n}{b}\right)+f(n)$,
para enteros $a\geq1$ y $b>1$. Entonces:

1. Si $f(n)\in O(n^c)$ y $\log_b a > c$, entonces $t(n)\in\Theta\!\left(n^{\log_b a}\right)$.
2. Si $f(n)\in\Theta(n^c)$ y $\log_b a = c$, entonces $t(n)\in\Theta\!\left(n^{\log_b a}\log n\right)$.
3. Si $f(n)\in\Omega(n^c)$ y $\log_b a < c$, entonces $t(n)\in\Theta(f(n))$.
```

Una regla mnemotécnica útil para recordar los tres casos: el caso 1 es
"si la recursión puede más" (domina el trabajo de las hojas), el caso 2
es "si la recursión y $f(n)$ están empatadas" (ambas contribuyen por
igual, de ahí el factor $\log n$ extra), y el caso 3 es "si $f(n)$ puede
más que la recursión" (domina el trabajo adicional, típicamente el de la
raíz).

**Ejemplo (mergesort).** Retomando `mergesort` (asumiendo $n=2^k$):
$a=2=b$, $f(n)=C_1n+C_2$. Como $f(n)\in\Theta(n)=\Theta(n^1)$, tenemos
$c=1$; y $\log_b a = \log_2 2 = 1$. Como $c=\log_b a$, estamos en el
caso 2, así que $t(n)\in\Theta(n\log n\mid n=2^k)$ — el resultado que ya
habíamos anticipado con el árbol de recurrencias, ahora confirmado
formalmente.

## Suelos y techos

Hay un problema técnico con todo lo anterior: la expresión
$t(n)=at(n/b)+f(n)$ solo tiene sentido literal cuando $n$ es potencia de
$b$, porque en otro caso $n/b$ no es un entero y $t(n/b)$ no está bien
definido (¿cuántos elementos tiene "la mitad" de un array de 7
elementos?). En la práctica, como los tamaños son enteros, las
recurrencias aparecen con suelos y techos:

$$
t(n) = a\,t\!\left(\left\lfloor \frac{n}{b} \right\rfloor\right) + f(n),
\qquad
t(n) = t\!\left(\left\lceil \frac{n}{2} \right\rceil\right) + t\!\left(\left\lfloor \frac{n}{2} \right\rfloor\right) + f(n),
$$

la segunda de las cuales aparece, por ejemplo, en el mergesort real,
donde las dos mitades pueden tener tamaños ligeramente distintos si $n$
es impar.

La herramienta para tratar con ellas ya la conocemos: el
[teorema de eliminación de la condición](02-notaciones-asintoticas.md)
del capítulo de notaciones asintóticas.

```{admonition} Eliminación de suelos y techos
:class: tip
En este curso, el tiempo de ejecución $t(n)$ es siempre eventualmente no
decreciente (a más $n$, más tarda el algoritmo). Por tanto, podemos
suponer que $n$ es potencia de $b$ para simplificar los cálculos, y
eliminar después la condición mediante el **teorema de eliminación de la
condición**: lo único que hay que comprobar es que la función de
complejidad obtenida sea de crecimiento suave.
```

Bajo la suposición $n=b^k$, todos los suelos y techos desaparecen, porque
todas las divisiones son exactas en todos los niveles de la recursión, y
las ecuaciones anteriores se simplifican a

$$
t(n) = a\,t\!\left(\frac{n}{b}\right) + f(n),
\qquad
t(n) = 2\,t\!\left(\frac{n}{2}\right) + f(n),
$$

que ya sabemos resolver con el árbol de recurrencias o con el teorema
maestro. El procedimiento completo tiene, por tanto, tres pasos:

1. Escribir la recurrencia para **cualquier** $n$, con sus suelos y
   techos.
2. Suponer $n=b^k$, simplificarla y resolverla, obteniendo un orden
   condicionado $\Theta(f(n)\mid n=b^k)$.
3. Comprobar que $f$ es de crecimiento suave y eliminar la condición.

**Ejemplo (mergesort, versión real).** El siguiente código es exactamente
el mergesort de las diapositivas, funcionando sobre un array de tamaño
impar (7 elementos, que no es potencia de 2):

```{code-cell}
#include <iostream>
#include <vector>
using namespace std;

void merge(vector<int>& a, int left, int mid, int right) {
    vector<int> tmp;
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
    if (left >= right) {
        return;
    }
    int mid = left + (right - left) / 2;
    mergesort(a, left, mid);
    mergesort(a, mid + 1, right);
    merge(a, left, mid, right);
}

int main_demo3() {
    vector<int> a = {9, 3, 7, 1, 8, 2, 5};   // tamaño impar: 7 elementos
    cout << "Antes: ";
    for (int x : a) cout << x << " ";
    cout << endl;

    mergesort(a, 0, static_cast<int>(a.size()) - 1);

    cout << "Despues: ";
    for (int x : a) cout << x << " ";
    cout << endl;
    return 0;
}

main_demo3();
```

Sigamos los tres pasos.

1. **Recurrencia para cualquier $n$.** Si el tamaño es impar, las dos
   mitades no son iguales: la división en `mid` produce mitades de
   tamaños $\lceil n/2\rceil$ y $\lfloor n/2\rfloor$, así que
   $$t(n) = t(\lfloor n/2\rfloor) + t(\lceil n/2\rceil) + C_1n+C_2.$$
2. **Suponemos $n=2^k$.** Entonces
   $\lfloor n/2\rfloor = n/2 = \lceil n/2\rceil$ en todos los niveles, la
   ecuación se reduce a $t(n)=2t(n/2)+C_1n+C_2$, y el teorema maestro nos
   da $t(n)\in\Theta(n\log n\mid n=2^k)$.
3. **Eliminamos la condición.** Solo hay que comprobar que $n\log n$ es
   de crecimiento suave: es creciente para $n\geq1$, y
   $f(2n) = 2n\log(2n) = 2n\log 2 + 2n\log n \in \Theta(n\log n)$.
   Aplicando el teorema de eliminación de la condición,
   $$t(n)\in\Theta(n\log n\mid n=2^k) \;\Rightarrow\; t(n)\in\Theta(n\log n).$$

Por tanto, el resultado es válido para **cualquier tamaño $n$**, no solo
para potencias de 2. Esto confirma, entre otras cosas, que la ejecución de
arriba sobre un array de 7 elementos no es un caso especial ni
problemático: el análisis asintótico cubre también estos tamaños.

## Recurrencias tipo Fibonacci

Un tercer patrón de recurrencia, que aparece cuando cada llamada depende
de *varias* llamadas anteriores (no solo de una), es el de las
recurrencias de tipo Fibonacci.

```{admonition} Definición: recurrencias tipo Fibonacci
:class: note
Las recurrencias tipo Fibonacci son de la forma

$$
t(n) =
\begin{cases}
D_0, & n = 0, \\
D_1, & n = 1, \\
\ \ \vdots & \\
D_{k-1}, & n = k-1, \\
\displaystyle\sum_{i=1}^{k} t(n-i) + C, & n \ge k,
\end{cases}
$$

con $1<k<n$ constante.
```

Estas recurrencias resultan ser exponenciales, de la forma $\Theta(c^n)$
para alguna constante $c>1$ que depende de $k$. No calcularemos el valor
exacto de $c$ en general (requiere resolver la ecuación característica del
polinomio asociado a la recurrencia), pero sí podemos ver, con relativa
facilidad, *por qué* tienen que ser exponenciales.

```{admonition} Proposición
:class: note
Las recurrencias tipo Fibonacci son $\Omega\!\left(\left(\sqrt[k]{k}\right)^{n}\right)$.
```

```{dropdown} Demostración
Para $n$ suficientemente grande (concretamente $n\geq k$),

$$t(n) = t(n-1)+t(n-2)+\dots+t(n-k)+C \geq k\cdot t(n-k) + C,$$

ya que cada uno de los $k$ sumandos $t(n-i)$ es al menos tan grande como
el menor de ellos, y en particular podemos acotarlos todos por $t(n-k)$,
ya que en este curso $t$ es siempre no decreciente. Consideremos ahora
la función auxiliar

$$
s(n) =
\begin{cases}
m, & 0\le n<k, \\
k\cdot s(n-k)+C, & n\ge k,
\end{cases}
\qquad \text{con } m=\min_{0\le i<k} D_i.
$$

Por construcción, $s(n)$ acota inferiormente a $t(n)$ para todo $n$ (se
demuestra por inducción, comparando término a término la desigualdad
$t(n)\geq k\cdot t(n-k)+C$ con la igualdad que define $s$). Pero $s(n)$ es
precisamente una recurrencia de la familia $t(n)=at(n-b)+C$ que ya
resolvimos, con $a=k$ y $b=k$. Como $k>1$, el primer caso del teorema nos
da

$$s(n) = \Theta\!\left(k^{n/k}\right) = \Theta\!\left(\left(\sqrt[k]{k}\right)^n\right).$$

Como $t(n)\geq s(n)$ para $n$ suficientemente grande, concluimos
$t(n) \in \Omega\!\left(\left(\sqrt[k]{k}\right)^n\right)$.
```

**Ejemplo (Fibonacci recursivo).** El cálculo recursivo directo de
Fibonacci es el caso $k=2$ de esta familia:

```{code-cell}
#include <iostream>
using namespace std;

int fibonacci_recursive(int n) {
    if (n == 0 || n == 1) {
        return n;
    }
    return fibonacci_recursive(n - 1) + fibonacci_recursive(n - 2);
}

int main_demo4() {
    for (int n = 0; n <= 10; ++n) {
        cout << "fibonacci_recursive(" << n << ") = " << fibonacci_recursive(n) << endl;
    }
    return 0;
}

main_demo4();
```

Aquí $t(0)=D_0$, $t(1)=D_1$ y $t(n)=t(n-1)+t(n-2)+C$ para $n\geq2$, es
decir, $k=2$. Por la proposición anterior,
$t(n)\in\Omega\!\left(\left(\sqrt[2]{2}\right)^n\right)\approx
\Omega(1.41^n)$: ya es exponencial. De hecho, con un análisis más fino
(resolviendo la ecuación característica $x^2=x+1$ asociada a la
recurrencia) se puede demostrar el resultado más preciso
$t(n)\in\Theta(\varphi^n)$, donde
$\varphi=\dfrac{1+\sqrt5}{2}\approx1.618$ es el número áureo — el mismo
número que aparece en la fórmula cerrada de Fibonacci. Nótese que
$1.618 > 1.41$, coherente con que $\Omega$ solo nos daba una cota
inferior, no el orden exacto.

## Ejercicios de repaso

### Contar el número de unos

```{code-cell}
#include <iostream>
#include <vector>
using namespace std;

int contarUnos(const vector<int>& arr, int inicio, int fin) {
    if (inicio > fin) return 0;
    if (inicio == fin) return (arr[inicio] == 1) ? 1 : 0;
    if (fin - inicio == 1) {
        int count = 0;
        if (arr[inicio] == 1) count++;
        if (arr[fin] == 1) count++;
        return count;
    }
    int longitud = fin - inicio + 1;
    int tercio = longitud / 3;
    int medio1 = inicio + tercio;
    int medio2 = inicio + 2 * tercio;
    int parte1 = contarUnos(arr, inicio, medio1 - 1);
    int parte2 = contarUnos(arr, medio1, medio2 - 1);
    int parte3 = contarUnos(arr, medio2, fin);
    return parte1 + parte2 + parte3;
}

int main_demo5() {
    vector<int> arr = {1, 0, 1, 1, 0, 0, 1, 1, 1, 0, 0, 1};
    cout << "Numero de unos: " << contarUnos(arr, 0, arr.size() - 1) << endl;
    return 0;
}

main_demo5();
```

Este algoritmo divide el rango `[inicio, fin]` en tres tercios (mediante
división entera) y cuenta recursivamente los unos en cada tercio. Como
`tercio = longitud / 3` usa división entera, los tres tramos no tienen por
qué medir exactamente lo mismo: el primero y el segundo miden `tercio`
posiciones, y el tercero se lleva el resto, entre `tercio` y
`tercio + 2` posiciones. La forma general de $t(n)$, con suelos incluidos,
es por tanto

$$
t(n) = t\!\left(\left\lfloor\frac{n}{3}\right\rfloor\right) + t\!\left(\left\lfloor\frac{n}{3}\right\rfloor\right) + t\!\left(n - 2\left\lfloor\frac{n}{3}\right\rfloor\right) + \Theta(1), \qquad n>2,
$$

con casos base $\Theta(1)$ para $n\leq2$ (los casos `inicio==fin` y
`fin-inicio==1`).

Si asumimos $n=3^k$, los tres tercios miden exactamente $n/3$ cada uno, y
la recurrencia se simplifica a $t(n)=3t(n/3)+\Theta(1)$: aplicando el
teorema maestro con $a=3$, $b=3$, y $f(n)\in\Theta(1)=\Theta(n^0)$
(es decir, $c=0$), tenemos $\log_b a = \log_3 3 = 1 > 0 = c$, así que
estamos en el caso 1 y $t(n)\in\Theta\!\left(n^{\log_3 3}\right) =
\Theta(n)$, condicionado a que $n$ sea potencia de 3: $t(n)\in\Theta(n\mid
n=3^k)$.

¿Se puede eliminar esa condición? Sí, mediante el teorema de eliminación
de la condición con $b=3$: $f(n)=n$ es de crecimiento suave (es no
decreciente y $f(3n)=3n\in\Theta(f(n))$), así que $t(n)\in\Theta(n)$
para todo $n$, no solo para potencias de 3.

Por último, ¿mejora esto a una versión iterativa que simplemente recorre
el array contando los unos, y que evidentemente es también $\Theta(n)$?
No: ambas versiones tienen el mismo orden exacto $\Theta(n)$, así que
asintóticamente no hay ninguna ventaja en la versión recursiva. De hecho,
la versión recursiva añade *overhead* constante (las llamadas a función, la
gestión de la pila de recursión) que la versión iterativa no tiene, por lo
que en la práctica sería, si acaso, ligeramente más lenta, no más rápida.

### Contar subconjuntos de un conjunto de $n$ elementos

```{code-cell}
#include <iostream>
using namespace std;

long long contar_subconjuntos(int n) {
    if (n == 0) { return 1; }
    return contar_subconjuntos(n - 1) + contar_subconjuntos(n - 1);
}

int main_demo6() {
    for (int n = 0; n <= 15; ++n) {
        cout << "contar_subconjuntos(" << n << ") = " << contar_subconjuntos(n) << endl;
    }
    return 0;
}

main_demo6();
```

Este algoritmo cuenta, de una forma deliberadamente ineficiente, el número
de subconjuntos de un conjunto de $n$ elementos: en vez de calcular
directamente $2^n$, hace dos llamadas recursivas sobre $n-1$ (que
representan, conceptualmente, "excluir o incluir" el elemento $n$-ésimo)
y sencillamente las suma. Antes de analizarlo formalmente, podemos dar una
**cota inferior razonable** con un argumento directo: como el algoritmo
recorre, en cierto sentido, un subconjunto por cada hoja del árbol de
llamadas recursivas, y hay exactamente $2^n$ subconjuntos posibles de un
conjunto de tamaño $n$, es razonable esperar que el algoritmo sea
$\Omega(2^n)$.

Veámoslo formalmente. La función de tiempo es
$t(n)=2t(n-1)+C$, con caso base $t(0)=D$: exactamente la familia
$t(n)=at(n-b)+C$ con $a=2$, $b=1$. Como $a=2>1$, el teorema nos da
directamente el orden exacto (no solo la cota inferior):

$$t(n)\in\Theta\!\left(2^{n/1}\right)=\Theta(2^n),$$

confirmando —y precisando— la intuición anterior: el algoritmo no es solo
$\Omega(2^n)$, sino exactamente $\Theta(2^n)$, como muestran también los
valores impresos por el programa (que, en efecto, se duplican en cada
paso de $n$).

### Cota de Strassen

El algoritmo de Strassen multiplica matrices $n\times n$ con un tiempo
$t(n)$ que admite, para $n$ suficientemente grande, la cota superior

$$
s(n) =
\begin{cases}
D, & n \le n_0, \\
7\cdot s(\lceil n/2\rceil) + f(n), & n > n_0,
\end{cases}
\qquad \text{con } f(n)\in\Theta(n^2).
$$

A diferencia de los ejercicios anteriores, esta vez no se nos da el
algoritmo de Strassen completo (su descripción está fuera del alcance de
este tema), sino solo la recurrencia que acota su coste. Aun así, podemos
comprobar numéricamente cómo se comporta esa cota simulando directamente
la recurrencia $s(n)$ en C++, sin necesidad de implementar el algoritmo
real:

```{code-cell}
#include <iostream>
#include <cmath>
using namespace std;

// Simula la recurrencia s(n) = 7 s(ceil(n/2)) + n^2, con caso base s(n)=1 para n<=1
double s(int n) {
    if (n <= 1) return 1.0;
    int mitad = (n + 1) / 2;   // = ceil(n/2) para enteros positivos
    return 7.0 * s(mitad) + static_cast<double>(n) * n;
}

int main_demo7() {
    for (int k = 1; k <= 10; ++k) {
        int n = 1 << k;   // n = 2^k
        double coste = s(n);
        double n_log27 = pow(n, log2(7.0));
        double n_cubo = pow(n, 3.0);
        cout << "n=" << n
             << "\ts(n)=" << coste
             << "\ts(n)/n^log2(7)=" << coste / n_log27
             << "\ts(n)/n^3=" << coste / n_cubo
             << endl;
    }
    return 0;
}

main_demo7();
```

Asumamos primero $n=2^k$. La recurrencia $s(n)=7s(n/2)+f(n)$ con
$f(n)\in\Theta(n^2)$ encaja directamente en el teorema maestro con $a=7$,
$b=2$, $c=2$. Como $\log_2 7 \approx 2.807 > 2 = c$, estamos en el caso 1,
así que $s(n)\in\Theta\!\left(n^{\log_2 7}\mid n=2^k\right)$. Los números impresos por el programa lo confirman: la
columna `s(n)/n^log2(7)` se estabiliza en torno a una constante a medida
que $n$ crece (en vez de crecer o decrecer sin límite), justo lo que
predice pertenecer a $\Theta(n^{\log_2 7})$; en cambio `s(n)/n^3` decrece
hacia 0, mostrando que $s(n)$ crece más despacio que $n^3$.

Pero lo que nos interesa es el orden de $s(n)$ para **todo** $n$, no el
condicionado. ¿Se puede eliminar la condición $n=2^k$? Sí, de nuevo por el
teorema de eliminación de la condición: la función
$n^{\log_2 7}$ es no decreciente y de crecimiento suave, porque
$(2n)^{\log_2 7} = 2^{\log_2 7} n^{\log_2 7} = 7\, n^{\log_2 7} \in
\Theta(n^{\log_2 7})$. Concluimos que
$s(n)\in\Theta\!\left(n^{\log_2 7}\right)$ para todo $n$.

De aquí se sigue que la $O$ del algoritmo de Strassen (que $s(n)$ acota
superiormente) es $O\!\left(n^{\log_2 7}\right)\approx O(n^{2.807})$. Y
comparándolo con el algoritmo iterativo de producto de matrices, que
vimos al principio del tema y que es $\Theta(n^3)$, Strassen es
efectivamente **asintóticamente mejor**, ya que $\log_2 7\approx2.807 <
3$: para $n$ suficientemente grande, el algoritmo de Strassen requiere
menos tiempo que el producto de matrices "de libro".
