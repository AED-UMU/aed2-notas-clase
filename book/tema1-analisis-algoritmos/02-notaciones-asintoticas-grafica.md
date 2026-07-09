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

# Notaciones asintóticas: gráfica

En el capítulo anterior afirmamos que $3n+7 \in O(n)$, y que un testigo
concreto de esa pertenencia es la pareja $d=4$, $n_0=7$: para todo
$n\geq 7$ se cumple $3n+7 \leq 4n$. La siguiente gráfica reproduce esa
comprobación visualmente, dibujando ambas funciones y sombreando la
región $n\geq n_0$ donde la desigualdad se mantiene.

```{code-cell}
import matplotlib.pyplot as plt
import numpy as np

d = 4
n0 = 7

n = np.linspace(0, 20, 400)
f = 3 * n + 7          # función t(n) = 3n + 7
g = d * n              # cota d * f(n) con f(n) = n

fig, ax = plt.subplots(figsize=(7, 4.5))

ax.plot(n, f, color="#4c72b0", linewidth=2.2, label=r"$t(n) = 3n+7$")
ax.plot(n, g, color="#c44e52", linewidth=2.2, label=rf"$d \cdot n = {d}n$")

ax.axvline(n0, color="gray", linestyle="--", linewidth=1)
ax.axvspan(n0, 20, color="#55a868", alpha=0.10, label=rf"región $n \geq n_0 = {n0}$")

ax.annotate(rf"$n_0={n0}$", xy=(n0, 0), xytext=(n0 + 0.3, 5),
            fontsize=10, color="gray")

ax.set_xlabel("$n$")
ax.set_ylabel("valor")
ax.set_title(r"$3n+7 \in O(n)$: testigo $d=4$, $n_0=7$")
ax.set_xlim(0, 20)
ax.set_ylim(0, max(g.max(), f.max()) * 1.05)
ax.legend(loc="upper left", frameon=False)
ax.spines["top"].set_visible(False)
ax.spines["right"].set_visible(False)

fig.tight_layout()
plt.show()
```

La gráfica muestra cómo, antes de $n_0=7$, la recta $3n+7$ está por
encima de $4n$ (la desigualdad todavía no se cumple), pero a partir de
$n_0=7$ —el punto donde ambas rectas se cruzan, ya que
$3\cdot7+7=28=4\cdot7$— la recta $4n$ pasa a estar siempre por encima de
$3n+7$ y se mantiene así para todo $n$ mayor. Esa es exactamente la
condición que exige la definición de $O(f)$: no hace falta que la cota se
cumpla desde $n=0$, solo que exista *algún* $n_0$ a partir del cual se
cumpla siempre.
