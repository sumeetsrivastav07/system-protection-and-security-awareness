# Machine-Readable JSON Reporting with Python

## Objective
Understand how to generate structured JSON reports using Python's built-in JSON module.

## What Is JSON?
JSON (JavaScript Object Notation) is a lightweight data-interchange format used to represent structured information.

## Practical Implementation
Created `json_file_reporter.py`, a utility that generates a JSON report containing:

- Execution status
- Report generation timestamp
- File name
- File extension
- File size
- SHA-256 hash

## Important Components

| Component | Purpose |
|---|---|
| json.dumps() | Converts Python objects into JSON strings |
| json.loads() | Converts JSON strings into Python objects |
| json.dump() | Writes JSON data to a file |
| json.load() | Reads JSON data from a file |
| indent | Controls JSON formatting |

## Commands Tested

```powershell
python json_file_reporter.py --file README.md

python json_file_reporter.py --file README.md > file_report.json

python -m json.tool file_report.json

python json_file_reporter.py --file missing.txt
```

## Important Concepts

- JSON supports structured data exchange.
- Python dictionaries can be serialized into JSON.
- Machine-readable reports simplify automation.
- Standard output and standard error should be handled separately.

## Security Considerations

1. Avoid exposing passwords, tokens or other sensitive information in reports.
2. Validate data before processing it.
3. Keep generated reports appropriately protected.
4. Separate machine-readable output from diagnostic messages.
5. Handle invalid paths and serialization errors appropriately.

## Key Learning
Structured JSON output allows independent Python utilities to exchange information and integrate with larger automation systems.