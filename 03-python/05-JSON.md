# 📘 05 - JSON

## 📖 What is JSON?

**JSON (JavaScript Object Notation)** is a lightweight data format used to store and exchange structured data.

Although it originated from JavaScript, JSON is supported by almost every programming language, including Python.

JSON is widely used in:

* REST APIs
* AWS Services
* Kubernetes
* Docker
* Terraform
* Configuration files
* Cloud applications

Python provides a built-in **`json`** module to work with JSON data.

---

# 🎯 Why Do We Need JSON?

Instead of storing information in plain text:

```text id="q1m8xv"
Suraj
25
DevOps
```

We can store structured data like this:

```json id="n5p3ka"
{
    "name": "Suraj",
    "age": 25,
    "course": "DevOps"
}
```

This format is easier to read, organize, and exchange between applications.

---

# 🧠 JSON Data Types

| JSON Type | Python Type         |
| --------- | ------------------- |
| Object    | Dictionary (`dict`) |
| Array     | List (`list`)       |
| String    | `str`               |
| Number    | `int` / `float`     |
| Boolean   | `True` / `False`    |
| Null      | `None`              |

---

# 📄 Sample JSON File

Create a file named **student.json**

```json id="t8g2pd"
{
    "name": "Suraj",
    "age": 25,
    "course": "DevOps"
}
```

---

# 📥 Reading a JSON File

```python id="w7k4zs"
import json

with open("student.json", "r") as file:
    data = json.load(file)

print(data)
```

### Output

```python id="d4y6qc"
{'name': 'Suraj', 'age': 25, 'course': 'DevOps'}
```

`json.load()` converts JSON into a Python dictionary.

---

# 📖 Accessing JSON Values

```python id="x9f1vm"
import json

with open("student.json", "r") as file:
    student = json.load(file)

print(student["name"])
print(student["course"])
```

### Output

```text id="v6n8be"
Suraj
DevOps
```

---

# ✍️ Writing JSON to a File

```python id="m2j7lr"
import json

student = {
    "name": "Rahul",
    "age": 22,
    "course": "Python"
}

with open("student.json", "w") as file:
    json.dump(student, file)
```

---

# 🎨 Pretty Printing JSON

Use the `indent` parameter.

```python id="c5u9ak"
import json

student = {
    "name": "Rahul",
    "age": 22,
    "course": "Python"
}

with open("student.json", "w") as file:
    json.dump(student, file, indent=4)
```

### File Content

```json id="r8l3xy"
{
    "name": "Rahul",
    "age": 22,
    "course": "Python"
}
```

---

# 🔄 Converting a Python Dictionary to JSON

Use `json.dumps()`.

```python id="g6h1qn"
import json

student = {
    "name": "Anjali",
    "course": "AWS"
}

json_data = json.dumps(student, indent=4)

print(json_data)
```

`dumps()` returns a JSON string instead of writing to a file.

---

# 🔄 Converting a JSON String to a Dictionary

Use `json.loads()`.

```python id="p4x8cv"
import json

text = '{"name":"Rahul","age":22}'

data = json.loads(text)

print(data["name"])
```

### Output

```text id="m9z2gt"
Rahul
```

---

# ☁️ DevOps Example 1 - Read AWS Configuration

Create `aws_config.json`

```json id="y2q6fp"
{
    "region": "ap-south-1",
    "instance_type": "t3.micro",
    "environment": "Production"
}
```

Python Program

```python id="u8n5mr"
import json

with open("aws_config.json", "r") as file:
    config = json.load(file)

print(config["region"])
print(config["instance_type"])
```

---

# ☁️ DevOps Example 2 - Store Server Information

```python id="z3r7kw"
import json

server = {
    "hostname": "web01",
    "ip": "192.168.1.10",
    "status": "Running"
}

with open("server.json", "w") as file:
    json.dump(server, file, indent=4)
```

---

# ☁️ DevOps Example 3 - Read Multiple Servers

Create `servers.json`

```json id="b7m4yd"
[
    {
        "hostname": "web01",
        "status": "Running"
    },
    {
        "hostname": "db01",
        "status": "Stopped"
    }
]
```

Python Program

```python id="v5k9es"
import json

with open("servers.json", "r") as file:
    servers = json.load(file)

for server in servers:
    print(server["hostname"], server["status"])
```

---

# ☁️ DevOps Example 4 - Update Configuration

```python id="h1q6lt"
import json

with open("aws_config.json", "r") as file:
    config = json.load(file)

config["environment"] = "Development"

with open("aws_config.json", "w") as file:
    json.dump(config, file, indent=4)
```

---

# 🆚 `load()` vs `loads()` and `dump()` vs `dumps()`

| Function       | Purpose                                  |
| -------------- | ---------------------------------------- |
| `json.load()`  | Read JSON from a file                    |
| `json.loads()` | Read JSON from a string                  |
| `json.dump()`  | Write JSON to a file                     |
| `json.dumps()` | Convert a Python object to a JSON string |

---

# ⚠️ Common Beginner Mistakes

## Forgetting to Import `json`

Incorrect

```python id="a4t8vy"
data = json.load(file)
```

Correct

```python id="c2w5rq"
import json
```

---

## Using Single Quotes in JSON Files

Incorrect JSON

```text id="f7p3mn"
{'name':'Rahul'}
```

Correct JSON

```json id="q8d6hl"
{
    "name": "Rahul"
}
```

JSON requires **double quotes** around keys and string values.

---

## Confusing `load()` and `loads()`

* `load()` → Reads from a file.
* `loads()` → Reads from a string.

---

## Forgetting `indent`

Without `indent`, JSON is written as a single line.

Use:

```python id="e5v2cs"
json.dump(data, file, indent=4)
```

for readable output.

---

# 🧪 Practice Exercises

### Exercise 1

Create a `student.json` file and read its contents.

---

### Exercise 2

Display only the student's name from the JSON file.

---

### Exercise 3

Create a dictionary and save it as JSON.

---

### Exercise 4

Convert a Python dictionary into a JSON string using `json.dumps()`.

---

### Exercise 5

Convert a JSON string into a Python dictionary using `json.loads()`.

---

### Exercise 6

Create a `servers.json` file containing three servers.

Display only the servers with `"Running"` status.

---

### Exercise 7

Read a configuration file, change one value, and write the updated data back to the file.

---

# 🎯 Interview Questions

### 1. What is JSON?

JSON (JavaScript Object Notation) is a lightweight format used to store and exchange structured data.

---

### 2. Which module is used to work with JSON in Python?

The built-in `json` module.

---

### 3. What is the difference between `json.load()` and `json.loads()`?

* `json.load()` reads JSON from a file.
* `json.loads()` reads JSON from a string.

---

### 4. What is the difference between `json.dump()` and `json.dumps()`?

* `json.dump()` writes JSON to a file.
* `json.dumps()` converts a Python object into a JSON string.

---

### 5. Why is JSON widely used?

Because it is lightweight, human-readable, and supported by almost every programming language and modern API.

---

### 6. What Python data type represents a JSON object?

A dictionary (`dict`).

---

### 7. Name some technologies that use JSON.

* AWS
* Kubernetes
* Docker
* Terraform
* REST APIs
* GitHub API

---

# 📌 Key Takeaways

* JSON stores structured data.
* Python uses the built-in `json` module.
* `json.load()` reads JSON from files.
* `json.dump()` writes JSON to files.
* `json.loads()` reads JSON strings.
* `json.dumps()` creates JSON strings.
* Use `indent=4` for readable output.
* JSON is essential for APIs, cloud services, configuration files, and DevOps automation.

---

## ⏭️ Next Chapter

In the next lesson, you'll learn **Logging**, where you'll replace `print()` statements with professional log files that record application events, warnings, and errors—an essential practice in production systems and DevOps automation.
