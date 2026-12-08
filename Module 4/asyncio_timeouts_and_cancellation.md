# Async Timeouts and Cancellation in Python

## 1. Introduction

In asynchronous programming, some operations may take longer than expected or may never complete.

Python provides `asyncio.wait_for()` to limit how long an asynchronous operation is allowed to run.

If the operation exceeds the specified timeout, the awaited task is cancelled and a `TimeoutError` is raised.

### Syntax

```python
await asyncio.wait_for(coroutine, timeout=seconds)
```

- `coroutine`: The asynchronous operation to execute.
- `timeout`: Maximum time allowed in seconds.

## 2. Why Are Timeouts Important?

Without timeouts, an asynchronous application may continue waiting for an operation that is taking too long.

This can cause:

- Delayed application responses.
- Unnecessary resource usage.
- Stuck automation workflows.
- Poor error recovery.
- Unreliable background tasks.

Timeouts help applications handle slow operations more predictably.

## 3. Understanding asyncio.wait_for()

`asyncio.wait_for()` waits for an asynchronous operation to finish within a specified time limit.

If the operation finishes within the timeout, its result is returned.

If the timeout expires:

1. The awaited task receives a cancellation request.
2. The task gets an opportunity to perform cleanup.
3. `asyncio.wait_for()` raises `TimeoutError`.

Example:

```python
import asyncio

async def operation():
    await asyncio.sleep(5)
    return "Operation completed"

async def main():

    try:
        result = await asyncio.wait_for(
            operation(),
            timeout=2
        )

        print(result)

    except TimeoutError:
        print("Operation timed out")

asyncio.run(main())
```

Expected output:

```text
Operation timed out
```

The operation takes 5 seconds, but the timeout is only 2 seconds.

Therefore, it is cancelled before successful completion.

## 4. Understanding Task Cancellation

Cancellation is the mechanism used to request that an asynchronous task stop executing.

In asyncio, cancellation is cooperative.

When a task receives a cancellation request, `asyncio.CancelledError` is raised at an appropriate suspension point, such as an `await`.

The task can perform cleanup before cancellation finishes.

Example:

```python
import asyncio

async def operation():

    try:
        print("Operation started")

        await asyncio.sleep(10)

    finally:
        print("Cleanup executed")

async def main():

    try:
        await asyncio.wait_for(
            operation(),
            timeout=2
        )

    except TimeoutError:
        print("Operation timed out")

asyncio.run(main())
```

Expected behaviour:

- Operation starts.
- Timeout expires.
- The operation receives cancellation.
- The `finally` block executes.
- The timeout is handled.

## 5. Practical Implementation

Create a file named `async_timeout_handler.py`.

```python
import asyncio


async def simulated_check(name, delay):

    try:
        print(f"{name}: Started")

        await asyncio.sleep(delay)

        print(f"{name}: Completed successfully")

        return f"{name}: Success"

    finally:
        print(f"{name}: Cleanup executed")


async def run_check(name, delay, timeout_seconds):

    try:

        result = await asyncio.wait_for(
            simulated_check(name, delay),
            timeout=timeout_seconds
        )

        print(result)

    except TimeoutError:

        print(f"{name}: Timed out after {timeout_seconds} seconds")


async def main():

    await asyncio.gather(
        run_check("Fast Check", 1, 3),
        run_check("Slow Check", 5, 2)
    )


asyncio.run(main())
```

### Execution

Run:

```powershell
python module-5/async_timeout_handler.py
```

### Expected Behaviour

- Fast Check takes approximately 1 second and completes successfully.
- Slow Check needs approximately 5 seconds but has a 2-second timeout.
- Slow Check receives a cancellation request.
- Its cleanup block executes.
- The timeout exception is handled.

The exact order of printed messages may vary.

## 6. Understanding the Important Components

| Component | Purpose |
|---|---|
| `asyncio.wait_for()` | Applies a timeout to an asynchronous operation. |
| `timeout` | Specifies the maximum waiting duration. |
| `TimeoutError` | Indicates that the timeout expired. |
| `finally` | Executes cleanup code whether the operation succeeds or is cancelled. |
| `asyncio.CancelledError` | Signals cancellation of an asynchronous task. |
| `asyncio.gather()` | Runs multiple awaitable operations and waits for their completion. |

## 7. Important Difference: Timeout vs Cancellation

**Timeout:**

A time limit imposed on an asynchronous operation.

**Cancellation:**

A request to stop an asynchronous task.

When `asyncio.wait_for()` reaches its timeout, it requests cancellation of the awaited task.

These concepts are related but are not identical.

## 8. Common Mistakes and Misconceptions

1. A timeout does not mean an operation completed successfully.
2. Cancellation does not necessarily stop a task instantaneously.
3. Cleanup code may execute before cancellation finishes.
4. `TimeoutError` should be handled appropriately.
5. Avoid swallowing `asyncio.CancelledError` without a good reason.
6. The actual elapsed time can exceed the timeout if cancellation cleanup takes additional time.

## 9. Real-World Applications

Timeouts and cancellation are useful in:

- API request handling.
- Background automation.
- Database operations.
- Network monitoring.
- Scheduled system checks.
- Long-running asynchronous workflows.

## 10. Key Takeaways

- `asyncio.wait_for()` limits the time allowed for an asynchronous operation.
- `TimeoutError` is raised when the timeout expires.
- The awaited task receives a cancellation request.
- Cancellation allows cleanup before the task finishes.
- `try-except-finally` helps implement reliable error handling.

## 11. Official Documentation

Python Documentation:

https://docs.python.org/3/library/asyncio-task.html#asyncio.wait_for

Relevant references:

- `asyncio.wait_for()`
- `asyncio.CancelledError`
- `TimeoutError`

---

