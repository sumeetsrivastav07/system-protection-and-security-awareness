# Subprocess Exit Codes and Failure Handling

## 1. Objective

Understand how parent applications detect whether
asynchronous subprocesses completed successfully.

## 2. What Is an Exit Code?

An exit code is an integer returned by a process
when it terminates.

Common conventions:

- 0: Successful execution
- 1: General failure
- 2: Incorrect usage or invalid arguments
- Other non-zero values: Application-specific failures

These conventions are common, but individual
applications can define their own exit codes.

## 3. Important Python Components

### sys.exit()

Terminates a Python process with the specified
exit status.

### process.returncode

Provides the exit status of a completed subprocess.

### process.communicate()

Collects standard output and standard error and
waits for the subprocess to finish.

### asyncio.gather()

Runs multiple asynchronous operations concurrently
and collects their results.

## 4. Implementation

File:

`async_subprocess_exit_codes.py`

The example launches three child Python processes.

Each process simulates an independent operation:

1. File Integrity Check
2. Security Log Analysis
3. Report Generation

The first and third processes return exit code 0.

The second process returns exit code 1.

The parent application inspects the return codes
and generates a final execution summary.

## 5. Standard Output vs Standard Error vs Exit Code

Standard output contains normal process output.

Standard error contains diagnostic or error output.

The exit code indicates the process's reported
execution status.

These are separate mechanisms and should not be
treated as interchangeable.

## 6. Practical Applications

- Monitoring automated security checks.
- Managing multiple external utilities.
- Detecting failed background operations.
- Generating execution summaries.
- Building reliable automation pipelines.

## 7. Common Considerations

A non-zero exit code indicates that the process
reported an unsuccessful outcome.

The exact meaning of each non-zero value depends
on the application.

Printed error messages alone do not reliably
indicate whether execution succeeded.

## 8. Key Learning

Exit-code handling allows a parent application
to make decisions based on the actual termination
status of its subprocesses.