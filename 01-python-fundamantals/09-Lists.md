# 📋 Lists

## 🎯 Learning Objectives

After completing this chapter, you will be able to:

- Understand what lists are.
- Create and access lists.
- Add, update, and remove elements.
- Use common list methods.
- Slice lists.
- Iterate through lists using loops.
- Apply lists in real-world DevOps automation.

---

# 📖 What is a List?

A **list** is an ordered collection of multiple values stored in a single variable.

Lists are one of the most commonly used data structures in Python.

A list can store:

- Strings
- Numbers
- Boolean values
- Other lists
- Different data types together

Example:

```python
servers = ["web01", "web02", "db01"]
```

Instead of creating three variables:

```python
server1 = "web01"
server2 = "web02"
server3 = "db01"
```

we can store everything inside one list.

---

# 🤔 Why Do We Need Lists?

Imagine managing 100 Linux servers.

Without lists:

```python
server1 = "web01"
server2 = "web02"
server3 = "web03"
...
server100 = "web100"
```

This is difficult to maintain.

Using a list:

```python
servers = [
    "web01",
    "web02",
    "web03"
]
```

Now we can process every server using a loop.

Lists make programs cleaner, shorter, and easier to maintain.

---

# 📝 Creating Lists

A list is created using square brackets `[]`.

Example

```python
servers = ["web01", "web02", "db01"]
```

Example with numbers

```python
ports = [22, 80, 443]
```

Example with different data types

```python
data = [
    "Suraj",
    30,
    True,
    85.5
]
```

---

# 🔍 Accessing List Elements

Each element has an index.

```
Index

0        1        2

web01   web02   db01
```

Example

```python
servers = ["web01", "web02", "db01"]

print(servers[0])
```

Output

```text
web01
```

---

# 🔄 Negative Indexing

Negative indexing starts from the end.

```python
servers = ["web01", "web02", "db01"]

print(servers[-1])
```

Output

```text
db01
```

---

# ✂️ List Slicing

Syntax

```python
list[start:stop]
```

Example

```python
servers = [
    "web01",
    "web02",
    "web03",
    "db01"
]

print(servers[1:3])
```

Output

```text
['web02', 'web03']
```

---

# ✏️ Updating List Elements

Lists are **mutable**, which means they can be modified.

Example

```python
servers = ["web01", "web02", "db01"]

servers[1] = "web03"

print(servers)
```

Output

```text
['web01', 'web03', 'db01']
```

---

# ➕ Adding Elements

## append()

Adds an element at the end.

```python
servers = ["web01"]

servers.append("web02")

print(servers)
```

Output

```text
['web01', 'web02']
```

---

## insert()

Adds an element at a specific position.

```python
servers = ["web01", "db01"]

servers.insert(1, "web02")

print(servers)
```

Output

```text
['web01', 'web02', 'db01']
```

---

## extend()

Adds multiple elements from another list.

```python
servers = ["web01"]

servers.extend(["web02", "db01"])

print(servers)
```

Output

```text
['web01', 'web02', 'db01']
```

---

# ❌ Removing Elements

## remove()

Removes an element by value.

```python
servers = ["web01", "web02", "db01"]

servers.remove("web02")

print(servers)
```

---

## pop()

Removes an element by index.

```python
servers = ["web01", "web02", "db01"]

servers.pop(1)

print(servers)
```

---

## clear()

Removes all elements.

```python
servers = ["web01", "web02"]

servers.clear()

print(servers)
```

Output

```text
[]
```

---

# 📏 Finding List Length

Use the `len()` function.

```python
servers = ["web01", "web02", "db01"]

print(len(servers))
```

Output

```text
3
```

---

# 🔍 Checking Membership

Use the `in` operator.

```python
servers = ["web01", "web02", "db01"]

print("web02" in servers)
```

Output

```text
True
```

---

# 🔁 Looping Through a List

```python
servers = [
    "web01",
    "web02",
    "db01"
]

for server in servers:
    print(server)
```

Output

```text
web01
web02
db01
```

---

# 📚 Common List Methods

| Method | Description |
|---------|-------------|
| `append()` | Add one item |
| `insert()` | Insert at a specific position |
| `extend()` | Add multiple items |
| `remove()` | Remove by value |
| `pop()` | Remove by index |
| `clear()` | Remove all items |
| `sort()` | Sort the list |
| `reverse()` | Reverse the list |
| `count()` | Count occurrences |
| `index()` | Find the index of an item |

---

# Sorting Lists

```python
numbers = [10, 3, 7, 1]

numbers.sort()

print(numbers)
```

Output

```text
[1, 3, 7, 10]
```

---

# Reversing a List

```python
numbers = [1, 2, 3]

numbers.reverse()

print(numbers)
```

Output

```text
[3, 2, 1]
```

---

# ☁️ Real-World DevOps Examples

## Example 1 – Deploy to Multiple Servers

```python
servers = [
    "web01",
    "web02",
    "web03"
]

for server in servers:
    print(f"Deploying application to {server}")
```

---

## Example 2 – Check Open Ports

```python
ports = [22, 80, 443]

if 22 in ports:
    print("SSH Port Available")
```

---

## Example 3 – Store Docker Containers

```python
containers = [
    "nginx",
    "redis",
    "mysql"
]

for container in containers:
    print(container)
```

---

## Example 4 – AWS Regions

```python
regions = [
    "ap-south-1",
    "us-east-1",
    "eu-west-1"
]

print(f"Total Regions: {len(regions)}")
```

---

# ⚠️ Common Beginner Mistakes

## Accessing an Invalid Index

Incorrect

```python
servers = ["web01"]

print(servers[5])
```

Raises an `IndexError`.

---

## Removing an Item That Doesn't Exist

Incorrect

```python
servers.remove("web05")
```

Raises a `ValueError`.

---

## Confusing append() and extend()

```python
servers = ["web01"]

servers.append(["web02", "db01"])

print(servers)
```

Output

```text
['web01', ['web02', 'db01']]
```

To add individual elements, use `extend()` instead.

---

# ✅ Best Practices

- Use meaningful list names.
- Store similar types of data in one list.
- Iterate through lists using `for` loops.
- Check if an item exists before removing it.
- Keep lists organized and readable.

---

# 📌 Real-World Use Cases

Lists are commonly used to:

- Store Linux server names.
- Maintain AWS region lists.
- Process log file names.
- Store Docker container names.
- Track Kubernetes pods.
- Read file contents line by line.
- Process API response data.
- Manage user accounts.

---

# 📝 Quick Notes

> 💡 **Remember**
>
> - Lists are ordered.
> - Lists are mutable.
> - Lists allow duplicate values.
> - Indexing starts at `0`.
> - Use loops to process list elements.

---

# 🎯 Interview Questions

1. What is a list?
2. Why are lists mutable?
3. What is the difference between `append()` and `extend()`?
4. What is the difference between `remove()` and `pop()`?
5. How do you access the last element of a list?
6. How do you sort a list?
7. How do you iterate through a list?

---

# 💻 Practice Exercises

## Exercise 1

Create a list containing five Linux server names.

Print each server.

---

## Exercise 2

Add a new server using `append()`.

Display the updated list.

---

## Exercise 3

Remove a server using `remove()`.

Print the remaining servers.

---

## Exercise 4

Sort the following list:

```python
numbers = [15, 3, 22, 8, 1]
```

---

## Exercise 5

Create a list of AWS regions.

Print the total number of regions.

---

# 🚀 Challenge Exercise

Create a **Server Inventory Program**.

Requirements:

- Store five server names in a list.
- Display all servers.
- Add a new server.
- Remove one server.
- Sort the list alphabetically.
- Print the total number of servers.
- Display the final inventory.

Example Output

```text
========= SERVER INVENTORY =========

web01
web02
web03
db01
db02

Total Servers : 5

====================================
```

---

# 📚 Chapter Summary

In this chapter, you learned:

- What lists are
- Creating lists
- Indexing and slicing
- Updating list elements
- Adding and removing items
- Common list methods
- Looping through lists
- Best practices
- Common mistakes
- Real-world DevOps use cases

Lists are one of the most powerful and widely used data structures in Python. They make it easy to manage collections of related data and are fundamental to automation, cloud management, and infrastructure scripting.

---

## ⏭️ Next Chapter

➡️ **10-Tuples.md**
