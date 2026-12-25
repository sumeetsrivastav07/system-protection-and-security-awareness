# CPU-Bound Task Execution with ProcessPoolExecutor

## 1. Objective

Understand how Python executes CPU-intensive functions
in separate worker processes.

## 2. What Is ProcessPoolExecutor?

ProcessPoolExecutor is part of Python's
concurrent.futures module.

It manages a pool of worker processes that can
execute functions independently of the main process.

This is useful for CPU-bound operations that can
benefit from parallel execution.

## 3. CPU-Bound vs I/O-Bound Tasks

CPU-bound tasks spend most of their time performing
calculations.

Examples:

- Mathematical computations
- Large dataset processing
- Computational analysis
- Batch calculations

I/O-bound tasks spend most of their time waiting
for external operations.

Examples:

- Network requests
- File operations
- Database queries

## 4. Important Python Components

### ProcessPoolExecutor

Creates and manages a pool of worker processes.

### max_workers

Specifies the maximum number of worker processes.

### asyncio.get_running_loop()

Returns the currently running asyncio event loop.

### run_in_executor()

Schedules a function for execution using an executor.

### asyncio.gather()

Waits for multiple asynchronous operations and
collects their results.

### os.getpid()

Returns the process ID of the current process.

## 5. Implementation

File:

`process_pool_execution.py`

The example calculates the number of prime numbers
within two different numerical ranges.

Two worker processes are configured.

Each calculation is submitted to the process pool
using `run_in_executor()`.

The parent process collects the results using
`asyncio.gather()`.

The output also displays the worker process ID
and calculation execution time.

## 6. Why Separate Processes?

Separate processes have independent Python
interpreters and memory spaces.

This allows CPU-intensive Python functions to
execute in parallel across available CPU cores.

However, creating processes and transferring
data introduces overhead.

Parallel execution is not automatically faster
for every workload.

## 7. ProcessPoolExecutor vs Subprocesses

ProcessPoolExecutor executes Python functions
inside worker processes.

asyncio.create_subprocess_exec() launches
external programs or executable commands.

These mechanisms serve different purposes.

## 8. Windows Considerations

Windows uses the spawn process-starting method.

The main entry point must be protected using:

`if __name__ == "__main__":`

Functions submitted to the process pool should
be defined at the module's top level and should
be compatible with Python pickling.

## 9. Practical Applications

- Large dataset processing
- Computational security analysis
- Batch file calculations
- Mathematical operations
- CPU-intensive automation tasks

## 10. Key Learning

ProcessPoolExecutor allows Python applications
to distribute CPU-intensive functions across
separate worker processes.

Combining it with asyncio allows the main
application to coordinate these operations
asynchronously.