# 🟢 Sets

## 🎯 Learning Objectives

After completing this chapter, you will be able to:

- Understand what sets are.
- Create and use sets.
- Add and remove elements.
- Perform common set operations.
- Understand mathematical set operations.
- Apply sets in real-world DevOps automation.

---

# 📖 What is a Set?

A **set** is an unordered collection of **unique** values.

Unlike lists and tuples:

- Sets do **not** allow duplicate values.
- Sets do **not** support indexing.
- Sets are mutable, meaning you can add or remove elements.

Example

```python
ports = {22, 80, 443}
```

---

# 🤔 Why Do We Need Sets?

Imagine reading a Linux log file containing thousands of IP addresses.

Many IP addresses appear multiple times.

```text
192.168.1.10
192.168.1.20
192.168.1.10
192.168.1.30
192.168.1.20
```

Instead of storing duplicates, a set automatically keeps only unique values.

```python
ip_addresses = {
    "192.168.1.10",
    "192.168.1.20",
    "192.168.1.30"
}
```

Sets are ideal when duplicate values are not required.

---

# 📋 Set Characteristics

- Unordered
- Mutable
- No duplicate values
- Does not support indexing
- Membership testing is very fast

---

# 📝 Creating Sets

Example

```python
servers = {
    "web01",
    "web02",
    "db01"
}
```

Example with numbers

```python
ports = {
    22,
    80,
    443
}
```

Example with mixed data types

```python
data = {
    "Suraj",
    30,
    True
}
```

---

# 🚫 Duplicate Values

Sets automatically remove duplicates.

```python
ports = {
    22,
    80,
    80,
    443,
    22
}

print(ports)
```

Output

```text
{80, 443, 22}
```

> **Note:** The order of elements in a set is not guaranteed, so your output may appear in a different order.

---

# 📏 Set Length

```python
ports = {22, 80, 443}

print(len(ports))
```

Output

```text
3
```

---

# ➕ Adding Elements

Use `add()`.

```python
ports = {22, 80}

ports.add(443)

print(ports)
```

Output

```text
{80, 443, 22}
```

---

# ➕ Adding Multiple Elements

Use `update()`.

```python
ports = {22, 80}

ports.update({443, 8080})

print(ports)
```

---

# ❌ Removing Elements

## remove()

Removes a value.

```python
ports = {22, 80, 443}

ports.remove(80)

print(ports)
```

If the value does not exist, Python raises a `KeyError`.

---

## discard()

Removes a value safely.

```python
ports = {22, 80, 443}

ports.discard(21)

print(ports)
```

No error occurs if the value does not exist.

---

## pop()

Removes a random element.

```python
ports = {22, 80, 443}

removed = ports.pop()

print(f"Removed: {removed}")
print(ports)
```

Because sets are unordered, you cannot predict which element will be removed.

---

## clear()

```python
ports = {22, 80, 443}

ports.clear()

print(ports)
```

Output

```text
set()
```

---

# 🔁 Looping Through a Set

```python
servers = {
    "web01",
    "web02",
    "db01"
}

for server in servers:
    print(server)
```

Remember, the order may differ each time.

---

# 🔍 Membership Test

```python
ports = {22, 80, 443}

print(22 in ports)
```

Output

```text
True
```

---

# 📚 Mathematical Set Operations

## Union

Returns all unique elements from both sets.

```python
set1 = {22, 80}

set2 = {443, 8080}

print(set1 | set2)
```

Output

```text
{80, 443, 8080, 22}
```

---

## Intersection

Returns common elements.

```python
server1_ports = {22, 80, 443}

server2_ports = {22, 8080}

print(server1_ports & server2_ports)
```

Output

```text
{22}
```

---

## Difference

Returns values present in the first set but not the second.

```python
server1_ports = {22, 80, 443}

server2_ports = {22}

print(server1_ports - server2_ports)
```

Output

```text
{80, 443}
```

---

## Symmetric Difference

Returns elements that exist in only one set.

```python
set1 = {22, 80}

set2 = {80, 443}

print(set1 ^ set2)
```

Output

```text
{22, 443}
```

---

# ☁️ Real-World DevOps Examples

## Example 1 – Unique IP Addresses

```python
ip_addresses = {
    "192.168.1.10",
    "192.168.1.20",
    "192.168.1.10",
    "192.168.1.30"
}

print(ip_addresses)
```

---

## Example 2 – Installed Packages

```python
packages = {
    "docker",
    "git",
    "python",
    "docker"
}

print(packages)
```

---

## Example 3 – Open Ports

```python
ports = {22, 80, 443}

if 22 in ports:
    print("SSH Enabled")
```

---

## Example 4 – Comparing Installed Packages

```python
server1 = {
    "docker",
    "git",
    "python"
}

server2 = {
    "docker",
    "terraform",
    "git"
}

common_packages = server1 & server2

print(common_packages)
```

Output

```text
{'docker', 'git'}
```

---

# ⚠️ Common Beginner Mistakes

## Expecting Ordered Output

Incorrect

```python
servers = {
    "web01",
    "web02",
    "db01"
}

print(servers[0])
```

Sets do not support indexing.

---

## Using remove() Without Checking

```python
ports.remove(21)
```

Raises a `KeyError` if the value is missing.

Use `discard()` when the value may not exist.

---

## Forgetting Empty Set Syntax

Incorrect

```python
empty = {}
```

This creates a dictionary.

Correct

```python
empty = set()
```

---

# ✅ Best Practices

- Use sets when duplicate values are not needed.
- Use sets for fast membership testing.
- Use meaningful variable names.
- Avoid relying on the order of elements.
- Use set operations for comparing collections.

---

# 📌 Real-World Use Cases

Sets are commonly used to:

- Remove duplicate log entries.
- Store unique IP addresses.
- Compare installed software packages.
- Validate open network ports.
- Compare Kubernetes node labels.
- Identify unique Docker images.
- Track unique usernames.

---

# 📝 Quick Notes

> 💡 **Remember**
>
> - Sets store unique values.
> - Sets are unordered.
> - Sets do not support indexing.
> - Use `add()` to insert values.
> - Use `discard()` when a value may not exist.
> - Use set operations to compare collections.

---

# 🎯 Interview Questions

1. What is a set?
2. Why are sets unordered?
3. What is the difference between `remove()` and `discard()`?
4. What is the difference between a list and a set?
5. What is a union?
6. What is an intersection?
7. What is a symmetric difference?
8. Why are sets useful in DevOps?

---

# 💻 Practice Exercises

## Exercise 1

Create a set containing:

- SSH Port
- HTTP Port
- HTTPS Port

Print the set.

---

## Exercise 2

Add a new port (`8080`) using `add()`.

---

## Exercise 3

Create two sets of installed packages.

Print the common packages using intersection.

---

## Exercise 4

Create a set containing duplicate Linux usernames.

Print the set and observe that duplicates are removed.

---

## Exercise 5

Create two sets of AWS regions.

Print:

- Union
- Intersection
- Difference

---

# 🚀 Challenge Exercise

Create a **Package Comparison Tool**.

Requirements:

Create two sets representing packages installed on two Linux servers.

Example:

Server 1

```text
docker
git
python
nginx
```

Server 2

```text
docker
terraform
git
ansible
```

Display:

- Packages installed on both servers.
- Packages unique to Server 1.
- Packages unique to Server 2.
- Total unique packages across both servers.

Example Output

```text
========== PACKAGE REPORT ==========

Common Packages

docker
git

Only on Server 1

python
nginx

Only on Server 2

terraform
ansible

====================================
```

---

# 📚 Chapter Summary

In this chapter, you learned:

- What sets are
- Creating sets
- Adding and removing elements
- Set methods
- Membership testing
- Union, intersection, difference, and symmetric difference
- Best practices
- Common mistakes
- Real-world DevOps use cases

Sets are a powerful data structure for storing unique values and performing fast comparisons. They are especially useful in DevOps tasks such as removing duplicate log entries, comparing server configurations, and validating installed software packages.

---

## ⏭️ Next Chapter

➡️ **Mini Exercises**
