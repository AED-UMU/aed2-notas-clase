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

# Notaciones asintóticas

## ¿Por qué las necesitamos?

Dado un algoritmo concreto, ya sabemos —del capítulo anterior— cómo
obtener una expresión exacta para su tiempo en el caso mejor, en el peor
o, con más esfuerzo, en el promedio. Sin embargo, esas expresiones
exactas tienen dos problemas si lo que queremos es comparar algoritmos
entre sí. Primero, dependen de constantes ($c_1, c_2,\dots$) que a su vez
dependen de factores completamente ajenos al algoritmo: el compilador, el
lenguaje, la máquina concreta. Segundo, cuando el tiempo es una suma de
varios términos, como $t(n) = c_1 n + c_2 n^2 + (c_3+c_4)n^3$, para
tamaños de entrada grandes hay términos que se vuelven irrelevantes frente
a otros: si $n$ es muy grande, el término $n^3$ domina completamente a los
términos en $n$ y $n^2$, que apenas importan.

Las **notaciones asintóticas** son la herramienta que nos permite hablar
de cómo crece el tiempo de un algoritmo prescindiendo de ambos problemas:
ignoran las constantes multiplicativas (los factores externos al
algoritmo) y se centran en el comportamiento para tamaños de entrada
*suficientemente grandes* (de ahí "asintótico"). Usaremos tres
notaciones: $O(f)$, el **orden de complejidad**, que acota superiormente
el crecimiento; $\Omega(f)$, el **orden inferior**, que lo acota
inferiormente; y $\Theta(f)$, el **orden exacto**, que combina ambas
cotas. Estas tres notaciones son las que nos permitirán, en el resto de la
asignatura, categorizar y comparar algoritmos que resuelven el mismo
problema de forma rigurosa e independiente de la implementación concreta.

## Definiciones

### Orden de complejidad: $O(f)$

```{admonition} Definición: $O(f)$
:class: note
Dada $f\colon \mathbb{N}\to\mathbb{R}^{+}$, el conjunto $O(f)$ está
formado por las funciones de $\mathbb{N}$ en $\mathbb{R}^{+}$ acotadas
superiormente por un múltiplo real positivo de $f$, para valores de $n$
suficientemente grandes:

$$
O(f) = \left\{\, t : \mathbb{N} \to \mathbb{R}^{+} \;\middle|\; \exists d \in \mathbb{R}^{+},\, \exists n_{0} \in \mathbb{N},\, \forall n \ge n_{0} : t(n) \le d \cdot f(n) \right\}.
$$
```

Conviene remarcar, ya desde la definición, que $O(f)$ es un **conjunto de
funciones**, no un número ni una función concreta: cuando escribimos
$t(n)\in O(f)$ estamos afirmando que la función $t$ pertenece a ese
conjunto. Informalmente, $t(n)\in O(f)$ significa que $t(n)$ no crece más
rápido que $f(n)$ asintóticamente, es decir, a partir de un cierto $n_0$
en adelante. La definición está construida precisamente para poder
eliminar tanto las constantes como los términos de menor peso: por
ejemplo,

$$t(n) = an^2 + bn + n\log_2 n + c \quad\Longrightarrow\quad t(n)\in O(n^2),$$

ya que basta tomar $d$ suficientemente grande (por ejemplo,
$d=a+|b|+|c|+1$, para $n$ grande) y $n_0$ suficientemente grande para que
la desigualdad $t(n)\le d\cdot n^2$ se cumpla a partir de ahí; los
términos $bn$, $n\log_2 n$ y $c$ quedan "absorbidos" por el margen que da
la constante $d$.

### Orden de complejidad: representación gráfica

Un ejemplo muy simple ilustra la idea: $3n+7 \in O(n)$ porque existen una
constante $d$ y un umbral $n_0$ tales que, para todo $n\geq n_0$, se
cumple $3n+7 \leq d\cdot n$. Concretamente, $d=4$ y $n_0=7$ funcionan: para
$n\geq 7$, $3n+7\leq 4n$ (compruébese que en $n=7$ ambos lados valen $28$,
y que a partir de ahí la recta $4n$ crece más deprisa que $3n+7$).
Reproducimos esta comprobación gráficamente en el cuaderno
[Notaciones asintóticas: gráfica](02-notaciones-asintoticas-grafica.md).

### Propiedades de $O$

La definición de $O$ tiene una serie de propiedades básicas, que se
deducen directamente de ella y que resultan muy útiles a la hora de
trabajar con la notación sin tener que volver cada vez a los
cuantificadores $\exists d,\exists n_0,\forall n$:

- $t \in O(t)$: toda función está acotada por un múltiplo de sí misma
  (basta $d=1$).
- $t\in O(f)$ si y solo si $O(t)\subseteq O(f)$.
- $O(f)=O(t)$ si y solo si $f \in O(t)$ y $t \in O(f)$.
- **Transitividad**: si $f \in O(g)$ y $g \in O(h)$, entonces $f \in O(h)$.

Además de estas propiedades básicas, hay una serie de propiedades
prácticas que simplifican enormemente los cálculos con constantes y sumas
de funciones:

- $O(c)=O(d)$ para todo par de constantes positivas $c,d$: todas las
  funciones constantes están en la misma clase.
- $O(af)=O(f)$, para cualquier constante $a>0$: multiplicar por una
  constante no cambia el orden.
- Si $f \in O(g)$, entonces $O(f+g)=O(g)$: el término dominado desaparece
  al sumarlo con el dominante.
- Si $\displaystyle\lim_{n\to\infty}\frac{f(n)}{g(n)}=0$, entonces
  $f \in O(g)$: el límite del cociente da un criterio práctico y muy
  habitual para verificar pertenencia a $O$.

### Consecuencias de las propiedades

De las propiedades anteriores se deducen varios hechos que usaremos
constantemente. En primer lugar, todas las constantes positivas cumplen
$O(c)=O(1)$, así que en vez de escribir $O(5)$, $O(100)$, etc.,
simplemente escribimos $O(1)$. En segundo lugar, si $p$ y $q$ son
polinomios del mismo grado, entonces $O(p)=O(q)$; y si $p$ tiene grado
$k$, entonces $O(p)=O(n^k)$ — es decir, el orden de un polinomio depende
únicamente de su grado, no de sus coeficientes ni de los términos de
grado menor.

En tercer lugar, hay una jerarquía de órdenes de crecimiento habituales
que conviene memorizar, ya que aparecerá una y otra vez a lo largo de la
asignatura:

$$
O(1) \subset O(\log n) \subset O(n) \subset O(n\log n) \subset O(n(\log n)^2) \subset O(n^{1.001\dots})
$$

$$
\subset O(n^2) \subset O(n^3) \subset \dots \subset O(2^n) \subset O(n!) \subset O(n^n).
$$

Como ejercicio de manejo de esta jerarquía, cabe preguntarse dónde encaja
$O(3^n)$: como $3^n = (3/2)^n \cdot 2^n$ y $(3/2)^n\to\infty$, se tiene que
$2^n \in O(3^n)$ pero $3^n \notin O(2^n)$; por otro lado $3^n \in O(n!)$
(el factorial crece más rápido que cualquier exponencial de base fija).
Así pues, $O(3^n)$ se sitúa estrictamente entre $O(2^n)$ y $O(n!)$. De
forma parecida, $O(n^3 2^n)$ se sitúa entre $O(2^n)$ y $O(3^n)$: el
factor $n^3$ es *subexponencial* (para cualquier $\varepsilon>0$,
$n^3 \in O((1+\varepsilon)^n)$), así que $n^3 2^n$ crece más rápido que
$2^n$ pero, tomando $\varepsilon$ suficientemente pequeño, más despacio
que $3^n = (1+\tfrac12)^n \cdot 2^n$.

Por último, apliquemos todo esto al ejemplo que hemos venido usando: si
$t(n) = an^2+bn+n\log_2 n + c$, ¿cuál es su orden? El término dominante es
$an^2$ (un polinomio de grado 2 crece más rápido que $n\log_2 n$, que a su
vez crece más rápido que $bn$ o que la constante $c$), así que, usando
que $O(f+g)=O(g)$ cuando $f\in O(g)$ de forma reiterada, concluimos
$t(n) \in O(n^2)$.

### Orden inferior: $\Omega(f)$

La notación $O$ solo nos da una cota superior: nos dice que un algoritmo
no es *peor* que cierto orden, pero no nos dice si es realmente así de
malo. Para expresar cotas inferiores —que un algoritmo necesita *al
menos* tanto tiempo como cierto orden— usamos $\Omega$.

```{admonition} Definición: $\Omega(f)$
:class: note
Dada $f\colon \mathbb{N}\to\mathbb{R}^{+}$, el conjunto $\Omega(f)$ está
formado por las funciones acotadas inferiormente por un múltiplo real
positivo de $f$, para valores de $n$ suficientemente grandes:

$$
\Omega(f) = \left\{\, t : \mathbb{N} \to \mathbb{R}^{+} \;\middle|\; \exists c \in \mathbb{R}^{+},\, \exists n_{0} \in \mathbb{N},\, \forall n \ge n_{0} : t(n) \ge c \cdot f(n) \right\}.
$$
```

Igual que $O(f)$, $\Omega(f)$ es un conjunto de funciones. Informalmente,
$t(n)\in\Omega(f)$ significa que $t(n)$ crece al menos tan rápido como
$f(n)$ asintóticamente. Sobre el mismo ejemplo de antes,
$t(n)=an^2+bn+n\log_2 n+c \Rightarrow t(n)\in\Omega(n^2)$, ya que el
término $an^2$ también proporciona una cota inferior del mismo orden.

Las propiedades de $\Omega$ son completamente análogas, cambiando el
sentido de las desigualdades: $t\in\Omega(t)$; $t\in\Omega(f)$ si y solo
si $\Omega(t)\supseteq\Omega(f)$ (nótese que aquí el contenido se invierte
respecto a $O$); $\Omega(f)=\Omega(t)$ si y solo si $f\in\Omega(t)$ y
$t\in\Omega(f)$; y $t\in O(f)$ si y solo si $f\in\Omega(t)$ (la relación
que conecta ambas notaciones), además de la transitividad habitual.
También son análogas las propiedades prácticas: $\Omega(c)=\Omega(d)$
para constantes positivas; $\Omega(af)=\Omega(f)$; si $f\in\Omega(g)$ (lo
que equivale a $g\in O(f)$), entonces $\Omega(f+g)=\Omega(f)$; y si
$\lim_{n\to\infty} f(n)/g(n)=\infty$, entonces $f\in\Omega(g)$.

Como consecuencia, $\Omega(c)=\Omega(1)$, y si $p,q$ son polinomios del
mismo grado $\Omega(p)=\Omega(q)$ (y si $p$ tiene grado $k$,
$\Omega(p)=\Omega(n^k)$). La jerarquía de órdenes es exactamente la misma
que para $O$, pero con las inclusiones invertidas:

$$
\Omega(1) \supset \Omega(\log n) \supset \Omega(n) \supset \Omega(n\log n) \supset \Omega(n(\log n)^2) \supset \Omega(n^{1.001\dots})
$$

$$
\supset \Omega(n^2) \supset \Omega(n^3) \supset \dots \supset \Omega(2^n) \supset \Omega(n!) \supset \Omega(n^n).
$$

### Orden exacto: $\Theta(f)$

Cuando una función está acotada simultáneamente por arriba y por abajo
por (múltiplos de) la misma $f$, decimos que tiene *orden exacto* $f$.

```{admonition} Definición: $\Theta(f)$
:class: note
Dada $f\colon \mathbb{N}\to\mathbb{R}^{+}$, el conjunto $\Theta(f)$ está
formado por las funciones acotadas superior e inferiormente por sendos
múltiplos reales positivos de $f$, para $n$ suficientemente grande:

$$
\Theta(f) = \left\{\, t \;\middle|\; \exists c_1,c_2 \in \mathbb{R}^{+},\, \exists n_{0},\, \forall n \ge n_{0} : c_1 f(n) \le t(n) \le c_2 f(n) \right\}.
$$
```

Equivalentemente, $\Theta(f) = O(f) \cap \Omega(f)$: pedir que $t\in
\Theta(f)$ es pedir a la vez que $t\in O(f)$ y $t\in\Omega(f)$.
Informalmente, $t(n)\in\Theta(f)$ significa que $t(n)$ crece exactamente
al mismo ritmo asintótico que $f(n)$ (salvo constantes). En nuestro
ejemplo recurrente, $t(n)=an^2+bn+n\log_2n+c \Rightarrow t(n)\in
\Theta(n^2)$, ya que hemos visto que está tanto en $O(n^2)$ como en
$\Omega(n^2)$.

Las propiedades de $\Theta$ combinan las de $O$ y $\Omega$: $t\in\Theta(f)$
si y solo si $f\in\Theta(t)$ (simetría); $t\in\Theta(f)$ si y solo si
$t\in O(f)$ y $f\in O(t)$; y se cumple la transitividad habitual. También
$\Theta(c)=\Theta(d)$ para constantes positivas, $\Theta(af)=\Theta(f)$,
si $f\in O(g)$ entonces $\Theta(f+g)=\Theta(g)$, y si
$\lim_{n\to\infty}f(n)/g(n)=c\in\mathbb{R}^{+}$ (un límite finito y
distinto de cero) entonces $f\in\Theta(g)$. Hay, sin embargo, una
diferencia importante respecto a $O$ y $\Omega$: como $\Theta(f)$ combina
una cota inferior y una superior, no tiene sentido hablar de "$\Theta(f)
\subset \Theta(g)$" del mismo modo que con $O$ o $\Omega$ — los órdenes
exactos no forman una cadena de inclusiones, sino clases de equivalencia
distintas entre sí.

### Órdenes de un algoritmo

Hasta ahora hemos hablado de $O$, $\Omega$ y $\Theta$ aplicados a
funciones cualesquiera. Cuando hablamos del orden *de un algoritmo*,
usamos estas notaciones sobre las funciones $t_m(n)$ y $t_M(n)$ que ya
conocemos del capítulo anterior:

- Si $t_m(n)\in\Omega(f(n))$, decimos que el algoritmo **es** $\Omega(f(n))$.
- Si $t_M(n)\in O(f(n))$, decimos que el algoritmo **es** $O(f(n))$.
- Si existe una $f(n)$ tal que el algoritmo es a la vez $\Omega(f(n))$ y
  $O(f(n))$, decimos que el algoritmo tiene **orden exacto** $\Theta(f(n))$.
- Si no existe tal $f(n)$, el algoritmo **no tiene orden exacto**: el
  caso mejor y el caso peor están en clases asintóticas distintas.

Por ejemplo, la búsqueda con centinela del capítulo anterior no tiene
orden exacto: su caso mejor es $\Theta(1)$ y su caso peor es $\Theta(n)$,
que son órdenes distintos. En cambio, el Fibonacci iterativo sí tiene
orden exacto $\Theta(n)$, porque vimos que $t_m(n)=t_M(n)=a+bn$: caso
mejor y caso peor coinciden en el mismo orden.

## Notaciones multivariable

El tiempo de un algoritmo no siempre depende de un único tamaño de
entrada. Un algoritmo puede recibir, por ejemplo, dos parámetros de
tamaño independientes, y entonces su tiempo es una función
$f\colon\mathbb{N}^m\to\mathbb{R}^{+}$, como en $t(n,l)=l\cdot n^2$. Las
notaciones $O$, $\Omega$ y $\Theta$ se extienden a este contexto de forma
completamente análoga, sustituyendo $n\geq n_0$ por, por ejemplo,
$n_1\geq n_{0,1}, \dots, n_m\geq n_{0,m}$ en las definiciones.

Un ejemplo típico de AED1 es un algoritmo sobre grafos cuyo tiempo depende
tanto del número de vértices como del número de aristas: si
$t(|V|,|E|) = k_1|V| + k_2|E| + k_3$, entonces
$t(|V|,|E|)\in\Theta(|V|+|E|)$.

Como ejercicio, consideremos $t(n,m,r) = nmr+mr^2+nr+n^3+n^2r$: ¿cuál es
su orden? A diferencia del caso de una variable, aquí no podemos comparar
directamente los términos entre sí sin más información, porque
$n,m,r$ son variables independientes: para ciertos valores relativos
domina un término y para otros domina otro (por ejemplo, si $r$ crece
mucho más rápido que $n$ y $m$, el término $mr^2$ puede dominar a $n^3$; y
viceversa si $n$ crece mucho más rápido). Sin fijar una relación entre las
variables, lo único correcto es mantener todos los términos que no estén
dominados término a término por otro, obteniendo

$$t(n,m,r) \in O\!\left(n^3+n^2r+nmr+mr^2+nr\right),$$

sin poder simplificar más la expresión salvo que se conozca (o se asuma)
alguna relación adicional entre $n$, $m$ y $r$.

## Notaciones condicionales

A veces interesa estudiar el tiempo de un algoritmo únicamente para
ciertos tamaños de entrada, no para todos, porque para esos tamaños los
cálculos se simplifican mucho: un bucle que duplica su índice en cada
iteración es especialmente fácil de contar cuando $n=2^k$, y uno que
avanza de cinco en cinco, cuando $n$ es múltiplo de 5. Para expresar esto
formalmente se introduce el **orden condicionado** $O(f\mid P)$, dado un
predicado $P$ sobre $n$:

$$
O(f \mid P) = \left\{\, t \;\middle|\; \exists d,\, \exists n_{0},\, \forall n \ge n_{0} : P(n) \Rightarrow t(n) \le d \cdot f(n) \right\},
$$

y de manera análoga se definen $\Omega(f\mid P)$ y $\Theta(f\mid P)$: la
cota solo se exige para los $n$ que cumplen el predicado $P$, y es
irrelevante lo que ocurra para los que no lo cumplen. Por ejemplo, decir
que un algoritmo es $\Theta(\log n \mid n=2^k)$ expresa con precisión que
la garantía solo se hace sobre las entradas cuyo tamaño es potencia de 2.

Veamos un primer ejemplo concreto y ejecutable:

```{code-cell}
#include <iostream>
using namespace std;

void ejemplo_simple(int n) {
    int cont = 0;
    for (int i = 1; i <= n; i *= 2) {
        ++cont;
    }
    cout << "n = " << n << " -> iteraciones = " << cont << endl;
}

int main_doble() {
    for (int k = 0; k <= 6; ++k) {
        int n = 1 << k;   // n = 2^k
        ejemplo_simple(n);
    }
    return 0;
}

main_doble();
```

En `ejemplo_simple`, la variable `i` se duplica en cada iteración
($1,2,4,8,\dots$) hasta superar `n`. Si suponemos que $n=2^k$ para algún
entero $k\geq 0$, el bucle se ejecuta exactamente para
$i=1,2,4,\dots,2^k=n$, es decir, $k+1 = \log_2 n + 1$ veces. Por tanto,
bajo esa condición, el algoritmo es
$\Theta(\log n \mid n=2^k \text{ para algún } k\geq0)$: la salida del
programa confirma que el número de iteraciones crece efectivamente como
$\log_2 n + 1$ para cada potencia de dos.

El segundo ejemplo avanza de cinco en cinco. Si suponemos que $n=5k$, los
cálculos vuelven a simplificarse:

```{code-cell}
void ejemplo_cinco(int n) {
    int cont = 0;
    for (int i = 1; i <= n; i += 5) {
        ++cont;
    }
    cout << "n = " << n << " -> iteraciones = " << cont << endl;
}

int main_cinco() {
    for (int k = 1; k <= 6; ++k) {
        ejemplo_cinco(5 * k);   // n = 5k
    }
    return 0;
}

main_cinco();
```

Con $n=5k$, la variable `i` toma los valores $1, 6, 11, \dots, n-4$: son
exactamente $k=n/5$ iteraciones. El bucle termina de forma normal, así que
su cabecera se evalúa una vez más que su cuerpo. Llamando $c_k$ al coste
de la línea $k$ de la celda (la línea 6 solo imprime el resultado del
ejemplo y no la contamos):

| Línea | Coste | Veces |
|:-----:|:-----:|:-----:|
| 2 | $c_2$ | $1$ |
| 3 | $c_3$ | $\frac{n}{5}+1$ |
| 4 | $c_4$ | $\frac{n}{5}$ |

y por tanto $t(n) = \frac{c_3+c_4}{5}\,n + (c_2+c_3)$, es decir, el
algoritmo es $\Theta(n\mid n=5k)$. (Para un $n$ cualquiera el número de
iteraciones sería $\lceil n/5\rceil$, y la cuenta exacta se complica
ligeramente, aunque, como enseguida veremos, el orden no cambia.)

### ¿Se puede quitar la condición?

Un orden condicionado es una afirmación más débil que uno sin condición:
no dice nada sobre los tamaños que no cumplen el predicado. Lo natural es
preguntarse si el resultado obtenido para $n=2^k$ (o para $n=5k$) se
extiende a todos los $n$. La intuición dice que sí: si $n$ no es potencia
de 2, está entre dos potencias consecutivas, $2^k < n < 2^{k+1}$, y si el
tiempo no decrece al aumentar $n$, $t(n)$ queda atrapado entre
$t(2^k)$ y $t(2^{k+1})$. Para que esas dos cotas tengan el mismo orden
hace falta además que $f$ no "dé saltos" al multiplicar su argumento por
una constante. Esto es justo lo que formaliza el siguiente teorema.

```{admonition} Definición: función de crecimiento suave
:class: note
Una función $f$ es de **crecimiento suave** si es eventualmente no
decreciente y, para un entero $b\geq2$, $f(bn)\in\Theta(f(n))$.
```

```{admonition} Teorema de eliminación de la condición
:class: note
Sean $t(n)$ y $f(n)$ funciones eventualmente positivas y sea $b\geq 2$
una constante entera. Si:

- $t(n)$ es eventualmente no decreciente, y
- $f(n)$ es de crecimiento suave (eventualmente no decreciente y
  $f(bn)\in\Theta(f(n))$),

entonces

$$
t(n)\in\Theta(f(n)\mid n=b^k) \;\Rightarrow\; t(n)\in\Theta(f(n)),
\qquad
t(n)\in\Theta(f(n)\mid n=b\cdot k) \;\Rightarrow\; t(n)\in\Theta(f(n)).
$$

El resultado también es válido para $O$ y $\Omega$.
```

```{admonition} En este curso: solo hay que comprobar $f$
:class: important
En esta asignatura, el tiempo de ejecución $t(n)$ será **siempre**
eventualmente no decreciente. Es lo lógico: cuanto mayor es la entrada,
más tarda el algoritmo (o, como mínimo, no tarda menos). Por tanto, la
primera hipótesis del teorema la daremos siempre por cierta, y **lo único
que hay que comprobar es que $f(n)$ sea de crecimiento suave**.
```

Aplicándolo a los dos ejemplos anteriores:

- $\Theta(\log n\mid n=2^k)\Rightarrow\Theta(\log n)$, ya que $\log n$ es
  no decreciente y $\log(2n)=\log 2+\log n\in\Theta(\log n)$.
- $\Theta(n\mid n=5k)\Rightarrow\Theta(n)$, ya que $n$ es no decreciente y
  $5n\in\Theta(n)$.

Casi todas las funciones que aparecen en esta asignatura son de
crecimiento suave: $\log n$, $n$, $n\log n$, $n^2$ y, en general,
$n^c\log^d n$. Las exponenciales, en cambio, no lo son: con $f(n)=2^n$,
$f(2n)=4^n=2^n\cdot 2^n$, y el cociente $f(2n)/f(n)=2^n$ no está acotado
por ninguna constante. Por eso, antes de aplicar el teorema, hay que
comprobar siempre que la función $f$ del orden obtenido es de
crecimiento suave.

En la práctica, este teorema es el que nos permite trabajar con
comodidad: suponemos que $n$ tiene la forma que simplifica los cálculos,
obtenemos el orden condicionado y, si $f$ es de crecimiento suave,
eliminamos la condición. Lo usaremos constantemente en el capítulo de
[ecuaciones de recurrencia](03-ecuaciones-recurrencia.md), donde las
divisiones del tamaño del problema hacen que la suposición $n=b^k$ sea
casi obligada.
