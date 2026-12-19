# Streaming Output from Asynchronous Subprocesses

## 1. Objective

Understand how to capture and process subprocess output
while the subprocess is still running.

## 2. Concept

The `communicate()` method collects subprocess output
and returns after the process finishes.

However, some automation tasks require real-time
monitoring of subprocess output.

Python's asyncio subprocess API supports streaming
through asynchronous stream methods such as:

- `readline()`
- `read()`

This allows applications to process output gradually.

## 3. Implementation

File:

`async_subprocess_streaming.py`

The example launches a child Python process that
simulates a security scan.

The parent process reads each output line as it
becomes available.

## 4. Important Components

### create_subprocess_exec()

Starts the subprocess asynchronously.

### stdout=PIPE

Captures standard output.

### stderr=STDOUT

Combines standard error with standard output.

### readline()

Reads one line asynchronously from the subprocess.

### process.wait()

Waits for the subprocess to terminate and retrieves
its return code.

## 5. Why Unbuffered Output Matters

Some programs buffer their output.

This means output may not immediately reach the
parent process.

The `-u` option runs Python in unbuffered mode,
helping output become available immediately.

The child process also uses `flush=True` when printing.

## 6. Practical Applications

- Monitoring long-running automation scripts.
- Displaying subprocess progress.
- Processing generated logs.
- Observing security scan output.
- Building command-line monitoring utilities.

## 7. Important Considerations

When stdout and stderr are captured separately,
both streams should be consumed concurrently.

If one pipe fills while the parent process is not
reading it, the subprocess may become blocked.

For this demonstration, stderr is redirected to stdout
to simplify stream handling.

## 8. Key Learning

Asynchronous subprocess streaming allows Python
applications to process output while an external
process is still running.

This is useful when real-time visibility is required
instead of waiting for the complete process output.