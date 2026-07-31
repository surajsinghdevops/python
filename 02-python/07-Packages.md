# 📘 07 - Packages

## 📖 What is a Package?

A **package** is a collection of related Python modules organized inside a folder.

Think of it this way:

* **Module** → A single Python file (`.py`)
* **Package** → A folder containing one or more Python modules

Packages help organize large projects by grouping related modules together.

---

# 🎯 Why Do We Need Packages?

Imagine you're building a DevOps automation project.

Without packages:

```text
aws.py
docker.py
linux.py
jenkins.py
terraform.py
git.py
github.py
kubernetes.py
main.py
```

As the project grows, managing all these files becomes difficult.

Instead, organize them into packages.

```text
automation/
│
├── aws/
├── docker/
├── linux/
├── kubernetes/
└── main.py
```

This structure is cleaner, easier to maintain, and easier to understand.

---

# 🧠 Module vs Package

| Module              | Package                                   |
| ------------------- | ----------------------------------------- |
| A single `.py` file | A folder containing multiple modules      |
| Stores related code | Groups related modules                    |
| Imported directly   | Can contain many modules and sub-packages |

---

# 📂 Package Structure

Suppose we have the following project:

```text
project/
│
├── main.py
│
└── utilities/
    │
    ├── __init__.py
    ├── maths.py
    └── strings.py
```

Here:

* `utilities` is a package.
* `maths.py` and `strings.py` are modules.
* `main.py` is the main application.

---

# 📄 What is **init**.py?

`__init__.py` is a special Python file that marks a directory as a package.

It can also contain initialization code that runs when the package is imported.

Example:

```text
utilities/
│
├── __init__.py
├── maths.py
└── strings.py
```

In modern Python (3.3+), `__init__.py` is optional for many cases, but it's still a good practice to include it in your packages for compatibility and clarity.

---

# 📥 Importing a Module from a Package

Suppose `maths.py` contains:

```python
def add(a, b):
    return a + b
```

Now in `main.py`:

```python
from utilities import maths

print(maths.add(10, 20))
```

### Output

```text
30
```

---

# 📥 Importing a Specific Function

Instead of importing the entire module:

```python
from utilities.maths import add

print(add(50, 10))
```

### Output

```text
60
```

---

# 📥 Import Multiple Functions

Suppose `maths.py` contains:

```python
def add(a, b):
    return a + b

def subtract(a, b):
    return a - b

def multiply(a, b):
    return a * b
```

Then:

```python
from utilities.maths import add, multiply

print(add(20, 10))
print(multiply(5, 6))
```

---

# 📁 Creating Multiple Packages

Professional projects often contain several packages.

```text
project/
│
├── aws/
│   ├── __init__.py
│   ├── ec2.py
│   ├── s3.py
│   └── iam.py
│
├── linux/
│   ├── __init__.py
│   ├── users.py
│   ├── disk.py
│   └── network.py
│
├── docker/
│   ├── __init__.py
│   ├── images.py
│   ├── containers.py
│   └── volumes.py
│
└── main.py
```

This is similar to how enterprise Python applications are organized.

---

# ☁️ DevOps Example 1 - AWS Package

```text
aws/
│
├── __init__.py
├── ec2.py
├── s3.py
└── iam.py
```

Example:

`ec2.py`

```python
def create_instance():
    print("Creating EC2 Instance")
```

`main.py`

```python
from aws import ec2

ec2.create_instance()
```

---

# ☁️ DevOps Example 2 - Linux Package

```text
linux/
│
├── __init__.py
├── users.py
└── services.py
```

`services.py`

```python
def restart_nginx():
    print("Restarting Nginx Service")
```

`main.py`

```python
from linux import services

services.restart_nginx()
```

---

# ☁️ DevOps Example 3 - Docker Package

```text
docker/
│
├── __init__.py
├── images.py
└── containers.py
```

`containers.py`

```python
def list_containers():
    print("Listing Docker Containers")
```

`main.py`

```python
from docker import containers

containers.list_containers()
```

---

# 🏗️ Example Project Structure

```text
cloud_automation/
│
├── aws/
│   ├── __init__.py
│   ├── ec2.py
│   ├── s3.py
│   └── iam.py
│
├── monitoring/
│   ├── __init__.py
│   ├── cpu.py
│   ├── memory.py
│   └── disk.py
│
├── notifications/
│   ├── __init__.py
│   ├── email.py
│   └── slack.py
│
├── config.py
└── main.py
```

This type of structure is common in real-world automation projects.

---

# ⚠️ Common Beginner Mistakes

## Forgetting `__init__.py`

Although modern Python often works without it, including `__init__.py` makes your package structure explicit and improves compatibility.

---

## Wrong Import Path

Incorrect:

```python
from maths import add
```

Correct:

```python
from utilities.maths import add
```

Always include the package name in the import path.

---

## Circular Imports

Avoid modules importing each other unnecessarily.

Example:

```text
module_a.py → imports module_b.py

module_b.py → imports module_a.py
```

This creates a circular dependency and may lead to import errors.

---

## Poor Package Organization

Avoid placing unrelated modules in the same package.

For example:

```text
utilities/
│
├── aws.py
├── docker.py
├── calculator.py
├── student.py
└── music.py
```

Instead, organize related modules into separate packages.

---

# 🧪 Practice Exercises

### Exercise 1

Create a package named `utilities`.

Add:

* `maths.py`
* `strings.py`

Import one function from each module.

---

### Exercise 2

Create an `aws` package containing:

* `ec2.py`
* `s3.py`

Create one function in each module and call them from `main.py`.

---

### Exercise 3

Create a `linux` package with:

* `users.py`
* `services.py`

Write one function in each module.

---

### Exercise 4

Create a package named `calculator`.

Add modules:

* `addition.py`
* `subtraction.py`

Import both modules into `main.py`.

---

### Exercise 5

Design a package structure for a DevOps automation project.

Include packages for:

* AWS
* Docker
* Kubernetes
* Monitoring

---

# 🎯 Interview Questions

### 1. What is a package in Python?

A package is a folder that contains one or more Python modules.

---

### 2. What is the difference between a module and a package?

A module is a single Python file, while a package is a folder containing multiple modules.

---

### 3. What is `__init__.py`?

`__init__.py` is a special file that identifies a directory as a Python package and can contain package initialization code.

---

### 4. Can a package contain multiple modules?

Yes. A package can contain many modules and even sub-packages.

---

### 5. How do you import a module from a package?

Example:

```python
from utilities import maths
```

---

### 6. Why are packages useful?

Packages improve code organization, readability, maintainability, and scalability.

---

### 7. Where are packages used in real-world projects?

Packages are used in almost every professional Python application, including:

* Web applications
* Data science projects
* Automation tools
* Cloud applications
* DevOps projects

---

# 📌 Key Takeaways

* A package is a folder containing related Python modules.
* Packages help organize large projects.
* `__init__.py` identifies a directory as a package and is still recommended.
* Import modules using the package name.
* Large Python applications are organized using packages.
* Packages make projects easier to maintain and scale.
* Professional DevOps automation projects rely heavily on packages.

---

## ⏭️ Next Chapter

In the next lesson, you'll learn **Virtual Environments**, where you'll discover how to isolate project dependencies, install third-party packages safely, and manage Python projects like a professional developer or DevOps Engineer.
