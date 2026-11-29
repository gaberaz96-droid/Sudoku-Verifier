[README (3).md](https://github.com/user-attachments/files/35572401/README.3.md)
# Sudoku Verifier

A Java 21 command-line application that validates a 9×9 Sudoku board and reports duplicate values in rows, columns, and 3×3 subgrids. The project demonstrates and compares three verification strategies: sequential execution, a three-thread approach, and a 27-thread approach.

## Overview

The application reads a Sudoku board from a CSV file, selects a verification strategy, checks all Sudoku constraints, and prints whether the board is `VALID` or `INVALID`. If duplicates are found, it reports the affected region, duplicated number, and its position or positions within that region.

This repository is focused on **validation**, not solving Sudoku puzzles.

## Features

- Read a 9×9 Sudoku board from a comma-separated CSV file.
- Validate all nine rows.
- Validate all nine columns.
- Validate all nine 3×3 boxes.
- Detect and report repeated values and their positions.
- Choose between three execution modes:
  - `0`: sequential validation.
  - `3`: three worker threads (rows, columns, and boxes handled by separate threads).
  - `27`: 27 worker threads (one worker for each row, column, and box).
- Use a common `Verifier` interface and `VerifierFactory` to select the implementation.
- Include UML class and sequence diagrams documenting the design.

## Technology stack

- Java 21
- Java standard I/O and collections APIs
- Java concurrency (`Thread`, `Runnable`, and `join`)
- Apache Ant project structure generated for NetBeans
- CSV input

No third-party Java library is declared in the project classpath.

## Project structure

```text
Sudoku-Verifier/
├── 1.csv
├── ClassDiagramSoduko.drawio
├── class Diagram for sudoko.drawio
├── class Diagram v4.drawio
├── sequence.drawio
├── sequenceDiagramSoduko.drawio
└── SudokuVerifier/
    ├── build.xml
    ├── manifest.mf
    ├── nbproject/
    └── src/
        └── sudokuverifier/
            ├── SudokuVerifier.java
            ├── SudokuBoard.java
            ├── Verifier.java
            ├── VerifierFactory.java
            ├── SequentialVerifier.java
            ├── ThreeThreadVerifier.java
            ├── TwentySevenThreadVerifier.java
            ├── Worker.java
            ├── RowChecker.java
            ├── ColumnChecker.java
            ├── BoxChecker.java
            ├── VerificationResult.java
            └── DuplicateReport.java
```

### Main components

| Component | Responsibility |
|---|---|
| `SudokuVerifier` | Command-line entry point; reads arguments, loads the board, selects a verifier, and prints the result. |
| `SudokuBoard` | Loads the 9×9 integer grid from a CSV file. |
| `Verifier` | Common interface exposing `verify()`. |
| `VerifierFactory` | Creates the requested verifier for mode `0`, `3`, or `27`. |
| `SequentialVerifier` | Checks rows, columns, and boxes sequentially. |
| `ThreeThreadVerifier` | Runs row, column, and box validation groups in three threads. |
| `TwentySevenThreadVerifier` | Creates 27 threads, one for each row, column, and box. |
| `Worker` | Base class for validation tasks; implements `Runnable`. |
| `RowChecker` | Finds repeated values in one row. |
| `ColumnChecker` | Finds repeated values in one column. |
| `BoxChecker` | Finds repeated values in one 3×3 box. |
| `VerificationResult` | Collects duplicate reports and determines whether the board passed validation. |
| `DuplicateReport` | Stores the region type, region number, repeated value, and positions. |

## Requirements

- JDK 21 or later.
- A terminal or an IDE such as Apache NetBeans.
- Apache Ant if you want to build using the included `build.xml`.

Check your Java installation:

```bash
java -version
javac -version
```

## Input format

The input file must contain nine rows, each with nine comma-separated integer values. Values are expected to be in the Sudoku range `1` through `9`.

Example:

```csv
5,3,4,6,7,8,9,1,2
6,7,2,1,9,5,3,4,8
1,9,8,3,4,2,5,6,7
8,5,9,7,6,1,4,2,3
4,2,6,8,5,3,7,9,1
7,1,3,9,2,4,8,5,6
9,6,1,5,3,7,2,8,4
2,8,7,4,1,9,6,3,5
3,4,5,2,8,6,1,7,9
```

The repository includes `1.csv` as a sample input.

## Build and run

### Option 1: NetBeans

1. Open the `SudokuVerifier` directory as an existing NetBeans Java project.
2. Ensure the project is using JDK 21.
3. Clean and build the project.
4. Run the project and supply the CSV path and mode as program arguments.

### Option 2: Command line with Ant

From the `SudokuVerifier` directory:

```bash
ant clean
ant jar
```

The configured output JAR is `dist/SudokuVerifier.jar`.

Run it with:

```bash
java -jar dist/SudokuVerifier.jar ../1.csv 0
```

Choose the execution mode:

```bash
java -jar dist/SudokuVerifier.jar ../1.csv 0
java -jar dist/SudokuVerifier.jar ../1.csv 3
java -jar dist/SudokuVerifier.jar ../1.csv 27
```

The program expects exactly two arguments:

```text
java -jar SudokuVerifier.jar <file.csv> <mode>
```

- `<file.csv>`: path to the 9×9 CSV input.
- `<mode>`: `0`, `3`, or `27`.

If the number of arguments is incorrect, the program prints the usage line. An unsupported mode is rejected by `VerifierFactory`.

## Output

For a board with no duplicate values in any checked row, column, or box:

```text
VALID
```

For an invalid board:

```text
INVALID
ROW 1, #5, [1, 4]
COL 3, #7, [2, 8]
BOX 1, #5, [1, 7]
```

The exact duplicate reports depend on the input board. Positions are expressed relative to the reported region.

## Verification strategies

| Mode | Implementation | Execution model |
|---|---|---|
| `0` | `SequentialVerifier` | Runs all row, column, and box checks sequentially. |
| `3` | `ThreeThreadVerifier` | Starts three threads, each responsible for one category of checks. |
| `27` | `TwentySevenThreadVerifier` | Starts 27 threads: 9 row checks, 9 column checks, and 9 box checks. |

These modes provide a basis for studying concurrency and comparing different task decomposition strategies. The repository does not include a dedicated benchmark harness, so performance conclusions should be measured separately under controlled conditions.

## Design documentation

The repository includes editable diagrams in draw.io format:

- Class diagrams: `.drawio` files.
- Sequence diagrams: `.drawio` files.

Open them with [diagrams.net](https://app.diagrams.net/) to inspect or edit the system design.

## Current scope and limitations

- The application validates Sudoku constraints; it does not generate or solve puzzles.
- The CSV loader is designed around a 9×9 comma-separated grid. It does not provide a comprehensive validation layer for malformed dimensions or out-of-range values.
- The parallel modes are implemented for learning and comparison; the fastest mode depends on the machine and workload.
- The three-thread implementation groups checks by category; the 27-thread implementation creates an individual thread for each region.
- The sample CSV represents a completed valid board.

## Possible future improvements

- Validate CSV dimensions and values before starting verification.
- Add automated unit tests for valid boards, row duplicates, column duplicates, and box duplicates.
- Add benchmark measurements for all three modes.
- Use an executor service or a bounded thread pool for scalable concurrency.
- Improve interruption handling and concurrent result collection.
- Support configurable input paths and clearer error messages.

## License

No license file is included in the supplied project. Add a `LICENSE` file before granting permissions for reuse.

## Author

Developed as a Java programming/concurrency project. Update this section with the repository owner's preferred name, profile, and contact links.
