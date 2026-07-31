# 📘 03 - Working with CSV Files

## 📖 What is a CSV File?

A **CSV (Comma-Separated Values)** file is a text file used to store tabular data.

Each line represents a row, and values are separated by commas.

CSV files are commonly used for:

* Student records
* Employee details
* Sales reports
* Server inventories
* Cloud resource exports
* Monitoring reports

Python provides a built-in **`csv`** module to work with CSV files.

---

# 🎯 Why Do We Need CSV Files?

Instead of storing data like this:

```text id="t9bq3d"
Rahul,22,Python
Suraj,25,DevOps
Anjali,24,AWS
```

We can easily organize, read, and process the data using Python.

CSV files are lightweight, easy to edit, and supported by applications like Microsoft Excel, Google Sheets, and LibreOffice Calc.

---

# 🧠 Sample CSV File

Create a file named **students.csv**

```csv id="a8g1pm"
Name,Age,Course
Rahul,22,Python
Suraj,25,DevOps
Anjali,24,AWS
```

---

# 📥 Reading a CSV File

Import the built-in `csv` module.

```python id="v2q6lf"
import csv

with open("students.csv", "r") as file:
    reader = csv.reader(file)

    for row in reader:
        print(row)
```

### Output

```text id="r1m6ck"
['Name', 'Age', 'Course']
['Rahul', '22', 'Python']
['Suraj', '25', 'DevOps']
['Anjali', '24', 'AWS']
```

Each row is returned as a list.

---

# 📄 Skipping the Header Row

```python id="z8l2as"
import csv

with open("students.csv", "r") as file:
    reader = csv.reader(file)

    next(reader)

    for row in reader:
        print(row)
```

### Output

```text id="h7c8vw"
['Rahul', '22', 'Python']
['Suraj', '25', 'DevOps']
['Anjali', '24', 'AWS']
```

The `next()` function skips the first row.

---

# 📖 Reading CSV Using `DictReader`

`DictReader` reads each row as a dictionary.

```python id="p4r0bn"
import csv

with open("students.csv", "r") as file:
    reader = csv.DictReader(file)

    for row in reader:
        print(row)
```

### Output

```text id="f6u0lh"
{'Name': 'Rahul', 'Age': '22', 'Course': 'Python'}
{'Name': 'Suraj', 'Age': '25', 'Course': 'DevOps'}
{'Name': 'Anjali', 'Age': '24', 'Course': 'AWS'}
```

This makes it easier to access values by column name.

---

# 📥 Accessing Individual Columns

```python id="w9m5ge"
import csv

with open("students.csv", "r") as file:
    reader = csv.DictReader(file)

    for row in reader:
        print(row["Name"], row["Course"])
```

### Output

```text id="1k8vnu"
Rahul Python
Suraj DevOps
Anjali AWS
```

---

# ✍️ Writing to a CSV File

```python id="d2j6xq"
import csv

with open("employees.csv", "w", newline="") as file:
    writer = csv.writer(file)

    writer.writerow(["Name", "Department", "Salary"])
    writer.writerow(["Rahul", "HR", 50000])
    writer.writerow(["Suraj", "DevOps", 80000])
```

### File Content

```csv id="m8w1pe"
Name,Department,Salary
Rahul,HR,50000
Suraj,DevOps,80000
```

The `newline=""` argument prevents extra blank lines on Windows.

---

# ➕ Writing Multiple Rows

```python id="g5t4fy"
import csv

rows = [
    ["Name", "Age"],
    ["Rahul", 22],
    ["Suraj", 25],
    ["Anjali", 24]
]

with open("people.csv", "w", newline="") as file:
    writer = csv.writer(file)
    writer.writerows(rows)
```

---

# ➕ Appending to a CSV File

```python id="b6r8xs"
import csv

with open("employees.csv", "a", newline="") as file:
    writer = csv.writer(file)

    writer.writerow(["Anjali", "AWS", 75000])
```

A new row is added without removing existing data.

---

# ☁️ DevOps Example 1 - Server Inventory

Create `servers.csv`

```csv id="m3g7kp"
Hostname,IP,Status
web01,192.168.1.10,Running
db01,192.168.1.20,Running
app01,192.168.1.30,Stopped
```

Python Program

```python id="s7q0te"
import csv

with open("servers.csv", "r") as file:
    reader = csv.DictReader(file)

    for server in reader:
        print(server["Hostname"], server["Status"])
```

---

# ☁️ DevOps Example 2 - Create a Server Report

```python id="t8d9vc"
import csv

with open("report.csv", "w", newline="") as file:
    writer = csv.writer(file)

    writer.writerow(["Server", "CPU", "Memory"])
    writer.writerow(["web01", "45%", "60%"])
    writer.writerow(["db01", "70%", "82%"])
```

---

# ☁️ DevOps Example 3 - Count Records

```python id="h1w9au"
import csv

count = 0

with open("students.csv", "r") as file:
    reader = csv.reader(file)

    next(reader)

    for row in reader:
        count += 1

print("Total Students:", count)
```

### Output

```text id="k3r9tv"
Total Students: 3
```

---

# ☁️ DevOps Example 4 - Filter Running Servers

```python id="n2c7yb"
import csv

with open("servers.csv", "r") as file:
    reader = csv.DictReader(file)

    for server in reader:
        if server["Status"] == "Running":
            print(server["Hostname"])
```

### Output

```text id="e5q2hx"
web01
db01
```

---

# 🆚 `reader()` vs `DictReader()`

| `csv.reader()`              | `csv.DictReader()`                |
| --------------------------- | --------------------------------- |
| Returns each row as a list  | Returns each row as a dictionary  |
| Access values using indexes | Access values using column names  |
| Faster for simple data      | More readable for structured data |

---

# ⚠️ Common Beginner Mistakes

## Forgetting `newline=""`

Incorrect

```python id="j4m8pf"
open("students.csv", "w")
```

Correct

```python id="u7p6na"
open("students.csv", "w", newline="")
```

This prevents extra blank lines on Windows.

---

## Forgetting to Skip the Header

If you don't skip the header, it will be processed as normal data.

Use:

```python id="q6h3bk"
next(reader)
```

when appropriate.

---

## Using the Wrong Column Name

Incorrect

```python id="r5d9xl"
print(row["Student"])
```

Correct

```python id="d1n4wm"
print(row["Name"])
```

Always match the column names exactly.

---

## Not Importing the `csv` Module

Incorrect

```python id="x8t2yr"
reader = csv.reader(file)
```

Correct

```python id="p9v6jc"
import csv
```

---

# 🧪 Practice Exercises

### Exercise 1

Create a `students.csv` file containing:

* Name
* Age
* Course

Read and display all rows.

---

### Exercise 2

Skip the header row and print only student names.

---

### Exercise 3

Use `DictReader` to display each student's name and course.

---

### Exercise 4

Create an `employees.csv` file and write three employee records.

---

### Exercise 5

Append a new employee record to the CSV file.

---

### Exercise 6

Count the total number of records in a CSV file.

---

### Exercise 7

Create a `servers.csv` file and display only the servers whose status is `"Running"`.

---

# 🎯 Interview Questions

### 1. What is a CSV file?

A CSV file is a text file used to store tabular data, where values are separated by commas.

---

### 2. Which module is used to work with CSV files?

The built-in `csv` module.

---

### 3. What is the difference between `csv.reader()` and `csv.DictReader()`?

* `csv.reader()` returns each row as a list.
* `csv.DictReader()` returns each row as a dictionary using column names.

---

### 4. Why do we use `newline=""` while writing CSV files?

It prevents extra blank lines, especially on Windows.

---

### 5. How do you write a single row to a CSV file?

Using:

```python id="a4q9uf"
writer.writerow(...)
```

---

### 6. How do you write multiple rows?

Using:

```python id="g8m2ts"
writer.writerows(...)
```

---

### 7. Where are CSV files commonly used?

CSV files are widely used for:

* Reports
* Inventory data
* Employee records
* Student records
* Cloud exports
* DevOps automation

---

# 📌 Key Takeaways

* CSV files store tabular data.
* Use the built-in `csv` module.
* `csv.reader()` returns rows as lists.
* `csv.DictReader()` returns rows as dictionaries.
* Use `writerow()` to write one row.
* Use `writerows()` to write multiple rows.
* Use `newline=""` when writing CSV files.
* CSV files are widely used in reporting, data processing, and DevOps automation.

---

## ⏭️ Next Chapter

In the next lesson, you'll learn **Exception Handling**, where you'll use `try`, `except`, `else`, and `finally` to build Python programs that handle errors gracefully instead of crashing.
