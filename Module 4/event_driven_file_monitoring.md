# Event-Driven File System Monitoring with Python

## Objective
Understand how Python can detect file system events using the Watchdog library.

## What Is Event-Driven Monitoring?
Event-driven monitoring allows an application to respond to events as they occur instead of repeatedly checking for changes.

## Library Used
Watchdog — a Python library for monitoring file system events.

## Practical Implementation
Created `file_system_monitor.py` to monitor a dedicated test directory.

The utility detects:

- File creation
- File modification
- File deletion
- File movement

## Important Components

| Component | Purpose |
|---|---|
| Observer | Monitors a directory |
| FileSystemEventHandler | Handles file system events |
| schedule() | Registers a directory for observation |
| recursive=False | Disables monitoring of subdirectories |
| observer.stop() | Stops monitoring |
| observer.join() | Waits for observer termination |

## Security Considerations

1. Monitor only directories required by the application.
2. Avoid unnecessary access to sensitive locations.
3. Treat events as indicators, not proof of malicious activity.
4. Handle observer shutdown correctly.
5. Consider combining event monitoring with file hash verification when integrity checks are required.

## Key Learning
Event-driven monitoring allows Python applications to respond automatically to file system changes and provides a foundation for more advanced monitoring utilities.