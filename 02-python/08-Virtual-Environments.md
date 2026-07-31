# 📘 08 - Virtual Environments

## 📖 What is a Virtual Environment?

A **Virtual Environment** is an isolated Python environment for a project.

It allows each project to have its own:

* Python packages
* Library versions
* Dependencies

Without affecting other Python projects on your computer.

Think of it as creating a **private workspace** for every Python project.

---

# 🎯 Why Do We Need Virtual Environments?

Imagine you have two Python projects.

### Project A

Requires:

```text
requests==2.28.0
```

### Project B

Requires:

```text
requests==2.32.3
```

If both projects use the same global Python installation, one version will overwrite the other and may cause compatibility issues.

A virtual environment solves this problem by keeping each project's dependencies separate.

---

# 🧠 Global Environment vs Virtual Environment

### Global Python Installation

```text
Python
│
├── Project A
├── Project B
└── Project C
```

All projects share the same installed packages.

---

### Virtual Environments

```text
Project A
│
├── venv/
└── requests 2.28.0

Project B
│
├── venv/
└── requests 2.32.3
```

Each project has its own isolated environment.

---

# 📦 What is `venv`?

`venv` is Python's built-in module for creating virtual environments.

No additional installation is required.

---

# ✅ Check Python Version

Before creating a virtual environment, verify that Python is installed.

### Windows

```bash
python --version
```

### Linux / macOS

```bash
python3 --version
```

Example Output

```text
Python 3.13.0
```

---

# 🏗️ Create a Virtual Environment

Navigate to your project folder.

### Windows

```bash
python -m venv venv
```

### Linux / macOS

```bash
python3 -m venv venv
```

Explanation:

* `python` → Runs the Python interpreter.
* `-m` → Executes a module.
* `venv` → Built-in module for creating virtual environments.
* The last `venv` → Name of the virtual environment folder.

---

# 📂 Project Structure

After creation:

```text
my_project/
│
├── venv/
├── main.py
└── requirements.txt
```

The `venv` folder contains an isolated Python interpreter and installed packages.

---

# ▶️ Activate the Virtual Environment

Before installing packages, activate the virtual environment.

### Windows (Command Prompt)

```bash
venv\Scripts\activate
```

### Windows (PowerShell)

```powershell
venv\Scripts\Activate.ps1
```

### Linux / macOS

```bash
source venv/bin/activate
```

After activation, your terminal usually displays:

```text
(venv)
```

This indicates the virtual environment is active.

---

# ⏹️ Deactivate the Virtual Environment

When you are finished working, deactivate it.

```bash
deactivate
```

The `(venv)` prefix disappears from your terminal.

---

# 📥 Install a Package

After activation, install packages using `pip`.

```bash
pip install requests
```

You can install any library inside the virtual environment.

Example:

```bash
pip install boto3
```

```bash
pip install flask
```

Only the current project can use these installed packages.

---

# 📋 View Installed Packages

To display all installed packages:

```bash
pip list
```

Example Output

```text
Package      Version
------------ --------
requests     2.32.3
urllib3      2.5.0
certifi      2026.6.20
```

---

# 💾 Save Dependencies

To save installed packages into a file:

```bash
pip freeze > requirements.txt
```

Example `requirements.txt`

```text
boto3==1.40.20
requests==2.32.3
urllib3==2.5.0
```

This file records the exact package versions used by your project.

---

# 📥 Install from `requirements.txt`

If someone shares a project with you, install all required packages using:

```bash
pip install -r requirements.txt
```

This recreates the project's dependencies.

---

# 🔄 Upgrade a Package

Upgrade a package to the latest version.

```bash
pip install --upgrade requests
```

---

# ❌ Uninstall a Package

Remove a package from the virtual environment.

```bash
pip uninstall requests
```

---

# ☁️ DevOps Example 1 - Automation Project

```text
server_automation/
│
├── venv/
├── main.py
├── requirements.txt
└── logs/
```

Install dependencies:

```bash
pip install boto3 requests
```

Save them:

```bash
pip freeze > requirements.txt
```

---

# ☁️ DevOps Example 2 - Flask API Project

```text
flask_api/
│
├── venv/
├── app.py
├── requirements.txt
└── templates/
```

Install Flask:

```bash
pip install flask
```

---

# ☁️ DevOps Example 3 - AWS Automation

```text
aws_scripts/
│
├── venv/
├── ec2.py
├── s3.py
└── requirements.txt
```

Install:

```bash
pip install boto3
```

---

# 📝 Common pip Commands

| Command                           | Purpose                                  |
| --------------------------------- | ---------------------------------------- |
| `pip install package`             | Install a package                        |
| `pip uninstall package`           | Remove a package                         |
| `pip list`                        | Show installed packages                  |
| `pip freeze`                      | Display installed packages with versions |
| `pip install -r requirements.txt` | Install packages from a file             |
| `pip install --upgrade package`   | Upgrade a package                        |

---

# ⚠️ Common Beginner Mistakes

## Installing Packages Without Activating the Virtual Environment

Incorrect:

```bash
pip install requests
```

If the virtual environment is not active, the package may be installed globally.

Always activate the virtual environment first.

---

## Forgetting `requirements.txt`

Many beginners install packages but never save them.

Always generate:

```bash
pip freeze > requirements.txt
```

This allows others (or your future self) to recreate the same environment.

---

## Uploading `venv` to GitHub

Do **not** upload the `venv` folder.

Instead, upload:

* Source code
* `requirements.txt`

Add `venv/` to your `.gitignore` file.

Example:

```gitignore
venv/
```

---

## Using the Wrong Python Interpreter

In editors like VS Code, ensure the selected interpreter belongs to your virtual environment. Otherwise, your code may use the global Python installation instead of the isolated one.

---

# 🧪 Practice Exercises

### Exercise 1

Create a virtual environment named `venv`.

---

### Exercise 2

Activate the virtual environment.

---

### Exercise 3

Install the `requests` package.

---

### Exercise 4

Install the `boto3` package.

---

### Exercise 5

Display all installed packages.

---

### Exercise 6

Create a `requirements.txt` file using `pip freeze`.

---

### Exercise 7

Deactivate the virtual environment.

---

# 🎯 Interview Questions

### 1. What is a virtual environment?

A virtual environment is an isolated Python environment that allows each project to have its own packages and dependencies.

---

### 2. Why do we use virtual environments?

To avoid dependency conflicts between projects and keep project dependencies isolated.

---

### 3. Which module is used to create a virtual environment?

The built-in `venv` module.

---

### 4. How do you create a virtual environment?

Windows:

```bash
python -m venv venv
```

Linux / macOS:

```bash
python3 -m venv venv
```

---

### 5. How do you activate a virtual environment?

Windows:

```bash
venv\Scripts\activate
```

Linux / macOS:

```bash
source venv/bin/activate
```

---

### 6. What is `requirements.txt`?

A file that contains all project dependencies and their versions.

---

### 7. Why should `venv` not be committed to GitHub?

Because it contains generated files that can be recreated from `requirements.txt`. Uploading it unnecessarily increases repository size.

---

# 📌 Key Takeaways

* A virtual environment isolates project dependencies.
* Use the built-in `venv` module to create one.
* Activate the environment before installing packages.
* Use `pip` to install and manage packages.
* Save dependencies using `requirements.txt`.
* Never upload the `venv` folder to GitHub.
* Virtual environments are an essential part of professional Python development and DevOps automation.

---

# 🚀 Congratulations!

You have completed **Module 2 – Functions & Modular Programming** 🎉

You now know how to:

* ✅ Create reusable functions
* ✅ Pass arguments to functions
* ✅ Return values
* ✅ Understand variable scope
* ✅ Use lambda functions
* ✅ Work with modules
* ✅ Organize code into packages
* ✅ Manage project dependencies using virtual environments

These skills form the foundation for building real-world Python automation scripts.

---

## ⏭️ Next Module

In **Module 3**, you'll learn:

* 📂 File Handling
* 📄 CSV Files
* 📑 JSON
* ⚠️ Exception Handling
* 📝 Logging
* 🐧 Linux Automation with `subprocess`

By the end of Module 3, you'll be able to build practical DevOps automation scripts that interact with files, execute Linux commands, and process structured data.
