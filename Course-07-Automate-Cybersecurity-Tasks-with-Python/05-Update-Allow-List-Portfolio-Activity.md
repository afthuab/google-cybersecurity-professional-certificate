# Portfolio Activity: Update a File Through a Python Algorithm

## 1. Project description

In this portfolio activity, I wrote a Python algorithm to automatically update an IP address allow list (`allow_list.txt`) used to control access to a restricted subnetwork. Whenever employees change roles or leave the organization, their IP addresses are added to a `remove_list` and must be removed from `allow_list.txt`.

This write-up is an independently documented summary of the Course 7 Module 4 portfolio activity (*Update a file through a Python algorithm*). All IP addresses shown below are simulated/documentation-only examples.

## 2. Algorithm workflow

1. **Open and read the file:** Open `allow_list.txt` in read mode (`"r"`) using a `with` statement and load its text into a variable with `.read()`.
2. **Convert string to list:** Use `.split()` to break the string of space-separated IP addresses into a Python list so each IP can be checked cleanly.
3. **Iterate and remove matching IPs:** Loop through `remove_list`; if an IP exists in `ip_addresses`, remove it using `.remove()`.
4. **Convert list back to string:** Join the remaining IP addresses into a formatted string with `" ".join(ip_addresses)`.
5. **Rewrite the updated file:** Open `allow_list.txt` in write mode (`"w"`) and save the updated string with `.write()`.

## 3. Python implementation

```python
def update_file(import_file, remove_list):
    # Open the allow list file and read its contents into a string
    with open(import_file, "r") as file:
        ip_addresses = file.read()

    # Convert the string into a list of individual IP addresses
    ip_addresses = ip_addresses.split()

    # Remove each IP address present in remove_list
    for element in remove_list:
        if element in ip_addresses:
            ip_addresses.remove(element)

    # Convert the updated list back into a space-separated string
    ip_addresses = " ".join(ip_addresses)

    # Overwrite the original file with the updated allow list
    with open(import_file, "w") as file:
        file.write(ip_addresses)
```

## 4. Simulated test run and verification

To verify the function, I created a sample `allow_list.txt` and tested removing two revoked IP addresses:

```python
# Sample data setup (documentation-only IP addresses)
sample_allow_list = "198.51.100.10 198.51.100.14 198.51.100.22 198.51.100.35 198.51.100.41"
with open("allow_list.txt", "w") as f:
    f.write(sample_allow_list)

# IPs to revoke
remove_list = ["198.51.100.14", "198.51.100.35", "198.51.100.99"]

# Run the update algorithm
update_file("allow_list.txt", remove_list)

# Verify the updated file contents
with open("allow_list.txt", "r") as f:
    print(f.read())
```

Output:

```text
198.51.100.10 198.51.100.22 198.51.100.41
```

Checking `if element in ip_addresses:` before calling `.remove(element)` prevents a `ValueError` if an IP in `remove_list` (such as `198.51.100.99`) was already removed earlier.

## 5. Summary

Wrapping the file-reading, list-filtering, and file-writing steps inside `update_file()` replaces manual text edits with a repeatable check that reduces human error when revoking network access.

## References

- [Python 3 Documentation – Input and Output (`open`)](https://docs.python.org/3/tutorial/inputoutput.html#reading-and-writing-files)
- [Python 3 Documentation – Data Structures (`list.remove`)](https://docs.python.org/3/tutorial/datastructures.html)
