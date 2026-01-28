# Simple Shell

A basic Unix-like shell implementation with support for command execution, piping, I/O redirection, and background processes.

## Features

- Execute standard Unix commands
- Background process execution using `&`
- Piping between multiple commands (`|`)
- Input/output redirection (`<` and `>`)
- Command history tracking
- Process monitoring and execution summary
- Signal handling (Ctrl+C)

## Building

Compile the shell:
```bash
gcc -o simple-shell simple-shell.c
```

Compile test programs:
```bash
gcc -o helloworld helloworld.c
gcc -o fib fib.c
```

## Usage

Run the shell:
```bash
./simple-shell
```

The shell prompt will appear as `SimpleShell> `

### Examples

Basic command:
```bash
SimpleShell> ls -la
```

Background process:
```bash
SimpleShell> ./fib &
```

Piping:
```bash
SimpleShell> ls | grep .c | wc -l
```

Input redirection:
```bash
SimpleShell> cat < file.txt
```

Output redirection:
```bash
SimpleShell> ls > output.txt
```

View command history:
```bash
SimpleShell> history
```

Exit the shell:
```bash
SimpleShell> exit
```

## Files

- `simple-shell.c` - Main shell implementation
- `helloworld.c` - Test program
- `fib.c` - Fibonacci calculation test program
- `file.txt` - Sample input file

## Notes

When you exit the shell (or press Ctrl+C), it prints an execution summary showing all commands run, their PIDs, execution times, and durations.