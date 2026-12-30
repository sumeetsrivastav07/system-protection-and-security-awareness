# Inter-Process Synchronization Using multiprocessing.Lock

## 1. Overview

When multiple processes access shared data concurrently,
their operations may interfere with one another.

This can cause race conditions and inconsistent results.

Python provides multiprocessing.Lock to synchronize
access to shared resources.

A lock allows only one process at a time to enter a
protected critical section.

## 2. Why Is Lock Necessary?

Consider multiple processes incrementing a shared counter.

Without synchronization, multiple processes may read
and update the counter concurrently.

This can result in lost updates.

A lock ensures that the critical operation is performed
by only one process at a time.

## 3. Important Concepts

### Race Condition

A race condition occurs when the correctness of a program
depends on the unpredictable timing of concurrent operations.

### Critical Section

A critical section is a section of code that accesses
shared resources and requires synchronization.

### Mutual Exclusion

Mutual exclusion ensures that only one process at a time
can execute a protected critical section.

## 4. Practical Implementation

File: multiprocessing_lock_synchronization.py

The example creates four worker processes.

Each process increments a shared integer 10,000 times.

A multiprocessing.Lock protects each increment operation.

The expected final counter value is:

    4 * 10000 = 40000

The main process waits for all workers and checks
whether the actual counter matches the expected value.

## 5. How Lock Works

Create a lock:

    lock = context.Lock()

Protect a critical section:

    with lock:
        shared_counter.value += 1

The context manager automatically acquires and releases
the lock.

Other processes must wait until the current process
releases the lock.

## 6. Shared Value

The example uses:

    shared_counter = context.Value("i", 0)

The Value object provides a shared integer.

The type code "i" represents a signed integer.

The initial value is zero.

## 7. Lock vs Manager

multiprocessing.Lock is used for synchronization.

multiprocessing.Manager provides managed shared objects.

A Manager does not automatically protect every operation
against concurrent updates.

A lock can be used to coordinate access to shared resources.

## 8. Common Mistakes

- Accessing shared data without synchronization.
- Holding locks longer than necessary.
- Forgetting to release manually acquired locks.
- Protecting only part of a shared-data operation.
- Assuming locks automatically share ordinary variables.

## 9. Performance Considerations

Lock acquisition and release introduce synchronization
overhead.

Use locks only around operations that require protection.

Avoid holding a lock while performing unrelated,
slow operations.

## 10. Key Takeaways

- Race conditions can occur during concurrent updates.
- Lock provides mutual exclusion.
- A critical section contains operations that require protection.
- The with statement manages lock acquisition and release.
- Shared values can be created using multiprocessing.Value.
- All participating processes must follow the locking protocol.

## 11. Learning Outcome

Implemented inter-process synchronization using
multiprocessing.Lock and multiprocessing.Value
to safely update a shared counter.