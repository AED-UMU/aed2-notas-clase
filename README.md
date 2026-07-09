# Algoritmos y Estructuras de Datos II — Apuntes de clase

Apuntes de clase de **Algoritmos y Estructuras de Datos II**, publicados como
un [Jupyter Book](https://jupyterbook.org/) en GitHub Pages. El libro
desarrolla en forma de texto (no de diapositivas) los cinco temas de la
asignatura, con demostraciones completas y celdas de código **ejecutables de
verdad**:

- Celdas de **C++** (kernel `C++20`, vía [xeus-cpp](https://github.com/compiler-research/xeus-cpp)):
  implementaciones reales de los algoritmos, compiladas y ejecutadas sobre un
  ejemplo concreto en cada build.
- Celdas de **Python** (kernel `Python 3`): solo para generar gráficas y
  medir tiempos reales (compilando y cronometrando los mismos programas en
  C++ desde Python).

El material fuente original (diapositivas Beamer/LaTeX) vive en
[`tex-slides/`](tex-slides/) y no se modifica — el libro en [`book/`](book/)
es una reelaboración en prosa de ese contenido.

## Estructura del repositorio

```
aed2-notas-clase/
├── tex-slides/              # diapositivas originales (fuente, no tocar)
├── book/                    # el Jupyter Book
│   ├── _config.yml          # configuración de Jupyter Book / Sphinx
│   ├── _toc.yml              # índice del libro (qué archivo va en qué sitio)
│   ├── intro.md              # portada
│   └── temaN-.../             # un directorio por tema
│       ├── index.md          # introducción del tema (prosa, sin código)
│       ├── 0X-*.md            # capítulos (notebooks MyST Markdown)
│       └── figures/           # imágenes usadas por ese tema
├── pyproject.toml            # dependencias Python, gestionadas con uv
├── uv.lock
├── environment-cpp.yml       # entorno conda/micromamba con el kernel C++ (xeus-cpp)
└── .github/workflows/deploy.yml   # build + deploy automático a GitHub Pages
```

## Por qué dos gestores de paquetes (`uv` + conda/micromamba)

El libro se construye con [`uv`](https://docs.astral.sh/uv/), que gestiona
`jupyter-book`, `matplotlib`, `ipykernel`, etc. (todo lo que es pip-instalable).
Pero el kernel de C++ (`xeus-cpp`) **no se puede instalar con pip/uv** — es un
paquete compilado que solo se distribuye por conda-forge. Por eso hace falta
un segundo entorno, gestionado con conda/micromamba, *solo* para ese kernel.
Ambos entornos coexisten: `uv` nunca necesita saber que existe el entorno
conda, solo necesita encontrar el kernel a través de la variable de entorno
`JUPYTER_PATH` (ver más abajo). Esto es exactamente lo que hace también el
workflow de despliegue en GitHub Actions.

## Primer uso (local)

### 1. Instalar `uv`

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

(o `pip install uv`, o `brew install uv` — ver la
[documentación de uv](https://docs.astral.sh/uv/getting-started/installation/)).

### 2. Instalar el entorno C++ con conda o micromamba

Si no tienes conda/mamba/micromamba, la forma más ligera de instalarlo es
[micromamba](https://mamba.readthedocs.io/en/latest/installation/micromamba-installation.html).
Si ya tienes Anaconda/Miniconda, puedes usar `conda` directamente. Desde la
raíz del repo:

```bash
# con micromamba
micromamba env create -f environment-cpp.yml

# o con conda
conda env create -f environment-cpp.yml
```

Esto crea un entorno llamado `aed2-cpp` con el kernel de C++ `xeus-cpp`
(registra varios kernels, p. ej. `xcpp17`, `xcpp20`, `xcpp23` — el libro usa
`xcpp20`).

### 3. Instalar las dependencias Python del libro

```bash
uv sync
```

Esto crea un `.venv/` local con `jupyter-book`, `myst-nb`, `jupytext`,
`ipykernel`, `matplotlib`, `numpy`. También registra el kernel `python3` que
usan las páginas de gráficas:

```bash
uv run python -m ipykernel install --user --name python3 --display-name "Python 3"
```

(Solo hace falta ejecutar esto una vez.)

### 4. Comprobar que ambos kernels son visibles

El paso clave para que `jupyter-book` (gestionado por `uv`) encuentre el
kernel de C++ (instalado en el entorno conda) es apuntar `JUPYTER_PATH` al
directorio `share/jupyter` de ese entorno conda:

```bash
export JUPYTER_PATH="$(conda info --base)/envs/aed2-cpp/share/jupyter"
# o, con micromamba: export JUPYTER_PATH="$MAMBA_ROOT_PREFIX/envs/aed2-cpp/share/jupyter"

uv run jupyter kernelspec list
```

Deberías ver algo como:

```
Available kernels:
  xc11          .../envs/aed2-cpp/share/jupyter/kernels/xc11
  xcpp17        .../envs/aed2-cpp/share/jupyter/kernels/xcpp17
  xcpp20        .../envs/aed2-cpp/share/jupyter/kernels/xcpp20
  ...
  python3       .../aed2-notas-clase/.venv/share/jupyter/kernels/python3
```

Si `xcpp20` no aparece, revisa que `JUPYTER_PATH` apunte al entorno correcto
y que el entorno se haya creado sin errores.

**Consejo:** añade la línea `export JUPYTER_PATH=...` a tu `.bashrc`/`.zshrc`
(con la ruta absoluta ya resuelta) para no tener que repetirla cada vez que
abras una terminal nueva.

## Construir y previsualizar el libro localmente

Con `JUPYTER_PATH` ya configurado:

```bash
uv run jupyter-book build book/
```

Esto ejecuta **todas** las celdas de código del libro (todas las de C++ se
compilan y ejecutan de verdad con `xcpp20`; todas las de Python se ejecutan
con `python3`) y genera el sitio estático en `book/_build/html/`. Ábrelo con:

```bash
xdg-open book/_build/html/index.html   # Linux
open book/_build/html/index.html       # macOS
```

Si quieres forzar una reconstrucción completa desde cero (por ejemplo si algo
se quedó en un estado raro):

```bash
uv run jupyter-book clean book/
uv run jupyter-book build book/
```

Un build completo tarda alrededor de 1 minuto en un portátil normal — la
mayor parte del tiempo es compilar C++ y correr los benchmarks del tema 1 y
el tema 2 (que compilan y cronometran varios tamaños de entrada, así que
tardan unos segundos cada uno).

## Cómo modificar el contenido

### Editar un capítulo existente

Cada capítulo es un archivo `.md` en formato
[MyST Markdown Notebook](https://jupyterbook.org/en/stable/file-types/myst-notebooks.html):
Markdown normal, con bloques de código especiales que sí se ejecutan. Empieza
con una cabecera YAML que indica qué kernel usa:

````markdown
---
jupytext:
  text_representation:
    extension: .md
    format_name: myst
kernelspec:
  name: xcpp20          # o "python3" para páginas de gráficas
  display_name: C++20
  language: cpp
---

# Título del capítulo

Texto normal en Markdown, con matemáticas: $t(n) = 2t(n/2) + \Theta(n)$.

```{code-cell}
#include <iostream>
using namespace std;

int main_demo1() {
    cout << "esto se ejecuta de verdad" << endl;
    return 0;
}

main_demo1();
```
````

Simplemente edita el `.md` con cualquier editor de texto y vuelve a construir
el libro para ver el resultado.

**Muy importante — el kernel de C++ es un intérprete persistente (REPL), no
un compilador nuevo por celda.** Todas las celdas `{code-cell}` de un mismo
archivo se ejecutan en la misma sesión, en orden, y las funciones/structs que
declares en una celda siguen "vivas" en las celdas posteriores del mismo
archivo. Esto tiene dos consecuencias prácticas:

1. **No repitas la definición de una función/struct en dos celdas del mismo
   archivo** — si lo haces, la segunda celda falla con
   `error: redefinition of '...'`. Defínela una vez, en la primera celda que
   la necesite, y reutilízala directamente en las siguientes.
2. Cada celda que muestra un programa completo con su propio `main()` debe
   renombrar esa función (p. ej. `main_demo1()`, `main_demo2()`, ...) y
   llamarla explícitamente al final de la celda — un `int main()` normal
   colisionaría con el `main()` de cualquier otra celda del mismo archivo.

Antes de dar por buena una celda de C++ nueva, la forma más fiable de
comprobar que no vas a romper el build es concatenar el contenido de **todas**
las celdas `{code-cell}` del archivo, en orden, en un único `.cpp`, y
compilarlo con `g++ -std=c++20 -Wall` — así reproduces exactamente cómo las
va a ir acumulando el kernel. Si compila como una sola unidad, el build del
libro también funcionará.

### Añadir un capítulo nuevo

1. Crea el archivo `.md` en el directorio del tema correspondiente
   (`book/temaN-.../nuevo-capitulo.md`), con la cabecera YAML de arriba.
2. Añádelo a `book/_toc.yml`, dentro de la lista `sections:` del tema que
   corresponda (el orden en ese archivo es el orden en el que aparece en el
   índice del libro).
3. Si usa imágenes, ponlas en `book/temaN-.../figures/` y referéncialas con
   una ruta relativa (`figures/nombre.png`).
4. Reconstruye el libro (`uv run jupyter-book build book/`) y revisa que
   compile sin avisos.

### Añadir un tema nuevo

Crea el directorio `book/temaN-nombre/`, con al menos un `index.md`, añade
una entrada de nivel superior en `book/_toc.yml` siguiendo el mismo patrón
que los temas existentes, y sigue el punto anterior para cada capítulo.

## Despliegue a GitHub Pages

El despliegue es **automático**: cualquier push a `main` dispara el workflow
[`.github/workflows/deploy.yml`](.github/workflows/deploy.yml), que:

1. Instala `uv` y sincroniza las dependencias Python (`uv sync`).
2. Instala el entorno conda con el kernel de C++ (`environment-cpp.yml`) vía
   `micromamba`.
3. Construye el libro entero (`uv run jupyter-book build book/`), lo que
   **recompila y re-ejecuta todas las celdas de C++ y Python en cada push**
   — así el sitio publicado siempre refleja código que compila y corre de
   verdad, no una versión guardada de hace tiempo.
4. Publica `book/_build/html/` en GitHub Pages.

**Configuración única, la primera vez:** en el repositorio de GitHub, ve a
*Settings → Pages → Build and deployment → Source* y selecciona
**"GitHub Actions"** (no "Deploy from a branch"). A partir de ahí, cada push
a `main` actualiza el sitio solo.

También puedes lanzar el despliegue manualmente sin hacer push, desde la
pestaña *Actions* del repositorio en GitHub → workflow "Build and deploy
Jupyter Book" → *Run workflow*.

## Solución de problemas

- **`jupyter kernelspec list` no muestra `xcpp20`**: revisa que
  `JUPYTER_PATH` apunte al entorno conda correcto (`echo $JUPYTER_PATH`) y
  que `environment-cpp.yml` se haya instalado sin errores.
- **`error: redefinition of 'X'` al construir**: dos celdas `{code-cell}`
  del mismo archivo definen la misma función/struct — revisa la sección
  "Cómo modificar el contenido" de arriba.
- **El build parece usar contenido antiguo**: ejecuta
  `uv run jupyter-book clean book/` antes de reconstruir.
- **`uv sync` falla o usa un Python distinto al esperado**: si tienes un
  entorno conda activado en la misma terminal, puede interferir con `uv`;
  prueba a desactivarlo (`conda deactivate`) antes de correr comandos `uv`.
- **El build en GitHub Actions falla pero en local funciona**: revisa los
  logs del step "Build the book" en la pestaña Actions — casi siempre es la
  misma clase de error de redefinición entre celdas, o una dependencia que
  falta en `pyproject.toml`/`environment-cpp.yml`.
