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

El primer problema en el que vamos a poner en práctica la receta de
programación dinámica del capítulo anterior es uno que ya conocemos: la
**mochila 0/1**. En el tema de backtracking la resolvimos mediante una
búsqueda exhaustiva, podada con criterios de factibilidad y de
optimalidad, pero sin ninguna garantía de tiempo polinómico. Ahora vamos
a resolverla con programación dinámica, y vamos a ver que el resultado es
un algoritmo con un tiempo de ejecución muchísimo mejor en la práctica
— aunque, como discutiremos al final del capítulo, ese tiempo esconde una
sutileza importante.

El problema es el que ya conocemos: tenemos un conjunto de objetos
$O=\{1,\dots,n\}$, cada uno con un peso $p_i>0$ y un beneficio $b_i>0$, y
una mochila con capacidad máxima $M$. Hay que decidir qué objetos meter
en la mochila —sin fraccionarlos: un objeto se mete entero o no se mete—
de forma que no se supere la capacidad $M$ y se maximice el beneficio
total. Vamos a asumir, como es habitual al aplicar programación dinámica
a este problema, que los pesos $p_i$ y la capacidad $M$ son enteros: esta
suposición será importante más adelante, cuando analicemos por qué el
algoritmo que vamos a obtener no contradice el hecho de que la mochila
0/1 sea NP-completa.

## La ecuación de recurrencia

El primer paso, como siempre en programación dinámica, es identificar qué
es un subproblema y cómo se relaciona con subproblemas más pequeños.
Definimos $P(j,m)$ como el beneficio máximo alcanzable considerando
únicamente los objetos $1,\dots,j$ (los primeros $j$, dejando fuera de
consideración el resto) y con una capacidad disponible de $m$. El
problema original es entonces $P(n,M)$.

Para encontrar la recurrencia, razonamos sobre el último objeto
disponible, el objeto $j$: al construir la solución óptima para
$P(j,m)$, ese objeto o se mete en la mochila, o no se mete. No hay una
tercera opción.

- Si **no metemos** el objeto $j$, el beneficio óptimo es simplemente el
  mejor beneficio que se puede conseguir con los $j-1$ objetos restantes
  y la misma capacidad $m$: es decir, $P(j-1,m)$.
- Si **metemos** el objeto $j$, ganamos su beneficio $b_j$, pero gastamos
  $p_j$ unidades de capacidad, así que lo que quede por decidir es el
  mejor beneficio con los $j-1$ objetos restantes y la capacidad reducida
  $m-p_j$: es decir, $b_j + P(j-1,m-p_j)$.

Como queremos el beneficio *máximo*, la solución óptima para $P(j,m)$ es
el mayor de estos dos valores. Esto nos da la ecuación de recurrencia

$$P(j,m) = \max\{\,b_j + P(j - 1,\,m-p_j),\ P(j-1,m)\,\}.$$

Faltan los casos base, que corresponden a las situaciones "degeneradas"
en las que ya no queda ninguna decisión real por tomar:

- Si la capacidad se vuelve **negativa** ($m<0$), significa que hemos
  intentado meter un objeto que no cabía: esta rama no es válida, así que
  le asignamos beneficio $-\infty$, para que nunca gane el $\max$ frente
  a la alternativa de no meter ese objeto.
- Si **no quedan objetos** por considerar ($j=0$), no hay nada más que
  meter: el beneficio es $0$.
- Si **no queda capacidad** ($m=0$), no cabe ningún objeto más (todos
  tienen peso positivo): el beneficio es también $0$.

## Programación dinámica con memoización

Con la recurrencia ya en mano, escribir la versión con memoización es
directo: tomamos la recursión que la implementa tal cual, y le añadimos
una caché `memo`, indexada por el par $(j,m)$, en la que guardamos cada
resultado la primera vez que lo calculamos.

```{code-cell}
#include <iostream>
#include <vector>
#include <map>
#include <limits>
using namespace std;

int mochila_memo(vector<int>& P, int M, int j, vector<int>& B, map<pair<int,int>, int>& memo) {
    if (memo.count({j, M}))
        return memo[{j, M}];
    int m;
    if (M < 0)
        m = numeric_limits<int>::min();
    else if (j == 0)
        m = 0;
    else if (M == 0)
        m = 0;
    else {
        int m1 = B[j-1] + mochila_memo(P, M - P[j-1], j - 1, B, memo);
        int m2 = mochila_memo(P, M, j - 1, B, memo);
        m = max(m1, m2);
    }
    memo[{j, M}] = m;
    return m;
}

int main_demo1() {
    // n = 3, M = 6, pesos p = (2,3,4), beneficios b = (1,2,5)
    vector<int> P = {2, 3, 4};
    vector<int> B = {1, 2, 5};
    int M = 6;

    map<pair<int,int>, int> memo;
    int beneficio = mochila_memo(P, M, P.size(), B, memo);
    cout << "Beneficio maximo (memoizado): " << beneficio << endl;
    return 0;
}

main_demo1();
```

¿Qué tiempo tiene este algoritmo? Aplicando la fórmula general de la
sección anterior, necesitamos el número de subproblemas distintos y el
tiempo de trabajo no recursivo por subproblema. Los subproblemas están
indexados por pares $(j,m)$ con $j\in\{0,\dots,n\}$ y $m\in\{0,\dots,M\}$
(los valores de $m$ negativos se resuelven en tiempo constante sin
generar subproblemas nuevos, así que no cuentan), así que el número de
subproblemas distintos es $O(nM)$ —la prueba rigurosa de esta cota queda
fuera del alcance de la asignatura, pero es razonable creerla: hay como
mucho $(n+1)(M+1)$ pares posibles—. El trabajo no recursivo de cada
subproblema (las comparaciones, la suma, el `max`, la escritura en
`memo`) es constante. Aplicando la fórmula,

$$t(n,M) = O(nM) \cdot \Theta(1) = O(nM).$$

## Reconstruir la solución

`mochila_memo` nos da el beneficio máximo, pero no nos dice qué objetos
hay que meter en la mochila para conseguirlo. Para recuperar esa
información recurrimos a la misma idea que usaremos en el resto del
tema: nos situamos en `memo[{n,M}]` —el subproblema grande, ya resuelto—
y vamos deshaciendo el razonamiento de la recurrencia hasta llegar a un
caso base, decidiendo en cada paso si el objeto correspondiente se metió
o no.

Concretamente, para decidir si el objeto $j$ formó parte de la solución
óptima de $P(j,m)$, comparamos otra vez las dos alternativas de la
recurrencia —meter el objeto o no meterlo— usando los valores ya
guardados en `memo`: si la alternativa "meter el objeto $j$" fue la que
ganó el $\max$, lo añadimos a la solución y reducimos la capacidad
restante en $p_j$; en cualquier caso, pasamos a considerar el objeto
$j-1$. Repitiendo esto hasta quedarnos sin objetos o sin capacidad,
recuperamos el conjunto completo de objetos elegidos.

```{code-cell}
#include <iostream>
#include <vector>
#include <map>
#include <limits>
using namespace std;

// mochila_memo ya quedó definida en la celda anterior y sigue viva en el
// entorno del cuaderno: no hace falta (ni se puede) volver a definirla aquí.

vector<int> reconstruir_mochila_memo(vector<int>& P, int M, int j, vector<int>& B, map<pair<int,int>, int>& memo) {
    vector<int> S;
    while (j > 0 && M > 0) {
        int m1, m2;
        if (M - P[j-1] >= 0)
            m1 = B[j-1] + memo[{j-1, M - P[j-1]}];
        else
            m1 = numeric_limits<int>::min();

        m2 = memo[{j-1, M}];

        if (m1 > m2) {
            S.push_back(j);
            M -= P[j-1];
        }
        j = j - 1;
    }
    return S;
}

int main_demo2() {
    vector<int> P = {2, 3, 4};
    vector<int> B = {1, 2, 5};
    int M = 6;

    map<pair<int,int>, int> memo;
    int beneficio = mochila_memo(P, M, P.size(), B, memo);
    vector<int> S = reconstruir_mochila_memo(P, M, (int)P.size(), B, memo);

    cout << "Beneficio maximo: " << beneficio << endl;
    cout << "Objetos elegidos (numerados desde 1): ";
    for (int obj : S) cout << obj << " ";
    cout << endl;
    return 0;
}

main_demo2();
```

El resultado, objetos $\{1,3\}$, tiene sentido: sus pesos son $2+4=6$
(justo la capacidad completa) y su beneficio $1+5=6$, que coincide con el
beneficio máximo calculado antes.

## Programación dinámica ascendente

Pasamos ahora al método que vamos a priorizar en la asignatura: la PD
ascendente. Como siempre, seguimos los cuatro pasos ya conocidos.

**Estudiar las dimensiones de la tabla.** La ecuación de recurrencia
depende de dos parámetros, $j$ y $m$, así que necesitamos una tabla
bidimensional. Como queremos llegar a resolver $P(n,M)$, la tabla debe
cubrir $j=0,\dots,n$ y $m=0,\dots,M$, es decir, tiene dimensiones
$(n+1)\times(M+1)$ (los $+1$ son para incluir las filas y columnas
correspondientes a los casos base $j=0$ y $m=0$).

**Estudiar el DAG de los subproblemas y elegir un orden topológico.**
Trabajemos sobre un ejemplo concreto para verlo con claridad: $n=3$,
$M=6$, pesos $p=(2,3,4)$ y beneficios $b=(1,2,5)$. La tabla, antes de
rellenar, tiene esta forma (cada celda es un subproblema $P(j,m)$
pendiente de calcular):

| $j\backslash m$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| **0** | $P(0,0)$ | $P(0,1)$ | $P(0,2)$ | $P(0,3)$ | $P(0,4)$ | $P(0,5)$ | $P(0,6)$ |
| **1** | $P(1,0)$ | $P(1,1)$ | $P(1,2)$ | $P(1,3)$ | $P(1,4)$ | $P(1,5)$ | $P(1,6)$ |
| **2** | $P(2,0)$ | $P(2,1)$ | $P(2,2)$ | $P(2,3)$ | $P(2,4)$ | $P(2,5)$ | $P(2,6)$ |
| **3** | $P(3,0)$ | $P(3,1)$ | $P(3,2)$ | $P(3,3)$ | $P(3,4)$ | $P(3,5)$ | $P(3,6)$ |

Cada celda $P(j,m)$, con $j,m>0$, depende de dos celdas de la fila
anterior: $P(j-1,m)$ y $P(j-1,m-p_j)$. Es decir, el DAG de dependencias
conecta cada fila únicamente con la fila inmediatamente anterior. Esto
deja muy claro un orden topológico razonable: recorrer las filas de
arriba hacia abajo ($j=0,1,\dots,n$) y, dentro de cada fila, las columnas
de izquierda a derecha ($m=0,1,\dots,M$).

**Rellenar la tabla siguiendo ese orden.**

```{code-cell}
#include <iostream>
#include <vector>
#include <limits>
#include <iomanip>
using namespace std;

int mochila_ascendente(vector<int>& P, int M, int n, vector<int>& B, vector<vector<int>>& array) {
    for (int x = 1; x <= n; x++) {
        for (int y = 1; y <= M; y++) {
            int m1, m2;
            if (y - P[x - 1] >= 0) {
                m1 = B[x - 1] + array[x - 1][y - P[x - 1]];
                m2 = array[x - 1][y];
            } else {
                m1 = numeric_limits<int>::min();
                m2 = array[x - 1][y];
            }
            array[x][y] = max(m1, m2);
        }
    }
    return array[n][M];
}

int main_demo3() {
    vector<int> P = {2, 3, 4};
    vector<int> B = {1, 2, 5};
    int n = 3, M = 6;
    vector<vector<int>> array(n + 1, vector<int>(M + 1, 0));

    int resultado = mochila_ascendente(P, M, n, B, array);

    cout << "Tabla P(j, m), filas j = 0..3, columnas m = 0..6:" << endl;
    for (int j = 0; j <= n; j++) {
        for (int m = 0; m <= M; m++) {
            cout << setw(3) << array[j][m];
        }
        cout << endl;
    }
    cout << "P(" << n << "," << M << ") = " << resultado << endl;
    return 0;
}

main_demo3();
```

La tabla que obtenemos al ejecutar el programa es exactamente la que
predice la teoría, y en particular $P(3,6)=6$ coincide con el resultado
que ya habíamos obtenido con memoización: buena señal de que ambas
formulaciones son, en efecto, equivalentes.

## Reconstruir la solución (PD ascendente)

La reconstrucción a partir de la tabla sigue la misma lógica que la
reconstrucción a partir de `memo`: partimos de la celda $(n,M)$ y, en
cada paso, comparamos las dos alternativas de la recurrencia usando los
valores ya almacenados en la tabla, para decidir si el objeto
correspondiente entró en la solución óptima o no.

```{code-cell}
#include <iostream>
#include <vector>
#include <limits>
using namespace std;

// mochila_ascendente ya quedó definida en la celda anterior: la reutilizamos
// para rellenar la tabla, en lugar de duplicar el bucle de relleno aquí.

pair<int, vector<int>> mochila_ascendente_reconstruir(vector<int>& P, int M, int n, vector<int>& B) {
    vector<vector<int>> array(n + 1, vector<int>(M + 1, 0));
    mochila_ascendente(P, M, n, B, array);

    int x_actual = n;
    int y_actual = M;
    vector<int> S;
    while (x_actual != 0) {
        int m1, m2;
        if (y_actual - P[x_actual - 1] >= 0) {
            m1 = B[x_actual - 1] + array[x_actual - 1][y_actual - P[x_actual - 1]];
            m2 = array[x_actual - 1][y_actual];
        } else {
            m1 = numeric_limits<int>::min();
            m2 = array[x_actual - 1][y_actual];
        }
        if (m1 > m2) {
            S.push_back(x_actual);
            y_actual -= P[x_actual - 1];
        }
        x_actual = x_actual - 1;
    }
    return {array[n][M], S};
}

int main_demo4() {
    vector<int> P = {2, 3, 4};
    vector<int> B = {1, 2, 5};
    int n = 3, M = 6;

    auto [beneficio, S] = mochila_ascendente_reconstruir(P, M, n, B);

    cout << "Beneficio maximo: " << beneficio << endl;
    cout << "Objetos elegidos (numerados desde 1): ";
    for (int obj : S) cout << obj << " ";
    cout << endl;
    return 0;
}

main_demo4();
```

Como era de esperar, obtenemos otra vez los objetos $\{1,3\}$ y el mismo
beneficio $6$: memoización y PD ascendente resuelven, literalmente, el
mismo problema.

## ¿Por qué $O(nM)$ no contradice que el problema sea NP-completo?

El algoritmo ascendente consiste en rellenar una tabla de tamaño
$(n+1)\times(M+1)$, así que su tiempo es $O(nM)$. A primera vista, esto
parece un algoritmo polinómico para un problema —la mochila 0/1— que
sabemos que es NP-completo. Si de verdad lo fuera, tendríamos una
demostración de que P = NP, lo cual sería, como poco, sorprendente. Por
suerte (o por desgracia, según se mire) no hay ninguna contradicción, y
entender por qué es una lección importante sobre qué significa
"polinómico".

La clave está en qué entendemos por "tamaño de la entrada". $O(nM)$ es
polinómico *en el valor de $M$*, pero $M$ no es el tamaño de la entrada:
es un **número**, un dato de entrada como cualquier otro, y el tamaño que
ocupa ese dato al representarlo en un ordenador no es $M$, sino la
cantidad de **bits** necesarios para escribirlo, es decir,
aproximadamente $\log_2 M$. Un algoritmo es polinómico cuando su tiempo
es polinómico en el tamaño *real* de la entrada —el número de bits—, no
en el valor numérico de un dato de entrada. Un algoritmo cuyo tiempo es
polinómico en el *valor* de un número pero exponencial en su número de
*bits* se llama **pseudo-polinomial**: parece polinómico si uno confunde
"$M$" con "el tamaño de $M$", pero no lo es en el sentido riguroso del
término.

Veámoslo con números concretos. Supongamos $n=10$ objetos y una capacidad
$M=8$. En binario, $8 = 1000_2$ se representa con $4$ bits. El tiempo del
algoritmo es entonces

$$t \sim n \cdot M = 10 \times 8 = 80.$$

Si ahora doblamos $n$ a $20$ (dejando $M=8$ igual), el tiempo pasa a

$$t \sim 20 \times 8 = 160,$$

exactamente el doble: doblar un factor que ya era polinómico ($n$) se
traduce, como es de esperar, en doblar el tiempo. Nada sorprendente
todavía.

Pero fijémonos en qué ocurre si, en lugar de doblar $n$, doblamos el
**número de bits** que hacen falta para representar $M$ (dejando $n=10$
fijo). Pasar de $4$ bits a $8$ bits no significa que $M$ pase de $8$ a
$16$: significa que $M$ pasa de $8=1000_2$ a
$M=128=10000000_2$ —el mayor número representable con $8$ bits en esta
familia de potencias de dos—, un salto de valor mucho mayor que "el
doble". El tiempo resultante es

$$t \sim n \cdot M = 10 \times 128 = 1280,$$

dieciséis veces más que los $80$ originales, a partir de doblar
*únicamente* el número de bits de $M$. Ahí está el problema: en términos
del tamaño real de la entrada (bits), el algoritmo no es lineal en $M$,
sino exponencial, porque

$$t(n) \sim n \cdot M = n \cdot 2^{\log_2 M} \in O\!\left(n\, 2^{\text{bits}}\right).$$

Esto es exactamente lo que se entiende por *pseudo-polinomial*: el
algoritmo es lineal en el valor de $M$, pero exponencial en la longitud
(el número de bits) de $M$. Y como el tamaño de entrada "correcto" para
medir la complejidad de un algoritmo es siempre el número de bits, no el
valor numérico, $O(nM)$ es, en rigor, un algoritmo exponencial —lo cual
es perfectamente compatible con que la mochila 0/1 sea NP-completa—. Lo
que sí nos da la programación dinámica, y no es poco, es un algoritmo
extremadamente eficiente en la práctica siempre que $M$ no sea
astronómicamente grande, que es exactamente el motivo por el que se sigue
usando a pesar de esta sutileza teórica.
