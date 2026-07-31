# 📦 Tuples

## 🎯 Learning Objectives

After completing this chapter, you will be able to:

- Understand what tuples are.
- Create and access tuples.
- Understand tuple immutability.
- Perform common tuple operations.
- Use tuple methods.
- Iterate through tuples.
- Apply tuples in real-world DevOps automation.

---

# 📖 What is a Tuple?

A **tuple** is an ordered collection of values.

Like a list, a tuple can store multiple values.

Unlike a list, a tuple is **immutable**, meaning its contents cannot be changed after creation.

Example:

```python
ports = (22, 80, 443)
```

Once created, the values inside the tuple remain the same.

---

# 🤔 Why Do We Need Tuples?

Not all data should be modified.

For example:

- Default SSH Port → `22`
- Linux distributions
- AWS Availability Zones
- Fixed application configuration
- Months of the year

These values usually remain constant throughout the program.

Tuples help protect such data from accidental modification.

---

# 📋 List vs Tuple

| Feature | List | Tuple |
|---------|------|-------|
| Syntax | `[]` | `()` |
| Mutable | ✅ Yes | ❌ No |
| Ordered | ✅ Yes | ✅ Yes |
| Duplicate Values | ✅ Yes | ✅ Yes |
| Performance | Good | Slightly Faster |

Choose a **list** when data changes frequently.

Choose a **tuple** when data should remain constant.

---

# 📝 Creating Tuples

A tuple is created using parentheses `()`.

Example

```python
ports = (22, 80, 443)
```

Tuple containing strings

```python
regions = (
    "ap-south-1",
    "us-east-1",
    "eu-west-1"
)
```

Tuple containing mixed data types

```python
server = (
    "web01",
    22,
    True
)
```

---

# 🔍 Accessing Tuple Elements

Tuple elements are accessed using indexes.

```python
regions = (
    "ap-south-1",
    "us-east-1",
    "eu-west-1"
)

print(regions[0])
```

Output

```text
ap-south-1
```

---

# 🔄 Negative Indexing

```python
ports = (22, 80, 443)

print(ports[-1])
```

Output

```text
443
```

---

# ✂️ Tuple Slicing

Example

```python
ports = (22, 80, 443, 8080)

print(ports[1:3])
```

Output

```text
(80, 443)
```

---

# 🔁 Looping Through a Tuple

```python
ports = (22, 80, 443)

for port in ports:
    print(port)
```

Output

```text
22
80
443
```

---

# 📏 Tuple Length

Use the `len()` function.

```python
ports = (22, 80, 443)

print(len(ports))
```

Output

```text
3
```

---

# 🔍 Membership Test

Use the `in` operator.

```python
ports = (22, 80, 443)

print(22 in ports)
```

Output

```text
True
```

---

# 📚 Tuple Methods

Tuples have only two built-in methods.

## count()

Counts how many times a value appears.

```python
ports = (22, 80, 80, 443)

print(ports.count(80))
```

Output

```text
2
```

---

## index()

Returns the index of the first occurrence.

```python
ports = (22, 80, 443)

print(ports.index(443))
```

Output

```text
2
```

---

# 🔒 Tuple Immutability

Once created, tuple elements cannot be modified.

Incorrect

```python
ports = (22, 80, 443)

ports[0] = 21
```

Output

```text
TypeError
```

Correct

Create a new tuple instead.

```python
ports = (21, 80, 443)

print(ports)
```

---

# 📦 Packing and Unpacking

## Packing

```python
server = ("web01", "Running", "ap-south-1")
```

---

## Unpacking

```python
name, status, region = server

print(name)
print(status)
print(region)
```

Output

```text
web01
Running
ap-south-1
```

---

# ☁️ Real-World DevOps Examples

## Example 1 – Default Ports

```python
default_ports = (
    22,
    80,
    443
)

print(default_ports)
```

---

## Example 2 – AWS Availability Zones

```python
zones = (
    "ap-south-1a",
    "ap-south-1b",
    "ap-south-1c"
)

for zone in zones:
    print(zone)
```

---

## Example 3 – Linux Distributions

```python
linux_distributions = (
    "Ubuntu",
    "Rocky Linux",
    "Amazon Linux",
    "Debian"
)

print(linux_distributions)
```

---

## Example 4 – Server Details

```python
server = (
    "web01",
    "Running",
    "ap-south-1"
)

name, status, region = server

print(f"Server : {name}")
print(f"Status : {status}")
print(f"Region : {region}")
```

---

# ⚠️ Common Beginner Mistakes

## Trying to Modify a Tuple

Incorrect

```python
ports = (22, 80)

ports[0] = 21
```

This raises a `TypeError`.

---

## Forgetting the Comma in a Single-Element Tuple

Incorrect

```python
number = (10)
```

This creates an integer.

Correct

```python
number = (10,)
```

---

## Confusing Lists and Tuples

Remember:

```python
[]
```

creates a list.

```python
()
```

creates a tuple.

---

# ✅ Best Practices

- Use tuples for fixed data.
- Use lists for frequently changing data.
- Use meaningful tuple names.
- Avoid unnecessary type conversions.
- Use tuple unpacking for cleaner code.

---

# 📌 Real-World Use Cases

Tuples are commonly used to store:

- Default network ports
- AWS Availability Zones
- Linux distributions
- Fixed application settings
- Version numbers
- Database connection details
- Coordinates and constant values

---

# 📝 Quick Notes

> 💡 **Remember**
>
> - Tuples are ordered.
> - Tuples are immutable.
> - Tuples allow duplicate values.
> - Use `()` to create tuples.
> - Tuples support indexing, slicing, and iteration.

---

# 🎯 Interview Questions

1. What is a tuple?
2. What is the difference between a list and a tuple?
3. Why are tuples immutable?
4. When should you use a tuple instead of a list?
5. What is tuple unpacking?
6. What methods are available for tuples?
7. How do you create a single-element tuple?

---

# 💻 Practice Exercises

## Exercise 1

Create a tuple containing:

- SSH Port
- HTTP Port
- HTTPS Port

Print each value.

---

## Exercise 2

Create a tuple of AWS regions.

Print the first and last region.

---

## Exercise 3

Create a tuple containing Linux distributions.

Loop through the tuple and print each distribution.

---

## Exercise 4

Create a tuple representing server information.

Use tuple unpacking to print:

- Server Name
- Status
- Region

---

## Exercise 5

Create a tuple with duplicate values.

Use `count()` to count the occurrences of one value.

---

# 🚀 Challenge Exercise

Create a **Server Configuration Program**.

Requirements:

Create a tuple containing:

- Server Name
- IP Address
- SSH Port
- AWS Region
- Status

Display the information in the following format:

```text
========= SERVER CONFIGURATION =========

Server Name : web01
IP Address  : 192.168.1.10
SSH Port    : 22
Region      : ap-south-1
Status      : Running

========================================
```

Then:

- Print the total number of configuration values.
- Use tuple unpacking to access each value.
- Verify that SSH port `22` exists using the `in` operator.

---

# 📚 Chapter Summary

In this chapter, you learned:

- What tuples are
- Creating tuples
- Indexing and slicing
- Tuple immutability
- Tuple methods
- Tuple unpacking
- Looping through tuples
- Best practices
- Common mistakes
- Real-world DevOps use cases

Tuples are an excellent choice for storing data that should remain constant throughout a program. They provide a simple and reliable way to protect configuration values from accidental modification.

---

## ⏭️ Next Chapter

➡️ **11-Dictionaries.md**
