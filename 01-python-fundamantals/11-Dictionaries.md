# 📖 Dictionaries

## 🎯 Learning Objectives

After completing this chapter, you will be able to:

- Understand what dictionaries are.
- Create and access dictionaries.
- Add, update, and remove key-value pairs.
- Use common dictionary methods.
- Iterate through dictionaries.
- Apply dictionaries in real-world DevOps automation.

---

# 📖 What is a Dictionary?

A **dictionary** is a collection of data stored as **key-value pairs**.

Unlike lists and tuples, dictionaries do not use indexes to access values.

Instead, values are accessed using **keys**.

Example:

```python
server = {
    "name": "web01",
    "region": "ap-south-1",
    "status": "Running"
}
```

Here:

- `"name"` is the key.
- `"web01"` is the value.

---

# 🤔 Why Do We Need Dictionaries?

Imagine storing server information in a list.

```python
server = [
    "web01",
    "ap-south-1",
    "Running"
]
```

What does index `1` represent?

Without documentation, it's difficult to know.

Now compare it with a dictionary.

```python
server = {
    "name": "web01",
    "region": "ap-south-1",
    "status": "Running"
}
```

The meaning of every value is clear.

Dictionaries make programs more readable and easier to maintain.

---

# 📋 Dictionary Characteristics

- Stores data as **key-value pairs**
- Keys must be unique
- Values can be duplicated
- Dictionaries are mutable
- Dictionaries preserve insertion order (Python 3.7+)

---

# 📝 Creating Dictionaries

Example

```python
server = {
    "name": "web01",
    "region": "ap-south-1",
    "status": "Running"
}
```

Dictionary with different data types

```python
instance = {
    "name": "web01",
    "cpu": 2,
    "running": True,
    "memory": 4.0
}
```

---

# 🔍 Accessing Values

Using square brackets

```python
server = {
    "name": "web01",
    "status": "Running"
}

print(server["name"])
```

Output

```text
web01
```

---

Using `get()`

```python
print(server.get("status"))
```

Output

```text
Running
```

---

Why use `get()`?

If a key does not exist:

```python
print(server.get("ip"))
```

Output

```text
None
```

Using square brackets:

```python
print(server["ip"])
```

Raises a `KeyError`.

---

# ✏️ Updating Values

```python
server = {
    "status": "Stopped"
}

server["status"] = "Running"

print(server)
```

Output

```text
{'status': 'Running'}
```

---

# ➕ Adding New Key-Value Pairs

```python
server = {
    "name": "web01"
}

server["region"] = "ap-south-1"

print(server)
```

Output

```text
{'name': 'web01', 'region': 'ap-south-1'}
```

---

# ❌ Removing Items

## pop()

```python
server = {
    "name": "web01",
    "status": "Running"
}

server.pop("status")

print(server)
```

---

## popitem()

Removes the last inserted key-value pair.

```python
server.popitem()
```

---

## del

```python
del server["name"]
```

---

## clear()

```python
server.clear()
```

---

# 📚 Common Dictionary Methods

| Method | Description |
|---------|-------------|
| `keys()` | Returns all keys |
| `values()` | Returns all values |
| `items()` | Returns key-value pairs |
| `get()` | Returns a value safely |
| `update()` | Updates multiple values |
| `pop()` | Removes a key |
| `clear()` | Removes all items |

---

# 🔑 Dictionary Keys

```python
server = {
    "name": "web01",
    "region": "ap-south-1",
    "status": "Running"
}

for key in server.keys():
    print(key)
```

Output

```text
name
region
status
```

---

# 📦 Dictionary Values

```python
for value in server.values():
    print(value)
```

Output

```text
web01
ap-south-1
Running
```

---

# 🔄 Dictionary Items

```python
for key, value in server.items():
    print(f"{key}: {value}")
```

Output

```text
name: web01
region: ap-south-1
status: Running
```

---

# 📏 Dictionary Length

```python
print(len(server))
```

Output

```text
3
```

---

# ☁️ Real-World DevOps Examples

## Example 1 – EC2 Instance Details

```python
instance = {
    "name": "web01",
    "region": "ap-south-1",
    "type": "t2.micro",
    "status": "Running"
}

print(instance)
```

---

## Example 2 – Docker Container

```python
container = {
    "name": "nginx",
    "image": "nginx:latest",
    "status": "Running"
}

print(container["image"])
```

---

## Example 3 – Kubernetes Pod

```python
pod = {
    "name": "frontend-pod",
    "namespace": "production",
    "status": "Running"
}

for key, value in pod.items():
    print(f"{key}: {value}")
```

---

## Example 4 – Environment Variables

```python
environment = {
    "APP_ENV": "production",
    "DEBUG": False,
    "PORT": 8080
}

print(environment)
```

---

# 📂 Nested Dictionaries

A dictionary can contain another dictionary.

```python
servers = {
    "web01": {
        "region": "ap-south-1",
        "status": "Running"
    },
    "db01": {
        "region": "us-east-1",
        "status": "Stopped"
    }
}
```

Accessing nested values

```python
print(servers["web01"]["status"])
```

Output

```text
Running
```

---

# ⚠️ Common Beginner Mistakes

## Accessing a Missing Key

Incorrect

```python
print(server["ip"])
```

Raises a `KeyError`.

Prefer

```python
print(server.get("ip"))
```

---

## Duplicate Keys

Incorrect

```python
server = {
    "name": "web01",
    "name": "web02"
}
```

Only the last value is kept.

---

## Confusing Keys and Values

Remember:

- Keys identify data.
- Values store data.

---

# ✅ Best Practices

- Use meaningful key names.
- Use lowercase keys with underscores when appropriate.
- Prefer `get()` when a key may not exist.
- Group related information in one dictionary.
- Use nested dictionaries for complex data.

---

# 📌 Real-World Use Cases

Dictionaries are commonly used for:

- AWS resource details
- Kubernetes objects
- Docker container metadata
- API responses
- JSON data
- Configuration files
- Environment variables
- Application settings

---

# 📝 Quick Notes

> 💡 **Remember**
>
> - Dictionaries store key-value pairs.
> - Keys must be unique.
> - Dictionaries are mutable.
> - Use `get()` to safely access values.
> - Use `items()` to iterate through both keys and values.

---

# 🎯 Interview Questions

1. What is a dictionary?
2. Why are dictionaries useful?
3. What is the difference between `get()` and square bracket notation?
4. Why must dictionary keys be unique?
5. What is a nested dictionary?
6. What is the purpose of `items()`?
7. How do you update a dictionary?
8. How do you remove a key-value pair?

---

# 💻 Practice Exercises

## Exercise 1

Create a dictionary representing an EC2 instance with:

- Name
- Region
- Instance Type
- Status

Print all values.

---

## Exercise 2

Update the status from `"Stopped"` to `"Running"`.

---

## Exercise 3

Add a new key named `"owner"`.

Print the updated dictionary.

---

## Exercise 4

Loop through the dictionary and print:

```text
Key : Value
```

---

## Exercise 5

Create a nested dictionary containing information for two Linux servers.

Print the status of one server.

---

# 🚀 Challenge Exercise

Create a **Server Inventory Management Program**.

Requirements:

Create a dictionary for a server containing:

- Name
- IP Address
- Region
- Operating System
- CPU Cores
- Memory (GB)
- Status

Display the information in a formatted report.

Then:

- Update the status.
- Add an `"environment"` key.
- Print all keys.
- Print all values.
- Print all key-value pairs using `items()`.

Example Output

```text
========== SERVER DETAILS ==========

Name         : web01
IP Address   : 192.168.1.10
Region       : ap-south-1
Operating OS : Amazon Linux
CPU Cores    : 2
Memory       : 4 GB
Status       : Running

====================================
```

---

# 📚 Chapter Summary

In this chapter, you learned:

- What dictionaries are
- Creating dictionaries
- Accessing values
- Adding and updating data
- Removing key-value pairs
- Dictionary methods
- Nested dictionaries
- Looping through dictionaries
- Best practices
- Common mistakes
- Real-world DevOps use cases

Dictionaries are one of the most powerful data structures in Python. They are widely used to represent structured data, making them essential for working with APIs, JSON, cloud platforms, and configuration management.

---

## ⏭️ Next Chapter

➡️ **12-Sets.md**
