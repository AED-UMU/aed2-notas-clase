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

El segundo problema del tema ya lo conocemos: en el
[tema 4](../tema4-programacion-dinamica/04-cambio-monedas.md) resolvimos
el cambio de monedas con programación dinámica, precisamente porque en
el caso general el enfoque voraz no garantiza la solución óptima. Aquí
retomamos el mismo problema desde el lado voraz, para entender con
precisión *cuándo* sí funciona, *cuándo* no, y por qué.

```{admonition} Descripción del problema
:class: note
Tenemos $n$ tipos de moneda, identificados por $O=\{1,\dots,n\}$, con
valores $V=\{v_1,\dots,v_n\}$. Nos dan una cantidad $C$ que hay que
devolver usando ese sistema monetario.

**Objetivo:** devolver la cantidad $C$ usando el menor número posible de
monedas. Una solución se representa como una tupla $S=(x_1,\dots,x_n)$
con $x_i\geq 0$, donde $x_i$ es la cantidad de monedas de valor $v_i$
que se usan.
```

Por ejemplo, en el sistema del euro tenemos

$$V=\{0{,}01,\ 0{,}02,\ 0{,}05,\ 0{,}1,\ 0{,}2,\ 0{,}5,\ 1,\ 2\},$$

y si queremos devolver $3{,}89$€, una solución con muy pocas monedas es

$$S=(0,2,1,1,1,1,1,1), \qquad \text{total de monedas}=8$$

(dos monedas de $2$ céntimos, una de $5$, una de $10$, una de $20$, una
de $50$, una de $1$€ y una de $2$€).

## El criterio voraz

Como en los problemas anteriores, construimos la solución mientras
queden unidades de $C$ por devolver: en cada paso escogemos una moneda y
la cantidad de esa moneda a usar, y actualizamos la cantidad restante a
devolver.

```{admonition} Decisión voraz
:class: tip
Seleccionar la moneda de mayor valor posible (que no supere lo que queda
por devolver) y usar la máxima cantidad posible de esa moneda.
```

Veamos cómo se ejecuta este criterio para devolver $5{,}89$€ con el
sistema del euro:

1. $2$ monedas de $2$€, quedan $C=5{,}89-4=1{,}89$.
2. $1$ moneda de $1$€, quedan $C=0{,}89$.
3. $1$ moneda de $0{,}5$€, quedan $C=0{,}39$.
4. $1$ moneda de $0{,}2$€, quedan $C=0{,}19$.
5. $1$ moneda de $0{,}1$€, quedan $C=0{,}09$.
6. $1$ moneda de $0{,}05$€, quedan $C=0{,}04$.
7. $2$ monedas de $0{,}02$€, quedan $C=0{,}00$.

Comprobamos que la traza es internamente consistente en el último paso:
tras el paso 6 quedan $0{,}04$€ por devolver, y como no cabe ninguna
moneda de $0{,}05$€ (sería más que lo que queda), se baja a la siguiente
denominación disponible, $0{,}02$€, de la que caben exactamente dos,
dejando el resto en $0$ exactamente. En total se usan
$2+1+1+1+1+1+2=9$ monedas.

## Implementación

Trabajar con céntimos como enteros evita los problemas de redondeo que
tendríamos operando directamente con los valores en euros como números
de coma flotante, así que el código usa el sistema
$V=\{1,2,5,10,20,50,100,200\}$ (en céntimos) y $C$ también en céntimos.

```{code-cell}
#include <iostream>
#include <vector>
using namespace std;

vector<int> cambioMonedas(const vector<int>& V, int C) {
    int n = V.size();
    vector<int> S(n, 0);

    for (int i = n - 1; i >= 0; --i) {
        S[i] = C / V[i];   // maxima cantidad de monedas de ese valor
        C = C % V[i];      // cantidad restante
    }

    return S;
}

void mostrar(const vector<int>& S) {
    cout << "(";
    for (size_t i = 0; i < S.size(); ++i) {
        cout << S[i];
        if (i < S.size() - 1) cout << ", ";
    }
    cout << ")";
}

int main_demo1() {
    // Valores en centimos: 1, 2, 5, 10, 20, 50, 100, 200
    vector<int> V = {1, 2, 5, 10, 20, 50, 100, 200};

    // 5,89 euros = 589 centimos
    int C = 589;
    vector<int> S = cambioMonedas(V, C);

    cout << "Solucion S = ";
    mostrar(S);
    int total = 0;
    for (int x : S) total += x;
    cout << endl << "Total de monedas = " << total << endl;

    return 0;
}

main_demo1();
```

La salida, $S=(0,2,1,1,1,1,1,2)$ con un total de $9$ monedas, coincide
exactamente con la traza manual de arriba (dos monedas de $2$€, una de
cada una de las demás denominaciones salvo dos de $2$ céntimos, y ninguna
de $1$ céntimo).

```{dropdown} Verificación adicional: el ejemplo de 3,89€ del enunciado
Ejecutando la misma función `cambioMonedas` con `C = 389` se obtiene
$S=(0,2,1,1,1,1,1,1)$, con un total de $8$ monedas, exactamente la
solución que anticipábamos al principio de la sección.
```

## ¿Cuándo funciona este criterio?

Comprobemos las tres condiciones del teorema del algoritmo voraz para
este problema. La reducción del tamaño del problema se cumple siempre,
sin ninguna condición adicional: tras decidir usar $x_i$ monedas de valor
$v_i$, lo que queda es exactamente el mismo problema —devolver una
cantidad usando el sistema monetario dado, minimizando monedas— pero con
una cantidad menor a devolver, $C-x_iv_i$. La subestructura óptima
también se cumple siempre: si una solución óptima usa $x_1$ monedas de la
denominación más alta $v_1$, el resto de la solución tiene que ser,
necesariamente, óptimo para devolver $C-x_1v_1$ con las denominaciones
restantes (el mismo argumento por contradicción que usamos en la mochila
fraccionaria y en el problema de la rana se aplica aquí sin cambios).

Lo que **no** se cumple siempre —y esta es la observación importante de
esta sección— es la propiedad de la decisión voraz. Que exista una
solución óptima que empiece por "usar tantas monedas de la denominación
más alta como sea posible" depende del **sistema monetario concreto**
$V$, no solo de la estructura del problema.

```{admonition} Sistema monetario canónico
:class: note
Un sistema monetario $V$ se dice **canónico** si, para todo $C$, el
algoritmo voraz descrito en esta sección devuelve efectivamente el menor
número posible de monedas.
```

El sistema del euro (y, de forma completamente análoga, el del dólar) es
canónico: puede demostrarse que el criterio voraz por denominación
descendente siempre alcanza el óptimo con esas denominaciones concretas.
Pero no todos los sistemas monetarios son canónicos. Consideremos, por
ejemplo, $V=\{1,3,4\}$ y $C=6$: el algoritmo voraz toma primero una
moneda de $4$ (la mayor que no supera $6$), dejando $C=2$; después no
puede usar ninguna moneda de $3$ (superaría lo que queda), así que toma
dos monedas de $1$. En total usa **tres** monedas ($4+1+1$). Pero
$6=3+3$ se puede devolver con solo **dos** monedas: el criterio voraz no
alcanza el óptimo en este sistema.

```{code-cell}
#include <iostream>
#include <vector>
using namespace std;

// reutilizamos la funcion cambioMonedas ya definida en la celda anterior
int main_demo2() {
    vector<int> V = {1, 3, 4};
    int C = 6;
    vector<int> S = cambioMonedas(V, C);

    cout << "Sistema {1,3,4}, C = 6 -> S = (";
    for (size_t i = 0; i < S.size(); ++i) { cout << S[i]; if (i + 1 < S.size()) cout << ", "; }
    cout << ")" << endl;

    int total = 0;
    for (int x : S) total += x;
    cout << "Monedas usadas por el algoritmo voraz: " << total
         << " (una de 4 y dos de 1)" << endl;
    cout << "Optimo real: 2 monedas (dos de 3)" << endl;

    return 0;
}

main_demo2();
```

La ejecución confirma exactamente lo anticipado: el algoritmo voraz usa
$3$ monedas frente al óptimo real de $2$. La moraleja es que, a
diferencia de la mochila fraccionaria o del problema de la rana —donde
demostramos que la propiedad de la decisión voraz se cumple *siempre*,
para cualquier instancia del problema—, aquí la propiedad depende de qué
denominaciones concretas forman el sistema monetario $V$. Para sistemas
canónicos como el del euro o el dólar, el algoritmo voraz es correcto y
extremadamente rápido; para sistemas no canónicos como $\{1,3,4\}$, hace
falta recurrir a la programación dinámica del
[tema 4](../tema4-programacion-dinamica/04-cambio-monedas.md), que sí
garantiza el óptimo independientemente de qué denominaciones tenga el
sistema monetario.
