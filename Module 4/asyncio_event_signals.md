# Task Coordination with asyncio.Event

## 1. Introduction

`asyncio.Event` is a synchronization primitive in Python's asyncio module.

It allows asynchronous tasks to communicate through a shared event signal.

One task can set the event, while other tasks wait until the event becomes set.

It is useful when one operation must finish before other tasks can continue.

### Basic Syntax

```python
event = asyncio.Event()

await event.wait()

event.set()

event.clear()
```

## 2. Why Is asyncio.Event Important?

In asynchronous applications, multiple tasks may depend on the completion of another task.

For example:

- A service must finish initialization.
- Monitoring tasks must wait until the service is ready.
- Once initialization finishes, all waiting tasks can continue.

Without coordination, tasks might start operations before the required resources are ready.

`asyncio.Event` provides a simple notification mechanism.

## 3. Understanding asyncio.Event

An event maintains a Boolean state:

- Unset: The event is False.
- Set: The event is True.

When an event is unset, tasks calling `await event.wait()` must wait.

When another task calls `event.set()`, all tasks currently waiting on that event are awakened.

The event remains set until someone calls `event.clear()`.

## 4. Important Methods

| Method | Purpose |
|---|---|
| `asyncio.Event()` | Creates an event object. |
| `event.set()` | Sets the event and wakes waiting tasks. |
| `event.wait()` | Waits until the event becomes set. |
| `event.clear()` | Resets the event to an unset state. |
| `event.is_set()` | Returns whether the event is currently set. |

## 5. Practical Implementation

Create a file named `async_event_signal.py`.

```python
import asyncio


async def security_service(event):

    print("Security service: Initializing...")

    await asyncio.sleep(3)

    print("Security service: Ready")

    event.set()


async def monitoring_task(task_id, event):

    print(f"Monitoring task {task_id}: Waiting for service")

    await event.wait()

    print(f"Monitoring task {task_id}: Service is ready")

    print(f"Monitoring task {task_id}: Starting monitoring")


async def main():

    service_ready = asyncio.Event()

    async with asyncio.TaskGroup() as tg:

        tg.create_task(security_service(service_ready))

        for task_id in range(1, 4):
            tg.create_task(
                monitoring_task(task_id, service_ready)
            )

    print("All tasks completed")


asyncio.run(main())
```

### Execution

Run:

```powershell
python module-5/async_event_signal.py
```

### Expected Behaviour

1. The security service begins initialization.
2. Three monitoring tasks start and wait for the event.
3. The security service completes initialization.
4. The service calls `event.set()`.
5. All waiting monitoring tasks resume.
6. All tasks complete.

The exact order of printed messages may vary.

## 6. Understanding the Execution Flow

### Step 1: Create an Event

```python
service_ready = asyncio.Event()
```

The event is initially unset.

### Step 2: Make Tasks Wait

```python
await event.wait()
```

Each monitoring task waits until the event becomes set.

### Step 3: Signal Completion

```python
event.set()
```

The security service sets the event after initialization.

### Step 4: Resume Waiting Tasks

All tasks waiting on that event are awakened and can continue execution.

## 7. Event vs Queue vs Semaphore

| Feature | Event | Queue | Semaphore |
|---|---|---|---|
| Main purpose | Send a shared signal | Store and transfer items | Limit concurrent access |
| Stores individual messages | No | Yes | No |
| Wakes waiting tasks | Yes | When an item becomes available | When a permit becomes available |
| Typical use | Service readiness | Background job processing | Resource control |

## 8. Common Mistakes and Misconceptions

1. `event.set()` does not create a new task.
2. `event.wait()` suspends the current task without blocking the event loop.
3. An event does not store messages.
4. An event remains set until `event.clear()` is called.
5. Multiple waiting tasks can resume after the same event is set.
6. Calling `event.set()` repeatedly does not count or accumulate signals.

## 9. Real-World Applications

`asyncio.Event` can be useful in:

- Application initialization.
- Background service coordination.
- Monitoring systems.
- Asynchronous workflow management.
- Graceful shutdown signalling.
- Waiting for resources to become available.

## 10. Key Takeaways

- `asyncio.Event` provides asynchronous task coordination.
- An event has two states: set and unset.
- `event.wait()` waits for the signal.
- `event.set()` wakes waiting tasks.
- `event.clear()` resets the event.
- One event can wake multiple waiting tasks.
- Events communicate signals rather than storing individual messages.

## 11. Official Documentation

Python Documentation:

https://docs.python.org/3/library/asyncio-sync.html#asyncio.Event

Relevant reference:

`asyncio.Event`

---

