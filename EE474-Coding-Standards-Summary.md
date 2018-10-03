Here are some highlights from the full [EE474 coding standards](https://class.ece.uw.edu/474/peckol/doc/codeStandard/embeddedSystemsCodingStandard.pdf).

## Summary

- Code order:
```C
// #include ...

// #define for constants

// #define for macros

// typedefs

// typedefs for structs


// function prototypes


// global variables, arrays, and pointers
```

- Use camelCase or snake_case consistently.

- Use [K&R](https://en.wikipedia.org/wiki/Indentation_style#K&R_style) or [Allman](https://en.wikipedia.org/wiki/Indentation_style#Allman_style) indentation consistently.

- Curly brackets are required after every `if` and `else`.

- **void functions must have a `return;`.**

- **No `return` in the middle of a block (i.e. no early returns), except in switch statements.**

- Inline comments must be aligned:
```C
int x = 9;    // initialize x
int y = 91;   // initialize y
int z = 910;  // initialize z
```

- module header:
```C
/****************************************** 
* function name:  
* function inputs: 
* function outputs: 
* function description: 
* author: 
******************************************/ 
```

## Auto-formatting

Auto-formatting with clang can guarantee conformity with at least indentation and aligning trailing comments. Run VSCode's auto-formatting command (Alt-Shift-F) with the following `.clang-format` file in the workspace:
```
AlignTrailingComments: true
AllowShortIfStatementsOnASingleLine: false
BreakBeforeBraces: Attach
MaxEmptyLinesToKeep: 2

UseTab: Never
IndentWidth: 4
IndentCaseLabels: false
ColumnLimit: 120
```