# Python Static Type Checking with MyPy

## Objective
Understand Python type hints and use MyPy to identify type inconsistencies before runtime.

## What Is Static Type Checking?
Static type checking analyses source code to identify potential type-related errors without executing the program.

## Tool Used
MyPy — a static type checker for Python.

## Practical Implementation
Added type annotations to the `security_utils` package.

Updated functions include:

- `file_exists(file_path: str) -> bool`
- `get_file_size(file_path: str) -> int`
- `calculate_sha256(file_path: str) -> str`

## Commands Tested

```powershell
python -m pip install mypy
mypy security_utils
```

## Configuration

Added MyPy settings to `pyproject.toml`:

```toml
[tool.mypy]
python_version = "3.12"
check_untyped_defs = true
warn_return_any = true
warn_unused_ignores = true
```

## Important Concepts

| Concept | Purpose |
|---|---|
| Type hints | Describe expected types |
| Static analysis | Examines code without execution |
| MyPy | Checks type consistency |
| Return annotation | Describes the expected return type |

## Security and Maintenance Benefits

1. Makes function interfaces clearer.
2. Helps detect incompatible data types.
3. Improves maintainability.
4. Supports safer refactoring.
5. Complements automated testing and linting.

## Key Learning
Type hints and static type checking improve Python code reliability, readability and maintainability. They complement runtime tests rather than replacing them.