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

# Bellman-Ford en un DAG

El problema del recorrido por Manhattan tenía una estructura muy
particular: un grafo con forma de rejilla, en el que solo se podía
avanzar hacia abajo o hacia la derecha. El problema que vamos a ver ahora
es, en el fondo, un pariente cercano —comparte la misma idea de
recurrencia—, pero generalizado a un **DAG (grafo acíclico dirigido)**
cualquiera, y en lugar de maximizar un beneficio vamos a *minimizar* una
distancia. Concretamente: dado un DAG $G=(V,E)$ con pesos positivos en
las aristas y un nodo origen $s$, queremos calcular el camino mínimo
desde $s$ hasta todos los demás nodos del grafo.

```{figure} figures/bellman_ejemplo.png
:width: 55%
:alt: Grafo de ejemplo para Bellman-Ford en un DAG
El grafo de ejemplo que usaremos en todo el capítulo: un DAG con cinco
nodos, $0,\dots,4$, y pesos positivos en las aristas.
```

Vamos a trabajar con el mismo grafo de ejemplo en todo el capítulo, y lo
codificamos, no como una lista de adyacencia "hacia adelante" (que sería
la forma habitual), sino como una lista de **aristas incidentes**: para
cada nodo $v$, `G[v]` contiene la lista de pares $(u,w)$ tales que existe
una arista $u\to v$ de peso $w$. Esta elección de codificación no es
casual: es justo la que necesitaremos para plantear la recurrencia,
porque para calcular la distancia mínima hasta $v$ lo natural es mirar
"hacia atrás", a los nodos desde los que se puede llegar a $v$ directamente.

```cpp
// G[v] contiene la lista de aristas incidentes en v:
// cada par es (u, w), donde hay una arista u -> v de peso w
map<int, vector<pair<int,int>>> G = {
    {0, {}},
    {1, {{0, 4}, {2, 1}}},
    {2, {{0, 1}}},
    {3, {{1, 1}, {2, 3}, {4, 1}}},
    {4, {}}
};
```

## La ecuación de recurrencia

Definimos $\delta(s,v)$ como el peso del camino mínimo de $s$ a $v$. La
idea para encontrar la recurrencia es exactamente la misma que en
Manhattan —solo que ahora, en lugar de preguntarnos "¿cómo he podido
llegar a la casilla $(i,j)$?", nos preguntamos "¿cómo he podido llegar al
nodo $v$?"—: cualquier camino mínimo hasta $v$ tiene que llegar por
alguna de las aristas incidentes $(u,v)\in E$, y entre todas esas
opciones, la óptima es la que minimiza el coste total de llegar hasta
$u$ más el peso de cruzar la arista $(u,v)$. Esto da

$$\delta(s,v) = \min_{(u,v)\in E}\{\delta(s,u) + w(u,v)\}.$$

Los casos base son, de nuevo, muy parecidos a los de Manhattan:

- Si $v=s$, ya estamos en el origen, así que $\delta(s,v)=0$.
- Si $v\neq s$ y $v$ no tiene ninguna arista incidente (es decir,
  `G[v]` está vacío), entonces no hay ninguna manera de llegar a $v$
  desde $s$: $\delta(s,v)=\infty$.

A diferencia de la mochila y de Manhattan, para este problema el material
original solo desarrolla la versión con memoización —no hay una versión
ascendente—. La razón es sencilla: para rellenar una tabla ascendente
necesitamos un orden topológico de los subproblemas, y aquí ese orden
topológico coincide con un orden topológico del propio DAG $G$. Mientras
que en Manhattan ese orden era evidente a simple vista (filas de arriba
a abajo, columnas de izquierda a derecha), en un DAG arbitrario
encontrar un orden topológico requiere un algoritmo dedicado, que se
puede calcular en tiempo $O(V+E)$ pero que queda fuera del alcance de
este capítulo. La memoización, en cambio, no necesita conocer ese orden
de antemano: la propia recursión, al pedir cada subproblema bajo demanda,
lo va descubriendo sobre la marcha. Por eso, en este problema, la
memoización es la herramienta natural.

## Versión recursiva ingenua

Como siempre, empezamos por la traducción directa de la recurrencia a
código recursivo, sin memoización:

```{code-cell}
#include <iostream>
#include <vector>
#include <map>
#include <limits>
using namespace std;

int bf_recursivo_aux(map<int, vector<pair<int,int>>>& G, int s, int v) {
    if (s == v) {
        return 0;
    } else if (G[v].size() == 0) {
        return numeric_limits<int>::max();
    } else {
        int m = numeric_limits<int>::max();
        for (auto [u, w] : G[v]) {
            int sub = bf_recursivo_aux(G, s, u);
            if (sub != numeric_limits<int>::max()) {
                m = min(m, sub + w);
            }
        }
        return m;
    }
}

vector<int> bf_recursivo(map<int, vector<pair<int,int>>>& G, int s) {
    vector<int> resultado(G.size(), -1);
    for (auto const& [v, _] : G) {
        resultado[v] = bf_recursivo_aux(G, s, v);
    }
    return resultado;
}

int main_demo1() {
    map<int, vector<pair<int,int>>> G = {
        {0, {}},
        {1, {{0, 4}, {2, 1}}},
        {2, {{0, 1}}},
        {3, {{1, 1}, {2, 3}, {4, 1}}},
        {4, {}}
    };

    vector<int> resultado = bf_recursivo(G, 0);
    cout << "Distancias desde 0 (recursivo ingenuo): ";
    for (size_t i = 0; i < resultado.size(); i++) {
        if (resultado[i] == numeric_limits<int>::max()) cout << "inf ";
        else cout << resultado[i] << " ";
    }
    cout << endl;
    return 0;
}

main_demo1();
```

El resultado, `{0, 2, 1, 3, inf}`, nos da la distancia mínima desde el
nodo $0$ a cada uno de los nodos $0,1,2,3,4$: nótese que el nodo $4$ es
inalcanzable desde $0$ (no hay ningún camino dirigido de $0$ a $4$ en
este grafo), de ahí el $\infty$. Igual que en los ejemplos anteriores,
esta versión recursiva recalcula subproblemas repetidos —por ejemplo,
tanto $\delta(0,3)$ como $\delta(0,1)$ necesitan, indirectamente,
$\delta(0,2)$ más de una vez, cuando el grafo tiene aristas compartidas
entre varios caminos— y su tiempo de ejecución puede crecer de forma
exponencial en grafos con suficiente solapamiento entre caminos.

## Programación dinámica con memoización

Añadimos memoización con la estructura habitual: una caché `memo`
indexada ahora simplemente por el nodo `v` (ya no hace falta indexar por
pares, porque aquí el único parámetro variable del subproblema es el
nodo).

```{code-cell}
#include <iostream>
#include <vector>
#include <map>
#include <limits>
using namespace std;

int bf_recursivo_aux_memo(map<int, vector<pair<int,int>>>& G, int s, int v, map<int,int>& memo) {
    if (memo.count(v)) {
        return memo[v];
    }
    int m;
    if (s == v) {
        m = 0;
    } else if (G[v].size() == 0) {
        m = numeric_limits<int>::max();
    } else {
        m = numeric_limits<int>::max();
        for (auto [u, w] : G[v]) {
            int sub = bf_recursivo_aux_memo(G, s, u, memo);
            if (sub != numeric_limits<int>::max()) {
                m = min(m, sub + w);
            }
        }
    }
    memo[v] = m;
    return m;
}

map<int,int> bf_recursivo_memo(map<int, vector<pair<int,int>>>& G, int s) {
    map<int,int> memo;
    for (auto const& [v, _] : G) {
        bf_recursivo_aux_memo(G, s, v, memo);
    }
    return memo;
}

int main_demo2() {
    map<int, vector<pair<int,int>>> G = {
        {0, {}},
        {1, {{0, 4}, {2, 1}}},
        {2, {{0, 1}}},
        {3, {{1, 1}, {2, 3}, {4, 1}}},
        {4, {}}
    };

    map<int,int> memo = bf_recursivo_memo(G, 0);
    cout << "Distancias desde 0 (memoizado): ";
    for (auto [v, d] : memo) {
        cout << v << ":";
        if (d == numeric_limits<int>::max()) cout << "inf ";
        else cout << d << " ";
    }
    cout << endl;
    return 0;
}

main_demo2();
```

El resultado es el mismo que antes, `{0: 0, 1: 2, 2: 1, 3: 3, 4: inf}`,
pero calculado sin recalcular ningún subproblema más de una vez.

### Un análisis de tiempo distinto a los anteriores

¿Qué orden tiene esta versión? Aquí es donde este problema se separa de
todos los anteriores. Hasta ahora, siempre hemos podido aplicar la
fórmula

$$\#\text{subproblemas distintos} \times \text{tiempo}/\text{subproblema}$$

apoyándonos en que el tiempo no recursivo por subproblema era constante.
Pero en Bellman-Ford eso ya no es cierto: mirando la recurrencia

$$\delta(s,v) = \min_{(u,v)\in E}\{\delta(s,u) + w(u,v)\},$$

el trabajo no recursivo necesario para resolver el subproblema
correspondiente al nodo $v$ consiste en recorrer *todas* las aristas
incidentes en $v$ (el bucle `for (auto [u, w] : G[v])`), así que ese
trabajo depende del grado de entrada de $v$, no es una constante fija
igual para todos los nodos. Formalmente, el trabajo no recursivo para el
subproblema $v$ es

$$C \cdot \text{in\_degree}(v) + C',$$

para ciertas constantes $C$ y $C'$ (el término $C'$ recoge el coste fijo
de las comparaciones de los casos base, independiente del grado). Como el
número de subproblemas distintos es igual al número de nodos $|V|$,
podemos calcular el tiempo total sumando ese trabajo sobre todos los
nodos:

$$
\sum_{v\in V}\bigl[C\cdot\text{in\_degree}(v) + C'\bigr]
= C\sum_{v\in V}\text{in\_degree}(v) + C'|V|
= C|E| + C'|V|,
$$

donde hemos usado que la suma de los grados de entrada de todos los
nodos de un grafo es, precisamente, el número total de aristas $|E|$. El
resultado, $C|E|+C'|V|$, es de orden $O(V+E)$: lineal en el tamaño del
grafo, igual que el algoritmo clásico de Bellman-Ford (y, de hecho,
también coincide con el orden habitual de recorrer un DAG mediante un
orden topológico). La lección importante de este análisis es que la
fórmula "número de subproblemas por tiempo constante" es un caso
particular, muy cómodo, pero no universal: cuando el trabajo no
recursivo varía de un subproblema a otro, hay que sumar explícitamente
ese trabajo sobre todos los subproblemas.

## Reconstruir el camino

La reconstrucción sigue la misma filosofía que en Manhattan: partimos
del nodo destino y, mirando el diccionario `memo` ya calculado, vamos
identificando en cada paso cuál de los predecesores es el que explica la
distancia mínima registrada.

Veámoslo con un ejemplo concreto. Sabemos, por la tabla `memo`
calculada arriba, que $\delta(0,3)=3$. El nodo $3$ tiene como
predecesores, según `G[3]`, a los nodos $1$ (peso $1$) y $2$ (peso $3$)
—dejamos de lado el nodo $4$ porque $\delta(0,4)=\infty$—. Comparamos:

$$3 = \min(\underbrace{2+1}_{\text{desde }1},\ \underbrace{1+3}_{\text{desde }2}),$$

y como la primera opción es la que da $3$, concluimos que el camino
mínimo llega a $3$ desde el nodo $1$. Repitiendo el mismo razonamiento en
el nodo $1$, y así sucesivamente hasta llegar al origen, reconstruimos el
camino completo.

```{code-cell}
#include <iostream>
#include <vector>
#include <map>
#include <limits>
#include <algorithm>
using namespace std;

// bf_recursivo_aux_memo y bf_recursivo_memo ya quedaron definidas en la
// celda anterior y siguen vivas en el entorno del cuaderno.

vector<int> reconstruir_memo(map<int, vector<pair<int,int>>>& G,
                             map<int,int>& memo,
                             int s,
                             int t) {

    if (memo[t] == numeric_limits<int>::max()) {
        return {}; // No hay camino
    }

    int nodo_actual = t;
    vector<int> camino = {nodo_actual};

    while (nodo_actual != s) {
        int valor = memo[nodo_actual];
        int siguiente = -1;

        for (auto [incidente, peso] : G[nodo_actual]) {
            if (memo[incidente] != numeric_limits<int>::max() &&
                valor == peso + memo[incidente]) {
                siguiente = incidente;
                break;
            }
        }

        camino.push_back(siguiente);
        nodo_actual = siguiente;
    }

    reverse(camino.begin(), camino.end());
    return camino;
}

int main_demo3() {
    map<int, vector<pair<int,int>>> G = {
        {0, {}},
        {1, {{0, 4}, {2, 1}}},
        {2, {{0, 1}}},
        {3, {{1, 1}, {2, 3}, {4, 1}}},
        {4, {}}
    };

    map<int,int> memo = bf_recursivo_memo(G, 0);

    cout << "Distancia minima de 0 a 3: " << memo[3] << endl;
    vector<int> camino = reconstruir_memo(G, memo, 0, 3);
    cout << "Camino: ";
    for (int v : camino) cout << v << " ";
    cout << endl;
    return 0;
}

main_demo3();
```

El camino reconstruido es $0 \to 2 \to 1 \to 3$, exactamente el que
predice el razonamiento manual: de $3$ viene de $1$, de $1$ viene de $2$
(porque $\delta(0,1)=2=\min(\delta(0,0)+4,\ \delta(0,2)+1)$ y la opción
ganadora es la segunda), y de $2$ viene directamente de $0$.

## ¿Por qué es imprescindible que el grafo sea acíclico?

Toda esta maquinaria depende de un supuesto que hemos dado por hecho
desde el principio: que $G$ es un DAG, es decir, que no tiene ciclos. Es
razonable preguntarse por qué esta condición es imprescindible, y no
simplemente una comodidad técnica. Veámoslo con el propio grafo de
ejemplo, pero imaginando que le añadimos una arista adicional que cierra
un ciclo.

```{figure} figures/cycle.png
:width: 45%
:alt: El mismo grafo de ejemplo con un ciclo añadido
Si el grafo tuviera un ciclo, la recurrencia $\delta(s,v) =
\min_{(u,v)\in E}\{\delta(s,u) + w(u,v)\}$ dejaría de tener sentido.
```

Supongamos que queremos calcular $\delta(0,3)$ y sigamos, paso a paso, la
cadena de dependencias que exige la recurrencia:

- Para calcular $\delta(0,3)$ necesitamos $\delta(0,1)$ y $\delta(0,4)$
  (los predecesores de $3$ en `G[3]`, junto con $\delta(0,2)$; nos fijamos
  en la parte que nos interesa).
- Para calcular $\delta(0,1)$ necesitamos $\delta(0,2)$ y $\delta(0,0)$
  (los predecesores de $1$).
- Para calcular $\delta(0,2)$, si existiera una arista adicional
  $3\to 2$, necesitaríamos $\delta(0,0)$ **y $\delta(0,3)$**. Pero
  $\delta(0,3)$ es precisamente el problema del que partimos: para
  resolverlo necesitamos resolverlo primero. Esto da lugar a una
  dependencia circular, y por tanto a una recursión infinita: la función
  recursiva nunca llegaría a un caso base por esta rama, porque cada
  intento de resolver $\delta(0,3)$ dispara, más abajo en la pila de
  llamadas, un nuevo intento de resolver $\delta(0,3)$.

La propiedad de subestructura óptima —la que en el capítulo anterior
identificamos como la que garantiza la corrección del algoritmo— exige
precisamente que la solución de un subproblema se pueda construir a
partir de soluciones de subproblemas *estrictamente más pequeños*, en
algún sentido bien fundado. En un DAG, "más pequeño" se puede entender
como "más cerca del origen en el orden topológico", y esa noción está
bien definida exactamente porque no hay ciclos. En un grafo con ciclos,
esa noción de "más pequeño" deja de tener sentido, la recurrencia deja de
estar bien fundada, y ni la memoización ni la PD ascendente pueden
aplicarse tal cual: haría falta una técnica distinta (el algoritmo de
Bellman-Ford clásico, del que este capítulo toma el nombre, está
diseñado precisamente para tolerar ciclos, siempre que no sean de peso
negativo, pero eso queda fuera del alcance de este tema).
