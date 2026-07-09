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

# Planificación de tareas

El tercer y último algoritmo voraz clásico del tema resuelve un problema
de planificación con un único procesador.

```{admonition} Descripción del problema
:class: note
Tenemos un procesador y $n$ tareas disponibles, cada una de las cuales
requiere exactamente una unidad de tiempo para ejecutarse. La tarea $i$
tiene un beneficio $b_i$ y un plazo máximo $d_i$: si se ejecuta en algún
instante de tiempo menor o igual que $d_i$, se obtiene el beneficio
$b_i$; si no, no se obtiene nada.

**Objetivo:** dar una secuencia de ejecución de tareas (asignando como
mucho una tarea a cada instante de tiempo) que maximice el beneficio
total obtenido.
```

Por ejemplo, con $n=6$ tareas y

$$b=(20,15,10,7,5,3), \qquad d=(3,1,1,3,1,3),$$

comparemos dos posibles horarios. El horario $S_1$ ejecuta las tareas en
el orden $2,4,1,3,5,6$ a lo largo de los instantes $1$ a $6$; solo las
tres primeras llegan a tiempo de su plazo (la tarea $2$ en el instante
$1\leq d_2=1$, la tarea $4$ en el instante $2\leq d_4=3$, la tarea $1$ en
el instante $3\leq d_1=3$), así que

$$B(S_1) = 15+7+20 = 42.$$

El horario "ingenuo" $S_2$, que simplemente ejecuta las tareas en su
orden original $1,2,3,4,5,6$, solo consigue ejecutar la tarea $1$ dentro
de su plazo (en el instante $1\leq d_1=3$); todas las demás llegan tarde:

$$B(S_2) = 20.$$

La diferencia es notable, y sugiere que el orden en que decidimos las
tareas —y, sobre todo, en qué instante las colocamos— importa mucho.

## Por qué fallan los criterios ingenuos

Antes de dar con el criterio correcto, merece la pena entender por qué
dos criterios aparentemente razonables no funcionan. Escoger siempre la
tarea de mayor beneficio y colocarla lo antes posible puede bloquear,
por sí sola, a varias tareas compatibles entre sí: si esa tarea de alto
beneficio ocupa un instante temprano que varias tareas de plazo ajustado
necesitaban, acaba impidiendo que se ejecuten todas ellas a cambio de
una sola. Y escoger siempre la tarea de plazo más próximo tampoco basta,
porque no tiene en cuenta el beneficio: puede terminar dando prioridad a
tareas muy poco rentables solo por tener un plazo ajustado, dejando fuera
a tareas mucho más rentables con un plazo ligeramente más laxo. El
criterio correcto tiene que combinar ambas cosas: mirar el beneficio para
decidir el **orden** en que se consideran las tareas, y mirar el plazo
para decidir **dónde** colocarlas.

```{admonition} Decisión voraz
:class: tip
Ordenar las tareas de mayor a menor beneficio. Recorrerlas en ese orden,
y colocar cada una en el instante libre más tardío posible que no supere
su plazo. Si no existe ningún instante libre válido, se descarta la
tarea (no se ejecuta).
```

La idea de colocar cada tarea en el instante *más tardío* posible (y no
en el más temprano) es la clave: al dejar libres los instantes más
tempranos, reservamos el mayor margen de maniobra posible para las
tareas que todavía quedan por considerar —que, como venimos en orden de
beneficio decreciente, son las menos rentables, pero podrían tener
plazos muy ajustados—.

## Implementación

```{code-cell}
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;

struct Tarea {
    int beneficio;
    int plazo;
    int id; // para identificar la tarea original
};
bool comparar(const Tarea& a, const Tarea& b) {
    return a.beneficio > b.beneficio;
}
pair<int, vector<int>> planificacionTareas(vector<Tarea> tareas) {
    // ordenamos de mayor a menor beneficio
    sort(tareas.begin(), tareas.end(), comparar);
    // buscamos el plazo maximo
    int maxPlazo = 0;
    for (const auto& t : tareas) {
        maxPlazo = max(maxPlazo, t.plazo);
    }
    // S[i] = id de la tarea ejecutada en el instante i, o -1 si esta libre
    vector<int> S(maxPlazo + 1, -1); // usamos posiciones 1..maxPlazo
    int beneficioTotal = 0;
    for (const auto& t : tareas) {
        // buscamos el ultimo hueco libre antes o en su plazo
        for (int j = t.plazo; j >= 1; j--) {
            if (S[j] == -1) {
                S[j] = t.id;
                beneficioTotal += t.beneficio;
                break;
            }
        }
    }
    return {beneficioTotal, S};
}

int main() {
    vector<Tarea> tareas = {
        {20, 3, 1}, {15, 1, 2}, {10, 1, 3}, {7, 3, 4}, {5, 1, 5}, {3, 3, 6}
    };
    auto [beneficio, S] = planificacionTareas(tareas);

    cout << "Horario (instante 1.." << S.size() - 1 << "): ";
    for (size_t j = 1; j < S.size(); j++) cout << S[j] << " ";
    cout << endl;
    cout << "Beneficio total = " << beneficio << endl;
    return 0;
}
```

La ejecución da beneficio $42$, coincidiendo con $S_1$. Sigamos la traza
completa a mano para ver exactamente cómo se llega a ese resultado. Las
tareas, ya ordenadas por beneficio descendente, se consideran en el
orden $1,2,3,4,5,6$ (que en este ejemplo concreto coincide con el orden
original, precisamente porque los beneficios ya venían ordenados de
mayor a menor):

- **Tarea 1** ($b=20$, $d=3$): el hueco más tardío libre con instante
  $\leq3$ es el $3$. Se coloca ahí. Huecos: $[\_,\_,1]$.
- **Tarea 2** ($b=15$, $d=1$): el único hueco con instante $\leq1$ es el
  $1$, y está libre. Se coloca ahí. Huecos: $[2,\_,1]$.
- **Tarea 3** ($b=10$, $d=1$): el único hueco con instante $\leq1$ es el
  $1$, pero ya está ocupado por la tarea $2$. No hay ningún hueco libre
  válido, así que la tarea $3$ se **descarta**.
- **Tarea 4** ($b=7$, $d=3$): de los huecos con instante $\leq3$, el más
  tardío libre es el $2$ (el $3$ ya está ocupado). Se coloca ahí. Huecos:
  $[2,4,1]$.
- **Tarea 5** ($b=5$, $d=1$): el único hueco con instante $\leq1$ es el
  $1$, ocupado. Se **descarta**.
- **Tarea 6** ($b=3$, $d=3$): los tres huecos ($1$, $2$ y $3$) ya están
  todos ocupados. Se **descarta**.

El horario final es $[2,4,1]$ (tarea $2$ en el instante $1$, tarea $4$ en
el instante $2$, tarea $1$ en el instante $3$), con beneficio total
$15+7+20=42$ — exactamente lo que devuelve el programa, y exactamente
$S_1$. Las tareas descartadas ($3$, $5$ y $6$) simplemente no se llegan a
ejecutar; si quisiéramos completar el horario con ellas de todos modos
(por ejemplo, para no dejar el procesador ocioso), se podrían colocar en
cualquier orden después del instante $3$, ya que a esas alturas ninguna
puede aportar ya beneficio.
