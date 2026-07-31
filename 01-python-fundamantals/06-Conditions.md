# 🔀 Conditions (Decision Making)

## 🎯 Learning Objectives

After completing this chapter, you will be able to:

- Understand decision making in Python.
- Use `if`, `if-else`, and `if-elif-else` statements.
- Write nested conditions.
- Combine conditions using logical operators.
- Use conditional expressions.
- Apply conditions in real-world DevOps automation.

---

# 📖 What are Conditions?

Conditions allow a program to **make decisions**.

Instead of executing every line of code, a program can decide **what to execute** based on a condition.

Think of conditions like asking questions.

```
Is CPU Usage > 80% ?

        │
   ┌────┴────┐
   │         │
  Yes       No
   │         │
Send Alert Continue Monitoring
```

A condition always evaluates to either:

- `True`
- `False`

---

# 🤔 Why Do We Need Conditions?

Imagine a Python program that monitors servers.

Without conditions, it cannot decide:

- Whether to restart a service.
- Whether to send an email.
- Whether to create a backup.
- Whether to terminate an EC2 instance.
- Whether to notify the administrator.

Conditions make programs intelligent.

---

# 🧠 Flow of an If Statement

```
Start
   │
   ▼
Check Condition
   │
 ┌─┴─────┐
 │       │
True    False
 │       │
Run Code Skip Code
 │
 ▼
End
```

---

# ✅ The `if` Statement

The `if` statement executes a block of code **only when the condition is True**.

### Syntax

```python
if condition:
    statement
```

Example

```python
age = 20

if age >= 18:
    print("Eligible to Vote")
```

Output

```
Eligible to Vote
```

---

# Example – CPU Monitoring

```python
cpu_usage = 92

if cpu_usage > 80:
    print("Warning: High CPU Usage")
```

Output

```
Warning: High CPU Usage
```

---

# ✅ The `if-else` Statement

Sometimes we need to perform one action if the condition is true and another action if it is false.

### Syntax

```python
if condition:
    statement
else:
    statement
```

Example

```python
temperature = 35

if temperature > 30:
    print("Hot Weather")
else:
    print("Pleasant Weather")
```

---

# DevOps Example

```python
service_running = True

if service_running:
    print("Service is Running")
else:
    print("Service is Stopped")
```

Output

```
Service is Running
```

---

# ✅ The `if-elif-else` Statement

Use this when there are multiple conditions.

Syntax

```python
if condition:
    statement

elif condition:
    statement

else:
    statement
```

Example

```python
marks = 82

if marks >= 90:
    print("Grade A")

elif marks >= 75:
    print("Grade B")

elif marks >= 60:
    print("Grade C")

else:
    print("Grade D")
```

Output

```
Grade B
```

---

# DevOps Example

```python
disk_usage = 92

if disk_usage >= 95:
    print("Critical")

elif disk_usage >= 80:
    print("Warning")

else:
    print("Healthy")
```

Output

```
Warning
```

---

# 🏗 Nested If Statements

An `if` statement can exist inside another `if` statement.

Example

```python
username = "admin"
password = "linux123"

if username == "admin":

    if password == "linux123":
        print("Login Successful")

    else:
        print("Incorrect Password")

else:
    print("Invalid Username")
```

---

# 💻 Combining Conditions

Using `and`

```python
cpu = 75
memory = 60

if cpu < 80 and memory < 80:
    print("Server Healthy")
```

---

Using `or`

```python
cpu = 95
memory = 45

if cpu > 90 or memory > 90:
    print("Resource Alert")
```

---

Using `not`

```python
maintenance = False

if not maintenance:
    print("Deploy Application")
```

---

# 🌍 Real-World DevOps Example

Suppose we monitor server resources.

```python
cpu = 85
memory = 70
disk = 55

if cpu > 80:
    print("High CPU Usage")

if memory > 80:
    print("High Memory Usage")

if disk > 80:
    print("Disk Almost Full")
```

Output

```
High CPU Usage
```

---

# Example – AWS Instance Status

```python
instance_state = "running"

if instance_state == "running":
    print("Deploy Application")
else:
    print("Start Instance First")
```

---

# Example – Linux User

```python
username = input("Enter Username: ")

if username == "root":
    print("Administrator Access")
else:
    print("Standard User")
```

---

# Example – Login System

```python
username = input("Username: ")
password = input("Password: ")

if username == "admin" and password == "devops123":
    print("Login Successful")

else:
    print("Invalid Credentials")
```

---

# Conditional Expression (Ternary Operator)

Instead of writing

```python
age = 20

if age >= 18:
    status = "Adult"

else:
    status = "Minor"
```

Python provides a shorter version.

```python
age = 20

status = "Adult" if age >= 18 else "Minor"

print(status)
```

Output

```
Adult
```

---

# ⚠️ Common Beginner Mistakes

## Missing Colon

Incorrect

```python
if age > 18
```

Correct

```python
if age > 18:
```

---

## Wrong Indentation

Incorrect

```python
if age > 18:
print("Adult")
```

Correct

```python
if age > 18:
    print("Adult")
```

---

## Using `=` Instead of `==`

Incorrect

```python
if age = 18:
```

Correct

```python
if age == 18:
```

---

## Forgetting Type Conversion

Incorrect

```python
age = input("Age: ")

if age >= 18:
```

Correct

```python
age = int(input("Age: "))

if age >= 18:
```

---

# ☁️ DevOps Mini Project

Check Server Health.

```python
cpu = float(input("CPU Usage: "))
memory = float(input("Memory Usage: "))
disk = float(input("Disk Usage: "))

if cpu < 80 and memory < 80 and disk < 80:
    print("Server Healthy")

else:
    print("Server Requires Attention")
```

---

# ✅ Best Practices

- Keep conditions simple.
- Avoid deeply nested `if` statements.
- Use meaningful variable names.
- Use logical operators to combine related conditions.
- Add comments when the logic is complex.

---

# 📝 Quick Notes

> 💡 **Remember**
>
> - `if` executes only when the condition is `True`.
> - `else` runs when the condition is `False`.
> - `elif` checks additional conditions.
> - Conditions always evaluate to `True` or `False`.
> - Proper indentation is mandatory in Python.

---

# 🎯 Interview Questions

1. What is a condition?
2. What is the difference between `if` and `if-else`?
3. When should you use `elif`?
4. What is a nested `if` statement?
5. What is a ternary operator?
6. Explain the difference between `and` and `or`.
7. Why is indentation important in Python?

---

# 💻 Practice Exercises

## Exercise 1

Accept the user's age.

Print whether the user is eligible to vote.

---

## Exercise 2

Accept a student's marks.

Print:

- Grade A
- Grade B
- Grade C
- Grade D

---

## Exercise 3

Accept CPU usage.

If usage is greater than 80%, print a warning.

---

## Exercise 4

Accept a username.

If the username is `"admin"` print:

```
Administrator Access
```

Otherwise print:

```
Standard User
```

---

## Exercise 5

Accept CPU usage, memory usage, and disk usage.

If all values are below 80%, print:

```
Healthy Server
```

Otherwise print:

```
Investigate Server
```

---

# 🚀 Challenge Exercise

Build a **Server Health Monitoring Program**.

Accept:

- Server Name
- CPU Usage
- Memory Usage
- Disk Usage

Display:

```
========== SERVER REPORT =========

Server Name : WebServer01

CPU Usage   : 65%

Memory      : 72%

Disk        : 58%

Status      : Healthy

==================================
```

If **any resource exceeds 80%**, display:

```
Status : Warning
```

If **any resource exceeds 95%**, display:

```
Status : Critical
```

---

# 📚 Chapter Summary

In this chapter, you learned:

- What conditions are
- The `if` statement
- The `if-else` statement
- The `if-elif-else` statement
- Nested conditions
- Logical operators in decision making
- Conditional expressions
- Best practices
- Common beginner mistakes
- Real-world DevOps examples

Conditions are one of the most powerful concepts in Python. They allow programs to make intelligent decisions based on different situations and form the foundation for automation scripts, monitoring tools, and DevOps workflows.

---

## ⏭️ Next Chapter

➡️ **07-Loops.md**
