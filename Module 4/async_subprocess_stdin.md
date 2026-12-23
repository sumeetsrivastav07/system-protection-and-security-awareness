# Sending Input to Asynchronous Subprocesses

## 1. Objective

Understand how a parent Python application can
send input to an asynchronously running subprocess.

## 2. Standard Process Streams

Every process commonly uses three standard streams:

- stdin: Standard input
- stdout: Standard output
- stderr: Standard error

These streams allow processes to communicate
with their execution environment.

## 3. Subprocess stdin

Python's asyncio subprocess API supports stdin
communication through:

`stdin=asyncio.subprocess.PIPE`

This creates a writable input stream for the
parent process.

## 4. Important Python Components

### process.stdin.write()

Writes bytes to the subprocess input stream.

### process.stdin.drain()

Waits until the write buffer has sufficient
capacity according to the stream's flow-control rules.

### process.stdin.close()

Closes the input stream and signals that no
more input will be sent.

### process.communicate()

Collects subprocess output and waits for
the subprocess to finish.

## 5. Implementation

File:

`async_subprocess_stdin.py`

The example launches a child Python process.

The parent sends several instructions through stdin.

The child reads each instruction, processes it,
and prints a response.

The STOP instruction tells the child to stop
processing further input.

## 6. Communication Flow

1. Parent launches the child process.
2. Child waits for input.
3. Parent writes instructions to stdin.
4. Parent drains the write buffer.
5. Child reads and processes instructions.
6. Parent closes stdin.
7. Parent collects output and waits for completion.

## 7. Practical Applications

- Sending configuration to external programs.
- Automating command-line utilities.
- Processing dynamically supplied input.
- Communicating between independent processes.
- Building command-line automation pipelines.

## 8. Important Considerations

Subprocess input streams communicate using bytes.

Strings must be encoded before writing.

Closing stdin is important when the child process
needs to detect the end of input.

For interactive communication, input and output
may need to be handled concurrently to prevent
processes from waiting indefinitely.

## 9. Key Learning

The stdin stream allows a parent process to
provide data to a child process without placing
that data directly in the command-line arguments.