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

# Asignación de trabajos

Cerramos el tema con un segundo problema de optimización, que sirve
además para ilustrar el tercer tipo de árbol de la clasificación que
vimos al principio: el árbol **permutacional**.

```{admonition} Descripción del problema
:class: note
Tenemos $n$ personas y $n$ trabajos. Cada persona $i$ realiza el trabajo
$j$ con un rendimiento (beneficio) $B[i][j]$, conocido para cualquier
pareja $(i,j)$. El objetivo es asignar exactamente un trabajo a cada
persona —y cada trabajo a exactamente una persona— maximizando el
rendimiento total.
```

Como ejemplo de trabajo, consideremos la siguiente tabla de rendimientos,
con tres personas $P_0, P_1, P_2$ y tres trabajos $T_0, T_1, T_2$:

| | T0 | T1 | T2 |
|---|---|---|---|
| **P0** | 4 | 9 | 1 |
| **P1** | 7 | 2 | 3 |
| **P2** | 6 | 3 | 5 |

Una asignación posible es $(P_0,T_0), (P_1,T_2), (P_2,T_1)$, con
rendimiento total $4+3+3=10$: es una asignación válida (cada persona
tiene un trabajo distinto y cada trabajo está asignado a una única
persona), pero no es la mejor posible. La asignación óptima es
$(P_0,T_1), (P_1,T_0), (P_2,T_2)$, con rendimiento total
$9+7+5=21$: ninguna otra asignación consigue un rendimiento mayor.

## Aplicando la metodología

**Representación de la solución.** Representamos la solución con
$s=(x_0,\dots,x_{n-1})$, donde $x_i \in \{0,\dots,n-1\}$ indica el
trabajo asignado a la persona $i$, con la restricción de que
$x_i\neq x_j$ para todo $i\neq j$ (dos personas distintas no pueden
recibir el mismo trabajo). Esta restricción de "sin repetidos" es
justamente la que define un **árbol permutacional**, como vimos en el
primer capítulo del tema. Se inicializa, como siempre, a
$s_0=(-1,\dots,-1)$.

**Tipo de problema.** De nuevo, un problema de optimización
(maximización): reutilizamos el mismo esquema de backtracking de
optimización que usamos para la mochila 0/1 en el capítulo anterior —de
hecho, es literalmente la misma función `backtracking_optimizacion_maximizar`
del primer capítulo, sin ningún cambio—.

**Funciones genéricas.** En palabras, antes de escribir código:

- `generar(nivel, s)`: genera el siguiente hermano,
  $\sim{+}{+}s[\text{nivel}]$ (prueba el siguiente trabajo candidato para
  la persona `nivel`).
- `solución(nivel, s)`: ¿hemos asignado ya trabajo a todas las personas
  (estamos en el último nivel)? y ¿se cumple la restricción del árbol
  permutacional (no hay trabajos repetidos)?
- `criterio(nivel, s)`: ¿se van cumpliendo, hasta ahora, las
  restricciones del árbol permutacional?
- `masHermanos(nivel, s)`: ¿hemos probado ya todas las asignaciones
  posibles ($0,\dots,n-1$) para la persona actual?
- `retroceder(nivel, s)`: pasamos a la persona anterior, deshaciendo su
  asignación.

## Instanciación (versión directa)

La diferencia principal respecto a la mochila 0/1 es que aquí la
restricción no es aritmética (una capacidad que no se puede superar),
sino combinatoria (no repetir valores ya usados), así que la forma más
directa de comprobarla es recorrer las posiciones anteriores en busca de
duplicados:

- `generar`: `s[nivel] += 1`, actualizando `beneficio_actual` con
  `B[nivel][s[nivel]]` (y deshaciendo la contribución del valor anterior
  de `s[nivel]`, si no era el primero que se prueba).
- `solución`: si `nivel < n-1`, no es solución todavía; si no, recorrer
  `i=0,\dots,\text{nivel}-1` comprobando que ningún `s[i]` coincide con
  `s[nivel]`.
- `criterio`: recorrer `i=0,\dots,\text{nivel}-1` comprobando que ningún
  `s[i]` coincide con `s[nivel]`, y que `nivel < n-1`.
- `masHermanos`: `s[nivel] < n-1`.
- `retroceder`: deshacer `beneficio_actual`, poner `s[nivel] = -1` y
  decrementar `nivel`.

Combinando todo, y añadiendo el `main` con nuestro ejemplo de trabajo,
obtenemos un programa completo:

```{code-cell}
#include <iostream>
#include <vector>
#include <optional>
#include <limits>
using namespace std;

using Solucion = optional<vector<int>>;
struct ResultadoBT { double voa; Solucion soa; };

ResultadoBT backtracking_asignacion_simple(const vector<vector<int>>& B) {
    int n = B.size();
    int nivel = 0;
    vector<int> s(n, -1);
    int beneficio_actual = 0;
    double voa = -numeric_limits<double>::infinity();
    Solucion soa = nullopt;

    while (nivel != -1) {
        // 1) GENERAR
        s[nivel] += 1;
        if (s[nivel] == 0) {
            beneficio_actual += B[nivel][s[nivel]];
        } else {
            beneficio_actual += B[nivel][s[nivel]];
            beneficio_actual -= B[nivel][s[nivel] - 1];
        }

        // restriccion del arbol permutacional: sin valores repetidos
        bool valido = true;
        for (int i = 0; i < nivel; ++i) {
            if (s[i] == s[nivel]) { valido = false; break; }
        }

        // 2) ES SOLUCION?
        if (valido && nivel == n - 1) {
            if (beneficio_actual > voa) { soa = s; voa = beneficio_actual; }
        }
        // 3) CUMPLE CRITERIO?
        if (valido && nivel < n - 1) {
            ++nivel;
        } else {
            // 4) RETROCEDER hasta que haya HERMANOS
            while (nivel >= 0 && s[nivel] >= n - 1) {
                beneficio_actual -= B[nivel][s[nivel]];
                s[nivel] = -1;
                --nivel;
            }
        }
    }
    return {voa, soa};
}

void mostrarAsignacion(const ResultadoBT& r) {
    cout << "beneficio optimo = " << r.voa << ", asignacion = ";
    if (r.soa) {
        for (size_t i = 0; i < r.soa->size(); ++i)
            cout << "(P" << i << ",T" << (*r.soa)[i] << ") ";
    }
    cout << endl;
}

int main_demo1() {
    vector<vector<int>> B = {
        {4, 9, 1},
        {7, 2, 3},
        {6, 3, 5}
    };

    ResultadoBT r = backtracking_asignacion_simple(B);
    mostrarAsignacion(r);
    return 0;
}

main_demo1();
```

El algoritmo encuentra, como esperábamos, la asignación
$(P_0,T_1),(P_1,T_0),(P_2,T_2)$ con beneficio $21$.

```{figure} figures/permu2.png
:width: 60%
:alt: Árbol permutacional para el ejemplo de asignación de trabajos
El árbol permutacional recorrido por backtracking para el ejemplo de las
tres personas y los tres trabajos: cada nivel decide el trabajo de una
persona, y las ramas que repiten un trabajo ya asignado se cortan en
cuanto se detectan.
```

## Optimización: evitar el recorrido con un array de asignadas

Igual que ocurría con la suma del subconjunto, tanto `solución` como
`criterio` recorren, en cada nodo, un tramo de la tupla de tamaño
proporcional a `nivel` para comprobar que no haya trabajos repetidos.
Podemos evitar ese recorrido llevando un array auxiliar `asignadas`, de
tamaño $n$, donde `asignadas[j]` cuenta cuántas veces el trabajo $j$ está
actualmente asignado a alguna de las personas ya decididas (en un
recorrido válido, este contador vale siempre $0$ o $1$). Con esta
información, comprobar si la asignación actual respeta la restricción se
reduce a mirar `asignadas[s[nivel]]`, sin ningún bucle:

```{code-cell}
// using Solucion y ResultadoBT ya quedaron definidos en la celda
// anterior y siguen vivos en la sesion: no hace falta repetirlos.

ResultadoBT backtracking_asignacion_optimizado(const vector<vector<int>>& B) {
    int n = B.size();
    int nivel = 0;
    vector<int> s(n, -1);
    int beneficio_actual = 0;
    vector<int> asignadas(n, 0);
    double voa = -numeric_limits<double>::infinity();
    Solucion soa = nullopt;

    while (nivel != -1) {
        // 1) GENERAR
        s[nivel] += 1;
        if (s[nivel] == 0) {
            beneficio_actual += B[nivel][s[nivel]];
        } else {
            asignadas[s[nivel] - 1] -= 1;
            beneficio_actual += B[nivel][s[nivel]];
            beneficio_actual -= B[nivel][s[nivel] - 1];
        }
        asignadas[s[nivel]] += 1;

        // 2) ES SOLUCION? (optimizado)
        if (asignadas[s[nivel]] == 1 && nivel == n - 1) {
            if (beneficio_actual > voa) { soa = s; voa = beneficio_actual; }
        }
        // 3) CUMPLE CRITERIO? (optimizado)
        if (asignadas[s[nivel]] == 1 && nivel < n - 1) {
            ++nivel;
        } else {
            // 4) RETROCEDER hasta que haya HERMANOS
            while (nivel >= 0 && s[nivel] >= n - 1) {
                asignadas[s[nivel]] -= 1;
                beneficio_actual -= B[nivel][s[nivel]];
                s[nivel] = -1;
                --nivel;
            }
        }
    }
    return {voa, soa};
}

// mostrarAsignacion ya quedo definida en la celda anterior y sigue
// viva en la sesion: la reutilizamos tal cual.

int main_demo2() {
    vector<vector<int>> B = {
        {4, 9, 1},
        {7, 2, 3},
        {6, 3, 5}
    };

    ResultadoBT r = backtracking_asignacion_optimizado(B);
    mostrarAsignacion(r);

    // comprobacion frente a los dos ejemplos del enunciado
    cout << "Ejemplo 1, (P0,T0),(P1,T2),(P2,T1): beneficio = "
         << (B[0][0] + B[1][2] + B[2][1]) << endl;
    cout << "Ejemplo 2, (P0,T1),(P1,T0),(P2,T2): beneficio = "
         << (B[0][1] + B[1][0] + B[2][2]) << endl;

    return 0;
}

main_demo2();
```

El resultado —beneficio $21$, con la misma asignación óptima de antes—
coincide con la versión sin optimizar, y de paso confirmamos los dos
valores del enunciado: la asignación "ejemplo 1" vale $10$ y la
asignación "ejemplo 2" (que es la óptima) vale $21$.

Nótese que la clave de `generar` en esta versión optimizada está en
mantener `asignadas` sincronizado con `s`: cada vez que `s[nivel]` cambia
de valor, hay que decrementar el contador del valor anterior (si lo
había) e incrementar el del valor nuevo, exactamente en ese orden.
`retroceder`, de manera simétrica, decrementa el contador del valor que
se abandona antes de volver a marcar `s[nivel]` como no decidido.

## Cotas para podar más

Al igual que con la mochila 0/1, siempre es posible intentar mejorar
`criterio` con una cota superior fiable `bact + bmaxresto` que permita
descartar ramas antes de explorarlas, en lugar de limitarnos a comprobar
la validez de la restricción permutacional. Aquí no existe, que se
sepa, un algoritmo eficiente que resuelva de forma exacta el subproblema
de asignación restante (a diferencia de la mochila fraccionaria, que nos
daba una cota barata y muy ajustada para la mochila 0/1), así que hay que
conformarse con estimaciones más simples. Algunas ideas razonables para
`bmaxresto`, de más gruesa a más ajustada:

- **Niveles restantes × máximo de toda la tabla.** La cota más simple y
  más rápida: si quedan $n-\text{nivel}-1$ personas por asignar, y el
  valor más alto que aparece en toda la tabla $B$ es $b_{\max}$, ninguna
  asignación de esas personas puede superar $(n-\text{nivel}-1)\cdot
  b_{\max}$. Es una cota muy poco ajustada (ignora tanto qué filas
  quedan como qué columnas ya se han usado), pero cuesta $O(1)$ si
  $b_{\max}$ se precalcula una vez.
- **Niveles restantes × máximo de la subtabla restante.** Una mejora
  barata de la anterior: en lugar del máximo de toda la tabla, tomar el
  máximo restringido a las filas de las personas que todavía quedan por
  asignar. Sigue ignorando qué columnas están ya ocupadas, pero al menos
  no cuenta el rendimiento de filas que ya han sido decididas.
- **Asignación voraz relajada.** Para cada persona que queda por asignar,
  tomar el mayor beneficio disponible en su fila entre los trabajos
  *todavía libres*, pero sin marcarlo como ocupado al pasar a la
  siguiente persona (es decir, permitiendo que dos personas distintas
  "reclamen" sobre el papel el mismo trabajo libre). Es una relajación
  del problema real —donde, recordemos, cada trabajo solo puede
  asignarse a una persona— y por eso mismo es una cota superior fiable
  más ajustada que las dos anteriores: se acerca más a lo que realmente
  se podría conseguir, a costa de un cálculo algo más caro (proporcional
  a las personas y trabajos restantes en cada nodo).

Cualquiera de estas cotas se integraría en `criterio` exactamente igual
que hicimos con `bmaxresto` en la mochila 0/1: comparando `voa` con
`beneficio_actual + bmaxresto(nivel, ...)` antes de decidir si merece la
pena seguir bajando por esa rama. A diferencia de la mochila, aquí no
hay ninguna garantía de que el árbol completo (de tamaño $\Theta(n!)$)
se pueda evitar en el peor caso —no se conoce ningún algoritmo
polinómico para la asignación óptima en general—, pero, exactamente como
vimos en el capítulo anterior, una buena cota puede seguir marcando una
diferencia sustancial en el número de nodos que realmente hace falta
visitar en la práctica.
