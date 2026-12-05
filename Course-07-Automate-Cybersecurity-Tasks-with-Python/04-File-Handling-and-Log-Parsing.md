# File Handling and Log Parsing in Python

## 1. Opening and closing files safely

Python uses `open()` together with the `with` statement to read or write files. Using `with` automatically closes the file once the indented block finishes, even if an error occurs.

| Mode | Purpose | Behavior |
|---|---|---|
| `"r"` | Read | Opens an existing file for reading (default mode) |
| `"w"` | Write | Creates a new file or **overwrites** an existing file from the start |
| `"a"` | Append | Adds new content to the end of a file without deleting existing lines |

## 2. Reading and writing text files

```python
# Read the entire contents of a file into a single string
with open("sample_logs.txt", "r") as file:
    log_data = file.read()

# Write updated output back to a file
with open("filtered_alerts.txt", "w") as out_file:
    out_file.write("203.0.113.42 - flagged for review\n")
```

## 3. Parsing a simulated log file

This short example reads a fictional log file and counts how many times each IP appears in failed login lines (using RFC 5737 documentation-only addresses):

```python
sample_lines = [
    "2026-11-20 08:01:12 FAIL user=admin ip=203.0.113.42",
    "2026-11-20 08:01:19 FAIL user=admin ip=203.0.113.42",
    "2026-11-20 08:02:05 OK user=analyst ip=198.51.100.10",
    "2026-11-20 08:03:44 FAIL user=guest ip=203.0.113.77",
]

failed_ips = []

for line in sample_lines:
    if "FAIL" in line:
        parts = line.split()
        ip_part = parts[3].replace("ip=", "")
        failed_ips.append(ip_part)

print("Failed login IPs:", failed_ips)
```

Output:

```text
Failed login IPs: ['203.0.113.42', '203.0.113.42', '203.0.113.77']
```

## 4. Key point

Always check whether `"w"` or `"a"` is needed before writing files—`"w"` replaces the entire file, which is ideal for rewriting updated allow lists, while `"a"` is safer for ongoing audit logs.

## References

- [Python 3 Tutorial – Reading and Writing Files](https://docs.python.org/3/tutorial/inputoutput.html#reading-and-writing-files)
