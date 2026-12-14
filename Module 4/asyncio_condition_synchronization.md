# Coordinating Tasks with asyncio.Condition

## 1. Introduction

`asyncio.Condition` is a synchronization primitive provided by Python's asyncio module.

It allows asynchronous tasks to wait until a particular condition becomes true.

A Condition combines:

- A Lock to protect shared state.
- A notification mechanism to wake waiting tasks.

It is useful when multiple tasks need to coordinate their execution based on changes to shared data.

### Basic Syntax

```python
condition = asyncio.Condition()

async with condition:
    await condition.wait()
```

## 2. Why Is asyncio.Condition Important?

In asynchronous applications, one task may need to wait until another task changes some shared state.

For example:

- A service must finish initialization.
- Monitoring tasks must wait until the service is ready.
- Once initialization finishes, the service notifies the waiting tasks.
- The waiting tasks resume execution.

Condition provides a structured way to coordinate these operations.

## 3. Understanding asyncio.Condition

A Condition combines a lock and a notification mechanism.

The lock protects shared state from conflicting modifications.

The notification mechanism allows waiting tasks to resume when another task signals a change.

### Important Methods

| Method | Purpose |
|---|---|
| `asyncio.Condition()` | Creates a condition object. |
| `condition.acquire()` | Acquires the underlying lock. |
| `condition.release()` | Releases the underlying lock. |
| `condition.wait()` | Temporarily releases the lock and waits for notification. |
| `condition.notify()` | Wakes one waiting task. |
| `condition.notify_all()` | Wakes all waiting tasks. |
| `condition.wait_for(predicate)` | Waits until a specified condition becomes true. |

## 4. Understanding condition.wait()

When a task calls:

```python
await condition.wait()
```

The following happens:

1. The task must already hold the condition lock.
2. The lock is temporarily released.
3. The task waits for notification.
4. When notified, the task reacquires the lock.
5. Execution continues.

This allows another task to acquire the lock, modify shared state and send a notification.

## 5. Understanding condition.wait_for()

`wait_for()` waits until a specified predicate returns True.

Example:

```python
await condition.wait_for(
    lambda: service_state["ready"]
)
```

Here, the task continues only when `service_state["ready"]` becomes True.

Using `wait_for()` is generally preferable when waiting for a specific shared-state condition because notification alone does not guarantee that the required state is satisfied.

## 6. Practical Implementation

Create a file named `async_condition_synchronization.py`.

```python
import asyncio


async def security_service(condition, service_state):

    print("Security service: Initializing...")

    await asyncio.sleep(3)

    async with condition:

        service_state["ready"] = True

        print("Security service: Ready")

        condition.notify_all()


async def monitoring_task(task_id, condition, service_state):

    print(f"Monitoring task {task_id}: Waiting for service")

    async with condition:

        await condition.wait_for(
            lambda: service_state["ready"]
        )

    print(f"Monitoring task {task_id}: Service is ready")

    print(f"Monitoring task {task_id}: Starting monitoring")


async def main():

    condition = asyncio.Condition()

    service_state = {"ready": False}

    async with asyncio.TaskGroup() as tg:

        for task_id in range(1, 4):

            tg.create_task(
                monitoring_task(
                    task_id,
                    condition,
                    service_state
                )
            )

        tg.create_task(
            security_service(condition, service_state)
        )

    print("All tasks completed")


asyncio.run(main())
```

### Execution

Run:

```powershell
python module-5/async_condition_synchronization.py
```

### Expected Behaviour

1. Three monitoring tasks start waiting.
2. The security service begins initialization.
3. The service completes initialization.
4. The service acquires the condition lock.
5. The shared readiness state becomes True.
6. `condition.notify_all()` wakes the waiting tasks.
7. All monitoring tasks resume.
8. The TaskGroup waits until all tasks finish.

The exact order of printed messages may vary.

## 7. Understanding the Execution Flow

### Step 1: Create the Condition

```python
condition = asyncio.Condition()
```

Creates a condition object with an associated lock.

### Step 2: Wait for the Required State

```python
await condition.wait_for(
    lambda: service_state["ready"]
)
```

Monitoring tasks wait until the readiness state becomes True.

### Step 3: Update Shared State

```python
service_state["ready"] = True
```

The security service updates the shared state while holding the condition lock.

### Step 4: Notify Waiting Tasks

```python
condition.notify_all()
```

All tasks currently waiting on the condition are notified.

They can resume after reacquiring the lock and checking the predicate.

## 8. Condition vs Event vs Lock

| Feature | Condition | Event | Lock |
|---|---|---|---|
| Main purpose | Coordinate tasks based on shared state | Send a shared signal | Protect shared data |
| Protects shared state | Yes, using an associated lock | No | Yes |
| Supports waiting | Yes | Yes | Yes, for lock acquisition |
| Supports notification | Yes | Yes | No |
| Typical use | Wait for a state change | Wait for a signal | Exclusive access |

## 9. Common Mistakes and Misconceptions

1. Calling `condition.wait()` without acquiring the condition lock raises an error.
2. Calling `condition.notify()` without holding the condition lock raises an error.
3. Notification does not guarantee that the required predicate is true.
4. `wait_for()` checks the predicate until it becomes true.
5. A notified task must reacquire the lock before continuing.
6. A Condition is not a replacement for every use of Event or Lock.

## 10. Real-World Applications

`asyncio.Condition` can be useful in:

- Application initialization.
- Background service coordination.
- Shared-state management.
- Producer-consumer systems.
- Resource availability management.
- Asynchronous workflow coordination.

## 11. Key Takeaways

- `asyncio.Condition` combines a Lock with notification capabilities.
- It allows tasks to wait for changes in shared state.
- `condition.wait()` temporarily releases the lock while waiting.
- `condition.notify()` wakes one waiting task.
- `condition.notify_all()` wakes all waiting tasks.
- `condition.wait_for()` waits until a predicate becomes True.
- Notification methods must be called while holding the condition lock.

## 12. Official Documentation

Python Documentation:

https://docs.python.org/3/library/asyncio-sync.html#asyncio.Condition

Relevant reference:

`asyncio.Condition`


