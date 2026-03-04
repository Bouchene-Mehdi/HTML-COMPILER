# HTPL-Language-Compiler

A complete compiler implementation for the HTPL language, featuring lexical analysis, syntactical analysis, and symbol table management.

## Overview

This project implements a multi-stage compiler for the HTPL (HTML Template Language) including:

- Lexical analyzer (using Flex)
- Syntactical analyzer (both C implementation and Bison)
- Symbol table management

## Building and Running

### Lexical Analyzer

```bash
flex htpl_lexer.l && gcc lex.yy.c
./a.out test.htpl
```

### C Syntactical Analyzer

```bash
cd analyseur_syntaxique_c
flex htpl_lexer_manual.l && gcc lex.yy.c
gcc analyseur_syntaxique.c -o analyseur
./analyseur input.txt output.txt
```

### Bison Syntactical Analyzer

```bash
bison -d syntaxique.y
flex htpl_lexer.l
gcc -o syntaxique syntaxique.tab.c tableSymboles.c lex.yy.c -lfl
./syntaxique < test.htpl
```

## Project Structure

- `analyseur_lexical/` - Lexical analyzer implementation
- `analyseur_syntaxique_c/` - C-based syntactical analyzer
- `Rapports/` - Documentation and reports
- `tableSymbole.h` / `tableSymboles.c` - Symbol table implementation

## License

This project is provided as-is for educational purposes.
