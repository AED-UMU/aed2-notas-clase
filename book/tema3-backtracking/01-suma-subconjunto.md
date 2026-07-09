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

# Suma del subconjunto

Vamos a aplicar la metodología general del capítulo anterior a un primer
problema concreto, sencillo de enunciar pero suficiente para ilustrar
todos los ingredientes de backtracking: representación de la solución,
esquema genérico, instanciación, optimización y análisis de tiempo.

```{admonition} Descripción del problema
:class: note
Dado un conjunto de números $A$, encontrar un subconjunto de $A$ (si
existe) cuyos elementos sumen exactamente $M$. Por ejemplo, para

$$A=\{13, 11, 7\}, \quad M=20$$

el subconjunto $\{13,7\}$ suma $20$, así que es una solución válida. En
cambio, para

$$A=\{13, 11, 7\}, \quad M=8$$

no existe ningún subconjunto de $A$ que sume $8$: no hay solución.
```

Es importante notar que se trata de un problema de **decisión**: nos
basta con encontrar *un* subconjunto que sume $M$ (o determinar que no
existe ninguno); no se pide encontrar todos los subconjuntos posibles ni
optimizar ninguna cantidad. Más adelante en este mismo capítulo veremos
cómo adaptar la solución a la variante de *enumeración*, en la que sí se
piden todos los subconjuntos válidos.

## Aplicando la metodología: representación

Supongamos los elementos de $A=\{a_0,\dots,a_{n-1}\}$ numerados de $0$ a
$n-1$, y sea $M$ el número que queremos sumar. El primer paso, como ya
vimos, es definir la tupla solución $s$ que contiene las decisiones —y,
como consecuencia inmediata, queda determinada la forma del árbol—.

Aquí la decisión en cada posición $i$ es binaria: o se coge el elemento
$a_i$, o no se coge. Definimos entonces

$$s=(x_0,\dots,x_{n-1}), \qquad x_i = \begin{cases}1 & \text{si se coge } a_i\\ 0 & \text{si no se coge } a_i\end{cases}$$

lo que da lugar, tal y como anticipamos en el capítulo anterior, a un
**árbol binario**. Inicializamos toda la tupla a $-1$:
$s_0=(-1,\dots,-1)$, donde, en este contexto, el valor $-1$ significa
que el elemento $a_i$ todavía no ha sido investigado (ni se ha decidido
cogerlo ni se ha decidido descartarlo).

## El esquema de decisión

Al ser un problema de decisión, en lugar de guardar una solución óptima
`(voa, soa)` como en el esquema de optimización del capítulo anterior,
nos basta con devolver la primera solución que encontremos —o `nullopt`
si el árbol se agota sin encontrar ninguna—. El esquema genérico para
problemas de decisión es:

```cpp
// esquema general, no compila por sí solo (backtracking de decisión)
using Solucion = optional<vector<int>>;
Solucion backtracking_decision() {
    int nivel = 0;
    vector<int> s = s_0;
    while (nivel != -1) {
        generar(nivel, s);
        if (solucion(nivel, s)) { return s; }
        if (criterio(nivel, s)) { ++nivel; }
        else {
            while (nivel >= 0 && !masHermanos(nivel, s)) { retroceder(nivel, s); }
        }
    }
    return nullopt;
}
```

La estructura es idéntica a la del esquema de optimización que vimos
antes —los mismos cuatro pasos: generar, comprobar si es solución,
decidir si se sigue bajando, o retroceder si no—, salvo que en cuanto
`solucion` es cierta, terminamos inmediatamente devolviendo esa tupla, en
lugar de compararla con una mejor solución conocida y seguir buscando.

## Instanciación para la suma del subconjunto (sin optimizar)

Rellenamos ahora `generar`, `solucion`, `criterio`, `masHermanos` y
`retroceder` para nuestro problema concreto. En esta primera versión,
`solucion` y `criterio` recalculan la suma de los elementos cogidos
recorriendo la tupla parcial cada vez que se les llama:

```{code-cell}
#include <iostream>
#include <vector>
#include <optional>
using namespace std;

bool masHermanos(int nivel, const vector<int>& s) {
    return s[nivel] == 0;
}
void generar(int nivel, vector<int>& s) {
    ++s[nivel];
}
void retroceder(int& nivel, vector<int>& s) {
    s[nivel] = -1;
    --nivel;
}
bool solucion(int nivel, const vector<int>& s, const vector<int>& A, int M) {
    if (nivel != (int)A.size() - 1) return false;
    int suma = 0;
    for (int i = 0; i < (int)A.size(); ++i)
        if (s[i] == 1) suma += A[i];
    return suma == M;
}
bool criterio(int nivel, const vector<int>& s, const vector<int>& A, int M) {
    int suma = 0;
    for (int i = 0; i <= nivel; ++i)
        if (s[i] == 1) suma += A[i];
    return suma <= M && nivel < (int)A.size() - 1;
}

using Solucion = optional<vector<int>>;
Solucion subset_sum_bt(const vector<int>& A, int M) {
    if (A.empty()) return nullopt;
    vector<int> s(A.size(), -1);
    int nivel = 0;
    while (nivel != -1) {
        // 1) generar un hermano en el nivel actual
        generar(nivel, s);
        // 2) si he encontrado solución termino
        if (solucion(nivel, s, A, M)) {
            return s;
        }
        // 3) si puedo llegar a solución bajando
        if (criterio(nivel, s, A, M)) {
            ++nivel;
        } else {
            // 4) retroceder hasta encontrar nodo con más hermanos
            while (nivel >= 0 && !masHermanos(nivel, s)) {
                retroceder(nivel, s);
            }
        }
    }
    return nullopt;
}

void mostrar(const vector<int>& A, const Solucion& s) {
    if (!s) { cout << "sin solucion" << endl; return; }
    cout << "{ ";
    for (size_t i = 0; i < A.size(); ++i)
        if ((*s)[i] == 1) cout << A[i] << " ";
    cout << "}" << endl;
}

int main_demo1() {
    vector<int> A = {13, 11, 7};

    cout << "A = {13, 11, 7}, M = 20 -> ";
    mostrar(A, subset_sum_bt(A, 20));

    cout << "A = {13, 11, 7}, M = 8 -> ";
    mostrar(A, subset_sum_bt(A, 8));

    return 0;
}

main_demo1();
```

El resultado coincide con lo que anticipábamos en el enunciado: para
$M=20$ el algoritmo encuentra el subconjunto $\{13,7\}$ (o, dependiendo
del orden de exploración, cualquier otro subconjunto válido si hubiera
más de uno; en este caso es el único), y para $M=8$ agota todo el árbol
sin encontrar solución.

Fijémonos en el papel que juega cada función. `generar` simplemente
incrementa `s[nivel]`, que pasa de $-1$ (sin explorar) a $0$ (no coger) y
de $0$ a $1$ (coger): son las dos ramas del árbol binario en ese nivel.
`masHermanos` decide si queda la rama "coger" por explorar tras haber
probado "no coger" (`s[nivel]==0`). `retroceder` simplemente deshace la
decisión, volviendo a $-1$ y bajando el nivel. `solucion` comprueba que
hemos decidido sobre todos los elementos (`nivel` es el último) y que la
suma de los cogidos es exactamente $M$. `criterio`, la función que
decide si merece la pena seguir bajando, comprueba dos cosas: que
todavía quedan elementos por decidir, y que la suma parcial no ha
superado ya a $M$ —esta segunda comprobación es una primera forma de
poda: si ya nos hemos pasado de $M$, no tiene sentido seguir añadiendo
elementos positivos, porque la suma solo puede crecer—.

## Optimización: llevar la suma como variable auxiliar

El inconveniente de la versión anterior es que tanto `solucion` como
`criterio` recorren, cada vez que se les llama, un tramo de la tupla `s`
para recalcular la suma desde cero. Como estas dos funciones se llaman en
*cada* nodo del árbol, y el recorrido que hacen es de tamaño
proporcional al `nivel` en el que nos encontramos, este recálculo
constante es un desperdicio: la suma de los elementos cogidos hasta el
nivel actual no cambia bruscamente de un nodo a otro, sino que solo se ve
afectada por la última decisión tomada. Podemos llevar esa suma en una
variable auxiliar `sum` que se actualiza incrementalmente en `generar` (cuando
se pasa de no coger a coger un elemento) y se deshace en `retroceder`
(cuando se abandona la decisión de cogerlo):

```{code-cell}
// masHermanos, using Solucion y mostrar ya quedaron definidos en la
// celda anterior y siguen vivos en la sesion: no hace falta repetirlos.
void generar(int nivel, vector<int>& s, int& sum, const vector<int>& A) {
    int oldValue = s[nivel];
    ++s[nivel];
    // si pasa de 0 a 1, sumamos el valor correspondiente
    if (oldValue == 0 && s[nivel] == 1) {
        sum += A[nivel];
    }
}
void retroceder(int& nivel, vector<int>& s, int& sum, const vector<int>& A) {
    // si el nivel actual es 1, tenemos que restar sum al deshacer
    if (s[nivel] == 1) {
        sum -= A[nivel];
    }
    s[nivel] = -1;
    --nivel;
}
bool solucion(int nivel, int sum, int M, int size) {
    if (nivel != size - 1) return false;
    return sum == M;
}
bool criterio(int nivel, int sum, int M, int size) {
    return sum <= M && nivel < size - 1;
}

Solucion subset_sum_bt_optimizado(const vector<int>& A, int M) {
    if (A.empty()) return nullopt;
    vector<int> s(A.size(), -1);
    int nivel = 0;
    int sum = 0; // suma actual
    while (nivel != -1) {
        // 1) generar un hermano en el nivel actual
        generar(nivel, s, sum, A);
        // 2) si he encontrado solución termino
        if (solucion(nivel, sum, M, A.size())) {
            return s;
        }
        // 3) si puedo llegar a solución bajando
        if (criterio(nivel, sum, M, A.size())) {
            ++nivel;
        } else {
            // 4) retroceder hasta encontrar nodo con más hermanos
            while (nivel >= 0 && !masHermanos(nivel, s)) {
                retroceder(nivel, s, sum, A);
            }
        }
    }
    return nullopt;
}

int main_demo2() {
    vector<int> A = {13, 11, 7};

    cout << "A = {13, 11, 7}, M = 20 -> ";
    mostrar(A, subset_sum_bt_optimizado(A, 20));

    cout << "A = {13, 11, 7}, M = 8 -> ";
    mostrar(A, subset_sum_bt_optimizado(A, 8));

    return 0;
}

main_demo2();
```

El resultado es, por supuesto, el mismo que antes; lo único que cambia
es la eficiencia con la que se calcula en cada nodo.

## Análisis del tiempo en el peor caso

En el peor caso —cuando no hay solución, o cuando la solución se
encuentra explorando prácticamente todo el árbol— backtracking recorre
el árbol binario completo de $n$ niveles. Con la variable auxiliar `sum`,
cada una de las funciones `generar`, `retroceder`, `criterio` y
`solucion` hace un trabajo $\Theta(1)$ en cada nodo (ya no hay ningún
bucle que dependa de `nivel`), así que el trabajo por nodo es
$\Theta(1)$. Como el árbol binario completo de $n$ niveles tiene
$\Theta(2^n)$ nodos, el tiempo total en el peor caso es

$$t_M(n) \in \Theta(2^n).$$

Merece la pena comparar esto con la versión sin optimizar: allí,
`solucion` y `criterio` hacían un recorrido de tamaño $\Theta(\text{nivel})$
en cada nodo, así que el trabajo por nodo no era constante sino, en el
peor caso, $\Theta(n)$; multiplicado por los $\Theta(2^n)$ nodos del
árbol, el tiempo total en el peor caso era $\Theta(n2^n)$. La variable
auxiliar `sum`, por tanto, no cambia el número de nodos que se visitan
—sigue siendo, en el peor caso, el árbol completo—, pero sí reduce el
trabajo por nodo de $\Theta(n)$ a $\Theta(1)$, bajando el tiempo total de
$\Theta(n2^n)$ a $\Theta(2^n)$.

Es importante no confundir esta optimización con la poda que ya
introdujimos en `criterio` (`sum <= M`): esa poda evita, en la práctica,
descender por ramas donde la suma parcial ya ha superado a $M$ (y por
tanto no puede llevar a ninguna solución, ya que los elementos de $A$ son
positivos), lo cual reduce el número de nodos *visitados en promedio*,
pero **no cambia el peor caso**: en el peor caso —por ejemplo, cuando
$M$ es mayor que la suma de todos los elementos de $A$, de modo que la
poda nunca se activa— seguimos recorriendo los $\Theta(2^n)$ nodos del
árbol completo. Volveremos sobre esta distinción, entre optimizar el
trabajo por nodo y podar el número de nodos visitados, con más
generalidad en el próximo capítulo.

## La variante de enumeración

Hasta ahora hemos resuelto el problema de *decisión*: encontrar un
subconjunto que sume $M$, o determinar que no existe ninguno. Si en
cambio quisiéramos encontrar **todos** los subconjuntos de $A$ que suman
$M$, estaríamos ante un problema de *enumeración*. El cambio respecto al
esquema de decisión es mínimo: en lugar de devolver la tupla en cuanto
`solucion` es cierta, la guardamos en una lista de soluciones y
continuamos la búsqueda (sin devolver ni terminar) hasta agotar el
árbol:

```{code-cell}
// masHermanos, generar, retroceder, solucion y criterio (las versiones
// con la suma auxiliar) ya quedaron definidas en la celda anterior y
// siguen vivas en la sesion: reutilizamos exactamente las mismas.
using Soluciones = vector<vector<int>>;
Soluciones subset_sum_bt_enumeracion(const vector<int>& A, int M) {
    Soluciones soluciones;
    if (A.empty()) return soluciones;
    vector<int> s(A.size(), -1);
    int nivel = 0;
    int sum = 0; // suma actual

    while (nivel != -1) {
        // 1) generar un hermano en el nivel actual
        generar(nivel, s, sum, A);
        // 2) si he encontrado solución, la guardamos y continuamos
        if (solucion(nivel, sum, M, A.size())) {
            soluciones.push_back(s);
        }
        // 3) si puedo llegar a solución bajando
        if (criterio(nivel, sum, M, A.size())) {
            ++nivel;
        } else {
            // 4) retroceder hasta encontrar nodo con más hermanos
            while (nivel >= 0 && !masHermanos(nivel, s)) {
                retroceder(nivel, s, sum, A);
            }
        }
    }
    return soluciones;
}

int main_demo3() {
    // Con repetidos, para que haya más de una forma de sumar 20
    vector<int> A = {13, 11, 7, 9, 2};
    int M = 20;

    Soluciones todas = subset_sum_bt_enumeracion(A, M);
    cout << "Subconjuntos de {13,11,7,9,2} que suman 20:" << endl;
    for (const auto& s : todas) {
        cout << "  { ";
        for (size_t i = 0; i < A.size(); ++i)
            if (s[i] == 1) cout << A[i] << " ";
        cout << "}" << endl;
    }
    cout << "Total: " << todas.size() << " solucion(es)" << endl;
    return 0;
}

main_demo3();
```

Nótese que, salvo por guardar en lugar de devolver, `generar`,
`retroceder`, `criterio` y `solucion` son exactamente las mismas
funciones que en el problema de decisión: el cambio de "decisión" a
"enumeración" afecta únicamente a lo que se hace en el paso 2 del
esquema general, no a la lógica de recorrido del árbol.

## Una presentación alternativa: versión recursiva

El mismo algoritmo se puede escribir también de forma recursiva, sin
necesidad del bucle explícito ni de las variables `nivel` y `s` que lleva
el esquema iterativo. Esta forma resulta muy natural para la suma del
subconjunto, expresando en cada llamada la disyuntiva "incluir o
excluir" el elemento actual:

```{code-cell}
#include <iostream>
#include <vector>
using namespace std;

bool encontrarSuma(const vector<int>& A, int M, int indice, vector<int>& actual) {
    // Caso base 1: si el objetivo es 0, hemos encontrado el subconjunto
    if (M == 0) {
        return true;
    }
    // Caso base 2: si nos pasamos del objetivo o nos quedamos sin numeros
    if (indice >= (int)A.size() || M < 0) {
        return false;
    }

    // INCLUIR el elemento actual A[indice]
    actual.push_back(A[indice]);
    if (encontrarSuma(A, M - A[indice], indice + 1, actual)) {
        return true;
    }

    // backtrack
    actual.pop_back();

    // EXCLUIR el elemento actual e intentar con el siguiente
    return encontrarSuma(A, M, indice + 1, actual);
}

int main_demo4() {
    vector<int> A = {13, 11, 7};
    vector<int> actual;

    if (encontrarSuma(A, 20, 0, actual)) {
        cout << "M=20 -> { ";
        for (int x : actual) cout << x << " ";
        cout << "}" << endl;
    } else {
        cout << "M=20 -> sin solucion" << endl;
    }

    actual.clear();
    if (encontrarSuma(A, 8, 0, actual)) {
        cout << "M=8 -> { ";
        for (int x : actual) cout << x << " ";
        cout << "}" << endl;
    } else {
        cout << "M=8 -> sin solucion" << endl;
    }

    return 0;
}

main_demo4();
```

Cada llamada a `encontrarSuma` intenta primero **incluir** el elemento
actual (llamando recursivamente con el objetivo reducido en `A[indice]`
y avanzando al siguiente índice); si por ese camino no se encuentra
solución, se deshace la inclusión (`actual.pop_back()` — este es el
"retroceso" de esta versión recursiva) y se intenta **excluir** el
elemento actual, avanzando al siguiente índice sin modificar el
objetivo. Los dos casos base recogen, respectivamente, el éxito (ya
hemos alcanzado exactamente $M$) y el fracaso (nos hemos quedado sin
elementos o nos hemos pasado del objetivo). Esta es simplemente otra
manera de recorrer el mismo árbol binario implícito que recorría la
versión iterativa, delegando en la pila de llamadas recursivas el papel
que allí jugaban explícitamente `nivel` y el bucle de retroceso. Su
análisis de tiempo en el peor caso lleva a la misma conclusión: cada
llamada, en el peor caso, genera dos llamadas recursivas sobre una
entrada de un elemento menos, más un coste constante, de modo que

$$t(n) = 2t(n-1) + C \in \Theta(2^n),$$

el mismo orden que obtuvimos con la versión iterativa optimizada.

## Para terminar: suma del subconjunto con fracciones discretas

Como cierre de este capítulo, planteamos una variante del problema que
se puede resolver con las mismas ideas, pero que exige revisar el primer
paso de la metodología: la forma de la tupla solución. Supongamos ahora
que, dado $A=\{a_1,\dots,a_n\}$, se permite coger cada elemento *entero*,
*a la mitad*, o *no cogerlo*, buscando una selección $x_i \in
\{0,\tfrac12,1\}$ tal que

$$\sum_{i=1}^{n} x_i a_i = M.$$

Por ejemplo, para $A=\{13,11,7\}$ y $M=22$, una solución posible es

$$13\cdot 1 + 11\cdot \tfrac12 + 7\cdot \tfrac12 = 13 + 5{,}5 + 3{,}5 = 22.$$

Para adaptar la metodología que hemos desarrollado en este capítulo a
esta variante basta con revisar, en orden, los mismos pasos de siempre.
Primero, la forma de $s$: ya no nos sirve una tupla binaria, porque cada
$x_i$ tiene ahora *tres* valores posibles en lugar de dos; es natural
representar $x_i \in \{0,1,2\}$ (por ejemplo, $0$ para "no cogerlo", $1$
para "cogerlo a la mitad" y $2$ para "cogerlo entero"), lo que convierte
el árbol implícito de binario en **ternario** —un caso particular de
árbol $k$-ario con $k=3$—. Segundo, el esquema: seguimos ante un
problema de decisión (nos basta con una solución), así que reutilizamos
el mismo `backtracking_decision` de este capítulo sin cambios. Tercero,
adaptar las funciones genéricas: `generar` ahora recorre tres
posibilidades en lugar de dos (y, si se lleva la suma como variable
auxiliar, hay que sumar $a_i$, $a_i/2$ o nada según el nuevo valor de
`s[nivel]`); `masHermanos` comprueba si `s[nivel] < 2` en lugar de
`s[nivel] == 0`; y `solucion` y `criterio` se adaptan de forma
prácticamente literal, sin más cambio que trabajar con sumas
potencialmente no enteras (por ejemplo, usando `double` en lugar de
`int` para la suma acumulada, o bien trabajando con el doble de cada
valor para mantener aritmética entera). El resto de la lógica —recorrido
en profundidad, poda cuando la suma parcial supera a $M$, retroceso al
agotar las tres alternativas de un nivel— es exactamente la misma que ya
hemos visto, y se deja como ejercicio terminar de escribir el código
siguiendo este esquema.
