# `dlx`: High-Speed Java Dancing Links Solver (Algorithm X & Algorithm C)

**Solve exact-cover, scheduling, and constraint puzzles 50x to 100x faster in Java without running out of heap memory.**

`dlx` is a high-throughput Java implementation of Donald E. Knuth's **Dancing Links** algorithms (**Algorithm X** for exact cover[^exact-cover] and **Algorithm C** for colored exact cover[^colored-cover]), based on *The Art of Computer Programming, Volume 4B, Fascicle 5c*.

![dlx Architecture and Customer Journeys](docs/assets/overview.png)

---

## Why Use `dlx`? (What Problem Does It Solve?)

Standard Java implementations of Dancing Links create millions of small `Node` objects connected by object references. On large combinatorial problems, that approach hits three walls:

1. **Pointer chasing slows down CPU caches**: Compared to textbook Java implementations that allocate millions of heap `Node` objects with four object references per cell, `dlx` packs the entire toroidal doubly-linked matrix into flat primitive `int[]` arrays (`DancingArray`, `ColoredDancingArray`), delivering **50x to 100x higher throughput** than object-node Java solvers.
2. **Deep search trees trigger `StackOverflowError`**: Recursive backtracking crashes on deep constraint problems. `dlx` uses a stackless, iterative integer choice stack (`withStacklessAlgo()`) that never overflows the call stack.
3. **Storing millions of solutions crashes the JVM with `OutOfMemoryError`**: When enumerating huge solution spaces, `DynamicStorer` starts in fast RAM, automatically spills to off-heap memory-mapped disk files (`MemoryMappedFileIntStorer`), and switches to zero-allocation counting once your disk cap is reached.

![How dlx Achieves 50x-100x Faster Exact Cover & Billions of Solutions](docs/assets/mechanics.png)

---

## Start in 2 Minutes

Requires **JDK 11+** (uses the bundled `./gradlew` wrapper—no global Gradle install needed).

```bash
# 1. Build and run the JUnit 5 verification suite
./gradlew build

# 2. Solve an 81-character Sudoku puzzle from the command line (0 = empty cell)
./gradlew run <<< 000000013000700060000509000000400900106000000000000200740000050080000400000010000
```

---

## Adapt to Your Use Case (Customer Journeys)

<details open>
<summary><b>1. Application Developers -- Solve Custom Constraint & Scheduling Problems</b></summary>

- **Who this is for**: Engineers modeling timetabling, resource allocation, or configuration constraints as exact cover problems.
- **How to use it**: Use the fluent `Solver.builder()` API to add options (rows) and items (columns) in a few lines of Java:

```java
import com.radu.dlx.Solver;
import java.util.List;
import java.util.stream.Collectors;

Solver solver = Solver.builder()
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
</details>

<details>
<summary><b>2. Combinatorial Researchers -- Enumerate Billions of Solutions (Sudoku, N-Queens, Pentominoes)</b></summary>

- **Who this is for**: Researchers and puzzle designers enumerating massive search spaces without JVM garbage-collection pauses.
- **How to use it**: Use the built-in generators (`forLangFordPair(n)`, `SudokuBoardBuilder`, `NQueenProblem`, `PentominoGenerator`) paired with `DynamicStorer` or `MemoryMappedFileIntStorer`:

```java
Solver langford = Solver.builder()
        .maxSolutionCount(10)
        .forLangFordPair(3)
        .forAlgorithm()
        .withStacklessAlgo()
        .build();
langford.solve();
```
</details>

<details>
<summary><b>3. Educators & Algorithm Analysts -- Visualize Search Trees & Count Knuth "Mems"</b></summary>

- **Who this is for**: Computer science instructors and algorithm engineers comparing branching heuristics (`MinimumReachableValueHeuristic`, `SharpPreferenceHeuristic`, `MinimumRandomizedHeuristic`).
- **How to use it**: Attach `MemoryAccessCounter` to measure exact memory accesses (*mems*, just like in Knuth's TAOCP) and `DotTreePrinter` to export the backtracking search tree to Graphviz DOT format.
</details>

---

## Documentation & Deep Dive

See [**`USER_GUIDE.md`**](USER_GUIDE.md) for colored exact cover (`Algorithm C`) examples, custom heuristics, Graphviz DOT tree export, and off-heap memory-mapped storage configuration.

[^exact-cover]: **Exact Cover (Algorithm X)**: Given a collection of subsets (options) over a set of items, choose a combination of subsets so that every primary item appears in **exactly one** chosen subset.
[^colored-cover]: **Colored Exact Cover (Algorithm C)**: An extension of exact cover where secondary items can be assigned a "color" (`item:color`), allowing multiple chosen options to touch the same secondary item as long as they agree on its color.
