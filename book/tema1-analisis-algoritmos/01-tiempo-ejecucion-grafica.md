---
jupytext:
  text_representation:
    extension: .md
    format_name: myst
kernelspec:
  name: python3
  display_name: Python 3
  language: python
---

# Tiempo de ejecución: gráfica

En el capítulo anterior vimos que la búsqueda con centinela tiene caso
mejor $t_m(n) = a$ (una constante, independiente de $n$) y caso peor
$t_M(n) = a + bn$ (que crece linealmente con $n$). La siguiente gráfica
reproduce, con datos sintéticos meramente ilustrativos (no una medición
real), el esquema que aparece en las diapositivas: una recta horizontal
para el caso mejor y una recta creciente para el caso peor, de forma que
cualquier ejecución concreta del algoritmo, para un $n$ dado, debe caer
en algún punto entre ambas.

```{code-cell}
import matplotlib.pyplot as plt
import numpy as np

# Constantes ilustrativas (no medidas, solo para dar forma al esquema)
a = 3.0
b = 0.6

n = np.linspace(0, 40, 400)
t_mejor = np.full_like(n, a)
t_peor = a + b * n

fig, ax = plt.subplots(figsize=(7, 4.5))

ax.plot(n, t_peor, color="#c44e52", linewidth=2.2, label=r"caso peor $t_M(n) = a + bn$")
ax.plot(n, t_mejor, color="#4c72b0", linewidth=2.2, label=r"caso mejor $t_m(n) = a$")

ax.fill_between(n, t_mejor, t_peor, color="#8172b2", alpha=0.12,
                 label="tiempo real para cada $n$")

ax.set_xlabel("tamaño de entrada $n$")
ax.set_ylabel("tiempo $t$")
ax.set_title("Búsqueda con centinela: caso mejor vs. caso peor")
ax.set_xlim(0, 40)
ax.set_ylim(0, a + b * 40 * 1.05)
ax.legend(loc="upper left", frameon=False)
ax.spines["top"].set_visible(False)
ax.spines["right"].set_visible(False)

fig.tight_layout()
plt.show()
```

Como muestra la gráfica, el caso mejor es plano: por muy grande que sea
el array, si el elemento buscado está en la primera posición el tiempo no
cambia. El caso peor, en cambio, crece de forma proporcional a $n$, y
cualquier ejecución con una entrada intermedia (ni la mejor ni la peor
posible) produce un tiempo real que queda en la región sombreada entre
ambas rectas — la misma región donde, como vimos, también se sitúa el
tiempo promedio $t_p(n)$.
