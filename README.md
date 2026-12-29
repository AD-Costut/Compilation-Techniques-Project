# C Compiler Front End

**The first two stages of a compiler, written from scratch in C.** It reads a program written in a small C-like language, splits it into tokens, and checks that the syntax is correct. If something is wrong, it tells you what and on which line.

No parser generators, just about 1,400 lines of C.

## See it work

A correct program, [`7.c`](7.c):

```c
void main()
{
	double	r,pi;
	pi=3.14;
	put_s("r=");
	r=get_d();
	...
```

```text
1 Identifier main
3 Identifier r
3 Identifier pi
4 Identifier pi
4 float value 3.140000
5 Identifier put_s
5 string r=
...
The syntax is correct!
```

A missing `;` or `)`:

```text
error in line 5: missing ; after expression in statement
```

```text
error in line 3: missing ) after if
```

## How it works

```text
source code  →  lexical analyzer  →  tokens  →  syntax analyzer  →  "The syntax is correct!" or an error
```

### 1. Lexical analyzer

It goes through the text one character at a time, using a state machine that I first drew by hand:

![Hand-drawn state machine of the lexical analyzer](CT_draw.jpeg)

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

## Try it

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
