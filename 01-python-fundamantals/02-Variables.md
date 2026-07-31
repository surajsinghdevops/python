# 📦 Variables

## 🎯 Learning Objectives

After completing this chapter, you will be able to:

- Understand what variables are.
- Create and use variables in Python.
- Follow Python variable naming rules.
- Assign multiple values to variables.
- Update variable values.
- Understand dynamic typing.
- Use variables in real-world DevOps examples.

---

# 📖 What is a Variable?

A **variable** is a named location in memory used to store data.

Think of a variable as a **labeled container** or **box**. Instead of remembering the actual value, we remember the name of the box.

For example,

```
+----------------------+
| Name = "Suraj"       |
+----------------------+

+----------------------+
| Age = 30             |
+----------------------+

+----------------------+
| City = "Bangalore"   |
+----------------------+
```

Whenever your program needs these values, it simply uses the variable name.

---

# 🤔 Why Do We Need Variables?

Imagine writing a program without variables.

```python
print("Suraj")
print("Suraj")
print("Suraj")
print("Suraj")
```

Now imagine your name changes.

You must update every occurrence manually.

Using variables makes the program easier to maintain.

```python
name = "Suraj"

print(name)
print(name)
print(name)
print(name)
```

Now changing

```python
name = "Rahul"
```

updates the value everywhere it is used.

Variables make programs:

- Easier to read
- Easier to maintain
- Easier to reuse
- Less error-prone

---

# 🧠 How Variables Work

When a value is assigned to a variable, Python stores the value in memory and associates it with the variable name.

```
Variable Name
      │
      ▼
+------------+
|   name     |
+------------+
      │
      ▼
+------------+
|  "Suraj"   |
+------------+
```

Whenever the variable is referenced, Python retrieves the stored value.

---

# 📝 Variable Assignment

Variables are created using the assignment operator (`=`).

## Syntax

```python
variable_name = value
```

Example

```python
name = "Suraj"
age = 30
city = "Bangalore"
```

Printing variables

```python
print(name)
print(age)
print(city)
```

Output

```text
Suraj
30
Bangalore
```

---

# 📝 Variable Naming Rules

Python has simple naming rules.

## ✅ Valid Variable Names

```python
username = "admin"

student_name = "John"

server01 = "Running"

total_marks = 450
```

---

## ❌ Invalid Variable Names

Starts with a number

```python
1name = "John"
```

Contains spaces

```python
student name = "John"
```

Contains special characters

```python
user-name = "John"
```

Uses Python keywords

```python
class = "Python"
```

---

# 💡 Naming Best Practices

Use meaningful names.

Good

```python
employee_name = "John"

server_status = "Running"

instance_type = "t2.micro"
```

Avoid

```python
a = "John"

x = 10

abc = "Running"
```

Good variable names improve code readability.

---

# 🔄 Reassigning Variables

Variables can be updated at any time.

```python
status = "Stopped"

print(status)

status = "Running"

print(status)
```

Output

```text
Stopped
Running
```

Python always keeps the latest assigned value.

---

# 🔄 Multiple Variable Assignment

Python allows assigning multiple variables in a single line.

```python
name, age, city = "Suraj", 30, "Bangalore"
```

Printing

```python
print(name)
print(age)
print(city)
```

---

# 🔄 Assigning the Same Value

```python
x = y = z = 100

print(x)
print(y)
print(z)
```

Output

```text
100
100
100
```

---

# 🔄 Swapping Variables

Traditional method

```python
a = 10
b = 20

temp = a
a = b
b = temp
```

Python provides a cleaner way.

```python
a = 10
b = 20

a, b = b, a
```

Output

```text
a = 20

b = 10
```

---

# 🔍 Dynamic Typing

Python is a dynamically typed language.

A variable can store different types of values during program execution.

```python
data = 10

print(data)

data = "Python"

print(data)

data = True

print(data)
```

Output

```text
10
Python
True
```

Python automatically detects the data type.

---

# 💻 Using Variables in Calculations

```python
price = 500

gst = 90

total = price + gst

print(total)
```

Output

```text
590
```

---

# 💻 Using Variables in Strings

```python
name = "Suraj"

print("Welcome", name)
```

Using f-strings

```python
name = "Suraj"

course = "Python"

print(f"Hello {name}, welcome to the {course} course.")
```

Output

```text
Hello Suraj, welcome to the Python course.
```

---

# ☁️ Real-World DevOps Example

Imagine you are deploying an EC2 instance.

Instead of hardcoding values throughout your script:

```python
print("Launching t2.micro in ap-south-1")
```

Store configuration in variables.

```python
instance_name = "WebServer"

instance_type = "t2.micro"

region = "ap-south-1"

ami_id = "ami-0123456789abcdef0"

print(instance_name)
print(instance_type)
print(region)
print(ami_id)
```

If the deployment region changes, you only update one variable instead of multiple lines of code.

---

# ⚠️ Common Beginner Mistakes

### Forgetting Quotes Around Strings

Incorrect

```python
name = Suraj
```

Correct

```python
name = "Suraj"
```

---

### Using Spaces in Variable Names

Incorrect

```python
first name = "Suraj"
```

Correct

```python
first_name = "Suraj"
```

---

### Starting with Numbers

Incorrect

```python
2servers = 10
```

Correct

```python
servers2 = 10
```

---

### Using Reserved Keywords

Incorrect

```python
for = 10
```

Correct

```python
count = 10
```

---

# ✅ Best Practices

- Use meaningful variable names.
- Follow the `snake_case` naming convention.
- Keep names short but descriptive.
- Avoid single-letter variables unless used in loops.
- Use constants (uppercase names) for values that should not change by convention.

Example

```python
MAX_CONNECTIONS = 100

DEFAULT_REGION = "ap-south-1"
```

---

# 📝 Quick Notes

> 💡 **Remember**
>
> - Variables store values.
> - Variables can be updated.
> - Python is dynamically typed.
> - Variable names are case-sensitive.
> - Use descriptive names to improve readability.

---

# 🎯 Interview Questions

1. What is a variable?
2. Why are variables important?
3. What are Python variable naming rules?
4. What is dynamic typing?
5. What is the difference between `=` and `==`?
6. What is multiple assignment?
7. Explain variable reassignment with an example.

---

# 💻 Practice Exercises

## Exercise 1

Create variables for:

- Name
- Age
- City

Print all three values.

---

## Exercise 2

Create variables for:

- Product Name
- Price
- Quantity

Calculate the total price.

---

## Exercise 3

Swap two variables without using a third variable.

---

## Exercise 4

Create variables for:

- Server Name
- Region
- Instance Type

Print the following output.

```text
Server Name : WebServer

Region : ap-south-1

Instance Type : t2.micro
```

---

# 🚀 Challenge Exercise

Create variables for an AWS EC2 deployment.

Store:

- Instance Name
- Instance Type
- Region
- AMI ID
- Key Pair Name
- Security Group

Display all the values in a clean, formatted output using an f-string.

---

# 📚 Chapter Summary

In this chapter, you learned:

- What variables are
- Why variables are important
- How to create variables
- Variable naming rules
- Reassigning variables
- Multiple assignment
- Swapping variables
- Dynamic typing
- Best practices
- Real-world DevOps examples

Variables are one of the most fundamental concepts in Python. Every Python program uses variables to store and manage data.

---

## ⏭️ Next Chapter

➡️ **03-DataTypes.md**
