# ⌨️ Input and Output

## 🎯 Learning Objectives

After completing this chapter, you will be able to:

- Understand input and output in Python.
- Display information using the `print()` function.
- Accept user input using the `input()` function.
- Convert user input into different data types.
- Format output using f-strings.
- Apply input and output in real-world DevOps scenarios.

---

# 📖 What is Input and Output?

A program becomes useful when it can **communicate** with users.

Communication happens in two ways:

- **Input** → Information provided to the program.
- **Output** → Information displayed by the program.

### Example

```
+------------------+
|     User         |
+------------------+
         │
         │ Input
         ▼
+------------------+
|  Python Program  |
+------------------+
         │
         │ Output
         ▼
+------------------+
|     Screen       |
+------------------+
```

Example:

Input

```
Name = Suraj
```

Output

```
Hello Suraj
```

---

# 🤔 Why Do We Need Input and Output?

Without input and output, programs cannot interact with users.

For example,

A calculator needs numbers from the user.

A login system needs a username and password.

A DevOps automation script may need:

- AWS Region
- EC2 Instance Name
- Server IP Address
- Username
- File Path

Input allows users to provide data, while output displays the results.

---

# 🖨️ Output Using `print()`

The `print()` function displays information on the screen.

### Syntax

```python
print(value)
```

Example

```python
print("Welcome to Python")
```

Output

```
Welcome to Python
```

---

# Printing Multiple Values

```python
name = "Suraj"
course = "Python"

print(name, course)
```

Output

```
Suraj Python
```

---

# Printing Variables

```python
server = "web01"

print(server)
```

Output

```
web01
```

---

# Printing Different Data Types

```python
name = "Suraj"
age = 30
salary = 50000.75
is_admin = True

print(name)
print(age)
print(salary)
print(is_admin)
```

---

# Using `sep`

The `sep` parameter changes the separator between values.

Example

```python
print("AWS", "EC2", "S3", sep=" | ")
```

Output

```
AWS | EC2 | S3
```

---

# Using `end`

By default, `print()` moves to the next line.

Using `end`, we can change that behavior.

Example

```python
print("Hello", end=" ")
print("World")
```

Output

```
Hello World
```

---

# Accepting User Input

The `input()` function accepts data from the keyboard.

### Syntax

```python
input("Message")
```

Example

```python
name = input("Enter your name: ")

print(name)
```

Output

```
Enter your name: Suraj

Suraj
```

---

# Input Always Returns a String

One of the most common beginner mistakes is assuming that `input()` returns numbers.

Example

```python
age = input("Enter your age: ")

print(type(age))
```

Output

```
<class 'str'>
```

Even if you enter:

```
25
```

Python stores it as:

```
"25"
```

---

# Converting User Input

## String to Integer

```python
age = int(input("Enter your age: "))

print(age)
```

---

## String to Float

```python
salary = float(input("Enter salary: "))

print(salary)
```

---

## String to Boolean

Python does not automatically convert user input to Boolean values.

Instead, compare the input manually.

Example

```python
status = input("Is the server running? (yes/no): ")

print(status.lower() == "yes")
```

---

# Using f-Strings

F-strings provide a clean way to combine text and variables.

Example

```python
name = "Suraj"

print(f"Welcome {name}")
```

Output

```
Welcome Suraj
```

---

# DevOps Example

Suppose a user wants to launch an EC2 instance.

```python
instance_name = input("Enter Instance Name: ")

region = input("Enter AWS Region: ")

instance_type = input("Enter Instance Type: ")

print(f"""
Launching EC2 Instance...

Name   : {instance_name}
Region : {region}
Type   : {instance_type}
""")
```

Example Output

```
Launching EC2 Instance...

Name   : WebServer
Region : ap-south-1
Type   : t2.micro
```

---

# Reading Numeric Input

Example

```python
cpu = float(input("CPU Usage: "))

memory = float(input("Memory Usage: "))

print(cpu + memory)
```

---

# Mini Example – Calculator

```python
num1 = float(input("Enter First Number: "))

num2 = float(input("Enter Second Number: "))

print(f"Addition = {num1 + num2}")
```

---

# Mini Example – Linux Server Information

```python
server = input("Server Name: ")

ip = input("IP Address: ")

print(f"""
Server Information

Server : {server}
IP     : {ip}
""")
```

---

# ⚠️ Common Beginner Mistakes

## Forgetting Type Conversion

Incorrect

```python
age = input("Age: ")

print(age + 5)
```

Correct

```python
age = int(input("Age: "))

print(age + 5)
```

---

## Incorrect Indentation

```python
name = input("Name:")

 print(name)
```

---

## Forgetting Quotes

Incorrect

```python
print(Hello)
```

Correct

```python
print("Hello")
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

# ✅ Best Practices

- Always display meaningful prompts.
- Convert numeric input immediately.
- Use descriptive variable names.
- Use f-strings instead of string concatenation.
- Validate user input in real applications.

---

# ☁️ Real-World DevOps Example

Create a simple server registration program.

```python
server_name = input("Server Name: ")

region = input("AWS Region: ")

ip_address = input("Private IP: ")

environment = input("Environment: ")

print(f"""
========= Server Details =========

Server Name : {server_name}

Region      : {region}

Private IP  : {ip_address}

Environment : {environment}

==================================
""")
```

---

# 📝 Quick Notes

> 💡 **Remember**
>
> - `print()` displays output.
> - `input()` accepts user input.
> - `input()` always returns a string.
> - Use `int()` or `float()` for numeric input.
> - F-strings make output more readable.

---

# 🎯 Interview Questions

1. What is the difference between input and output?
2. What does the `print()` function do?
3. What does the `input()` function return?
4. Why is type conversion required after using `input()`?
5. What are f-strings?
6. What is the purpose of `sep`?
7. What is the purpose of `end`?

---

# 💻 Practice Exercises

## Exercise 1

Accept the user's:

- Name
- Age
- City

Print all the values.

---

## Exercise 2

Accept two numbers.

Display:

- Addition
- Subtraction
- Multiplication
- Division

---

## Exercise 3

Accept the following information:

- AWS Region
- EC2 Instance Name
- Instance Type

Display the information using an f-string.

---

## Exercise 4

Accept:

- Server Name
- CPU Usage
- Memory Usage

Display all values in a formatted report.

---

# 🚀 Challenge Exercise

Create a Python program that accepts the following details from the user:

- Employee Name
- Department
- Linux Server Name
- AWS Region
- Experience

Display the details in a neatly formatted report using an f-string.

---

# 📚 Chapter Summary

In this chapter, you learned:

- What input and output are
- How to display information using `print()`
- How to accept user input using `input()`
- Why `input()` returns a string
- How to convert input into integers and floats
- How to use f-strings
- Best practices for writing user-friendly programs
- Real-world DevOps examples

Input and output are the foundation of interactive Python programs. Nearly every application—from calculators to cloud automation tools—uses these concepts to communicate with users.

---

## ⏭️ Next Chapter

➡️ **06-Conditions.md**
