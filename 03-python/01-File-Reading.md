# 📘 01 - File Reading

## 📖 What is File Reading?

**File reading** is the process of opening a file and reading the data stored inside it.

Instead of typing data directly into your Python program, you can store it in a file and read it whenever needed.

Python provides built-in functions to work with files easily.

---

# 🎯 Why Do We Need File Reading?

Many real-world applications store information in files.

Examples:

* Application logs
* Server configuration files
* CSV reports
* JSON configuration files
* Text documents
* Backup files

Instead of hardcoding this information, Python can read it directly from a file.

---

# 🧠 File Modes

Before reading a file, you must open it.

The most common mode for reading is:

| Mode  | Description |
| ----- | ----------- |
| `"r"` | Read a file |

Example:

```python
file = open("notes.txt", "r")
```

If the file does not exist, Python raises a `FileNotFoundError`.

---

# 📂 Sample File

Create a file named **notes.txt**

```text
Welcome to Python
File Handling
Learning is Fun
```

---

# 📥 Reading an Entire File

Use the `read()` method.

```python
file = open("notes.txt", "r")

content = file.read()

print(content)

file.close()
```

### Output

```text
Welcome to Python
File Handling
Learning is Fun
```

The `read()` method returns the entire contents of the file as a string.

---

# 📥 Reading One Line

Use the `readline()` method.

```python
file = open("notes.txt", "r")

print(file.readline())

file.close()
```

### Output

```text
Welcome to Python
```

Only the first line is read.

---

# 📥 Reading Multiple Lines

Use the `readlines()` method.

```python
file = open("notes.txt", "r")

lines = file.readlines()

print(lines)

file.close()
```

### Output

```python
['Welcome to Python\n', 'File Handling\n', 'Learning is Fun\n']
```

Each line is stored as an element in a list.

---

# 🔄 Reading a File Using a Loop

A better approach is to loop through the file.

```python
file = open("notes.txt", "r")

for line in file:
    print(line.strip())

file.close()
```

### Output

```text
Welcome to Python
File Handling
Learning is Fun
```

`strip()` removes the newline character.

---

# ✅ Using the `with` Statement

The recommended way to work with files is by using `with`.

```python
with open("notes.txt", "r") as file:
    content = file.read()

print(content)
```

Python automatically closes the file after the block finishes.

This is safer and cleaner than calling `close()` manually.

---

# 📄 Reading Character by Character

```python
with open("notes.txt", "r") as file:
    print(file.read(10))
```

### Output

```text
Welcome to
```

The number inside `read()` specifies how many characters to read.

---

# 📄 Reading Line by Line

```python
with open("notes.txt", "r") as file:
    for line in file:
        print(line.strip())
```

This approach is memory-efficient for large files.

---

# ☁️ DevOps Example 1 - Read a Configuration File

Create `config.txt`

```text
REGION=ap-south-1
INSTANCE=t3.micro
ENVIRONMENT=Production
```

Python Program:

```python
with open("config.txt", "r") as file:
    print(file.read())
```

Automation scripts often read configuration values from files instead of hardcoding them.

---

# ☁️ DevOps Example 2 - Read a Server List

Create `servers.txt`

```text
web01
web02
db01
app01
```

Python Program

```python
with open("servers.txt", "r") as file:
    for server in file:
        print(server.strip())
```

---

# ☁️ DevOps Example 3 - Count Lines in a File

```python
with open("notes.txt", "r") as file:
    lines = file.readlines()

print("Total Lines:", len(lines))
```

### Output

```text
Total Lines: 3
```

Useful when analyzing log files.

---

# ☁️ DevOps Example 4 - Read a Log File

Create `server.log`

```text
INFO Server Started
INFO User Login
ERROR Database Connection Failed
WARNING Disk Usage High
```

Python Program

```python
with open("server.log", "r") as file:
    for line in file:
        print(line.strip())
```

This is the first step in building a log file analyzer.

---

# 🆚 read() vs readline() vs readlines()

| Method        | Description           | Return Type |
| ------------- | --------------------- | ----------- |
| `read()`      | Reads the entire file | String      |
| `readline()`  | Reads one line        | String      |
| `readlines()` | Reads all lines       | List        |

---

# ⚠️ Common Beginner Mistakes

## Forgetting to Close the File

Incorrect

```python
file = open("notes.txt", "r")

print(file.read())
```

The file remains open.

Better:

```python
with open("notes.txt", "r") as file:
    print(file.read())
```

---

## Wrong File Name

```python
open("note.txt", "r")
```

If the file does not exist, Python raises:

```text
FileNotFoundError
```

Always verify the file name and path.

---

## Opening a File in the Wrong Mode

Incorrect

```python
open("notes.txt", "w")
```

`"w"` opens the file for writing and can erase its contents.

Use:

```python
open("notes.txt", "r")
```

when you only want to read.

---

## Forgetting `strip()`

Without `strip()`, extra blank lines may appear when printing line by line.

Correct:

```python
print(line.strip())
```

---

# 🧪 Practice Exercises

### Exercise 1

Create a file named `student.txt` containing your name and course.

Read the entire file.

---

### Exercise 2

Read only the first line of `student.txt`.

---

### Exercise 3

Read all lines from `student.txt` using `readlines()`.

---

### Exercise 4

Read a file line by line using a `for` loop.

---

### Exercise 5

Count the total number of lines in a file.

---

### Exercise 6

Create a file named `servers.txt` with five server names.

Read and display each server name.

---

### Exercise 7

Create a file named `log.txt`.

Read the file and count the total number of lines.

---

# 🎯 Interview Questions

### 1. What is file reading?

File reading is the process of opening a file and reading its contents into a Python program.

---

### 2. Which mode is used to read a file?

The `"r"` mode.

---

### 3. What is the difference between `read()` and `readline()`?

* `read()` reads the entire file.
* `readline()` reads only one line.

---

### 4. What does `readlines()` return?

A list containing all lines from the file.

---

### 5. Why is the `with` statement recommended?

It automatically closes the file after use, making the code safer and cleaner.

---

### 6. What happens if the file does not exist?

Python raises a `FileNotFoundError`.

---

### 7. Why is `strip()` commonly used while reading files?

It removes newline characters (`\n`) and extra whitespace from each line.

---

# 📌 Key Takeaways

* Use `open()` to open a file.
* Use `"r"` mode to read a file.
* `read()` reads the entire file.
* `readline()` reads one line.
* `readlines()` returns a list of lines.
* Use a `for` loop to process files efficiently.
* Prefer the `with` statement because it automatically closes files.
* File reading is essential for log analysis, configuration management, reporting, and DevOps automation.

---

## ⏭️ Next Chapter

In the next lesson, you'll learn **File Writing**, where you'll create new files, write data, append information, and build practical programs such as notes managers, report generators, and log writers.
