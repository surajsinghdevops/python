# 📝 Module 2 - Practice Exercises

Welcome to the practice section for **Module 2 – Functions & Modular Programming**.

These exercises are designed to strengthen your understanding of:

* Functions
* Function Arguments
* Return Values
* Variable Scope
* Lambda Functions
* Modules
* Packages
* Virtual Environments

Try solving each exercise on your own before looking at the solution.

---

# 🟢 Easy Level

## Exercise 1

Create a function named `welcome()` that prints:

```text
Welcome to Python
```

---

## Exercise 2

Create a function named `greet()` that accepts a name and prints:

```text
Hello <name>
```

Example:

```text
Hello Suraj
```

---

## Exercise 3

Create a function that accepts two numbers and prints their sum.

---

## Exercise 4

Create a function that returns your name.

Print the returned value.

---

## Exercise 5

Create a function that returns the square of a number.

Example:

```python
square(5)
```

Output:

```text
25
```

---

## Exercise 6

Create a function with a default argument.

Default country should be:

```text
India
```

---

## Exercise 7

Create a function that prints three programming languages.

---

## Exercise 8

Create a lambda function to multiply two numbers.

---

## Exercise 9

Use the `math` module to print the square root of 144.

---

## Exercise 10

Import the `random` module and generate a random number between 1 and 100.

---

# 🟡 Medium Level

## Exercise 11

Create a function that accepts three subject marks and returns the total marks.

---

## Exercise 12

Create a function that returns the average of three numbers.

---

## Exercise 13

Write a function that returns **True** if a number is even, otherwise **False**.

---

## Exercise 14

Create a function using `*args` that returns the sum of all numbers passed to it.

Example:

```python
total(10, 20, 30)
```

Output:

```text
60
```

---

## Exercise 15

Create a function using `**kwargs` that prints student details.

Example:

```python
student(name="Rahul", age=22, course="Python")
```

---

## Exercise 16

Use `map()` with a lambda function to square every number in the list.

Example:

```python
[1, 2, 3, 4]
```

Expected Output:

```python
[1, 4, 9, 16]
```

---

## Exercise 17

Use `filter()` with a lambda function to return only even numbers.

Example:

```python
[10, 15, 20, 25, 30]
```

Expected Output:

```python
[10, 20, 30]
```

---

## Exercise 18

Create your own module named `calculator.py`.

Add the following functions:

* add()
* subtract()
* multiply()

Import the module into `main.py` and use all three functions.

---

## Exercise 19

Create a package named `utilities`.

Inside it create:

* maths.py
* strings.py

Import both modules into `main.py`.

---

## Exercise 20

Create a virtual environment named `venv`.

Install the `requests` package.

Generate a `requirements.txt` file.

---

# 🔴 Challenging Level

## Exercise 21

Create a calculator using functions.

The program should support:

* Addition
* Subtraction
* Multiplication
* Division

---

## Exercise 22

Create a function that returns the largest of three numbers.

---

## Exercise 23

Create a lambda function that returns the largest of two numbers.

---

## Exercise 24

Create a function that returns a dictionary containing:

* Name
* Age
* Department

Print the returned dictionary.

---

## Exercise 25

Create a custom module named `employee.py`.

Add functions to:

* Add Employee
* Delete Employee
* Display Employees

Import the module into `main.py`.

---

## Exercise 26

Create the following package structure:

```text
company/
│
├── __init__.py
├── hr.py
├── finance.py
└── operations.py
```

Create one function inside each module and call them from `main.py`.

---

## Exercise 27

Write a function that accepts a list of numbers and returns:

* Maximum value
* Minimum value

---

## Exercise 28

Use `sorted()` with a lambda function to sort students based on marks.

Example:

```python
students = [
    ("Rahul", 70),
    ("Suraj", 85),
    ("Anjali", 95)
]
```

Sort in ascending order.

---

## Exercise 29

Create a DevOps package structure like this:

```text
automation/
│
├── aws/
│   ├── ec2.py
│   ├── s3.py
│   └── iam.py
│
├── linux/
│   ├── users.py
│   ├── services.py
│   └── disk.py
│
├── docker/
│   ├── images.py
│   └── containers.py
│
└── main.py
```

Create one function in every module and call them from `main.py`.

---

## Exercise 30 ⭐ Final Challenge

Build a **Student Management System** using everything you've learned in Module 2.

Requirements:

* Use functions
* Pass function arguments
* Return values
* Use lambda functions where appropriate
* Create separate modules
* Organize them into packages
* Create and use a virtual environment
* Generate a `requirements.txt` file (even if it's empty)

Bonus Features:

* Add a menu system
* Store student details in a list
* Search for a student
* Delete a student
* Display all students

---

# 🎯 Module 2 Revision Checklist

Before moving to Module 3, make sure you can confidently:

* ✅ Create functions
* ✅ Pass arguments to functions
* ✅ Use default arguments
* ✅ Use `*args` and `**kwargs`
* ✅ Return values from functions
* ✅ Explain the difference between `print()` and `return`
* ✅ Understand local and global variables
* ✅ Write lambda functions
* ✅ Use `map()`, `filter()`, and `sorted()`
* ✅ Import built-in modules
* ✅ Create custom modules
* ✅ Organize code into packages
* ✅ Create and activate virtual environments
* ✅ Install packages using `pip`
* ✅ Create a `requirements.txt` file

---

# 🏆 Congratulations!

If you can complete these exercises without copying solutions, you've built a solid foundation in Python functions and modular programming.

You're now ready to move on to **Module 3**, where you'll work with files, CSV data, JSON, exception handling, logging, and Linux automation using Python.
