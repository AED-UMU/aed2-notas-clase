# Tema 2. Divide y vencerás

En el tema 1 aprendimos a medir la eficiencia de un algoritmo y a
resolver, de manera general, las ecuaciones de recurrencia que describen
el tiempo de los algoritmos recursivos. Ahora vamos a poner esa
maquinaria a trabajar sobre un paradigma de diseño muy concreto y muy
productivo: **Divide y Vencerás** (DyV). No es una técnica más entre
muchas; es, junto con la programación dinámica y los algoritmos voraces
que veremos más adelante, una de las estrategias de diseño fundamentales
de la asignatura, y probablemente la más intuitiva de las tres.

## La idea fundamental

La observación de partida es sencilla: muchos problemas grandes son, en
el fondo, más fáciles de resolver si primero se rompen en pedazos más
pequeños del mismo problema. Si sé resolver el problema para una entrada
de tamaño $n/2$, y sé cómo combinar dos soluciones de tamaño $n/2$ en una
solución de tamaño $n$, entonces ya sé resolver el problema de tamaño
$n$: lo divido, resuelvo las dos mitades (recursivamente, aplicando la
misma idea), y combino los resultados. Divide y Vencerás formaliza esta
observación en un esquema de diseño de algoritmos con tres fases:

```{admonition} Las tres fases de Divide y Vencerás
:class: note
**Dividir.** Separar un problema de tamaño $n$ en $a$ subproblemas más
pequeños, típicamente de tamaño aproximado $n/b$ cada uno, y del mismo
tipo que el problema original.

**Vencer.** Resolver cada uno de esos $a$ subproblemas. Si son
suficientemente pequeños, se resuelven directamente (caso base); si no,
se resuelven aplicando el mismo esquema de forma recursiva.

**Combinar.** Unir las soluciones de los subproblemas en una solución
del problema original de tamaño $n$.
```

El nombre del paradigma resume exactamente estas dos ideas: se *divide*
el problema y se *vence* (se resuelve) cada parte por separado, para
luego recomponer el resultado global. La fase de "vencer" es la que
introduce la recursividad: en lugar de dar una receta distinta para cada
subproblema, aplicamos el mismo algoritmo, solo que sobre una entrada más
pequeña. Esa es la razón por la que los algoritmos DyV tienen casi
siempre la misma forma en el código, independientemente del problema
concreto que resuelvan.

## El esquema general

Podemos escribir esta estructura como una plantilla de pseudocódigo. No
es C++ compilable —`caso_base`, `solucion_directa`, `dividir` y
`combinar` son marcadores de posición que habría que rellenar para cada
problema concreto—, pero captura la forma que tendrán *todos* los
algoritmos que veremos en este tema:

```cpp
// Esquema general de Divide y Vencerás (pseudocódigo, no se ejecuta)
Resultado DyV(Problema P) {
    if (caso_base(P))
        return solucion_directa(P);

    // Dividir
    Subproblema P1, ..., Pa = dividir(P);

    // Vencer
    Resultado R1 = DyV(P1);
    ...
    Resultado Ra = DyV(Pa);

    // Combinar
    return combinar(R1, ..., Ra, P1, ..., Pa);
}
```

Cada uno de los algoritmos concretos que estudiaremos —multiplicación de
enteros largos, multiplicación de matrices, ordenación, búsqueda del
subarray de suma máxima— no es más que una instancia particular de este
esquema, en la que hay que decidir: ¿cuál es el caso base?, ¿en cuántos
subproblemas ($a$) se divide y de qué tamaño relativo ($n/b$)?, ¿cómo se
combinan las soluciones parciales?

## El tiempo de un algoritmo DyV

Puesto que la fase de "vencer" resuelve $a$ subproblemas de tamaño
(aproximadamente) $n/b$ mediante el mismo algoritmo, y las fases de
dividir y combinar suponen un coste adicional que depende de $n$, el
tiempo de ejecución de cualquier algoritmo DyV obedece, de forma casi
automática, a una ecuación de recurrencia con esta forma:

$$
t(n) =
\begin{cases}
\Theta(1), & \text{si } n \le n_0,\\[4pt]
a\,t\!\left(\dfrac{n}{b}\right) + f(n), & \text{si } n > n_0,
\end{cases}
$$

donde $a$ es el número de subproblemas en los que se divide el problema
original, $b$ es el factor por el que se reduce el tamaño en cada
subproblema, y $f(n)$ recoge el coste de las fases de dividir y de
combinar (todo lo que *no* es trabajo recursivo). Esta es exactamente la
forma de recurrencia que aprendimos a resolver en el tema 1 mediante el
[teorema maestro y sus herramientas asociadas](../tema1-analisis-algoritmos/03-ecuaciones-recurrencia.md):
dado $a$, $b$ y $f(n)$, el teorema maestro nos da directamente el orden
de $t(n)$ sin necesidad de expandir la recurrencia a mano cada vez.

```{admonition} Nota importante: ignorando suelos y techos
:class: warning
Como ya vimos en el tema 1, la expresión $n/b$ solo tiene sentido exacto
si $n$ es múltiplo de $b$ (o, más en general, si $n = b^k$ para algún
$k$). En la práctica, el tamaño real de los subproblemas es
$\lfloor n/b \rfloor$ o $\lceil n/b \rceil$, según cómo se reparta la
entrada. Sin embargo, el teorema de la $b$-armónica nos garantiza que
$t(\lfloor n/b\rfloor) \approx t(\lceil n/b\rceil) \approx t(n/b)$ a
efectos del orden de crecimiento. Por eso, en todo este tema —como ya
hicimos en el tema 1— vamos a ignorar sistemáticamente los suelos y
techos y a suponer, sin pérdida de generalidad, que $n = b^k$.
```

## Tres ejemplos clásicos, antes de entrar en detalle

Antes de desarrollar cada algoritmo en profundidad en los capítulos
siguientes, conviene tener a la vista tres ejemplos ya conocidos (o casi)
que ilustran lo distintos que pueden ser los valores de $a$, $b$ y $f(n)$,
y lo distintos que son en consecuencia los órdenes resultantes:

| Algoritmo | Recurrencia | Orden |
|---|---|---|
| Búsqueda binaria | $t(n) = t(n/2) + \Theta(1)$ | $\Theta(\log n)$ |
| Mergesort | $t(n) = 2t(n/2) + \Theta(n)$ | $\Theta(n \log n)$ |
| Strassen | $t(n) = 7t(n/2) + \Theta(n^2)$ | $\Theta(n^{\log_2 7}) \approx \Theta(n^{2{,}807})$ |

La búsqueda binaria divide en un único subproblema de la mitad del
tamaño y no necesita combinar nada (el coste adicional es constante): es
el caso más simple posible de DyV, y por eso el logaritmo aparece de
forma tan directa. Mergesort, que desarrollaremos en detalle más
adelante, divide en dos mitades y necesita un paso de combinación
(el *merge*) lineal en $n$; el resultado es el célebre $n\log n$ que
domina la ordenación por comparaciones. Strassen, que también
estudiaremos con detalle, multiplica matrices dividiéndolas en
submatrices: consigue bajar de 8 a 7 multiplicaciones recursivas a costa
de una combinación algo más elaborada, y ese ahorro aparentemente
pequeño en $a$ tiene un impacto muy real en el exponente final.
Precisamente esta tensión —cuántos subproblemas, de qué tamaño, a qué
coste de combinación— es el hilo conductor de todo el tema: casi todas
las mejoras que vamos a ver consisten en encontrar una manera más
ingeniosa de dividir o de combinar que reduzca $a$, reduzca $f(n)$, o
ambas cosas a la vez.

## Propiedades del paradigma

Los algoritmos DyV comparten una serie de características estructurales
que vale la pena señalar, porque son las que explican tanto sus ventajas
como sus limitaciones:

- Tienen una **estructura recursiva** explícita: el algoritmo se llama a
  sí mismo sobre entradas más pequeñas.
- Los **subproblemas son del mismo tipo** que el problema original (una
  búsqueda binaria sobre un subarray sigue siendo una búsqueda binaria;
  una multiplicación de submatrices sigue siendo una multiplicación de
  matrices), lo que es precisamente lo que permite resolverlos con el
  mismo algoritmo.
- Los subproblemas son, **generalmente, independientes** entre sí: la
  solución del subproblema izquierdo no depende de la solución del
  subproblema derecho (a diferencia de lo que ocurrirá en programación
  dinámica, donde los subproblemas se solapan).
- Precisamente por esa independencia, los algoritmos DyV son
  **fácilmente paralelizables**: cada subproblema se puede resolver en un
  procesador distinto, y solo hace falta sincronizar en la fase de
  combinar.

## ¿Cuándo conviene usar Divide y Vencerás?

No todos los problemas se benefician de este enfoque, y aplicar DyV
"porque sí" puede incluso empeorar las cosas (lo veremos de primera mano
con la multiplicación de enteros largos: hay una manera "ingenua" de
aplicar DyV que no mejora nada respecto al algoritmo clásico). Conviene
plantearse Divide y Vencerás cuando se dan, razonablemente, estas
circunstancias:

- El problema admite una **división natural** en subproblemas más
  pequeños del mismo tipo.
- Esos subproblemas **mantienen la estructura** del problema original, de
  modo que se les puede aplicar el mismo algoritmo.
- El resultado, tras aplicar el teorema maestro, es **más rentable** que
  el algoritmo trivial o iterativo directo (si $f(n)$ es demasiado caro,
  o si $a$ es demasiado grande, dividir no compensa: es exactamente lo
  que ocurre con la versión ingenua de la multiplicación de enteros
  largos, que sigue siendo $\Theta(n^2)$).
- Interesa **paralelizar** el cómputo, aprovechando la independencia
  entre subproblemas.

Con estas ideas generales ya establecidas, el resto del tema las pone en
práctica sobre cuatro problemas concretos: la multiplicación de enteros
largos (donde conoceremos el algoritmo de Karatsuba y discutiremos en
detalle la elección del caso base), la multiplicación de matrices (donde
veremos el algoritmo de Strassen y el concepto de cota de complejidad de
un problema), la ordenación (mergesort y quicksort, junto con el
problema de selección) y la búsqueda del subarray de suma máxima.
