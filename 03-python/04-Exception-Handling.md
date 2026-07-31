# 📘 04 - Exception Handling

## 📖 What is Exception Handling?

An **exception** is an error that occurs while a Python program is running.

If an exception is not handled, the program stops immediately and displays an error message.

**Exception Handling** allows us to catch these errors and respond gracefully instead of crashing the program.

---

# 🎯 Why Do We Need Exception Handling?

Imagine a user enters text instead of a number.

Without exception handling:

```python
age = int(input("Enter your age: "))
print(age)
```

Input:

```text
abc
```

Output:

```text
ValueError: invalid literal for int()
```

The program crashes.

With exception handling, we can display a friendly message instead.

---

# 🧠 Common Python Exceptions

| Exception           | Description                                            |
| ------------------- | ------------------------------------------------------ |
| `ValueError`        | Invalid value (e.g., converting `"abc"` to an integer) |
| `TypeError`         | Invalid operation between incompatible types           |
| `ZeroDivisionError` | Division by zero                                       |
| `IndexError`        | List index out of range                                |
| `KeyError`          | Dictionary key not found                               |
| `FileNotFoundError` | File does not exist                                    |
| `NameError`         | Variable is not defined                                |

---

# 🛡️ The `try` and `except` Blocks

Basic syntax:

```python
try:
    # Code that may raise an exception
except:
    # Code that runs if an exception occurs
```

Example:

```python
try:
    number = int(input("Enter a number: "))
    print(number)
except:
    print("Invalid input.")
```

---

# 🎯 Catching a Specific Exception

It is better to catch specific exceptions.

```python
try:
    number = int(input("Enter a number: "))
except ValueError:
    print("Please enter a valid integer.")
```

---

# ➗ Handling Division by Zero

```python
try:
    result = 10 / 0
    print(result)
except ZeroDivisionError:
    print("You cannot divide by zero.")
```

Output:

```text
You cannot divide by zero.
```

---

# 📂 Handling Missing Files

```python
try:
    with open("data.txt", "r") as file:
        print(file.read())
except FileNotFoundError:
    print("File not found.")
```

This prevents the program from crashing if the file is missing.

---

# 🎯 Handling Multiple Exceptions

```python
try:
    number = int(input("Enter a number: "))
    result = 100 / number
    print(result)

except ValueError:
    print("Please enter a valid number.")

except ZeroDivisionError:
    print("Division by zero is not allowed.")
```

---

# ✅ Using `else`

The `else` block runs only if **no exception** occurs.

```python
try:
    number = int(input("Enter a number: "))
except ValueError:
    print("Invalid input.")
else:
    print("You entered:", number)
```

---

# 🧹 Using `finally`

The `finally` block always runs, whether an exception occurs or not.

```python
try:
    file = open("notes.txt", "r")
    print(file.read())
except FileNotFoundError:
    print("File not found.")
finally:
    print("Program finished.")
```

`finally` is commonly used to release resources, close connections, or perform cleanup.

---

# 📌 Complete Example

```python
try:
    number = int(input("Enter a number: "))
    result = 100 / number

except ValueError:
    print("Please enter numbers only.")

except ZeroDivisionError:
    print("Cannot divide by zero.")

else:
    print("Result:", result)

finally:
    print("Thank you for using the program.")
```

---

# ☁️ DevOps Example 1 - Read a Configuration File

```python
try:
    with open("config.txt", "r") as file:
        print(file.read())
except FileNotFoundError:
    print("Configuration file not found.")
```

---

# ☁️ DevOps Example 2 - Server List Reader

```python
try:
    with open("servers.txt", "r") as file:
        for server in file:
            print(server.strip())
except FileNotFoundError:
    print("Server list not found.")
```

---

# ☁️ DevOps Example 3 - User Input Validation

```python
try:
    port = int(input("Enter server port: "))
    print("Port:", port)
except ValueError:
    print("Port must be a number.")
```

---

# ☁️ DevOps Example 4 - Safe Log File Reader

```python
try:
    with open("server.log", "r") as file:
        print(file.read())
except FileNotFoundError:
    print("Log file not found.")
finally:
    print("Log check completed.")
```

---

# 🆚 `try`, `except`, `else`, and `finally`

| Block     | Purpose                                   |
| --------- | ----------------------------------------- |
| `try`     | Contains code that may raise an exception |
| `except`  | Handles the exception                     |
| `else`    | Runs only if no exception occurs          |
| `finally` | Always runs, regardless of exceptions     |

---

# ⚠️ Common Beginner Mistakes

## Using a Bare `except`

Incorrect:

```python
try:
    number = int(input())
except:
    print("Error")
```

Better:

```python
try:
    number = int(input())
except ValueError:
    print("Invalid number.")
```

Catch specific exceptions whenever possible.

---

## Ignoring Exceptions

Incorrect:

```python
try:
    number = int(input())
except:
    pass
```

This hides errors and makes debugging difficult.

---

## Putting Too Much Code Inside `try`

Incorrect:

```python
try:
    # Hundreds of lines of code
```

Only place the code that might fail inside the `try` block.

---

## Forgetting `finally` for Cleanup

When working with files, databases, or network connections, use `finally` (or a `with` statement for files) to ensure resources are released.

---

# 🧪 Practice Exercises

### Exercise 1

Write a program that catches a `ValueError` when the user enters invalid input.

---

### Exercise 2

Handle a `ZeroDivisionError` while dividing two numbers.

---

### Exercise 3

Open a file safely and handle `FileNotFoundError`.

---

### Exercise 4

Write a program using `try`, `except`, and `else`.

---

### Exercise 5

Write a program using `try`, `except`, and `finally`.

---

### Exercise 6

Handle both `ValueError` and `ZeroDivisionError` in the same program.

---

### Exercise 7

Create a program that asks for a server port number and validates the input using exception handling.

---

# 🎯 Interview Questions

### 1. What is an exception?

An exception is an error that occurs during the execution of a program.

---

### 2. Why do we use exception handling?

To prevent the program from crashing and handle errors gracefully.

---

### 3. What is the purpose of the `try` block?

It contains code that might raise an exception.

---

### 4. What is the purpose of the `except` block?

It catches and handles exceptions.

---

### 5. What is the purpose of the `else` block?

It runs only when no exception occurs.

---

### 6. What is the purpose of the `finally` block?

It always executes, whether an exception occurs or not.

---

### 7. Name four common Python exceptions.

* `ValueError`
* `ZeroDivisionError`
* `FileNotFoundError`
* `IndexError`

---

# 📌 Key Takeaways

* Exceptions are runtime errors.
* Use `try` to wrap code that may fail.
* Use `except` to handle specific exceptions.
* Use `else` for code that should run only if no error occurs.
* Use `finally` for cleanup tasks.
* Catch specific exceptions instead of using a generic `except`.
* Exception handling is essential for writing reliable automation scripts and DevOps tools.

---

## ⏭️ Next Chapter

In the next lesson, you'll learn **JSON**, where you'll read and write structured data used in APIs, cloud services, configuration files, and automation scripts.
