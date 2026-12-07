# Basic Language Translator (IS-913 Compilers)

![Python](https://img.shields.io/badge/python-3.8%2B-blue)
![Lark](https://img.shields.io/badge/parser-Lark%20LALR-informational)
![Graphviz](https://img.shields.io/badge/graphs-NetworkX%20%2B%20Graphviz-orange)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

A Python CLI translator for a custom `.lng` mini-language that performs lexical token validation, LALR(1) context-free parsing, semantic evaluation, and graphical parse-tree rendering. It pairs a regex-based lexer and a Lark grammar/transformer with an in-memory symbol table and a Graphviz-backed tree visualizer.

> University team coursework (Group #4) — UNAH IS-913 Compiler Design (III PAC, 2021). Kept as an academic archive without modifying the original source code.

![Graphical parse tree generated from index.lng](Img/GraphTree.png)

## Overview

This project implements the front-end stages of a basic compiler/interpreter in Python for a compact expression language where statements end with `$` and output values with `pantalla`. Given a plain-text `.lng` file and a CLI flag, the program validates tokens line by line, builds a syntax tree from a context-free grammar using Lark's LALR(1) parser, and can display the token table, evaluate the program via a semantic transformer, print the indented parse tree, or render the tree as a directed graph image.

## Features

- **Lexical analysis (`--symbols-table`)**: Splits source files line by line, classifies whitespace-separated tokens across eight regex rules (identifiers, single-quoted strings, integer/decimal numbers, `=`, `$`, arithmetic `+ - * /`, repetition `#`, and concatenation `:`), halts with the offending line number on unknown tokens, and prints a formatted `tabulate` table.
- **LALR(1) syntax parsing (`--syntactic-tree`)**: Parses `.lng` source against an unambiguous context-free grammar in Lark with standard arithmetic precedence (`*`, `/` over `+`, `-`), unary negation, and parenthesized atoms, printing the indented parse tree via Lark's `.pretty()`.
- **Semantic evaluation (`--grammar-translation`)**: Walks the parse tree with a `lark.Transformer` (`Semantic`) backed by a dictionary symbol table (`self.variables`) to evaluate floating-point arithmetic, variable assignments, space-separated string concatenation (`varA : varB`), string repetition (`# n * 'text'`), and `pantalla` print statements.
- **Parse-tree graphing (`--graph-tree`)**: Converts the indented parse tree into a `networkx.DiGraph`, computes a hierarchical `dot` layout via Graphviz (`networkx.drawing.nx_pydot.graphviz_layout`), renders the graph with Matplotlib, and displays the PNG with Pillow.

## Architecture

```mermaid
flowchart LR
    SRC["Source file (.lng)<br/>Reader.py"] --> LEX["Lexer (tokens)<br/>LexicalAnalyzer.py"]
    LEX -->|--symbols-table| TOK["Token table<br/>tabulate grid"]
    LEX --> PARSE["Parser (grammar / parse tree)<br/>SyntacticAnalyzer.py + Grammar.py<br/>Lark LALR"]
    PARSE -->|--syntactic-tree| PTREE["Indented parse tree<br/>Lark pretty output"]
    PARSE -->|--grammar-translation| SEM["Semantic analysis (symbol table)<br/>SemanticAnalyzer.py<br/>variables dict"]
    SEM --> OUT["Console output<br/>pantalla statements"]
    PARSE -->|--graph-tree| GRAPH["Graph output (Graphviz / pygraphviz)<br/>GraphTree.py<br/>NetworkX + Matplotlib + Pillow"]
    GRAPH --> IMG["Parse-tree image<br/>Img/GraphTree.png"]
```

| Component | File | Responsibility |
|---|---|---|
| **CLI entry point** | `main.py` | Dispatches `--symbols-table`, `--grammar-translation`, `--syntactic-tree`, and `--graph-tree`; formats tree lines before graphing. |
| **Source reader** | `Core/Reader/Reader.py` | Validates the 2-argument CLI invocation (`<file> <command>`) and loads the source file text. |
| **Lexical analyzer** | `Core/Analyzers/LexicalAnalyzer.py` | Tokenizes lines by whitespace, categorizes tokens with regular expressions, and reports unknown tokens with line numbers. |
| **Context-free grammar** | `Core/Analyzers/Grammar.py` | Defines the Lark EBNF grammar for assignments, `pantalla` prints, arithmetic precedence, string concatenation (`:`), and repetition (`#`). |
| **Syntactic analyzer** | `Core/Analyzers/SyntacticAnalyzer.py` | Instantiates `Lark(grammar, parser="lalr")` to run the semantic transformer or emit `.pretty()` parse trees. |
| **Semantic analyzer** | `Core/Analyzers/SemanticAnalyzer.py` | Implements `lark.Transformer` rules and an in-memory symbol table (`self.variables`) to evaluate expressions and print results. |
| **Tree graph renderer** | `Core/Graph/GraphTree.py` | Builds a `networkx.DiGraph` from the indented parse tree, lays it out with Graphviz `dot`, and saves/opens the rendered PNG. |

## Tech stack

| Layer | Technology |
|---|---|
| Language | Python 3 |
| Parsing & AST transformation | [Lark](https://lark-parser.readthedocs.io/en/stable/) (`LALR` parser + `Transformer`) |
| Lexical scanning | Python standard library (`re`) |
| Console tables | [tabulate](https://pypi.org/project/tabulate/) |
| Graph modeling & layout | [NetworkX](https://networkx.org/documentation/stable/), Graphviz (`pydot` via `nx_pydot`, plus `pygraphviz` in original setup) |
| Image rendering & viewing | [Matplotlib](https://matplotlib.org/), [Pillow](https://python-pillow.org/) (`PIL`) |

## Getting started

### Prerequisites

- Python 3.8+ and `pip`
- System [Graphviz](https://graphviz.org/) (`dot` binary on `PATH`) for `--graph-tree`

### Installation

```bash
git clone https://github.com/benedetto597/IS913-0900-Diseno-Compiladores.git
cd IS913-0900-Diseno-Compiladores
python3 -m venv .venv
source .venv/bin/activate          # Windows (PowerShell): .\.venv\Scripts\Activate.ps1
pip install lark tabulate networkx pydot matplotlib pillow
```

> **Note on Graphviz & `--graph-tree`:** On Debian/Ubuntu, install system Graphviz with `sudo apt-get install graphviz` (and `pygraphviz` if needed). Also note that `Core/Graph/GraphTree.py` (lines 118–119) saves and opens `GraphTree.png` using a hardcoded absolute Linux path from the original development machine; update those two lines to a local path (such as `Img/GraphTree.png`) before running `--graph-tree`.

### Running the CLI

All commands follow the structure `python3 main.py <source_file> <command>` (on Windows, use `py main.py ...` or `python main.py ...`):

```bash
# 1. Print the lexical token table
python3 main.py index.lng --symbols-table

# 2. Parse and execute the program (semantic translation)
python3 main.py index.lng --grammar-translation

# 3. Print the indented LALR parse tree to the console
python3 main.py index.lng --syntactic-tree

# 4. Render the parse tree as a Graphviz PNG image
python3 main.py index.lng --graph-tree
```

## Usage & examples

Because `LexicalAnalyzer` splits each line on whitespace, tokens (including operators and the `$` terminator) must be space-separated, and string literals use single quotes without internal spaces.

### Small example input (from [index.lng](index.lng))

```text
sum = 1.4 + 3 $
Repetition = # 4 * 'GOOL' $
pantalla sum $
pantalla Repetition $
```

### Resulting tokens (`LexicalAnalyzer`)

Running `Core/Analyzers/LexicalAnalyzer.py` on the 4-line excerpt above produces 19 tokens (printed as a `fancy_grid` table by `--symbols-table`):

```text
Linea | Token      | Descripcion
------+------------+------------------------------------
1     | sum        | Identificador de usuario
1     | =          | Operador de asignacion
1     | 1.4        | Identificador de Numero
1     | +          | Operador Aritmetico
1     | 3          | Identificador de Numero
1     | $          | Identificador de fin de instruccion
2     | Repetition | Identificador de usuario
2     | =          | Operador de asignacion
2     | #          | Operador de repeticion
2     | 4          | Identificador de Numero
2     | *          | Operador Aritmetico
2     | 'GOOL'     | Identificador de cadena
2     | $          | Identificador de fin de instruccion
3     | pantalla   | Identificador de usuario
3     | sum        | Identificador de usuario
3     | $          | Identificador de fin de instruccion
4     | pantalla   | Identificador de usuario
4     | Repetition | Identificador de usuario
4     | $          | Identificador de fin de instruccion
```

Evaluating the same 4 lines with `--grammar-translation` prints:

```text
4.4
GOOLGOOLGOOLGOOL
```

### Console parse-tree output

Alongside the Graphviz diagram shown at the top (`Img/GraphTree.png`), `--syntactic-tree` prints Lark's indented tree structure to the terminal (screenshot below captured from an earlier sample `.lng` revision):

![Console indented parse-tree output](Img/Tree.png)

## Project structure

```text
.
├── main.py                              # CLI entry point dispatching the four analysis commands
├── index.lng                            # Sample input program (arithmetic, strings, repetition, prints)
├── Core/
│   ├── Reader/
│   │   └── Reader.py                    # CLI argument and plain-text .lng file loader
│   ├── Analyzers/
│   │   ├── Grammar.py                   # Lark EBNF context-free grammar definition
│   │   ├── LexicalAnalyzer.py           # Regex-based line tokenizer and error locator
│   │   ├── SyntacticAnalyzer.py         # Lark LALR(1) parser wrapper and pretty-tree output
│   │   └── SemanticAnalyzer.py          # Lark Transformer evaluator and in-memory symbol table
│   └── Graph/
│       └── GraphTree.py                 # NetworkX + Graphviz/Matplotlib parse-tree renderer
├── Img/
│   ├── GraphTree.png                    # Rendered parse-tree graph for index.lng
│   └── Tree.png                         # Console parse-tree capture (plus legacy output screenshots)
└── LICENSE                              # MIT license
```

## Roadmap

What I would improve if revisiting this project:

- Replace the hardcoded output path in `Core/Graph/GraphTree.py` with a relative path or CLI `--output` flag and add a `requirements.txt` / `pyproject.toml`.
- Move lexical tokenization to regex scanning without whitespace splitting so multi-word strings and tight expressions like `1+2` work cleanly.
- Add `pytest` unit tests covering valid programs, operator precedence, and lexical/syntax error reporting.
- Support richer language constructs (conditionals, loops, type checking, and meaningful semantic error messages for undefined variables).

## License

[MIT](LICENSE) © 2021 Edgar Benedetto and contributors
