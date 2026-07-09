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

# Aproximaciones voraces

Hasta ahora, en cada problema de este tema hemos hecho el mismo trabajo
en dos fases: primero encontrar un criterio voraz razonable, y después
demostrar formalmente —verificando las tres condiciones del teorema del
algoritmo voraz— que ese criterio produce siempre la solución óptima. Esa
segunda fase no siempre es posible. Hay problemas para los que *ningún*
criterio voraz garantiza optimalidad, normalmente porque son
NP-completos: si un algoritmo voraz polinomial los resolviera siempre de
forma óptima, tendríamos un algoritmo polinomial para un problema
NP-completo, lo cual —hasta donde sabe hoy la comunidad de ciencias de la
computación— no puede ser.

Eso no significa que los algoritmos voraces sean inútiles en estos casos.
Significa que hay que rebajar la ambición: en lugar de exigir la solución
óptima, nos conformamos con una **heurística** —un algoritmo rápido que,
sin garantía de optimalidad, produce en la práctica soluciones
razonablemente buenas—. A este uso del enfoque voraz lo llamamos
**aproximación voraz**, y es el objeto de esta última sección del tema:
dos heurísticas voraces clásicas sobre problemas NP-completos (el
viajante y la coloración de grafos), y un tercer ejemplo, el recorrido
por Manhattan, que es pedagógicamente el más interesante de los tres
precisamente porque **no** es NP-completo —y aun así el enfoque voraz
falla, por una razón muy concreta y ya familiar—.

## El problema del viajante

```{admonition} Descripción del problema
:class: note
Tenemos un grafo completo no dirigido $G=(V,E)$, en el que cada arista
$e$ tiene un peso $w(e)$.

**Objetivo:** encontrar el ciclo hamiltoniano (un ciclo que visita todos
los vértices exactamente una vez y vuelve al punto de partida) de peso
mínimo.
```

```{figure} figures/grafo.png
:width: 55%
:alt: Grafo completo con pesos en las aristas para el problema del viajante
Un grafo completo con pesos en las aristas: el problema del viajante
busca el ciclo hamiltoniano de peso total mínimo.
```

Este problema es NP-completo: no se conoce ningún algoritmo que lo
resuelva de forma exacta en tiempo polinomial, y la fuerza bruta —probar
todas las permutaciones posibles de los vértices— tiene coste factorial.
Sin embargo, un criterio voraz muy simple da, en la práctica, una
solución razonablemente buena (aunque no garantizada como óptima).

```{admonition} Heurística voraz: vecino más cercano (1-NN)
:class: tip
Escoger un vértice inicial $v$ al azar. Mientras queden vértices sin
visitar: ir al vértice no visitado más cercano al vértice actual, y
añadirlo al recorrido. Cuando todos los vértices han sido visitados,
cerrar el ciclo volviendo al vértice inicial.
```

```{figure} figures/vorazv2.png
:width: 55%
:alt: Esquema general del algoritmo voraz instanciado para el vecino mas cercano
Instanciación del esquema general de un algoritmo voraz para la
heurística del vecino más cercano.
```

Instanciando el esquema general de un algoritmo voraz (visto en la
[introducción del tema](index.md)) para esta heurística:

- $S$ es la lista de vértices visitados, inicializada con un vértice
  escogido al azar.
- `generarCandidatos(S)` devuelve los vecinos del vértice actual (el
  último de $S$); como el grafo es completo, son todos los demás
  vértices.
- `seleccionar(C)` devuelve el vértice más cercano al actual.
- `factible(S, x)` devuelve `true` si $x$ todavía no ha sido visitado
  (no está en $S$).
- `insertar(S, x)` añade $x$ al final de $S$.
- `solución(S)` es cierto cuando todos los vértices ya han sido
  visitados.

```{code-cell}
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;

vector<int> generarCandidatos(const vector<int>& S, int n) {
    // vecinos del nodo actual: como el grafo es completo, son todos los demas
    vector<int> C;
    int actual = S.back();
    for (int v = 0; v < n; v++) if (v != actual) C.push_back(v);
    return C;
}
int seleccionar(vector<int>& C, const vector<vector<int>>& dist, int actual) {
    int mejorIdx = 0;
    for (size_t k = 1; k < C.size(); k++)
        if (dist[actual][C[k]] < dist[actual][C[mejorIdx]]) mejorIdx = k;
    int x = C[mejorIdx];
    C.erase(C.begin() + mejorIdx);
    return x;
}
bool factible(const vector<int>& S, int x) {
    return find(S.begin(), S.end(), x) == S.end();
}
void insertar(vector<int>& S, int x) { S.push_back(x); }
bool esSolucion(const vector<int>& S, int n) { return (int)S.size() == n; }

pair<vector<int>, int> caminoVoraz1NN(const vector<vector<int>>& dist, int inicio) {
    int n = dist.size();
    vector<int> S = {inicio};
    vector<int> C = generarCandidatos(S, n);
    while (!C.empty() && !esSolucion(S, n)) {
        int actual = S.back();
        int x = seleccionar(C, dist, actual);
        if (factible(S, x)) {
            insertar(S, x);
            C = generarCandidatos(S, n);
        }
    }
    int total = 0;
    for (int i = 0; i + 1 < n; i++) total += dist[S[i]][S[i + 1]];
    total += dist[S[n - 1]][S[0]]; // cerramos el ciclo hamiltoniano
    return {S, total};
}

int main_demo1() {
    // 5 ciudades, matriz de distancias simetrica
    vector<vector<int>> dist = {
        {0, 12, 10, 19,  8},
        {12,  0,  3,  7,  6},
        {10,  3,  0,  2, 20},
        {19,  7,  2,  0,  4},
        { 8,  6, 20,  4,  0}
    };
    auto [tour, total] = caminoVoraz1NN(dist, 0);

    cout << "Tour (1-NN): ";
    for (int v : tour) cout << v << " ";
    cout << "-> " << tour[0] << endl;
    cout << "Peso total del ciclo: " << total << endl;
    return 0;
}

main_demo1();
```

Partiendo del vértice $0$, el recorrido voraz visita los vértices en el
orden $0\to4\to3\to2\to1$ y cierra el ciclo volviendo a $0$, con un peso
total de $29$. Es fácil comprobar sobre la matriz de distancias que en
cada paso el algoritmo elige, en efecto, el vecino no visitado más
cercano: desde $0$, el más cercano es $4$ (distancia $8$); desde $4$, de
entre los no visitados ($1,2,3$), el más cercano es $3$ (distancia $4$);
desde $3$, de entre $\{1,2\}$, el más cercano es $2$ (distancia $2$); y
finalmente solo queda $1$. Nótese que **no** afirmamos que $29$ sea el
peso del ciclo óptimo —de hecho, para grafos pequeños como este se podría
comprobar por fuerza bruta si existe un ciclo mejor, y en general no
tiene por qué coincidir con el que encuentra 1-NN—. Esa es, precisamente,
la naturaleza de una heurística: no viene acompañada de una demostración
de optimalidad, sino solo de la promesa (informal, y sin garantía en el
peor caso) de que suele dar buenos resultados a un coste computacional
mucho menor que resolver el problema de forma exacta.

## Coloración de grafos

```{admonition} Descripción del problema
:class: note
Tenemos un grafo no dirigido $G=(V,E)$.

**Objetivo:** colorear los vértices del grafo usando el menor número
posible de colores, de forma que dos vértices adyacentes nunca tengan el
mismo color.
```

```{figure} figures/grafo2.png
:width: 55%
:alt: Grafo no dirigido para el problema de coloracion
Un grafo no dirigido: buscamos el mínimo número de colores con el que se
puede colorear de forma que ningún par de vértices adyacentes comparta
color (el número cromático del grafo).
```

Este problema también es NP-completo, y de nuevo un criterio voraz muy
simple da buenos resultados en la práctica sin garantía de optimalidad:

```{admonition} Heurística voraz: coloración greedy
:class: tip
Fijar un orden de los vértices. Recorrerlos en ese orden y, para cada
vértice $v$, asignarle el color más pequeño que no esté siendo usado ya
por ninguno de sus vecinos ya coloreados.
```

Lo interesante —y la razón por la que este algoritmo es solo una
heurística, no un algoritmo exacto— es que el número de colores que
termina usando depende del **orden** en que se recorren los vértices, y
ese número puede ser mucho mayor que el número cromático real del grafo
(el mínimo verdadero). El argumento general es el siguiente: dado
cualquier grafo bipartito (que, por definición, tiene número cromático
$2$, ya que sus vértices se pueden partir en dos grupos sin aristas
internas), siempre es posible construir un orden de recorrido
"adversario" que fuerza al algoritmo voraz a usar muchos más de $2$
colores —tantos como se quiera, en grafos suficientemente grandes—,
simplemente intercalando vértices de los dos grupos de manera que, en el
momento de colorear cada vértice, ya tenga vecinos coloreados con todos
los colores usados hasta el momento salvo uno nuevo.

Veámoslo con un ejemplo concreto y pequeño: el grafo bipartito con seis
vértices $a_0,a_1,a_2$ (un lado) y $b_0,b_1,b_2$ (el otro), con una
arista entre $a_i$ y $b_j$ siempre que $i\neq j$ (es decir, cada $a_i$
está conectado con los dos $b_j$ que no comparten su índice, pero no con
$b_i$). Este grafo es bipartito por construcción —todas sus aristas van
de un lado al otro—, así que su número cromático es exactamente $2$:
basta con dar un color a todos los $a_i$ y otro distinto a todos los
$b_j$.

```{code-cell}
#include <iostream>
#include <vector>
#include <set>
using namespace std;

vector<int> coloreoVoraz(const vector<vector<int>>& adj, const vector<int>& orden) {
    int n = adj.size();
    vector<int> color(n, -1);
    for (int v : orden) {
        set<int> usados;
        for (int u : adj[v]) if (color[u] != -1) usados.insert(color[u]);
        int c = 0;
        while (usados.count(c)) c++;
        color[v] = c;
    }
    return color;
}

int numColores(const vector<int>& color) {
    set<int> s(color.begin(), color.end());
    return s.size();
}

int main_demo2() {
    // grafo bipartito "corona" con 6 vertices:
    // a0,a1,a2 (indices 0,1,2) y b0,b1,b2 (indices 3,4,5)
    // arista ai-bj syss i != j  -> bipartito, numero cromatico real = 2
    int n = 6;
    vector<vector<int>> adj(n);
    auto addEdge = [&](int u, int v) { adj[u].push_back(v); adj[v].push_back(u); };
    for (int i = 0; i < 3; i++)
        for (int j = 0; j < 3; j++)
            if (i != j) addEdge(i, 3 + j);

    // orden "bueno": todas las a antes que las b
    vector<int> ordenBueno = {0, 1, 2, 3, 4, 5};
    vector<int> colorBueno = coloreoVoraz(adj, ordenBueno);
    cout << "Orden a0,a1,a2,b0,b1,b2 -> colores: ";
    for (int c : colorBueno) cout << c << " ";
    cout << "(" << numColores(colorBueno) << " colores)" << endl;

    // orden "malo": alternando a0,b0,a1,b1,a2,b2
    vector<int> ordenMalo = {0, 3, 1, 4, 2, 5};
    vector<int> colorMalo = coloreoVoraz(adj, ordenMalo);
    cout << "Orden a0,b0,a1,b1,a2,b2 -> colores: ";
    for (int c : colorMalo) cout << c << " ";
    cout << "(" << numColores(colorMalo) << " colores)" << endl;

    cout << "Numero cromatico real del grafo (bipartito): 2" << endl;
    return 0;
}

main_demo2();
```

El resultado confirma exactamente lo que anticipábamos: con el orden
"bueno" ($a_0,a_1,a_2,b_0,b_1,b_2$), el algoritmo voraz colorea los tres
vértices $a$ con el color $0$ (no tienen vecinos coloreados todavía entre
ellos) y los tres vértices $b$ con el color $1$ (cada $b_j$ solo ve, entre
sus vecinos ya coloreados, vértices $a$ de color $0$), usando el óptimo
de $2$ colores. Pero con el orden "malo", que alterna $a_0,b_0,a_1,b_1,
a_2,b_2$, el resultado es distinto: $a_0$ recibe el color $0$; $b_0$ no
es vecino de $a_0$ (recordemos que $a_i$-$b_i$ nunca es arista), así que
también recibe el color $0$; $a_1$ es vecino de $b_0$ (color $0$), así
que necesita el color $1$; $b_1$ es vecino de $a_0$ (color $0$), así que
también necesita el color $1$; $a_2$ es vecino de $b_0$ (color $0$) y de
$b_1$ (color $1$), así que necesita un color nuevo, el $2$; y $b_2$, por
simetría, también necesita el color $2$. El resultado son **tres**
colores, uno más que el número cromático real del grafo. El grafo no ha
cambiado —sigue siendo bipartito, con número cromático $2$—; lo único que
ha cambiado es el orden en que el algoritmo voraz decide colorear los
vértices. Esta sensibilidad al orden es, precisamente, la razón de fondo
por la que la coloración voraz es una heurística y no un algoritmo
exacto: no existe ningún orden que funcione bien para todos los grafos, y
en grafos más grandes que este se puede forzar al algoritmo voraz a usar
un número de colores arbitrariamente alejado del número cromático real,
sin más que diseñar con cuidado el orden de recorrido.

## El recorrido turístico por Manhattan, revisitado

Los dos problemas anteriores comparten un rasgo: son NP-completos, así
que de entrada no esperábamos que un algoritmo voraz polinomial los
resolviera de forma óptima. El ejemplo con el que cerramos el tema es
distinto, y por eso es el más instructivo de los tres: es el problema del
[recorrido turístico por Manhattan](../tema4-programacion-dinamica/02-manhattan.md)
que ya resolvimos, de forma exacta y eficiente, con programación dinámica
en el tema anterior. **No** es NP-completo —la programación dinámica lo
resuelve en tiempo $\Theta(n^2)$—, y sin embargo el esquema voraz, aplicado
de la forma más natural posible, **no** da la solución óptima. Merece la
pena entender exactamente por qué, porque la respuesta no es "el problema
es demasiado difícil" (no lo es), sino algo más preciso y más
interesante.

```{admonition} Recordatorio del problema
:class: note
Tenemos un grafo $G=(V,E)$ con forma de rejilla ($n\times n$ nodos), con
un peso en cada arista. Partiendo de la posición $(0,0)$, y pudiendo
moverse únicamente hacia abajo o hacia la derecha, queremos llegar a la
posición $(n-1,n-1)$ maximizando la suma de los pesos de las aristas
recorridas.
```

```{figure} figures/grid.png
:width: 45%
:alt: Rejilla del problema del recorrido por Manhattan
La rejilla del recorrido por Manhattan: en cada nodo solo se puede
avanzar hacia abajo o hacia la derecha, y cada arista tiene un peso.
```

La decisión voraz más natural para este problema es, en cada nodo,
"quedarme con la arista de mayor peso disponible" (bajar o ir a la
derecha, la que pese más):

```{admonition} Decisión voraz
:class: tip
En cada nodo, avanzar por la arista de mayor peso entre las dos
disponibles (abajo o derecha).
```

Comprobemos las tres condiciones del teorema del algoritmo voraz sobre
esta decisión. La **reducción del tamaño del problema** se cumple: tras
movernos por una arista, lo que queda es exactamente el mismo problema
—llegar a la esquina opuesta de una rejilla moviéndose solo hacia abajo o
hacia la derecha— pero sobre una subrejilla más pequeña. La
**subestructura óptima** también se cumple: de hecho, es la misma
propiedad que ya usamos para plantear la ecuación de recurrencia de la
programación dinámica en el tema anterior —si un camino óptimo hasta
$(n-1,n-1)$ pasa por un nodo intermedio, el tramo desde ese nodo hasta el
final tiene que ser, a su vez, óptimo—. Lo que **falla** es la
**propiedad de la decisión voraz**: no es cierto, en general, que exista
un camino óptimo que empiece por la arista de mayor peso de las dos
disponibles en el primer nodo. Localmente, bajar por la arista más
pesada parece la mejor decisión; globalmente, esa arista puede llevarnos
a una zona de la rejilla donde todas las aristas siguientes son pequeñas,
mientras que la arista descartada daba acceso a una zona con pesos mucho
mayores más adelante.

```{figure} figures/counter.png
:width: 60%
:alt: Contraejemplo donde la arista localmente mas pesada no lleva al camino optimo
Tomar siempre la arista más pesada disponible en cada paso no garantiza
llegar al camino de peso total máximo: la mejor decisión local puede
cerrar el acceso a aristas mucho más pesadas más adelante.
```

Comprobémoslo numéricamente, reutilizando exactamente la misma rejilla
$5\times5$ (con matrices `down` y `right`) que usamos en el
[tema 4](../tema4-programacion-dinamica/02-manhattan.md) para la versión
por programación dinámica, cuyo resultado óptimo era $34$:

```{code-cell}
#include <iostream>
#include <vector>
using namespace std;

int caminoVorazManhattan(const vector<vector<int>>& right, const vector<vector<int>>& down, int n) {
    int i = 0, j = 0;
    int total = 0;
    while (i < n || j < n) {
        if (i == n) { total += right[i][j]; j++; }
        else if (j == n) { total += down[i][j]; i++; }
        else {
            if (right[i][j] >= down[i][j]) { total += right[i][j]; j++; }
            else { total += down[i][j]; i++; }
        }
    }
    return total;
}

int main_demo3() {
    // mismas matrices que en el tema 4 (grid de 5x5 nodos, indices 0..4)
    vector<vector<int>> down = {
        {1, 0, 2, 4, 3},
        {4, 6, 5, 2, 1},
        {4, 4, 5, 2, 1},
        {5, 6, 8, 5, 3}
    };
    vector<vector<int>> right = {
        {3, 2, 4, 0},
        {3, 2, 4, 2},
        {0, 7, 3, 4},
        {3, 3, 0, 2},
        {1, 3, 2, 2}
    };

    int n = 4; // ultimo indice valido (grid de 5x5 nodos, 0..4)
    int totalVoraz = caminoVorazManhattan(right, down, n);

    cout << "Total del camino voraz: " << totalVoraz << endl;
    cout << "Total del camino optimo (PD, tema 4): 34" << endl;
    cout << "El voraz es estrictamente peor: "
         << (totalVoraz < 34 ? "si" : "no") << endl;

    return 0;
}

main_demo3();
```

El camino voraz obtiene un total de $20$, muy por debajo del óptimo de
$34$ que calculamos con programación dinámica en el tema anterior sobre
esta misma rejilla: confirma, de forma muy concreta, que el enfoque voraz
falla en este problema. Vale la pena remarcar el contraste que deja este
ejemplo, porque resume bien el mensaje de todo el tema: el recorrido por
Manhattan es un problema fácil —resoluble de forma exacta y eficiente,
como vimos en el tema anterior—, pero eso no implica que *cualquier*
estrategia razonable lo resuelva bien. La programación dinámica lo
resuelve exactamente porque explora, de manera organizada, todas las
formas en que un camino óptimo puede construirse a partir de subcaminos
óptimos; el algoritmo voraz falla precisamente porque renuncia a esa
exploración y confía en una única decisión local por paso, y en este
problema concreto esa confianza no está justificada. Dicho de otro modo:
un problema fácil y un algoritmo voraz fácil de programar no son, ni
mucho menos, la misma cosa.

## Conclusiones

Con esto termina no solo la sección de aproximaciones voraces, sino el
tema completo —y con él, el temario de la asignatura—. Recapitulemos las
ideas centrales que hemos visto a lo largo de estas cinco secciones.

Un algoritmo voraz busca la solución de un problema tomando una sucesión
de decisiones localmente óptimas, sin preocuparse en ningún momento por
la estructura global del problema ni por reconsiderar decisiones ya
tomadas. Esta renuncia deliberada a explorar o a volver atrás es lo que
hace que los algoritmos voraces sean, casi siempre, rápidos —de tiempo
polinomial— y muy sencillos de implementar, típicamente con un simple
bucle iterativo. Pero esa misma renuncia es también su punto débil: un
algoritmo voraz no siempre devuelve la solución óptima, y determinar si
lo hace o no exige, como hemos visto en la mochila fraccionaria, el
cambio de monedas, la planificación de tareas y el problema de la rana,
una demostración explícita basada en las tres condiciones del teorema del
algoritmo voraz —reducción del tamaño del problema, propiedad de la
decisión voraz y subestructura óptima—. Cuando esas tres condiciones se
verifican, tenemos un algoritmo voraz clásico con garantía de
optimalidad. Cuando no se pueden verificar —típicamente porque el
problema es NP-completo, como el viajante o la coloración de grafos, pero
a veces, como nos ha enseñado el recorrido por Manhattan, incluso cuando
el problema es perfectamente fácil—, un buen criterio voraz sigue siendo
útil como heurística: no garantiza la solución óptima, pero en la
práctica suele dar buenas soluciones a una fracción minúscula del coste
de encontrar la solución exacta.

Con esto se cierran los cinco temas de la asignatura: del análisis de
algoritmos a divide y vencerás, de ahí a backtracking, de backtracking a
programación dinámica, y de programación dinámica a los algoritmos
voraces con los que terminamos. Cada técnica ataca el mismo tipo de
problemas de optimización desde un ángulo distinto —explorar todo el
espacio con poda, resolver subproblemas solapados una sola vez, o confiar
en una sucesión de decisiones locales—, y saber elegir cuál aplicar a un
problema nuevo es, en el fondo, la habilidad central que este curso ha
intentado construir.

## Referencias

- Cormen, T. H., Leiserson, C. E., Rivest, R. L., & Stein, C. (2022).
  *Introduction to Algorithms* (4th ed.). MIT Press.

Las diapositivas originales de este tema citan, además, varios apuntes de
curso sobre algoritmos voraces de otras universidades como lecturas
complementarias; si se desea profundizar con otro enfoque o notación
distinta a la de estos apuntes, esas referencias (recogidas en la
bibliografía original de las diapositivas) son un buen punto de partida.
