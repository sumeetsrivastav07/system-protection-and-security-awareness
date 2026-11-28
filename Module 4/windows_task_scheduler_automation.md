# Windows Task Scheduler with Python

## Objective
Understand how to execute Python scripts automatically using Windows Task Scheduler.

## What Is Windows Task Scheduler?
Windows Task Scheduler is a built-in Windows utility that runs applications and scripts based on configured triggers.

## Practical Implementation

Created `scheduled_system_report.py`.

The script generates a local report containing:

- Report generation timestamp
- Operating system
- OS version
- Machine architecture
- Python version

Reports are stored in a local `reports` directory.

## Scheduling Configuration

| Setting | Configuration |
|---|---|
| Task name | Daily Python System Report |
| Trigger | Daily |
| Action | Start a program |
| Program | Python executable |
| Arguments | scheduled_system_report.py |
| Start in | Absolute module-5 directory |

## Important Concepts

- A trigger determines when a task runs.
- An action determines what the task executes.
- Arguments are passed to the executable.
- The working directory determines how relative paths are resolved.

## Security and Maintenance Considerations

1. Use trusted script paths.
2. Run tasks with the minimum permissions required.
3. Avoid embedding credentials in scripts or task arguments.
4. Configure error handling and logging.
5. Monitor task execution results.
6. Manage generated reports to prevent unnecessary storage consumption.

## Key Learning
Windows Task Scheduler can execute Python automation without requiring manual terminal interaction. It separates execution scheduling from application logic.