# Algoritmos y Estructuras de Datos II — Apuntes de clase

Estos apuntes desarrollan, en forma de texto, el contenido de las clases de
**Algoritmos y Estructuras de Datos II**. Están construidos a partir de las
diapositivas del curso (disponibles como fuente LaTeX en
[`tex-slides/`](https://github.com/AED-UMU/aed2-notas-clase/tree/main/tex-slides)),
pero **no son un simple volcado de las diapositivas**: cada idea se explica
con más detalle, se motiva antes de formalizarla y se acompaña de
demostraciones completas y de código ejecutable.

## Cómo están organizados

El curso se divide en cinco temas:

1. **Análisis de algoritmos** — cómo medir el tiempo de ejecución de un
   algoritmo, notaciones asintóticas ($O$, $\Omega$, $\Theta$) y cómo
   resolver las ecuaciones de recurrencia que aparecen en algoritmos
   recursivos.
2. **Divide y vencerás** — el paradigma de dividir un problema en
   subproblemas más pequeños, con Karatsuba, Strassen, los algoritmos de
   ordenación clásicos y el problema del subarray de suma máxima.
3. **Backtracking** — búsqueda exhaustiva sistemática del espacio de
   soluciones, con el problema de la suma del subconjunto, la mochila 0/1
   y la asignación de trabajos.
4. **Programación dinámica** — memoización y resolución ascendente de
   subproblemas solapados, con la mochila 0/1, el recorrido por Manhattan,
   caminos mínimos en un DAG y el cambio de monedas.
5. **Algoritmos voraces** — decisiones localmente óptimas y cuándo (y por
   qué) garantizan una solución globalmente óptima, con la mochila
   fraccionaria, la planificación de tareas y heurísticas de aproximación.

## Cómo usar el código de estas notas

Las celdas de código de este libro **se ejecutan de verdad** al construir
el sitio:

- Las celdas de **C++** (marcadas con el kernel `C++20`) implementan los
  algoritmos del curso y muestran su salida real sobre un ejemplo concreto.
- Las celdas de **Python** (marcadas con el kernel `Python 3`) se usan
  únicamente para generar gráficas y para medir tiempos de ejecución
  reales (compilando y ejecutando los mismos programas en C++ desde
  Python con `subprocess`).

Si quieres modificar estas notas, ejecutarlas localmente o entender cómo
se despliegan automáticamente a GitHub Pages, consulta el
[`README.md`](https://github.com/AED-UMU/aed2-notas-clase#readme) del
repositorio.
