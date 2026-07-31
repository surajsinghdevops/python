# 🔁 Loops

## 🎯 Learning Objectives

After completing this chapter, you will be able to:

- Understand what loops are.
- Differentiate between `for` and `while` loops.
- Use the `range()` function.
- Control loops using `break`, `continue`, and `pass`.
- Write nested loops.
- Iterate through strings, lists, tuples, dictionaries, and sets.
- Apply loops in real-world DevOps automation.

---

# 📖 What are Loops?

A **loop** allows a program to execute the same block of code repeatedly until a condition is met.

Instead of writing the same code multiple times, we write it once inside a loop.

Without loops:

```python
print("Deploying Server")
print("Deploying Server")
print("Deploying Server")
print("Deploying Server")
print("Deploying Server")
```

Using a loop:

```python
for _ in range(5):
    print("Deploying Server")
```

Output

```text
Deploying Server
Deploying Server
Deploying Server
Deploying Server
Deploying Server
```

---

# 🤔 Why Do We Need Loops?

Imagine you need to:

- Restart 100 Linux servers
- Create 50 IAM users
- Read 500 log files
- Check disk usage on 200 servers
- Deploy Docker containers to multiple machines

Writing the same code repeatedly is inefficient.

Loops automate repetitive tasks with minimal code.

---

# 🔄 How a Loop Works

```
        Start
          │
          ▼
   Check Condition
          │
     ┌────┴────┐
     │         │
   True      False
     │         │
     ▼         ▼
 Execute Code  End
     │
     ▼
 Update Counter
     │
     └───────────────► Back to Condition
```

---

# 📚 Types of Loops

Python provides two primary loops:

- `for` loop
- `while` loop

---

# 🔁 The `for` Loop

A `for` loop is used when you know how many times you want to repeat a task.

### Syntax

```python
for variable in sequence:
    # code
```

Example

```python
for i in range(5):
    print(i)
```

Output

```text
0
1
2
3
4
```

---

# Understanding `range()`

The `range()` function generates a sequence of numbers.

### `range(stop)`

```python
for i in range(5):
    print(i)
```

Output

```text
0
1
2
3
4
```

---

### `range(start, stop)`

```python
for i in range(2, 6):
    print(i)
```

Output

```text
2
3
4
5
```

---

### `range(start, stop, step)`

```python
for i in range(0, 11, 2):
    print(i)
```

Output

```text
0
2
4
6
8
10
```

---

# Looping Through a String

```python
name = "Python"

for letter in name:
    print(letter)
```

Output

```text
P
y
t
h
o
n
```

---

# Looping Through a List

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

# Looping Through a Tuple

```python
ports = (22, 80, 443)

for port in ports:
    print(port)
```

---

# Looping Through a Set

```python
regions = {
    "ap-south-1",
    "us-east-1"
}

for region in regions:
    print(region)
```

---

# Looping Through a Dictionary

```python
instance = {
    "Name": "WebServer",
    "Region": "ap-south-1",
    "Type": "t2.micro"
}
```

Keys

```python
for key in instance:
    print(key)
```

Values

```python
for value in instance.values():
    print(value)
```

Keys and Values

```python
for key, value in instance.items():
    print(key, value)
```

---

# 💻 DevOps Example

Deploy applications to multiple servers.

```python
servers = [
    "web01",
    "web02",
    "web03"
]

for server in servers:
    print(f"Deploying application to {server}")
```

Output

```text
Deploying application to web01
Deploying application to web02
Deploying application to web03
```

---

# 🔁 The `while` Loop

A `while` loop repeats as long as a condition is `True`.

### Syntax

```python
while condition:
    # code
```

Example

```python
count = 1

while count <= 5:
    print(count)
    count += 1
```

Output

```text
1
2
3
4
5
```

---

# Infinite Loop

```python
while True:
    print("Running...")
```

⚠️ This loop never ends unless interrupted.

Use `Ctrl + C` in the terminal to stop it.

---

# `break`

The `break` statement immediately exits the loop.

```python
for i in range(10):

    if i == 5:
        break

    print(i)
```

Output

```text
0
1
2
3
4
```

---

# `continue`

The `continue` statement skips the current iteration.

```python
for i in range(6):

    if i == 3:
        continue

    print(i)
```

Output

```text
0
1
2
4
5
```

---

# `pass`

The `pass` statement is a placeholder.

```python
for i in range(5):
    pass
```

Useful when writing code that will be completed later.

---

# Nested Loops

A loop inside another loop is called a **nested loop**.

Example

```python
for row in range(3):

    for column in range(3):
        print("*", end=" ")

    print()
```

Output

```text
* * *
* * *
* * *
```

---

# ☁️ Real-World DevOps Example

Restart multiple Linux services.

```python
services = [
    "nginx",
    "docker",
    "ssh"
]

for service in services:
    print(f"Restarting {service}...")
```

---

Check multiple AWS regions.

```python
regions = [
    "ap-south-1",
    "us-east-1",
    "eu-west-1"
]

for region in regions:
    print(f"Checking EC2 instances in {region}")
```

---

Monitor CPU continuously.

```python
cpu_usage = 30

while cpu_usage < 80:
    print(f"CPU Usage: {cpu_usage}%")
    cpu_usage += 10
```

Output

```text
CPU Usage: 30%
CPU Usage: 40%
CPU Usage: 50%
CPU Usage: 60%
CPU Usage: 70%
```

---

# ⚠️ Common Beginner Mistakes

## Forgetting to Update the Counter

Incorrect

```python
count = 1

while count <= 5:
    print(count)
```

This creates an infinite loop.

Correct

```python
count = 1

while count <= 5:
    print(count)
    count += 1
```

---

## Incorrect Indentation

Incorrect

```python
for i in range(5):
print(i)
```

Correct

```python
for i in range(5):
    print(i)
```

---

## Modifying a List While Iterating

Avoid changing a list directly while looping through it unless you understand the consequences.

---

# ✅ Best Practices

- Use a `for` loop when the number of iterations is known.
- Use a `while` loop when repetition depends on a condition.
- Avoid unnecessary nested loops.
- Keep loop bodies short and readable.
- Use `break` and `continue` only when they improve clarity.

---

# 📌 Real-World Use Cases

Loops are commonly used to:

- Create multiple AWS resources.
- Read Linux log files line by line.
- Monitor CPU and memory usage.
- Deploy applications to multiple servers.
- Process files in a directory.
- Check the status of multiple Docker containers.
- Create multiple IAM users.
- Iterate through Kubernetes pods.

---

# 📝 Quick Notes

> 💡 **Remember**
>
> - `for` loops iterate over a sequence.
> - `while` loops run while a condition is `True`.
> - `break` exits the loop.
> - `continue` skips the current iteration.
> - `pass` is a placeholder statement.

---

# 🎯 Interview Questions

1. What is a loop?
2. What is the difference between `for` and `while` loops?
3. How does the `range()` function work?
4. What is an infinite loop?
5. What is the purpose of `break`?
6. What is the purpose of `continue`?
7. What is the purpose of `pass`?
8. What is a nested loop?

---

# 💻 Practice Exercises

## Exercise 1

Print numbers from **1 to 20** using a `for` loop.

---

## Exercise 2

Print all even numbers between **1 and 50**.

---

## Exercise 3

Print each Linux server name from a list.

---

## Exercise 4

Print each key and value from a dictionary.

---

## Exercise 5

Use a `while` loop to print numbers from **10 to 1**.

---

## Exercise 6

Print numbers from **1 to 20**, skipping multiples of **3**.

---

# 🚀 Challenge Exercise

Create a Python program that simulates a deployment process.

Requirements:

- Store server names in a list.
- Use a `for` loop to deploy to each server.
- Print:

```text
Connecting to web01...
Deploying application...
Deployment Successful

Connecting to web02...
Deploying application...
Deployment Successful
```

Finally, print:

```text
Deployment Completed Successfully!
```

---

# 📚 Chapter Summary

In this chapter, you learned:

- What loops are
- The `for` loop
- The `while` loop
- The `range()` function
- Iterating through strings, lists, tuples, dictionaries, and sets
- Nested loops
- `break`, `continue`, and `pass`
- Best practices
- Common mistakes
- Real-world DevOps use cases

Loops are the foundation of automation in Python. They allow you to perform repetitive tasks efficiently, making them one of the most valuable tools for DevOps engineers.

---

## ⏭️ Next Chapter

➡️ **08-Strings.md**
