# Interactive Asynchronous Subprocess Communication

## 1. Objective

Understand how a parent Python application can
exchange commands and responses with a running
subprocess.

## 2. What Is Interactive Communication?

Interactive subprocess communication allows
a parent process to send input and receive
responses while the child process remains active.

Unlike batch input, commands can be sent one
at a time based on previous responses.

## 3. Communication Streams

### stdin

Used by the parent to send commands to the child.

### stdout

Used by the child to return responses.

### stderr

Used for diagnostic and error messages.

## 4. Important Python Components

### process.stdin.write()

Sends bytes to the child process.

### process.stdin.drain()

Waits for the write buffer to have sufficient capacity.

### process.stdout.readline()

Reads one line of output asynchronously.

### process.wait()

Waits for the child process to terminate.

### finally

Provides a cleanup path even when an exception occurs.

## 5. Implementation

File:

`async_interactive_subprocess.py`

The example launches a child Python process that
supports three commands:

- STATUS
- CHECK
- EXIT

The parent sends one command and waits for its
corresponding response before sending another.

## 6. Communication Sequence

1. Parent launches the child.
2. Child announces readiness.
3. Parent sends STATUS.
4. Child responds with SYSTEM READY.
5. Parent sends CHECK.
6. Child responds with CHECK COMPLETED.
7. Parent sends EXIT.
8. Child responds with GOODBYE and terminates.

## 7. Practical Applications

- Automating interactive command-line utilities.
- Managing long-running helper processes.
- Building process orchestration systems.
- Communicating with independent programs.
- Implementing command-response workflows.

## 8. Important Considerations

This example uses a simple line-based protocol.

Production applications should consider:

- Response timeouts.
- Unexpected process termination.
- Invalid commands.
- Error-stream handling.
- Process cleanup.
- Message framing and protocol validation.

## 9. Key Learning

Interactive asynchronous communication allows
a parent process to control a child process
through a continuous command-response workflow.