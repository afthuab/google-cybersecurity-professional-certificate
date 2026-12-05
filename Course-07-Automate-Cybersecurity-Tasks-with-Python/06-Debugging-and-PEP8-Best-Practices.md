# Debugging and PEP 8 Best Practices

## 1. Common Python error categories

| Error type | When it happens | Example |
|---|---|---|
| Syntax error | Code violates Python grammar rules before execution starts | Missing colon `:` after an `if` or `for` statement |
| Exception (runtime error) | Syntax is valid, but an error occurs while running | `FileNotFoundError` when opening a missing log file, or `ValueError` when removing a missing list item |
| Logic error | Script runs without crashing, but produces the wrong result | Using `>` instead of `>=` on an alert threshold, or forgetting to reassign `ip_addresses = ip_addresses.split()` |

## 2. Practical debugging habits

- **Test incrementally:** Run small blocks of code as you write them instead of writing an entire script before testing.
- **Inspect values with `print()`:** Print intermediate variables and `type(var)` to confirm strings were split into lists as expected.
- **Handle expected exceptions cleanly:** Use `try` and `except` when reading external files or parsing unpredictable log lines so a single malformed line does not crash the script.

```python
try:
    with open("allow_list.txt", "r") as file:
        content = file.read()
except FileNotFoundError:
    print("Error: allow_list.txt was not found.")
```

## 3. PEP 8 style basics

**PEP 8** is Python's official style guide for keeping scripts readable when teammates review or maintain your code:

- **Indentation:** Use 4 spaces per indentation level.
- **Naming:** Use `snake_case` for variables and functions (`update_file`, `remove_list`), and `UPPER_SNAKE_CASE` for constants (`MAX_RETRIES`).
- **Comments:** Write short `#` comments explaining *why* a block exists rather than repeating obvious syntax.
- **Line length:** Keep lines concise (around 79 characters) so code is easy to read in terminals and GitHub diffs.

## 4. Key point

Clean variable names, small functions, and basic exception handling make security scripts much easier to debug and hand off to other analysts.

## References

- [PEP 8 – Style Guide for Python Code](https://peps.python.org/pep-0008/)
- [Python 3 Tutorial – Errors and Exceptions](https://docs.python.org/3/tutorial/errors.html)
