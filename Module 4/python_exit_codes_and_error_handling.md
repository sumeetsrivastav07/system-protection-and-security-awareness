# Python Exit Codes and Error Handling

## Objective
Understand how Python programs communicate successful and unsuccessful execution to the operating system.

## What Are Exit Codes?
An exit code is an integer returned by a process when it terminates.

By convention:

- `0` indicates successful execution.
- Non-zero values indicate failure or another unsuccessful status.

## Practical Implementation
Created `file_validation_cli.py`, a command-line utility that validates whether a supplied path points to an existing file.

The utility uses:

- `0` — File validation successful.
- `1` — File does not exist.
- `2` — Path exists but is not a file.

## Important Components

| Component | Purpose |
|---|---|
| `return` | Returns a value from a function |
| `sys.exit()` | Terminates the process with an exit status |
| `main()` | Controls program execution |
| `$LASTEXITCODE` | Retrieves the last native process exit code in PowerShell |
| `try/except` | Handles runtime exceptions |

## Commands Tested

```powershell
python file_validation_cli.py --file README.md
$LASTEXITCODE

python file_validation_cli.py --file missing.txt
$LASTEXITCODE

python file_validation_cli.py --file .
$LASTEXITCODE
```

## Automation Benefits

1. Allows automation tools to detect failures.
2. Supports reliable script chaining.
3. Helps CI pipelines identify unsuccessful execution.
4. Makes scheduled task monitoring more meaningful.
5. Separates execution status from terminal messages.

## Key Learning
Exit codes provide a standard communication mechanism between Python programs and the operating system. They are essential for building reliable automation workflows.