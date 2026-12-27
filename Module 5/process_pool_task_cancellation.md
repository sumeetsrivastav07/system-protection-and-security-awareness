# ProcessPoolExecutor Task Cancellation

## 1. Objective

Understand how to cancel pending tasks submitted
to Python's ProcessPoolExecutor.

## 2. What Is Task Cancellation?

When a function is submitted using executor.submit(),
Python returns a Future object.

A Future represents the execution state and eventual
result of the submitted operation.

A pending Future may be cancelled before its
execution begins.

## 3. Important Python Methods

### future.cancel()

Attempts to cancel a pending operation.

Returns True if cancellation succeeds.

Returns False if the task is already running
or has completed.

### future.cancelled()

Returns True if the Future was successfully cancelled.

### future.done()

Returns True if the Future has completed or
has been cancelled.

### future.result()

Retrieves the operation result.

Raises CancelledError if the Future was cancelled.

### executor.shutdown(cancel_futures=True)

Cancels pending futures that have not started
when the executor shuts down.

Running tasks are not automatically terminated.

## 4. Implementation

File:

`process_pool_task_cancellation.py`

The example creates a ProcessPoolExecutor
with one worker.

Four dataset analysis tasks are submitted.

Because only one worker is available, the first
task starts while the remaining tasks wait.

The parent attempts to cancel the pending tasks.

The first task completes normally, while the
remaining tasks are cancelled.

## 5. Why Use One Worker?

Using one worker makes the demonstration
predictable.

Only one task can execute at a time.

This keeps the remaining submitted tasks pending
long enough to demonstrate cancellation.

## 6. Important Distinction

Cancelling a Future is not the same as terminating
a running operating-system process.

Future.cancel() generally succeeds only before
the submitted operation begins execution.

Running tasks need a separate cooperative
cancellation design if they must stop early.

## 7. Practical Applications

- Cancelling unnecessary batch operations.
- Managing processing queues.
- Implementing user-controlled cancellation.
- Avoiding unnecessary computation.
- Improving automation resource management.

## 8. Key Learning

ProcessPoolExecutor supports cancellation of
pending work through Future objects.

Applications must distinguish between pending,
running, completed and cancelled operations.