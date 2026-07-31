# 📊 Data Types

## 🎯 Learning Objectives

After completing this chapter, you will be able to:

- Understand what data types are.
- Identify Python's built-in data types.
- Choose the appropriate data type for different situations.
- Convert values from one data type to another.
- Check the type of a variable.
- Apply data types in real-world DevOps scenarios.

---

# 📖 What is a Data Type?

A **data type** defines the kind of value stored in a variable.

Different kinds of information require different data types.

For example:

- Your age is a number.
- Your name is text.
- Your salary contains decimal values.
- Your login status can be either **True** or **False**.

Python automatically identifies the data type when a value is assigned.

```python
name = "Suraj"
age = 30
salary = 55000.50
is_admin = True
```

---

# 🤔 Why Do We Need Data Types?

Imagine storing your age as text instead of a number.

```python
age = "30"
```

Now try:

```python
print(age + 5)
```

Python raises an error because it cannot add a number to a string.

Using the correct data type ensures:

- Accurate calculations
- Better performance
- Fewer errors
- Cleaner and more reliable code

---

# 📚 Python Built-in Data Types

| Category | Data Type | Example |
|----------|-----------|----------|
| Numeric | int | 10 |
| Numeric | float | 10.5 |
| Numeric | complex | 2+3j |
| Text | str | "Python" |
| Boolean | bool | True |
| Sequence | list | [1,2,3] |
| Sequence | tuple | (1,2,3) |
| Mapping | dict | {"name":"John"} |
| Set | set | {1,2,3} |
| None | NoneType | None |

---

# 🔢 Integer (`int`)

Integers are whole numbers without decimal values.

Examples:

```python
age = 30

employees = 150

port = 22
```

Check the type:

```python
print(type(age))
```

Output:

```text
<class 'int'>
```

### DevOps Example

```python
ssh_port = 22

max_connections = 100

cpu_cores = 8
```

---

# 🔢 Float (`float`)

Floats represent decimal numbers.

Examples:

```python
temperature = 32.5

disk_usage = 75.8

price = 499.99
```

```python
print(type(price))
```

Output

```text
<class 'float'>
```

### DevOps Example

```python
cpu_usage = 78.6

memory_usage = 65.2
```

---

# 🔤 String (`str`)

Strings store text.

Strings can use single quotes or double quotes.

```python
name = "Suraj"

city = 'Bangalore'
```

```python
print(type(name))
```

Output

```text
<class 'str'>
```

### DevOps Example

```python
server_name = "web-server"

region = "ap-south-1"

bucket_name = "company-backup"
```

---

# ✅ Boolean (`bool`)

Boolean values represent only two states.

- True
- False

Example

```python
is_running = True

is_logged_in = False
```

Output

```python
print(type(is_running))
```

```text
<class 'bool'>
```

### DevOps Example

```python
service_running = True

backup_completed = False
```

---

# 📦 List (`list`)

Lists store multiple values in a single variable.

Lists are:

- Ordered
- Mutable (can be modified)
- Allow duplicate values

Example

```python
servers = [
    "web01",
    "web02",
    "db01"
]
```

Accessing elements

```python
print(servers[0])
```

Output

```text
web01
```

---

# 📌 Tuple (`tuple`)

Tuples are similar to lists but cannot be modified after creation.

Example

```python
regions = (
    "ap-south-1",
    "us-east-1",
    "eu-west-1"
)
```

### DevOps Example

Store fixed configuration values.

---

# 📖 Dictionary (`dict`)

Dictionaries store data as key-value pairs.

Example

```python
instance = {
    "Name": "WebServer",
    "Region": "ap-south-1",
    "Type": "t2.micro"
}
```

Accessing values

```python
print(instance["Region"])
```

Output

```text
ap-south-1
```

### DevOps Example

Store EC2 configuration.

---

# 🔷 Set (`set`)

Sets store unique values.

Duplicate values are automatically removed.

Example

```python
ports = {22,80,443,22}
```

Output

```python
print(ports)
```

```text
{80,443,22}
```

### DevOps Example

Store unique IP addresses.

---

# 🚫 None (`NoneType`)

`None` represents the absence of a value.

Example

```python
server_ip = None

print(server_ip)
```

Output

```text
None
```

---

# 🔍 Checking Data Types

Use the `type()` function.

```python
age = 25

print(type(age))
```

Output

```text
<class 'int'>
```

Another example

```python
print(type("Python"))

print(type(True))

print(type([1,2,3]))
```

---

# 🔄 Type Conversion

Python allows converting one data type into another.

## Integer to Float

```python
age = 30

print(float(age))
```

Output

```text
30.0
```

---

## Float to Integer

```python
price = 99.99

print(int(price))
```

Output

```text
99
```

---

## String to Integer

```python
age = "25"

print(int(age))
```

Output

```text
25
```

---

## Integer to String

```python
marks = 95

print(str(marks))
```

Output

```text
95
```

---

# ⚠️ Common Beginner Mistakes

## Adding a String and an Integer

Incorrect

```python
age = "25"

print(age + 5)
```

Correct

```python
age = int(age)

print(age + 5)
```

---

## Confusing True with "True"

```python
True
```

is a Boolean.

```python
"True"
```

is a String.

---

## Forgetting Type Conversion

```python
age = input("Enter age: ")

print(age + 5)
```

This causes an error because `input()` returns a string.

Correct

```python
age = int(input("Enter age: "))

print(age + 5)
```

---

# ☁️ Real-World DevOps Example

Imagine you're storing information about an EC2 instance.

```python
instance_name = "web-server"

cpu_cores = 2

cpu_usage = 65.7

is_running = True

allowed_ports = [22,80,443]

instance_details = {
    "Region":"ap-south-1",
    "Type":"t2.micro"
}
```

Notice how different pieces of information use different data types based on what they represent.

---

# ✅ Best Practices

- Choose the correct data type.
- Use meaningful variable names.
- Convert data types only when necessary.
- Store related information using lists or dictionaries.
- Use Boolean values for status checks.

---

# 📝 Quick Notes

> 💡 **Remember**
>
> - Python automatically detects data types.
> - Use `type()` to identify a variable's type.
> - Use `int()`, `float()`, `str()`, and `bool()` for type conversion.
> - Lists are mutable, while tuples are immutable.

---

# 🎯 Interview Questions

1. What is a data type?
2. Why are data types important?
3. What is the difference between `int` and `float`?
4. What is the difference between a list and a tuple?
5. What is a dictionary?
6. What is the purpose of `None`?
7. How do you convert a string into an integer?
8. What does the `type()` function do?

---

# 💻 Practice Exercises

## Exercise 1

Create variables for:

- Name
- Age
- Salary
- City

Print the value and its data type.

---

## Exercise 2

Convert the following values:

- Integer → Float
- Float → Integer
- Integer → String
- String → Integer

---

## Exercise 3

Create a list containing five Linux server names.

Print each server.

---

## Exercise 4

Create a dictionary representing an AWS EC2 instance with:

- Name
- Region
- Instance Type
- Status

Print all the values.

---

# 🚀 Challenge Exercise

Create a Python program that stores the following information using appropriate data types:

- Server Name
- CPU Usage
- Memory Usage
- Running Status
- Open Ports
- AWS Region

Print each value along with its data type using the `type()` function.

---

# 📚 Chapter Summary

In this chapter, you learned:

- What data types are
- Python's built-in data types
- Numeric, text, Boolean, sequence, mapping, set, and None types
- How to check a variable's data type
- How to perform type conversion
- Common beginner mistakes
- Best practices
- Real-world DevOps examples

Understanding data types is essential because every Python program stores and processes data. Choosing the correct data type makes your programs more reliable, efficient, and easier to maintain.

---

## ⏭️ Next Chapter

➡️ **04-Operators.md**
