# 📘 06 - Logging

## 📖 What is Logging?

**Logging** is the process of recording events that occur while a program is running.

Instead of displaying messages only on the screen using `print()`, logging saves them to a file or displays them with different severity levels.

Logs help developers and DevOps engineers:

* Debug applications
* Monitor systems
* Track errors
* Record important events
* Troubleshoot production issues

Python provides a built-in **`logging`** module.

---

# 🎯 Why Do We Need Logging?

Imagine an application running on a production server.

Using `print()`:

```python id="lg1m9v"
print("Application Started")
```

The message appears only in the terminal.

If the terminal is closed, the message is lost.

Using logging:

```python id="b7n4fd"
import logging

logging.info("Application Started")
```

The event can be stored permanently in a log file.

---

# 🧠 Logging Levels

Python supports different logging levels.

| Level      | Purpose                                                  |
| ---------- | -------------------------------------------------------- |
| `DEBUG`    | Detailed debugging information                           |
| `INFO`     | General application events                               |
| `WARNING`  | Something unexpected happened, but the program continues |
| `ERROR`    | An operation failed                                      |
| `CRITICAL` | A serious error that may stop the application            |

---

# 📄 Basic Logging

```python id="j8k3pm"
import logging

logging.basicConfig(level=logging.INFO)

logging.info("Application Started")
```

### Output

```text id="r2v6qw"
INFO:root:Application Started
```

---

# 📄 Logging Different Levels

```python id="c9t5yx"
import logging

logging.basicConfig(level=logging.DEBUG)

logging.debug("Debug Message")
logging.info("Information Message")
logging.warning("Warning Message")
logging.error("Error Message")
logging.critical("Critical Message")
```

---

# 💾 Logging to a File

```python id="w4m8ga"
import logging

logging.basicConfig(
    filename="application.log",
    level=logging.INFO
)

logging.info("Application Started")
logging.warning("Low Disk Space")
logging.error("Database Connection Failed")
```

Generated File:

```text id="x7f3lu"
INFO:root:Application Started
WARNING:root:Low Disk Space
ERROR:root:Database Connection Failed
```

---

# 🎨 Custom Log Format

```python id="k6p2zt"
import logging

logging.basicConfig(
    filename="application.log",
    level=logging.INFO,
    format="%(asctime)s - %(levelname)s - %(message)s"
)

logging.info("Server Started")
```

Example Output:

```text id="v8r5je"
2026-07-31 10:30:25 - INFO - Server Started
```

---

# 📅 Common Formatting Options

| Placeholder     | Description   |
| --------------- | ------------- |
| `%(asctime)s`   | Date and time |
| `%(levelname)s` | Log level     |
| `%(message)s`   | Log message   |
| `%(filename)s`  | File name     |
| `%(lineno)d`    | Line number   |
| `%(funcName)s`  | Function name |

---

# 🛠️ Logging Inside Functions

```python id="d3n7mk"
import logging

logging.basicConfig(level=logging.INFO)

def backup():
    logging.info("Backup Started")
    print("Backup Completed")

backup()
```

---

# ☁️ DevOps Example 1 - Server Startup Log

```python id="z2q8hs"
import logging

logging.basicConfig(
    filename="server.log",
    level=logging.INFO,
    format="%(asctime)s - %(levelname)s - %(message)s"
)

logging.info("Web Server Started")
```

---

# ☁️ DevOps Example 2 - Login Attempts

```python id="p5v1jt"
import logging

logging.basicConfig(
    filename="login.log",
    level=logging.INFO
)

username = "admin"

logging.info(f"User {username} logged in.")
```

---

# ☁️ DevOps Example 3 - Exception Logging

```python id="f9k6wb"
import logging

logging.basicConfig(
    filename="error.log",
    level=logging.ERROR
)

try:
    result = 10 / 0
except ZeroDivisionError:
    logging.error("Division by zero occurred.")
```

---

# ☁️ DevOps Example 4 - System Monitoring

```python id="u7c4ep"
import logging
import random

logging.basicConfig(
    filename="monitor.log",
    level=logging.INFO,
    format="%(asctime)s - %(message)s"
)

cpu_usage = random.randint(1, 100)

logging.info(f"CPU Usage: {cpu_usage}%")
```

Every execution records a new CPU usage entry.

---

# 🆚 `print()` vs Logging

| `print()`                     | Logging                      |
| ----------------------------- | ---------------------------- |
| Displays output on the screen | Records events               |
| Not suitable for production   | Suitable for production      |
| No log levels                 | Supports multiple log levels |
| No timestamps                 | Can include timestamps       |
| Output is temporary           | Can be saved permanently     |

---

# ⚠️ Common Beginner Mistakes

## Using `print()` for Production Applications

Incorrect

```python id="a6m9rq"
print("Server Started")
```

Better

```python id="n4t2kc"
logging.info("Server Started")
```

---

## Forgetting to Configure Logging

Incorrect

```python id="h3q7vb"
import logging

logging.info("Application Started")
```

No output may appear because the default logging level is `WARNING`.

Correct

```python id="x5r1jd"
logging.basicConfig(level=logging.INFO)
```

---

## Not Including Timestamps

Incorrect

```python id="b8w4pa"
logging.basicConfig(filename="app.log")
```

Better

```python id="t9k6fs"
logging.basicConfig(
    filename="app.log",
    format="%(asctime)s - %(levelname)s - %(message)s"
)
```

---

## Logging Sensitive Information

Avoid logging:

* Passwords
* API Keys
* Access Tokens
* Secret Keys

Example to avoid:

```python id="r2m8gv"
logging.info("Password: admin123")
```

Sensitive information should never appear in log files.

---

# 🧪 Practice Exercises

### Exercise 1

Create a program that logs:

```text id="c4j9du"
Application Started
```

---

### Exercise 2

Log one message for each logging level.

---

### Exercise 3

Create a log file named `server.log`.

Store at least three log entries.

---

### Exercise 4

Customize the log format to include the date, time, and log level.

---

### Exercise 5

Create a function that logs when it starts and when it finishes.

---

### Exercise 6

Handle a `ZeroDivisionError` and log the error message.

---

### Exercise 7

Generate five random CPU usage values and log each one to a file.

---

# 🎯 Interview Questions

### 1. What is logging?

Logging is the process of recording events that occur while a program is running.

---

### 2. Which module is used for logging in Python?

The built-in `logging` module.

---

### 3. Why is logging better than `print()`?

Logging supports:

* Log levels
* Timestamps
* Permanent log files
* Production monitoring

---

### 4. Name the five logging levels.

* `DEBUG`
* `INFO`
* `WARNING`
* `ERROR`
* `CRITICAL`

---

### 5. Which function configures logging?

```python id="y8p3mv"
logging.basicConfig()
```

---

### 6. Which placeholder adds the current date and time?

```text id="n6f2za"
%(asctime)s
```

---

### 7. Why should passwords never be written to log files?

Because log files may be accessible to administrators or support staff, exposing sensitive information creates a security risk.

---

# 📌 Key Takeaways

* Logging records events while a program runs.
* Use the built-in `logging` module.
* Prefer logging over `print()` in production.
* Configure logging with `logging.basicConfig()`.
* Use log levels to categorize messages.
* Save logs to files for troubleshooting.
* Include timestamps in log entries.
* Never log sensitive information such as passwords or API keys.

---

## ⏭️ Next Chapter

In the next lesson, you'll learn **Linux Automation with `subprocess`**, where you'll execute Linux commands directly from Python, capture command output, and build practical DevOps automation tools.
