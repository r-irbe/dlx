# dlx: High-Performance Static-Array Dancing Links (Algorithm X & Algorithm C)

High-throughput Java implementation of Donald E. Knuth's **Dancing Links** algorithms (**Algorithm X** for exact cover and **Algorithm C** for colored exact cover), based on *The Art of Computer Programming, Volume 4B, Fascicle 5c: Dancing Links*.

Unlike standard object-reference Dancing Links libraries, `dlx` represents the toroidal doubly linked matrix in flat primitive integer arrays (`DancingArray`, `ColoredDancingArray`) with stackless backtracking and memory-mapped solution storage (`MemoryMappedFileIntStorer`). This design delivers **50x-100x higher throughput** and minimal heap allocation, capable of enumerating and storing billions of solutions.

---

## Key Features

- **Core Algorithms**:
  - **Algorithm X (`DancingLinks`)**: Exact cover with primary and secondary items.
  - **Algorithm C (`ColoredDancingLinks`)**: Exact cover with colored secondary items (`item:color` purifying constraints).
  - **Stackless Execution**: Explicit integer choice stack eliminating recursion overhead and stack overflow limits.
- **Branching Heuristics (`com.radu.dlx.algo`)**:
  - **MRV (`MinimumReachableValueHeuristic`)**: Selects the primary item with the minimum number of remaining active options.
  - **Sharp Preference (`SharpPreferenceHeuristic`)**: Prioritizes items prefixed with `#` when breaking ties under MRV.
  - **Minimum Randomized (`MinimumRandomizedHeuristic`)**: Randomized tie-breaking among minimum-degree items.
- **Scalable Solution Storage (`com.radu.dlx.io.storer`)**:
  - `InMemoryStorer`: Fast heap storage for small/medium search spaces.
  - `MemoryMappedFileIntStorer`: Off-heap `MappedByteBuffer` paged storage for multi-gigabyte solution sets.
  - `DynamicStorer`: Automatically transitions from in-memory to memory-mapped disk storage and switches to pure counting once storage limits are reached.
  - `CountingStorer`: Zero-allocation solution counter.
- **Built-in Combinatorial Problem Generators (`com.radu.dlx.problem`)**:
  - **Sudoku (`SudokuBoardBuilder`, `SudokuCommand`)**: 9x9 exact cover reduction.
  - **N-Queens (`NQueenProblem`)**: Primary rank/file items + secondary diagonal items.
  - **Langford Pairs (`LangfordPairBuilder`)**: Pairing $2n$ positions.
  - **Polyominoes & Pentominoes (`PentominoGenerator`, `GenericProblemBuilder`)**: 2D grid tiling with rotation/reflection symmetries.
- **Instrumentation & Search-Tree Inspection**:
  - `TracingAlgoListener` & `MemoryAccessCounter`: Counts memory accesses (mems) in Knuth's style.
  - `DotTreePrinter`: Exports the search tree in Graphviz DOT format.

---

## Prerequisites & Build

- **Java**: JDK 11
- **Build Tool**: Gradle 5.4.1 (or `./gradlew`)

```bash
# Compile and run the JUnit 5 test suite
./gradlew build
```

---

## Quick Start

### 1. Command-Line Sudoku Solver

Pass an 81-character Sudoku string (`0` for empty cells, `1-9` for clues) to standard input:

```bash
./gradlew run <<< 000000013000700060000509000000400900106000000000000200740000050080000400000010000
```

### 2. Solving an Exact Cover Problem via the Fluent API

Look at Knuth's classic 6-option, 7-item exact cover problem from TAOCP 4B:

```java
import com.radu.dlx.Solver;
import java.util.List;
import java.util.stream.Collectors;

Solver solver = Solver.builder()
        .withDebug()
        .writeInfoToLogger()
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

solver.solve();
List<String> solutions = solver.printSolution().collect(Collectors.toList());
// -> ["0:C->E,4:B->G,3:A->D->F"]
```

### 3. Solving Langford Pairs, N-Queens, or Pentominoes

```java
// Langford pairs for n = 3
Solver langford = Solver.builder()
        .maxSolutionCount(10)
        .forLangFordPair(3)
        .forAlgorithm()
        .withStacklessAlgo()
        .build();
langford.solve();
```

See [USER_GUIDE.md](USER_GUIDE.md) for detailed API usage, colored exact cover examples, DOT search tree export, and memory-mapped solution storage configuration.
