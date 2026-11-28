# Compiler Design: Lexer and Parsers in Python

This notebook implements the lexical analysis and syntax analysis parts of a compiler in Python. Each topic has a short theory section followed by the code and sample runs, so the concept and its working can be studied together.

## Topics Covered

| No. | Topic | What the code does | Sample input |
|-----|-------|--------------------|--------------|
| 1 | Lexical Analyzer | Generates tokens using regular expressions, builds a symbol table and reports illegal characters with line and column | A small C-like program |
| 2 | FIRST and FOLLOW Sets | Computes both sets for an expression grammar | Expression grammar |
| 3 | Recursive Descent Parser | Uses one function per non-terminal and prints the call trace | `id+id*id`, `id+*id` |
| 4 | Backtracking Parser | Tries each production and backtracks on failure | `aabb`, `aab` |
| 5 | LL(1) Predictive Parser | Builds the parsing table and traces the stack | `id+id*id` |
| 6 | Shift-Reduce Parser | Reduces whenever a handle is on top, to show why precedence is needed | `id+id*id`, `id+*id` |
| 7 | Operator Precedence Parser | Parses using a precedence relation table | `(id+id)*id` |
| 8 | LR(0) Parser | Builds item sets and the parsing table, then traces the input | `ab` |
| 9 | SLR(1) Parser | Places reduce actions using FOLLOW sets | `ccdd` |
| 10 | CLR(1) Parser | Builds items with one lookahead symbol | `ccdd` |
| 11 | LALR(1) Parser | Merges CLR(1) states that have the same core | `ccdd` |

## Grammars Used

**Expression grammar without left recursion** (Topics 2, 3 and 5)

```
E  -> T E'
E' -> + T E' | ε
T  -> F T'
T' -> * F T' | ε
F  -> ( E ) | id
```

**Backtracking parser**

```
S -> a S b | a b
```

**Ambiguous expression grammar** (Topics 6 and 7)

```
E -> E + E | E * E | ( E ) | id
```

**LR(0) parser**

```
S' -> S
S  -> a A
A  -> b
```

**SLR(1), CLR(1) and LALR(1) parsers**

```
S' -> S
S  -> C C
C  -> c C | d
```

For the last grammar, CLR(1) produces 10 states. LALR(1) merges them into 7 states, which is the same number as SLR(1).

## Requirements

- Python 3
- pandas (used to display the parsing tables)
- `re` (included with Python)

```bash
pip install pandas notebook
```

## How to Run

**Google Colab:** Upload `compiler_updated_(1).ipynb` to Colab and select **Runtime > Run all**.

**Local system:**

```bash
jupyter notebook compiler_updated_(1).ipynb
```

Run the cells in order. The LL(1) parser (Topic 5) uses the grammar and the FIRST and FOLLOW sets from Topic 2, so run the Topic 2 code cell before it.

## Using Your Own Input

Change the string passed to the parser function at the end of a cell. For example:

```python
parse_slr1("cdd")
```

For the lexical analyzer, edit the `source_code` variable.

The input must match the grammar used in that section. In the expression parsers, write identifiers as `id` and do not add spaces, for example `(id+id)*id`.

## Limitations

- The parsers are written for the sample grammars. Changing a grammar may also require changes to the terminals, FIRST or FOLLOW sets, precedence table or reduction rules.
- The SLR(1) FOLLOW sets and the CLR(1) and LALR(1) FIRST sets are entered manually.
- The FIRST set calculation for CLR(1) and LALR(1) does not handle ε-productions.
- The LL(1) and LR table builders do not report conflicts. A later entry can overwrite an earlier one.
- The lexical analyzer supports only a small set of C-like keywords and symbols.
