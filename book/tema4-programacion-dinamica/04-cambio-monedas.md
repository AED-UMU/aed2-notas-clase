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

# Cambio de monedas

Cerramos el tema con un último problema clásico de programación
dinámica: el **cambio de monedas**. Tenemos un sistema monetario formado
por $n$ tipos de moneda, identificados por $O=\{1,\dots,n\}$, con
valores $V=\{v_1,\dots,v_n\}$ (asumimos, como en la mochila, que estos
valores son enteros, y que disponemos de tantas monedas de cada tipo
como necesitemos). Nos dan una cantidad $C$ que hay que devolver
exactamente usando monedas de ese sistema, y el objetivo es
**minimizar** el número total de monedas empleadas.

Este problema comparte con la mochila 0/1 un rasgo estructural
importante —en ambos hay que decidir, para cada "tipo" disponible,
cuánto se usa de él, sujeto a una restricción de capacidad—, aunque aquí
la decisión no es binaria (coger o no coger una moneda de un tipo dado),
sino que se puede usar una misma denominación varias veces. Veremos que
esa diferencia se refleja directamente en la forma de la recurrencia.

## La ecuación de recurrencia

Definimos $P(j,c)$ como el número mínimo de monedas necesario para
devolver la cantidad $c$ usando únicamente los tipos de moneda
$1,\dots,j$. El problema original es $P(n,C)$.

Para plantear la recurrencia razonamos, igual que con la mochila, sobre
el último tipo de moneda disponible, $v_j$: en la solución óptima, o bien
usamos **al menos una** moneda de valor $v_j$, o bien no usamos
**ninguna**. La diferencia con la mochila es que aquí, si decidimos usar
una moneda de valor $v_j$, seguimos teniendo esa misma denominación
disponible para seguir usándola las veces que haga falta —no "gastamos"
el tipo de moneda, solo gastamos parte de la cantidad pendiente—.

- Si usamos **una moneda más** de valor $v_j$, gastamos una moneda y
  reducimos la cantidad pendiente en $v_j$, pero seguimos teniendo
  disponibles los mismos $j$ tipos de moneda: el coste es
  $1 + P(j, c-v_j)$.
- Si **no usamos ninguna moneda más** de valor $v_j$ (bien porque ya
  hemos usado todas las que queríamos, bien porque no vamos a usar
  ninguna), pasamos a considerar únicamente los $j-1$ tipos restantes,
  con la misma cantidad pendiente: el coste es $P(j-1,c)$.

Como queremos el número *mínimo* de monedas, la recurrencia toma el
menor de estos dos valores:

$$P(j,c) = \min\{\,1 + P(j,c-v_j),\ P(j-1,c)\,\}.$$

Los casos base recogen las situaciones límite:

- Si la cantidad pendiente se vuelve **negativa** ($c<0$), significa que
  hemos usado una moneda demasiado grande para lo que quedaba por
  devolver: esta rama no es válida, así que le asignamos $\infty$
  monedas, para que nunca gane el $\min$ frente a la alternativa
  correcta.
- Si **no quedan tipos de moneda** disponibles ($j=0$) y todavía queda
  cantidad por devolver ($c>0$), no hay forma de completar la cantidad:
  también le asignamos $\infty$ (este es, precisamente, el caso en que
  el sistema monetario no permite formar la cantidad $C$ pedida).
- Si ya hemos devuelto la cantidad exacta ($c=0$), no hace falta ninguna
  moneda más: el coste es $0$.

## Programación dinámica con memoización

Trasladamos la recurrencia a código con la estructura de memoización ya
familiar: consultar `memo` al entrar, calcular solo si hace falta, y
guardar el resultado antes de devolverlo. Usaremos en todo el capítulo el
mismo ejemplo: $V=\{1,4,6\}$ y $C=8$.

```{code-cell}
#include <iostream>
#include <vector>
#include <map>
#include <limits>
using namespace std;

int cambio_memo(vector<int>& V, int c, int j, map<pair<int,int>,int>& memo) {
    if (memo.count({j,c}))
        return memo[{j,c}];
    int r;
    if (c < 0 || j < 0)
        r = numeric_limits<int>::max();
    else if (c == 0 && j >= 0)
        r = 0;
    else if (c > 0 && j == 0)
        r = numeric_limits<int>::max();
    else {
        // Ojo: si cambio_memo(...) devuelve "infinito" (numeric_limits<int>::max()),
        // sumarle 1 directamente desbordaria el entero; lo evitamos comprobando antes.
        int sub1 = cambio_memo(V, c - V[j-1], j, memo);
        int r1 = (sub1 == numeric_limits<int>::max()) ? numeric_limits<int>::max() : 1 + sub1;
        int r2 = cambio_memo(V, c, j-1, memo);
        r = min(r1, r2);
    }

    memo[{j,c}] = r;
    return r;
}

int main_demo1() {
    vector<int> V = {1, 4, 6};
    int C = 8;
    map<pair<int,int>,int> memo;

    int resultado = cambio_memo(V, C, V.size(), memo);
    cout << "Numero minimo de monedas (memoizado): " << resultado << endl;
    return 0;
}

main_demo1();
```

```{admonition} Un detalle de implementación: cuidado con el infinito
:class: warning
Cuando usamos `numeric_limits<int>::max()` como valor "infinito" para
representar "no hay solución", hay que tener cuidado con las operaciones
aritméticas que se le apliquen después: sumarle `1` directamente
desbordaría el rango de `int` (comportamiento indefinido en C++, que en
la práctica suele envolver el valor hasta un número muy negativo,
arruinando por completo el `min` posterior). La solución, como se ve en
el código, es comprobar primero si el subresultado ya es "infinito" y,
en ese caso, propagar el infinito sin sumarle nada.
```

El resultado, $2$, coincide con lo esperado: $8 = 4+4$, dos monedas de
valor $4$, es efectivamente la forma de devolver $8$ con el menor número
de monedas posible usando $\{1,4,6\}$ (usar la moneda de $6$ obligaría a
completar los $2$ restantes con dos monedas de $1$, un total de tres
monedas; usar solo monedas de $1$ necesitaría ocho).

## Programación dinámica ascendente

Pasamos a la versión ascendente, con una tabla `tabla[j][c]` de
dimensiones $(n+1)\times(C+1)$, rellenada en el orden natural
$j=0,\dots,n$, $c=0,\dots,C$ (exactamente el mismo tipo de orden
topológico por filas que ya usamos en la mochila, porque la estructura de
dependencias entre subproblemas es idéntica: cada celda depende de la
fila anterior, o de una celda anterior en la misma fila).

```{code-cell}
#include <iostream>
#include <vector>
#include <limits>
using namespace std;

pair<vector<vector<int>>, int> cambio_ascendente(vector<int>& V, int C) {
    int n = V.size();
    vector<vector<int>> tabla(n+1, vector<int>(C+1, -1));

    for (int j = 0; j <= n; j++) {
        for (int c = 0; c <= C; c++) {
            if (c == 0) {
                tabla[j][c] = 0;
            }
            else if (j == 0 && c > 0) {
                tabla[j][c] = numeric_limits<int>::max();
            }
            else {
                int r1;
                if (c - V[j-1] >= 0) {
                    int sub = tabla[j][c - V[j-1]];
                    r1 = (sub == numeric_limits<int>::max()) ? numeric_limits<int>::max() : 1 + sub;
                } else {
                    r1 = numeric_limits<int>::max();
                }
                int r2 = tabla[j-1][c];
                tabla[j][c] = min(r1, r2);
            }
        }
    }

    return {tabla, tabla[n][C]};
}

int main_demo2() {
    vector<int> V = {1, 4, 6};
    int C = 8;

    auto [tabla, resultado] = cambio_ascendente(V, C);
    cout << "Numero minimo de monedas (ascendente): " << resultado << endl;
    return 0;
}

main_demo2();
```

Como cabía esperar, la versión ascendente da el mismo resultado, $2$, que
la memoizada. El tiempo de este algoritmo es $O(nC)$: rellenamos una
tabla de $(n+1)\times(C+1)$ celdas, cada una en tiempo constante. Y, al
igual que ocurría con la mochila 0/1, este $O(nC)$ es
**pseudo-polinomial**, no polinómico en sentido estricto, exactamente por
la misma razón que discutimos en detalle en el capítulo de
[la mochila 0/1](01-mochila01.md): $C$ es un valor, no un tamaño de
entrada, y el tamaño real que ocupa $C$ es del orden de $\log_2 C$ bits.

## Reconstruir la solución

Para saber *qué* monedas concretas componen la solución óptima,
reconstruimos a partir de la tabla ya rellenada, siguiendo la misma idea
de siempre: en cada celda $(j,c)$ comparamos otra vez las dos
alternativas de la recurrencia —usar una moneda más de $v_j$, o pasar al
tipo $j-1$— y avanzamos por la que efectivamente ganó el mínimo.

```{code-cell}
#include <iostream>
#include <vector>
#include <limits>
#include <string>
using namespace std;

// cambio_ascendente ya quedó definida en la celda anterior y sigue viva en
// el entorno del cuaderno: no hace falta volver a definirla aquí.

vector<string> reconstruir(vector<vector<int>>& tabla, vector<int>& V, int C) {

    int n = V.size();

    if (tabla[n][C] == numeric_limits<int>::max()) {
        return {"No hay solucion"};
    }

    vector<string> S;
    int j_actual = n;
    int c_actual = C;

    while (c_actual != 0) {
        int r1;
        if (c_actual - V[j_actual-1] >= 0) {
            int sub = tabla[j_actual][c_actual - V[j_actual-1]];
            r1 = (sub == numeric_limits<int>::max()) ? numeric_limits<int>::max() : 1 + sub;
        }
        else
            r1 = numeric_limits<int>::max();

        int r2 = tabla[j_actual-1][c_actual];

        if (r1 < r2) {
            S.push_back("Cojo 1 moneda de " + to_string(V[j_actual-1]));
            c_actual -= V[j_actual-1];
        }
        else {
            j_actual -= 1;
        }
    }

    return S;
}

int main_demo3() {
    vector<int> V = {1, 4, 6};
    int C = 8;

    auto [tabla, resultado] = cambio_ascendente(V, C);
    cout << "Numero minimo de monedas: " << resultado << endl;

    auto sol = reconstruir(tabla, V, C);
    cout << "Reconstruccion:" << endl;
    for (auto& paso : sol) {
        cout << "  " << paso << endl;
    }
    return 0;
}

main_demo3();
```

El programa imprime dos pasos, ambos "Cojo 1 moneda de 4": exactamente la
descomposición $8=4+4$ que ya habíamos anticipado a mano. Esto no es una
casualidad del algoritmo, sino la única manera de alcanzar el óptimo de
$2$ monedas con el sistema $\{1,4,6\}$: cualquier otra combinación de dos
monedas de $\{1,4,6\}$ que sume $8$ tendría que ser, o bien dos monedas
de $4$, o bien alguna pareja con un $6$ (que dejaría un resto de $2$, no
alcanzable con una sola moneda más de este sistema) o con un $1$ (que
dejaría un resto de $7$, tampoco alcanzable con una sola moneda). La
reconstrucción, en este ejemplo, es entonces única.
