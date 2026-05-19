# LSH - A Simple Unix Shell

A minimalist command-line shell written in C that implements the core Read-Eval-Print Loop (REPL) and basic process management. 

This project was built as a learning exercise following **Stephen Brennan's** tutorial, *"Write a Shell in C"*, with minor adaptations by Filipe Cintra.

---

## Features

* **REPL Lifecycle:** Continuous loop that reads, parses, and executes commands.
* **Dynamic Memory:** Runtime allocation for handling arbitrarily long user inputs and arguments.
* **Process Spawning:** Uses POSIX system calls (`fork`, `execvp`, `waitpid`) to launch and manage system binaries.
* **Built-in Commands:** Native support for `cd`, `help`, and `exit`.

---

## Getting Started

### Compilation

Compile the source code using `gcc`:

```bash
gcc -o lsh main.c