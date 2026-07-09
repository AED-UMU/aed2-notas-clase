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

# Mochila fraccionaria

El primer algoritmo voraz clásico del tema resuelve una variante del
problema de la mochila que ya conocemos bien: en los
[temas 3](../tema3-backtracking/03-mochila01.md) y
[4](../tema4-programacion-dinamica/01-mochila01.md) vimos la mochila
0/1 —cada objeto se coge entero o no se coge— resuelta por backtracking
y por programación dinámica, respectivamente. Aquí cambiamos una única
regla: los objetos se pueden **fraccionar**. Esa diferencia,
aparentemente pequeña, tiene una consecuencia enorme: mientras que la
mochila 0/1 es NP-completa, la mochila fraccionaria admite un algoritmo
voraz que la resuelve en tiempo polinomial *y* de forma óptima.

```{admonition} Descripción del problema
:class: note
Tenemos $n$ objetos $O=\{1,\dots,n\}$, cada uno con un peso $p_i>0$ y un
beneficio $b_i>0$. Queremos llenar una mochila de capacidad máxima $M$,
metiendo objetos (o fracciones de objetos, ya que ahora sí se pueden
partir) sin superar esa capacidad, de forma que se maximice el beneficio
total.

Una solución se representa como una tupla $S=(x_1,\dots,x_n)$ con
$0\leq x_i\leq 1$, donde $x_i$ es la fracción del objeto $i$ que
metemos en la mochila; el beneficio de $S$ es $b(S)=\sum_i b_i x_i$, y es
válida si $\sum_i p_i x_i \leq M$.
```

Por ejemplo, para $n=3$, $M=20$ y

$$p=(18, 15, 10), \qquad b=(25, 24, 15),$$

dos soluciones candidatas son $S_1=(1, 2/15, 0)$, con beneficio
$25\cdot1 + 24\cdot\frac{2}{15} = 28{,}2$, y
$S_2=(0, 2/3, 1)$, con beneficio $24\cdot\frac23 + 15\cdot1 = 31$. Ambas
son soluciones válidas (obsérvese que $S_2$ usa exactamente
$15\cdot\frac23+10=20=M$ de capacidad), y $S_2$ es claramente mejor que
$S_1$. Pero, como veremos más abajo, ninguna de las dos es en realidad la
mejor solución posible para esta instancia: el algoritmo voraz correcto
va a hacerlo todavía mejor que ambas.

## El esquema iterativo

Como en todo algoritmo voraz, la idea es construir la solución paso a
paso mientras queden objetos por decidir y capacidad libre en la
mochila: en cada paso escogemos un objeto sobre el que todavía no hemos
decidido nada, decidimos cuánto meter de él, y actualizamos la capacidad
restante en consecuencia. Lo único que falta especificar es el criterio
para escoger, en cada paso, *qué* objeto atacar primero —la decisión
voraz propiamente dicha—. Y aquí conviene ser cuidadosos, porque hay más
de un criterio "razonable" a primera vista, y no todos funcionan.

## Dos criterios que fallan

### Contraejemplo (a): priorizar por beneficio

El primer criterio que a uno se le podría ocurrir es el más directo:
como queremos maximizar el beneficio, démosle prioridad a los objetos
con mayor beneficio, y metamos de cada uno todo lo que quepa. Veamos que
este criterio falla con $n=4$, $M=10$ y

$$p=(10, 3, 3, 4), \qquad b=(10, 9, 9, 9).$$

El objeto $1$ tiene el mayor beneficio ($b_1=10$), así que este criterio
lo elige primero; como $p_1=10$ cabe justo en la capacidad $M=10$, se
mete entero, la mochila se llena por completo, y el algoritmo termina
sin llegar a considerar los demás objetos. El beneficio total obtenido
es $10$. Pero fijémonos en la alternativa de coger los objetos $2$, $3$
y $4$: sus pesos suman $3+3+4=10=M$ (caben justo también), y su
beneficio conjunto es $9+9+9=27$, casi tres veces más. Priorizar
únicamente por beneficio ignora por completo el peso que cada objeto
"cuesta" para conseguir ese beneficio, y por eso puede llevarnos a una
solución muy alejada de la óptima.

### Contraejemplo (b): priorizar por menor peso

El criterio opuesto tampoco funciona: priorizar los objetos que menos
peso ocupan (razonando que así "caben más cosas") tampoco garantiza
optimalidad. Con $n=2$, $M=10$ y

$$p=(10, 9), \qquad b=(10, 1),$$

este criterio elige primero el objeto $2$, por tener menor peso
($p_2=9<p_1=10$); como cabe entero, se mete completo, dejando solo
$1$ de capacidad libre; del objeto $1$ solo se puede meter la fracción
$1/10$, aportando un beneficio de $10\cdot\frac{1}{10}=1$. El beneficio
total es $1+1=2$. En cambio, coger directamente el objeto $1$ entero
(que cabe perfectamente, $p_1=10=M$) da un beneficio de $10$, cinco
veces mejor. Priorizar por peso, igual que priorizar por beneficio,
ignora la mitad de la información relevante del problema.

Verifiquemos ambos contraejemplos ejecutando el código:

```{code-cell}
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;

struct Objeto {
    double peso;
    double beneficio;
    int id;
};

bool compararBeneficio(const Objeto& a, const Objeto& b) {
    return a.beneficio > b.beneficio;
}
bool compararPeso(const Objeto& a, const Objeto& b) {
    return a.peso < b.peso;
}

pair<double, vector<double>> mochilaGenerica(
    vector<Objeto> objetos, double capacidad,
    bool (*cmp)(const Objeto&, const Objeto&)
) {
    int n = objetos.size();
    vector<double> S(n, 0.0);
    sort(objetos.begin(), objetos.end(), cmp);

    double beneficioTotal = 0.0;
    double pesoRestante = capacidad;
    for (const auto& obj : objetos) {
        if (pesoRestante == 0) break;
        if (obj.peso <= pesoRestante) {
            S[obj.id] = 1.0;
            beneficioTotal += obj.beneficio;
            pesoRestante -= obj.peso;
        } else {
            double fraccion = pesoRestante / obj.peso;
            S[obj.id] = fraccion;
            beneficioTotal += obj.beneficio * fraccion;
            pesoRestante = 0;
        }
    }
    return {beneficioTotal, S};
}

int main_demo1() {
    cout << "Contraejemplo (a): prioridad por beneficio" << endl;
    vector<Objeto> obj_a = {{10, 10, 0}, {3, 9, 1}, {3, 9, 2}, {4, 9, 3}};
    auto [b_a, S_a] = mochilaGenerica(obj_a, 10, compararBeneficio);
    cout << "  beneficio obtenido = " << b_a << " (optimo real = 27)" << endl;

    cout << "Contraejemplo (b): prioridad por menor peso" << endl;
    vector<Objeto> obj_b = {{10, 10, 0}, {9, 1, 1}};
    auto [b_b, S_b] = mochilaGenerica(obj_b, 10, compararPeso);
    cout << "  beneficio obtenido = " << b_b << " (optimo real = 10)" << endl;

    return 0;
}

main_demo1();
```

Ambas ejecuciones confirman los números calculados a mano: el criterio
por beneficio se queda en $10$ frente a un óptimo de $27$, y el criterio
por peso se queda en $2$ frente a un óptimo de $10$.

### El criterio correcto

Lo que falla en los dos criterios anteriores es que cada uno mira solo
"la mitad" del objeto —solo el beneficio, o solo el peso—, cuando lo
relevante es cuánto beneficio aporta el objeto *por unidad de peso*. El
criterio correcto es dar prioridad a los objetos con mayor **razón
beneficio-peso** $b_i/p_i$, metiendo de cada uno la mayor cantidad
posible antes de pasar al siguiente.

```{admonition} Decisión voraz
:class: tip
Ordenar los objetos de mayor a menor razón $b_i/p_i$, y llenar la
mochila recorriéndolos en ese orden, metiendo de cada uno todo lo que
quepa.
```

## El teorema del algoritmo voraz aplicado a la mochila fraccionaria

Como con el problema de la rana, la intuición de que este criterio es el
correcto no basta: hay que verificar las tres condiciones del
[teorema del algoritmo voraz](index.md) para poder afirmar con
seguridad que este algoritmo encuentra siempre la solución óptima.

- **Reducción del tamaño del problema.** Si decidimos meter una cantidad
  $x_i$ del objeto $i$, el problema que queda es exactamente el mismo
  tipo de problema —mochila fraccionaria—, pero considerando todos los
  objetos salvo el $i$-ésimo, y con capacidad restante $M-x_ip_i$. Esta
  condición se cumple de forma inmediata.
- **Propiedad de la decisión voraz.** Existe una solución óptima que
  contiene al objeto de mejor razón $b_i/p_i$ en la mayor cantidad
  posible.
- **Subestructura óptima.** Sea $S=(x_1,\dots,x_n)$ la solución óptima
  del problema con objetos $O=\{1,\dots,n\}$ y capacidad $M$. Entonces
  $S'=(x_2,\dots,x_n)$ es la solución óptima del problema con los
  objetos restantes $O'=\{2,\dots,n\}$ y capacidad $M-x_1p_1$.

De nuevo, estas dos últimas afirmaciones necesitan demostración propia.

### Lema (propiedad de la decisión voraz)

```{admonition} Lema
:class: important
Existe una solución óptima del problema de la mochila fraccionaria que
contiene al objeto de mejor razón beneficio-peso en la mayor cantidad
posible.
```

**Demostración.** Sea $S$ una solución óptima del problema, y sea $i$ el
objeto con mejor razón $b_i/p_i$ (si hay varios objetos empatados en la
mejor razón, fijamos uno cualquiera de ellos como $i$). Hay dos
posibilidades:

1. $S$ ya contiene a $i$ en la mayor cantidad posible (es decir, o bien
   $x_i=1$, o bien $x_i<1$ pero en ese caso la mochila está completamente
   llena, $\sum_j p_jx_j=M$, así que no cabría más cantidad de $i$ aunque
   quisiéramos). En este caso no hay nada que demostrar: $S$ ya es la
   solución que buscamos.

2. $S$ no contiene a $i$, o lo contiene pero no en la mayor cantidad
   posible. En este segundo caso, tiene que existir algún otro objeto
   $j\neq i$ con $x_j>0$ en $S$ (si no existiera ninguno, o bien la
   mochila estaría vacía —y entonces claramente cabría más de $i$—, o
   bien solo contendría a $i$ pero sin llenar la mochila —y de nuevo
   cabría más de $i$—; en ambos casos podríamos aumentar $x_i$ sin
   sacar nada más, contradiciendo que $S$ fuera óptima a menos que ya
   contuviera a $i$ al máximo). Como $i$ tiene la mejor razón de todos
   los objetos,

   $$\frac{b_i}{p_i} \geq \frac{b_j}{p_j}.$$

   Sea $r>0$ una cantidad de peso pequeña, y construyamos una nueva
   solución $S'$ retirando un peso $r$ del objeto $j$ y añadiendo ese
   mismo peso $r$ al objeto $i$ (es decir, reducimos $x_j$ en
   $x_j'=r/p_j$ y aumentamos $x_i$ en $x_i'=r/p_i$, de modo que el peso
   retirado y el añadido son ambos iguales a $r$, y la solución sigue
   siendo válida). El beneficio de esta nueva solución es

   $$b(S') = b(S) - b_jx_j' + b_ix_i' = b(S) + r\left(\frac{b_i}{p_i}-\frac{b_j}{p_j}\right).$$

   Distingamos dos casos según si la desigualdad de razones es estricta
   o no:

   - Si $\dfrac{b_i}{p_i} > \dfrac{b_j}{p_j}$, entonces
     $b(S') > b(S)$: hemos encontrado una solución estrictamente mejor
     que $S$. Pero esto contradice que $S$ fuera óptima. Por tanto, esta
     situación —razones estrictamente distintas mientras $S$ es
     óptima— no puede darse.
   - En consecuencia, tiene que darse necesariamente
     $\dfrac{b_i}{p_i} = \dfrac{b_j}{p_j}$, y entonces $b(S')=b(S)$: la
     nueva solución $S'$ es igual de buena que $S$, es decir, también
     óptima. Esto corresponde al caso de que $j$ tenga exactamente la
     misma razón beneficio-peso que $i$.

   En este último caso, como para cualquier $r$ podemos trasladar ese
   peso de $j$ a $i$ sin perder optimalidad, podemos repetir el proceso
   —trasladando peso desde todos los objetos distintos de $i$ que tengan
   su misma razón, y desde ningún otro— hasta que $i$ alcance la mayor
   cantidad posible dentro de una solución que sigue siendo óptima.

En cualquier caso, hemos construido (o ya teníamos) una solución óptima
que contiene al objeto $i$ de mejor razón en la mayor cantidad posible.
$\blacksquare$

### Lema (subestructura óptima)

```{admonition} Lema
:class: important
Sea $S=(x_1,\dots,x_n)$ la solución óptima del problema de la mochila
fraccionaria con objetos $O=\{1,\dots,n\}$ y capacidad $M$. Entonces
$S'=(x_2,\dots,x_n)$ es la solución óptima del problema con los objetos
restantes $O'=\{2,\dots,n\}$ y capacidad $M'=M-x_1p_1$.
```

**Demostración.** Supongamos que $S=(x_1,x_2,\dots,x_n)$ es la solución
óptima para el problema con $n$ objetos y capacidad $M$. Su beneficio es

$$b(S) = b_1x_1 + \sum_{i=2}^n b_ix_i.$$

Consideremos el subproblema $P'(O',M')$ con $O'=\{2,\dots,n\}$ (los
objetos restantes tras decidir sobre el primero) y $M'=M-x_1p_1$ (la
capacidad que queda tras esa decisión). La tupla $S'=(x_2,\dots,x_n)$ es
una solución factible de $P'$: por definición de $S$, cumple
$\sum_{i=2}^np_ix_i \leq M-x_1p_1=M'$.

Supongamos, por contradicción, que $S'$ **no** es la solución óptima de
$P'$. Entonces existe otra solución factible
$S''=(x_2'',\dots,x_n'')$ de $P'$ con beneficio estrictamente mayor:

$$b(S'') = \sum_{i=2}^n b_ix_i'' > \sum_{i=2}^n b_ix_i = b(S').$$

Construyamos entonces una nueva solución completa del problema original,
manteniendo la decisión $x_1$ sobre el primer objeto y sustituyendo el
resto por $S''$:

$$S_{new} = (x_1, x_2'',\dots,x_n'').$$

Como $S''$ es factible para $P'$ (usa como mucho $M'=M-x_1p_1$ de
capacidad), $S_{new}$ es factible para el problema original (usa como
mucho $x_1p_1 + M' = M$ de capacidad). Su beneficio es

$$b(S_{new}) = b_1x_1 + \sum_{i=2}^n b_ix_i'' > b_1x_1 + \sum_{i=2}^n b_ix_i = b(S),$$

donde la desigualdad se debe directamente a que $b(S'')>b(S')$. Es decir,
$S_{new}$ es estrictamente mejor que $S$. Pero esto contradice que $S$
fuera la solución óptima del problema original. Esta contradicción
muestra que $S'$ tiene que ser, forzosamente, la solución óptima de
$P'$. $\blacksquare$

Con estos dos lemas —y la reducción de tamaño, inmediata— las tres
condiciones del teorema del algoritmo voraz quedan verificadas para la
mochila fraccionaria: el algoritmo que ordena por razón $b_i/p_i$
descendente y llena la mochila greedily sobre ese orden encuentra
siempre la solución óptima.

## El algoritmo final

```{admonition} Algoritmo
:class: tip
1. Ordenar los objetos de mayor a menor razón $b_i/p_i$.
2. Para cada objeto, en ese orden: meter todo lo que quepa de él, y
   actualizar el peso restante.
```

```{code-cell}
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;

// reutilizamos la struct Objeto ya definida en la celda anterior
bool comparar(const Objeto& a, const Objeto& b) {
    return (a.beneficio / a.peso) > (b.beneficio / b.peso);
}

pair<double, vector<double>> mochilaFraccionaria(vector<Objeto>& objetos, double capacidad) {
    int n = objetos.size();
    vector<double> S(n, 0.0); // solucion
    sort(objetos.begin(), objetos.end(), comparar);

    double beneficioTotal = 0.0;
    double pesoRestante = capacidad;

    for (const auto& obj : objetos) {
        if (pesoRestante == 0) break;

        if (obj.peso <= pesoRestante) {
            S[obj.id] = 1.0;
            beneficioTotal += obj.beneficio;
            pesoRestante -= obj.peso;
        } else {
            double fraccion = pesoRestante / obj.peso;
            S[obj.id] = fraccion;
            beneficioTotal += obj.beneficio * fraccion;
            pesoRestante = 0;
        }
    }
    return {beneficioTotal, S};
}

int main_demo2() {
    vector<Objeto> objetos = {{18, 25, 0}, {15, 24, 1}, {10, 15, 2}};
    auto [beneficio, S] = mochilaFraccionaria(objetos, 20);

    cout << "S = (";
    for (size_t i = 0; i < S.size(); i++) {
        cout << S[i];
        if (i + 1 < S.size()) cout << ", ";
    }
    cout << ")" << endl;
    cout << "Beneficio total = " << beneficio << endl;
    return 0;
}

main_demo2();
```

El resultado, $S=(0, 1, 0{,}5)$ con beneficio $31{,}5$, es interesante de
comentar: es **mejor** que las dos soluciones candidatas $S_1$ (28,2) y
$S_2$ (31) con las que abríamos la sección. Esto es exactamente lo que
predice el teorema que acabamos de demostrar —el algoritmo voraz
encuentra *la* solución óptima, así que tiene que ser al menos tan buena
como cualquier otra solución válida que se nos pudiera ocurrir—, y de
paso deja claro por qué el lema de la decisión voraz insiste en coger el
objeto de mejor razón "en la mayor cantidad posible": $S_2$ solo mete
$2/3$ del objeto $2$ (razón $1{,}6$, la mejor de las tres) antes de
completar con el objeto $3$; el algoritmo voraz, en cambio, mete el
objeto $2$ *entero* antes de tocar ningún otro objeto, y ese único
cambio es lo que explica la diferencia de beneficio.

## Encaje en el esquema general

Instanciando el esquema general de un algoritmo voraz (visto en
[la introducción del tema](index.md)) para la mochila fraccionaria:

- $S$ es un array de tamaño $n$, inicializado a ceros (la cantidad de
  cada objeto que llevamos metida hasta el momento).
- `generarCandidatos(S)` devuelve los objetos sobre los que todavía no
  se ha tomado ninguna decisión; al principio, todos los objetos.
- `seleccionar(C)` devuelve el objeto con mayor razón $b/p$ de entre los
  candidatos.
- `factible(S, x)` es siempre cierto: cualquier objeto se puede empezar a
  meter, aunque sea parcialmente, mientras quede algo de capacidad.
- `insertar(S, x)` calcula cuánto se mete del objeto $x$ (todo si cabe
  entero, o la fracción que quepa si no) y actualiza la capacidad
  restante.
- `solución(S)` es cierto cuando la mochila está llena (o no quedan
  objetos por considerar).

Este mismo algoritmo voraz reaparecerá más adelante en la asignatura
fuera de este tema: en el [tema 3](../tema3-backtracking/03-mochila01.md)
lo usamos ya —sin demostrarlo entonces— como el **oráculo de cota
superior** dentro del backtracking con poda para la mochila 0/1: como la
versión fraccionaria siempre da un beneficio al menos tan bueno como la
versión 0/1 (relaja la restricción de no poder partir objetos), resolver
la mochila fraccionaria en cada nodo del árbol de backtracking da una
cota superior válida —y barata de calcular, gracias a este mismo
algoritmo voraz— para podar ramas que no pueden mejorar la mejor
solución 0/1 encontrada hasta el momento.

## Por qué esto no funciona para la mochila 0/1

Todo lo anterior depende de un supuesto crucial: que los objetos se
pueden fraccionar. Si esa posibilidad desaparece —si, como en la mochila
0/1, cada objeto solo se puede coger entero o no coger en absoluto—, el
mismo criterio voraz (ordenar por razón $b_i/p_i$ y coger, en ese orden,
cada objeto entero si cabe) deja de ser óptimo. El siguiente
contraejemplo, con $n=3$, $M=50$ y

$$p=(10,20,30), \qquad b=(60,100,120), \qquad b/p=(6,5,4),$$

lo muestra con claridad: el criterio voraz, aplicado sin poder
fraccionar, coge primero el objeto $1$ (razón $6$, cabe entero), luego el
objeto $2$ (razón $5$, cabe entero: $10+20=30\leq50$), y ya no le cabe el
objeto $3$ (razón $4$, pesa $30$, y solo quedan $20$ de capacidad libre).
Esto da $S_{voraz}=(1,1,0)$ con beneficio $B(S_{voraz})=160$. Pero la
solución $S=(0,1,1)$, que descarta precisamente el objeto de mejor razón
y coge los otros dos, es factible ($20+30=50\leq M$) y tiene beneficio
$B(S)=100+120=220$, notablemente mejor.

```{code-cell}
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;

// reutilizamos la struct Objeto y la funcion comparar ya definidas antes

// version voraz "adaptada" a 0/1: solo se mete el objeto entero si cabe
pair<double, vector<int>> mochilaVoraz01(vector<Objeto> objetos, double capacidad) {
    int n = objetos.size();
    vector<int> S(n, 0);
    sort(objetos.begin(), objetos.end(), comparar);

    double beneficioTotal = 0.0;
    double pesoRestante = capacidad;
    for (const auto& obj : objetos) {
        if (obj.peso <= pesoRestante) {
            S[obj.id] = 1;
            beneficioTotal += obj.beneficio;
            pesoRestante -= obj.peso;
        }
    }
    return {beneficioTotal, S};
}

int main_demo3() {
    vector<Objeto> objetos = {{10, 60, 0}, {20, 100, 1}, {30, 120, 2}};
    auto [beneficio, S] = mochilaVoraz01(objetos, 50);

    cout << "S_voraz = (";
    for (size_t i = 0; i < S.size(); i++) { cout << S[i]; if (i + 1 < S.size()) cout << ", "; }
    cout << "), beneficio = " << beneficio << endl;

    cout << "S = (0, 1, 1), beneficio = " << (100 + 120) << " <- estrictamente mejor" << endl;
    return 0;
}

main_demo3();
```

La razón de fondo por la que el argumento del lema de la decisión voraz
se rompe aquí es precisamente el paso en el que "trasladamos peso $r$ de
un objeto $j$ a un objeto $i$": ese movimiento continuo de peso, que en
la mochila fraccionaria siempre es posible, no tiene ningún equivalente
cuando los objetos son indivisibles. Sin esa herramienta, ya no podemos
demostrar la propiedad de la decisión voraz, y el contraejemplo anterior
confirma que, en efecto, no se cumple.

Esto no es una simple curiosidad técnica: es exactamente la frontera que
separa un problema fácil (polinomial) de uno difícil. La mochila
fraccionaria se resuelve en tiempo $\Theta(n\log n)$ (dominado por la
ordenación) con el algoritmo voraz de esta sección. La mochila 0/1, en
cambio, es **NP-completa**, y las dos formas que hemos visto en esta
asignatura de resolverla de manera exacta —
[backtracking con poda en el tema 3](../tema3-backtracking/03-mochila01.md),
de coste exponencial en el peor caso, y
[programación dinámica en el tema 4](../tema4-programacion-dinamica/01-mochila01.md),
de coste pseudopolinomial en $M$— son, hasta donde sabemos, lo mejor que
se puede hacer en general. El algoritmo voraz de esta sección no es una
tercera forma de resolver la mochila 0/1: es la demostración, con nombres
y apellidos, de que quitarle a un problema NP-completo una sola
restricción (aquí, la indivisibilidad de los objetos) puede convertirlo
en un problema fácil.
