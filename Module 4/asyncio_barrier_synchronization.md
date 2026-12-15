# Synchronizing Tasks with asyncio.Barrier

## 1. Introduction

`asyncio.Barrier` is a synchronization primitive introduced in Python 3.11.

It allows a fixed number of asynchronous tasks to wait for each other at a particular synchronization point.

When the required number of tasks reaches the barrier, all waiting tasks are released.

### Basic Syntax

```python
barrier = asyncio.Barrier(3)

await barrier.wait()
```

The value `3` represents the number of participating tasks required to release the barrier.

## 2. Why Is asyncio.Barrier Important?

In asynchronous applications, multiple tasks sometimes need to complete one phase before moving to the next phase.

For example, a security auditing application may perform:

- File integrity checks.
- Network configuration checks.
- Security log analysis.

All three operations must finish before the application generates its final report.

A Barrier provides a synchronization point for coordinating these operations.

## 3. Understanding asyncio.Barrier

A Barrier maintains a fixed number of required participants.

When a task calls:

```python
await barrier.wait()
```

It waits until all required participants have reached the same barrier.

Once the required number of tasks arrives:

1. The barrier releases all waiting tasks.
2. Each task continues execution.
3. The barrier becomes reusable for another synchronization phase.

## 4. Important Attributes and Methods

| Component | Purpose |
|---|---|
| `asyncio.Barrier(parties)` | Creates a barrier with a fixed number of participants. |
| `barrier.wait()` | Waits until all participants arrive. |
| `barrier.parties` | Returns the configured number of participants. |
| `barrier.n_waiting` | Returns the number of tasks currently waiting. |
| `barrier.reset()` | Resets the barrier. |
| `barrier.abort()` | Breaks the barrier and wakes waiting tasks with an exception. |

## 5. Practical Implementation

Create a file named `async_barrier_synchronization.py`.

```python
import asyncio


async def security_check(check_id, delay, barrier):

    print(f"Check {check_id}: Started")

    await asyncio.sleep(delay)

    print(f"Check {check_id}: Completed")

    print(f"Check {check_id}: Waiting at barrier")

    await barrier.wait()

    print(f"Check {check_id}: Moving to next phase")


async def main():

    barrier = asyncio.Barrier(3)

    async with asyncio.TaskGroup() as tg:

        tg.create_task(security_check(1, 2, barrier))

        tg.create_task(security_check(2, 3, barrier))

        tg.create_task(security_check(3, 1, barrier))

    print("All security checks completed")


asyncio.run(main())
```

## 6. Execution

Run:

```powershell
python module-5/async_barrier_synchronization.py
```

### Expected Behaviour

1. Three security checks start concurrently.
2. Each check performs its simulated operation.
3. Completed checks wait at the barrier.
4. The barrier waits until all three tasks arrive.
5. All waiting tasks are released.
6. Each task continues to the next phase.
7. The TaskGroup waits for all tasks to finish.

The total execution time should be approximately three seconds.

The exact order of printed messages may vary.

## 7. Understanding the Execution Flow

### Step 1: Create the Barrier

```python
barrier = asyncio.Barrier(3)
```

Creates a barrier requiring three participating tasks.

### Step 2: Perform Independent Operations

```python
await asyncio.sleep(delay)
```

Each task simulates a security check with a different execution time.

### Step 3: Wait at the Barrier

```python
await barrier.wait()
```

Each completed task waits until the other participating tasks arrive.

### Step 4: Release All Tasks

When the third task reaches the barrier, all waiting tasks are released and continue execution.

## 8. Barrier vs Event vs Condition vs Lock

| Feature | Barrier | Event | Condition | Lock |
|---|---|---|---|---|
| Main purpose | Synchronize a fixed number of tasks | Send a shared signal | Coordinate based on shared state | Protect shared data |
| Fixed participant count | Yes | No | No | No |
| Supports waiting | Yes | Yes | Yes | Yes, for lock acquisition |
| Protects shared data | No | No | Yes, using an associated lock | Yes |
| Typical use | Synchronization phases | Service readiness | State-based coordination | Exclusive access |

## 9. Common Mistakes and Misconceptions

1. The configured number of participants must reach the barrier.
2. If fewer tasks arrive than expected, other tasks may wait indefinitely.
3. A Barrier does not limit concurrent access to a resource.
4. A Barrier does not replace a Lock.
5. A Barrier can be reused after a successful synchronization cycle.
6. `asyncio.Barrier` requires Python 3.11 or newer.

## 10. Real-World Applications

Barriers can be useful in:

- Multi-stage security audits.
- Coordinating independent system checks.
- Concurrent data-processing phases.
- Synchronizing background tasks.
- Batch-processing workflows.
- Multi-stage automation pipelines.

## 11. Key Takeaways

- `asyncio.Barrier` synchronizes a fixed number of asynchronous tasks.
- Tasks wait at a common synchronization point.
- All waiting tasks are released when the required number arrives.
- A Barrier can be reused for subsequent synchronization phases.
- A Barrier coordinates task execution but does not protect shared data.
- It was introduced in Python 3.11.

## 12. Official Documentation

Python Documentation:

https://docs.python.org/3/library/asyncio-sync.html#asyncio.Barrier

Relevant reference:

`asyncio.Barrier`



