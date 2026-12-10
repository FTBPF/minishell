# Minishell

Minishell is a small Unix shell written in C as part of the 42 Lisbon curriculum. It recreates core shell behaviour: reading and parsing commands, expanding environment variables, handling redirections and pipes, launching processes, and managing signals.

The project also brings together three earlier 42 projects — **Libft**, **ft_printf**, and **get_next_line** — which were implemented separately and then reused as part of Minishell. Instead of relying on standard-library convenience functions for these tasks, the project uses custom implementations of common string, memory, output, and input operations.

## Requirements

- A Unix-like operating system (Linux or macOS).
- A C compiler (`cc` or `gcc`).
- `make`.
- GNU Readline development library.

// On Debian/Ubuntu, install the required tools and library with:
// 
// ```bash
// sudo apt update
// sudo apt install build-essential make libreadline-dev
// ```

## Installation

Clone the repository:

```bash
git clone git@github.com:FTBPF/minishell.git
cd minishell
```

Build the project:

```bash
make
```

This compiles the shell and builds the local `libft`, `ft_printf` and `GNL` static libraries.

## Usage

Start Minishell from the project directory:

```bash
./minishell
```

The shell displays the `myshell>` prompt. Enter commands as you would in a basic Unix shell:

```bash
myshell> pwd
myshell> ls -la
myshell> echo "Hello, world!"
myshell> cat file.txt | grep hello
```

Use `exit` or `Ctrl-D` to leave the shell.

## Features

### Command Execution

- Executes commands using the directories listed in the `PATH` environment variable.
- Supports commands specified using relative or absolute paths.
- Passes command arguments to the executed program.
- Uses child processes to execute external commands.

### Built-in Commands

Minishell implements the following built-ins:

| Command | Description |
|---|---|
| `echo` | Prints its arguments. Supports `-n` to omit the trailing newline. |
| `cd` | Changes the current working directory. Supports `cd -` and changing to `$HOME` when no path is supplied. |
| `pwd` | Prints the current working directory. |
| `export` | Adds or updates environment variables. With no arguments, prints the exported variables. |
| `unset` | Removes environment variables. |
| `env` | Prints environment variables that have values. |
| `exit` | Exits the shell. |

### Parsing and Quoting

- Splits commands into pipeline stages while taking quoted text into account.
- Handles single quotes (`'`) and double quotes (`"`).
- Removes quote characters from parsed command arguments.
- Checks for invalid pipe placement and empty pipeline stages.

### Redirections and Here-Documents

The shell supports the following redirection operators:

| Operator | Behaviour |
|---|---|
| `<` | Reads command input from a file. |
| `>` | Redirects command output to a file, replacing its contents. |
| `>>` | Redirects command output to a file, appending to its contents. |
| `<<` | Reads input until the specified delimiter is entered (here-document). |

Here-document input is collected before command execution. The implementation also handles here-document interruption and delimiter-based variable expansion.

### Pipes

The pipe operator (`|`) connects the standard output of one command to the standard input of the next command.

```bash
myshell> ls -l | grep ".c" | wc -l
```

### Environment Variables

- Expands environment variables in command input (for example, `$HOME`).
- Supports `$?` to access the previous command's exit status.
- Maintains a shell environment that can be changed with `export` and `unset`.
- Updates `SHLVL` when the shell starts.

### Signals and Interactive Input

- Uses GNU Readline to display the interactive prompt and provide command history.
- Handles `Ctrl-C` (`SIGINT`) in the interactive shell.
- Ignores `Ctrl-\` (`SIGQUIT`) at the prompt.
- Handles end-of-input (`Ctrl-D`) to exit the shell.
- Includes dedicated signal handling while reading here-documents.

## Implementation

Minishell is written in C and relies on Unix process and file-descriptor operations to reproduce basic shell behaviour.

The main execution flow:

1. Reads a command line using Readline.
2. Validates and splits the input into pipeline stages, respecting quoted sections.
3. Expands environment variables.
4. Collects here-document input and prepares redirections.
5. Creates pipes and file descriptors as required.
6. Executes built-ins or launches external commands in child processes.
7. Waits for child processes and updates the shell exit status.
8. Releases allocated memory and closes file descriptors before reading the next command.

### Reused 42 Projects

The repository includes the following projects as local components:

- **Libft** (`libft/`) – Custom implementations of common C library functions for string handling, memory operations, character checks, and related utilities.
- **ft_printf** (`ft_printf/`) – A custom formatted-output implementation used throughout the shell.
- **get_next_line** (`GNL/`) – Reads input line by line from a file descriptor; used when collecting here-document input.

These components are built by the top-level Makefile and linked into the Minishell executable.

## Makefile Commands

| Command | Description |
|---|---|
| `make` or `make all` | Builds the `minishell` executable and its local libraries. |
| `make clean` | Removes object files from Minishell, Libft, and ft_printf. |
| `make fclean` | Runs `clean` and removes the executable and generated static libraries. |
| `make re` | Performs a full clean rebuild. |

## Project Structure

```text
minishell/
├── GNL/
│   ├── get_next_line.c
│   ├── get_next_line_utils.c
│   └── get_next_line.h
├── SRC/
│   ├── main*.c
│   ├── built_ins*.c
│   ├── split_cmds*.c
│   ├── processes*.c
│   ├── here_doc*.c
│   ├── var_expander*.c
│   ├── input_sanitize.c
│   └── utils*.c
├── ft_printf/
│   ├── ft_printf.c
│   ├── ft_printf.h
│   └── ...
├── libft/
│   ├── libft.h
│   └── ...
├── minishell.h
└── Makefile
```

- `SRC/` – Shell entry point, command parsing, built-ins, process execution, redirections, here-documents, variable expansion, and helper functions.
- `GNL/` – The get_next_line implementation used to read here-document input.
- `ft_printf/` – The custom formatted-output library.
- `libft/` – The custom C utility library.
- `minishell.h` – Shared structures, includes, and function declarations.
- `Makefile` – Builds the executable and links the local libraries with Readline.

## Notes

This is a learning project that implements a subset of shell functionality; it is not intended to be a complete replacement for Bash. The repository does not include a separate automated test suite.

For the original 42 Minishell project brief, see the [42 Minishell subject PDF](https://github.com/JaeSeoKim/42cursus/blob/master/pdf/en.subject-Minishell.pdf). This is a publicly available copy of the subject, rather than a document hosted by 42 Lisbon.

---

Created by Francisco Figueiredo and Miguel Arada, 2025
