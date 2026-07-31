# 🚀 Introduction to Python

## 🎯 Learning Objectives

After completing this chapter, you will be able to:

- Understand what Python is.
- Learn why Python is one of the most popular programming languages.
- Discover where Python is used in the real world.
- Understand why Python is widely used in DevOps.
- Write and execute your first Python program.

---

# 📖 What is Python?

Python is a **high-level**, **interpreted**, and **general-purpose** programming language created by **Guido van Rossum** and first released in **1991**.

Python is known for its **simple syntax**, making it one of the easiest programming languages for beginners to learn. Unlike many other programming languages, Python focuses on readability, allowing developers to write clean and maintainable code.

Today, Python is one of the most widely used programming languages across industries, from startups to large technology companies.

---

# 🤔 Why Learn Python?

Python is an excellent first programming language because it is:

- Easy to read and understand
- Beginner-friendly
- Powerful and versatile
- Open source and free to use
- Supported by a large developer community
- Cross-platform (Windows, Linux, and macOS)

Python allows developers to solve complex problems with fewer lines of code compared to many other programming languages.

---

# 🌍 Where is Python Used?

Python is used in almost every area of software development.

| Domain | Example |
|---------|---------|
| 🌐 Web Development | Django, Flask, FastAPI |
| ☁️ Cloud Computing | AWS Automation |
| ⚙️ DevOps | Infrastructure Automation |
| 📊 Data Science | Data Analysis |
| 🤖 Artificial Intelligence | Machine Learning |
| 🔐 Cyber Security | Penetration Testing |
| 📱 Automation | Daily Task Automation |
| 🧪 Testing | Selenium, PyTest |

---

# ⚙️ Why Python for DevOps?

DevOps engineers spend a significant amount of time automating repetitive tasks.

Instead of performing tasks manually, Python can automate them quickly and accurately.

For example, Python can help you:

- Create AWS resources
- Read log files
- Manage Linux servers
- Execute shell commands
- Monitor system health
- Work with REST APIs
- Automate backups
- Generate reports
- Send email notifications

Python is one of the most important programming languages for modern DevOps engineers.

---

# 💡 Manual Work vs Automation

### Manual Process

```text
Login to Server
      │
      ▼
Run Command
      │
      ▼
Repeat for 50 Servers
      │
      ▼
Time Consuming
```

### Using Python

```text
Run Python Script
      │
      ▼
Connect to All Servers
      │
      ▼
Execute Commands Automatically
      │
      ▼
Save Time and Reduce Errors
```

Automation allows engineers to spend more time solving problems instead of repeating manual tasks.

---

# 🛠 Installing Python

Download the latest version of Python from the official website:

https://www.python.org/

During installation on Windows, remember to enable:

✅ Add Python to PATH

After installation, verify it using:

```bash
python --version
```

or

```bash
python3 --version
```

Example Output:

```text
Python 3.13.7
```

---

# 🖥 Your First Python Program

Create a file named:

```text
hello.py
```

Write the following code:

```python
print("Hello, World!")
```

Run the program:

```bash
python hello.py
```

Output:

```text
Hello, World!
```

Congratulations! 🎉

You have successfully written your first Python program.

---

# 🧠 How Python Executes a Program

```text
Python Code
      │
      ▼
Python Interpreter
      │
      ▼
Machine Instructions
      │
      ▼
Output on Screen
```

Unlike compiled languages, Python executes code using an interpreter, making development faster and easier.

---

# 💻 Real-World DevOps Example

Suppose you want to check the disk usage on 100 Linux servers.

### Without Python

- Login to Server 1
- Run `df -h`
- Logout
- Repeat for every server

### With Python

```python
servers = [
    "web01",
    "web02",
    "db01"
]

for server in servers:
    print(f"Checking disk usage on {server}")
```

In later modules, you'll learn how to replace the `print()` statement with actual remote commands.

---

# 💡 Key Advantages of Python

- Easy to Learn
- Easy to Read
- Large Standard Library
- Huge Community Support
- Cross-Platform
- Open Source
- Excellent for Automation
- Widely Used in Cloud and DevOps

---

# ⚠️ Common Beginner Mistakes

- Installing Python but forgetting to add it to the system PATH.
- Saving Python files without the `.py` extension.
- Typing Python code directly into the terminal instead of saving it in a file.
- Mixing tabs and spaces for indentation.

---

# 📝 Quick Notes

> **Remember**
>
> - Python is case-sensitive.
> - `.py` is the standard extension for Python files.
> - Indentation is mandatory in Python.
> - Python code is executed line by line.

---

# 🎯 Interview Questions

1. What is Python?
2. Who created Python?
3. Why is Python popular?
4. What is an interpreted language?
5. Why is Python widely used in DevOps?
6. Name some real-world applications of Python.

---

# 💻 Practice Exercises

### Exercise 1

Install Python and verify the version.

---

### Exercise 2

Create a program that prints:

```text
Welcome to Python
```

---

### Exercise 3

Create another program that prints your:

- Name
- City
- Dream Job

---

# 🚀 Challenge Exercise

Research and list **five companies** that use Python in their products or services.

---

# 📚 Chapter Summary

In this chapter, you learned:

- What Python is
- Why Python is popular
- Where Python is used
- Why DevOps engineers use Python
- How to install Python
- How to write and run your first Python program
- Common beginner mistakes

You are now ready to learn how to store information using **Variables**.

---

## ⏭️ Next Chapter

➡️ **02-Variables.md**
