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

# Multiplicación de enteros largos: Karatsuba

Empezamos a poner en práctica el paradigma Divide y Vencerás con un
problema muy concreto y muy antiguo: multiplicar dos números enteros que
son tan grandes que ya no caben en un `int` o un `long long` de la
máquina. Esto no es un capricho académico: la criptografía de clave
pública, el cálculo con precisión arbitraria o los sistemas de álgebra
computacional necesitan multiplicar enteros de cientos o miles de
dígitos, muy por encima de los 64 bits que ofrece el hardware. Para poder
hacerlo, primero hay que decidir cómo se representa un entero así en
memoria.

## Representación de un entero largo

La representación más natural es una lista de dígitos. Por ejemplo, el
número $123$ se representa como la lista $[3, 2, 1]$: cada posición
almacena un dígito en base 10, y el índice $0$ contiene las
**unidades**. En general, el índice $i$ de la lista representa el
coeficiente que multiplica a $10^i$, de modo que si $A = [a_0, a_1,
\dots, a_{n-1}]$, el entero representado es

$$
A = \sum_{i=0}^{n-1} a_i \cdot 10^i.
$$

Esta convención —dígito menos significativo primero— tiene una ventaja
práctica importante: al sumar o multiplicar, los acarreos se propagan
hacia índices crecientes, en el mismo sentido en que recorremos la
lista, lo cual simplifica el código. Con esta representación, el
problema que nos ocupa es el siguiente.

```{admonition} Problema de multiplicación de enteros largos
:class: note
Dadas dos listas $A$ y $B$ que representan sendos enteros largos (en la
convención anterior), calcular la lista $C$ que representa el producto
$C = A \cdot B$.
```

## El algoritmo iterativo clásico

Antes de recurrir a Divide y Vencerás, conviene tener claro cuál es la
alternativa "de toda la vida": el algoritmo que aprendimos en la escuela
para multiplicar a mano, aplicado dígito a dígito. Por cada dígito de
$A$ se recorre toda la lista $B$, se acumula el producto en la posición
correspondiente de $C$ y se propaga el acarreo:

```{code-cell}
#include <iostream>
#include <vector>
#include <string>
using namespace std;

// convierte un string decimal a la representación little-endian
// (índice 0 = unidades)
vector<int> desdeString(const string& s) {
    vector<int> A;
    for (int i = (int)s.size() - 1; i >= 0; i--)
        A.push_back(s[i] - '0');
    return A;
}

void imprimir(const vector<int>& A) {
    for (int i = (int)A.size() - 1; i >= 0; i--) cout << A[i];
    cout << endl;
}

vector<int> multiplicar(const vector<int>& A, const vector<int>& B) {
    int n = A.size();
    int m = B.size();
    vector<int> C(n + m, 0);
    for (int i = 0; i < n; i++) {
        int carry = 0;
        for (int j = 0; j < m; j++) {
            int total = C[i + j] + A[i] * B[j] + carry;
            C[i + j] = total % 10;
            carry = total / 10;
        }
        C[i + m] += carry;
    }
    while (C.size() > 1 && C.back() == 0)
        C.pop_back();
    return C;
}

int main_demo1() {
    vector<int> A = desdeString("987654321");
    vector<int> B = desdeString("123456789");
    vector<int> C = multiplicar(A, B);
    cout << "A = "; imprimir(A);
    cout << "B = "; imprimir(B);
    cout << "A * B = "; imprimir(C);
    return 0;
}

main_demo1();
```

El coste de este algoritmo viene, evidentemente, del bucle doble: el
bucle exterior recorre los $n$ dígitos de $A$ y el interior los $m$
dígitos de $B$, con trabajo constante en cada iteración. Por tanto
$t_{\text{it}}(n) \in \Theta(nm)$, y si ambos números tienen el mismo
número de dígitos ($n = m$), tenemos $t_{\text{it}}(n) \in \Theta(n^2)$.
Este es el punto de partida que queremos mejorar aplicando Divide y
Vencerás.

## Un primer intento de Divide y Vencerás (que no funciona)

Supongamos, por simplicidad, que $A$ y $B$ tienen el mismo número de
dígitos $n$, potencia de $2$, y sea $m = n/2$. La idea más directa de
"dividir" el problema consiste en partir cada número en dos mitades: la
mitad baja (los $m$ dígitos menos significativos) y la mitad alta:

$$
A = A_0 + 10^m A_1, \qquad B = B_0 + 10^m B_1.
$$

Multiplicando directamente,

$$
A \cdot B = A_0 B_0 + 10^m (A_0 B_1 + A_1 B_0) + 10^{2m} (A_1 B_1).
$$

Esta expresión ya nos dice cómo combinar cuatro productos más pequeños
—$A_0B_0$, $A_0B_1$, $A_1B_0$ y $A_1B_1$, cada uno entre números de $m =
n/2$ dígitos— para obtener el producto de tamaño $n$. Vamos a
implementarlo:

```{code-cell}
void trim(vector<int>& A) { while (A.size() > 1 && A.back() == 0) A.pop_back(); }

// completa A con ceros a la izquierda (más significativos) hasta longitud n
vector<int> pad(vector<int> A, size_t n) { A.resize(n, 0); return A; }

vector<int> add(const vector<int>& A, const vector<int>& B) {
    size_t n = max(A.size(), B.size());
    vector<int> C(n + 1, 0);
    for (size_t i = 0; i < A.size(); i++) C[i] += A[i];
    for (size_t i = 0; i < B.size(); i++) C[i] += B[i];
    int carry = 0;
    for (size_t i = 0; i < C.size(); i++) {
        C[i] += carry;
        carry = C[i] / 10;
        C[i] %= 10;
    }
    trim(C);
    return C;
}

vector<int> shift10(const vector<int>& A, int k) {
    vector<int> C(k, 0);
    C.insert(C.end(), A.begin(), A.end());
    return C;
}

// Multiplicación DyV "ingenua": 4 multiplicaciones recursivas.
// Precondición: A.size() == B.size(), potencia de 2.
vector<int> mul_dyv(const vector<int>& A, const vector<int>& B) {
    int n = A.size();
    if (n == 1) {
        int prod = A[0] * B[0];
        return {prod % 10, prod / 10};
    }
    int mid = n / 2;
    vector<int> A0(A.begin(), A.begin() + mid);
    vector<int> A1(A.begin() + mid, A.end());
    vector<int> B0(B.begin(), B.begin() + mid);
    vector<int> B1(B.begin() + mid, B.end());

    auto z0 = mul_dyv(A0, B0);
    auto z1 = mul_dyv(A0, B1);
    auto z2 = mul_dyv(A1, B0);
    auto z3 = mul_dyv(A1, B1);

    auto midPart = add(z1, z2);
    auto result = add(z0, shift10(midPart, mid));
    result = add(result, shift10(z3, 2 * mid));
    return result;
}

int main_demo2() {
    vector<int> A = desdeString("987654321");
    vector<int> B = desdeString("123456789");
    // el esquema exige tamaños iguales y potencia de 2: rellenamos con ceros
    size_t n = 1;
    while (n < max(A.size(), B.size())) n *= 2;
    A = pad(A, n);
    B = pad(B, n);

    vector<int> C = mul_dyv(A, B);
    cout << "A * B (DyV ingenuo, 4 multiplicaciones) = "; imprimir(C);
    return 0;
}

main_demo2();
```

El resultado, como cabía esperar, coincide con el del algoritmo
iterativo: $121932631112635269$. Pero, ¿hemos ganado algo en tiempo?
Analicemos las tres fases:

- **Dividir:** construir $A_0, A_1, B_0, B_1$ cuesta $O(n)$ (son copias
  de subvectores).
- **Vencer:** resolvemos $4$ multiplicaciones recursivas de tamaño
  $n/2$: $z_0 = A_0B_0$, $z_1 = A_0B_1$, $z_2 = A_1B_0$, $z_3 = A_1B_1$.
- **Combinar:** $A \cdot B = z_0 + 10^{n/2}(z_1 + z_2) + 10^n z_3$; las
  sumas y los desplazamientos cuestan $O(n)$.

Esto nos da la recurrencia $t(n) = 4t(n/2) + O(n)$. Como $n^{\log_2 4} =
n^2$ y el término independiente $O(n)$ es de orden estrictamente menor
($c = 1 < \log_2 4 = 2$), el teorema maestro nos dice que $t(n) \in
\Theta(n^2)$. Es decir: **asintóticamente, este algoritmo DyV tiene
exactamente el mismo orden que el algoritmo iterativo clásico**. Hemos
introducido toda la maquinaria de la recursión, la división y la
combinación... para no ganar nada. Este es exactamente el tipo de
situación que anticipábamos en la introducción del tema: dividir "porque
sí" no basta, hace falta que la división reduzca de verdad el trabajo
total.

## La idea de Karatsuba

El problema del intento anterior es que usamos $4$ multiplicaciones
recursivas, y $4 = 2^2$ hace que el exponente del orden resultante sea
exactamente $2$, igual que el algoritmo directo. Para mejorar, hace
falta **reducir el número de subproblemas por debajo de $4$**. Esa es la
idea, tan simple como ingeniosa, que publicó Anatolii Karatsuba en 1962.

```{admonition} Idea principal de Karatsuba
:class: note
Reducir el número de multiplicaciones recursivas a $3$, de manera que el
orden resultante sea estrictamente inferior a $\Theta(n^2)$.
```

Partimos igual que antes, $A = A_0 + 10^m A_1$ y $B = B_0 + 10^m B_1$,
de modo que

$$
AB = A_1B_1 \cdot 10^{2m} + (A_1B_0 + A_0B_1)\cdot 10^m + A_0B_0.
$$

El término $A_1B_1$ y el término $A_0B_0$ los necesitamos calcular de
todos modos (son, respectivamente, el coeficiente de $10^{2m}$ y el
término independiente). La pregunta es si podemos obtener el término
cruzado $A_1B_0 + A_0B_1$ **sin calcular por separado** $A_1B_0$ y
$A_0B_1$, reutilizando en su lugar los productos $A_1B_1$ y $A_0B_0$ que
ya vamos a calcular. La respuesta es sí, y sale de un truco algebraico
de sumar y restar la misma cantidad:

```{dropdown} Derivación del truco de Karatsuba
$$
\begin{aligned}
A_1B_0 + A_0B_1
&= A_1B_0 + A_0B_1 + A_1B_1 - A_1B_1 + A_0B_0 - A_0B_0 \\
&= (A_1B_0 - A_1B_1 - A_0B_0 + A_0B_1) + A_1B_1 + A_0B_0 \\
&= (A_1 - A_0)(B_0 - B_1) + A_1B_1 + A_0B_0.
\end{aligned}
$$
La segunda igualdad es solo reagrupar términos; la tercera es factorizar
$A_1B_0 - A_1B_1 - A_0B_0 + A_0B_1$ como $(A_1-A_0)(B_0-B_1)$, lo cual se
comprueba expandiendo el producto de la derecha.
```

Si llamamos

$$
m_1 = A_1B_1, \qquad m_2 = (A_1 - A_0)(B_0 - B_1), \qquad m_3 = A_0B_0,
$$

la derivación anterior dice exactamente que $A_1B_0 + A_0B_1 = m_1 + m_2
+ m_3$, y por tanto

$$
AB = m_1 \cdot 10^{2m} + (m_1 + m_2 + m_3)\cdot 10^m + m_3.
$$

Hemos conseguido expresar el producto completo usando **solo tres
multiplicaciones recursivas** ($m_1$, $m_2$ y $m_3$), a costa de un par
de sumas/restas adicionales que son, como el resto de la fase de
combinar, de orden lineal. Ese es exactamente el tipo de intercambio que
buscábamos: menos subproblemas a cambio de una combinación algo más
elaborada.

## Implementación

Hay un detalle práctico que las fórmulas anteriores esconden: la
diferencia $A_1 - A_0$ (y, simétricamente, $B_0 - B_1$) puede ser
negativa, aunque $A_1$, $A_0$, $B_0$ y $B_1$ sean todos no negativos. El
código tiene que llevar la cuenta del signo de cada diferencia, para
poder decidir si $m_2$ hay que **sumarlo** o **restarlo** al combinar (el
signo de $m_2 = (A_1-A_0)(B_0-B_1)$ es el producto de los signos de las
dos diferencias). Una vez resuelto ese detalle, la implementación es
directa:

```{code-cell}
// resta A - B suponiendo A >= B como enteros; A y B tienen la misma longitud
vector<int> sub(const vector<int>& A, const vector<int>& B) {
    vector<int> C(A.size(), 0);
    int borrow = 0;
    for (size_t i = 0; i < A.size(); i++) {
        int x = A[i] - borrow - B[i];
        if (x < 0) { x += 10; borrow = 1; } else borrow = 0;
        C[i] = x;
    }
    return C;
}

// compara A y B (misma longitud) como enteros: +1 si A>B, -1 si A<B, 0 si iguales
int compare(const vector<int>& A, const vector<int>& B) {
    for (int i = (int)A.size() - 1; i >= 0; i--)
        if (A[i] != B[i]) return A[i] > B[i] ? 1 : -1;
    return 0;
}

// Karatsuba: 3 multiplicaciones recursivas.
// Precondición: A.size() == B.size(), potencia de 2.
vector<int> mul_karatsuba(const vector<int>& A, const vector<int>& B) {
    int n = A.size();
    if (n == 1) {
        int prod = A[0] * B[0];
        return {prod % 10, prod / 10};
    }
    int mid = n / 2;
    vector<int> A0(A.begin(), A.begin() + mid);
    vector<int> A1(A.begin() + mid, A.end());
    vector<int> B0(B.begin(), B.begin() + mid);
    vector<int> B1(B.begin() + mid, B.end());

    vector<int> m1 = mul_karatsuba(A1, B1);
    vector<int> m3 = mul_karatsuba(A0, B0);

    // (A1 - A0) y (B0 - B1) pueden ser negativos: llevamos el signo aparte
    int signoA = compare(A1, A0);               // signo de (A1 - A0)
    vector<int> diffA = (signoA >= 0) ? sub(A1, A0) : sub(A0, A1);
    int signoB = compare(B0, B1);                // signo de (B0 - B1)
    vector<int> diffB = (signoB >= 0) ? sub(B0, B1) : sub(B1, B0);

    vector<int> m2 = mul_karatsuba(diffA, diffB);
    bool m2Negativo = (signoA * signoB) < 0;     // signo de (A1-A0)(B0-B1)

    // A1B0 + A0B1 = m1 + m2 + m3, y esta suma siempre es >= 0
    vector<int> midSum = add(m1, m3);
    if (m2Negativo) {
        size_t L = max(midSum.size(), m2.size());
        midSum = sub(pad(midSum, L), pad(m2, L));
    } else {
        midSum = add(midSum, m2);
    }

    vector<int> result = m3;
    result = add(result, shift10(midSum, mid));
    result = add(result, shift10(m1, 2 * mid));
    return result;
}

int main_demo3() {
    vector<int> A = desdeString("987654321");
    vector<int> B = desdeString("123456789");
    size_t n = 1;
    while (n < max(A.size(), B.size())) n *= 2;
    A = pad(A, n);
    B = pad(B, n);

    vector<int> C = mul_karatsuba(A, B);
    cout << "A * B (Karatsuba) = "; imprimir(C);
    return 0;
}

main_demo3();
```

De nuevo obtenemos $121932631112635269$, igual que con los dos
algoritmos anteriores, pero esta vez con un análisis de tiempo distinto.

## Análisis de tiempo

Las tres fases de Karatsuba tienen exactamente la misma estructura de
coste que la versión ingenua, salvo que ahora resolvemos $3$
subproblemas en lugar de $4$:

- **Dividir:** $O(n)$ (copiar subvectores).
- **Vencer:** $3$ multiplicaciones recursivas de tamaño $n/2$: $m_1$,
  $m_2$, $m_3$.
- **Combinar:** $O(n)$ (un par de sumas, una resta y dos desplazamientos
  por potencias de $10$).

La recurrencia resultante es

$$
t(n) = 3\,t(n/2) + O(n).
$$

Aquí $a = 3$, $b = 2$, y el término no recursivo es $f(n) \in O(n) =
O(n^1)$. Como $\log_2 3 \approx 1{,}585 > 1$, estamos en el primer caso
del teorema maestro, y concluimos

$$
t(n) \in \Theta\!\left(n^{\log_2 3}\right) \approx \Theta(n^{1{,}59}).
$$

Este es un resultado notable: pasar de $4$ a $3$ multiplicaciones
recursivas —una reducción que parece modesta— hace bajar el exponente de
$2$ a $\log_2 3 \approx 1{,}585$. Para números con muchos miles de
dígitos, la diferencia entre $\Theta(n^2)$ y $\Theta(n^{1,59})$ es
enorme, y es la razón por la que Karatsuba (y sus descendientes, como los
algoritmos basados en la transformada rápida de Fourier) se usan en las
bibliotecas de aritmética de precisión arbitraria del mundo real.

## El caso base importa (aunque en teoría no debería)

En el análisis anterior, el caso base ($n = 1$: multiplicar dos dígitos
sueltos) es, por definición, $\Theta(1)$, y una constante no afecta al
orden de crecimiento asintótico. En ese sentido, *en teoría* el caso
base es irrelevante: da igual que la recursión baje hasta $n=1$ o que se
pare antes, el exponente $\log_2 3$ sigue siendo el mismo. Y sin
embargo, **en la práctica el caso base sí importa**, y bastante. La
razón es que el caso base determina la *constante* que multiplica al
término de mayor orden, y esa constante puede ser enorme.

Para verlo con algo más de precisión, supongamos un modelo simplificado
en el que el caso base cuesta $c_0$ y el caso recursivo cuesta $3t(n/2) +
cn$:

$$
t(n) = c_0 \ (\text{si } n=1), \qquad t(n) = 3t(n/2) + cn \ (\text{si } n>1).
$$

Resolviendo la recurrencia (sumando el trabajo de las hojas y el de los
nodos internos del árbol de recursión, como vimos en el tema 1) se
obtiene aproximadamente

$$
t(n) \approx (2c + c_0)\, n^{\log_2 3}.
$$

El problema es que $2c$ suele ser una constante *grande* en la práctica:
aunque cada una de las operaciones de la fase de combinar (sumar, restar,
copiar subvectores) es de orden $O(n)$, se realizan muchísimas veces —una
vez en cada uno de los $\Theta(n^{\log_2 3})$ nodos internos del árbol de
recursión— y cada una de ellas tiene un coste "por dígito" nada
despreciable comparado con la única multiplicación de un dígito por otro
que hace el algoritmo iterativo en su bucle interior. En otras palabras:
Karatsuba gana en *orden* pero parte con una desventaja de *constante*
frente al algoritmo iterativo $an^2$, y hace falta que $n$ sea
suficientemente grande para que $n^{\log_2 3}$ (con su constante grande)
termine por debajo de $n^2$ (con su constante pequeña). Vamos a comprobar
esto empíricamente en el capítulo siguiente.

### Un caso base híbrido

La solución práctica habitual —y la que usaremos nosotros— es no bajar
la recursión de Karatsuba hasta $n=1$, sino fijar un umbral $n_0$: para
$n \le n_0$ se resuelve el subproblema con el algoritmo **iterativo**
clásico (que no tiene ese sobrecoste de constante), y solo para $n > n_0$
se aplica la recurrencia de Karatsuba. Es decir:

$$
t(n) =
\begin{cases}
t_{\text{it}}(n) = dn^2, & \text{si } n \le n_0, \\[4pt]
3\,t(n/2) + cn, & \text{si } n > n_0.
\end{cases}
$$

Puede probarse que, con este esquema, $t(n) \approx \alpha\, n^{\log_2
3}$ con

$$
\alpha = d\, n_0^{\,2-\log_2 3} + \frac{2c}{n_0^{\,\log_2 3 - 1}}
\approx d\, n_0^{0{,}415} + \frac{2c}{n_0^{0{,}585}}.
$$

Esta expresión deja ver la tensión que hay al elegir $n_0$: si $n_0$
crece, el segundo sumando (que arrastra la constante grande $2c$) se
hace más pequeño —compensamos el sobrecoste de Karatsuba haciendo menos
niveles de recursión—, pero el primer sumando (que arrastra $d$, la
constante del algoritmo iterativo) crece. Existe, por tanto, un $n_0$
"óptimo" que minimiza $\alpha$, y no hay una fórmula cerrada sencilla
para encontrarlo: en la práctica se estima **empíricamente**, fijando un
$n$ grande y midiendo el tiempo de ejecución para varios valores de
$n_0$. Esto es exactamente lo que vamos a hacer en el capítulo
siguiente, donde mediremos tanto el punto de cruce entre Karatsuba (con
$n_0=1$) y el algoritmo iterativo, como el barrido sobre $n_0$ que
revela ese punto dulce.

```{admonition} Conclusiones sobre el caso base
:class: important
- El caso base **no** afecta al orden de crecimiento asintótico: es una
  constante, y las notaciones $\Theta$, $O$, $\Omega$ la absorben.
- El caso base **sí** suele tener un impacto real en la constante que
  multiplica al término de mayor orden, y esa constante determina a
  partir de qué $n$ un algoritmo asintóticamente mejor empieza realmente
  a ganar.
- Un enfoque muy habitual —que usaremos también en Strassen— es escoger
  un umbral $n_0$ de forma empírica e implementar, como caso base, una
  solución directa iterativa en lugar de bajar la recursión hasta el
  tamaño mínimo posible.
```

Con la teoría ya establecida —incluida la pregunta abierta de cuánto
importa el caso base—, el siguiente capítulo se dedica enteramente a
medirlo: implementaremos y compilaremos programas en C++ para el
algoritmo iterativo y para Karatsuba, y usaremos Python para orquestar
los experimentos y dibujar los resultados.
