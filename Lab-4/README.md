# Lab 4 – Arithmetic Expression Evaluator Using Flex and Bison

## Experiment Title

Arithmetic Expression Evaluator using Flex and Bison

---

## Aim

To design and implement an Arithmetic Expression Evaluator using **Flex** and **Bison** that can:

- Parse arithmetic expressions.
- Evaluate integer expressions.
- Support addition (+), subtraction (-), multiplication (*), and division (/).
- Handle parentheses correctly.
- Detect syntax errors.
- Handle division-by-zero errors safely.

---

## Objective

The objective of this experiment is to understand the working of **Lexical Analysis** and **Syntax Analysis** by implementing a calculator using Flex and Bison. The lexical analyzer identifies tokens from the input, while the parser checks the syntax according to grammar rules and evaluates the expression.

---

## Software Requirements

- Visual Studio Code
- Flex
- Bison
- GCC Compiler
- Linux/macOS Terminal or Windows MinGW/MSYS2

---

## Theory

A compiler performs lexical analysis and syntax analysis before executing or translating a program.

### Flex

Flex (Fast Lexical Analyzer Generator) is used to generate a **lexical analyzer**. It scans the input character by character and converts it into meaningful tokens such as:

- Numbers
- Operators
- Parentheses

For example:

Input:

```
12+5
```

Tokens generated:

```
NUMBER(12)
+
NUMBER(5)
```

Flex does not evaluate expressions; it only recognizes patterns and returns tokens to the parser.

---

### Bison

Bison is a **parser generator** that receives tokens from Flex and checks whether they follow the grammar rules.

It also performs semantic actions like:

- Addition
- Subtraction
- Multiplication
- Division
- Parentheses evaluation

Bison automatically respects operator precedence using grammar rules.

---

## Working

1. The user enters an arithmetic expression.
2. Flex scans the input and generates tokens.
3. Bison receives these tokens.
4. Bison checks whether the expression is syntactically correct.
5. If valid, Bison evaluates the expression.
6. The final result is displayed.
7. Errors such as division by zero or invalid syntax are reported.

---

## Program Structure

### Flex File (y.l)

The Flex program performs lexical analysis by:

- Recognizing integer numbers.
- Ignoring spaces and tabs.
- Returning arithmetic operators.
- Returning parentheses.
- Passing newline characters to the parser.
- Reporting unknown characters.

---

### Bison File (y.y)

The Bison program:

- Defines grammar rules.
- Evaluates arithmetic expressions.
- Implements operator precedence.
- Handles parentheses.
- Detects division by zero.
- Prints the evaluated result.

---

## Grammar Used

```
expr
    : expr '+' term
    | expr '-' term
    | term
    ;

term
    : term '*' factor
    | term '/' factor
    | factor
    ;

factor
    : '(' expr ')'
    | NUMBER
    ;
```

---

## Compilation Steps

Generate the parser:

```bash
bison -d y.y
```

Generate the lexical analyzer:

```bash
flex y.l
```

Compile the generated files:

```bash
gcc -o result y.tab.c lex.yy.c
```

Run the program:

Linux/macOS

```bash
./result
```

Windows

```bash
result.exe
```

---

## Sample Input and Output

### Example 1

Input

```
2+3*4
```

Output

```
Result = 14
```

---

### Example 2

Input

```
(1+2)*(3+4)
```

Output

```
Result = 21
```

---

### Example 3

Input

```
10/0
```

Output

```
Error: Division by zero
Result = 0
```

---

## Features

- Supports integer arithmetic.
- Supports parentheses.
- Implements operator precedence.
- Performs lexical and syntax analysis.
- Detects syntax errors.
- Handles division by zero safely.
- Interactive command-line calculator.

---

## Learning Outcomes

After completing this experiment, the following concepts were understood:

- Working of Flex as a lexical analyzer.
- Working of Bison as a parser generator.
- Token generation using lexical rules.
- Grammar implementation using context-free grammar.
- Expression evaluation using semantic actions.
- Operator precedence and associativity.
- Error handling during parsing.

---

## Conclusion

The Arithmetic Expression Evaluator was successfully implemented using Flex and Bison. Flex was used to tokenize the input, while Bison parsed the tokens according to the grammar rules and evaluated arithmetic expressions. The program correctly handled operator precedence, parentheses, syntax errors, and division-by-zero conditions, demonstrating the interaction between lexical analysis and syntax analysis in compiler design.

---

## Author

**Name:** ____________________

**Roll No.:** ____________________

**Course:** Compiler Design Laboratory

**Experiment No.:** 4