# Inter-Process Synchronization Using multiprocessing.Event

## 1. Overview

Python multiprocessing.Event is a synchronization primitive
used to signal between independent processes.

It maintains an internal Boolean flag.

Processes can wait until another process signals that
a particular condition has occurred.

## 2. Why Is Event Useful?

Events are useful when one process needs to notify another
process that it can continue its execution.

Example applications:

- Service readiness notification
- Background worker coordination
- Security monitoring startup
- Multi-process task coordination
- Graceful workflow signalling

## 3. Important Event Methods

| Method | Description |
|---|---|
| set() | Sets the internal flag to True |
| clear() | Resets the flag to False |
| wait() | Waits until the flag becomes True |
| is_set() | Checks whether the flag is True |

## 4. Practical Implementation

File: multiprocessing_event_synchronization.py

The example creates two processes:

1. Security monitor process
2. Security audit worker process

The audit worker waits for the monitor to become ready.

Once initialization is complete, the monitor calls set().

The worker then continues its security audit.

## 5. How Event Works

### Creating an Event

    start_event = context.Event()

The Event initially has a False flag.

### Setting an Event

    start_event.set()

This changes the internal flag to True.

Waiting processes can then continue execution.

### Waiting for an Event

    start_event.wait()

The calling process blocks until the Event is set.

A timeout can also be provided:

    start_event.wait(timeout=5)

### Clearing an Event

    start_event.clear()

This resets the internal flag to False.

The Event does not reset automatically after wait().

## 6. Event vs Lock vs Queue

Event is used for signalling.

Lock is used for mutual exclusion and protecting
critical sections.

Queue is used for exchanging data between processes.

Choose the synchronization mechanism based on
the communication requirement.

## 7. Common Mistakes

- Forgetting to signal waiting processes.
- Assuming wait() automatically resets an Event.
- Clearing an Event at the wrong time.
- Using Event when actual message transfer is required.
- Waiting indefinitely without considering timeouts.

## 8. Reliability Considerations

A process waiting on an Event can remain blocked if
the signalling process terminates unexpectedly.

Use appropriate timeouts and process health checks
in applications where indefinite waiting is unacceptable.

## 9. Key Takeaways

- Event provides inter-process signalling.
- Its internal flag is initially False.
- set() signals waiting processes.
- wait() blocks until the Event is set.
- clear() resets the flag.
- is_set() checks the current flag.
- Event is different from Lock and Queue.

## 10. Learning Outcome

Implemented inter-process coordination using
multiprocessing.Event to notify a worker process
when a security monitoring task becomes ready.