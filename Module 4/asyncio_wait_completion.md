# Managing Task Completion with asyncio.wait()

## 1. Introduction

`asyncio.wait()` is a function provided by Python's asyncio module.

It allows us to wait for multiple asynchronous tasks using different completion conditions.

Unlike `asyncio.gather()`, which normally waits for all supplied awaitables, `asyncio.wait()` allows us to decide when execution should continue.

### Basic Syntax

```python
done, pending = await asyncio.wait(
    tasks,
    return_when=asyncio.FIRST_COMPLETED
)
```

The function returns two sets:

- `done`: Tasks that have completed.
- `pending`: Tasks that are still running.

## 2. Why Is asyncio.wait() Important?

Sometimes an application does not need to wait for every asynchronous task to finish.

For example, a monitoring application might check multiple services but only need the first available response.

`asyncio.wait()` helps with:

- Waiting for the first completed task.
- Monitoring multiple operations.
- Managing background tasks.
- Implementing custom task coordination.
- Handling asynchronous completion conditions.

## 3. Understanding the Three Completion Modes

`asyncio.wait()` provides three important completion modes.

### A. asyncio.ALL_COMPLETED

Waits until all supplied tasks have finished.

```python
done, pending = await asyncio.wait(
    tasks,
    return_when=asyncio.ALL_COMPLETED
)
```

This is the default completion mode.

### B. asyncio.FIRST_COMPLETED

Returns when at least one task finishes.

```python
done, pending = await asyncio.wait(
    tasks,
    return_when=asyncio.FIRST_COMPLETED
)
```

The completed task may have:

- Returned a result.
- Raised an exception.
- Been cancelled.

### C. asyncio.FIRST_EXCEPTION

Returns when a task raises an exception.

If no task raises an exception, it behaves like `ALL_COMPLETED`.

```python
done, pending = await asyncio.wait(
    tasks,
    return_when=asyncio.FIRST_EXCEPTION
)
```

## 4. Understanding done and pending

Consider three asynchronous tasks.

When `asyncio.wait()` returns:

- The `done` set contains tasks that have completed.
- The `pending` set contains tasks that are still running.

You can inspect completed task results using:

```python
for task in done:
    print(task.result())
```

Calling `task.result()` raises the task's exception if the task failed.

Therefore, handle exceptions when necessary.

## 5. Practical Implementation

Create a file named `asyncio_wait_completion.py`.

```python
import asyncio


async def security_service(service_name, delay):

    print(f"{service_name}: Checking...")

    await asyncio.sleep(delay)

    print(f"{service_name}: Response received")

    return f"{service_name}: Healthy"


async def main():

    tasks = {
        asyncio.create_task(
            security_service("Service A", 2)
        ),
        asyncio.create_task(
            security_service("Service B", 5)
        ),
        asyncio.create_task(
            security_service("Service C", 3)
        )
    }

    done, pending = await asyncio.wait(
        tasks,
        return_when=asyncio.FIRST_COMPLETED
    )

    print("\nFirst completed result:")

    for task in done:
        print(task.result())

    print("\nCancelling remaining tasks...")

    for task in pending:
        task.cancel()

    await asyncio.gather(*pending, return_exceptions=True)

    print("Monitoring completed")


asyncio.run(main())
```

## 6. Execution

Run:

```powershell
python module-5/asyncio_wait_completion.py
```

### Expected Behaviour

1. Three service checks start concurrently.
2. Service A finishes first.
3. `asyncio.wait()` returns.
4. The completed result is displayed.
5. Remaining tasks receive cancellation requests.
6. The program waits for their cancellation to finish.
7. The application exits.

The total execution time should be approximately two seconds, excluding minor overhead.

The exact order of printed messages may vary.

## 7. Understanding Task Cancellation

`asyncio.wait()` does not automatically cancel tasks that remain pending.

If pending tasks are no longer needed, cancellation can be requested explicitly.

```python
for task in pending:
    task.cancel()
```

To wait for their cancellation to finish:

```python
await asyncio.gather(
    *pending,
    return_exceptions=True
)
```

This helps ensure that pending tasks are properly awaited.

## 8. asyncio.wait() vs asyncio.gather()

| Feature | asyncio.wait() | asyncio.gather() |
|---|---|---|
| Main purpose | Wait based on completion conditions | Collect results from multiple awaitables |
| First completed mode | Yes | No direct equivalent |
| First exception mode | Yes | No direct equivalent |
| Returns | Two sets: done and pending | Results in input order by default |
| Automatic cancellation of pending tasks | No | Behaviour differs; default exception propagation does not automatically cancel other submitted awaitables |
| Accepts bare coroutines | No; use Tasks or Futures | Yes |

## 9. Common Mistakes and Misconceptions

1. `asyncio.wait()` does not automatically cancel pending tasks.
2. A completed task may have raised an exception.
3. `FIRST_COMPLETED` means the first task finishes, not necessarily succeeds.
4. `FIRST_EXCEPTION` waits for an exception or for all tasks to finish.
5. `asyncio.wait()` accepts Tasks and Futures rather than bare coroutine objects.
6. Pending tasks should be managed appropriately to avoid leaving unwanted background work running.

## 10. Real-World Applications

`asyncio.wait()` can be useful in:

- Monitoring multiple services.
- Waiting for the first available response.
- Background task coordination.
- Concurrent API operations.
- Custom timeout workflows.
- Managing asynchronous jobs.

## 11. Key Takeaways

- `asyncio.wait()` provides flexible task completion management.
- `ALL_COMPLETED` waits for every task.
- `FIRST_COMPLETED` returns when any task finishes.
- `FIRST_EXCEPTION` returns when a task raises an exception or all tasks finish.
- The function returns `done` and `pending` sets.
- Pending tasks are not automatically cancelled.
- Explicitly manage pending tasks when they are no longer needed.

## 12. Official Documentation

Python Documentation:

https://docs.python.org/3/library/asyncio-task.html#asyncio.wait

Relevant references:

- `asyncio.wait()`
- `asyncio.FIRST_COMPLETED`
- `asyncio.FIRST_EXCEPTION`
- `asyncio.ALL_COMPLETED`

