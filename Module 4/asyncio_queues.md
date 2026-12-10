# Asynchronous Queues with asyncio.Queue

## 1. Introduction

`asyncio.Queue` is an asynchronous FIFO (First In, First Out) queue provided by Python's asyncio module.

It allows asynchronous tasks to exchange information safely within the same event loop.

One task can add items to the queue while another task retrieves and processes them.

### Basic Syntax

```python
queue = asyncio.Queue()

await queue.put("Security Event")

event = await queue.get()
```

FIFO means the first item inserted into the queue is generally the first item retrieved.

## 2. Why Are Asynchronous Queues Important?

In asynchronous applications, different tasks often perform different responsibilities.

For example:

- One task collects security events.
- Another task processes those events.
- Another task may generate reports.

A queue provides a communication mechanism between these tasks.

Benefits include:

- Separation of responsibilities.
- Efficient task coordination.
- Background job processing.
- Controlled workload management.
- Producer-consumer architecture.

## 3. Understanding the Producer-Consumer Pattern

The Producer-Consumer Pattern is a design pattern in which two types of tasks communicate through a shared queue.

### Producer

The producer generates data and adds it to the queue.

```python
await queue.put("FAILED_LOGIN")
```

### Consumer

The consumer retrieves data and processes it.

```python
event = await queue.get()
```

The producer and consumer can operate concurrently without needing to execute at the same speed.

## 4. Understanding asyncio.Queue

Python provides several important queue operations.

| Operation | Purpose |
|---|---|
| `asyncio.Queue()` | Creates an asynchronous queue. |
| `queue.put(item)` | Adds an item to the queue. |
| `queue.get()` | Retrieves an item from the queue. |
| `queue.task_done()` | Marks a retrieved item as processed. |
| `queue.join()` | Waits until all queued items are marked as completed. |
| `queue.qsize()` | Returns the approximate number of items currently waiting in the queue. |
| `queue.empty()` | Checks whether the queue is empty. |
| `queue.full()` | Checks whether the queue is full. |

## 5. Understanding Bounded Queues

A queue can have a maximum capacity.

Example:

```python
queue = asyncio.Queue(maxsize=3)
```

This means the queue can contain a maximum of three waiting items.

If the queue becomes full, a producer using `await queue.put()` waits until a consumer removes an item.

This provides backpressure and prevents unlimited queue growth.

## 6. Practical Implementation

Create a file named `async_event_queue.py`.

```python
import asyncio


async def event_producer(queue):

    events = [
        "LOGIN_SUCCESS",
        "FAILED_LOGIN",
        "FILE_ACCESS",
        "SUSPICIOUS_ACTIVITY",
        "LOGOUT"
    ]

    for event in events:

        await queue.put(event)

        print(f"Produced: {event}")

        await asyncio.sleep(0.5)

    await queue.put(None)


async def event_consumer(queue):

    while True:

        event = await queue.get()

        try:

            if event is None:
                print("Consumer: No more events")
                return

            print(f"Processing event: {event}")

            await asyncio.sleep(1)

        finally:
            queue.task_done()


async def main():

    queue = asyncio.Queue(maxsize=3)

    async with asyncio.TaskGroup() as tg:

        tg.create_task(event_producer(queue))
        tg.create_task(event_consumer(queue))

    await queue.join()

    print("All events processed")


asyncio.run(main())
```

### Execution

Run:

```powershell
python module-5/async_event_queue.py
```

### Expected Behaviour

1. The producer creates security events.
2. Each event is added to the queue.
3. The consumer retrieves events.
4. Each event is processed asynchronously.
5. The producer inserts `None` as a termination signal.
6. The consumer exits after receiving the termination signal.
7. The queue confirms that all retrieved items have been marked as completed.

The exact order and timing of printed messages may vary.

## 7. Understanding Queue Completion

Three operations are particularly important.

### queue.get()

Retrieves an item from the queue.

### queue.task_done()

Notifies the queue that processing of a previously retrieved item has finished.

Every successful `get()` should have a corresponding `task_done()` when processing is complete.

### queue.join()

Waits until the unfinished-task counter reaches zero.

This means all items added to the queue have been accounted for through matching `task_done()` calls.

Important: `queue.join()` does not automatically stop the producer or consumer.

## 8. Common Mistakes and Misconceptions

1. `asyncio.Queue` is not thread-safe.
2. Retrieving an item does not automatically mark it as completed.
3. Forgetting `task_done()` can cause `queue.join()` to wait indefinitely.
4. A bounded queue blocks producers when it becomes full.
5. `queue.join()` waits for task completion accounting, not for the consumer to terminate.
6. A termination signal such as `None` is an application-level convention, not a built-in queue shutdown mechanism.

## 9. Real-World Applications

Asynchronous queues are useful in:

- Security event processing.
- Background job management.
- Log collection and analysis.
- Data-processing pipelines.
- Monitoring systems.
- Concurrent automation workflows.
- Producer-consumer architectures.

## 10. Key Takeaways

- `asyncio.Queue` provides asynchronous communication between tasks.
- It follows FIFO ordering.
- Producers add items using `put()`.
- Consumers retrieve items using `get()`.
- `task_done()` marks processing as complete.
- `join()` waits until all queued items are accounted for.
- Bounded queues help control workload and provide backpressure.

## 11. Official Documentation

Python Documentation:

https://docs.python.org/3/library/asyncio-queue.html

Relevant reference:

`asyncio.Queue`

---

## Git Commit Message

