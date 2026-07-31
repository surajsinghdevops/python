# ➕ Operators

## 🎯 Learning Objectives

After completing this chapter, you will be able to:

- Understand what operators are.
- Perform arithmetic calculations.
- Compare values using comparison operators.
- Make decisions using logical operators.
- Use assignment operators to update variables.
- Check membership in collections.
- Understand identity operators.
- Apply operators in real-world DevOps scenarios.

---

# 📖 What are Operators?

Operators are **special symbols** that perform operations on variables and values.

Think of operators as the **action words** in Python.

For example:

```python
5 + 3
```

The `+` operator tells Python to **add** two numbers.

Similarly,

```python
10 > 5
```

The `>` operator compares two values.

Without operators, programs cannot perform calculations, comparisons, or logical decisions.

---

# 🤔 Why Do We Need Operators?

Imagine writing an application without operators.

Can it:

- Calculate employee salaries?
- Compare passwords?
- Check CPU usage?
- Verify if a server is running?
- Count files?

The answer is **No**.

Operators allow Python to perform calculations, comparisons, and decision-making, making them essential for every program.

---

# 📚 Types of Operators

Python provides several types of operators.

| Operator Type | Purpose |
|--------------|---------|
| Arithmetic | Mathematical calculations |
| Comparison | Compare values |
| Logical | Combine multiple conditions |
| Assignment | Assign and update values |
| Membership | Check if a value exists |
| Identity | Compare object identity |

---

# ➕ Arithmetic Operators

Arithmetic operators perform mathematical calculations.

| Operator | Description | Example |
|----------|-------------|---------|
| `+` | Addition | `10 + 5` |
| `-` | Subtraction | `10 - 5` |
| `*` | Multiplication | `10 * 5` |
| `/` | Division | `10 / 5` |
| `%` | Modulus (Remainder) | `10 % 3` |
| `//` | Floor Division | `10 // 3` |
| `**` | Exponent | `2 ** 3` |

Example:

```python
a = 20
b = 6

print(a + b)
print(a - b)
print(a * b)
print(a / b)
print(a % b)
print(a // b)
print(a ** 2)
```

Output

```text
26
14
120
3.3333333333333335
2
3
400
```

---

# 💻 DevOps Example

Calculate total storage.

```python
disk1 = 100
disk2 = 250

total_storage = disk1 + disk2

print(f"Total Storage: {total_storage} GB")
```

Output

```text
Total Storage: 350 GB
```

---

# ⚖️ Comparison Operators

Comparison operators compare two values.

The result is always:

- True
- False

| Operator | Meaning |
|----------|---------|
| `==` | Equal |
| `!=` | Not Equal |
| `>` | Greater Than |
| `<` | Less Than |
| `>=` | Greater Than or Equal |
| `<=` | Less Than or Equal |

Example

```python
cpu_usage = 75

print(cpu_usage > 80)
print(cpu_usage < 80)
print(cpu_usage == 75)
print(cpu_usage != 60)
```

Output

```text
False
True
True
True
```

---

# 💻 DevOps Example

```python
disk_usage = 92

print(disk_usage > 90)
```

Output

```text
True
```

This condition could later trigger an alert or send an email.

---

# 🔗 Logical Operators

Logical operators combine multiple conditions.

| Operator | Meaning |
|----------|---------|
| `and` | Both conditions must be True |
| `or` | At least one condition must be True |
| `not` | Reverses the result |

---

## AND Operator

```python
cpu = 60
memory = 50

print(cpu < 80 and memory < 80)
```

Output

```text
True
```

---

## OR Operator

```python
cpu = 95
memory = 40

print(cpu > 90 or memory > 90)
```

Output

```text
True
```

---

## NOT Operator

```python
server_running = True

print(not server_running)
```

Output

```text
False
```

---

# 💻 DevOps Example

```python
cpu_usage = 92
memory_usage = 88

if cpu_usage > 90 and memory_usage > 80:
    print("High Resource Usage")
```

Output

```text
High Resource Usage
```

---

# 📝 Assignment Operators

Assignment operators assign or update values.

| Operator | Example |
|----------|---------|
| `=` | `x = 10` |
| `+=` | `x += 5` |
| `-=` | `x -= 5` |
| `*=` | `x *= 2` |
| `/=` | `x /= 2` |
| `%=` | `x %= 3` |

Example

```python
connections = 10

connections += 5

print(connections)
```

Output

```text
15
```

---

# 📋 Membership Operators

Membership operators check whether a value exists inside a sequence.

| Operator | Meaning |
|----------|---------|
| `in` | Exists |
| `not in` | Does Not Exist |

Example

```python
servers = ["web01", "web02", "db01"]

print("web01" in servers)

print("mail01" in servers)
```

Output

```text
True
False
```

---

# 💻 DevOps Example

```python
allowed_regions = [
    "ap-south-1",
    "us-east-1"
]

print("ap-south-1" in allowed_regions)
```

---

# 🆔 Identity Operators

Identity operators compare whether two variables refer to the same object in memory.

| Operator | Meaning |
|----------|---------|
| `is` | Same object |
| `is not` | Different objects |

Example

```python
a = None

print(a is None)
```

Output

```text
True
```

---

# ⚠️ Common Beginner Mistakes

## Confusing `=` with `==`

Incorrect

```python
if age = 18:
```

Correct

```python
if age == 18:
```

---

## Dividing by Zero

Incorrect

```python
print(10 / 0)
```

This raises a `ZeroDivisionError`.

---

## Comparing Different Data Types

Incorrect

```python
print("10" > 5)
```

Python cannot compare a string with an integer.

---

## Forgetting Operator Precedence

```python
print(2 + 3 * 4)
```

Output

```text
14
```

Use parentheses if needed.

```python
print((2 + 3) * 4)
```

Output

```text
20
```

---

# ✅ Best Practices

- Use parentheses to improve readability.
- Avoid writing overly complex conditions.
- Use meaningful variable names.
- Use comparison operators inside `if` statements.
- Use logical operators carefully.

---

# ☁️ Real-World DevOps Example

Check whether an EC2 instance is healthy.

```python
cpu_usage = 35
memory_usage = 45
disk_usage = 60

healthy = (
    cpu_usage < 80 and
    memory_usage < 80 and
    disk_usage < 80
)

print(f"Server Healthy: {healthy}")
```

Output

```text
Server Healthy: True
```

---

# 📝 Quick Notes

> 💡 **Remember**
>
> - Arithmetic operators perform calculations.
> - Comparison operators return `True` or `False`.
> - Logical operators combine conditions.
> - Membership operators work with lists, tuples, strings, and sets.
> - Identity operators compare objects, not just values.

---

# 🎯 Interview Questions

1. What are operators in Python?
2. What is the difference between `=` and `==`?
3. Explain arithmetic operators with examples.
4. What is the difference between `and` and `or`?
5. What are assignment operators?
6. What are membership operators?
7. What is the purpose of the `is` operator?
8. What is operator precedence?

---

# 💻 Practice Exercises

## Exercise 1

Create two numbers and perform:

- Addition
- Subtraction
- Multiplication
- Division

---

## Exercise 2

Compare two numbers using:

- `>`
- `<`
- `==`
- `!=`

---

## Exercise 3

Create two variables:

```python
cpu_usage = 75
memory_usage = 60
```

Print whether both values are less than `80`.

---

## Exercise 4

Create a list of AWS regions.

Check whether `"ap-south-1"` exists using the `in` operator.

---

# 🚀 Challenge Exercise

Write a program that checks whether a Linux server is healthy.

Requirements:

- CPU usage below 80%
- Memory usage below 80%
- Disk usage below 80%

If all conditions are satisfied, print:

```text
Server Status: Healthy
```

Otherwise, print:

```text
Server Status: Warning
```

---

# 📚 Chapter Summary

In this chapter, you learned:

- What operators are
- Arithmetic operators
- Comparison operators
- Logical operators
- Assignment operators
- Membership operators
- Identity operators
- Common beginner mistakes
- Best practices
- DevOps use cases

Operators are the foundation of every Python program. They allow applications to perform calculations, compare values, evaluate conditions, and automate real-world tasks.

---

## ⏭️ Next Chapter

➡️ **05-Input-Output.md**
