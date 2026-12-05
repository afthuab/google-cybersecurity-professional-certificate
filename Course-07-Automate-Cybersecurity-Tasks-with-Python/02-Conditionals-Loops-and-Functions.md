# Conditionals, Loops, and Functions

## 1. Conditional statements (`if`, `elif`, `else`)

Conditional statements let a script make decisions based on log values or thresholds.

```python
failed_attempts = 6

if failed_attempts >= 5:
    print("Alert: possible brute-force activity")
elif failed_attempts >= 3:
    print("Warning: monitor login attempts")
else:
    print("Normal login activity")
```

Logical operators (`and`, `or`, `not`) combine multiple checks:

```python
if failed_attempts >= 5 and country != "US":
    print("High-priority review required")
```

## 2. Iterative statements (`for` and `while` loops)

- **`for` loop:** Repeats an action for each item in a sequence (such as a list of IP addresses or lines in a file).
- **`while` loop:** Repeats an action as long as a condition stays `True`.

```python
suspicious_ips = ["203.0.113.10", "203.0.113.24", "203.0.113.55"]

for ip in suspicious_ips:
    print("Checking firewall rules for:", ip)
```

Loop control keywords:
- `break`: Exits the loop immediately once a target condition is met.
- `continue`: Skips the rest of the current iteration and moves to the next item.

## 3. Functions and modules

Functions group reusable logic under a clear name using `def` and return results with `return`.

```python
def is_high_risk_login(failed_count, is_admin):
    if failed_count >= 5 or (failed_count >= 3 and is_admin):
        return True
    return False

print(is_high_risk_login(3, True))  # Output: True
```

Python also includes built-in functions (`len()`, `sorted()`, `max()`, `min()`, `range()`) and standard library modules (`re`, `os`, `statistics`, `glob`) imported with `import`.

## 4. Key point

Combining functions, `for` loops, and `if` checks turns one-off log checks into repeatable scripts that work across entire files.

## References

- [Python 3 Documentation – More Control Flow Tools](https://docs.python.org/3/tutorial/controlflow.html)
- [Python Standard Library Reference](https://docs.python.org/3/library/index.html)
