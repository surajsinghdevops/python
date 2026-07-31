# 📘 01 - Functions

## 📖 What is a Function?

A **function** is a reusable block of code that performs a specific task.

Instead of writing the same code multiple times, you can write it once inside a function and call it whenever needed.

Think of a function as a **machine**:

* 📥 It can receive input.
* ⚙️ It performs some work.
* 📤 It may return an output.

Functions make programs easier to read, maintain, and reuse.

---

# 🎯 Why Do We Need Functions?

Imagine you need to print a welcome message 100 times.

Without functions, you would repeat the same code again and again.

Using a function, you write the code once and call it whenever needed.

### ❌ Without Functions

```python
print("Welcome to Python")

print("Welcome to Python")

print("Welcome to Python")

print("Welcome to Python")
```

This approach creates unnecessary duplicate code.

---

### ✅ With Functions

```python
def welcome():
    print("Welcome to Python")

welcome()
welcome()
welcome()
welcome()
```

The function can be reused as many times as needed.

---

# ✅ Advantages of Functions

* Reusable code
* Reduces duplication
* Easier to maintain
* Improves readability
* Makes debugging easier
* Helps organize large programs
* Encourages modular programming

---

# 🧠 Function Syntax

```python
def function_name():
    # Function body
    print("Hello World")
```

### Explanation

* `def` → Keyword used to define a function.
* `function_name` → Name of the function.
* `()` → Parentheses used for parameters (if any).
* `:` → Starts the function body.
* Indentation is mandatory inside the function.

---

# ✨ Creating Your First Function

```python
def hello():
    print("Hello World")
```

Nothing happens yet because the function has only been **defined**.

---

# ▶️ Calling a Function

To execute a function, call it using its name followed by parentheses.

```python
def hello():
    print("Hello World")

hello()
```

### Output

```text
Hello World
```

---

# 🔄 Calling a Function Multiple Times

```python
def greet():
    print("Welcome to Python")

greet()
greet()
greet()
```

### Output

```text
Welcome to Python
Welcome to Python
Welcome to Python
```

---

# 📝 Multiple Functions

A program can contain many functions.

```python
def morning():
    print("Good Morning")

def afternoon():
    print("Good Afternoon")

def night():
    print("Good Night")

morning()
afternoon()
night()
```

### Output

```text
Good Morning
Good Afternoon
Good Night
```

---

# 🖥️ Real-Life Example

```python
def start_computer():
    print("Starting the computer...")

def open_browser():
    print("Opening Chrome...")

start_computer()
open_browser()
```

---

# ☁️ DevOps Example

Automation scripts are usually divided into small functions.

```python
def restart_server():
    print("Restarting Linux server...")

def check_disk_space():
    print("Checking disk usage...")

def deploy_application():
    print("Deploying application...")

restart_server()
check_disk_space()
deploy_application()
```

Keeping each task in its own function makes automation scripts easier to maintain.

---

# 📖 Function Naming Rules

A function name:

* Should be meaningful.
* Should describe the task it performs.
* Should follow the **snake_case** naming convention.
* Should begin with a letter or underscore.
* Cannot contain spaces.
* Cannot start with a number.

### ✅ Good Examples

```python
calculate_salary()

restart_server()

create_user()

backup_database()
```

### ❌ Bad Examples

```python
abc()

xyz()

test1()

myFunction()
```

---

# 📝 Docstrings

A **docstring** is a short description of what a function does.

It is written inside triple quotes immediately after the function definition.

```python
def greet():
    """Prints a welcome message."""
    print("Welcome")
```

Docstrings improve code readability and documentation.

---

# 💬 Comments

Comments explain the code.

Python ignores comments while executing the program.

```python
# This function prints a welcome message

def welcome():
    print("Welcome")
```

---

# ⚠️ Common Beginner Mistakes

### Forgetting to Call the Function

```python
def hello():
    print("Hello")
```

Nothing will be printed because the function was never called.

Correct:

```python
hello()
```

---

### Missing Parentheses

Incorrect:

```python
hello
```

Correct:

```python
hello()
```

---

### Incorrect Indentation

Incorrect:

```python
def hello():
print("Hello")
```

Correct:

```python
def hello():
    print("Hello")
```

---

# 🧪 Practice Exercises

### Exercise 1

Create a function that prints:

```text
Welcome to DevOps
```

---

### Exercise 2

Create a function named `linux()` that prints:

```text
Linux is awesome!
```

---

### Exercise 3

Create three functions:

* `docker()`
* `kubernetes()`
* `aws()`

Each function should print a different message.

---

### Exercise 4

Create a function named `python_course()` and call it five times.

---

### Exercise 5

Create a function named `goodbye()` that prints:

```text
Thank you for learning Python!
```

---

# 🎯 Interview Questions

### 1. What is a function?

A function is a reusable block of code that performs a specific task.

---

### 2. Which keyword is used to create a function?

The `def` keyword.

---

### 3. How do you execute a function?

By calling it using its name followed by parentheses.

Example:

```python
hello()
```

---

### 4. Can a program have multiple functions?

Yes. A Python program can contain any number of functions.

---

### 5. Why are functions important?

Functions reduce duplicate code, improve readability, simplify debugging, and make programs modular and reusable.

---

# 📌 Key Takeaways

* A function is a reusable block of code.
* Functions are created using the `def` keyword.
* A function does not execute until it is called.
* One function can be called multiple times.
* Meaningful function names improve code readability.
* Functions are heavily used in automation and DevOps scripting.
* Docstrings and comments make your code easier to understand.

---

## ⏭️ Next Chapter

In the next lesson, you'll learn **Function Arguments**, where you'll discover how to pass data into functions to make them more flexible and reusable.
