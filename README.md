# Source-to-HTML-Converter
A C program that converts C source code into an HTML file with syntax highlighting

## Overview
The Source-to-HTML Converter is a C-based project that converts C source code into an HTML file with syntax highlighting.

It reads a C source file, identifies different elements of the code, such as keywords, identifiers, comments, strings, character literals, and numeric constants, and applies different colors to them in the generated HTML file.

## Features
- Reads C source files using file handling.
- Identifies C keywords and identifiers.
- Highlights preprocessor directives.
- Highlights single-line and multi-line comments.
- Highlights string and character literals.
- Identifies numeric constants and operators.
- Generates an HTML file with colored source code.
- Preserves spaces and line breaks in the generated output.

## Technologies Used
- Programming Language: C
- Concepts: File Handling, Strings, Character Handling, Functions, Command-Line Arguments
- HTML and CSS for displaying highlighted source code.

## Project Structure
```text
Source-to-HTML-Converter/
│
├── sourcetohtml.c
├── sample.c
└── README.md
```

## Compilation
Compile the program using GCC:

```bash
gcc sourcetohtml.c -o sourcetohtml
```

## Execution
Run the program by passing the C source filename as a command-line argument:

```bash
./sourcetohtml sample.c
```

## Output
The program generates an HTML file with the `.html` extension.

For example:

```text
Input  : sample.c
Output : sample.c.html
```

Open the generated HTML file in a web browser to view the source code with syntax highlighting.

## Concepts Learned
- File operations using `fopen()`, `fgetc()`, and `fclose()`.
- Command-line arguments using `argc` and `argv`.
- String handling using `strcmp()` and `strchr()`.
- Character handling using functions such as `isalpha()`, `isdigit()`, and `isalnum()`.
- Identifying C keywords and different types of tokens.
- Generating HTML output using file operations.

## Author
**Ardra S. Mohan**

Electrical and Electronics Engineering
