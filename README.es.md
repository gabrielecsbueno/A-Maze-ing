<div align="center">

# 🧩 A-Maze-ing

### Generador y visualizador de laberintos en Python que construye proceduralmente un laberinto válido, lo codifica en hexadecimal y lo renderiza en la terminal

<br>

<img src="https://skillicons.dev/icons?i=python,bash" height="48" alt="Python y Bash">

![Python](https://img.shields.io/badge/python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white)
![Módulo](https://img.shields.io/badge/m%C3%B3dulo-mazegen_1.0-brightgreen?style=flat-square)
![Algoritmos](https://img.shields.io/badge/algoritmos-backtracking_%C2%B7_BFS-blue?style=flat-square)
![Lint](https://img.shields.io/badge/lint-flake8_%C2%B7_mypy-A42E2B?style=flat-square)
![Plataforma](https://img.shields.io/badge/plataforma-Linux_%C2%B7_macOS-lightgrey?style=flat-square&logo=linux&logoColor=white)

[English](README.md) · [Português](README.pt.md) · **Español**

</div>

---

## 📌 Descripción

### ¿Qué es A-Maze-ing?

A-Maze-ing es un generador y visualizador de laberintos en Python. A partir de un
archivo de configuración, genera proceduralmente un laberinto válido, lo escribe en
un archivo de salida usando una codificación hexadecimal de paredes y lo renderiza
visualmente en la terminal. El laberinto puede ser *perfecto*, lo que significa que
existe exactamente un camino entre la entrada y la salida.

### Visión general del proyecto

El proyecto abarca varias áreas de las ciencias de la computación:

- **Teoría de grafos**: la generación del laberinto se basa en algoritmos de árbol de expansión.
- **Búsqueda de caminos**: el camino más corto entre la entrada y la salida se calcula con BFS.
- **Visualización**: el laberinto se muestra en la terminal usando colores ANSI.
- **Reutilización de código**: la lógica de generación del laberinto puede empaquetarse como
  un módulo de Python independiente, instalable con pip (`mazegen-*`).
- **Easter egg del "42"**: un patrón visible de "42" se incrusta en ~~casi~~ todos los
  laberintos generados, usando celdas completamente cerradas.

---

## 👥 El equipo

| Integrante | Rol |
|---|---|
| gabde-so | Algoritmos de generación de laberintos imperfectos, parser de configuración, visualización, patrón 42, juego extra |
| juasanta | Algoritmos de generación de laberintos perfectos, búsqueda de caminos, formato del archivo de salida, módulo reutilizable, animación de carga extra |

---

## 🏗️ Estructura del proyecto

```bash
A-Maze-ing/
│
├── a_maze_ing.py              # Punto de entrada principal (nombre obligatorio por el subject)
├── config.txt                 # Archivo de configuración por defecto
├── Makefile                   # install · run · debug · lint · build · clean
├── pyproject.toml             # Metadatos de empaquetado (poetry-core)
│
├── mazegen/                   # Módulo reutilizable
│   ├── __init__.py
│   └── maze_generator.py      # MazeGenerator · generación · BFS · escritor de salida
│
├── utils/                     # No forma parte del módulo reutilizable
│   ├── __init__.py
│   ├── config_parser.py       # Lectura y validación de KEY=VALUE
│   └── maze_visualizer.py     # Renderizado en la terminal (colores ANSI)
│
├── bonus/                     # Funcionalidades extra
│   ├── __init__.py
│   └── user_solver.py         # Modo de juego interactivo (curses)
│
├── mazegen-1.0-py3-none-any.whl   # Paquete compilado (wheel)
├── mazegen-1.0.tar.gz             # Paquete compilado (distribución de código fuente)
│
├── README.md                  # English
├── README.es.md               # Español
└── README.pt.md               # Português
```

---

## 🚀 Instrucciones

### Usando el Makefile

```bash
# Instala las dependencias
make install

# Ejecuta con la configuración por defecto
make run

# Ejecuta en modo de depuración (pdb)
make debug

# Lint (flake8 + mypy)
make lint

# Lint opcional más estricto
make lint-strict

# Compila el paquete usando poetry
make build

# Limpia las cachés
make clean
```

### Usando el script directamente

```bash
python3 a_maze_ing.py config.txt
```

- `a_maze_ing.py` es el punto de entrada principal (el nombre es obligatorio por el subject).
- `config.txt` es la ruta de tu archivo de configuración (ver la sección de abajo).

### Usando el módulo independiente

Instala desde el paquete compilado:

```bash
pip install .whl-file
# o
pip install .tar.gz-file
```

Ejemplo básico de uso:

```python
from mazegen import MazeGenerator

# Instancia con parámetros personalizados
gen = MazeGenerator(width=20, height=15, seed=42, perfect=True)
gen.generate()

# Accede a la cuadrícula del laberinto (lista de listas de objetos de celda)
grid = gen.get_grid         # accede al valor hexadecimal de cada celda

# Accede a entrada / salida
entry = gen.entry        # (x, y)
exit_  = gen.exit        # (x, y)

# La salida del laberinto será accesible en el archivo de salida indicado durante la creación del objeto Maze.
```

Usando la terminal:

```bash
python3 -c "
from mazegen import MazeGenerator
m = MazeGenerator(10, 10, (0,0), (9,9), 'out.txt', perfect=False, seed='test')
m.generate()
solution=m._path_finding()

print(solution)
"
```

Compila el paquete desde el código fuente:

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install build
python3 -m build        # produce dist/mazegen-*.whl y dist/mazegen-*.tar.gz
```

---

## ⚙️ Estructura del archivo de configuración

El archivo de configuración sigue un formato simple `KEY=VALUE`. Las líneas que
empiezan por `#` se tratan como comentarios y se ignoran.

```ini
# ─── Claves obligatorias ──────────────────────────────────────
WIDTH=10            # Número de columnas (celdas)
HEIGHT=10         # Número de filas (celdas)
ENTRY=0,0           # Coordenadas de la celda de entrada (x,y), indexadas desde 0
EXIT=0,0         # Coordenadas de la celda de salida (x,y), indexadas desde 0
OUTPUT_FILE=maze.txt  # Ruta del archivo de salida a escribir
PERFECT=True        # True → exactamente un camino desde la entrada hasta la salida

# ─── Claves opcionales ────────────────────────────────────────
SEED=42             # semilla entera para la reproducibilidad (por defecto: aleatoria)
```

### Restricciones

- `WIDTH` y `HEIGHT` deben ser enteros positivos ≥ 3 (por debajo de eso el patrón "42"
  no cabe y se imprime una advertencia).
- `ENTRY` y `EXIT` deben ser celdas distintas y dentro de los límites del laberinto.

> 💡 Se proporciona un `config.txt` por defecto en la raíz del repositorio.

---

## 🧠 El algoritmo del laberinto

### 🔁 Backtracking (DFS recursivo / iterativo)

La **búsqueda en profundidad aleatorizada** (también llamada *recursive backtracker*)
funciona de la siguiente manera:
1. Empieza en una celda aleatoria y la marca como visitada.
2. Elige un vecino no visitado al azar, abre un pasaje hacia él y se mueve allí.
3. Si no existe ningún vecino no visitado, retrocede a la celda anterior.
4. Repite hasta que todas las celdas hayan sido visitadas.

Produce laberintos con pasillos largos y sinuosos y pocos callejones sin salida. Como se
puede ver, este algoritmo es recursivo; sin embargo, para evitar el límite de recursión de
Python decidimos usar una iteración con una pila, aumentando la eficiencia al crear
laberintos grandes.

### 🧭 Búsqueda en anchura (solo para la búsqueda de caminos)

BFS **no** se usa para la generación: se usa para calcular el **camino válido más corto**
desde la entrada hasta la salida una vez construido el laberinto. Explora las celdas nivel
por nivel, garantizando el número mínimo de pasos, y reconstruye el camino como una
secuencia de caracteres N / E / S / W.

### 🎯 ¿Por qué estos algoritmos?

Elegimos el **backtracking como opción por defecto** porque evita de forma natural las
áreas abiertas de 3×3 (la restricción de anchura de pasillo del subject) y produce
laberintos que resultan desafiantes de resolver visualmente.

El algoritmo produce un *laberinto perfecto* (árboles de expansión), lo que hace que el
camino de la solución de BFS sea siempre único cuando `PERFECT=True`.

---

## ♻️ La reutilización de A-Maze-ing

La lógica de generación del laberinto reside por completo en `mazegen/maze_generator.py` y
se distribuye como el paquete `mazegen` (ver *Usando el módulo independiente* más arriba).

### ✅ Qué es reutilizable

- `MazeGenerator` — se instancia con `width`, `height`, `seed`, `perfect`,
  `algorithm` (`"backtracking"`).
- `.generate()` — construye el laberinto en el propio objeto.
- `.grid` — lista 2-D de máscaras de bits enteras (N=bit0, E=bit1, S=bit2, W=bit3).
- `_path_finding()` — cadena de direcciones N/E/S/W (camino más corto).
- `.entry` / `.exit` — tuplas `(x, y)`.
- El escritor del archivo de salida (`_create_output()`).

### ❌ Qué *no* forma parte del módulo reutilizable

- El parser del archivo de configuración (`config_parser.py`).
- La visualización en la terminal (`maze_visualizer.py`).
- El programa principal (`a_maze_ing.py`)
- El juego extra que usa la biblioteca curses

El módulo no tiene dependencias externas más allá de la biblioteca estándar de Python, por
lo que puede instalarse en cualquier entorno Python 3.10+ sin conflictos.

---

## 🎁 Extras

Para A-maze-ing consideramos muchas funcionalidades extra y conseguimos implementar unas
cuantas. Debido al escaso margen de tiempo, decidimos no seguir con opciones como añadir
animaciones adicionales u otros algoritmos de generación de laberintos.

Estas son las funcionalidades extra que incluimos en nuestro proyecto:

- **Animación de carga:** una animación personalizada se reproduce durante cada generación de laberinto.

- **Ajuste inteligente de entrada/salida:** si el usuario elige un punto de entrada o salida que cae dentro de una pared, el sistema mueve automáticamente ese punto al camino abierto más cercano.

- **Modo de juego interactivo:** ¡los usuarios pueden jugar de verdad el laberinto generado! El movimiento se controla con las teclas de flecha del teclado (`UP`, `DOWN`, `LEFT`, `RIGHT`), y al pulsar Q se sale del juego. Se muestra un mensaje de éxito cuando el jugador llega a la salida. Esta ventana interactiva utiliza la biblioteca `curses`; como forma parte de la biblioteca estándar de Python para UNIX, no se necesita ninguna dependencia externa para ejecutar el juego.

---

## 📅 Planificación y desarrollo del proyecto

### 👤 Roles

**gabde-so:**
- Generación del laberinto (lógica de laberinto imperfecto, lógica de validación)
- Parser de configuración
- Renderizador de terminal (ANSI)
- Colocación del patrón "42"
- Lógica del programa principal
- Juego interactivo extra

**juasanta:**
- Generación del laberinto (backtracking)
- Escritor de la salida hexadecimal
- Solucionador BFS
- Makefile
- README
- Empaquetado del módulo reutilizable

### 🗂️ La agenda planificada originalmente

#### Desarrollador A: el arquitecto del núcleo (lógica y datos)

- **Motor del laberinto:** diseñar la clase `MazeGenerator` y las estructuras de datos que contienen la cuadrícula.
- **Algoritmo de generación:** implementar la lógica para excavar el laberinto, garantizando la conectividad, gestionando la flag `PERFECT` y excavando el patrón "42". Usar al menos dos algoritmos.
- **Solucionador (búsqueda de caminos):** escribir el algoritmo (como BFS) para encontrar el camino más corto desde `ENTRY` hasta `EXIT`.
- **Empaquetado:** encargarse del empaquetado moderno de Python (creando el archivo `mazegen-*` `.whl` o `.tar.gz`).

#### Desarrollador B: el integrador (I/O, visuales e interfaz)

- **Configuración y parser:** construir el sistema para leer y validar el `config.txt` y extraer las claves obligatorias. [GABI]
- **Salida a archivo:** traducir el estado del laberinto al formato hexadecimal exacto, añadiendo la entrada/salida y la cadena de solución N/E/S/W.
- **Interfaz visual (MLX)** ya que hablamos de MLX, construir la ventana gráfica, dibujar el laberinto y mapear los key hooks (regenerar, alternar el camino, cambiar los colores).
- **Infraestructura:** configurar el `Makefile` (reglas de install, run, lint, etc.).

Como se puede ver, queríamos implementar más extras, pero por el tiempo decidimos no
hacerlo, y tampoco usamos MLX, terminando por optar por ANSI.

---

## 📚 Recursos

### 📖 Bibliografía

- Jamis Buck, *Mazes for Programmers* (Pragmatic Bookshelf, 2015) — el libro de
  referencia sobre algoritmos de generación de laberintos y sus propiedades.
- Sedgewick & Wayne, *Algorithms* (4.ª ed.) — fundamentos de teoría de grafos
  (árboles de expansión, BFS).

### 🔗 Enlaces útiles

- https://weblog.jamisbuck.org/2011/2/7/maze-generation-algorithm-recap
  — comparación exhaustiva de algoritmos de laberintos, con animaciones, por Jamis Buck.
- https://en.wikipedia.org/wiki/Maze_generation_algorithm
  — visión general de las estrategias de generación en Wikipedia.
- https://www.geeksforgeeks.org/dsa/breadth-first-search-or-bfs-for-a-graph/
  — GeeksForGeeks: Breadth First Search o BFS para un grafo
- https://en.wikipedia.org/wiki/Breadth-first_search
  — visión general de la búsqueda en anchura en Wikipedia
- https://en.wikipedia.org/wiki/Backtracking
  — visión general del backtracking en Wikipedia
- https://docs.python.org/3/library/collections.html#collections.deque
  — deque de Python, usado en BFS.
- https://flake8.pycqa.org/en/latest/ — referencia de linting de flake8.
- https://mypy.readthedocs.io/en/stable/ — referencia de tipado estático de mypy.
- https://packaging.python.org/en/latest/tutorials/packaging-projects/
  — guía oficial de empaquetado de Python (usada para compilar la wheel de `mazegen`).
- https://docs.python.org/3/library/curses.html
  — documentación de Curses de Python

### 🤖 Cómo se usó la IA

Se usó asistencia de IA de las siguientes formas durante este proyecto:

- **Estructura del README**: ayudó a redactar y organizar este README a partir de los requisitos del subject del proyecto.
- **MYPY strict:** la IA nos ayudó a resolver los casos más estrictos que generaban errores de MYPY.
- **Traducción:** la IA ayudó a traducir parte de la información al inglés
- **Explicar conceptos complejos:** la IA se usó para resumir lógicas de algoritmos complejas.

---

## 🤝 Colaborador

<div align="center">

| Colaborador | Contribución |
|---|---|
| `juasanta` | Algoritmos de generación de laberintos perfectos, búsqueda de caminos, formato del archivo de salida, módulo reutilizable, animación de carga extra |

</div>

---

<div align="center">

### ✨ Nota

Este proyecto ha sido creado como parte del currículo de 42 por *gabde-so*, *juasanta*


![42](https://img.shields.io/badge/42-A--Maze--ing-000000?style=for-the-badge&logo=42&logoColor=white)

</div>
