# Processing Tasks as They Complete with asyncio.as_completed()

## 1. Introduction

`asyncio.as_completed()` is a function provided by Python's asyncio module.

It allows us to process asynchronous task results in the order in which the tasks complete.

Instead of waiting for all tasks to finish before processing their results, we can handle each result as soon as it becomes available.

### Basic Syntax

```python
for task in asyncio.as_completed(tasks):
    result = await task
    print(result)
```

The function returns an iterator of awaitables that can be awaited to retrieve results in completion order.

## 2. Why Is asyncio.as_completed() Important?

In asynchronous applications, multiple operations may take different amounts of time.

For example, an application might check several services simultaneously.

Some services may respond quickly, while others may take longer.

Using `asyncio.as_completed()`, the application can process each response immediately after its operation completes.

Benefits include:

- Processing results without waiting for every task.
- Handling responses in completion order.
- Building responsive asynchronous workflows.
- Processing data from multiple sources.
- Managing independent background operations.

## 3. Understanding asyncio.as_completed()

Consider three asynchronous tasks:

- Task A takes 5 seconds.
- Task B takes 2 seconds.
- Task C takes 3 seconds.

They are submitted in this order:

A → B → C

But they finish in this order:

B → C → A

`asyncio.as_completed()` allows us to retrieve and process their results in completion order.

## 4. Practical Implementation

Create a file named `asyncio_as_completed.py`.

```python
import asyncio


async def security_service(service_name, delay):

    print(f"{service_name}: Checking...")

    await asyncio.sleep(delay)

    print(f"{service_name}: Response received")

    return f"{service_name}: Healthy"


async def main():

    tasks = [
        asyncio.create_task(
            security_service("Service A", 5)
        ),
        asyncio.create_task(
            security_service("Service B", 2)
        ),
        asyncio.create_task(
            security_service("Service C", 3)
        )
    ]

    print("\nProcessing results as they complete:\n")

    for completed_task in asyncio.as_completed(tasks):

        result = await completed_task

        print(f"Processed result: {result}")

    print("\nAll services checked")


asyncio.run(main())
```

## 5. Execution

Run:

```powershell
python module-5/asyncio_as_completed.py
```

### Expected Behaviour

1. Three service checks start concurrently.
2. Service B finishes first.
3. Its result is retrieved and processed.
4. Service C finishes next.
5. Its result is processed.
6. Service A finishes last.
7. The application finishes after processing all results.

Expected completion order:

```text
Service B: Healthy
Service C: Healthy
Service A: Healthy
```

The total execution time should be approximately five seconds.

The exact order of initial messages may vary.

## 6. Understanding the Important Components

| Component | Purpose |
|---|---|
| `asyncio.as_completed()` | Provides awaitables in completion order. |
| `asyncio.create_task()` | Schedules a coroutine as a Task. |
| `await completed_task` | Retrieves the result of an operation. |
| `asyncio.gather()` | Collects results in the original input order by default. |
| `asyncio.sleep()` | Simulates an asynchronous operation. |

## 7. asyncio.as_completed() vs asyncio.gather()

| Feature | asyncio.as_completed() | asyncio.gather() |
|---|---|---|
| Main purpose | Process results in completion order | Collect results from multiple awaitables |
| Result order | Completion order | Input order by default |
| Processes individual results as available | Yes | Not directly through its returned list |
| Waits for all results when fully consumed | Yes | Yes |
| Useful for | Early result processing | Collecting a complete set of results |

## 8. Common Mistakes and Misconceptions

1. `asyncio.as_completed()` does not make tasks execute faster.
2. It does not automatically cancel unfinished tasks.
3. Each returned awaitable must be awaited to retrieve its result.
4. Exceptions from individual tasks can be raised when their corresponding awaitables are awaited.
5. In Python 3.12, the regular iterator form yields awaitables rather than necessarily returning the original Task objects.
6. Completion order may differ from task creation order.

## 9. Real-World Applications

`asyncio.as_completed()` is useful in:

- Monitoring multiple services.
- Collecting API responses.
- Processing data from multiple sources.
- Concurrent background operations.
- Asynchronous health checks.
- Applications that need to process available results immediately.

## 10. Key Takeaways

- `asyncio.as_completed()` provides awaitables in completion order.
- Results can be processed as soon as their operations finish.
- It differs from `asyncio.gather()`, which returns results in input order by default.
- It is useful when operations have different completion times.
- Unfinished tasks must still be managed appropriately.

## 11. Official Documentation

Python Documentation:

https://docs.python.org/3/library/asyncio-task.html#asyncio.as_completed

Relevant reference:

`asyncio.as_completed()`

