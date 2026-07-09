# Tema 5. Algoritmos voraces

Cerramos la asignatura con una última técnica de diseño de algoritmos:
los **algoritmos voraces** (en inglés, *greedy algorithms*). Si en el
tema anterior la programación dinámica nos enseñó a resolver problemas
de optimización explorando *todos* los subproblemas relevantes pero sin
repetir trabajo, en este tema vamos a ver el extremo opuesto: algoritmos
que, en cada paso, toman una única decisión —la que parece mejor en ese
momento— y nunca vuelven sobre sus pasos para reconsiderarla. Es una
estrategia mucho más agresiva que la programación dinámica: no exploramos
varias alternativas ni guardamos tablas de subproblemas, simplemente
avanzamos. Cuando funciona, el resultado es un algoritmo extremadamente
simple y rápido; el precio a pagar es que, para muchos problemas, esta
estrategia no encuentra la solución óptima. Entender exactamente cuándo sí
la encuentra —y cómo demostrarlo con rigor cuando ocurre— es el hilo
conductor de todo el tema.

## ¿Qué es un algoritmo voraz?

```{admonition} Definición
:class: note
Los algoritmos voraces (o de avance rápido) son un tipo de algoritmos que
construyen la solución paso a paso y, en cada paso, toman una decisión que
es *localmente óptima*, con la esperanza de que, al final, esa sucesión
de decisiones locales nos lleve a la solución óptima global.
```

Esta definición esconde varias ideas que conviene desempaquetar, porque
son las que gobiernan tanto el diseño como el análisis de cualquier
algoritmo voraz que construyamos a lo largo del tema.

En primer lugar, **una vez que se toma una decisión, no hay vuelta
atrás**. A diferencia de backtracking, donde explorábamos un árbol de
decisiones y podíamos deshacer cualquier elección para probar otra rama,
un algoritmo voraz compromete cada decisión de forma irrevocable: la toma,
la incorpora a la solución parcial, y sigue adelante sin volver a
plantearse si habría sido mejor decidir otra cosa. Esta es, en el fondo,
la razón de que estos algoritmos sean tan rápidos —no hay ninguna
exploración que pagar—, pero también la razón de que, cuando fallan,
fallan de forma definitiva: si la primera decisión fue mala, ya no hay
manera de corregirla más adelante.

En segundo lugar, **cada decisión reduce el tamaño del problema**. Tras
tomar una decisión, lo que queda por resolver es un problema *de la misma
naturaleza* que el original —las mismas reglas, el mismo tipo de
pregunta— pero estrictamente más pequeño. Esta propiedad es la que
permite pensar en un algoritmo voraz como una función que, aplicada
repetidamente, va "comiéndose" el problema pedazo a pedazo hasta que no
queda nada por decidir.

En tercer lugar, los algoritmos voraces se usan casi siempre para
**problemas de optimización**: problemas en los que hay muchas soluciones
válidas y buscamos la que maximiza o minimiza alguna cantidad (un
beneficio, un coste, un número de pasos). La decisión localmente óptima
en cada paso es, precisamente, la que mejora más esa cantidad en ese
instante, sin mirar más allá.

Y aquí llega el punto más delicado, y la razón de que dediquemos tanto
tiempo a la teoría en este tema: **a veces la sucesión de decisiones
localmente óptimas produce efectivamente la solución óptima global, y a
veces no**. Cuando sí la produce —y podemos demostrarlo—, hablamos de un
**algoritmo voraz clásico**. Cuando no podemos garantizar optimalidad, pero
el algoritmo sigue dando en la práctica soluciones razonablemente buenas
(y mucho más baratas de calcular que la solución óptima exacta), hablamos
de una **aproximación voraz** o **heurística voraz**. Las dos primeras
mitades de este tema —la mochila fraccionaria, el cambio de monedas y la
planificación de tareas— son ejemplos de algoritmos voraces clásicos, con
demostración de optimalidad incluida; la última —el viajante, la
coloración de grafos y, sorprendentemente, el recorrido por Manhattan—
está dedicada a las aproximaciones voraces.

Por último, conviene señalar una propiedad práctica que comparten
prácticamente todos los algoritmos voraces que vamos a ver: suelen ser
**métodos iterativos, muy simples de programar y muy rápidos de
ejecutar**. No hay recursión elaborada, no hay tablas de programación
dinámica, no hay árboles de backtracking: casi siempre basta con un bucle
que, en cada iteración, calcula la mejor decisión disponible y la aplica.

## Un ejemplo conductor: el problema de la rana

Vamos a desarrollar un primer ejemplo de principio a fin —enunciado,
decisión voraz, algoritmo, implementación y demostración completa de
optimalidad— porque nos va a servir como plantilla para todo lo que
viene después en el tema: cada uno de los problemas de las secciones
siguientes se ataca siguiendo exactamente el mismo guion.

```{admonition} Descripción del problema
:class: note
Una rana empieza en la posición $0$ y quiere llegar a la posición $n$.
Hay nenúfares en varias posiciones de ese tramo —en particular, hay uno en
la posición $0$ y otro en la posición $n$—, y la rana solo puede posarse
sobre nenúfares. En un único salto, la rana puede avanzar como máximo $d$
unidades.

**Objetivo:** encontrar el camino que la rana debe seguir para llegar de
$0$ a $n$ minimizando el número de saltos. Se asume que existe al menos
una solución (es decir, que es posible llegar de $0$ a $n$ dando saltos
de longitud a lo sumo $d$, aterrizando siempre sobre un nenúfar).
```

```{figure} figures/ranita2.png
:width: 45%
:alt: La rana saltando entre nenúfares desde la posición 0 hasta la posición n
La rana debe llegar de la posición $0$ a la posición $n$ saltando sobre
nenúfares, sin superar nunca $d$ unidades por salto, y minimizando el
número total de saltos.
```

### La decisión voraz

Puestos a diseñar un algoritmo voraz para este problema, la pregunta es:
estando en un nenúfar cualquiera, ¿cuál es la decisión "localmente
óptima"? Como queremos minimizar el número de saltos, y cada salto nos
puede llevar como mucho $d$ unidades más allá de donde estamos, la
decisión más agresiva posible —la que avanza más en un solo salto— es
saltar siempre al nenúfar alcanzable más alejado dentro del rango
$[i+1, i+d]$, donde $i$ es la posición actual.

```{admonition} Decisión voraz
:class: tip
En cada paso, saltar al nenúfar alcanzable más alejado dentro del alcance
$d$.
```

Intuitivamente, esto tiene sentido: si en un salto podemos llegar tan
lejos como el nenúfar $l$, no perdemos nada aterrizando ahí en lugar de
en un nenúfar más cercano, porque desde $l$ seguimos teniendo acceso, en
el siguiente salto, a todo lo que sería alcanzable desde cualquier
nenúfar más cercano (y a más cosas todavía, precisamente por estar más
lejos). Esta intuición de "no perder nada, y potencialmente ganar" es
exactamente el tipo de argumento que más adelante vamos a convertir en
una demostración rigurosa.

### El algoritmo, en prosa

Traduciendo la decisión voraz en un procedimiento completo: empezamos en
el nenúfar de la posición $0$, e inicializamos la solución (la lista de
posiciones por las que va pasando la rana) con ese único elemento. Después,
mientras la posición actual $i$ sea menor que $n$, repetimos lo siguiente:
de entre todos los nenúfares alcanzables desde $i$ (es decir, los que
están en el rango $[i+1, i+d]$), tomamos el más alejado; actualizamos $i$
a esa nueva posición; y añadimos $i$ a la solución. Cuando $i$ llega a
$n$, hemos terminado: la lista de posiciones acumulada es el camino de
saltos mínimo que buscábamos.

### Implementación

El siguiente código traduce directamente el procedimiento anterior.
Recorre, desde la posición actual `i`, el rango `[i+1, min(i+d, n)]`
buscando el último nenúfar (`nenufares[j] == 1`) que encuentra —que, por
recorrer el rango de izquierda a derecha, es automáticamente el más
alejado— y salta a él.

```cpp
#include <iostream>
#include <vector>
using namespace std;

vector<int> caminoGreedy(const vector<int>& nenufares, int d) {
    vector<int> camino;
    int n = nenufares.size() - 1;
    int i = 0;
    camino.push_back(i);
    while (i < n) {
        int siguiente = -1;
        for (int j = i + 1; j <= min(i + d, n); j++) {
            if (nenufares[j] == 1) { siguiente = j; }
        }
        i = siguiente;
        camino.push_back(i);
    }
    return camino;
}

int main() {
    vector<int> nenufares = {1, 0, 1, 1, 0, 1, 0, 1};
    int d = 3;
    vector<int> camino = caminoGreedy(nenufares, d);
    cout << "Camino: ";
    for (int p : camino) cout << p << " ";
    cout << endl;
    return 0;
}
```

Sobre el array `nenufares = {1, 0, 1, 1, 0, 1, 0, 1}` (hay nenúfar en las
posiciones $0,2,3,5,7$ y $n=7$) con $d=3$, compilando y ejecutando este
programa se obtiene exactamente

```
Camino: 0 3 5 7
```

es decir, tres saltos: $0\to3\to5\to7$. Merece la pena comprobarlo a mano
para convencerse de que la decisión voraz es la que hace el trabajo:
desde $0$, los nenúfares alcanzables con $d=3$ son las posiciones $2$ y
$3$ (la $1$ no tiene nenúfar); el más alejado es $3$, así que saltamos
ahí. Desde $3$, son alcanzables las posiciones $4,5,6$, pero solo $5$
tiene nenúfar, así que saltamos a $5$. Desde $5$, son alcanzables
$6,7,8$ (truncado a $7=n$), y de ellas solo $7$ tiene nenúfar —que
además es $n$—, así que saltamos ahí y terminamos. Ningún camino de dos
saltos es posible (se puede comprobar que no hay ningún nenúfar en el
rango $[1,3]\cap[\text{alcanzable en un segundo salto de longitud }
d\text{ hasta }7]$ que permita llegar en dos saltos), así que tres es,
en efecto, el mínimo.

## El teorema del algoritmo voraz

Hemos diseñado un algoritmo razonable, y lo hemos ejecutado sobre un
ejemplo en el que da el resultado esperado. Pero eso no es una
demostración: que un algoritmo voraz dé el resultado correcto en un
ejemplo (o en varios) no implica que lo dé siempre. De hecho, en general,
**demostrar que un algoritmo voraz devuelve la solución óptima no es
trivial en absoluto** —y, como veremos en la última sección del tema, hay
problemas de aspecto totalmente inocente (como el propio recorrido por
Manhattan que resolvimos con programación dinámica en el tema anterior)
en los que el enfoque voraz, pese a parecer razonable, sencillamente
**no** da la solución óptima—. Necesitamos, por tanto, una herramienta
general que nos permita demostrar optimalidad cuando de verdad se da, y
que además nos ayude a entender qué falla cuando no se da.

```{figure} figures/gvsdp.png
:width: 70%
:alt: Comparación esquemática entre la exploración de la programación dinámica y la única traza de un algoritmo voraz
Mientras que la programación dinámica (izquierda) explora, de una forma u
otra, el espacio completo de subproblemas relevantes, un algoritmo voraz
(derecha) sigue una única traza de decisiones, sin posibilidad de volver
atrás. El teorema de esta sección da las condiciones bajo las que esa
única traza es, aun así, garantizadamente óptima.
```

```{admonition} Teorema del algoritmo voraz
:class: important
Dado un algoritmo voraz diseñado para un problema de optimización, el
algoritmo devuelve la solución óptima si se cumplen las tres condiciones
siguientes:

1. **Reducción del tamaño del problema.** Tras tomar una decisión, el
   subproblema restante es de la misma naturaleza que el problema
   original, pero de tamaño estrictamente menor.
2. **Propiedad de la decisión voraz** (*greedy-choice property*). Existe
   alguna solución óptima del problema que contiene la decisión voraz
   (es decir, la decisión localmente óptima que tomaría el algoritmo en
   el primer paso).
3. **Subestructura óptima.** Una solución óptima del problema completo
   contiene, en sí misma, soluciones óptimas de sus subproblemas: si
   quitamos de una solución óptima la parte correspondiente a la primera
   decisión, lo que queda es una solución óptima del subproblema
   reducido.
```

Antes de demostrar el teorema conviene entender bien el papel que juega
cada condición, porque no son intercambiables. La primera condición es la
que hace que tenga sentido hablar de "aplicar el mismo algoritmo
recursivamente": sin ella, no podríamos ni siquiera plantear una
inducción. La segunda condición es la que legitima, en cada paso
concreto, la decisión que el algoritmo toma: nos dice que, aunque el
algoritmo decide de forma miope, esa decisión miope no nos aleja
irremediablemente de la solución óptima, porque *alguna* solución óptima
la contiene. La tercera condición es la que nos permite encadenar
decisiones locales óptimas en una solución global óptima: nos garantiza
que, una vez fijada correctamente la primera decisión, basta con resolver
óptimamente lo que queda —y no hace falta reconsiderar la primera
decisión a la luz de cómo resolvamos el resto—.

### Demostración: idea general por inducción fuerte

La demostración procede por inducción fuerte sobre el número de
decisiones $n$ que requiere el problema.

**Caso base ($n=1$).** Si el problema requiere una única decisión, el
algoritmo voraz elige la opción $g$ que es localmente óptima en ese único
paso. Como no hay más decisiones que tomar, $g$ constituye, por sí sola,
la solución completa que devuelve el algoritmo. Por la propiedad de la
decisión voraz (condición 2), sabemos que existe una solución óptima que
contiene a $g$; pero si el problema requiere una única decisión, "contener
a $g$" significa "ser exactamente $g$". Por tanto, $g$ es ya, en sí misma,
una solución óptima, y la solución que devuelve el algoritmo voraz es
óptima.

**Hipótesis de inducción.** Supongamos que, para todo problema (de este
mismo tipo) que requiera $k<n$ decisiones, el algoritmo voraz produce una
solución óptima.

**Paso inductivo.** Sea $P$ un problema que requiere $n$ decisiones, y
sea $g$ la primera elección que hace el algoritmo voraz sobre $P$ (la
opción localmente óptima en el primer paso). Queremos ver que la solución
completa que produce el algoritmo, empezando por $g$, es óptima para $P$.
El argumento tiene tres eslabones, uno por cada condición del teorema:

- Por la **propiedad de la decisión voraz** (condición 2), sabemos que
  existe alguna solución óptima $S_{opt}$ de $P$ que contiene a $g$.
  Podemos escribir esa solución como $S_{opt} = g \,\|\, S'_{opt}$, donde
  $\|$ denota concatenación y $S'_{opt}$ es el resto de la solución, que
  resuelve el subproblema restante $P'$ tras haber tomado la decisión
  $g$ (subproblema que, por la condición 1, es de la misma naturaleza que
  $P$ pero de tamaño menor).
- Por la **subestructura óptima** (condición 3), como $S_{opt}$ es óptima
  para $P$ y empieza por $g$, la parte restante $S'_{opt}$ tiene que ser,
  necesariamente, una solución óptima del subproblema $P'$: si no lo
  fuera —si hubiera una forma mejor de completar $P'$ tras $g$—,
  podríamos sustituir $S'_{opt}$ por esa forma mejor y obtener una
  solución de $P$ estrictamente mejor que $S_{opt}$, contradiciendo que
  $S_{opt}$ era óptima.
- Como $P'$ requiere $n-1<n$ decisiones (por la condición 1, ha reducido
  estrictamente el tamaño), podemos aplicar la **hipótesis de
  inducción**: el algoritmo voraz, ejecutado sobre $P'$, encuentra una
  solución óptima de $P'$. Llamemos a esa solución $S'_{voraz}$.

Reunamos ahora las piezas. La solución que realmente devuelve el
algoritmo voraz sobre el problema completo $P$ es
$S_{voraz} = g \,\|\, S'_{voraz}$ (primero toma la decisión $g$, y
después resuelve el subproblema restante $P'$ de forma voraz). Por otro
lado, tenemos la solución óptima $S_{opt} = g \,\|\, S'_{opt}$ de la que
partimos. Ambas soluciones empiezan exactamente por la misma decisión
$g$, y difieren, como mucho, en cómo resuelven $P'$: una lo resuelve con
$S'_{voraz}$, la otra con $S'_{opt}$. Pero acabamos de establecer que
tanto $S'_{voraz}$ como $S'_{opt}$ son soluciones *óptimas* de $P'$ —la
primera por hipótesis de inducción, la segunda por subestructura
óptima—, y dos soluciones óptimas de un mismo problema tienen,
necesariamente, el mismo valor. Por tanto, $S_{voraz}$ y $S_{opt}$ tienen
el mismo valor: como $S_{opt}$ es óptima para $P$, y $S_{voraz}$ tiene el
mismo valor que $S_{opt}$, concluimos que $S_{voraz}$ es también una
solución óptima de $P$. Esto completa el paso inductivo, y con él la
demostración del teorema. $\blacksquare$

Conviene fijarse en la estructura del argumento porque se va a repetir
literalmente, problema tras problema, durante el resto del tema: la
inducción en sí es casi mecánica una vez que se tienen las condiciones 1,
2 y 3; todo el trabajo real de cada demostración concreta está en
establecer la propiedad de la decisión voraz y la subestructura óptima
*para ese problema en particular*. Eso es exactamente lo que hacemos a
continuación para el problema de la rana.

## El teorema aplicado al problema de la rana

Instanciemos las tres condiciones del teorema para el problema de la
rana, con la decisión voraz "saltar siempre al nenúfar más alejado
alcanzable".

- **Reducción del tamaño del problema.** Si desde la posición $x_1$
  saltamos a la posición $x_2$, el problema que queda —llegar de $x_2$ a
  $n$ con las mismas reglas (saltos de longitud a lo sumo $d$, aterrizando
  sobre nenúfares)— es exactamente el mismo tipo de problema que el
  original, solo que con un tramo más corto por recorrer. Esta condición
  se cumple de forma inmediata por cómo está planteado el problema.
- **Propiedad de la decisión voraz.** Si la rana está en la posición $i$
  y escoge el nenúfar alcanzable más alejado $l$, existe una solución
  óptima (de mínimo número de saltos) que empieza precisamente por $l$.
- **Subestructura óptima.** Sea $S(0,n)$ una secuencia óptima (de mínimo
  número de saltos) para ir de $0$ a $n$. Si el primer salto de esa
  solución óptima llega a la posición $x_1$, entonces el resto de la
  secuencia —los saltos desde $x_1$ hasta $n$— es, en sí mismo, una
  solución óptima del subproblema "ir de $x_1$ a $n$".

Las dos últimas condiciones no son evidentes por sí solas —de hecho, son
el tipo de afirmación que, sin demostración, uno podría razonablemente
dudar—, así que las demostramos con detalle a continuación. Estas son las
dos demostraciones centrales del problema de la rana, y el patrón que
siguen (partir de una solución óptima arbitraria y manipularla hasta
que contenga la decisión voraz, o razonar por contradicción sobre qué
pasaría si el subproblema no fuera óptimo) es exactamente el que
volveremos a usar, sin apenas cambios, en la mochila fraccionaria.

### Lema (propiedad de la decisión voraz)

```{admonition} Lema
:class: important
Si la rana está en la posición $i$ y escoge el nenúfar alcanzable más
alejado $l$, existe una solución óptima $S(i,f)$ (de mínimo número de
saltos para llegar de $i$ a $f$) que empieza por $l$.
```

**Demostración.** Este tipo de propiedad se demuestra siempre de la misma
manera: se parte de una solución óptima arbitraria y se construye, a
partir de ella, otra solución (igual de buena) que sí contiene la
decisión voraz. Sea $S:=S(i,f)$ una solución óptima cualquiera para ir
del nenúfar $i$ al nenúfar $f$. Hay exactamente tres posibilidades sobre
la posición de $l$ dentro de $S$:

1. **$l$ es el primer elemento de $S$.** En este caso no hay nada que
   demostrar: $S$ ya es la solución óptima que buscábamos, y empieza por
   $l$.

2. **$l$ está en $S$, pero no como primer elemento.** Veamos que esto es
   imposible. Si $l$ apareciera en $S$ en una posición posterior a la
   primera, podríamos construir una nueva solución $S'$ eliminando de $S$
   todos los saltos anteriores a $l$ (y empezando directamente en $l$).
   Como $l$ es, por hipótesis, *alcanzable en un único salto* desde $i$
   —es el nenúfar alcanzable más alejado—, $S'$ es también una solución
   válida para ir de $i$ a $f$ (salta directamente de $i$ a $l$, y luego
   sigue el resto de $S$ tal cual), pero con estrictamente menos saltos
   que $S$: $|S'|<|S|$. Esto contradice que $S$ fuera óptima. Por tanto,
   esta situación no puede darse.

3. **$l$ no está en $S$ en absoluto.** Entonces podemos descomponer
   $S = L_1 \,\|\, L_2$, donde $L_1$ es el tramo de $S$ formado por los
   saltos hasta (sin incluir) el nenúfar donde $l$ "encajaría" según su
   posición en la recta, y $L_2$ es el resto. Construyamos
   $S' = l \,\|\, L_2$: saltamos directamente de $i$ a $l$ (lo cual es
   válido, porque $l$ está dentro del alcance $d$ desde $i$), y desde ahí
   seguimos con $L_2$. Como $l$ es el nenúfar alcanzable *más alejado*
   desde $i$, y $L_2$ empieza en un nenúfar que está, como mucho, tan
   lejos como el punto en que se hallaba $S$ tras recorrer $L_1$, $S'$
   sigue siendo una secuencia de saltos válida para llegar de $i$ a $f$.
   Y su longitud cumple $|S'| = 1 + |L_2| \leq |L_1| + |L_2| = |S|$,
   porque $|L_1|\geq 1$ (al menos hace falta un salto para llegar hasta
   donde $L_1$ termina, ya que $l\neq i$). Es decir, $S'$ es una solución
   al menos tan buena como $S$, y por tanto también óptima, y empieza por
   $l$.

En cualquiera de los tres casos, o bien $S$ ya empezaba por $l$, o bien
hemos construido una solución óptima $S'$ que sí empieza por $l$. Esto
demuestra el lema. $\blacksquare$

### Lema (subestructura óptima)

```{admonition} Lema
:class: important
Sea $S(0,n)$ una secuencia óptima (de mínimo número de saltos) para ir
de $0$ a $n$. Si el primer salto de esa solución óptima llega a la
posición $x_1$, entonces el resto de la secuencia —los saltos desde
$x_1$ hasta $n$— es una solución óptima del subproblema de ir desde
$x_1$ hasta $n$.
```

**Demostración.** Sea $S(0,n)$ una solución óptima para ir de $0$ a $n$,
y sea $x_1$ la posición alcanzada tras el primer salto de esa solución.
Podemos entonces escribir

$$S(0,n) = \{0\to x_1\} \cup S(x_1,n),$$

donde $S(x_1,n)$ denota la subsecuencia de $S(0,n)$ formada por todos los
saltos a partir del segundo (es decir, la parte de la solución que va de
$x_1$ a $n$).

Razonemos por contradicción: supongamos que $S(x_1,n)$ **no** es una
solución óptima del subproblema "ir de $x_1$ a $n$". Entonces, por
definición de "no óptima", existe otra solución $S^*(x_1,n)$ para ese
mismo subproblema con estrictamente menos saltos:

$$|S^*(x_1,n)| < |S(x_1,n)|.$$

Pero entonces podemos construir una nueva solución completa para el
problema original, sustituyendo la cola de $S(0,n)$ por esta alternativa
mejor:

$$S^*(0,n) = \{0\to x_1\} \cup S^*(x_1,n).$$

Esta es una solución válida para ir de $0$ a $n$ (empieza con el mismo
primer salto válido $0\to x_1$, y continúa con una secuencia válida de
$x_1$ a $n$), y su número de saltos es

$$|S^*(0,n)| = 1 + |S^*(x_1,n)| < 1 + |S(x_1,n)| = |S(0,n)|.$$

Es decir, $S^*(0,n)$ tiene estrictamente menos saltos que $S(0,n)$. Pero
esto contradice que $S(0,n)$ fuera una solución óptima del problema
original (habíamos supuesto que tenía el mínimo número de saltos
posible). Esta contradicción muestra que nuestra suposición inicial era
falsa: $S(x_1,n)$ tiene que ser, forzosamente, una solución óptima del
subproblema de ir de $x_1$ a $n$. $\blacksquare$

Con estos dos lemas —junto con la reducción de tamaño, que era inmediata—
quedan verificadas las tres condiciones del teorema del algoritmo voraz
para el problema de la rana, y por tanto queda demostrado que
`caminoGreedy` devuelve siempre el número mínimo de saltos.

## El esquema general de un algoritmo voraz

Con el problema de la rana resuelto de principio a fin, demos un paso
atrás y fijemos un esquema genérico en el que encajar *cualquier*
algoritmo voraz. Este esquema va a ser, para los algoritmos voraces, lo
que el esquema de backtracking fue para el tema anterior: una plantilla
común que instanciaremos, problema a problema, para el resto del tema.

Como el esquema hace referencia a funciones auxiliares que dependen del
problema concreto (`generarCandidatos`, `seleccionar`, `factible`,
`insertar`, `solución`) y que aquí quedan sin definir, el siguiente bloque
es pseudocódigo, no un programa que se pueda compilar y ejecutar tal
cual:

```
Procedimiento voraz(S: CjtoSolución)
    S <- vacío
    C <- generarCandidatos(S, ...)
    mientras C != vacío y no solución(S) hacer
        x <- seleccionar(C)
        C <- C - {x}
        si factible(S, x) entonces
            insertar(S, x)
            C <- generarCandidatos(S, ...)   // opcional
    si no solución(S) entonces
        devolver "No se puede encontrar solución"
    devolver S
```

Los papeles de cada pieza son los siguientes:

- $S$ es la solución que se va construyendo.
- $C$ es el conjunto de candidatos: elementos que, en el estado actual de
  $S$, podrían añadirse a continuación.
- `solución(S)` indica si $S$ es ya una solución completa y válida del
  problema.
- `seleccionar(C)` devuelve, de entre los candidatos, el más prometedor
  —esto es, en esencia, la decisión voraz propiamente dicha—.
- `factible(S, x)` indica si es posible extender $S$ añadiendo $x$ sin
  violar ninguna restricción del problema.
- `insertar(S, x)` incorpora $x$ a la solución parcial $S$.
- `generarCandidatos(S, ...)` genera, dado el estado actual de la
  solución, el conjunto de candidatos disponibles en ese momento (que
  típicamente cambia tras cada inserción, de ahí que se recalcule dentro
  del bucle).

Nótese que este esquema es más general que el algoritmo que escribimos
directamente para la rana: en lugar de limitarnos a "tomar la mejor
decisión y avanzar", contempla explícitamente la posibilidad de que la
mejor decisión candidata no sea *factible* (por ejemplo, si el elemento
elegido violase alguna restricción), en cuyo caso simplemente se descarta
y se prueba con el siguiente mejor candidato. En problemas como el de la
rana esto no llega a ser necesario porque `seleccionar` ya devuelve
directamente un candidato factible, pero en problemas con restricciones
más elaboradas (como veremos, por ejemplo, en la planificación de
tareas) esta distinción sí importa.

### Instanciación para el problema de la rana

Veamos cómo encaja el problema de la rana en este esquema general:

- $S$ es la lista de posiciones visitadas, inicializada con el primer
  elemento, la posición $0$.
- `generarCandidatos(S)` devuelve las posiciones alcanzables desde la
  posición actual (el último elemento de $S$), es decir, el rango
  $[i+1, i+d]$.
- `seleccionar(C)` devuelve la posición más alejada dentro de $C$.
- `factible(S, x)` devuelve `true` si hay un nenúfar en la posición $x$.
- `insertar(S, x)` añade $x$ al final de $S$.
- `solución(S)` indica si el último elemento de $S$ es la posición $n$.

Siguiendo el esquema con esta instanciación, el algoritmo se ejecuta así:
partimos de $S=[0]$; calculamos $C=\texttt{generarCandidatos}(S)$, las
posiciones alcanzables desde $0$; y mientras $C$ no esté vacío y $S$ no
sea ya una solución, repetimos: tomamos $x=\texttt{seleccionar}(C)$ (la
posición más alejada de entre los candidatos), la quitamos de $C$, y si
$\texttt{factible}(S,x)$ —es decir, si de verdad hay un nenúfar
ahí— insertamos $x$ en $S$ y regeneramos $C$ con los candidatos
alcanzables desde la nueva posición. Si en algún momento $C$ se queda
vacío sin que $S$ sea todavía una solución, devolvemos que no hay
solución; en caso contrario, devolvemos $S$. Es exactamente el mismo
algoritmo que `caminoGreedy`, solo que expresado en los términos del
esquema general —lo cual confirma que el esquema, efectivamente, captura
el caso particular que ya conocíamos.

Con la plantilla del teorema del algoritmo voraz y la plantilla del
esquema general ya en la mano, el resto del tema consiste en aplicar
ambas, una y otra vez, a problemas nuevos: la mochila fraccionaria, el
cambio de monedas, la planificación de tareas y, finalmente, varias
aproximaciones voraces a problemas para los que el enfoque voraz no
garantiza optimalidad.
