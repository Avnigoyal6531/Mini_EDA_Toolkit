# Mini EDA Toolkit

Mini EDA Toolkit is a command-line C program that reads a simple gate-level Verilog netlist and prints a set of introductory digital design analyses. It is intended as a small educational project, not as a replacement for production synthesis, timing, or physical-design tools.

## Features

- Parses a limited, line-oriented subset of gate-level Verilog.
- Applies basic Boolean logic optimizations and reports the changes.
- Builds and prints an abstract syntax tree (AST) and a gate connectivity graph.
- Checks for unconnected gate outputs.
- Prints depth-first and breadth-first graph traversals and a topological ordering.
- Estimates gate arrival times, required times, slack, and a critical path for an acyclic graph.
- Estimates dynamic power per gate using `P = activity × capacitance × voltage² × frequency`.
- Writes a power summary to `power_report.csv` in the current working directory.

## Requirements

- A C compiler such as GCC.
- GNU Make to use the included `Makefile` (optional if you compile with GCC directly).

## Build

From the repository root, run:

```sh
make
```

This builds the executable named `eda.exe`. To compile directly with GCC without Make:

```sh
gcc -Wall -Wextra -Iinclude -o eda.exe \
  src/main.c src/parser.c src/graph.c src/ast.c \
  src/sta.c src/drc.c src/optimizer.c src/power.c
```

On Windows, use a GCC environment such as MinGW and its make command (often `mingw32-make`) if GNU Make is not available as `make`.

## Run

Pass one Verilog input file as the command-line argument. For example:

```sh
./eda.exe input/test_gates.v
```

In Windows Command Prompt or PowerShell:

```powershell
.\eda.exe input\test_gates.v
```

The program prints the parse, optimization, AST, graph, DRC, traversal, timing, and power reports to the terminal. It also creates or overwrites `power_report.csv` in the directory from which the program was run.

Example netlists are in [`input/`](input/), including `test_gates.v`, `AND_GATE.v`, and several focused optimization and DRC examples.

## Input format and limitations

The parser is intentionally small and reads the netlist one line at a time. It recognizes module declarations, simple scalar `input` and `output` declarations, and gate primitive instances for AND, OR, XOR, NAND, NOR, XNOR, and NOT. Use one declaration or gate instance per line, in a form such as:

```verilog
module example(a, b, y);
input a;
input b;
output y;
wire n1;
and G1(n1, a, b);
not G2(y, n1);
endmodule
```

This is not a general Verilog parser. Constructs such as vector or bus declarations, behavioral `always` blocks, expressions, and multi-line statements are outside the supported input subset. Keep designs within the fixed capacities defined in the headers (including up to 64 gates and 32 input or output ports).

The timing and power values are illustrative estimates based on fixed gate delays and fixed activity, capacitance, voltage, and frequency values in the current implementation. They are not derived from a technology library or user-supplied constraints. The DRC implementation currently checks unconnected gate outputs; its other violation types are not implemented. Graph traversals start at the first gate, so disconnected portions of a design may not appear in DFS/BFS output.

## Clean build files

```sh
make clean
```

## Repository contents

- `src/` — C implementation of the parser, optimizer, graph, DRC, timing, AST, and power modules.
- `include/` — module headers and fixed-capacity data structures.
- `input/` — sample gate-level Verilog files.
- `Makefile` — build and clean targets.
- `power_report.csv` — sample power report; running the executable from the repository root replaces it.