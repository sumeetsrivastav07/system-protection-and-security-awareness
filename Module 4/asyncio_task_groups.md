# Managing Asynchronous Tasks with asyncio.TaskGroup

## 1. Introduction

`asyncio.TaskGroup` is a structured concurrency feature introduced in Python 3.11.

It provides a convenient way to create, manage and wait for multiple related asynchronous tasks.

A TaskGroup ensures that all tasks created inside its context are completed or cancelled before execution leaves the context.

### Basic Syntax

```python
async with asyncio.TaskGroup() as tg:
    tg.create_task(task_one())
    tg.create_task(task_two())
```

## 2. Why Are Task Groups Important?

When an application performs multiple asynchronous operations, managing each task individually can become complicated.

TaskGroup helps by:

- Organising related asynchronous tasks.
- Managing task lifetimes.
- Waiting for all tasks to finish.
- Handling task failures systematically.
- Supporting structured concurrency.

## 3. Understanding asyncio.TaskGroup

A TaskGroup manages multiple asynchronous tasks within a context manager.

### Important Components

**1. `asyncio.TaskGroup()`**

Creates a new task group.

**2. `tg.create_task()`**

Creates and schedules an asynchronous task inside the group.

**3. `async with`**

Defines the lifetime of the task group.

When the block exits, Python waits for all tasks to finish.

## 4. Practical Implementation

Create a file named `async_task_group.py`.

```python
import asyncio


async def file_integrity_check():

    print("File integrity check started")

    await asyncio.sleep(2)

    print("File integrity check completed")


async def system_configuration_check():

    print("System configuration check started")

    await asyncio.sleep(3)

    print("System configuration check completed")


async def security_log_analysis():

    print("Security log analysis started")

    await asyncio.sleep(1)

    print("Security log analysis completed")


async def main():

    async with asyncio.TaskGroup() as tg:

        tg.create_task(file_integrity_check())

        tg.create_task(system_configuration_check())

        tg.create_task(security_log_analysis())

    print("All security checks completed")


asyncio.run(main())
```

### Execution

Run the script:

```powershell
python module-5/async_task_group.py
```

### Expected Behaviour

- Three asynchronous tasks are created.
- All three tasks start without waiting for the previous task to finish.
- Each task performs its simulated operation.
- The TaskGroup waits until all tasks complete.
- The final message appears after the group finishes.

The total execution time should be approximately 3 seconds.

## 5. Understanding Task Failure

TaskGroup also provides structured failure handling.

If a task raises an unhandled exception other than cancellation:

1. The TaskGroup initiates cancellation of the remaining tasks.
2. It waits for the tasks to finish their cancellation and cleanup.
3. It reports the failures using an `ExceptionGroup` in the usual case.

This prevents unrelated tasks from continuing silently after a related operation has failed.

## 6. TaskGroup vs asyncio.gather()

| Feature | asyncio.gather() | asyncio.TaskGroup |
|---|---|---|
| Task creation | Accepts multiple awaitables | Uses `create_task()` |
| Waits for completion | Yes | Yes |
| Structured task management | No | Yes |
| Failure handling | By default, propagates the first exception without automatically cancelling other submitted awaitables | Cancels remaining group tasks on an unhandled task failure |
| Python version | Available since Python 3.4 | Python 3.11+ |

Both are useful, but TaskGroup is particularly valuable when several tasks belong to one logical operation.

## 7. Common Mistakes and Misconceptions

1. TaskGroup does not automatically make CPU-intensive operations run in parallel.
2. All tasks inside the group must be managed within its context.
3. An unhandled task failure can cancel the other tasks.
4. TaskGroup waits for its child tasks before leaving the context.
5. TaskGroup requires Python 3.11 or newer.

## 8. Real-World Applications

TaskGroup can be useful in:

- Security automation tools.
- Multiple system health checks.
- Concurrent file analysis.
- Background monitoring.
- Independent API operations.
- Data collection workflows.

## 9. Key Takeaways

- `asyncio.TaskGroup` manages multiple related asynchronous tasks.
- `tg.create_task()` creates tasks inside the group.
- The context manager waits for all tasks to finish.
- Unhandled task failures trigger cancellation of remaining tasks.
- TaskGroup supports structured concurrency.

## 10. Official Documentation

Python Documentation:

https://docs.python.org/3/library/asyncio-task.html#task-groups

Relevant reference:

`asyncio.TaskGroup`

---

