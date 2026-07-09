# Metodología y tiempos de ejecución

Antes de continuar con más problemas concretos —la mochila 0/1 y la
asignación de trabajos, que ocupan el resto del tema—, conviene detenerse
un momento a sistematizar lo que hemos hecho hasta ahora con la suma del
subconjunto, y a extraer de ahí una metodología reutilizable, junto con
las herramientas necesarias para analizar el tiempo de ejecución de
cualquier algoritmo de backtracking sin tener que repetir el análisis
desde cero cada vez.

## Los cuatro pasos para aplicar backtracking

Aplicar backtracking a un problema nuevo es, en realidad, bastante
sistemático. Los pasos son siempre los mismos, y son exactamente los que
ya hemos recorrido con la suma del subconjunto:

```{admonition} Metodología para aplicar backtracking
:class: note
1. **Representación.** Elegir la forma de la tupla solución
   $s=(x_0,\dots,x_{n-1})$ (o $(x_0,\dots,x_{m-1})$ en el caso
   combinatorio) y, como consecuencia, la forma del árbol implícito:
   binario, $k$-ario, permutacional o combinatorio.
2. **Esquema.** Según el tipo de problema —decisión, optimización o
   enumeración— escoger el esquema general de backtracking adecuado.
3. **Instanciación.** Implementar las cinco funciones genéricas del
   esquema (`generar`, `solucion`, `criterio`, `masHermanos`,
   `retroceder`) para el problema concreto.
4. **Optimización.** Revisar el algoritmo resultante para hacerlo lo más
   eficiente posible: por un lado, que el trabajo por nodo sea mínimo; por
   otro, que la función `criterio` pode todas las ramas que pueda,
   evitando visitar nodos que no van a llevar a ninguna parte.
```

Los tres primeros pasos ya los hemos visto en detalle con la suma del
subconjunto: decidimos que $x_i \in \{0,1\}$ (árbol binario), elegimos el
esquema de decisión (nos bastaba con encontrar una solución), e
implementamos las cinco funciones genéricas para ese problema concreto.
El cuarto paso, la optimización, es el que merece un análisis más
cuidadoso, porque es donde se libra la batalla real de eficiencia en
backtracking: como vamos a ver, hay dos formas *distintas* de optimizar,
que actúan sobre aspectos diferentes del coste total, y es importante no
confundirlas.

## El tiempo como "número de nodos por tiempo por nodo"

La manera natural de calcular el tiempo de ejecución de un algoritmo de
backtracking es descomponerlo en dos factores:

$$t(n) = \text{número de nodos visitados} \times \text{tiempo por nodo}.$$

El primer factor depende exclusivamente de la **forma del árbol**
—cuántos nodos tiene el árbol implícito que el algoritmo recorre en el
peor caso—, mientras que el segundo depende de **cómo estén
implementadas** las funciones genéricas. Esta separación es justamente lo
que hace útil la clasificación en cuatro tipos de árboles que
introdujimos en el primer capítulo del tema: para una entrada de $n$
niveles, el número de nodos del árbol *completo* (es decir, el que se
recorrería en el peor caso si no hubiera ninguna poda) es:

| Tipo de árbol | Número de nodos (árbol completo, $n$ niveles) |
|---|---|
| Binario | $\Theta(2^n)$ |
| $k$-ario | $\Theta(k^n)$ |
| Permutacional | $\Theta(n!)$ |
| Combinatorio | $\Theta(2^n)$ |

Estos órdenes se obtienen sin más que contar: un árbol binario completo
de $n$ niveles tiene $2^n$ hojas (y un número de nodos totales que es del
mismo orden, ya que la suma geométrica $1+2+4+\dots+2^n$ está dominada
por su último término); un árbol $k$-ario completo tiene $k^n$ hojas, por
la misma razón con base $k$ en lugar de $2$; un árbol permutacional
completo tiene $n!$ hojas, ya que cada hoja es una permutación distinta
de $n$ elementos; y un árbol combinatorio, pese a tener una estructura
distinta (ramificación variable y soluciones en cualquier nodo, no solo
en las hojas), tiene el mismo número total de nodos que un árbol binario
de $n$ niveles, precisamente porque, como vimos, existe una
correspondencia biunívoca entre los nodos de un árbol combinatorio y las
tuplas de un árbol binario.

Esta tabla es la que nos va a permitir, en los próximos capítulos,
anticipar el orden de magnitud del peor caso de un algoritmo de
backtracking con solo mirar qué tipo de árbol recorre, sin tener que
rehacer el conteo cada vez.

## Dos maneras (distintas) de optimizar

Con el tiempo descompuesto como "número de nodos por tiempo por nodo",
quedan claras las dos palancas disponibles para mejorar la eficiencia de
un algoritmo de backtracking, y es importante entender que actúan sobre
factores distintos de esa fórmula:

```{admonition} Las dos formas de optimizar backtracking
:class: important
- **Minimizar el tiempo por nodo.** Implementar `generar`, `solucion`,
  `criterio`, `masHermanos` y `retroceder` de la forma más eficiente
  posible, típicamente evitando recorridos redundantes mediante variables
  auxiliares que se actualizan incrementalmente. Esta optimización reduce
  el *tiempo por nodo*, y por tanto mejora el tiempo total tanto en el
  peor caso como en cualquier otro caso: si cada nodo cuesta menos, todo
  el recorrido cuesta menos, sea cual sea el número de nodos visitados.
- **Podar (no recorrer todo el árbol).** Diseñar una función `criterio`
  que detecte lo antes posible que una rama no puede llevar a ninguna
  solución (o, en optimización, a una solución mejor que la ya
  encontrada), evitando descender por ella. Esta optimización reduce el
  *número de nodos visitados*, pero **no mejora el peor caso**: en el
  peor caso, por definición, es precisamente cuando la poda es menos
  efectiva (o inexistente), y se sigue recorriendo el árbol completo. Lo
  que sí mejora, y a menudo de forma muy notable, es el comportamiento
  **en la práctica** (el caso promedio o los casos típicos), donde una
  buena poda puede reducir drásticamente el número de nodos realmente
  explorados.
```

Esta distinción no es un tecnicismo: es la clave para entender por qué
un algoritmo de backtracking puede tener un peor caso exponencial
—inevitable, dado que no se conoce otra manera de resolver estos
problemas— y, sin embargo, comportarse razonablemente bien en instancias
reales. La cota de complejidad en el peor caso y el comportamiento
observado en la práctica son, en backtracking, dos cuestiones
relacionadas pero genuinamente distintas, y volveremos sobre esta idea
con más fuerza en el capítulo de la mochila 0/1, donde una poda basada en
una cota superior bien elegida transforma la eficiencia práctica del
algoritmo sin alterar su cota teórica en el peor caso (de hecho, como
veremos, puede incluso llegar a empeorarla ligeramente).

## Revisitando las optimizaciones de la suma del subconjunto

Las dos optimizaciones que aplicamos al problema de la suma del
subconjunto en el capítulo anterior son un ejemplo perfecto, y bien
concreto, de esta distinción:

- **La variable auxiliar `sum`.** Al llevar la suma parcial actualizada
  incrementalmente en `generar` y `retroceder`, evitamos que `solucion` y
  `criterio` tuvieran que recorrer, cada vez, un tramo de la tupla `s` de
  tamaño proporcional a `nivel`. Esto es una optimización del **tiempo
  por nodo**: pasa de $\Theta(n)$ a $\Theta(1)$ en el peor caso, y por
  tanto el tiempo total del algoritmo baja de $\Theta(n2^n)$ a
  $\Theta(2^n)$. Es una mejora que se nota siempre, en cualquier
  instancia, porque reduce el coste de *cada* nodo visitado, sin
  excepción.
- **La poda `sum <= M`.** Al comprobar en `criterio` que la suma parcial
  no ha superado ya a $M$, evitamos descender por ramas que, al añadir
  más elementos (todos positivos), solo podrían alejarse más de $M$. Esto
  es una poda: reduce, en promedio, el **número de nodos visitados**,
  pero no cambia el análisis del peor caso, que sigue siendo
  $\Theta(2^n)$ —piénsese, por ejemplo, en una instancia donde $M$ es
  mayor que la suma de todos los elementos de $A$: entonces la condición
  `sum <= M` nunca falla, la poda nunca se activa, y se recorre el árbol
  binario completo—.

Ambas optimizaciones son deseables y, de hecho, se combinan sin ningún
conflicto entre sí (como vimos, la versión final de `subset_sum_bt`
las incorpora las dos a la vez), pero conviene tener siempre presente
cuál de las dos se está aplicando en cada momento, porque solo la primera
tiene un efecto demostrable sobre la cota del peor caso; la segunda es,
en el mejor sentido de la palabra, una heurística: no cambia lo que se
puede garantizar en el peor caso, pero puede cambiar radicalmente el
tiempo real de ejecución sobre las instancias que de verdad nos interesa
resolver. Esta misma tensión —entre lo que se puede demostrar sobre el
peor caso y lo que se observa en la práctica gracias a una buena poda—
reaparecerá, de forma aún más marcada, en el problema de la mochila 0/1
del próximo capítulo.
