# Asynchronous Programming with Python asyncio

## Objective
Understand asynchronous programming and coordinate multiple I/O operations using Python's built-in asyncio module.

## What Is Asynchronous Programming?
Asynchronous programming allows applications to manage multiple operations without requiring each operation to finish before another can make progress.

## Library Used
`asyncio` — Python's built-in library for writing concurrent code using coroutines.

## Practical Implementation
Created `async_file_reader.py`, which reads multiple text files using asynchronous task coordination.

The implementation uses:

- `async def` to define coroutine functions.
- `await` to wait for asynchronous operations.
- `asyncio.gather()` to coordinate multiple tasks.
- `asyncio.to_thread()` to execute blocking file reads in worker threads.
- `asyncio.run()` to execute the main coroutine.

## Important Concepts

| Concept | Purpose |
|---|---|
| Coroutine | An asynchronous function or operation |
| async | Defines a coroutine function |
| await | Suspends execution while awaiting an operation |
| asyncio.gather() | Coordinates multiple awaitable operations |
| asyncio.to_thread() | Runs blocking functions in worker threads |
| asyncio.run() | Starts and manages the event loop |

## Concurrency vs Parallelism

- Concurrency allows multiple tasks to make progress during overlapping periods.
- Parallelism means multiple operations execute simultaneously.

They are related but different concepts.

## Practical Applications

1. Backend API development.
2. Concurrent I/O operations.
3. Network communication.
4. Database operations.
5. Automation involving multiple independent tasks.

## Common Mistakes

- Forgetting to await coroutines.
- Blocking the event loop.
- Assuming asyncio automatically provides CPU parallelism.
- Using asynchronous programming when synchronous execution is sufficient.

## Key Learning
Python asyncio provides a framework for managing concurrent operations efficiently, particularly when applications spend significant time waiting for I/O.