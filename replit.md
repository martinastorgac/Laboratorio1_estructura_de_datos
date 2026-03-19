# C Data Structures Lab

## Project Overview
An educational C programming lab focused on implementing Abstract Data Types (TDA), specifically Linked Lists (ArrayList) and Stacks. Students implement functions in `exercises.c` and run tests via `bash test.sh`.

## Architecture
- **Language:** C (compiled with gcc -g -Wall -Werror)
- **Build:** Shell script (`test.sh`) compiles and runs tests
- **No frontend or web server** — pure CLI/terminal project

## Key Files
- `exercises.c` — Student implementation file (edit this to complete exercises)
- `arraylist.c` / `arraylist.h` — ArrayList (List) TDA implementation
- `stack.h` — Stack TDA interface (built on ArrayList)
- `test.c` — Test suite with grading logic
- `test.sh` — Automated build, test, and optional GitHub push script
- `log` — Auto-generated log tracking compilation results and scores

## Workflow
- **Run Tests** — runs `bash test.sh` in the console

## System Dependencies
- `gcc` — C compiler (available via Replit runtime path)
- `gdb` — Debugger (installed via Nix)

## Exercises
1. Create a list with integers 1-10
2. Sum all elements in a list
3. Remove all occurrences of a specific element from a list
4. Copy a stack to another stack (preserving order)
5. Check if a string has balanced parentheses

## Scoring
Total: 70 points across 5 exercises
