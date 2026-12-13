# Preventing Race Conditions with asyncio.Lock

## 1. Introduction

`asyncio.Lock` is a synchronization primitive provided by Python's asyncio module.

It ensures that only one asynchronous task at a time can access a protected section of code.

Locks are particularly useful when multiple asynchronous tasks need to modify shared data.

### Basic Syntax

```python
lock = asyncio.Lock()

async with lock:
    # Protected section
    pass
```

The lock is automatically acquired when entering the block and released when leaving it.

## 2. What Is a Race Condition?

A race condition occurs when the outcome of an operation depends on the timing or ordering of concurrent operations.

Consider a shared counter:

```python
counter = 0
```

Two tasks attempt to increase it.

A simplified problematic sequence could be:

1. Task A reads the counter as 0.
2. Task B reads the counter as 0.
3. Task A calculates 1.
4. Task B calculates 1.
5. Task A writes 1.
6. Task B writes 1.

The expected value is 2, but the actual value is 1.

This is a lost update.

A lock can prevent this by allowing only one task to perform the protected read-modify-write operation at a time.

## 3. Why Is asyncio.Lock Important?

When multiple asynchronous tasks access shared data, synchronization may be necessary.

Locks help with:

- Preventing lost updates.
- Protecting shared counters.
- Managing shared application state.
- Coordinating access to shared dictionaries.
- Maintaining consistency during asynchronous operations.

## 4. Understanding asyncio.Lock

A Lock has two basic states:

- Unlocked: A task can acquire it.
- Locked: Other tasks attempting to acquire it must wait.

When a task acquires the lock, it enters the protected section.

After the task releases the lock, another waiting task can acquire it.

### Important Methods

| Method | Purpose |
|---|---|
| `asyncio.Lock()` | Creates a lock object. |
| `lock.acquire()` | Acquires the lock asynchronously. |
| `lock.release()` | Releases an acquired lock. |
| `lock.locked()` | Checks whether the lock is currently acquired. |
| `async with lock` | Automatically acquires and releases the lock. |

## 5. Practical Implementation

Create a file named `async_lock_synchronization.py`.

```python
import asyncio


async def update_counter(task_id, shared_data, lock):

    for _ in range(1000):

        async with lock:

            current_value = shared_data["counter"]

            await asyncio.sleep(0)

            shared_data["counter"] = current_value + 1

    print(f"Task {task_id}: Completed")


async def main():

    shared_data = {"counter": 0}

    lock = asyncio.Lock()

    tasks = [
        update_counter(i, shared_data, lock)
        for i in range(1, 6)
    ]

    await asyncio.gather(*tasks)

    print("Final Counter:", shared_data["counter"])


asyncio.run(main())
```

### Execution

Run:

```powershell
python module-5/async_lock_synchronization.py
```

### Expected Output

```text
Task 1: Completed
Task 2: Completed
Task 3: Completed
Task 4: Completed
Task 5: Completed
Final Counter: 5000
```

The task completion order may vary.

### Understanding the Result

- Five asynchronous tasks are created.
- Each task increments the shared counter 1,000 times.
- The Lock ensures that only one task performs the protected update at a time.
- Every update is preserved.
- The final counter value is 5,000.

## 6. Understanding the Important Code

### Creating the Lock

```python
lock = asyncio.Lock()
```

Creates a lock that can be shared between asynchronous tasks.

### Acquiring the Lock

```python
async with lock:
```

Acquires the lock before executing the protected section.

If another task already holds the lock, the current task waits.

### Releasing the Lock

When execution leaves the `async with` block, the lock is automatically released.

This also happens when an exception exits the block.

## 7. Lock vs Semaphore vs Event

| Feature | Lock | Semaphore | Event |
|---|---|---|---|
| Main purpose | Exclusive access | Limit concurrent access | Send a shared signal |
| Concurrent access | One task | Configured number of tasks | No access limit |
| Stores messages | No | No | No |
| Typical use | Protect shared data | Control resource usage | Coordinate task readiness |

## 8. Common Mistakes and Misconceptions

1. A Lock does not automatically make CPU-intensive operations execute in parallel.
2. Holding a lock for too long can reduce application concurrency.
3. Forgetting to release a manually acquired lock can block other tasks indefinitely.
4. `asyncio.Lock` is not reentrant.
5. `asyncio.Lock` is not thread-safe.
6. Not every shared variable requires a lock; use synchronization when an operation can actually be interrupted or interleaved in a way that affects correctness.

## 9. Real-World Applications

Locks are useful in:

- Shared counter updates.
- Security event tracking.
- Background job coordination.
- Shared configuration management.
- In-memory data management.
- Asynchronous application state management.

## 10. Key Takeaways

- `asyncio.Lock` provides exclusive access to a protected section.
- It helps prevent race conditions.
- Multiple tasks can share the same Lock.
- `async with lock` automatically handles acquisition and release.
- Locks are useful when multiple asynchronous tasks modify shared data.
- Locks do not provide CPU parallelism.

## 11. Official Documentation

Python Documentation:

https://docs.python.org/3/library/asyncio-sync.html#asyncio.Lock

Relevant reference:

`asyncio.Lock`

---

