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

# Recorrido turístico por Manhattan

El segundo problema que vamos a resolver con programación dinámica es,
en apariencia, muy distinto de la mochila 0/1, pero comparte con ella la
misma estructura de fondo. Se conoce como el **recorrido turístico por
Manhattan**: tenemos un grafo $G=(V,E)$ con forma de rejilla (*grid*),
en el que cada arista tiene un peso asignado —piénsese en cada peso como
el "interés turístico" de recorrer esa calle—. Partimos de la esquina
$(0,0)$ y queremos llegar a la esquina opuesta de la rejilla, moviéndonos
únicamente hacia abajo o hacia la derecha (nunca hacia arriba ni hacia la
izquierda), de forma que se maximice el interés total acumulado en el
recorrido.

```{figure} figures/grid.png
:width: 45%
:alt: Rejilla de Manhattan con pesos en las aristas
Ejemplo de rejilla de Manhattan: los pesos de las aristas horizontales y
verticales representan el interés turístico de recorrerlas.
```

Para trabajar con precisión conviene fijar la notación. Suponemos un
tablero cuadrado con $n\times n$ nodos, numerados $0,\dots,n-1$ en cada
dimensión; el nodo inicial es $(0,0)$ y el nodo destino es $(n-1,n-1)$,
la esquina opuesta. El grafo se codifica mediante dos matrices de pesos:

```cpp
// down[i][j] es el peso de la arista que va de (i,j) a (i+1,j)
vector<vector<int>> down = { /* ... */ };
// right[i][j] es el peso de la arista que va de (i,j) a (i,j+1)
vector<vector<int>> right = { /* ... */ };
```

En todo este capítulo vamos a trabajar sobre el mismo ejemplo concreto,
una rejilla de $5\times 5$ nodos (es decir, $n=5$) con las siguientes
matrices de pesos, que reaparecerán en el `main` de cada uno de los
programas de este capítulo:

```cpp
vector<vector<int>> down = {
    {1, 0, 2, 4, 3},
    {4, 6, 5, 2, 1},
    {4, 4, 5, 2, 1},
    {5, 6, 8, 5, 3}
};
vector<vector<int>> right = {
    {3, 2, 4, 0},
    {3, 2, 4, 2},
    {0, 7, 3, 4},
    {3, 3, 0, 2},
    {1, 3, 2, 2}
};
```

Nótese que `down` tiene $4$ filas de $5$ elementos ($n-1$ filas: no se
puede bajar desde la última fila) y `right` tiene $5$ filas de $4$
elementos ($n-1$ columnas: no se puede ir a la derecha desde la última
columna), tal y como corresponde a una rejilla de $5\times5$ nodos.

## La ecuación de recurrencia

El primer paso, como siempre el más delicado, es encontrar la ecuación
de recurrencia. En programación dinámica, lo que devuelve la ecuación de
recurrencia es precisamente la cantidad que queremos maximizar o
minimizar; aquí, definimos $S(i,j)$ como el beneficio máximo conseguible
al llegar a la casilla $(i,j)$ partiendo de $(0,0)$. Para plantear la
recurrencia conviene hacerse siempre la misma pregunta: *¿cómo he podido
llegar a la casilla $(i,j)$?*

Si $(i,j)$ no es la casilla inicial, solo hay dos posibles predecesores:
desde arriba, $(i-1,j)$, cruzando la arista de peso
$e_\text{arriba}=\texttt{down}[i-1][j]$; o desde la izquierda,
$(i,j-1)$, cruzando la arista de peso
$e_\text{izquierda}=\texttt{right}[i][j-1]$. Si estamos en el borde
superior ($i=0$) solo puede haberse llegado desde la izquierda, y si
estamos en el borde izquierdo ($j=0$) solo puede haberse llegado desde
arriba; si estamos en ambos bordes a la vez, estamos en el origen. Esto
da la recurrencia

$$
S(i, j)=
\begin{cases}
  0         & i = j = 0 \\
  S(i-1,j) + e_\text{arriba} & j = 0,\ i>0 \\
  S(i,j - 1) + e_\text{izquierda} &  i = 0,\ j>0 \\
 \max \bigl(S(i-1,j) + e_\text{arriba},\ S(i,j-1) + e_\text{izquierda}\bigr) & \text{resto de casos}
\end{cases}
$$

con $e_\text{arriba} = \texttt{down}[i-1][j]$ y
$e_\text{izquierda} = \texttt{right}[i][j-1]$. El problema original es
$S(n-1,n-1)$, el beneficio máximo de llegar hasta la esquina opuesta.

## Programación dinámica con memoización

El segundo paso es escoger la técnica de PD y aplicarla; empecemos por
memoización. Antes de memoizar nada, escribamos la recursión ingenua tal
cual sale de la ecuación anterior:

```{code-cell}
#include <iostream>
#include <vector>
#include <limits>
using namespace std;

int manhattan_recursivo(int i, int j, vector<vector<int>>& down, vector<vector<int>>& right) {
    if (i == 0 && j == 0)
        return 0;
    int m1, m2;
    if (i > 0) {
        int e_arriba = down[i - 1][j];
        m1 = manhattan_recursivo(i - 1, j, down, right) + e_arriba;
    } else {
        m1 = numeric_limits<int>::min();
    }
    if (j > 0) {
        int e_izquierda = right[i][j - 1];
        m2 = manhattan_recursivo(i, j - 1, down, right) + e_izquierda;
    } else {
        m2 = numeric_limits<int>::min();
    }
    return max(m1, m2);
}

int main_demo1() {
    vector<vector<int>> down = {
        {1, 0, 2, 4, 3},
        {4, 6, 5, 2, 1},
        {4, 4, 5, 2, 1},
        {5, 6, 8, 5, 3}
    };
    vector<vector<int>> right = {
        {3, 2, 4, 0},
        {3, 2, 4, 2},
        {0, 7, 3, 4},
        {3, 3, 0, 2},
        {1, 3, 2, 2}
    };

    int n = 5; // 5x5 nodos
    int resultado = manhattan_recursivo(n - 1, n - 1, down, right);
    cout << "Beneficio maximo (recursivo ingenuo): " << resultado << endl;
    return 0;
}

main_demo1();
```

¿Qué complejidad tiene esta función? Cada llamada `manhattan_recursivo(i,
j, ...)`, si no está en un caso base, dispara como mucho dos llamadas
recursivas, sobre $(i-1,j)$ y $(i,j-1)$: la recurrencia de tiempo es
aproximadamente $t(i,j) = t(i-1,j) + t(i,j-1) + \Theta(1)$, cuya solución
es $\Theta(2^{i+j})$ (de forma análoga a como el árbol de llamadas de
Fibonacci crecía como $\varphi^n$, aquí crece como $2^{i+j}$, ya que en
cada nivel el número de llamadas se puede llegar a doblar). El problema
grande que realmente nos interesa es $S(n-1,n-1)$, es decir, $i=j=n-1$,
así que sustituyendo obtenemos

$$\Theta(2^{(n-1)+(n-1)}) = \Theta(2^{2n-2}) \approx \Theta(4^{n}).$$

Añadamos ahora memoización, exactamente con la misma estructura que ya
vimos con Fibonacci y con la mochila: consultar la caché al entrar,
calcular solo si hace falta, y guardar el resultado antes de devolverlo.

```{code-cell}
#include <iostream>
#include <vector>
#include <map>
#include <limits>
using namespace std;

int manhattan_memo(int i, int j, vector<vector<int>>& down, vector<vector<int>>& right, map<pair<int,int>,int>& memo) {
    if (memo.count({i,j}))
        return memo[{i,j}];
    int m;
    if (i == 0 && j == 0)
        m = 0;
    else {
        int m1, m2;
        if (i > 0) {
            int e_arriba = down[i - 1][j];
            m1 = manhattan_memo(i - 1, j, down, right, memo) + e_arriba;
        } else {
            m1 = numeric_limits<int>::min();
        }
        if (j > 0) {
            int e_izquierda = right[i][j - 1];
            m2 = manhattan_memo(i, j - 1, down, right, memo) + e_izquierda;
        } else {
            m2 = numeric_limits<int>::min();
        }
        m = max(m1, m2);
    }
    memo[{i,j}] = m;
    return m;
}

int main_demo2() {
    vector<vector<int>> down = {
        {1, 0, 2, 4, 3},
        {4, 6, 5, 2, 1},
        {4, 4, 5, 2, 1},
        {5, 6, 8, 5, 3}
    };
    vector<vector<int>> right = {
        {3, 2, 4, 0},
        {3, 2, 4, 2},
        {0, 7, 3, 4},
        {3, 3, 0, 2},
        {1, 3, 2, 2}
    };

    int n = 5;
    map<pair<int,int>,int> memo;
    int resultado = manhattan_memo(n - 1, n - 1, down, right, memo);
    cout << "Beneficio maximo (memoizado): " << resultado << endl;
    return 0;
}

main_demo2();
```

¿Qué orden tiene esta versión? Apliquemos, como siempre, la fórmula

$$\#\text{subproblemas distintos} \times \text{tiempo}/\text{subproblema}.$$

Los subproblemas están indexados por pares $(i,j)$ con
$i,j\in\{0,\dots,n-1\}$, así que hay $n^2$ subproblemas distintos; el
trabajo no recursivo de cada uno —dos comparaciones, dos sumas, un
`max`— es constante, $\Theta(1)$. Por tanto

$$t(n) = n^2 \cdot \Theta(1) = \Theta(n^2),$$

una mejora enorme frente al $\Theta(4^n)$ de la versión ingenua.

## Reconstruir el camino

Ejecutar `manhattan_memo(n-1, n-1, ...)` nos da el beneficio máximo, pero
no el camino que lo consigue. Para recuperarlo usamos el diccionario
`memo` ya construido y vamos, en cada paso, viendo cuál de las dos
alternativas de la recurrencia es la que explica el valor almacenado —es
decir, cuál es el argmáx—.

Veámoslo primero con el ejemplo concreto de nuestra rejilla. Tras
ejecutar `manhattan_memo`, la caché `memo` contiene, entre otros, los
valores $\texttt{memo}[(3,4)]=25$, $\texttt{memo}[(4,3)]=32$ y
$\texttt{memo}[(4,4)]=34$ (podemos comprobarlo con la tabla que
obtendremos más abajo). Razonemos sobre la casilla $(4,4)$: sabemos que
el camino óptimo hasta ella tiene beneficio $34$, y que solo se puede
haber llegado desde arriba, $(3,4)$, o desde la izquierda, $(4,3)$.
Comparamos:

$$34 = \max(\underbrace{32 + 2}_{\text{desde }(4,3)},\ \underbrace{25 + 3}_{\text{desde }(3,4)}),$$

y como la primera opción es la que da $34$, concluimos que el camino
óptimo llega a $(4,4)$ desde $(4,3)$. Repitiendo este mismo razonamiento
en $(4,3)$, y así sucesivamente, hasta llegar a $(0,0)$, reconstruimos el
camino completo.

```{code-cell}
#include <iostream>
#include <vector>
#include <map>
#include <limits>
#include <algorithm>
using namespace std;

// manhattan_memo ya quedó definida en la celda anterior y sigue viva en el
// entorno del cuaderno: no hace falta volver a definirla aquí.

vector<pair<int,int>> reconstruir_memo(map<pair<int,int>,int>& memo,
                                        vector<vector<int>>& down, vector<vector<int>>& right,
                                        int n, int m) {
    pair<int,int> pos_actual = {n,m};
    vector<pair<int,int>> S;
    while (pos_actual != make_pair(0,0)) {
        S.push_back(pos_actual);
        int i = pos_actual.first;
        int j = pos_actual.second;
        int valor = memo[{i,j}];
        int m1, m2;
        if (i > 0) {
            int e_arriba = down[i - 1][j];
            m1 = memo[{i-1,j}] + e_arriba;
        } else {
            m1 = numeric_limits<int>::min();
        }
        if (j > 0) {
            int e_izquierda = right[i][j - 1];
            m2 = memo[{i,j-1}] + e_izquierda;
        } else {
            m2 = numeric_limits<int>::min();
        }
        if (valor == m1)
            pos_actual = {i-1, j};
        else
            pos_actual = {i, j-1};
    }
    S.push_back({0, 0});
    reverse(S.begin(), S.end());
    return S;
}

int main_demo3() {
    vector<vector<int>> down = {
        {1, 0, 2, 4, 3},
        {4, 6, 5, 2, 1},
        {4, 4, 5, 2, 1},
        {5, 6, 8, 5, 3}
    };
    vector<vector<int>> right = {
        {3, 2, 4, 0},
        {3, 2, 4, 2},
        {0, 7, 3, 4},
        {3, 3, 0, 2},
        {1, 3, 2, 2}
    };

    int n = 5;
    map<pair<int,int>,int> memo;
    int resultado = manhattan_memo(n - 1, n - 1, down, right, memo);
    cout << "Beneficio maximo: " << resultado << endl;

    vector<pair<int,int>> camino = reconstruir_memo(memo, down, right, n - 1, n - 1);
    cout << "Camino optimo: ";
    for (auto [i, j] : camino) cout << "(" << i << "," << j << ") ";
    cout << endl;
    return 0;
}

main_demo3();
```

El camino obtenido, $(0,0)\to(1,0)\to(1,1)\to(2,1)\to(2,2)\to(3,2)\to
(4,2)\to(4,3)\to(4,4)$, termina en efecto llegando a $(4,4)$ desde
$(4,3)$, tal y como habíamos razonado a mano.

## Programación dinámica ascendente

Pasamos ahora al método ascendente, siguiendo otra vez los cuatro pasos
de siempre.

**Estudiar las dimensiones de la tabla.** Tenemos un subproblema $S(i,j)$
por cada $i,j=0,\dots,n-1$: en total $n^2$ subproblemas, parametrizados
por $(i,j)$. La tabla que necesitamos es, por tanto, de tamaño
$n\times n$, con la celda $(i,j)$ almacenando el valor de $S(i,j)$.

**Estudiar el DAG de los subproblemas.** Cada celda $(i,j)$ depende de su
vecina de arriba, $(i-1,j)$, y de su vecina de la izquierda, $(i,j-1)$
(cuando existen). El DAG resultante tiene esta forma:

```{figure} figures/dagMan.png
:width: 55%
:alt: DAG de dependencias de los subproblemas de Manhattan
DAG de dependencias de Manhattan: cada celda $(i,j)$ depende de la celda
de encima y de la celda de su izquierda.
```

**Seleccionar un orden topológico.** Nos vale más de un orden topológico
para este DAG (por ejemplo, recorrer por diagonales también funcionaría),
pero el más simple y natural es recorrer las filas de arriba hacia abajo
y, dentro de cada fila, de izquierda a derecha: para cada
$i=0,\dots,n-1$, para cada $j=0,\dots,n-1$, rellenar $S(i,j)$. Con este
orden, cuando le toca el turno a $(i,j)$, tanto $(i-1,j)$ como $(i,j-1)$
ya se han calculado.

**Rellenar la tabla siguiendo ese orden.**

```{code-cell}
#include <iostream>
#include <vector>
#include <limits>
#include <iomanip>
using namespace std;

int manhattan_ascendente(int n, int m, vector<vector<int>>& down, vector<vector<int>>& right, vector<vector<int>>& array) {
    for (int i = 0; i < n; i++) {
        for (int j = 0; j < m; j++) {
            if (i == 0 && j == 0)
                array[i][j] = 0;
            else {
                int m1, m2;
                if (i > 0) {
                    int e_arriba = down[i - 1][j];
                    m1 = array[i-1][j] + e_arriba;
                } else {
                    m1 = numeric_limits<int>::min();
                }
                if (j > 0) {
                    int e_izquierda = right[i][j - 1];
                    m2 = array[i][j-1] + e_izquierda;
                } else {
                    m2 = numeric_limits<int>::min();
                }
                array[i][j] = max(m1, m2);
            }
        }
    }
    return array[n-1][m-1];
}

int main_demo4() {
    vector<vector<int>> down = {
        {1, 0, 2, 4, 3},
        {4, 6, 5, 2, 1},
        {4, 4, 5, 2, 1},
        {5, 6, 8, 5, 3}
    };
    vector<vector<int>> right = {
        {3, 2, 4, 0},
        {3, 2, 4, 2},
        {0, 7, 3, 4},
        {3, 3, 0, 2},
        {1, 3, 2, 2}
    };

    int n = 5;
    vector<vector<int>> array(n, vector<int>(n, 0));
    int resultado = manhattan_ascendente(n, n, down, right, array);

    cout << "Tabla S(i,j):" << endl;
    for (int i = 0; i < n; i++) {
        for (int j = 0; j < n; j++) cout << setw(4) << array[i][j];
        cout << endl;
    }
    cout << "S(" << n-1 << "," << n-1 << ") = " << resultado << endl;
    return 0;
}

main_demo4();
```

La tabla resultante coincide, casilla a casilla, con la que ya habíamos
reconstruido a partir de `memo`: en particular $S(4,4)=34$, el mismo
beneficio máximo obtenido con memoización.

## Reconstruir la solución (PD ascendente)

Para reconstruir el camino a partir de la tabla usamos exactamente la
misma idea que con `memo`, solo que ahora consultamos la tabla en lugar
del diccionario.

```{code-cell}
#include <iostream>
#include <vector>
#include <limits>
#include <algorithm>
using namespace std;

pair<int, vector<pair<int,int>>> manhattan_ascendente_solucion(int n, int m, vector<vector<int>>& down, vector<vector<int>>& right) {
    // reutilizamos manhattan_ascendente (celda anterior) para rellenar la tabla
    vector<vector<int>> array(n, vector<int>(m, 0));
    manhattan_ascendente(n, m, down, right, array);

    pair<int,int> pos_actual = {n-1, m-1};
    vector<pair<int,int>> S;
    while (pos_actual != make_pair(0,0)) {
        S.push_back(pos_actual);
        int i = pos_actual.first;
        int j = pos_actual.second;
        int valor = array[i][j];
        int m1;
        if (i > 0)
            m1 = array[i-1][j] + down[i-1][j];
        else
            m1 = numeric_limits<int>::min();
        if (valor == m1)
            pos_actual = {i-1, j};
        else
            pos_actual = {i, j-1};
    }
    S.push_back({0, 0});
    reverse(S.begin(), S.end());
    return {array[n-1][m-1], S};
}

int main_demo5() {
    vector<vector<int>> down = {
        {1, 0, 2, 4, 3},
        {4, 6, 5, 2, 1},
        {4, 4, 5, 2, 1},
        {5, 6, 8, 5, 3}
    };
    vector<vector<int>> right = {
        {3, 2, 4, 0},
        {3, 2, 4, 2},
        {0, 7, 3, 4},
        {3, 3, 0, 2},
        {1, 3, 2, 2}
    };

    int n = 5;
    auto [resultado, camino] = manhattan_ascendente_solucion(n, n, down, right);

    cout << "Beneficio maximo: " << resultado << endl;
    cout << "Camino optimo: ";
    for (auto [i, j] : camino) cout << "(" << i << "," << j << ") ";
    cout << endl;
    return 0;
}

main_demo5();
```

Como cabía esperar, obtenemos exactamente el mismo beneficio máximo,
$34$, y exactamente el mismo camino óptimo que con memoización: una vez
más, las dos formulaciones de programación dinámica son, en efecto, la
misma solución vista desde dos ángulos distintos.
