# Concurrency Control with asyncio.Semaphore

## Objective
Understand how to limit concurrent task execution using Python's asyncio module.

## What Is a Semaphore?
A semaphore is a synchronization primitive that controls how many tasks can access a protected section simultaneously.

## Practical Implementation
Created `async_task_limiter.py`.

The script:

- Creates ten asynchronous tasks.
- Uses `asyncio.Semaphore(3)`.
- Limits the protected operation to three concurrent tasks.
- Simulates I/O using `asyncio.sleep()`.
- Coordinates task completion using `asyncio.gather()`.

## Important Components

| Component | Purpose |
|---|---|
| `asyncio.Semaphore(n)` | Creates a semaphore with n permits |
| `async with semaphore` | Acquires and automatically releases a permit |
| `asyncio.gather()` | Coordinates multiple awaitable tasks |
| `asyncio.sleep()` | Suspends a coroutine without blocking the event loop |

## Practical Applications

1. Limiting concurrent API requests.
2. Controlling database operations.
3. Managing file-processing workloads.
4. Preventing excessive resource consumption.
5. Building responsible asynchronous automation.

## Common Mistakes

- Confusing task creation limits with concurrency limits.
- Setting excessively high concurrency.
- Assuming semaphores provide CPU parallelism.
- Forgetting safe permit release when manually managing semaphores.

## Key Learning
`asyncio.Semaphore` provides a way to control concurrent operations and manage resources more responsibly in asynchronous Python applications.