# Python Basics for Cybersecurity

## 1. Why use Python in security work?

Security teams deal with repetitive tasks such as checking IP allow lists, parsing login logs, and comparing file hashes. Python helps automate those checks so analysts spend less time copying and filtering data by hand.

## 2. Basic data types

| Data type | Python name | Example | Common security use |
|---|---|---|---|
| String | `str` | `"203.0.113.15"` | Usernames, IP addresses, log lines, file paths |
| Integer | `int` | `443` | Port numbers, failed login counts, HTTP status codes |
| Float | `float` | `8.5` | CVSS severity scores, average response times |
| Boolean | `bool` | `True` / `False` | Account active status, alert match flags |
| List | `list` | `["198.51.100.1", "198.51.100.2"]` | IP allow lists, blocked domains, parsed log entries |

## 3. Variables and basic output

Variables store values so scripts can reuse or update them. Python infers the data type automatically when a value is assigned.

```python
device_id = "WKS-104"
failed_logins = 4
is_locked = False

print("Host:", device_id)
print("Type of failed_logins:", type(failed_logins))
```

Output:

```text
Host: WKS-104
Type of failed_logins: <class 'int'>
```

## 4. Common operators

- **Assignment (`=`):** Assigns a value to a variable (`port = 22`).
- **Arithmetic (`+`, `-`, `*`, `/`, `%`):** Performs calculations such as counting total events or computing rates.
- **Comparison (`==`, `!=`, `<`, `>`, `<=`, `>=`):** Compares two values and returns `True` or `False`.

## 5. Key point

Choosing the right data type—such as keeping port numbers as integers and IP lists as Python lists—makes filtering and comparison logic straightforward.

## References

- [Python 3 Official Tutorial – An Informal Introduction to Python](https://docs.python.org/3/tutorial/introduction.html)
