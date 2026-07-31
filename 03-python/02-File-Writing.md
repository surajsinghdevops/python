# 📘 02 - File Writing

## 📖 What is File Writing?

**File writing** is the process of creating a new file or adding data to an existing file.

Instead of displaying information only on the screen, Python allows you to save data permanently in a file.

This is useful for:

* Saving reports
* Creating log files
* Storing notes
* Exporting data
* Generating configuration files

---

# 🎯 Why Do We Need File Writing?

Many real-world applications save information to files.

Examples:

* Application logs
* Student reports
* Server configuration files
* Backup files
* Automation reports
* System monitoring results

Python makes it easy to create and update these files.

---

# 🧠 File Modes

Python supports different file modes.

| Mode   | Description                                                          |
| ------ | -------------------------------------------------------------------- |
| `"w"`  | Write (Creates a new file or overwrites an existing file)            |
| `"a"`  | Append (Adds data to the end of a file)                              |
| `"x"`  | Create (Creates a new file and raises an error if it already exists) |
| `"r+"` | Read and Write                                                       |

---

# ✍️ Writing to a File

Use the `write()` method.

```python id="fj8a2m"
with open("notes.txt", "w") as file:
    file.write("Welcome to Python")
```

A new file named `notes.txt` is created if it doesn't already exist.

---

# 📄 Writing Multiple Lines

```python id="7tgqkz"
with open("notes.txt", "w") as file:
    file.write("Python\n")
    file.write("DevOps\n")
    file.write("Cloud Computing\n")
```

### File Content

```text id="b6cq84"
Python
DevOps
Cloud Computing
```

The `\n` character creates a new line.

---

# ⚠️ Understanding Write Mode (`"w"`)

If the file already contains data:

```text id="jlwmq7"
Hello World
```

Running:

```python id="t7fdjg"
with open("notes.txt", "w") as file:
    file.write("Python")
```

The previous content is removed.

New File Content:

```text id="i0ivmq"
Python
```

The `"w"` mode **overwrites** the file.

---

# ➕ Appending to a File

Use `"a"` mode to add data without deleting existing content.

```python id="8vwq0g"
with open("notes.txt", "a") as file:
    file.write("\nAutomation")
```

### Updated File

```text id="9p7i65"
Python
Automation
```

The existing content remains unchanged.

---

# 🆕 Creating a New File

Use `"x"` mode.

```python id="d58mhv"
with open("report.txt", "x") as file:
    file.write("Monthly Report")
```

If `report.txt` already exists, Python raises a `FileExistsError`.

---

# 📄 Writing a List to a File

Use the `writelines()` method.

```python id="n2t1cx"
languages = [
    "Python\n",
    "Linux\n",
    "Docker\n"
]

with open("skills.txt", "w") as file:
    file.writelines(languages)
```

### File Content

```text id="fuk18l"
Python
Linux
Docker
```

---

# 🔄 Reading and Writing

Using `"r+"` mode:

```python id="vg3jry"
with open("notes.txt", "r+") as file:
    print(file.read())
```

This mode allows both reading and writing.

---

# ☁️ DevOps Example 1 - Create a Server Report

```python id="4i3hpd"
with open("server_report.txt", "w") as file:
    file.write("Server Report\n")
    file.write("==============\n")
    file.write("Hostname : web01\n")
    file.write("Status   : Running\n")
```

Generated File:

```text id="9tz5mh"
Server Report
==============
Hostname : web01
Status   : Running
```

---

# ☁️ DevOps Example 2 - Store Server Names

```python id="n9shf2"
servers = [
    "web01\n",
    "web02\n",
    "db01\n",
    "app01\n"
]

with open("servers.txt", "w") as file:
    file.writelines(servers)
```

---

# ☁️ DevOps Example 3 - Append Log Entries

```python id="uqnobk"
with open("application.log", "a") as file:
    file.write("INFO Application Started\n")
```

Every time the script runs, a new log entry is added.

---

# ☁️ DevOps Example 4 - Save CPU Usage

```python id="95mukv"
cpu_usage = 82

with open("cpu_report.txt", "w") as file:
    file.write(f"CPU Usage: {cpu_usage}%")
```

### File Content

```text id="1kjlwm"
CPU Usage: 82%
```

---

# 🆚 write() vs writelines()

| Method         | Description                         |
| -------------- | ----------------------------------- |
| `write()`      | Writes a single string              |
| `writelines()` | Writes multiple strings from a list |

Example:

```python id="tlljlwm"
file.write("Python")
```

Example:

```python id="kpd20b"
file.writelines([
    "Python\n",
    "Linux\n"
])
```

---

# ⚠️ Common Beginner Mistakes

## Forgetting Newline Characters

Incorrect:

```python id="sx5y7v"
with open("notes.txt", "w") as file:
    file.write("Python")
    file.write("Linux")
```

Output:

```text id="vh5r44"
PythonLinux
```

Correct:

```python id="h52bkn"
with open("notes.txt", "w") as file:
    file.write("Python\n")
    file.write("Linux\n")
```

---

## Accidentally Overwriting a File

Using `"w"` removes existing data.

If you want to keep existing content, use `"a"` mode instead.

---

## Forgetting to Use `with`

Incorrect:

```python id="s7ym5x"
file = open("notes.txt", "w")
file.write("Hello")
```

Better:

```python id="vtv0zx"
with open("notes.txt", "w") as file:
    file.write("Hello")
```

The file is automatically closed.

---

## Using `"x"` on an Existing File

If the file already exists:

```python id="iwj1we"
open("notes.txt", "x")
```

Python raises:

```text id="dxbvzb"
FileExistsError
```

Use `"w"` or `"a"` if the file may already exist.

---

# 🧪 Practice Exercises

### Exercise 1

Create a file named `student.txt`.

Write your name into it.

---

### Exercise 2

Write your favorite programming languages into a file, each on a new line.

---

### Exercise 3

Append a new programming language to the file without deleting the existing content.

---

### Exercise 4

Create a file named `report.txt` using `"x"` mode.

---

### Exercise 5

Write a list of five Linux commands into a file using `writelines()`.

---

### Exercise 6

Create a file named `server_report.txt` and write:

* Hostname
* IP Address
* Status

---

### Exercise 7

Append three log entries to a file named `application.log`.

---

# 🎯 Interview Questions

### 1. What is file writing?

File writing is the process of creating a file or saving data into an existing file.

---

### 2. What is the difference between `"w"` and `"a"` mode?

* `"w"` overwrites the file.
* `"a"` appends data without deleting existing content.

---

### 3. What does `"x"` mode do?

It creates a new file and raises a `FileExistsError` if the file already exists.

---

### 4. What is the purpose of `write()`?

`write()` writes a single string to a file.

---

### 5. What is the purpose of `writelines()`?

`writelines()` writes multiple strings from a list to a file.

---

### 6. Why is the `with` statement recommended?

It automatically closes the file after use and makes the code safer and cleaner.

---

### 7. Which file mode allows both reading and writing?

`"r+"`

---

# 📌 Key Takeaways

* Use `"w"` to create or overwrite a file.
* Use `"a"` to append data.
* Use `"x"` to create a new file only if it doesn't exist.
* Use `"r+"` for reading and writing.
* `write()` writes one string.
* `writelines()` writes multiple strings.
* Always use the `with` statement when working with files.
* File writing is widely used in logging, report generation, backups, and DevOps automation.

---

## ⏭️ Next Chapter

In the next lesson, you'll learn **Working with CSV Files**, where you'll read and write spreadsheet-style data, generate reports, and process structured datasets commonly used in business applications and DevOps automation.
