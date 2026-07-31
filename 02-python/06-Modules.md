# 📘 06 - Modules

## 📖 What is a Module?

A **module** is simply a Python file (`.py`) that contains reusable code.

Instead of writing all your code in one file, you can organize it into multiple files and import them whenever needed.

A module may contain:

* Functions
* Variables
* Classes
* Constants

Modules make programs easier to organize, maintain, and reuse.

---

# 🎯 Why Do We Need Modules?

Imagine you have a large automation project.

Without modules, everything would be written in one file.

```text
main.py
│
├── 5000 lines of code
├── AWS Functions
├── Docker Functions
├── Linux Functions
├── File Handling
└── API Functions
```

Finding and maintaining code becomes difficult.

Instead, divide the project into multiple modules.

```text
automation/
│
├── aws.py
├── docker.py
├── linux.py
├── api.py
└── main.py
```

This approach is cleaner, easier to read, and reusable.

---

# 🧠 Built-in Modules

Python comes with many built-in modules.

Some commonly used modules are:

| Module       | Purpose                        |
| ------------ | ------------------------------ |
| `math`       | Mathematical operations        |
| `random`     | Generate random values         |
| `datetime`   | Work with dates and times      |
| `os`         | Operating system operations    |
| `sys`        | Python interpreter information |
| `json`       | Read and write JSON data       |
| `subprocess` | Execute system commands        |
| `platform`   | System information             |

You can use them without installing anything.

---

# 📥 Importing a Module

Use the `import` keyword.

```python
import math

print(math.sqrt(25))
```

### Output

```text
5.0
```

---

# 📥 Importing Multiple Modules

```python
import math
import random

print(math.pi)
print(random.randint(1, 10))
```

---

# 📥 Importing Specific Functions

Instead of importing the entire module, you can import only what you need.

```python
from math import sqrt

print(sqrt(81))
```

### Output

```text
9.0
```

---

# 📥 Importing Multiple Functions

```python
from math import sqrt, factorial

print(sqrt(64))
print(factorial(5))
```

---

# 🏷️ Import with Alias

Sometimes module names are long.

Use `as` to create a shorter alias.

```python
import math as m

print(m.sqrt(36))
print(m.pi)
```

---

# 🎲 Using the random Module

```python
import random

print(random.randint(1, 100))
```

Every execution generates a random number.

---

# 📅 Using the datetime Module

```python
import datetime

today = datetime.datetime.now()

print(today)
```

---

# 💻 Using the os Module

The `os` module allows you to interact with the operating system.

```python
import os

print(os.getcwd())
```

This prints the current working directory.

---

# 🖥️ Using the platform Module

```python
import platform

print(platform.system())
print(platform.release())
```

Example Output

```text
Windows
11
```

---

# 📂 Creating Your Own Module

Suppose you create a file named **math_utils.py**

```python
def add(a, b):
    return a + b

def multiply(a, b):
    return a * b
```

Now create another file named **main.py**

```python
import math_utils

print(math_utils.add(10, 20))
print(math_utils.multiply(5, 6))
```

### Output

```text
30
30
```

---

# 📥 Import Specific Function

Instead of importing the whole module:

```python
from math_utils import add

print(add(50, 20))
```

---

# 🗂️ Project Structure

```text
project/
│
├── math_utils.py
└── main.py
```

This is the simplest example of modular programming.

---

# ☁️ DevOps Example 1 - Using os Module

```python
import os

print(os.listdir())
```

Displays all files and folders in the current directory.

---

# ☁️ DevOps Example 2 - Using subprocess Module

```python
import subprocess

subprocess.run(["hostname"])
```

Runs the `hostname` command on your system.

---

# ☁️ DevOps Example 3 - Using json Module

```python
import json

data = {
    "server": "Web-01",
    "status": "Running"
}

print(json.dumps(data, indent=4))
```

### Output

```json
{
    "server": "Web-01",
    "status": "Running"
}
```

---

# ☁️ DevOps Example 4 - Using sys Module

```python
import sys

print(sys.version)
```

Displays the installed Python version.

---

# ⚠️ Common Beginner Mistakes

## Forgetting to Import

Incorrect

```python
print(math.sqrt(25))
```

### Error

```text
NameError: name 'math' is not defined
```

Correct

```python
import math

print(math.sqrt(25))
```

---

## Wrong Module Name

```python
import maths
```

Python will raise an error because the correct module name is `math`.

---

## Naming Your File as a Built-in Module

Suppose your file is named:

```text
random.py
```

Then:

```python
import random
```

Python imports your file instead of the built-in `random` module.

Avoid using names such as:

* math.py
* random.py
* json.py
* os.py
* sys.py

for your own files.

---

# 🧪 Practice Exercises

### Exercise 1

Import the `math` module and print the square root of 144.

---

### Exercise 2

Import the `random` module and generate a random number between 1 and 50.

---

### Exercise 3

Display the current date and time using the `datetime` module.

---

### Exercise 4

Print your current working directory using the `os` module.

---

### Exercise 5

Create your own module containing:

* add()
* subtract()
* multiply()

Import it into another file and use all three functions.

---

### Exercise 6

Import the `platform` module and display:

* Operating System
* Python Version

---

### Exercise 7

Write a program using the `json` module to display a server configuration dictionary in JSON format.

---

# 🎯 Interview Questions

### 1. What is a module?

A module is a Python file containing reusable code such as functions, variables, and classes.

---

### 2. Why are modules used?

Modules improve code organization, reusability, and maintainability.

---

### 3. How do you import a module?

Using the `import` keyword.

Example:

```python
import math
```

---

### 4. What is the difference between:

```python
import math
```

and

```python
from math import sqrt
```

* `import math` imports the entire module.
* `from math import sqrt` imports only the `sqrt()` function.

---

### 5. What is an alias in Python?

An alias is another name given to a module using the `as` keyword.

Example:

```python
import math as m
```

---

### 6. Can we create our own modules?

Yes. Any Python file (`.py`) can be used as a custom module.

---

### 7. Name some commonly used modules in DevOps.

* `os`
* `sys`
* `json`
* `subprocess`
* `platform`
* `boto3`
* `requests`

---

# 📌 Key Takeaways

* A module is a reusable Python file.
* Python provides many built-in modules.
* Use `import` to include a module.
* Use `from ... import ...` to import specific functions.
* Use `as` to create module aliases.
* Custom modules help organize large projects.
* Modules are heavily used in DevOps automation, cloud scripting, and system administration.

---

## ⏭️ Next Chapter

In the next lesson, you'll learn **Packages**, where you'll organize multiple related modules into folders and build professional Python project structures used in real-world applications.
