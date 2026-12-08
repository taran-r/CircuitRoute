# CircuitRoute

CircuitRoute creates random PCB-style boards and compares how Dijkstra’s algorithm and A* route connections across them.

Each board has obstacles and pairs of points that need to be connected. The program routes one wire at a time, then exports the paths and performance data. Python plots let us see how the two algorithms perform on the same board.

## Setup

You’ll need a C++17 compiler, such as g++ or clang++, and Python 3 with Matplotlib 3.7 or newer.

Build the simulator:

```bash
g++ -std=c++17 -O2 -Wall -Wextra src/main.cpp src/pcb/board.cpp src/algorithms/dijkstra.cpp src/algorithms/astar.cpp src/benchmark/benchmark.cpp -o circuitroute
```

Install the plotting dependency:

```bash
python -m pip install -r visualization/requirements.txt
```

### Run the checks

These checks cover the board and collision rules. They use `runSimulation` from `main.cpp`, so the first command renames its `main` function to avoid a conflict with the test program.

```bash
g++ -std=c++17 -Wall -Wextra -c src/main.cpp -Dmain=circuitroute_main -o main_for_tests.o
g++ -std=c++17 -Wall -Wextra tests/checks.cpp main_for_tests.o src/pcb/board.cpp src/algorithms/dijkstra.cpp src/algorithms/astar.cpp src/benchmark/benchmark.cpp -o checks
./checks
```

### Run the algorithm correctness tests

```bash
g++ -std=c++17 -Wall -Wextra tests/test_min_heap.cpp -o test_min_heap
./test_min_heap

g++ -std=c++17 -Wall -Wextra tests/test_dijkstra.cpp src/algorithms/dijkstra.cpp -o test_dijkstra
./test_dijkstra

g++ -std=c++17 -Wall -Wextra tests/test_astar.cpp src/algorithms/dijkstra.cpp src/algorithms/astar.cpp -o test_astar
./test_astar
```

## Easiest way: the CircuitRoute app

```bash
python visualization/app.py
```

A window opens with a form for the board size, obstacles, connections, seed and cell costs. The app builds the
C++ program if needed and runs it for you, so it does everything the terminal menu and the plot scripts do:

![Dijkstra and A* routing the same board](docs/images/routes-side-by-side.png)

Colored paths are wires, dark squares are obstacles, and a red cross is a connection that could not be routed. Both algorithms ran on this board; A* finished the search a little faster and followed the same successful routes.

| Button | What it does |
| --- | --- |
| Generate board | Creates the board and shows it (green dots = starts, blue squares = targets). |
| Run Dijkstra / Run A* / Run both | Routes every connection on that board. Running one algorithm after the other puts both side by side. |
| Generate and route both | Does the steps above in one click. |
| Save board... / Load board... | Saves the board to a `.txt` file (plus a `_cells.csv`) or loads one you saved earlier. |
| Collision demo | Shows a small example of a crossing wire being rejected. |
| Performance benchmark | Compares Dijkstra and A* and writes `benchmark_results.csv`. |
| Save picture... | Saves the current board view as a PNG. |

Under the board, drag the slider, press **Play**, **Back** or **Next**, or use the left and right arrow keys to watch the wires
being routed one at a time. **Both / Dijkstra / A\*** switches between the side-by-side view and one larger board.
The **Connections** tab lists every connection with its start, target, and how each algorithm did.
The app needs only Python (with Tkinter, which comes with it), Matplotlib and g++. It builds its own copy of the program and keeps its working files in
`visualization/output/`, so it never touches your own `circuitroute.exe`.

The sections below describe the terminal menu the app uses behind the scenes.

## Using the program

Run `./circuitroute`, or `circuitroute.exe` on Windows. The program saves its output in the current directory.

| Option | What it does |
| --- | --- |
| 1. Generate a board | Choose the rows, columns, number of obstacle cells, number of connections, random seed, and maximum cell cost. |
| 2. Print board | Show the grid and connection pairs. Large boards are skipped because they would be hard to read in the terminal. |
| 3. Save input board | Save the board as `dataset.txt` and `dataset_cells.csv`. |
| 4. Load saved input board | Load a board from `dataset.txt`. |
| 5. Run Dijkstra | Route the connections in ID order and export the results. |
| 6. Run A* | Route the same connections on a fresh copy of the board. |
| 7. Collision demonstration | Run a small example where a wire is rejected for crossing another wire. |
| 8. Run performance benchmark | Compare Dijkstra and A* on shared boards and write `benchmark_results.csv`. |

For the project benchmark, we use a 400 × 400 board with 30,000 obstacle cells and 20–50 connections. Reusing a seed generates the same board, which helps us make a fair comparison.

### Routing rules

Wires cannot pass through obstacles, previously routed wires, or another connection’s endpoints. Since wires are placed one at a time, an earlier route can block a later connection. To keep that rare, each connection's start and target are generated 5 to 60 cells apart (see `MIN_WIRE_DISTANCE` and `MAX_WIRE_DISTANCE` in `src/pcb/board.cpp`).

The program checks each returned route. If a route breaks these rules, it is marked invalid and is not drawn.

## Saved files

### Board file: `dataset.txt`

The board file starts with the version label `CIRCUITROUTE_1`, followed by the board settings, cells, and connection pairs:

```text
CIRCUITROUTE_1
<rows> <cols> <seed>
<cell> <movement_cost>
...
<number of connections>
<id> <start_row> <start_col> <target_row> <target_col>
...
```

There is one cell entry per grid position, listed row by row. A cell is either `.` for empty space or `#` for an obstacle. Each connection also gets its own line.

### Cell CSV files

`dataset_cells.csv`, `*_input_cells.csv`, and `*_routed_cells.csv` contain one row per cell:

```text
row,col,blocked,movement_cost,wire_id,cell
```

Rows and columns start at zero. The `blocked` field is either `0` or `1`, and the `cell` field uses these symbols:

| Symbol | Meaning |
| --- | --- |
| `.` | Empty cell |
| `#` | Obstacle |
| `S` | Start point |
| `T` | Target point |
| `*` | Routed wire |

### Performance data: `<algorithm>_metrics.csv`

This file contains one row per connection:

```text
algorithm,connection_id,source_row,source_col,target_row,target_col,status,search_time_ms,nodes_expanded,max_queue_size,estimated_search_memory_bytes,path_cost
```

It records the search time, nodes expanded, largest queue size, estimated search memory, and path cost. The status is one of `success`, `no_path`, `invalid_path`, `invalid_cost`, or `invalid_result`.

Path cost adds up the movement costs of the cells entered along the route. The start cell does not count. Failed connections have a path cost of `-1`.

### Route data: `<algorithm>_paths.csv`

Successful routes are saved one cell at a time:

```text
connection_id,step,row,col
```

In these filenames, `<algorithm>` is either `dijkstra` or `astar`. Each run also saves `<algorithm>_input.txt` and `<algorithm>_input_cells.csv` so we can check which board was used.

## Plotting the results

Run these commands from the project folder with the exported files available. Use `--data-dir` if the data is in another folder.

Show the generated board from `dataset_cells.csv`:

```bash
python visualization/plot_routes.py
```

Show Dijkstra’s routes:

```bash
python visualization/plot_routes.py --algorithm dijkstra
```

Compare Dijkstra and A* side by side:

```bash
python visualization/plot_routes.py --compare
```

Plots are saved in `visualization/output/`. Add `--show` to open a plot window, or `--output file.png` to choose the output filename.

Failed connections are marked with red crosses. The comparison only runs when both algorithms used the same board and connection order.

### Step through the routing

To watch the wires being routed one at a time, run the interactive viewer from the folder that has the exported files (or pass `--data-dir`):

```bash
python visualization/interactive_viewer.py
```

- Drag the **Wires routed** slider, or press the left and right arrow keys, to show the first N connections in routing order.
- Use the **Both / Dijkstra / A\*** buttons to switch between the side-by-side view and a single, larger board.
- Gray dots mark where every wire will start and end. A red cross appears when a connection fails.
- The line under the slider shows the most recently routed connection and its path cost.

Add `--wires 10 --view dijkstra --save step10.png` to save one frame as a picture instead of opening a window.

## Performance comparison

Menu option 8 (or the **Performance benchmark** button in the app) compares Dijkstra and A* directly.
Both use our own binary min-heap (`src/algorithms/min_heap.h`), so the only difference is the A* distance guess.

How it measures:
- Every search runs on the same random board, alone (no earlier wires in the way), so the two algorithms
  face identical problems. Each search is timed 3 times and the fastest time is kept.
- Boards are 400 x 400 (160,000 cells, 30,000 obstacles) unless a test says otherwise.
- **Distance test:** 4 groups of start and target distances (5-60, 61-150, 151-300, 301-600 cells), 8 wires per group on each
  of 5 boards.
- **Cost test:** the same, once with every cell costing 1 and once with cell costs from 1 to 9.
- **Size test:** boards of 100, 200, 300 and 400 cells per side with long wires.
- The program also checks that both algorithms find a path of the same cost every time.

It saves `benchmark_results.csv` (one row per search, with time, cells expanded, heap size, memory estimate and path cost).
Draw the charts and print a summary table with:

```bash
python visualization/plot_performance.py
```

![Dijkstra and A* performance comparison](docs/images/performance-comparison.png)

Results from one run on our machine (times vary by computer, the ratios are what matter):

| Wire distance | Dijkstra | A* | A* speedup | Cells expanded (Dijkstra / A*) |
| --- | --- | --- | --- | --- |
| 5-60 | 0.70 ms | 0.45 ms | 1.6x | 2,177 / 135 |
| 61-150 | 2.43 ms | 0.58 ms | 4.2x | 15,641 / 981 |
| 151-300 | 7.33 ms | 1.04 ms | 7.0x | 53,393 / 4,035 |
| 301-600 | 12.98 ms | 2.12 ms | 6.1x | 99,697 / 10,970 |

What we found:
- A* expands far fewer cells, and the longer the wire, the more it saves. Dijkstra spreads out in every direction
  until it reaches the target, while A* heads toward it.
- With cell costs from 1 to 9 the advantage drops to about 1.1x - 1.5x. A* guesses the distance left as if every
  cell costs 1 (the only guess that never overestimates), so it stops being a good guide when most cells cost more.
- A* is not better at everything: on long wires its heap grew larger than Dijkstra's (about 2,400 entries against 420).
- Memory use is almost the same, since both are dominated by the same two tables of one entry per cell.
- Both always returned paths of the same cost, so the speedup does not cost any route quality.

## Dijkstra and the binary min-heap

Dijkstra explores the board by always expanding the reachable cell with the lowest known path cost. From each expanded cell it tries the four orthogonal neighbors. Moving into a neighbor adds that neighbor’s `movementCost` to the path cost (the start cell does not add cost). Obstacles and cells marked blocked for the current connection are skipped.

The open set is the custom binary min-heap in `src/algorithms/min_heap.h`. Each heap entry stores a priority and a flat cell index (`row * cols + col`). Dijkstra inserts the start cell at cost 0. Whenever a cheaper path to a cell is found, a new heap entry is inserted. The heap does not support decrease-key; older higher-cost entries for the same cell may remain.

When an entry is extracted, Dijkstra compares its priority to the best distance stored for that cell. If the priority is worse, the entry is stale and is ignored, so it does not count toward `nodesExpanded`. Otherwise the cell is expanded and its neighbors are relaxed. `maxQueueSize` records the largest heap size seen during the search.

After the target is reached, the `previous` array is walked backward from the target to the start and then reversed to rebuild the path. If the target’s distance stays infinite, the search reports that no route exists.

`estimatedMemoryBytes` is a simple estimate of the main search arrays (`distance`, `previous`) plus peak heap storage. It is not exact process memory.

### Complexity

Let `V` be the number of walkable cells and `E` the number of grid edges. Each insert and extract-min on the binary heap is `O(log n)`, where `n` is the current number of heap entries. With duplicate entries allowed, `n` can grow beyond `V`.

For Dijkstra with this heap, the running time is `O((V + E) log n)`. On a four-neighbor grid, `E = O(V)`, so this is `O(V log n)`. Extra space is `O(V)` for the distance and predecessor arrays, plus `O(n)` for the heap.

Heap operations alone: insert and extract-min are `O(log n)`; `empty` and `size` are `O(1)`.

## A*

A* uses the same weighted grid, four-neighbor moves, shared min-heap, duplicate-entry handling, and path reconstruction as Dijkstra. The difference is the heap priority: A* stores `f = g + h`, where `g` is the path cost so far and `h` is Manhattan distance times the minimum movement cost (`1`). That heuristic is admissible when every cell costs at least `1`, so A* still finds an optimal route while often expanding fewer cells than Dijkstra.

Stale heap entries are skipped the same way: an extracted priority is ignored when it is worse than the cell’s best known `g + h`.

### Complexity

With the binary heap and duplicate entries, A* is also `O((V + E) log n)`, or `O(V log n)` on a four-neighbor grid where `E = O(V)`. Extra space is `O(V)` for the distance and predecessor arrays, plus `O(n)` for the heap. The heuristic does not change the worst-case bound, but it can reduce the number of expansions in practice.
