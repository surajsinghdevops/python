# 💻 Module 1 - Practice Exercises

## 🎯 Learning Objectives

After completing these exercises, you should be able to:

- Apply Python fundamentals to solve problems.
- Practice using variables, operators, loops, and conditions.
- Work with strings, lists, tuples, dictionaries, and sets.
- Improve logical thinking and problem-solving skills.
- Prepare for mini projects in the next module.

---

# 📝 Exercise 1 - Simple Calculator

## Problem Statement

Write a Python program that:

- Accepts two numbers from the user.
- Accepts an arithmetic operator (`+`, `-`, `*`, `/`).
- Performs the selected operation.
- Displays the result.

### Sample Output

```text
Enter First Number : 20
Enter Second Number : 10
Enter Operator (+,-,*,/) : *

Result : 200
```

---

# 📝 Exercise 2 - Even or Odd

## Problem Statement

Write a Python program that:

- Accepts a number.
- Determines whether the number is even or odd.
- Displays the result.

### Sample Output

```text
Enter Number : 25

25 is Odd
```

---

# 📝 Exercise 3 - Largest Number

## Problem Statement

Accept three numbers from the user.

Display the largest number.

### Sample Output

```text
Enter Number 1 : 25
Enter Number 2 : 50
Enter Number 3 : 10

Largest Number : 50
```

---

# 📝 Exercise 4 - Multiplication Table

## Problem Statement

Accept a number from the user.

Print its multiplication table from **1 to 10**.

### Sample Output

```text
5 x 1 = 5
5 x 2 = 10
...
5 x 10 = 50
```

---

# 📝 Exercise 5 - Count Vowels

## Problem Statement

Accept a string from the user.

Count the total number of vowels.

### Sample Output

```text
Enter Name : Suraj

Total Vowels : 2
```

---

# 📝 Exercise 6 - Reverse a String

## Problem Statement

Accept a string from the user.

Display the string in reverse order.

### Sample Output

```text
Enter Text : Python

Reversed : nohtyP
```

---

# 📝 Exercise 7 - Server Inventory

## Problem Statement

Create a list containing five Linux server names.

Print each server using a loop.

### Expected Output

```text
web01
web02
web03
db01
db02
```

---

# 📝 Exercise 8 - Search Server

## Problem Statement

Create a list of server names.

Ask the user to enter a server name.

Display whether the server exists.

### Sample Output

```text
Enter Server : web02

Server Found
```

---

# 📝 Exercise 9 - AWS Regions

## Problem Statement

Create a tuple containing AWS regions.

Print:

- First region
- Last region
- Total regions

---

# 📝 Exercise 10 - Server Dictionary

## Problem Statement

Create a dictionary containing:

- Name
- Region
- Instance Type
- Status

Print all keys and values.

### Expected Output

```text
Name : web01
Region : ap-south-1
Instance Type : t2.micro
Status : Running
```

---

# 📝 Exercise 11 - Unique Ports

## Problem Statement

Create a set containing the following ports:

```text
22
80
443
80
22
8080
```

Print the set.

Observe that duplicate values are removed automatically.

---

# 📝 Exercise 12 - Password Strength Checker

## Problem Statement

Accept a password from the user.

Display:

- Strong Password
- Weak Password

Rules:

- Minimum 8 characters.

Bonus:

Also check whether it contains:

- Uppercase letters
- Lowercase letters
- Numbers

---

# 📝 Exercise 13 - Number Guessing Game

## Problem Statement

Store a secret number.

Ask the user to guess the number.

Display:

- Correct Guess
- Too High
- Too Low

Continue until the correct number is entered.

---

# 📝 Exercise 14 - Student Grade Calculator

## Problem Statement

Accept marks for five subjects.

Calculate:

- Total
- Average
- Grade

Example

```text
Average >= 90

Grade A
```

---

# 📝 Exercise 15 - Linux Command Menu

## Problem Statement

Display the following menu.

```text
1. Show Date

2. Show Current Directory

3. Show Logged In User

4. Exit
```

Accept the user's choice.

For now, simply print a message for each option.

Example

```text
Showing Current Directory...
```

> **Note:** In a later module, you will execute the actual Linux commands using Python's `subprocess` module.

---

# 📝 Exercise 16 - Log File Summary

## Problem Statement

Create a list containing log entries.

Example

```python
logs = [
    "INFO",
    "ERROR",
    "INFO",
    "WARNING",
    "ERROR"
]
```

Count:

- INFO
- ERROR
- WARNING

Display the results.

---

# 📝 Exercise 17 - Server Status Report

## Problem Statement

Create a dictionary containing multiple servers and their status.

Example

```python
servers = {
    "web01": "Running",
    "web02": "Stopped",
    "db01": "Running"
}
```

Print:

```text
web01 -> Running
web02 -> Stopped
db01 -> Running
```

---

# 📝 Exercise 18 - Package Comparison

## Problem Statement

Create two sets representing installed packages.

Find:

- Common packages
- Packages only on Server 1
- Packages only on Server 2

---

# 📝 Exercise 19 - Mini Server Inventory

## Problem Statement

Create a program that stores:

- Server Name
- Region
- Status
- Operating System

Use a dictionary to store the information.

Display the details in a formatted report.

---

# 📝 Exercise 20 - Mini DevOps Dashboard

## Problem Statement

Create a simple dashboard using Python.

Display:

```text
========== SERVER DASHBOARD ==========

Server Name : web01
Status      : Running
CPU Usage   : 35%
Memory      : 62%
Region      : ap-south-1

======================================
```

You only need to print the values. Dynamic monitoring will be covered in later modules.

---

# 🏆 Challenge Exercises

## Challenge 1

Create a login system.

Requirements:

- Username: `admin`
- Password: `python123`
- Allow three login attempts.
- Display **Access Granted** or **Access Denied**.

---

## Challenge 2

Create a menu-driven application.

Display:

```text
1. Add Server
2. Remove Server
3. View Servers
4. Exit
```

Store server names in a list.

Implement the menu using a `while` loop.

---

## Challenge 3

Create a Server Health Report.

Store multiple servers in a dictionary.

Example:

```python
servers = {
    "web01": "Running",
    "web02": "Stopped",
    "db01": "Running"
}
```

Display:

```text
Running Servers

web01
db01

Stopped Servers

web02
```

---

# 🎯 Module 1 Completion Checklist

By now, you should be able to:

- ✅ Create variables.
- ✅ Work with different data types.
- ✅ Perform arithmetic operations.
- ✅ Accept user input.
- ✅ Use conditions.
- ✅ Write `for` and `while` loops.
- ✅ Manipulate strings.
- ✅ Use lists, tuples, dictionaries, and sets.
- ✅ Solve beginner Python problems.
- ✅ Build small console-based applications.

---

# 📚 What's Next?

Congratulations! 🎉

You have completed **Module 1 – Python Fundamentals**.

In the next module, you will learn:

- Functions
- Arguments
- Return Values
- Scope
- Modules
- Code Reusability

These concepts will help you write cleaner, reusable, and more maintainable Python programs before moving on to file handling, JSON processing, Linux automation, APIs, and AWS automation.

---

## ⏭️ Next Chapter

➡️ **Module 2 – Functions**
