<img src="images/banner.svg" width="100%" alt="C Compiler Front End: splits code into tokens and checks its syntax, written from scratch in C">

<p align="center">
<a href="#see-it-work"><img src="images/btn-demo.svg" height="38" alt="See it work"></a>
<a href="#how-it-works"><img src="images/btn-how.svg" height="38" alt="How it works"></a>
<a href="#run-it-yourself"><img src="images/btn-run.svg" height="38" alt="Run it yourself"></a>
<a href="CT.c"><img src="images/btn-code.svg" height="38" alt="Open the code"></a>
</p>

This program does the first two stages of a compiler. It reads code written in a small C-like language, splits it into tokens, and checks that the syntax is correct. If something is wrong, it tells you what and on which line.

## See it work

<img src="images/demo.svg" width="100%" alt="Two real runs: a correct program prints its tokens, and a program with a missing semicolon prints the error">

Both are real runs. The first file is [`7.c`](7.c). The second one has a missing `;`, and the program reports it at the next token, on line 5.

## How it works

<img src="images/how-it-works.svg" width="100%" alt="Code goes into the lexical analyzer, becomes tokens, then the syntax analyzer checks them rule by rule">

### 1. Lexical analyzer

It goes through the text one character at a time, using a state machine that I first drew by hand:

<p align="center"><img src="CT_draw.jpeg" width="80%" alt="Hand-drawn state machine of the lexical analyzer"></p>

It recognises:

- **Keywords:** `int` `double` `char` `void` `struct` `if` `else` `while` `for` `break` `return`
- **Numbers:** decimal, octal (`014`), hexadecimal (`0xc`) and real numbers with exponents (`20E-1`)
- **Text:** characters and strings, with escapes such as `\n` and `\"`
- **Operators, brackets and separators**
- **Comments:** `//` and `/* */`, which are skipped

### 2. Syntax analyzer

A recursive descent parser: every grammar rule is one C function, with the rule written above it in a comment. Left recursion is removed by hand, for example:

```text
exprAdd:  exprMul exprAdd1
exprAdd1: ( ADD | SUB ) exprMul exprAdd1
```

It checks structs, variables, arrays, functions, `if`/`else`, `while`, `for`, `break`, `return` and full expressions, including operator priority, casts, function calls, array indexes and struct fields.

## Run it yourself

You need Linux and GCC.

```bash
git clone https://github.com/AD-Costut/Compilation-Techniques-Project.git
cd Compilation-Techniques-Project
gcc -w CT.c -o ct
./ct 7.c
```

With GCC 14 or newer, add `-fpermissive` to the `gcc` command.

The files `0.c` to `9.c` are example programs, from a one-line "hello" to arrays, structs and loops.

## Project structure

| File | What it is |
|---|---|
| `CT.c` | The whole program: lexical and syntax analyzer |
| `0.c` – `9.c` | Example programs to analyze |
| `CT_draw.jpeg` | The state machine drawing |

*Made for the Compilation Techniques course, following the [course material](https://web.archive.org/web/20201013084641/https://sites.google.com/site/razvanaciu/compilation-techniques).*
