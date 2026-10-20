# dlx User Guide

Complete guide to building, configuring, and extending **`dlx`** for Exact Cover (Algorithm X) and Colored Exact Cover (Algorithm C) combinatorial problems.

---

## 1. Environment Setup

`dlx` targets **Java 11** and **Gradle 5.4.1**. Using [SDKMAN!](https://sdkman.io/):

```bash
sdk install java 11.0.31-tem
sdk install gradle 5.4.1
./gradlew build
```

---

## 2. Core Concepts (Knuth TAOCP Vol. 4B Fascicle 5c)

1. **Primary Items**: Must be covered **exactly once** by the chosen set of options.
2. **Secondary Items**: May be covered **at most once**. When a secondary item is given a **color** (`Algorithm C`), multiple selected options may include that secondary item provided they assign it the **same color**.
3. **Options**: Rows in the incidence matrix, each consisting of a subset of primary and secondary items.
4. **Sharp Preference (`#`)**: Prefixing a primary item name with `#` instructs `SharpPreferenceHeuristic` to prioritize branching on that item before non-sharp items of equal degree.

---

## 3. Fluent Builder API (`com.radu.dlx.Solver`)

### 3.1 Generic Exact Cover

```java
Solver solver = Solver.builder()
        .maxSolutionCount(100)
        .withDebug()
        .writeToStdOut()
        .forExactCover()
        .addOptionRow("C", "E")
        .addOptionRow("A", "D", "G")
        .addOptionRow("B", "C", "F")
        .addOptionRow("A", "D", "F")
        .addOptionRow("B", "G")
        .addOptionRow("D", "E", "G")
        .forAlgorithm()
        .withStacklessAlgo()
        .build();

SolutionTree tree = solver.solve();
List<String> formatted = solver.printSolution().collect(Collectors.toList());
```

### 3.2 Sudoku (`forSudoku()`)

Provide an 81-element integer array (`0` = empty, `1..9` = clue):

```java
Solver solver = Solver.builder()
        .forSudoku()
        .setBoard(
            0,0,0, 0,0,0, 0,1,0,
            4,0,0, 0,0,0, 0,0,0,
            0,2,0, 0,0,0, 0,0,0,
            0,0,0, 0,5,0, 4,0,7,
            0,0,8, 0,0,0, 3,0,0,
            0,0,1, 0,9,0, 0,0,0,
            3,0,0, 4,0,0, 2,0,0,
            0,5,0, 1,0,0, 0,0,0,
            0,0,0, 8,0,6, 0,0,0
        )
        .withStacklessAlgo()
        .build();
solver.solve();
```

### 3.3 N-Queens (`forNQueen(int n)`) & Langford Pairs (`forLangFordPair(int n)`)

```java
// Count solutions without storing every board configuration
Solver nQueens = Solver.builder()
        .withoutSolutionStore()
        .maxSolutionCount(Integer.MAX_VALUE)
        .forNQueen(12)
        .forAlgorithm()
        .withStacklessAlgo()
        .build();
nQueens.solve();
```

### 3.4 Polyominoes & Pentominoes (`forPentomino()`)

Generates all placements of the 12 free pentominoes on a target board grid:

```java
Solver pentomino = Solver.builder()
        .maxSolutionCount(10)
        .forPentomino()
        .forAlgorithm()
        .withStacklessAlgo()
        .build();
pentomino.solve();
```

---

## 4. Solution Storage & Large Search Spaces

Located in `com.radu.dlx.io.storer`:

| Class | Use Case |
| :--- | :--- |
| `CountingStorer` | Selected via `.withoutSolutionStore()`. Counts solutions with zero storage overhead. |
| `InMemoryStorer` | Stores solution option indices in an in-memory integer buffer. |
| `MemoryMappedFileIntStorer` | Maps backing files into off-heap memory via `FileChannel.MapMode.READ_WRITE` to record hundreds of millions of solutions without GC pressure. |
| `DynamicStorer` | Default when storing is enabled: starts with `InMemoryStorer`, spills over to `MemoryMappedFileIntStorer`, and falls back to `CountingStorer` if disk quota is reached. |

---

## 5. Tracing & DOT Search Tree Visualization

To inspect algorithm execution or render the backtracking tree with Graphviz `dot`:

```java
Solver solver = Solver.builder()
        .withDebug()
        .writeToStdOut()
        .forLangfordPair(3)
        .forAlgorithm()
        .withDotTreePrinter()
        .withStacklessAlgo()
        .build();
solver.solve();
```

---

## 6. Package Structure

```text
dlx-core/src/main/java/com/radu/dlx/
├── Solver.java / SolverConfig.java / SudokuCommand.java
├── algo/       # DancingLinks (Alg X), ColoredDancingLinks (Alg C), MRV & Sharp heuristics
├── struct/     # DancingArray, ColoredDancingArray, static toroidal array builders
├── problem/    # ExactCoveringProblem, Sudoku, NQueen, LangfordPair, Polyomino builders
└── io/
    ├── progress/ # StreamListener, TeeTrackingStream, MemoryAccessCounter
    ├── storer/   # CountingStorer, InMemoryStorer, MemoryMappedFileIntStorer, DynamicStorer
    └── tree/     # SolutionTree, SolutionList, OfIntSolutionTree, DotTreePrinter
```
