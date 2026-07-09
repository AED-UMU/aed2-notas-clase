# Tema 4. Programación dinámica

En el tema anterior vimos backtracking: la herramienta que sacamos cuando
no hay más remedio que explorar, de una forma u otra, todas las
posibilidades. Ese "no hay más remedio" es importante, porque en este
tema vamos a ver que, para una familia amplia de problemas de
optimización —muchos de ellos con el mismo aspecto que los que
resolvíamos por backtracking en el tema anterior—, sí que hay remedio.
La **programación dinámica** (PD) es una técnica de diseño de algoritmos,
especialmente potente para problemas de optimización, que consigue
resolver de forma eficiente problemas cuya fuerza bruta sería
exponencial, explotando una observación muy simple: si al resolver un
problema por recursión nos encontramos resolviendo *el mismo subproblema*
una y otra vez, basta con resolverlo una sola vez y recordar el
resultado.

Esta idea admite dos formulaciones, equivalentes entre sí pero con
sabores bastante distintos a la hora de programarlas:

- **Programación dinámica con memoización**: se parte de un algoritmo
  recursivo tal cual, y se le añade una caché que recuerda los resultados
  de los subproblemas ya resueltos, para no volver a calcularlos.
- **Programación dinámica ascendente**: se resuelven primero los
  subproblemas más pequeños, se guardan en una tabla, y se van
  construyendo subproblemas cada vez más grandes combinando resultados ya
  guardados, hasta llegar al problema original.

El resto del capítulo desarrolla estas dos formulaciones sobre un mismo
ejemplo conductor —el cálculo del término $n$-ésimo de la sucesión de
Fibonacci—, y termina con la receta general para aplicar programación
dinámica a un problema nuevo, y con los criterios que nos dicen cuándo
merece la pena intentarlo.

## Un ejemplo conductor: Fibonacci

Consideremos la sucesión de Fibonacci, definida por la ecuación de
recurrencia

$$f_n = \begin{cases} 1 & n\leq 2 \\ f_{n-1} + f_{n-2} & n>2 \end{cases}$$

y supongamos que queremos escribir un algoritmo que, dado $n$, devuelva
$f_n$. La traducción más directa de la definición matemática a un
algoritmo es una función recursiva `fib(n)` que aplica la ecuación de
recurrencia tal cual está escrita: si $n\leq2$ devuelve $1$
inmediatamente; en caso contrario, devuelve la suma de dos llamadas
recursivas, `fib(n-1)` y `fib(n-2)`.

El problema de esta función es su tiempo de ejecución. Si llamamos
$t(n)$ al tiempo que tarda `fib(n)`, la propia estructura del algoritmo
nos dice que

$$t(n) = t(n-1) + t(n-2) + C,$$

exactamente la misma ecuación de recurrencia que la propia sucesión de
Fibonacci, salvo por la constante aditiva $C$ (el coste de la suma y de
las comparaciones). Esta es precisamente la recurrencia de tipo
Fibonacci que resolvimos en el
[tema 1](../tema1-analisis-algoritmos/03-ecuaciones-recurrencia.md), y
donde vimos que su solución es $t(n) \in \Theta(\varphi^n)$, con
$\varphi = \frac{1+\sqrt5}{2}$ la razón áurea. Es decir, `fib` es un
algoritmo **exponencial**, y lo es a pesar de que el problema que resuelve
es, intuitivamente, trivial: calcular un único número a partir de una
fórmula lineal de dos términos.

¿De dónde sale ese despilfarro? La clave está en que el árbol de llamadas
recursivas de `fib(n)` no es un árbol "delgado": para calcular `fib(n)`
llamamos a `fib(n-1)` y a `fib(n-2)`; pero `fib(n-1)` a su vez vuelve a
llamar a `fib(n-2)` (además de a `fib(n-3)`). El subproblema `fib(n-2)`
se está resolviendo *dos veces*, de manera completamente independiente,
sin que ninguna de las dos ramas del árbol sepa que la otra ya hizo (o va
a hacer) exactamente el mismo trabajo. Y este fenómeno se repite en
cascada: `fib(n-3)` aparece todavía más veces, `fib(n-4)` más veces aún,
y así sucesivamente, hasta el punto de que el número total de llamadas
recursivas crece exponencialmente con $n$, aunque el número de
subproblemas *distintos* que aparecen en todo ese árbol es solo $n$ (los
valores $f_1, f_2, \dots, f_n$). Ahí está el despilfarro: estamos
resolviendo un puñado de subproblemas distintos, pero lo hacemos
recalculando cada uno un número exponencial de veces.

```{figure} figures/fibonacci_arbol.png
:width: 70%
:alt: Árbol de llamadas recursivas de fib(n), con subproblemas repetidos resaltados
Árbol de llamadas de `fib(n)`. Cada subproblema `fib(k)` aparece muchas
veces, en ramas distintas y completamente ajenas entre sí, sin que el
árbol tenga ninguna manera de reutilizar el trabajo ya hecho.
```

## Programación dinámica con memoización

La solución es inmediata una vez identificado el problema: si vamos a
necesitar el mismo subproblema varias veces, resolvámoslo una vez y
guardemos el resultado en una caché, de manera que las siguientes veces
que lo necesitemos podamos simplemente consultarlo, en lugar de
recalcularlo desde cero. Esta caché se suele llamar `memo` (por
"memoria" o "memoización"), y puede implementarse como un diccionario o
como un array, según convenga.

Para Fibonacci, la función memoizada `fib_memo(n, memo)` sigue siempre la
misma estructura, y conviene fijarla bien porque se va a repetir en todos
los algoritmos de PD con memoización que veamos en el resto del tema: lo
primero que hace, al entrar, es mirar si el resultado para `n` ya está en
`memo`; si está, lo devuelve directamente, sin hacer ningún trabajo
adicional; si no está, lo calcula aplicando la ecuación de recurrencia de
siempre —con sus llamadas recursivas a `fib_memo(n-1, memo)` y
`fib_memo(n-2, memo)`— y, antes de devolver el resultado, lo guarda en
`memo` para que la próxima vez que se pida ese mismo `n` la respuesta ya
esté disponible.

```{figure} figures/fibonacci_arbol.png
:width: 55%
:alt: Colapso del árbol de llamadas al memoizar
Con memoización, en cuanto un subproblema `fib(k)` se resuelve una
primera vez, todas las llamadas posteriores a `fib(k)` se resuelven en
tiempo constante consultando `memo`. El árbol, que antes se ramificaba
exponencialmente, se "colapsa" efectivamente en una única cadena de
llamadas no memoizadas $\text{fib}(n) \to \text{fib}(n-1) \to \cdots \to \text{fib}(1)$.
```

¿Qué ganamos con esto? Para entenderlo con precisión conviene distinguir,
dentro de todas las llamadas que se hacen a `fib_memo`, dos tipos muy
distintos:

- **Llamadas no memoizadas**: son aquellas en las que `n` todavía no
  estaba en `memo`, así que hacen trabajo *real* (posiblemente disparando
  nuevas llamadas recursivas).
- **Llamadas memoizadas**: son aquellas en las que `n` ya estaba en
  `memo`; se resuelven en tiempo constante $\Theta(1)$, sin ninguna
  llamada recursiva adicional.

Con esta distinción, el tiempo total del algoritmo se puede escribir como

$$t(n) = \#\text{subproblemas distintos} \times \text{tiempo de trabajo no recursivo por subproblema},$$

donde "tiempo de trabajo no recursivo por subproblema" se refiere al
tiempo que cuesta resolver un subproblema *la primera vez*, sin contar el
tiempo de las llamadas recursivas que dispare (ese tiempo ya se cuenta
por separado, al multiplicar por el número de subproblemas). Esta
fórmula funciona porque el número de llamadas no memoizadas coincide
exactamente con el número de subproblemas distintos —cada subproblema se
resuelve "de verdad" exactamente una vez, la primera— y porque todas las
demás llamadas, las memoizadas, contribuyen solo un $\Theta(1)$ cada una,
que no cambia el orden dominante frente al trabajo no recursivo.

Apliquemos esta fórmula a Fibonacci. Los subproblemas distintos son
$f_1, f_2, \dots, f_n$: hay exactamente $n$. El trabajo no recursivo de
cada uno —comparar si $n\leq2$, sumar dos resultados ya calculados,
guardar en `memo`— es constante, $\Theta(1)$. Por tanto

$$t(n) = n \cdot \Theta(1) = \Theta(n).$$

Hemos pasado de $\Theta(\varphi^n)$ a $\Theta(n)$ sin cambiar la esencia
del algoritmo: seguimos aplicando exactamente la misma ecuación de
recurrencia, seguimos teniendo una función recursiva; lo único que hemos
añadido es la disciplina de no repetir trabajo. La intuición geométrica
es la del árbol que se "colapsa" en una línea: en lugar de un árbol que
se ramifica exponencialmente hacia las hojas, memoizar convierte el
recorrido efectivo en una única cadena de llamadas no memoizadas, cada
una haciendo una cantidad constante de trabajo antes de que la recursión
"de verdad" se resuelva consultando la caché.

```{admonition} La idea clave de la memoización
:class: note
Recordar y reutilizar subproblemas: una vez resuelto un subproblema,
apuntamos su solución en `memo` y la reutilizamos todas las veces que
haga falta después, sin volver a calcularla. El tiempo del algoritmo
queda gobernado por

$$\#\text{subproblemas distintos} \times \text{tiempo de trabajo no recursivo por subproblema},$$

y esto se puede aplicar a **cualquier** algoritmo recursivo con
subproblemas solapados, no solo a Fibonacci. Es, de hecho, la razón por
la que la programación dinámica puede convertir algoritmos exponenciales
en algoritmos polinomiales.
```

## Programación dinámica ascendente

Hay una segunda manera de llegar exactamente al mismo resultado, sin
pasar por la recursión en absoluto. Si nos fijamos en cómo se comporta
`fib_memo` en la práctica, la primera vez que se resuelve cada
subproblema es siempre en el mismo orden: primero $f_1$, luego $f_2$,
luego $f_3$, etc., porque para resolver $f_k$ hacen falta $f_{k-1}$ y
$f_{k-2}$, que por tanto se resuelven antes. Si conocemos de antemano ese
orden, no necesitamos que sea la recursión la que lo descubra: podemos
simplemente recorrer los subproblemas en ese orden, de forma iterativa,
guardando cada resultado en un array a medida que avanzamos. Esto es
exactamente lo que hace una versión ascendente `fib_ascendente(n)`:
reserva un array de tamaño $n+1$ inicializado a cero y recorre `k` desde
$1$ hasta $n$; para cada `k` calcula el valor correspondiente —$1$ si
$k\leq2$, o la suma de las dos posiciones anteriores del array en caso
contrario— y lo guarda en `arr[k]`; al terminar el bucle, `arr[n]`
contiene exactamente el resultado buscado.

Esta versión resuelve primero los subproblemas pequeños y los guarda en
un array; esos resultados se reutilizan, por simple indexación, para
resolver subproblemas cada vez más grandes; al final, la posición $n$ del
array contiene exactamente lo que queríamos. Es, en un sentido preciso,
la misma solución que `fib_memo`: mismos subproblemas, mismo orden de
resolución, mismo resultado final. Lo único que cambia es que hemos
"deshecho" la recursión y la hemos convertido en un bucle explícito,
usando un array como caché en lugar de un diccionario.

```{admonition} La idea clave de la PD ascendente
:class: note
Resolución de subproblemas pequeños: resolvemos primero los subproblemas
pequeños, los apuntamos en una tabla, y vamos resolviendo subproblemas
cada vez más grandes combinando los resultados ya guardados de los
pequeños.
```

Las dos formulaciones son equivalentes: la PD ascendente no es más que
"deshacer" la recursión de la PD con memoización, sustituyendo las
llamadas recursivas por un recorrido explícito en el orden correcto. En
la práctica, sin embargo, la versión ascendente suele ser algo más
eficiente, porque evita por completo el coste de la recursión (crear y
destruir marcos de pila, comprobar la caché en cada llamada, etc.); y
además suele programarse con una tabla —un array o una matriz— como
caché, en lugar de con un diccionario. Por estas razones, en esta
asignatura vamos a priorizar la programación dinámica ascendente frente
a la memoización, aunque ambas resuelvan exactamente los mismos
problemas.

### Los pasos de la PD ascendente

Dada ya la ecuación de recurrencia, aplicar PD ascendente consiste
siempre en los mismos cuatro pasos. Vamos a repasarlos sobre Fibonacci,
antes de aplicarlos a problemas más elaborados en el resto del tema.

**1. Estudiar las dimensiones de la tabla.** La ecuación de Fibonacci
depende de un único parámetro, $n$, así que la tabla que necesitamos es
unidimensional: un array de tamaño $n$ (más el hueco para el caso base),
donde la posición $i$ va a contener $f_i$.

**2. Estudiar el DAG de dependencia de los subproblemas.** Cada
subproblema $f_k$ depende de $f_{k-1}$ y $f_{k-2}$; si dibujamos un nodo
por cada subproblema y una arista de $f_{k-1}$ y $f_{k-2}$ hacia $f_k$
(en el sentido "esto hace falta para calcular aquello"), obtenemos un
grafo acíclico dirigido —un DAG— con esta forma:

```{figure} figures/fibo_dep.png
:width: 60%
:alt: DAG de dependencias entre los subproblemas de Fibonacci
DAG de dependencias de Fibonacci: cada $f_k$ depende únicamente de sus
dos predecesores inmediatos, $f_{k-1}$ y $f_{k-2}$.
```

**3. Seleccionar un orden topológico con sentido.** Un orden topológico
de ese DAG es cualquier orden en el que cada subproblema aparece después
de todos los subproblemas de los que depende. En este caso el más natural
es, sencillamente, resolver en orden creciente $f_1, f_2, f_3, \dots,
f_n$: cuando le toca el turno a $f_k$, tanto $f_{k-1}$ como $f_{k-2}$ ya
se han calculado y están disponibles en la tabla.

**4. Rellenar la tabla siguiendo ese orden, y usar el subproblema más
grande.** Esto es exactamente lo que hace `fib_ascendente`: recorre las
posiciones en orden, rellena cada una aplicando la recurrencia sobre
valores ya calculados, y al final devuelve la posición $n$, el
subproblema más grande (y el que realmente queríamos resolver). El
tiempo de este algoritmo es $\Theta(n)$: rellenamos una tabla de tamaño
$n$, y cada casilla cuesta tiempo constante.

## Cómo aplicar la programación dinámica

Con Fibonacci como hilo conductor ya hemos visto, en esencia, todo el
proceso. Resumido como receta general, aplicar PD a un problema nuevo
consta de tres pasos:

1. **Sacar la ecuación de recurrencia.** Esta es, con diferencia, la
   parte más difícil: hay que identificar qué representa exactamente un
   subproblema, y cómo su solución se puede construir a partir de
   soluciones de subproblemas más pequeños. El resto del tema dedica buena
   parte de su tiempo precisamente a esto, sobre problemas bastante más
   elaborados que Fibonacci.
2. **Escoger la técnica de PD y aplicarla.** Con memoización, el paso es
   directo: se toma la recursión que implementa la ecuación y se le añade
   una caché, tal y como hemos hecho arriba. Con PD ascendente hace falta
   algo más de trabajo: (a) estudiar las dimensiones de la tabla que va a
   hacer de caché, (b) estudiar el DAG de dependencias entre subproblemas,
   (c) elegir un orden topológico con sentido para ese DAG, y (d) rellenar
   la tabla siguiendo ese orden. En cualquiera de los dos casos, al
   terminar evaluamos el subproblema más grande, que es normalmente el
   que nos interesa resolver.
3. **Recomponer la solución a partir de la tabla o del diccionario.** Este
   paso suele pasarse por alto la primera vez que uno se encuentra con
   programación dinámica, pero es imprescindible en problemas de
   optimización: lo que devuelve la ecuación de recurrencia es
   habitualmente el **valor óptimo** (el beneficio máximo, el coste
   mínimo, el número mínimo de monedas...), no la solución en sí —no nos
   dice *qué* objetos meter en la mochila, ni *qué* camino seguir, ni
   *qué* monedas usar—. Para recuperar esa solución concreta hay que
   volver a recorrer la tabla o el diccionario ya construidos, deshaciendo
   los pasos que llevaron al valor óptimo. Veremos esta reconstrucción en
   detalle en cada uno de los problemas del resto del tema.

## ¿Cuándo funciona la programación dinámica?

No todos los problemas son buenos candidatos para programación dinámica.
Hay tres propiedades que conviene comprobar antes de intentarlo, y es
importante entender que no todas cumplen el mismo papel: una es necesaria
para que el algoritmo sea *correcto*, y las otras dos son necesarias para
que, además, sea *rápido*.

- **Subestructura óptima.** La solución óptima del problema grande se
  puede construir a partir de soluciones óptimas de los subproblemas más
  pequeños. Esta propiedad es la que garantiza que el algoritmo devuelve
  la solución óptima: sin ella, la ecuación de recurrencia que
  planteemos, por bien que la memoicemos o la tabulemos, simplemente
  estaría calculando otra cosa.
- **Solapamiento de subproblemas.** Al resolver el problema de forma
  recursiva, los mismos subproblemas vuelven a aparecer una y otra vez en
  distintas ramas de la recursión (como vimos con $f_{n-2}$ en Fibonacci).
  Si esto no ocurre —si cada subproblema aparece como mucho una vez, como
  pasa típicamente en Divide y Vencerás— memoizar no aporta nada: no hay
  ningún trabajo repetido que evitar.
- **Número polinomial de subproblemas distintos.** Aunque haya
  solapamiento, si el número de subproblemas *distintos* sigue siendo
  exponencial en el tamaño de la entrada, memoizar no sirve de mucho: la
  fórmula $\#\text{subproblemas distintos} \times \text{tiempo por
  subproblema}$ seguirá dando un resultado exponencial.

La primera propiedad, subestructura óptima, es la que garantiza
*corrección*: que el algoritmo, cuando termine, dé la respuesta correcta.
Las otras dos, solapamiento de subproblemas y un número polinomial de
subproblemas distintos, son las que garantizan *eficiencia*: que el
algoritmo, además de correcto, sea rápido. Las tres juntas son las que
hacen que programación dinámica valga la pena frente a la recursión
ingenua o frente al backtracking del tema anterior, y son exactamente las
propiedades que iremos comprobando, problema a problema, en el resto del
tema: la mochila 0/1, el recorrido turístico por Manhattan, los caminos
mínimos en un DAG, y el cambio de monedas.
