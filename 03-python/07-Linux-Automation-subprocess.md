# 📘 07 - Linux Automation with `subprocess`

## 📖 What is `subprocess`?

The **`subprocess`** module allows Python programs to execute system commands, shell commands, and external programs.

Instead of manually typing Linux commands in the terminal, you can automate them using Python.

Python includes the `subprocess` module in its standard library, so no additional installation is required.

---

# 🎯 Why Do We Need `subprocess`?

Many DevOps tasks require running Linux commands such as:

* Checking disk usage
* Viewing memory usage
* Listing running processes
* Creating directories
* Restarting services
* Checking server status
* Running shell scripts

Using `subprocess`, Python can perform these tasks automatically.

---

# 🧠 Importing the Module

```python id="u1x3pk"
import subprocess
```

---

# ▶️ Running a Simple Command

```python id="j7m2rd"
import subprocess

subprocess.run(["pwd"])
```

### Output

```text id="k5z8vb"
/home/suraj
```

`subprocess.run()` executes the command and waits until it finishes.

---

# 📄 Running Multiple Commands

```python id="t9f6cq"
import subprocess

subprocess.run(["date"])
subprocess.run(["whoami"])
subprocess.run(["hostname"])
```

---

# 📥 Capturing Command Output

```python id="r8d4nm"
import subprocess

result = subprocess.run(
    ["hostname"],
    capture_output=True,
    text=True
)

print(result.stdout)
```

### Output

```text id="p2v7yh"
web01
```

* `capture_output=True` captures the command output.
* `text=True` returns the output as a string instead of bytes.

---

# 📄 Running Commands with Arguments

```python id="c6m1qs"
import subprocess

subprocess.run(["ls", "-l"])
```

Each argument is a separate item in the list.

---

# 📂 Creating a Directory

```python id="w4n9tb"
import subprocess

subprocess.run(["mkdir", "backup"])
```

Creates a directory named `backup`.

---

# 📂 Listing Files

```python id="h8k2vr"
import subprocess

subprocess.run(["ls"])
```

---

# 📅 Display Current Date

```python id="z3q7lx"
import subprocess

subprocess.run(["date"])
```

---

# 👤 Display Current User

```python id="b6v5pt"
import subprocess

subprocess.run(["whoami"])
```

---

# 🌐 Display Hostname

```python id="d1m8kw"
import subprocess

subprocess.run(["hostname"])
```

---

# 💾 Check Disk Usage

```python id="g2r6pa"
import subprocess

subprocess.run(["df", "-h"])
```

---

# 🧠 Check Memory Usage

```python id="e9w3cn"
import subprocess

subprocess.run(["free", "-h"])
```

---

# ⚙️ Check Running Processes

```python id="y4k7qt"
import subprocess

subprocess.run(["ps", "-ef"])
```

---

# 📥 Saving Command Output

```python id="m5d2xp"
import subprocess

result = subprocess.run(
    ["hostname"],
    capture_output=True,
    text=True
)

with open("hostname.txt", "w") as file:
    file.write(result.stdout)
```

The hostname is saved into a text file.

---

# 📜 Running a Shell Script

Create a file named `backup.sh`

```bash id="q7p4sv"
#!/bin/bash

echo "Backup Started"
```

Run it from Python:

```python id="k3r8yn"
import subprocess

subprocess.run(["bash", "backup.sh"])
```

---

# ☁️ DevOps Example 1 - Server Information

```python id="v6m1fh"
import subprocess

commands = [
    "hostname",
    "whoami",
    "date"
]

for command in commands:
    result = subprocess.run(
        [command],
        capture_output=True,
        text=True
    )

    print(result.stdout.strip())
```

---

# ☁️ DevOps Example 2 - System Health Report

```python id="t8x5wb"
import subprocess

with open("health_report.txt", "w") as report:

    commands = [
        ["hostname"],
        ["uptime"],
        ["df", "-h"],
        ["free", "-h"]
    ]

    for command in commands:
        result = subprocess.run(
            command,
            capture_output=True,
            text=True
        )

        report.write(result.stdout)
        report.write("\n")
```

---

# ☁️ DevOps Example 3 - Execute Multiple Commands

```python id="f1p9yc"
import subprocess

commands = [
    ["pwd"],
    ["whoami"],
    ["hostname"],
    ["date"]
]

for command in commands:
    subprocess.run(command)
```

---

# ☁️ DevOps Example 4 - Check Service Status

```python id="a3v6qm"
import subprocess

result = subprocess.run(
    ["systemctl", "status", "ssh"],
    capture_output=True,
    text=True
)

print(result.stdout)
```

> **Note:** The service name may differ depending on your Linux distribution (for example, `ssh` or `sshd`).

---

# 🆚 `os.system()` vs `subprocess`

| `os.system()`                | `subprocess`           |
| ---------------------------- | ---------------------- |
| Older approach               | Modern approach        |
| Limited functionality        | More powerful          |
| Difficult to capture output  | Easy to capture output |
| Less flexible                | Highly flexible        |
| Not recommended for new code | Recommended            |

---

# ⚠️ Common Beginner Mistakes

## Using a Single String Instead of a List

Incorrect

```python id="n2m7dw"
subprocess.run("ls -l")
```

Better

```python id="r5q8ph"
subprocess.run(["ls", "-l"])
```

Passing a list is clearer and avoids many issues.

---

## Forgetting `capture_output=True`

Without it:

```python id="u4t9vb"
result = subprocess.run(["hostname"])
```

There is no captured output in `result.stdout`.

Correct

```python id="j6k3xn"
result = subprocess.run(
    ["hostname"],
    capture_output=True,
    text=True
)
```

---

## Forgetting `text=True`

Without `text=True`, output is returned as bytes.

Correct

```python id="m8r5fq"
text=True
```

returns a normal Python string.

---

## Ignoring Command Errors

If a command fails, check its return code.

```python id="q9v2lk"
import subprocess

result = subprocess.run(
    ["hostname"],
    capture_output=True,
    text=True
)

if result.returncode == 0:
    print("Command executed successfully.")
else:
    print("Command failed.")
```

---

# 🧪 Practice Exercises

### Exercise 1

Display the current working directory using Python.

---

### Exercise 2

Display the current logged-in user.

---

### Exercise 3

Display the hostname of your Linux machine.

---

### Exercise 4

Capture the output of the `date` command and print it.

---

### Exercise 5

Create a directory named `backup` using Python.

---

### Exercise 6

Run `df -h` and save the output to a file named `disk_report.txt`.

---

### Exercise 7

Execute a shell script using Python.

---

# 🎯 Interview Questions

### 1. What is the `subprocess` module?

It is a Python module used to execute system commands, shell commands, and external programs.

---

### 2. Which function is commonly used to execute commands?

```python id="x4m7pt"
subprocess.run()
```

---

### 3. Why do we use `capture_output=True`?

To capture the command output so it can be accessed using `result.stdout`.

---

### 4. What is the purpose of `text=True`?

It returns the command output as a Python string instead of bytes.

---

### 5. How can you check whether a command executed successfully?

By checking `result.returncode`.

---

### 6. Why is `subprocess` preferred over `os.system()`?

Because it is more flexible, supports output capture, provides better error handling, and is the recommended modern approach.

---

### 7. Give some examples of DevOps tasks that can be automated using `subprocess`.

* Checking disk usage
* Monitoring memory usage
* Reading the hostname
* Executing shell scripts
* Running system health checks
* Listing files and directories

---

# 📌 Key Takeaways

* `subprocess` executes Linux commands from Python.
* Use `subprocess.run()` for most automation tasks.
* Pass commands as a list of arguments.
* Use `capture_output=True` to capture output.
* Use `text=True` to receive strings instead of bytes.
* Check `returncode` to determine success or failure.
* `subprocess` is widely used for Linux administration and DevOps automation.

---

# 🎉 Congratulations!

You have completed the technical chapters of **Module 3 – File Handling & Automation**.

You can now:

* ✅ Read and write files
* ✅ Process CSV data
* ✅ Read and write JSON
* ✅ Handle runtime errors
* ✅ Create professional log files
* ✅ Execute Linux commands using Python
* ✅ Build practical automation scripts for Linux and DevOps

---

## ⏭️ Next Files

The remaining files in this module are:

* 📝 `Exercises.md`
* 🚀 `Projects.md`

These will help students combine everything they've learned into practical automation projects and prepare them for real-world DevOps tasks.
