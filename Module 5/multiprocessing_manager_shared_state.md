# Shared State Between Processes Using multiprocessing.Manager

## 1. Overview

Python multiprocessing creates independent processes.

Each process normally has its own memory space, meaning ordinary
Python lists and dictionaries are not automatically shared.

The multiprocessing.Manager class provides managed objects
that multiple processes can access.

These objects are accessed through proxy objects.

## 2. Why Is Manager Useful?

Manager is useful when multiple processes need to update or
access common data.

Example applications:

- Security audit reports
- Parallel data processing
- Shared task status
- Configuration monitoring
- Multi-process reporting systems

## 3. Supported Managed Objects

| Method | Purpose |
|---|---|
| manager.list() | Shared list |
| manager.dict() | Shared dictionary |
| manager.Namespace() | Shared attributes |
| manager.Value() | Shared value |

## 4. Practical Implementation

File: multiprocessing_manager_shared_state.py

The example creates three worker processes:

1. File security check
2. Login security check
3. Configuration security check

Each process updates a common managed dictionary.

The main process waits for all workers and displays the
combined security report.

## 5. How Manager Works

Create a manager:

    with context.Manager() as manager:
        shared_results = manager.dict()

The manager runs a separate server process.

Workers receive proxy objects that communicate with this
manager process.

When a worker updates the dictionary, the manager maintains
the updated shared state.

## 6. Process Synchronization

Each worker is started using:

    process.start()

The main process waits using:

    process.join()

Waiting for all workers ensures that their completed updates
are available before generating the final report.

## 7. Important Nested Object Behaviour

Consider:

    shared_data["results"] = []
    shared_data["results"].append("New result")

The list retrieved from the dictionary is an ordinary list.
Its modification is not automatically propagated back.

One solution is to write the modified list back:

    results = shared_data["results"]
    results.append("New result")
    shared_data["results"] = results

Another solution is to use a nested managed list:

    shared_data["results"] = manager.list()
    shared_data["results"].append("New result")

## 8. Manager vs Queue

multiprocessing.Queue is primarily designed for exchanging
messages between processes.

multiprocessing.Manager provides managed shared objects
such as dictionaries and lists.

Choose the mechanism based on the application's
communication requirements.

## 9. Performance Considerations

Manager operations involve communication with a separate
manager process.

This introduces overhead compared with ordinary local
Python data structures.

For applications with frequent updates or large data volumes,
consider whether a queue, shared memory, or another
communication mechanism is more appropriate.

## 10. Key Takeaways

- Independent processes have separate memory spaces.
- Manager provides shared managed objects.
- manager.dict() creates a managed dictionary.
- manager.list() creates a managed list.
- Worker processes can update shared managed state.
- join() helps ensure workers finish before results are read.
- Nested ordinary objects require special care.

## 11. Learning Outcome

Implemented shared state between multiple Python processes
using multiprocessing.Manager and manager.dict().
