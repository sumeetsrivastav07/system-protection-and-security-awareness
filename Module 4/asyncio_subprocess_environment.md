# Subprocess Environment Variables and Working Directories

## 1. Objective

Understand how to control the execution environment
of asynchronous subprocesses in Python.

## 2. Working Directory

The working directory is the directory from which
a process executes.

Python's asyncio subprocess functions support the
`cwd` parameter.

Example:

`cwd="C:\\Work\\project"`

This allows the application to specify where the
child process should start.

## 3. Environment Variables

Environment variables are configuration values
provided to running processes.

Examples include:

- Application mode
- Configuration settings
- Execution environment
- Temporary directory settings

The `env` parameter allows a subprocess to receive
a specified environment dictionary.

## 4. Important Python Components

### os.environ

Provides access to the current process environment.

### os.environ.copy()

Creates a copy of the current environment.

### os.getenv()

Reads the value of an environment variable.

### cwd

Specifies the subprocess working directory.

### env

Specifies the environment variables passed to
the subprocess.

## 5. Implementation

File:

`async_subprocess_environment.py`

The example:

1. Determines the current script directory.
2. Copies the existing environment variables.
3. Adds two custom configuration variables.
4. Launches a child Python process.
5. Specifies its working directory.
6. Passes the custom environment.
7. Captures and displays subprocess output.

## 6. Why Copy the Existing Environment?

Passing a completely new environment dictionary
may remove variables required by the child process.

Copying the existing environment preserves existing
settings while allowing selected modifications.

## 7. Security Considerations

- Avoid hardcoding passwords and API keys.
- Never commit secrets to GitHub.
- Pass only the configuration required by a subprocess.
- Remember that child processes can inherit environment
  variables from their parent.

Environment variables are configuration mechanisms,
not secure secret storage.

## 8. Practical Applications

- Running external utilities in specific directories.
- Configuring automation scripts.
- Managing development and production settings.
- Launching isolated command-line workflows.
- Controlling subprocess configuration.

## 9. Key Learning

The `cwd` and `env` parameters provide control over
where a subprocess executes and which configuration
values it receives.