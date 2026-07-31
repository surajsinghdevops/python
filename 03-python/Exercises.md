# 📝 Module 3 - Exercises

## 🎯 Objective

These exercises will help you practice everything covered in **Module 3**.

Topics Covered:

* File Reading
* File Writing
* CSV Files
* Exception Handling
* JSON
* Logging
* Linux Automation (`subprocess`)

Try to solve each exercise **without looking at the solution first**.

---

# 📘 Section 1 - File Reading

### Exercise 1

Create a file named `student.txt`.

Store:

* Your Name
* Course
* City

Read the entire file and display its contents.

---

### Exercise 2

Read only the first line from `student.txt`.

---

### Exercise 3

Read the file line by line using a `for` loop.

---

### Exercise 4

Count the total number of lines in `student.txt`.

---

### Exercise 5

Count the total number of words in `student.txt`.

---

# 📘 Section 2 - File Writing

### Exercise 6

Create a file named `notes.txt`.

Write five Linux commands into the file.

---

### Exercise 7

Append two more Linux commands without deleting the existing content.

---

### Exercise 8

Create a file named `report.txt`.

Write a simple server report:

```text
Hostname : web01
Status   : Running
CPU      : 45%
```

---

### Exercise 9

Store your favorite programming languages in a file using `writelines()`.

---

# 📘 Section 3 - CSV Files

### Exercise 10

Create `students.csv`.

Columns:

* Name
* Age
* Course

Add at least five student records.

---

### Exercise 11

Read and display every student.

---

### Exercise 12

Display only the names using `DictReader`.

---

### Exercise 13

Count the total number of students.

---

### Exercise 14

Append one more student record.

---

# 📘 Section 4 - Exception Handling

### Exercise 15

Ask the user for two numbers.

Handle:

* Invalid input
* Division by zero

---

### Exercise 16

Open a file safely.

Display an error if it does not exist.

---

### Exercise 17

Use:

* `try`
* `except`
* `else`
* `finally`

in one program.

---

# 📘 Section 5 - JSON

### Exercise 18

Create a dictionary containing:

* Name
* Course
* Experience

Save it to `student.json`.

---

### Exercise 19

Read `student.json`.

Display only the course.

---

### Exercise 20

Create `servers.json`.

Store information for three servers.

---

### Exercise 21

Display only the servers whose status is `"Running"`.

---

### Exercise 22

Update one value inside the JSON file and save it.

---

# 📘 Section 6 - Logging

### Exercise 23

Create a log file named `application.log`.

Log:

* Application Started
* User Logged In
* Application Closed

---

### Exercise 24

Log one message for every logging level.

---

### Exercise 25

Handle an exception and write the error to a log file.

---

### Exercise 26

Customize the log format to include:

* Date
* Time
* Log Level
* Message

---

# 📘 Section 7 - Linux Automation

### Exercise 27

Execute:

```bash
pwd
```

using Python.

---

### Exercise 28

Display:

```bash
whoami
```

---

### Exercise 29

Display:

```bash
hostname
```

---

### Exercise 30

Run:

```bash
df -h
```

Save the output to `disk_report.txt`.

---

### Exercise 31

Run:

```bash
free -h
```

Display the output.

---

### Exercise 32

Execute a shell script from Python.

---

# ⭐ Challenge Exercises

### Challenge 1

Create a program that:

* Reads a text file
* Counts words
* Saves the result to another file

---

### Challenge 2

Create a CSV report from user input.

---

### Challenge 3

Read a JSON configuration file.

Display all key-value pairs.

---

### Challenge 4

Execute:

```bash
hostname
```

Save the output to a log file.

---

### Challenge 5

Read a list of server names from a file.

Display each server.

---

### Challenge 6

Combine:

* JSON
* Logging
* Exception Handling

into one program.

---

### Challenge 7

Generate a complete Linux health report containing:

* Hostname
* Date
* Disk Usage
* Memory Usage

Save it to a file.

---

# 🎯 Interview Practice

Answer the following questions without using Google.

### File Handling

1. What is the difference between `"r"`, `"w"`, `"a"`, and `"x"`?
2. What is the purpose of the `with` statement?
3. What is the difference between `read()` and `readlines()`?

---

### CSV

4. What is a CSV file?
5. What is the difference between `reader()` and `DictReader()`?

---

### JSON

6. What is JSON?
7. What is the difference between `load()` and `loads()`?
8. What is the difference between `dump()` and `dumps()`?

---

### Exception Handling

9. Why do we use `try` and `except`?
10. What is the purpose of the `finally` block?

---

### Logging

11. Why is logging preferred over `print()`?
12. Name the five logging levels.

---

### Subprocess

13. What is the purpose of the `subprocess` module?
14. Why do we use `capture_output=True`?
15. What does `text=True` do?

---

# 🏆 Bonus Challenge

Build a script that:

* Reads a JSON configuration file.
* Executes Linux commands using `subprocess`.
* Saves the output to a log file.
* Handles exceptions gracefully.
* Generates a final report.

This challenge combines almost everything learned in Module 3.

---

# 📌 Module 3 Checklist

Before moving to the next module, make sure you can:

* ✅ Read text files
* ✅ Write and append to files
* ✅ Read and write CSV files
* ✅ Read and write JSON files
* ✅ Handle exceptions gracefully
* ✅ Create log files
* ✅ Execute Linux commands using `subprocess`
* ✅ Save command output to files
* ✅ Build simple automation scripts

---

# 🚀 Next Step

Congratulations! 🎉

You have completed the exercises for **Module 3 – File Handling & Automation**.

Now move on to **Projects.md**, where you'll build real-world automation projects using everything you've learned in this module.
