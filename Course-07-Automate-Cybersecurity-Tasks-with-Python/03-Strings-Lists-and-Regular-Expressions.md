# Strings, Lists, and Regular Expressions

## 1. Working with strings

Security logs are mostly text, so string indexing, slicing, and methods are used constantly to clean and extract fields.

| Method | What it does | Example |
|---|---|---|
| `.lower()` / `.upper()` | Converts text case for consistent matching | `"ADMIN".lower()` -> `"admin"` |
| `.strip()` | Removes leading/trailing spaces and newline characters (`\n`) | `" 198.51.100.5\n".strip()` -> `"198.51.100.5"` |
| `.split()` | Splits a string into a list (defaults to whitespace) | `"a b c".split()` -> `["a", "b", "c"]` |
| `.join()` | Joins elements of a list into one string | `" ".join(["10.0.0.1", "10.0.0.2"])` |
| `.replace()` | Replaces matching substrings | `"user=admin".replace("user=", "")` -> `"admin"` |
| `.find()` / `.index()` | Returns starting index of a substring | `"alert: ssh".find("ssh")` -> `7` |

## 2. Working with lists

Lists store ordered collections that can be modified in place.

```python
allow_list = ["198.51.100.10", "198.51.100.11", "198.51.100.12"]

allow_list.append("198.51.100.15")   # Add a new IP at the end
allow_list.remove("198.51.100.11")   # Remove a specific IP value
print(allow_list[0])                 # Access the first element
```

## 3. Regular expressions (`re` module)

Regular expressions (regex) search text for patterns rather than fixed words—useful for pulling IP addresses, timestamps, or user IDs out of messy logs.

| Pattern | Matches |
|---|---|
| `\d` | Any digit (`0–9`) |
| `\w` | Any word character (letters, digits, underscore) |
| `\s` | Any whitespace character (space, tab, newline) |
| `+` | One or more occurrences of the preceding pattern |
| `*` | Zero or more occurrences of the preceding pattern |
| `\.` | A literal period (escaped because `.` normally matches any character) |

### Example: Extracting IPv4 patterns from sample log text

```python
import re

log_text = "Failed login from 203.0.113.42 and blocked probe from 198.51.100.19"
found_ips = re.findall(r"\d+\.\d+\.\d+\.\d+", log_text)

print(found_ips)
```

Output:

```text
['203.0.113.42', '198.51.100.19']
```

## 4. Key point

`.split()` and `.join()` handle structured space- or comma-separated lists cleanly, while `re.findall()` pulls specific patterns like IP addresses from unstructured text.

## References

- [Python 3 Documentation – String Methods](https://docs.python.org/3/library/stdtypes.html#string-methods)
- [Python 3 Documentation – Regular Expression Operations (`re`)](https://docs.python.org/3/library/re.html)
