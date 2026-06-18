# My A-Maze-Ing

A highly modular and configurable Python-based ecosystem designed for generating, solving, and visualizing complex 2D mazes. The project leverages an optimized object-oriented design split into a core execution script and a specialized package (`mazegen`) handling the underlying mathematical and algorithmic computations.

## Architectural Structure

The repository is structured to separate configuration, generation logic, algorithmic solvers, and output interfaces:

* **`a_maze_ing.py`**: The primary executable runtime script. It coordinates the lifecycle of the application by reading the configuration, initializing the maze engine, triggering the solvers, and invoking the visualization pipelines.
* **`config.txt`**: The centralized environment configuration file containing key-value pairs to fine-tune grid dimensions, algorithmic biases, and visualization modes without altering source code.
* **`Makefile`**: A GNU automation file embedding standard targets for environment provisioning, dependency handling, workspace cleanup, and installation.
* **`setup.py`**: The standard Python packaging script defining metadata, entry points, and distribution structures for compiling the `mazegen` library.
* **`mazegen/`**: The core production package containing isolated functional submodules:
    * `__init__.py`: Initializes the directory as a Python package and exposes the high-level API interfaces.
    * `config.py`: Parser module dedicated to reading, validating, and casting types from `config.txt`.
    * `constants.py`: Implements application-wide immutable constants, lookups, and system boundaries.
    * `maze.py`: Implements the structural core data primitives (e.g., Grid, Cell, and Wall states).
    * `generator.py`: Contains the actual graph-traversal and maze generation algorithms.
    * `solver.py`: Implements optimized pathfinding routines to compute directional trajectories between coordinates.
    * `output.py`: Manages file system serialization, raw data logging, and console matrix printing.
    * `visualization.py`: Drives graphical abstractions, mapping internal array states to rich interfaces.

---

## Core Engineering Features

### 1. Robust Generation Paradigms
The architecture supports programmatic maze synthesis via mathematical graph structures, converting perfect grids into complex mazes with absolute customizability over row and column densities.

### 2. Multi-Protocol Pathfinding Solvers
Features deep algorithmic solving implementations capable of finding optimal pathways from defined start nodes to target terminal coordinates while managing memory and traversal overhead.

### 3. Decoupled Graphical Visualization
Implements an abstract rendering engine capable of translating maze grids into structural visual outputs, isolating computation logic entirely from display rendering.

---

## Technical Setup & Deployment

### Prerequisites
* **Runtime**: Python 3.8 or higher.
* **Dependencies**: `setuptools`, `pip` (standard dev tools included in standard library distribution).

### Automated Installation
The project provides a localized automation framework via the `Makefile`. Run the following command in your terminal to initialize dependencies and build the internal packages:

```bash
make install
```

### Manual Package Installation
If you prefer building or distributing the pre-compiled Python distribution wheels explicitly, utilize the compiled package resource:

```bash
pip install mazegen-1.0.0-py3-none-any.whl
```

---

## Execution & Operational Guide

To trigger the complete lifecycle of generation, solving, and rendering, execute the main orchestration file:

```bash
python a_maze_ing.py
```

### Adjusting Engine Variables
All runtime mutations must be executed within `config.txt`. The configuration framework supports editing core metrics such as:
* Grid proportions (Width/Height dimensions)
* Seed parameters for deterministic testing
* Specific algorithmic switches for generation or solving behaviors

---

## Library Usage Examples (API Reference)

If you have installed the `mazegen` package, you can import its components directly into your custom Python scripts to programmatically generate and solve mazes.

### 1. Programmatic Maze Generation
You can instantiate a grid and generate a maze structure using the core API:

```python
from mazegen.config import MazeConfig
from mazegen.maze import Maze
from mazegen.generator import MazeGenerator

# Setup Configuration
# You only need to provide the core parameters (width, height).
# All other parameters (entry, exit, output_file, algorithm) have safe defaults.
config = MazeConfig(
    width=28, 
    height=31, 
    perfect=False,  # Optional: Default is False to create loops (ideal for Pac-Man)
    seed=42         # Optional: Pass a seed for reproducible levels
)

# Initialize a grid with 28 rows and 31 columns
maze = Maze(config.width, config.height)

# Pass the grid to the generator engine
generator = MazeGenerator(maze, config)
generator.generate()

print("Maze successfully generated!")
```

### 2. Solving an Existing Maze
To compute a path from a starting cell to a terminal cell inside your scripts:

```python
from mazegen.solver import MazeSolver

# Define entry and exit coordinates (row, col)
start_node = (0, 0)
end_node = (28, 31)

# Instantiate the solving engine with your maze structure
solver = MazeSolver(maze, config)
solution = solver.solve(animate=False)

print(f"Path found with total coordinates traversed: {len(solution)}")
```

### 3. Visualizing Results
Render your generated maze or calculated paths programmatically:

```python
from mazegen.visualization import display_maze

# Display maze with solved state
display_maze(maze, config, solution, msg=status_message)

# Display maze without solved state
display_maze(maze, config, None, msg=status_message)
```

---

## Development and Extension

For active codebase modification, follow the decoupled structure of the `mazegen` API:
1. Introduce new search strategies or graph traversals directly inside `mazegen/generator.py` or `mazegen/solver.py`.
2. Ensure new properties map to the layout definitions managed in `mazegen/maze.py`.
3. Re-compile and bundle changes locally using the automation configuration toolchain:

```bash
python setup.py sdist bdist_wheel
```
