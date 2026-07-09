# Tema 3. Backtracking

En los dos temas anteriores hemos visto paradigmas de diseño —Divide y
Vencerás, y las técnicas de análisis que lo acompañan— pensados para
problemas en los que existe una manera relativamente directa de dividir,
resolver y combinar. Pero no todos los problemas se dejan domesticar así.
Hay una familia muy amplia de problemas —de hecho, la inmensa mayoría de
los problemas NP que se estudian en teoría de la computación— para los
que no se conoce ningún algoritmo eficiente, y en los que, hasta donde
sabemos hoy, la única manera de garantizar encontrar la solución (o *la
mejor* solución) es explorar, de una forma u otra, todas las
posibilidades. **Backtracking** es el nombre que damos a la técnica que
sistematiza esa exploración exhaustiva: no es un atajo ni una
aproximación, sino una manera disciplinada de no dejarse ninguna
posibilidad sin examinar, evitando al mismo tiempo el desperdicio más
obvio de tiempo (explorar caminos que ya sabemos que no pueden llevar a
ninguna parte).

```{admonition} Definición: backtracking
:class: note
Backtracking es un método que realiza una búsqueda **exhaustiva y
sistemática** del espacio de soluciones de un problema. Según lo que se
pida, distinguimos tres variantes:

- **Problemas de decisión**: basta con encontrar *una* solución (o
  determinar que no existe ninguna).
- **Problemas de enumeración**: hay que encontrar *todas* las
  soluciones.
- **Problemas de optimización**: hay que encontrar la *mejor* solución,
  según algún criterio (maximizar o minimizar una función objetivo).

Al tratarse de una búsqueda exhaustiva, los algoritmos de backtracking
son, en general, muy ineficientes: su tiempo de ejecución es típicamente
de orden **exponencial** o **factorial** en el tamaño de la entrada.
```

Conviene tener clara la actitud con la que se aborda este tema: *se usa
backtracking cuando no hay otra opción*. Si un problema admite un
algoritmo polinómico —como los que hemos visto hasta ahora, o los que
veremos con programación dinámica y algoritmos voraces en los próximos
temas— no tiene ningún sentido recurrir a una búsqueda exhaustiva. Pero
hay una familia enorme de problemas, muchos de ellos de gran importancia
práctica (asignación de recursos, planificación, problemas de tipo
mochila, coloreado de grafos, el problema del viajante...), para los que
no se conoce ningún algoritmo polinómico, y para los que, de hecho, se
sospecha firmemente que no puede existir uno (son problemas NP-completos
o NP-difíciles). En esos casos, backtracking —a menudo mejorado con las
técnicas de poda que veremos a lo largo del tema— es, en la práctica, la
herramienta con la que se abordan instancias de tamaño moderado.

## La solución como una tupla de decisiones

El punto de partida conceptual de backtracking es que la solución a un
problema se puede describir siempre como una **tupla de decisiones**
$s=(x_0,\dots,x_{n-1})$, donde cada componente $x_i$ representa una
decisión concreta que hay que tomar (¿cojo este objeto o no?, ¿qué valor
le asigno a esta variable?, ¿qué elemento va en esta posición?). La
tupla, además de estar formada por decisiones, tiene que satisfacer unas
ciertas **restricciones** (no toda combinación de valores $x_i$ da lugar
a una solución válida) y, si el problema es de optimización, tiene que
además optimizar una **función objetivo**.

El algoritmo construye esta tupla decisión a decisión, nivel a nivel. En
cada momento, backtracking se encuentra en un cierto nivel $k$, con una
solución parcial $(x_0,\dots,x_k)$ ya construida, y sigue esta lógica:

1. Si la solución parcial ya es una solución final (completa y válida),
   se procesa como tal —se guarda si es de decisión, se registra si es de
   enumeración, se compara con la mejor encontrada hasta ahora si es de
   optimización— y se continúa la búsqueda de otras soluciones o se
   termina, según el tipo de problema.
2. Si a la solución parcial se le puede añadir un elemento $x_{k+1}$
   compatible con las restricciones, se añade y se avanza al nivel
   $k+1$: el algoritmo *profundiza*.
3. Si no se puede avanzar pero quedan otros valores posibles para $x_k$
   sin probar, se prueba el siguiente: el algoritmo *genera un hermano*.
4. Si no queda ningún valor más que probar para $x_k$, el algoritmo
   **retrocede** al nivel $k-1$ para continuar probando alternativas
   allí. Este paso de deshacer una decisión y volver atrás es el que da
   nombre a la técnica: *backtracking*, literalmente "retroceder sobre
   los pasos dados".

## El árbol implícito de soluciones

Conviene visualizar todo el proceso anterior como un recorrido por un
árbol: cada nodo representa una solución parcial (una elección de valores
para $x_0,\dots,x_k$), la raíz representa la tupla vacía, y los hijos de
un nodo representan las formas de extender esa solución parcial con un
valor más. Avanzar de nivel es bajar a un hijo; generar un hermano es
moverse lateralmente entre hijos de un mismo padre; retroceder es subir
al padre. Recorrer este árbol primero en profundidad —bajando todo lo
posible antes de generar hermanos, y generando hermanos antes de
retroceder al padre— es exactamente lo que hace el algoritmo de
backtracking.

```{admonition} Nota importante: el árbol es implícito
:class: warning
Es fundamental no confundirse: backtracking **no construye ni mantiene
este árbol en memoria**. El árbol es una herramienta conceptual, útil
para razonar sobre el algoritmo y para analizar su tiempo de ejecución,
pero en la implementación real solo existe la tupla $s$ (con espacio
$\Theta(n)$) y el nivel actual. El conjunto de todas las soluciones
posibles se puede *ver* como un árbol, y el algoritmo de backtracking lo
recorre primero en profundidad, pero nunca llega a materializarlo: cada
nodo se genera, se examina y, si no lleva a ninguna parte, se descarta y
se olvida.
```

## Eligiendo la forma de la tupla y del árbol

El primer paso, y el más importante, para aplicar backtracking a un
problema concreto es decidir la **forma de la tupla solución**
$(x_0,\dots,x_{n-1})$: qué valores puede tomar cada $x_i$ y qué
restricciones relacionan unos $x_i$ con otros. Esta elección determina
por completo la forma del árbol implícito que se va a recorrer, y en la
práctica los problemas que aparecen en el curso se agrupan en cuatro
grandes familias, según esa forma.

### Árboles binarios

En un árbol binario, $(x_0,\dots,x_{n-1})$ con $x_i \in \{0,1\}$: cada
decisión es binaria, del tipo "sí o no". Esta es la forma natural cuando
el problema consiste en **escoger elementos** de un conjunto: el
ejemplo canónico es la mochila 0/1 (¿meto el objeto $i$ en la mochila o
no?), y también la suma del subconjunto (¿incluyo el elemento $a_i$ en el
subconjunto o no?), ambos problemas que desarrollaremos en detalle en
este tema. En un árbol binario de $n$ niveles, cada nodo tiene como mucho
dos hijos, y **las soluciones están en las hojas**: solo cuando se ha
decidido sobre los $n$ elementos tiene sentido preguntarse si la tupla
completa es una solución válida.

```{figure} figures/BINARIO.png
:width: 55%
:alt: Árbol binario de decisiones
Árbol binario: cada nivel decide entre dos opciones ($x_i \in \{0,1\}$).
Las soluciones se encuentran únicamente en las hojas.
```

### Árboles $k$-arios

En un árbol $k$-ario, $(x_0,\dots,x_{n-1})$ con $x_i \in
\{0,\dots,k-1\}$: cada decisión tiene hasta $k$ opciones posibles, en
lugar de solo dos. Esta forma aparece cuando, para cada componente de la
solución, hay como máximo $k$ alternativas a elegir; un ejemplo típico es
el cambio de monedas (para cada tipo de moneda, cuántas unidades de ese
tipo se usan, dentro de un rango acotado). Igual que en el caso binario,
**las soluciones están en las hojas** del árbol, que ahora tiene
ramificación $k$ en lugar de $2$.

```{figure} figures/kario.png
:width: 55%
:alt: Árbol k-ario de decisiones
Árbol $k$-ario: cada nivel decide entre $k$ opciones ($x_i \in
\{0,\dots,k-1\}$). Las soluciones, de nuevo, están en las hojas.
```

### Árboles permutacionales

En un árbol permutacional, $(x_0,\dots,x_{n-1})$ con $x_i \in
\{0,\dots,n-1\}$ y, además, $x_i \neq x_j$ para todo $i \neq j$: los
valores no se pueden repetir, de modo que cada solución completa es una
**permutación** de $\{0,\dots,n-1\}$. Esta es la forma adecuada cuando el
problema consiste en **emparejar** o **asignar** elementos de dos
conjuntos del mismo tamaño de forma biunívoca: el ejemplo que
desarrollaremos en este tema es la asignación de $n$ trabajos a $n$
personas, donde $x_i$ indica qué trabajo se le asigna a la persona $i$, y
la restricción $x_i \neq x_j$ garantiza que dos personas distintas nunca
reciban el mismo trabajo. También aquí **las soluciones están en las
hojas**: solo una tupla completa de longitud $n$ (una permutación
completa) es una asignación válida.

```{figure} figures/permu.png
:width: 55%
:alt: Árbol permutacional de decisiones
Árbol permutacional: cada nivel elige un valor de $\{0,\dots,n-1\}$ que
no puede repetir a los ya usados en niveles anteriores. Las soluciones
están en las hojas.
```

### Árboles combinatorios

Por último, en un árbol combinatorio, $(x_0,\dots,x_{m-1})$ con $m \leq
n$, $x_i \in \{0,\dots,n-1\}$ y $x_i < x_{i+1}$: la tupla tiene longitud
variable (a lo sumo $n$), sus componentes son estrictamente crecientes, y
cada valor $x_i$ se interpreta como "el índice $x_i$ pertenece al
subconjunto solución". Esta forma resuelve exactamente los mismos
problemas que un árbol binario —de hecho tiene la misma capacidad
expresiva— porque toda solución binaria se puede reescribir como una
solución combinatoria (y viceversa), sin más que quedarse con los
índices donde $x_i=1$:

$$(0,1,0,1,0,0,1) \rightleftharpoons (1,3,6)$$

La tupla binaria de la izquierda dice "no cojo el 0, cojo el 1, no cojo
el 2, cojo el 3, no cojo el 4, no cojo el 5, cojo el 6"; la tupla
combinatoria de la derecha dice exactamente lo mismo enumerando
directamente los índices cogidos, en orden creciente. La diferencia
importante, y la razón por la que a veces conviene esta representación en
lugar de la binaria, es que en un árbol combinatorio **las soluciones
pueden estar en cualquier nodo**, no solo en las hojas: cada nodo
representa ya un subconjunto completo y válido (el formado por los
índices recorridos hasta ese nodo), así que no hace falta llegar a un
nivel fijo $n$ para tener una solución candidata. Esto será especialmente
útil más adelante, cuando revisitemos la mochila 0/1 con una
representación combinatoria.

```{figure} figures/comb.png
:width: 55%
:alt: Árbol combinatorio de decisiones
Árbol combinatorio: cada nodo añade un índice estrictamente mayor que el
anterior. A diferencia de los tres casos previos, cualquier nodo del
árbol —no solo las hojas— representa una solución válida.
```

## El esquema general iterativo

Con la forma de la tupla y del árbol ya decidida, backtracking se puede
programar siguiendo siempre la misma estructura iterativa, que no cambia
de un problema a otro: lo único que cambia son las funciones auxiliares
que la instancian para cada problema concreto. A continuación se muestra
el esquema para un **problema de optimización que minimiza** una función
objetivo (más adelante en el tema veremos también las variantes para
problemas de decisión y de maximización, que son análogas). Este
fragmento **no es código que se pueda compilar y ejecutar tal cual**: es
una plantilla que hace referencia a funciones (`generar`, `solucion`,
`criterio`, `masHermanos`, `retroceder`) que todavía no están definidas,
y que habrá que rellenar para cada problema concreto, exactamente igual
que ocurría con el esquema general de Divide y Vencerás del tema
anterior.

```cpp
// esquema general, no compila por sí solo (backtracking de optimización, minimizar)
using Solucion = optional<vector<int>>;
struct ResultadoBT { double voa; Solucion soa; };

ResultadoBT backtracking_optimizacion_minimizar() {
    int nivel = 0;
    vector<int> s = s_0;
    double voa = infinity();
    Solucion soa = nullopt;

    while (nivel != -1) {
        // 1) genero un hermano
        generar(nivel, s);
        // 2) si he encontrado una solución que mejora a voa, la guardo
        if (solucion(nivel, s)) {
            double v = valor(s);
            if (v < voa) {
                voa = v;
                soa = s;
            }
        }
        // 3) si podríamos llegar a una solución mejor, seguimos bajando
        if (criterio(nivel, s, voa)) {
            ++nivel;
        } else {
            // 4) si no, retrocedo hasta encontrar un nodo con más hermanos
            while (nivel >= 0 && !masHermanos(nivel, s)) {
                retroceder(nivel, s); // IMPORTANTE: que actualice nivel
            }
        }
    }
    return {voa, soa};
}
```

Vale la pena leer este esquema con calma, porque su estructura general se
repetirá, casi sin cambios, en todos los algoritmos de backtracking que
veremos a lo largo del tema. La variable `s` almacena la solución
parcial construida hasta el momento, inicializada al valor `s_0` que
represente "todavía no he decidido nada" (típicamente, todo a $-1$);
`nivel` indica en qué posición de la tupla se encuentra el algoritmo; y
`voa` ("valor de la óptima actual") junto con `soa` ("solución óptima
actual") van guardando la mejor solución encontrada hasta el momento, de
forma análoga a como un algoritmo de búsqueda va actualizando su mejor
candidato. El bucle `while (nivel != -1)` termina precisamente cuando el
algoritmo retrocede más allá de la raíz, es decir, cuando ya se ha
explorado todo el árbol.

Las cinco funciones que hay que definir para cada problema concreto son:

- **`generar(nivel, s)`**: genera el *siguiente* hermano en el nivel
  actual, es decir, avanza al siguiente valor posible para $x_{\text{nivel}}$
  y actualiza `s` en consecuencia (y, si se lleva alguna variable
  auxiliar de apoyo, la actualiza también). Es la función que decide qué
  significa "probar la siguiente opción" en ese nivel.
- **`solucion(nivel, s)`**: comprueba si la tupla actual, tal y como está
  en este momento, constituye una solución final del problema —completa y
  que cumple todas las restricciones—. En árboles binarios, $k$-arios y
  permutacionales, esto exige normalmente estar en el último nivel; en
  árboles combinatorios puede ser cierto en cualquier nivel.
- **`criterio(nivel, s, voa)`**: decide si, desde la solución parcial
  actual, todavía tiene sentido seguir bajando en el árbol, es decir, si
  es factible llegar desde aquí a una solución (mejor que la mejor
  encontrada hasta ahora, `voa`, en el caso de un problema de
  optimización). Es la función clave para **podar** ramas del árbol que
  no pueden llevar a ningún sitio útil, y de su calidad depende en buena
  medida la eficiencia práctica del algoritmo, como veremos con detalle
  más adelante en el tema.
- **`masHermanos(nivel, s)`**: indica si, en el nivel actual, quedan
  todavía valores por probar para $x_{\text{nivel}}$ que no se hayan
  generado ya. Se usa para decidir si retroceder un nivel más o
  detenerse a probar la siguiente alternativa en el nivel actual.
- **`retroceder(nivel, s)`**: deshace la decisión tomada en el nivel
  actual (dejando, si hace falta, las variables auxiliares como estaban
  antes de tomarla) y actualiza `nivel` para retroceder un nivel —de ahí
  que el comentario del esquema insista en que **es imprescindible** que
  esta función actualice `nivel`, ya que el bucle exterior depende de
  ello para terminar—.

En los capítulos siguientes vamos a poner en práctica esta metodología —
elegir la forma de $s$, elegir el esquema adecuado según el tipo de
problema, implementar estas cinco funciones, y después optimizarlas— sobre
varios problemas concretos: primero la suma del subconjunto (un problema
de decisión sobre un árbol binario), después una reflexión general sobre
la metodología y el tiempo de ejecución, y finalmente dos problemas de
optimización de peso considerable en la asignatura, la mochila 0/1 (árbol
binario) y la asignación de trabajos (árbol permutacional).
