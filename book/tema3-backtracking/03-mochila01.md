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

# Mochila 0/1

Pasamos ahora a un problema de **optimización**, en el que ya no basta con
encontrar una solución cualquiera: hay que encontrar la mejor. Es,
además, un problema con mucho peso en la asignatura, porque va a
reaparecer en el tema de programación dinámica y en el de algoritmos
voraces, lo que nos permitirá comparar de primera mano tres formas muy
distintas de atacar (una parte de) el mismo problema.

```{admonition} Descripción del problema
:class: note
Tenemos un conjunto de objetos $O=\{0,\dots,n-1\}$, cada uno con un peso
$p_i>0$ y un beneficio $b_i>0$. Disponemos de una mochila con una
capacidad máxima de peso $M$, y queremos meter objetos en ella **sin
fraccionarlos**: un objeto o se mete entero, o no se mete. El objetivo es
llenar la mochila maximizando el beneficio total sin superar la
capacidad. No se conoce ningún algoritmo eficiente (polinómico) que
resuelva este problema en general.
```

Como ejemplo de trabajo, consideremos

$$O=\{0,1,2\}, \qquad P=[5,10,2], \qquad B=[10,5,6], \qquad M=9.$$

Si metemos únicamente el objeto del medio (peso $10$), la solución no es
ni siquiera válida: nos pasamos de la capacidad. Si metemos solo el
primer objeto (peso $5$, beneficio $10$), obtenemos una solución válida
pero no óptima. La solución óptima consiste en meter el primer objeto y
el último (peso $5+2=7\leq 9$, beneficio $10+6=16$): ninguna otra
combinación de objetos que quepa en la mochila da un beneficio mayor.

## Aplicando la metodología

**Representación de la solución.** Igual que en la suma del subconjunto,
representamos la solución con $s=(x_0,\dots,x_{n-1})$, donde $x_i=1$
significa que se coge el objeto $i$ y $x_i=0$ que no se coge. Esto da
lugar, de nuevo, a un **árbol binario**, inicializado a
$s_0=(-1,\dots,-1)$.

**Tipo de problema.** Es un problema de optimización (maximización), así
que escogemos el esquema de backtracking de optimización que vimos en el
primer capítulo del tema (en su variante de maximizar, en lugar de
minimizar).

**Funciones genéricas.** Antes de escribir código, conviene describir en
palabras qué debe hacer cada función:

- `generar(nivel, s)`: genera el siguiente hermano, $\sim{+}{+}s[\text{nivel}]$
  (pasa de $-1$ a $0$, o de $0$ a $1$).
- `solución(nivel, s)`: ¿hemos analizado ya todos los objetos (estamos en
  el último nivel)? y, si es así, ¿la solución no se ha pasado de $M$?
- `criterio(nivel, s)`: ¿no nos hemos pasado de $M$? y ¿quedan todavía
  objetos por analizar?
- `masHermanos(nivel, s)`: ¿hemos analizado ya las dos posibilidades
  (coger/no coger) del objeto actual?
- `retroceder(nivel, s)`: deshacemos la decisión sobre el objeto actual y
  pasamos al objeto anterior.

## El esquema, instanciado

El esquema general de optimización (maximizar), tal y como lo vimos en el
primer capítulo, es:

```cpp
// esquema general, no compila por sí solo (backtracking de optimización, maximizar)
using Solucion = optional<vector<int>>;
struct ResultadoBT { double voa; Solucion soa; };
ResultadoBT backtracking_optimizacion_maximizar() {
    int nivel = 0;
    vector<int> s = s_0;
    double voa = -infinity();
    Solucion soa = nullopt;
    while (nivel != -1) {
        generar(nivel, s);
        if (solucion(nivel, s)) {
            double v = valor(s);
            if (v > voa) { voa = v; soa = s; }
        }
        if (criterio(nivel, s, voa)) {
            ++nivel;
        } else {
            while (nivel >= 0 && !masHermanos(nivel, s)) {
                retroceder(nivel, s);
            }
        }
    }
    return {voa, soa};
}
```

Instanciamos ahora este esquema para la mochila 0/1, llevando dos
variables auxiliares —`beneficio_actual` y `peso_actual`— que evitan
tener que recorrer `s` en cada nodo, siguiendo el mismo espíritu que la
optimización que aplicamos a la suma del subconjunto. Con
`s(B.size(), -1)`, `beneficio_actual = 0` y `peso_actual = 0` como
inicialización, las funciones quedan así:

- `generar`: `s[nivel] += 1;` seguido de actualizar
  `peso_actual += P[nivel]*s[nivel]` y
  `beneficio_actual += B[nivel]*s[nivel]`.
- `solución`: `peso_actual <= M && nivel == B.size()-1`.
- `criterio`: `peso_actual <= M && nivel < B.size()-1`.
- `masHermanos`: `s[nivel] <= 0` (es decir, todavía no hemos probado
  `s[nivel]==1`).
- `retroceder`: deshacer `beneficio_actual` y `peso_actual` según el
  valor de `s[nivel]`, poner `s[nivel] = -1` y decrementar `nivel`.

Combinando todo en una única función, y añadiendo el `main` que resuelve
nuestro ejemplo de trabajo, obtenemos un programa completo:

```{code-cell}
#include <iostream>
#include <vector>
#include <optional>
#include <limits>
using namespace std;

using Solucion = optional<vector<int>>;
struct ResultadoBT { double voa; Solucion soa; };

struct InstanciaMochila {
    vector<int> P, B;
    int M;
};

ResultadoBT backtracking_mochila_simple(const InstanciaMochila& inst) {
    const vector<int>& P = inst.P;
    const vector<int>& B = inst.B;
    int M = inst.M;
    int n = B.size();
    int nivel = 0;
    vector<int> s(n, -1);
    int beneficio_actual = 0;
    int peso_actual = 0;
    double voa = -numeric_limits<double>::infinity();
    Solucion soa = nullopt;

    while (nivel != -1) {
        // 1) GENERAR
        s[nivel] += 1;
        beneficio_actual += B[nivel] * s[nivel];
        peso_actual += P[nivel] * s[nivel];
        // 2) ¿ES SOLUCION?
        if (peso_actual <= M && nivel == n - 1) {
            if (beneficio_actual > voa) {
                soa = s;
                voa = beneficio_actual;
            }
        }
        // 3) ¿CUMPLE CRITERIO?
        if (peso_actual <= M && nivel < n - 1) {
            ++nivel;
        } else {
            // 4) RETROCEDER hasta que haya HERMANOS
            while (nivel >= 0 && s[nivel] >= 1) {
                beneficio_actual -= s[nivel] * B[nivel];
                peso_actual -= s[nivel] * P[nivel];
                s[nivel] = -1;
                --nivel;
            }
        }
    }
    return {voa, soa};
}

void mostrarSolucion(const ResultadoBT& r) {
    cout << "beneficio optimo = " << r.voa << ", objetos = { ";
    if (r.soa) {
        for (size_t i = 0; i < r.soa->size(); ++i)
            if ((*r.soa)[i] == 1) cout << i << " ";
    }
    cout << "}" << endl;
}

int main_demo1() {
    InstanciaMochila ej1{ {5, 10, 2}, {10, 5, 6}, 9 };
    ResultadoBT r1 = backtracking_mochila_simple(ej1);
    cout << "Ejemplo (O={0,1,2}, P=[5,10,2], B=[10,5,6], M=9): " << endl << "  ";
    mostrarSolucion(r1);

    return 0;
}

main_demo1();
```

El algoritmo confirma lo que ya sabíamos por inspección directa: el
beneficio óptimo es $16$, obtenido cogiendo los objetos $0$ y $2$.

## Cuando el criterio no poda nada

El `criterio` que acabamos de escribir solo comprueba que no nos hayamos
pasado de la capacidad. Esto es una poda válida, pero a menudo muy poco
efectiva: en muchos casos no impide explorar ninguna rama, y el
algoritmo termina recorriendo el árbol binario completo. Veamos esto con
un segundo ejemplo,

$$B=(2,3,4,5), \qquad P=(1,2,3,4), \qquad M=7,$$

sobre el que podemos contar cuántos nodos visita el algoritmo anterior
añadiendo un simple contador de llamadas a `generar`:

```{code-cell}
// using Solucion, ResultadoBT e InstanciaMochila ya quedaron definidos
// en la celda anterior y siguen vivos en la sesion. Aqui reutilizamos
// la misma logica de backtracking_mochila_simple, pero instrumentada
// con un contador de nodos; por eso recibe un nombre distinto, ya que
// su cuerpo es distinto (no es una simple redeclaracion).
long long nodosVisitados = 0;

ResultadoBT backtracking_mochila_contando_nodos(const InstanciaMochila& inst) {
    const vector<int>& P = inst.P;
    const vector<int>& B = inst.B;
    int M = inst.M;
    int n = B.size();
    int nivel = 0;
    vector<int> s(n, -1);
    int beneficio_actual = 0;
    int peso_actual = 0;
    double voa = -numeric_limits<double>::infinity();
    Solucion soa = nullopt;

    while (nivel != -1) {
        s[nivel] += 1;
        ++nodosVisitados;
        beneficio_actual += B[nivel] * s[nivel];
        peso_actual += P[nivel] * s[nivel];
        if (peso_actual <= M && nivel == n - 1) {
            if (beneficio_actual > voa) { soa = s; voa = beneficio_actual; }
        }
        if (peso_actual <= M && nivel < n - 1) {
            ++nivel;
        } else {
            while (nivel >= 0 && s[nivel] >= 1) {
                beneficio_actual -= s[nivel] * B[nivel];
                peso_actual -= s[nivel] * P[nivel];
                s[nivel] = -1;
                --nivel;
            }
        }
    }
    return {voa, soa};
}

int main_demo2() {
    InstanciaMochila ej2{ {1, 2, 3, 4}, {2, 3, 4, 5}, 7 };
    ResultadoBT r2 = backtracking_mochila_contando_nodos(ej2);
    cout << "beneficio optimo = " << r2.voa << ", objetos = { ";
    for (size_t i = 0; i < r2.soa->size(); ++i)
        if ((*r2.soa)[i] == 1) cout << i << " ";
    cout << "}" << endl;
    cout << "nodos visitados: " << nodosVisitados << endl;
    return 0;
}

main_demo2();
```

El resultado confirma que el óptimo es $10$ (cogiendo los objetos $0$,
$1$ y $3$, con peso exacto $1+2+4=7$), pero también confirma la
sospecha: el contador marca $30$ nodos visitados, que es exactamente el
número de nodos del árbol binario **completo** de $4$ niveles
($2+4+8+16=30$). El `criterio` basado solo en la capacidad no ha evitado
ni una sola rama.

```{figure} figures/arbol-mochila.png
:width: 70%
:alt: Árbol de backtracking completamente explorado
El árbol de backtracking para $B=(2,3,4,5)$, $P=(1,2,3,4)$, $M=7$: con
el criterio basado únicamente en la capacidad, se explora el árbol
binario completo.
```

## Una cota superior fiable

Para podar de verdad necesitamos una función `criterio` más inteligente.
La idea general —que reaparecerá también en el tema de programación
dinámica bajo el nombre de "ramificación y poda"— es la siguiente:

```{admonition} Cota superior fiable
:class: important
Antes de meternos a explorar un subárbol, calculamos una **estimación
del máximo beneficio que se podría llegar a obtener** explorándolo (una
cota superior fiable del beneficio, es decir, una cota de la que estamos
seguros de que ningún nodo de ese subárbol puede superar). Si
`voa` $\geq$ `bmaxtotal` $=$ `bact` $+$ `bmaxresto` (el beneficio ya
acumulado más la cota del resto), entonces ninguna solución de ese
subárbol puede mejorar a la mejor que ya tenemos, así que no merece la
pena descender por él.
```

La cota superior más sencilla posible —y la más rápida de calcular— es
la **trivial**: meter todos los objetos restantes ignorando por completo
el límite de capacidad. Es una cota superior fiable válida (nunca
subestima lo que se podría llegar a conseguir), y cuesta $\Theta(1)$
calcularla si se lleva la suma total precalculada, pero es muy poco
ajustada: al ignorar la capacidad, sistemáticamente sobreestima mucho lo
que realmente se puede conseguir, y por tanto poda poco. Una buena cota
superior fiable tiene que ser, a la vez, **rápida** de calcular y
**ajustada** (cercana al valor real). Para la mochila 0/1 existe una cota
bastante mejor que la trivial, y merece la pena entender de dónde sale,
porque su construcción usa cuatro ingredientes que iremos presentando uno
a uno.

### 1er ingrediente: el subárbol es, en sí mismo, otra mochila 0/1

Observemos que, una vez decidido qué hacer con los objetos
$0,\dots,k-1$, explorar el subárbol correspondiente al nivel $k$ es
exactamente lo mismo que resolver un problema de mochila 0/1 más pequeño:
el formado por los objetos $\{k,\dots,n-1\}$ que quedan por decidir, con
la capacidad restante $M-\texttt{peso\_actual}$. Si llamamos
$\mathcal{P}(\{k,\dots,n-1\}, M, P, B)$ al beneficio óptimo de ese
subproblema, se cumple la ecuación

$$
\mathcal{P}(\{k,\dots,n-1\},M,P,B) = \max
\begin{cases}
\mathcal{P}(\{k+1,\dots,n-1\},\,M-P[k],\,P,B) & \text{(cogiendo el objeto $k$)}\\[4pt]
\mathcal{P}(\{k+1,\dots,n-1\},\,M,\,P,B) & \text{(sin coger el objeto $k$)}
\end{cases}
$$

es decir, el óptimo del subproblema con $k$ objetos es el mejor de los
dos óptimos que resultan de decidir sobre el objeto $k$ y delegar el
resto en el mismo subproblema, un objeto más pequeño. Esta observación es
completamente general —no depende de cómo se resuelva
$\mathcal{P}$— y es, de hecho, la misma idea de "subproblemas que se
solapan" en la que se apoya la programación dinámica: en el
[tema 4](../tema4-programacion-dinamica/01-mochila01.md) volveremos a
esta misma ecuación para construir un algoritmo exacto (no solo una
cota) basado en ella. Aquí, sin embargo, no queremos resolver
$\mathcal{P}$ exactamente —si supiéramos hacerlo de forma eficiente no
necesitaríamos backtracking—, sino encontrar una manera *rápida* de
acotarlo por arriba.

### 2º ingrediente: la mochila fraccionaria

La manera de conseguir una cota rápida es relajar el problema: en lugar
de resolver la mochila 0/1 sobre los objetos restantes, resolvemos la
**mochila fraccionaria** (o mochila "no 0/1"), una variante en la que sí
se permite fraccionar los objetos.

```{admonition} Descripción del problema: mochila fraccionaria
:class: note
Igual que en la mochila 0/1, tenemos objetos $O=\{0,\dots,n-1\}$ con
pesos $p_i>0$ y beneficios $b_i>0$, y una capacidad máxima $M$, con el
mismo objetivo de maximizar el beneficio sin superar la capacidad. La
única diferencia es que ahora **sí se permite fraccionar los objetos**:
se puede meter, por ejemplo, media unidad de un objeto, obteniendo la
mitad de su beneficio a cambio de la mitad de su peso.
```

A diferencia de la mochila 0/1, la mochila fraccionaria **sí** se puede
resolver de forma eficiente, mediante un algoritmo voraz que
estudiaremos con detalle (incluida su demostración de optimalidad) en el
[tema 5](../tema5-voraces/01-mochila-fraccionaria.md), que trata
precisamente los algoritmos voraces.

### 3er ingrediente: el óptimo fraccionario acota al óptimo 0/1

El motivo por el que la mochila fraccionaria nos sirve para acotar a la
0/1 es el siguiente lema, de demostración inmediata:

```{admonition} Lema
:class: important
Sean $P$ los pesos y $B$ los beneficios de una instancia de la mochila,
$s_1$ la solución óptima del problema de la mochila **0/1**, y $s_2$ la
solución óptima del problema de la mochila **fraccionaria** (con los
mismos $P$, $B$ y $M$). Entonces

$$b(s_2) \geq b(s_1).$$
```

```{dropdown} Demostración
Como $s_1$ es la solución óptima del problema de la mochila 0/1, en
particular es una solución *válida* (factible) del problema de la
mochila fraccionaria: toda solución que no fracciona ningún objeto es,
trivialmente, un caso particular de solución que "fracciona" cada
objeto en $0$ o $1$ unidades. Como $s_2$ es la solución *óptima* del
problema fraccionario, ninguna solución factible de ese problema —y en
particular $s_1$— puede superarla en beneficio. Por tanto
$b(s_2)\geq b(s_1)$. $\blacksquare$
```

Si además los beneficios $b_i$ son enteros (como en todos los ejemplos
que manejamos), el óptimo de la mochila 0/1 también es un entero, así
que el lema se puede afinar tomando la parte entera del óptimo
fraccionario:

$$\lfloor b(s_2) \rfloor \geq b(s_1).$$

### 4º ingrediente: el algoritmo voraz

Lo que nos falta es, precisamente, un algoritmo rápido para calcular
$b(s_2)$: el beneficio óptimo de la mochila fraccionaria. Se estudiará
con todo detalle (incluida la demostración de que es correcto) en el
tema 5, pero podemos adelantar su idea, que es muy simple:

1. Ordenar los objetos por razón beneficio/peso, $b_i/p_i$, de mayor a
   menor.
2. Recorrer los objetos en ese orden: si el objeto cabe entero en la
   capacidad restante, meterlo entero; si no cabe entero, meter la mayor
   fracción posible hasta llenar la capacidad restante, y parar (ya no
   queda capacidad para nada más).

### Combinando los cuatro ingredientes

Juntando los cuatro ingredientes: `bmaxresto(k,B,P)` $=$
`floor(voraz(k, B, P, M - peso_actual))` —el beneficio (entero, por
abajo) que obtendría la mochila fraccionaria sobre los objetos que
quedan por decidir, con la capacidad que queda libre— es una cota
superior fiable del beneficio que se puede obtener en el subárbol,
gracias al lema del tercer ingrediente. Y como se puede calcular en
tiempo lineal, es rápida. Por tanto `bact + bmaxresto` es una cota
superior fiable del problema global, y el `criterio` mejorado queda:

```cpp
// criterio con cota superior fiable, no compila por sí solo
beneficio_estimado = int(voraz(nivel + 1, B, P, M - peso_actual));

return (peso_actual <= M)
    && (nivel < B.size() - 1)
    && (beneficio_estimado + beneficio_actual > voa);
```

## El algoritmo con cota, en acción

Implementamos y ejecutamos esta versión mejorada sobre los mismos dos
ejemplos de antes, contando de nuevo el número de nodos visitados para
poder comparar directamente con la versión sin cota:

```{code-cell}
#include <cmath>
#include <algorithm>
// using Solucion, ResultadoBT e InstanciaMochila ya quedaron definidos
// antes y siguen vivos en la sesion; los reutilizamos directamente.

// algoritmo voraz para la mochila fraccionaria sobre los objetos de
// indice [desde, n-1], con capacidad disponible "cap". No asume que B y
// P vengan ordenados: ordena internamente por razon beneficio/peso
// descendente antes de repartir la capacidad (tal y como exige el 4o
// ingrediente).
double voraz(int desde, const vector<int>& B, const vector<int>& P, int cap) {
    int n = B.size();
    vector<int> idx;
    for (int i = desde; i < n; ++i) idx.push_back(i);
    sort(idx.begin(), idx.end(), [&](int a, int b) {
        return (double)B[a] / P[a] > (double)B[b] / P[b];
    });

    double beneficio = 0.0;
    int restante = cap;
    for (int i : idx) {
        if (restante <= 0) break;
        if (P[i] <= restante) {
            beneficio += B[i];
            restante -= P[i];
        } else {
            beneficio += B[i] * (double)restante / P[i];
            restante = 0;
        }
    }
    return beneficio;
}

// nodosVisitados ya quedo declarada (e inicializada a 0) en la celda
// anterior; la reutilizamos como contador global, reiniciandola a mano
// al principio de cada llamada en main_demo3.

ResultadoBT backtracking_mochila_con_cota(const InstanciaMochila& inst) {
    const vector<int>& P = inst.P;
    const vector<int>& B = inst.B;
    int M = inst.M;
    int n = B.size();
    int nivel = 0;
    vector<int> s(n, -1);
    int beneficio_actual = 0;
    int peso_actual = 0;
    double voa = -numeric_limits<double>::infinity();
    Solucion soa = nullopt;

    while (nivel != -1) {
        // 1) GENERAR
        s[nivel] += 1;
        ++nodosVisitados;
        beneficio_actual += B[nivel] * s[nivel];
        peso_actual += P[nivel] * s[nivel];

        // 2) ES SOLUCION?
        if (peso_actual <= M && nivel == n - 1) {
            if (beneficio_actual > voa) { soa = s; voa = beneficio_actual; }
        }

        // 3) CUMPLE CRITERIO? (con cota superior fiable bact + bmaxresto)
        bool sigue = false;
        if (peso_actual <= M && nivel < n - 1) {
            double beneficio_estimado = floor(voraz(nivel + 1, B, P, M - peso_actual));
            sigue = (beneficio_estimado + beneficio_actual > voa);
        }

        if (sigue) {
            ++nivel;
        } else {
            // 4) RETROCEDER hasta que haya HERMANOS
            while (nivel >= 0 && s[nivel] >= 1) {
                beneficio_actual -= s[nivel] * B[nivel];
                peso_actual -= s[nivel] * P[nivel];
                s[nivel] = -1;
                --nivel;
            }
        }
    }
    return {voa, soa};
}

// mostrarSolucion ya quedo definida en la primera celda de este
// capitulo y sigue viva en la sesion: la reutilizamos tal cual.

int main_demo3() {
    InstanciaMochila ej1{ {5, 10, 2}, {10, 5, 6}, 9 };
    nodosVisitados = 0;
    ResultadoBT r1 = backtracking_mochila_con_cota(ej1);
    cout << "Ejemplo 1 (M=9): ";
    mostrarSolucion(r1);
    cout << "  nodos visitados (con cota): " << nodosVisitados << endl;

    InstanciaMochila ej2{ {1, 2, 3, 4}, {2, 3, 4, 5}, 7 };
    nodosVisitados = 0;
    ResultadoBT r2 = backtracking_mochila_con_cota(ej2);
    cout << "Ejemplo 2 (M=7): ";
    mostrarSolucion(r2);
    cout << "  nodos visitados (con cota): " << nodosVisitados << endl;

    return 0;
}

main_demo3();
```

Los dos beneficios óptimos coinciden, por supuesto, con los que ya
habíamos obtenido ($16$ y $10$ respectivamente): la cota nunca cambia
*qué* solución se encuentra, solo cuántos nodos hace falta visitar para
encontrarla. Y ahí está la diferencia interesante: en el primer ejemplo,
demasiado pequeño para que la poda tenga demasiado margen de actuar, el
número de nodos apenas cambia; pero en el segundo ejemplo —precisamente
el que antes recorría el árbol binario completo de $30$ nodos— la cota
reduce la exploración a $16$ nodos, evitando casi la mitad del árbol sin
perder la garantía de encontrar el óptimo.

```{figure} figures/arbol1.png
:width: 70%
:alt: Árbol de backtracking podado con la cota superior fiable
El mismo árbol de $B=(2,3,4,5)$, $P=(1,2,3,4)$, $M=7$, ahora podado
gracias a la cota superior fiable `bact + bmaxresto`: varias ramas se
descartan sin necesidad de explorarlas.
```

## Afinando aún más: orden de exploración

Hay todavía una optimización adicional, de naturaleza distinta a las
anteriores, que se menciona a menudo junto con la cota: en lugar de
explorar primero la rama "no coger" el objeto y luego "coger" (que es lo
que hace `generar` al incrementar `s[nivel]` desde $-1$), conviene
explorar primero la rama "coger" y dejar "no coger" para después. La
intuición es que la solución óptima de la mochila 0/1 suele *parecerse*
a la de la mochila fraccionaria, así que si además ordenamos los propios
objetos por $b_i/p_i$ descendente antes de construir el árbol —y
empezamos a explorar siguiendo ese orden—, es más probable que las
primeras hojas que se visiten ya sean soluciones buenas, con lo que `voa`
sube deprisa y la cota `bact + bmaxresto` empieza a podar mucho antes.
Como beneficio adicional, si los objetos ya están ordenados globalmente
por $b_i/p_i$, el algoritmo voraz de la cota ya no necesita reordenar
nada en cada nodo (basta con recorrer directamente el sufijo
`nivel+1,...,n-1`), y pasa a costar $O(n)$ en lugar de $O(n\log n)$.

```{figure} figures/arbol2.png
:width: 70%
:alt: Árbol de backtracking podado, con objetos reordenados
El mismo ejemplo, explorando primero la rama "coger" y con los objetos
reordenados por $b_i/p_i$ descendente: la poda actúa todavía antes.
```

```{admonition} Una aparente paradoja
:class: warning
Una vez que `criterio` llama al algoritmo voraz en cada nodo, el coste
por nodo deja de ser $\Theta(1)$ y pasa a ser, en el peor caso, $O(n)$
(o $O(n\log n)$ si hay que ordenar). Como en el peor caso se sigue
pudiendo visitar el árbol binario completo —el peor caso, por
definición, es precisamente la instancia que hace que la cota nunca
pode nada—, el orden del algoritmo en el peor caso pasa a ser
$\Theta(n2^n)$, que es **técnicamente peor** que el $\Theta(2^n)$ del
algoritmo sin cota. Y sin embargo, en la práctica, este algoritmo con
cota es muchísimo más rápido que el algoritmo sin cota, con un
comportamiento observado del orden de $\Theta(na^n)$ con $a<2$.

¿Cómo pueden ser ciertas ambas cosas a la vez? La clave es que el
análisis del peor caso asume una entrada *adversarial*, diseñada
expresamente para que la cota nunca sirva de nada (por ejemplo, una
instancia donde todos los objetos tengan exactamente la misma razón
$b_i/p_i$ y quepan casi todos): ese tipo de instancia, aunque posible,
es muy poco representativa de las instancias que se dan en la práctica.
El análisis de peor caso y el comportamiento típico responden a
preguntas distintas —"¿qué es lo peor que puede pasar?" frente a "¿qué
suele pasar?"—, y no hay ninguna contradicción en que la respuesta a la
primera empeore (ligeramente, por el coste añadido de calcular la cota
en cada nodo) mientras la respuesta a la segunda mejora drásticamente
(gracias a que esa misma cota, en instancias típicas, sí es capaz de
descartar ramas enteras del árbol). Es exactamente la misma distinción
entre "tiempo por nodo" y "número de nodos" que discutimos, con más
generalidad, en el capítulo anterior: aquí estamos pagando un poco más
de tiempo por nodo (empeorando ese factor) a cambio de una reducción
mucho mayor en el número de nodos visitados (mejorando el otro factor),
y en la práctica esa apuesta sale muy rentable.
```

## Cierre: la mochila 0/1 como árbol combinatorio

Como comentario final, y de forma más conceptual, la mochila 0/1 también
se puede reformular usando un **árbol combinatorio** en lugar de uno
binario, aprovechando la propiedad que vimos en el primer capítulo del
tema: en un árbol combinatorio, cualquier nodo (no solo las hojas) es ya
una solución válida, así que el conjunto vacío (la raíz) también cuenta
como solución de partida, con beneficio $0$.

Esto exige reescribir las cinco funciones genéricas: ahora `s` tiene
longitud variable y sus componentes son estrictamente crecientes
(`s[nivel]` representa directamente el índice del siguiente objeto
cogido, no un valor $0/1$), `generar` tiene que distinguir entre "generar
el primer hijo de un nodo" (coger el siguiente índice disponible después
del padre) y "generar el siguiente hermano" (avanzar al siguiente
índice), toda tupla parcial que respete la capacidad es ya `solución`, y
`criterio` recalcula la cota superior fiable sobre el conjunto de índices
todavía disponibles (los que son mayores que `s[nivel]`), en lugar de
sobre un simple sufijo `nivel+1,...,n-1`:

```cpp
// version combinatoria, ilustrativa (no ejecutada en este capitulo)

// Inicializacion y variables auxiliares
vector<int> s(B.size(), -1);
int beneficio_actual = 0;
int peso_actual = 0;
Solucion soa = s;    // el conjunto vacio es una solucion
double voa = 0;      // el conjunto vacio es una solucion

// Generar
if (s[nivel] == -1) {          // primer hijo de este nodo
    if (nivel == 0) {
        s[nivel] = 0;
        peso_actual += P[0];
        beneficio_actual += B[0];
    } else {
        s[nivel] = s[nivel - 1] + 1;
        peso_actual += P[s[nivel]];
        beneficio_actual += B[s[nivel]];
    }
} else {                       // siguiente hermano
    peso_actual -= P[s[nivel]];
    beneficio_actual -= B[s[nivel]];
    s[nivel] += 1;
    peso_actual += P[s[nivel]];
    beneficio_actual += B[s[nivel]];
}

// Solucion: cualquier nodo dentro de la capacidad es ya una solucion
peso_actual <= M;

// Criterio: cota superior fiable sobre los indices todavia disponibles
set<int> restantes;
for (int i = s[nivel] + 1; i < (int)B.size(); ++i) restantes.insert(i);
int beneficio_estimado =
    static_cast<int>(mochila_voraz(restantes, B, P, M - peso_actual));
bool criterio_ok = peso_actual <= M
    && s[nivel] < (int)B.size() - 1
    && (beneficio_estimado + beneficio_actual > voa);

// Mas hermanos
s[nivel] < (int)B.size() - 1;

// Retroceder
beneficio_actual -= B[s[nivel]];
peso_actual -= P[s[nivel]];
s[nivel] = -1;
--nivel;
```

La lógica de fondo —cota superior fiable, poda cuando no compensa
seguir— es exactamente la misma que ya hemos desarrollado con el árbol
binario; lo único que cambia es la contabilidad de qué objetos siguen
disponibles en cada nodo, y el hecho de que, al ser todo nodo una
solución válida, el algoritmo puede actualizar `voa`/`soa` en *cada*
paso, no solo al llegar a las hojas.
