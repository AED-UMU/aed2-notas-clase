# Tema 1. Análisis de algoritmos

Cuando decimos que un algoritmo "funciona", normalmente queremos decir algo
más que "produce la salida correcta": queremos decir que la produce
*usando pocos recursos*. Un algoritmo que ordena un millón de números en
tres segundos es, en la práctica, muy distinto de otro que tarda tres
horas, aunque ambos sean correctos. A ese segundo aspecto —cuántos
recursos consume un algoritmo, y cómo ese consumo crece a medida que el
problema se hace más grande— lo llamamos **eficiencia**, y es el objeto de
estudio de este primer tema.

Los recursos que nos podrían interesar son varios: tiempo de CPU, memoria
principal, accesos a disco, comunicaciones entre procesadores, etc. En
esta asignatura nos centraremos casi exclusivamente en el **tiempo de
ejecución**, por ser el recurso más habitual a la hora de comparar
algoritmos, aunque muchas de las herramientas que desarrollaremos se
podrían aplicar igualmente a otros recursos.

## El problema de medir el tiempo

Medir el tiempo de un algoritmo "de verdad", cronómetro en mano, tiene un
problema evidente: el resultado depende del ordenador donde se ejecute,
del lenguaje de programación, del compilador, de la carga del sistema en
ese momento... Dos implementaciones del mismo algoritmo, una en un
portátil de hace diez años y otra en un servidor moderno, pueden dar
tiempos radicalmente distintos sin que eso diga nada interesante sobre el
algoritmo en sí. Necesitamos, por tanto, un **modelo de coste** que nos
permita hablar del tiempo de un algoritmo de forma abstracta, independiente
de la máquina concreta que lo ejecute. Ese modelo —el modelo RAM— es el
punto de partida del tema.

A partir de él podremos contar, para un algoritmo dado, cuántas
instrucciones elementales ejecuta en función del **tamaño de la entrada**
$n$. Pero enseguida nos encontraremos con que ese conteo no es una única
función: para una misma entrada de tamaño $n$, unos datos concretos hacen
que el algoritmo termine antes y otros hacen que tarde más. Esto nos
llevará a distinguir entre el **caso mejor**, el **caso peor** y el
**caso promedio**.

## De fórmulas exactas a notaciones asintóticas

Contar instrucciones con precisión produce fórmulas como
$t(n) = (c_{13}+c_{14})n^3 + (c_{12}+c_{13})n^2 + (c_{11}+c_{12})n + c_{11}$, cargadas de constantes que
dependen del compilador o de la máquina y que, para tamaños de entrada
grandes, resultan irrelevantes frente al término que crece más deprisa.
Las **notaciones asintóticas** ($O$, $\Omega$, $\Theta$) son la
herramienta matemática que nos permite prescindir de esas constantes y
quedarnos solo con la forma en que el tiempo crece cuando $n$ se hace
grande. Con ellas podremos, por fin, comparar algoritmos de manera
rigurosa y independiente de la implementación.

## Algoritmos recursivos y ecuaciones de recurrencia

Muchos algoritmos —especialmente los que dividen un problema en
subproblemas más pequeños, tema central de la asignatura a partir del
tema 2— se definen de forma recursiva, y su tiempo de ejecución se expresa
de forma natural como una **ecuación de recurrencia**: el tiempo para un
tamaño $n$ en función del tiempo para tamaños menores. Dedicaremos una
parte importante del tema a desarrollar las técnicas para resolver estas
ecuaciones: el método de expansión, el árbol de recurrencias, el teorema
maestro y el teorema de eliminación de la condición, que nos permitirá
tratar con rigor los suelos y techos que aparecen inevitablemente cuando
se divide un problema en partes de tamaño entero.

## Validar la teoría con la práctica

Por último, el análisis teórico no siempre es sencillo, y a veces interesa
contrastarlo con la realidad. El tema termina con una introducción al
**análisis experimental de algoritmos**: cómo diseñar una batería de
mediciones y usar regresión para verificar (o refutar) una hipótesis sobre
el orden de crecimiento de un algoritmo.

## Hoja de ruta

El tema se organiza en los siguientes bloques, cada uno con su propio
capítulo:

1. **Tiempo de ejecución**: concepto de eficiencia, modelo RAM, casos
   mejor/peor/promedio y la técnica de conteo de instrucciones mediante
   sumatorios.
2. **Notaciones asintóticas**: definiciones formales de $O$, $\Omega$ y
   $\Theta$, sus propiedades, la jerarquía habitual de órdenes de
   crecimiento, las variantes multivariable y condicional, y el teorema
   de eliminación de la condición.
3. **Ecuaciones de recurrencia**: por qué aparecen, cómo resolverlas
   (expansión, árbol de recurrencias, teorema maestro, tratamiento de
   suelos y techos) y el caso particular de las recurrencias de tipo
   Fibonacci.
4. **Análisis experimental**: metodología de regresión sobre mediciones
   reales, con un ejemplo completo midiendo y ajustando el tiempo de
   ejecución del Fibonacci iterativo.

Como en el resto de la asignatura, cada concepto se acompaña de ejemplos
en C++ que se compilan y ejecutan de verdad, y de gráficas generadas con
código Python real, para que las notas sean tanto una referencia teórica
como un conjunto de ejemplos reproducibles.
