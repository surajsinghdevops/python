# 🚀 Module 3 - Mini Projects

## 📖 Overview

Congratulations! 🎉

You have completed **Module 3 – File Handling & Automation**.

Now it's time to apply everything you've learned by building real-world automation projects.

These projects combine:

* File Reading & Writing
* CSV Files
* JSON
* Exception Handling
* Logging
* Linux Automation using `subprocess`

Each project is inspired by tasks commonly performed by DevOps Engineers, Linux Administrators, and Cloud Engineers.

---

# 🟢 Project 1 - Notes Manager

## 🎯 Objective

Build a command-line application to manage notes.

### Features

* Add a note
* View all notes
* Search for a note
* Delete a note
* Exit

### Concepts Used

* File Reading
* File Writing
* Loops
* Functions
* Exception Handling

---

# 🟢 Project 2 - Student Record Manager

## 🎯 Objective

Store student information inside a CSV file.

### Features

* Add student
* View all students
* Search by name
* Count total students
* Delete a student

### Concepts Used

* CSV
* Functions
* Loops
* File Handling

---

# 🟢 Project 3 - Expense Tracker

## 🎯 Objective

Track daily expenses using CSV files.

### Features

* Add expense
* View expenses
* Calculate total spending
* Search by category
* Export report

### Concepts Used

* CSV
* File Writing
* Loops
* Functions

---

# 🟢 Project 4 - JSON Configuration Manager

## 🎯 Objective

Manage application configuration stored in a JSON file.

### Features

* Display configuration
* Update values
* Save changes
* Restore default settings

### Concepts Used

* JSON
* Dictionaries
* Exception Handling

---

# 🟢 Project 5 - Log File Analyzer

## 🎯 Objective

Analyze an application log file.

### Features

* Count INFO messages
* Count WARNING messages
* Count ERROR messages
* Display all ERROR entries
* Generate a summary report

### Concepts Used

* File Reading
* Loops
* String Methods
* Logging

---

# 🟢 Project 6 - Linux Command Runner

## 🎯 Objective

Execute Linux commands from Python.

### Features

* Show current directory
* Display hostname
* Show logged-in user
* Display disk usage
* Display memory usage

### Concepts Used

* `subprocess`
* Functions
* Menus
* Exception Handling

---

# 🟢 Project 7 - System Health Report Generator

## 🎯 Objective

Generate a Linux system report.

### Report Includes

* Hostname
* Current User
* Date
* Uptime
* Disk Usage
* Memory Usage

### Output

Save the report to:

```text id="u3a8wn"
system_report.txt
```

### Concepts Used

* `subprocess`
* File Writing
* Functions

---

# 🟢 Project 8 - Server Inventory Manager

## 🎯 Objective

Store server details in a JSON file.

### Features

* Add server
* View servers
* Search server
* Update server status
* Delete server

### JSON Example

```json id="r8t5ms"
[
    {
        "hostname": "web01",
        "ip": "192.168.1.10",
        "status": "Running"
    }
]
```

### Concepts Used

* JSON
* Lists
* Dictionaries

---

# 🟢 Project 9 - Server Log Generator

## 🎯 Objective

Generate log entries automatically.

### Log Format

```text id="j4c9qe"
INFO Server Started
WARNING Disk Usage High
ERROR Connection Failed
```

### Features

* Create log entries
* Save logs
* Display recent logs

### Concepts Used

* Logging
* File Handling

---

# 🟢 Project 10 - Backup Automation Tool

## 🎯 Objective

Run a shell script from Python.

### Features

* Execute backup script
* Save output
* Log execution time
* Handle failures

### Concepts Used

* `subprocess`
* Logging
* Exception Handling

---

# 🟢 Project 11 - Disk Usage Monitor

## 🎯 Objective

Monitor disk usage.

### Features

* Run `df -h`
* Save output to a report
* Log execution time
* Display completion message

### Concepts Used

* `subprocess`
* File Writing
* Logging

---

# 🟢 Project 12 - Memory Usage Monitor

## 🎯 Objective

Display current memory usage.

### Features

* Execute `free -h`
* Save report
* Record timestamp
* Handle errors

### Concepts Used

* `subprocess`
* Logging
* Exception Handling

---

# ⭐ Capstone Project - Linux Automation Dashboard

## 🎯 Objective

Build a menu-driven Linux automation tool.

### Menu

```text id="r2k7mp"
1. Hostname
2. Current User
3. Date
4. Disk Usage
5. Memory Usage
6. Running Processes
7. Save Report
8. Exit
```

### Features

* Execute Linux commands
* Display results
* Save reports
* Log every operation
* Handle invalid input
* Handle command failures

### Concepts Used

* Functions
* File Handling
* Logging
* Exception Handling
* `subprocess`

This project combines everything learned in Module 3.

---

# 🏆 Advanced Challenge (Optional)

Create a **Linux System Information Tool**.

Collect:

* Hostname
* IP Address
* Current User
* Kernel Version
* CPU Information
* Memory Usage
* Disk Usage
* Running Processes

Save the information to:

* Text file
* JSON file
* CSV file

Log every execution.

---

# 📂 Suggested Folder Structure

```text id="c5w8lv"
module3-projects/
│
├── notes_manager.py
├── student_manager.py
├── expense_tracker.py
├── config_manager.py
├── log_analyzer.py
├── linux_runner.py
├── health_report.py
├── inventory_manager.py
├── backup_tool.py
├── disk_monitor.py
├── memory_monitor.py
├── automation_dashboard.py
│
├── data/
│   ├── students.csv
│   ├── expenses.csv
│   ├── servers.json
│   ├── config.json
│   └── notes.txt
│
├── logs/
│   ├── application.log
│   ├── backup.log
│   └── monitor.log
│
└── reports/
    ├── system_report.txt
    ├── disk_report.txt
    └── memory_report.txt
```

---

# 🎯 Skills You'll Gain

After completing these projects, you'll be able to:

* ✅ Read and write files
* ✅ Process CSV data
* ✅ Read and update JSON files
* ✅ Handle runtime errors professionally
* ✅ Create structured log files
* ✅ Execute Linux commands from Python
* ✅ Build automation scripts for system administration
* ✅ Generate reports automatically

These are practical skills used by DevOps Engineers, Linux Administrators, Cloud Engineers, and Site Reliability Engineers (SREs).

---

# 🚀 What's Next?

Congratulations! 🎉

You have successfully completed **Module 3 – File Handling & Automation**.

In **Module 4**, you'll move into **Networking & APIs**, where you'll learn how Python communicates with web services and remote systems.


