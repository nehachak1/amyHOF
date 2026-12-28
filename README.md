# Amy Higher-Order Functions

> A compiler extension that adds lambdas, closures and higher-order functions to the Amy language.

```amy
def makeAdder(n: Int(32)): Int(32) => Int(32) :=
  (x: Int(32)) => x + n
end makeAdder

makeAdder(5)(10)
```

## Overview

Amy is a small functional language used to teach compilers at EPFL. Originally, its functions could only be defined at the top level and called by name. This project lets you store them in variables, pass them as arguments, return them and write them anonymously.

The extension covers the whole compiler, so these programs run both in the interpreter and as generated WebAssembly.

## Features

- **Parser:** function types, lambda expressions and application of function values
- **Name analysis:** lambda parameters and captured variables
- **Type checker:** function types and lambda inference
- **Interpreter:** function values that keep their captured environment
- **WebAssembly backend:** closure conversion, lambda lifting and dynamic dispatch

```text
Source → Lexer → Parser → Name analysis → Type checker ─┬→ Interpreter
                                                        └→ Closure conversion → WebAssembly
```

## Tech Stack

Scala 3, sbt, Scallion, WebAssembly, Wasmtime

## How to Run

You need a JDK and [sbt](https://www.scala-sbt.org). The first run builds the compiler.

```bash
git clone https://github.com/nehachak1/AmyHOF.git
cd AmyHOF

bash amyi.sh examples/Factorial.amy     # interpret
bash amytc.sh examples/Factorial.amy    # type-check only
bash amyc.sh examples/Factorial.amy     # compile to WebAssembly, in wasmout/
```

Run the tests with `sbt test`.

## Project Structure

```text
├── src/amyc/
│   ├── parsing/        lexer and parser
│   ├── analyzer/       name analysis and type checking
│   ├── interpreter/
│   ├── codegen/        WebAssembly generation
│   └── wasm/
├── library/            Amy standard library
├── examples/           sample programs
├── test/               test suites
└── report.md           project report
```

## Team

- **Neha Chakraborty:** language front end, including the syntax tree, parser and name analysis
- **Cléa Maisonnier:** type checker and interpreter
- **Martin Zimmer:** WebAssembly backend and closure conversion

## Course Context

Built as the extension lab for **CS-320 Computer Language Processing** at EPFL.
