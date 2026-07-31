# 📘 03 - Return Values

## 📖 What is a Return Value?

A **return value** is the result that a function sends back to the place where it was called.

Instead of only displaying information on the screen, a function can **return** data so that it can be stored, reused, or processed later.

The **`return`** keyword is used to send a value back from a function.

---

# 🎯 Why Do We Need Return Values?

Sometimes we don't want to just print a result.

We may want to:

* Store the result in a variable
* Perform more calculations
* Send the result to another function
* Save it to a file
* Use it in automation scripts

This is where **return values** become useful.

---

# 🧠 Function Without Return

```python
def add():
    print(10 + 20)

add()
```

### Output

```text
30
```

The function prints the result, but the value cannot be reused.

---

# ❌ Problem with print()

```python
def add():
    print(10 + 20)

result = add()

print(result)
```

### Output

```text
30
None
```

Why?

The function prints `30`, but it does **not** return anything.

Python automatically returns **`None`** when a function has no `return` statement.

---

# ✅ Function with Return

```python
def add():
    return 10 + 20

result = add()

print(result)
```

### Output

```text
30
```

Now the value is returned and stored in the variable `result`.

---

# 📝 Returning Values

A function can return numbers, strings, lists, dictionaries, tuples, or even another function.

Example:

```python
def welcome():
    return "Welcome to Python"

message = welcome()

print(message)
```

### Output

```text
Welcome to Python
```

---

# ➕ Returning the Sum of Two Numbers

```python
def add(a, b):
    return a + b

result = add(10, 25)

print(result)
```

### Output

```text
35
```

---

# ➖ Returning the Difference

```python
def subtract(a, b):
    return a - b

print(subtract(20, 5))
```

### Output

```text
15
```

---

# ✖️ Returning the Product

```python
def multiply(a, b):
    return a * b

print(multiply(5, 6))
```

### Output

```text
30
```

---

# ➗ Returning the Division

```python
def divide(a, b):
    return a / b

print(divide(20, 4))
```

### Output

```text
5.0
```

---

# 📦 Returning Multiple Values

Python allows a function to return more than one value.

```python
def student():
    return "Suraj", 25, "Python"

name, age, course = student()

print(name)
print(age)
print(course)
```

### Output

```text
Suraj
25
Python
```

Python actually returns these values as a tuple.

---

# 📋 Returning a List

```python
def fruits():
    return ["Apple", "Mango", "Orange"]

items = fruits()

print(items)
```

### Output

```text
['Apple', 'Mango', 'Orange']
```

---

# 📖 Returning a Dictionary

```python
def employee():
    return {
        "name": "Suraj",
        "department": "DevOps",
        "salary": 50000
    }

emp = employee()

print(emp)
```

### Output

```text
{'name': 'Suraj', 'department': 'DevOps', 'salary': 50000}
```

---

# 📌 Returning a Boolean Value

```python
def is_even(number):
    return number % 2 == 0

print(is_even(10))
print(is_even(7))
```

### Output

```text
True
False
```

---

# 🔄 Returning Early

A function stops executing as soon as it reaches the `return` statement.

```python
def test():
    print("Start")
    return
    print("End")

test()
```

### Output

```text
Start
```

The line after `return` is never executed.

---

# 🖥️ print() vs return

| print()                                  | return                           |
| ---------------------------------------- | -------------------------------- |
| Displays output on the screen            | Sends a value back to the caller |
| Cannot be reused                         | Can be stored in a variable      |
| Used for debugging or displaying results | Used for further processing      |
| Returns `None` by default                | Returns the specified value      |

---

# ☁️ DevOps Example 1 - CPU Usage

```python
def cpu_usage():
    return 82

usage = cpu_usage()

print("CPU Usage:", usage, "%")
```

---

# ☁️ DevOps Example 2 - Server Status

```python
def server_status():
    return "Running"

status = server_status()

print("Server Status:", status)
```

---

# ☁️ DevOps Example 3 - AWS Region

```python
def default_region():
    return "ap-south-1"

print(default_region())
```

---

# ☁️ DevOps Example 4 - Disk Space

```python
def free_disk_space():
    return 125

space = free_disk_space()

print("Free Disk Space:", space, "GB")
```

---

# ⚠️ Common Beginner Mistakes

## Forgetting the Return Statement

```python
def add(a, b):
    a + b
```

Nothing is returned.

Correct:

```python
def add(a, b):
    return a + b
```

---

## Writing Code After return

```python
def demo():
    return 10
    print("Hello")
```

The `print()` statement will never execute.

---

## Confusing print() with return

Incorrect thinking:

```python
def square(x):
    print(x * x)
```

Correct:

```python
def square(x):
    return x * x
```

Use `return` when the result needs to be reused.

---

# 🧪 Practice Exercises

### Exercise 1

Create a function that returns your name.

---

### Exercise 2

Create a function that accepts two numbers and returns their sum.

---

### Exercise 3

Create a function that returns the square of a number.

---

### Exercise 4

Create a function that returns three programming languages.

---

### Exercise 5

Create a function that returns a list of five Linux commands.

---

### Exercise 6

Create a function that returns a dictionary containing:

* Name
* Age
* Course

---

### Exercise 7

Create a function that returns `True` if a number is positive, otherwise `False`.

---

# 🎯 Interview Questions

### 1. What is the purpose of the `return` statement?

The `return` statement sends a value back to the caller of the function.

---

### 2. What happens if a function does not have a `return` statement?

Python automatically returns `None`.

---

### 3. What is the difference between `print()` and `return`?

`print()` displays output on the screen, while `return` sends a value back so it can be reused.

---

### 4. Can a function return multiple values?

Yes. Python allows a function to return multiple values, which are returned as a tuple.

---

### 5. Can a function return a list or dictionary?

Yes. A function can return any Python object, including lists, dictionaries, tuples, strings, numbers, and Boolean values.

---

### 6. Does code after a `return` statement execute?

No. Once a `return` statement is executed, the function immediately stops.

---

# 📌 Key Takeaways

* The `return` statement sends data back from a function.
* Functions without a `return` statement automatically return `None`.
* Returned values can be stored in variables and reused.
* A function can return multiple values.
* Functions can return any Python data type.
* `return` is preferred over `print()` when the result needs further processing.
* Return values are widely used in APIs, automation scripts, cloud applications, and DevOps tools.

---

## ⏭️ Next Chapter

In the next lesson, you'll learn **Variable Scope**, where you'll understand the difference between **local variables**, **global variables**, and how Python manages variable visibility inside and outside functions.
