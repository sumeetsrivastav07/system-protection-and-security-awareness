# Inter-Process Synchronization Using multiprocessing.Semaphore

## 1. Overview

A Semaphore is a synchronization primitive used to control
how many processes can access a shared resource simultaneously.

Unlike a Lock, which permits only one process at a time,
a Semaphore can allow a configurable number of processes.

## 2. Why Is Semaphore Useful?

Semaphore is useful when a resource has limited capacity.

Example applications:

- Limiting simultaneous security scans
- Controlling database connections
- Restricting concurrent file processing
- Managing limited service resources
- Controlling parallel workloads

## 3. Important Semaphore Methods

| Method | Description |
|---|---|
| acquire() | Acquires an available permit |
| release() | Returns a permit |
| acquire(timeout=...) | Attempts acquisition within a time limit |

## 4. Practical Implementation

File: multiprocessing_semaphore_control.py

The example creates eight worker processes.

Each worker represents a security scanning task.

A Semaphore is initialized with three permits.

Therefore, no more than three workers can execute
the protected scanning section simultaneously.

## 5. How Semaphore Works

Create a Semaphore:

    semaphore = context.Semaphore(3)

This initializes three available permits.

Acquire a permit:

    semaphore.acquire()

If a permit is available, the process acquires it.

Otherwise, the process waits.

Release a permit:

    semaphore.release()

This returns a permit to the Semaphore.

## 6. Using Semaphore as a Context Manager

Example:

    with semaphore:
        perform_security_scan()

The context manager acquires the permit when entering
the block and releases it when leaving the block.

This also handles permit release when an exception occurs.

## 7. Semaphore vs Lock

A Lock permits one process to enter a protected section
at a time.

A Semaphore permits a configured number of processes
to enter a protected section simultaneously.

Use a Lock for mutual exclusion.

Use a Semaphore when a resource has limited capacity.

## 8. Common Mistakes

- Forgetting to release manually acquired permits.
- Releasing permits that were never acquired.
- Configuring an unnecessarily high concurrency limit.
- Assuming Semaphore guarantees fair scheduling.
- Using Semaphore when a Lock is sufficient.

## 9. Reliability and Performance Considerations

Choose the permit count based on the capacity of the
resource being protected.

Too many concurrent operations can overload a system.

Too few concurrent operations can unnecessarily reduce
throughput.

Use context managers to reduce the risk of accidentally
holding permits after an operation finishes.

## 10. Key Takeaways

- Semaphore controls concurrent access.
- Its initial counter determines available permits.
- acquire() obtains a permit.
- release() returns a permit.
- A context manager automatically releases the permit.
- Semaphore supports controlled parallel execution.

## 11. Learning Outcome

Implemented concurrent resource control using
multiprocessing.Semaphore to limit the number of
simultaneous security scanning processes.