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

# Multiplicación de matrices: Strassen

Cambiamos de problema, pero no de estrategia: vamos a repetir, sobre la
multiplicación de matrices, el mismo guion que ya seguimos con la
multiplicación de enteros largos. Primero identificamos el algoritmo
clásico y su coste; después probamos una división "ingenua" que resulta
no mejorar nada; y por último vemos el truco algebraico —esta vez debido
a Volker Strassen (1969)— que sí consigue bajar el orden de
crecimiento. El problema, en esta ocasión, es:

```{admonition} Problema de multiplicación de matrices
:class: note
Dadas dos matrices cuadradas $A$ y $B$ de tamaño $n \times n$, calcular
$C = A \cdot B$, donde $C[i,j] = \sum_{k=1}^n A[i,k]\,B[k,j]$.
```

## El algoritmo clásico

La definición misma del producto matricial ya es, en esencia, el
algoritmo: para cada posición $(i,j)$ de la matriz resultado, se recorre
el índice $k$ acumulando el producto de la fila $i$ de $A$ por la
columna $j$ de $B$. En código, esto son tres bucles anidados:

```{code-cell}
#include <iostream>
#include <vector>
using namespace std;
using Matriz = vector<vector<int>>;

void imprimir(const Matriz& A) {
    for (const auto& fila : A) {
        for (int x : fila) cout << x << "\t";
        cout << "\n";
    }
}

Matriz mulClasica(const Matriz& a, const Matriz& b) {
    int n = a.size();
    Matriz c(n, vector<int>(n, 0));
    for (int i = 0; i < n; i++) {
        for (int j = 0; j < n; j++) {
            int suma = 0;
            for (int k = 0; k < n; k++) {
                suma += a[i][k] * b[k][j];
            }
            c[i][j] = suma;
        }
    }
    return c;
}

int main_demo1() {
    Matriz A = {{1, 2, 3, 4}, {5, 6, 7, 8}, {9, 10, 11, 12}, {13, 14, 15, 16}};
    Matriz B = {{16, 15, 14, 13}, {12, 11, 10, 9}, {8, 7, 6, 5}, {4, 3, 2, 1}};
    Matriz C = mulClasica(A, B);
    cout << "C = A * B (algoritmo clasico):\n";
    imprimir(C);
    return 0;
}

main_demo1();
```

Los tres bucles anidados, cada uno de tamaño $n$, hacen que este
algoritmo tenga un coste evidente de $\Theta(n^3)$. Al igual que con la
multiplicación de enteros, este es el punto de partida que Divide y
Vencerás va a intentar mejorar.

## Un primer intento de Divide y Vencerás (que tampoco funciona)

Por simplicidad, supongamos que $n = 2^k$ y sea $m = n/2$. Partimos cada
matriz en cuatro submatrices de tamaño $\frac{n}{2} \times \frac{n}{2}$:

$$
\begin{pmatrix} C_{11} & C_{12} \\ C_{21} & C_{22} \end{pmatrix}
=
\begin{pmatrix} A_{11} & A_{12} \\ A_{21} & A_{22} \end{pmatrix}
\begin{pmatrix} B_{11} & B_{12} \\ B_{21} & B_{22} \end{pmatrix}.
$$

Multiplicando por bloques exactamente como se multiplican matrices de
$2\times 2$, obtenemos

$$
C_{11} = A_{11}B_{11} + A_{12}B_{21}, \qquad
C_{12} = A_{11}B_{12} + A_{12}B_{22},
$$

$$
C_{21} = A_{21}B_{11} + A_{22}B_{21}, \qquad
C_{22} = A_{21}B_{12} + A_{22}B_{22}.
$$

Cada una de estas cuatro igualdades requiere dos multiplicaciones de
submatrices de tamaño $n/2$, así que en total hacen falta **ocho**
multiplicaciones recursivas: $A_{11}B_{11}$, $A_{12}B_{21}$,
$A_{11}B_{12}$, $A_{12}B_{22}$, $A_{21}B_{11}$, $A_{22}B_{21}$,
$A_{21}B_{12}$ y $A_{22}B_{22}$. Implementémoslo:

```{code-cell}
Matriz add(const Matriz& A, const Matriz& B) {
    int n = A.size();
    Matriz C(n, vector<int>(n));
    for (int i = 0; i < n; i++)
        for (int j = 0; j < n; j++)
            C[i][j] = A[i][j] + B[i][j];
    return C;
}

// extrae la submatriz m x m que empieza en (fila0, col0)
Matriz submatriz(const Matriz& A, int fila0, int col0, int m) {
    Matriz S(m, vector<int>(m));
    for (int i = 0; i < m; i++)
        for (int j = 0; j < m; j++)
            S[i][j] = A[fila0 + i][col0 + j];
    return S;
}

// combina 4 bloques m x m en una matriz 2m x 2m
Matriz combinar(const Matriz& C11, const Matriz& C12,
                 const Matriz& C21, const Matriz& C22) {
    int m = C11.size();
    Matriz C(2 * m, vector<int>(2 * m));
    for (int i = 0; i < m; i++) {
        for (int j = 0; j < m; j++) {
            C[i][j] = C11[i][j];
            C[i][j + m] = C12[i][j];
            C[i + m][j] = C21[i][j];
            C[i + m][j + m] = C22[i][j];
        }
    }
    return C;
}

// DyV ingenuo: 8 multiplicaciones recursivas
Matriz mulDyV(const Matriz& A, const Matriz& B) {
    int n = A.size();
    if (n == 1) return {{A[0][0] * B[0][0]}};
    int m = n / 2;
    Matriz A11 = submatriz(A, 0, 0, m), A12 = submatriz(A, 0, m, m);
    Matriz A21 = submatriz(A, m, 0, m), A22 = submatriz(A, m, m, m);
    Matriz B11 = submatriz(B, 0, 0, m), B12 = submatriz(B, 0, m, m);
    Matriz B21 = submatriz(B, m, 0, m), B22 = submatriz(B, m, m, m);

    Matriz C11 = add(mulDyV(A11, B11), mulDyV(A12, B21));
    Matriz C12 = add(mulDyV(A11, B12), mulDyV(A12, B22));
    Matriz C21 = add(mulDyV(A21, B11), mulDyV(A22, B21));
    Matriz C22 = add(mulDyV(A21, B12), mulDyV(A22, B22));

    return combinar(C11, C12, C21, C22);
}

int main_demo2() {
    Matriz A = {{1, 2, 3, 4}, {5, 6, 7, 8}, {9, 10, 11, 12}, {13, 14, 15, 16}};
    Matriz B = {{16, 15, 14, 13}, {12, 11, 10, 9}, {8, 7, 6, 5}, {4, 3, 2, 1}};
    Matriz C = mulDyV(A, B);
    cout << "C = A * B (DyV ingenuo, 8 multiplicaciones):\n";
    imprimir(C);
    return 0;
}

main_demo2();
```

El resultado, como era de esperar, coincide con el del algoritmo
clásico. Analicemos el coste:

- **Dividir:** crear las ocho submatrices $A_{11}, A_{12}, A_{21},
  A_{22}, B_{11}, B_{12}, B_{21}, B_{22}$ cuesta $O(n^2)$ (hay que copiar
  $\Theta(n^2)$ elementos en total).
- **Vencer:** ocho multiplicaciones recursivas de matrices de tamaño
  $n/2$.
- **Combinar:** las sumas para obtener $C_{11}, C_{12}, C_{21}, C_{22}$
  cuestan $\Theta(n^2)$.

La recurrencia es $t(n) = 8t(n/2) + O(n^2)$. Aplicando el teorema
maestro con $a=8$, $b=2$, $c=2$: como $n^{\log_2 8} = n^3$ y $c=2 <
\log_2 8 = 3$, estamos en el primer caso, y

$$
t(n) \in \Theta(n^3).
$$

De nuevo, exactamente el mismo orden que el algoritmo clásico: haber
introducido la recursión no nos ha ahorrado nada. El motivo es idéntico
al del capítulo anterior: $a = 8 = 2^3$ hace que el exponente resultante
sea $3$, igual que el algoritmo directo. Para mejorar, hace falta bajar
el número de multiplicaciones recursivas por debajo de $8$.

## La idea de Strassen

```{admonition} Idea principal de Strassen
:class: note
Reducir el número de multiplicaciones recursivas a $7$, para obtener un
orden estrictamente mejor que $\Theta(n^3)$.
```

Strassen consiguió, con una combinación de sumas y restas de
submatrices bastante menos evidente que el truco de Karatsuba,
redefinir $C_{11}$, $C_{12}$, $C_{21}$ y $C_{22}$ a partir de solo siete
productos de submatrices:

$$
C_{11} = P + S - T + V, \qquad C_{12} = R + T, \qquad
C_{21} = Q + S, \qquad C_{22} = P + R - Q + U,
$$

donde

$$
\begin{aligned}
P &= (A_{11} + A_{22})(B_{11} + B_{22}), \\
Q &= (A_{21} + A_{22})\, B_{11}, \\
R &= A_{11}\, (B_{12} - B_{22}), \\
S &= A_{22}\, (B_{21} - B_{11}), \\
T &= (A_{11} + A_{12})\, B_{22}, \\
U &= (A_{21} - A_{11})(B_{11} + B_{12}), \\
V &= (A_{12} - A_{22})(B_{21} + B_{22}).
\end{aligned}
$$

```{dropdown} Comprobación de que las fórmulas son correctas
No es evidente a simple vista que esta combinación de $P,\dots,V$
reproduzca $C_{11}, C_{12}, C_{21}, C_{22}$; conviene comprobarlo
expandiendo. Por ejemplo, para $C_{12}$:
$$
R + T = A_{11}B_{12} - A_{11}B_{22} + A_{11}B_{22} + A_{12}B_{22}
      = A_{11}B_{12} + A_{12}B_{22},
$$
que es exactamente la definición de $C_{12}$. Para $C_{21}$:
$$
Q + S = A_{21}B_{11} + A_{22}B_{11} + A_{22}B_{21} - A_{22}B_{11}
      = A_{21}B_{11} + A_{22}B_{21} = C_{21}.
$$
Las comprobaciones de $C_{11} = P+S-T+V$ y $C_{22}=P+R-Q+U$ son más
largas pero igual de mecánicas: basta expandir cada producto y observar
que todos los términos "cruzados" que no pertenecen a la definición de
$C_{ij}$ se cancelan entre sí. El lector puede completarlas como
ejercicio, o simplemente confiar en que el código de más abajo, que
implementa literalmente estas fórmulas y se contrasta contra el
algoritmo clásico, es la comprobación empírica de que son correctas.
```

Al igual que con Karatsuba, lo llamativo es que hemos conseguido
reescribir cuatro sumas de dos productos cada una (ocho productos en
total) usando solo siete productos distintos, reutilizando cada uno de
ellos en más de una de las cuatro fórmulas. La ganancia parece pequeña
—de $8$ a $7$— pero, como vamos a ver, tiene un efecto considerable
sobre el exponente.

## Implementación

```{code-cell}
Matriz sub(const Matriz& A, const Matriz& B) {
    int n = A.size();
    Matriz C(n, vector<int>(n));
    for (int i = 0; i < n; i++)
        for (int j = 0; j < n; j++)
            C[i][j] = A[i][j] - B[i][j];
    return C;
}

// Strassen: 7 multiplicaciones recursivas
Matriz mulStrassen(const Matriz& A, const Matriz& B) {
    int n = A.size();
    if (n == 1) return {{A[0][0] * B[0][0]}};
    int m = n / 2;
    Matriz A11 = submatriz(A, 0, 0, m), A12 = submatriz(A, 0, m, m);
    Matriz A21 = submatriz(A, m, 0, m), A22 = submatriz(A, m, m, m);
    Matriz B11 = submatriz(B, 0, 0, m), B12 = submatriz(B, 0, m, m);
    Matriz B21 = submatriz(B, m, 0, m), B22 = submatriz(B, m, m, m);

    Matriz P = mulStrassen(add(A11, A22), add(B11, B22));
    Matriz Q = mulStrassen(add(A21, A22), B11);
    Matriz R = mulStrassen(A11, sub(B12, B22));
    Matriz S = mulStrassen(A22, sub(B21, B11));
    Matriz T = mulStrassen(add(A11, A12), B22);
    Matriz U = mulStrassen(sub(A21, A11), add(B11, B12));
    Matriz V = mulStrassen(sub(A12, A22), add(B21, B22));

    Matriz C11 = add(sub(add(P, S), T), V);
    Matriz C12 = add(R, T);
    Matriz C21 = add(Q, S);
    Matriz C22 = add(sub(add(P, R), Q), U);

    return combinar(C11, C12, C21, C22);
}

int main_demo3() {
    Matriz A = {{1, 2, 3, 4}, {5, 6, 7, 8}, {9, 10, 11, 12}, {13, 14, 15, 16}};
    Matriz B = {{16, 15, 14, 13}, {12, 11, 10, 9}, {8, 7, 6, 5}, {4, 3, 2, 1}};
    Matriz C = mulStrassen(A, B);
    cout << "C = A * B (Strassen, 7 multiplicaciones):\n";
    imprimir(C);
    return 0;
}

main_demo3();
```

El resultado vuelve a coincidir con el del algoritmo clásico, ahora
usando únicamente siete multiplicaciones recursivas por nivel en lugar
de ocho.

## Análisis de tiempo

Las tres fases de Strassen tienen el mismo coste no recursivo que la
versión ingenua, salvo que ahora resolvemos siete subproblemas en lugar
de ocho:

- **Dividir:** crear las ocho submatrices cuesta $O(n^2)$.
- **Vencer:** siete multiplicaciones recursivas de tamaño $n/2$: $P$,
  $Q$, $R$, $S$, $T$, $U$, $V$.
- **Combinar:** las sumas y restas para obtener $C_{11}, C_{12}, C_{21},
  C_{22}$ cuestan $\Theta(n^2)$.

La recurrencia resultante es

$$
t(n) = 7\,t(n/2) + O(n^2).
$$

Aplicando el teorema maestro con $a=7$, $b=2$, $c=2$: como $\log_2 7
\approx 2{,}807 > 2 = c$, estamos en el primer caso, y

$$
t(n) \in \Theta\!\left(n^{\log_2 7}\right) \approx \Theta(n^{2{,}807}).
$$

Igual que ocurría con Karatsuba, una reducción aparentemente modesta en
el número de subproblemas —de $8$ a $7$— hace bajar el exponente de $3$
a $\log_2 7 \approx 2{,}807$. Para matrices suficientemente grandes, esa
diferencia es significativa, y el algoritmo de Strassen (con las mismas
salvedades sobre constantes y caso base que discutimos para Karatsuba)
se usa en la práctica en bibliotecas de álgebra lineal de altas
prestaciones.

## La cota de complejidad de un problema

La historia de la multiplicación de matrices no termina en 1969. De
hecho, plantea una pregunta que va más allá de este algoritmo concreto:

```{admonition} Definición: cota de complejidad de un problema
:class: note
Se llama **cota de complejidad de un problema** al orden del algoritmo
más rápido *posible* que lo resuelve — no el más rápido que conocemos,
sino el mejor que puede existir.
```

La pregunta natural es: ¿cuál es esa cota para la multiplicación de
matrices? Y la respuesta honesta es que, a día de hoy, **no lo sabemos**.
Lo único que tenemos es una sucesión de algoritmos cada vez mejores, cada
uno de los cuales baja un poco el exponente conocido, sin que nadie haya
demostrado (todavía) que alguno de ellos sea óptimo:

| Algoritmo | Año | Orden |
|---|---|---|
| Clásico (triple bucle) | — | $\Theta(n^3)$ |
| V. Strassen | 1969 | $\Theta(n^{2{,}807})$ |
| V. Pan | 1984 | $\Theta(n^{2{,}795})$ |
| D. Coppersmith y S. Winograd | 1990 | $\Theta(n^{2{,}376})$ |
| V. Vassilevska (Williams) | 2014 | $\Theta(n^{2{,}373})$ |

La sucesión continúa incluso más allá de esta tabla (los récords
posteriores a 2014 siguen bajando el exponente en la tercera o cuarta
cifra decimal, con técnicas cada vez más sofisticadas y, en muchos
casos, de interés puramente teórico —los algoritmos tipo
Coppersmith–Winograd tienen constantes tan enormes que no son
competitivos en la práctica frente a Strassen para ningún tamaño de
matriz manejable—). El límite inferior teórico conocido es, trivialmente,
$\Omega(n^2)$ (hay que al menos *leer* los $n^2$ elementos de entrada),
pero nadie sabe si existe un algoritmo $\Theta(n^2)$, ni tampoco se ha
demostrado que no pueda existir. La multiplicación de matrices sigue
siendo, más de medio siglo después de Strassen, un problema abierto de
investigación: es un buen recordatorio de que "encontrar el algoritmo
más eficiente" no es siempre una pregunta con respuesta conocida, ni
siquiera para problemas tan fundamentales y estudiados como este.
