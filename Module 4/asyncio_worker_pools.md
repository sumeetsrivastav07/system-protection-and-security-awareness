# Building an Asynchronous Worker Pool with asyncio

## 1. Introduction

An asynchronous worker pool is a group of worker tasks that process items from a shared queue.

Instead of using one worker to process every task, multiple workers retrieve and process tasks concurrently.

Python's `asyncio.Queue` and `asyncio.TaskGroup` can be combined to build a simple asynchronous worker pool.

## 2. Why Are Worker Pools Important?

When an application receives many tasks, processing them sequentially can create delays.

Multiple workers help distribute the workload.

Benefits include:

- Concurrent task processing.
- Better utilisation of asynchronous I/O.
- Separation of task production and processing.
- Controlled workload management.
- Improved throughput for suitable workloads.

## 3. Understanding Worker Pool Architecture

A basic worker pool contains three components.

### Producer

The producer creates tasks and places them into a queue.

```python
await queue.put("SECURITY_EVENT_1")
```

### Queue

The queue stores tasks until a worker retrieves them.

```python
queue = asyncio.Queue(maxsize=5)
```

### Workers

Workers retrieve tasks and process them.

```python
event = await queue.get()
```

Multiple workers can retrieve different items from the same queue.

## 4. How Multiple Workers Operate

Consider a system with:

- 1 producer.
- 1 shared queue.
- 3 workers.
- 10 security events.

The producer adds events to the queue.

The workers retrieve available events and process them concurrently.

When a worker finishes an event, it retrieves another available event.

This continues until all events have been processed.

## 5. Practical Implementation

Create a file named `async_worker_pool.py`.

```python
import asyncio


async def producer(queue):

    for event_id in range(1, 11):

        event = f"SECURITY_EVENT_{event_id}"

        await queue.put(event)

        print(f"Produced: {event}")

    # Send one termination signal to each worker.
    for _ in range(3):
        await queue.put(None)


async def worker(worker_id, queue):

    while True:

        event = await queue.get()

        try:

            if event is None:
                print(f"Worker {worker_id}: Shutting down")
                return

            print(f"Worker {worker_id} processing {event}")

            await asyncio.sleep(2)

            print(f"Worker {worker_id} completed {event}")

        finally:
            queue.task_done()


async def main():

    queue = asyncio.Queue(maxsize=5)

    async with asyncio.TaskGroup() as tg:

        for worker_id in range(1, 4):
            tg.create_task(worker(worker_id, queue))

        tg.create_task(producer(queue))

        await queue.join()

    print("All events processed successfully")


asyncio.run(main())
```

## 6. Execution

Run the script:

```powershell
python module-5/async_worker_pool.py
```

### Expected Behaviour

1. The producer generates 10 security events.
2. Events are inserted into the shared queue.
3. Three workers retrieve events.
4. Each worker processes its assigned event.
5. Workers continue retrieving available events.
6. The producer inserts three termination signals.
7. Each worker receives one termination signal and exits.
8. The program finishes after all queue items are accounted for.

The exact order of printed messages may vary.

## 7. Understanding the Important Components

| Component | Purpose |
|---|---|
| `asyncio.Queue()` | Creates the shared task queue. |
| `maxsize=5` | Limits the number of waiting items in the queue. |
| `producer()` | Generates and inserts tasks into the queue. |
| `worker()` | Retrieves and processes tasks. |
| `queue.get()` | Retrieves an item from the queue. |
| `queue.task_done()` | Marks an item as processed. |
| `queue.join()` | Waits until all queued items are accounted for. |
| `asyncio.TaskGroup()` | Manages the producer and worker tasks. |
| `None` | Acts as a worker termination signal. |

## 8. Why Are Multiple Termination Signals Required?

In this implementation, three workers are running.

When the producer finishes creating events, it inserts three `None` values into the queue.

Each worker retrieves one `None` value and exits.

We need three termination signals because each worker must receive its own signal.

If we inserted only one signal, only one worker would receive it. The other workers could remain waiting indefinitely.

## 9. Common Mistakes and Misconceptions

1. Multiple workers do not automatically guarantee better performance.
2. All workers retrieve items from the same queue.
3. Every successful `queue.get()` must have a corresponding `queue.task_done()`.
4. Each worker needs a termination signal in this implementation.
5. A bounded queue limits waiting items, not the number of active workers.
6. Async worker pools provide concurrency but do not automatically provide CPU parallelism.

## 10. Real-World Applications

Asynchronous worker pools are useful in:

- Security event processing.
- Log analysis systems.
- Background job processing.
- File processing pipelines.
- Data collection systems.
- Monitoring applications.
- Concurrent API operations.

## 11. Key Takeaways

- A worker pool consists of multiple workers processing tasks.
- Workers can share one asynchronous queue.
- Producers add tasks to the queue.
- Workers retrieve and process tasks.
- `queue.task_done()` maintains task completion accounting.
- Termination signals allow workers to exit cleanly.
- `asyncio.TaskGroup` manages the lifetime of the worker tasks.

## 12. Official Documentation

Python Documentation:

https://docs.python.org/3/library/asyncio-queue.html

https://docs.python.org/3/library/asyncio-task.html#task-groups

Relevant references:

- `asyncio.Queue`
- `asyncio.TaskGroup`
- `asyncio.create_task()`

---

## Git Commit Message

