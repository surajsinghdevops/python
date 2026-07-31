# 📘 07 - Working with JSON API Responses

## 📖 Introduction

Most REST APIs return data in **JSON (JavaScript Object Notation)** format.

Python makes it easy to work with JSON because it converts JSON into native Python data types such as:

* Dictionaries
* Lists
* Strings
* Numbers
* Booleans

Learning how to read JSON responses is one of the most important skills for working with APIs.

---

# 🎯 What is JSON?

JSON is a lightweight format used to exchange data between applications.

Example:

```json id="j1x7qp"
{
    "name": "Suraj",
    "role": "DevOps Engineer",
    "experience": 3
}
```

In Python:

```python id="v9m2hc"
data = {
    "name": "Suraj",
    "role": "DevOps Engineer",
    "experience": 3
}

print(data["name"])
```

---

# 📥 Getting JSON from an API

The `requests` library provides the `.json()` method.

```python id="d4p8tm"
import requests

response = requests.get(
    "https://api.github.com/users/octocat"
)

data = response.json()

print(data)
```

`.json()` converts the API response into a Python object.

---

# 📦 Accessing Dictionary Values

Example response:

```json id="h3v5rz"
{
    "login": "octocat",
    "followers": 1500,
    "public_repos": 8
}
```

Python:

```python id="k8r1dy"
print(data["login"])
print(data["followers"])
print(data["public_repos"])
```

---

# 📋 Using `.get()`

Using `.get()` is safer than direct indexing.

```python id="n2q7mw"
print(data.get("login"))
print(data.get("company"))
```

If the key does not exist, `.get()` returns `None` instead of raising a `KeyError`.

You can also provide a default value:

```python id="a7c4zk"
print(data.get("company", "Not Available"))
```

---

# 🗂️ Working with Lists

Some APIs return lists of objects.

Example:

```json id="m9x6pt"
[
    {
        "name": "Server1"
    },
    {
        "name": "Server2"
    }
]
```

Python:

```python id="q4y2kv"
servers = response.json()

for server in servers:
    print(server["name"])
```

---

# 🌳 Working with Nested JSON

Real APIs often return nested JSON.

Example:

```json id="r5w8jn"
{
    "user": {
        "name": "Suraj",
        "address": {
            "city": "Bengaluru",
            "country": "India"
        }
    }
}
```

Access nested values:

```python id="t8m1qc"
print(data["user"]["name"])
print(data["user"]["address"]["city"])
print(data["user"]["address"]["country"])
```

---

# 🔁 Looping Through JSON Data

Example:

```python id="u7n4zp"
import requests

response = requests.get(
    "https://api.github.com/users/octocat/repos"
)

repos = response.json()

for repo in repos:
    print(repo["name"])
```

---

# ☁️ DevOps Example 1 - GitHub User

```python id="x2k8mb"
import requests

response = requests.get(
    "https://api.github.com/users/octocat"
)

user = response.json()

print("Username :", user["login"])
print("Followers:", user["followers"])
print("Following:", user["following"])
print("Repositories:", user["public_repos"])
```

---

# ☁️ DevOps Example 2 - GitHub Repositories

```python id="b4m9wt"
import requests

response = requests.get(
    "https://api.github.com/users/octocat/repos"
)

repositories = response.json()

for repo in repositories:
    print(repo["name"])
```

---

# ☁️ DevOps Example 3 - Random User API

```python id="g6r3hy"
import requests

response = requests.get(
    "https://randomuser.me/api/"
)

data = response.json()

person = data["results"][0]

print(person["name"]["first"])
print(person["name"]["last"])
print(person["email"])
print(person["location"]["country"])
```

---

# ☁️ DevOps Example 4 - Public IP API

```python id="w9q5vn"
import requests

response = requests.get(
    "https://api.ipify.org?format=json"
)

ip = response.json()

print(ip["ip"])
```

---

# 🧠 Checking Keys Before Accessing

Avoid assuming every key exists.

Incorrect:

```python id="p8t2mq"
print(data["company"])
```

Better:

```python id="j5v7xr"
if "company" in data:
    print(data["company"])
else:
    print("Company information not available")
```

---

# 📊 Pretty Printing JSON

To make JSON easier to read:

```python id="h7m3dz"
import json

print(json.dumps(data, indent=4))
```

Example Output:

```json id="v3x8na"
{
    "login": "octocat",
    "followers": 1500,
    "public_repos": 8
}
```

---

# 🆚 Dictionary vs List

| Dictionary                  | List                   |
| --------------------------- | ---------------------- |
| Uses keys                   | Uses indexes           |
| `{}`                        | `[]`                   |
| Access using `data["name"]` | Access using `data[0]` |

---

# ⚠️ Common Beginner Mistakes

## Forgetting `.json()`

Incorrect

```python id="n8r4jp"
print(response["login"])
```

Correct

```python id="m2k9xt"
data = response.json()

print(data["login"])
```

---

## Assuming Every Key Exists

Incorrect

```python id="q6v3mk"
print(data["company"])
```

Safer

```python id="c4p8zy"
print(data.get("company"))
```

---

## Confusing Lists and Dictionaries

Incorrect

```python id="y1t6hv"
print(repositories["name"])
```

Correct

```python id="l8m5qb"
for repo in repositories:
    print(repo["name"])
```

---

## Printing the Entire Response Every Time

Instead of:

```python id="f3k7rd"
print(response.json())
```

Extract only the values you need.

---

# 🧪 Practice Exercises

### Exercise 1

Retrieve GitHub user information.

Display:

* Username
* Followers
* Following

---

### Exercise 2

List all public repositories of **octocat**.

---

### Exercise 3

Retrieve your public IP address.

---

### Exercise 4

Display:

* First Name
* Last Name
* Email
* Country

using the Random User API.

---

### Exercise 5

Pretty print a JSON response using `json.dumps()`.

---

### Exercise 6

Use `.get()` to safely access optional fields.

---

### Exercise 7

Loop through a list of repositories and display only their names.

---

# 🚀 Mini Project - GitHub Repository Explorer

## 🎯 Objective

Build a Python application that:

* Asks the user for a GitHub username.
* Retrieves all public repositories.
* Displays:

  * Repository Name
  * Default Branch
  * Programming Language
  * Visibility
  * Repository URL

Example:

```text id="t4m8zc"
Enter GitHub Username: octocat

Repository : Hello-World
Language   : Python
Visibility : Public
URL        : https://github.com/octocat/Hello-World
```

---

# 🎯 Interview Questions

### 1. What does `.json()` do?

It converts a JSON response into a Python object such as a dictionary or list.

---

### 2. Why is JSON commonly used in REST APIs?

Because it is lightweight, human-readable, and supported by almost every programming language.

---

### 3. What is the difference between a dictionary and a list in Python?

* A dictionary stores key-value pairs.
* A list stores ordered items accessed by index.

---

### 4. Why is `.get()` safer than direct indexing?

Because it returns `None` (or a default value) if the key is missing instead of raising a `KeyError`.

---

### 5. How do you pretty print JSON?

```python id="e5q1mv"
import json

print(json.dumps(data, indent=4))
```

---

### 6. How do you access nested JSON values?

By chaining keys.

Example:

```python id="z7r2hk"
data["user"]["address"]["city"]
```

---

### 7. Why is JSON important in DevOps?

Because cloud platforms, CI/CD tools, monitoring systems, and infrastructure APIs exchange data in JSON format.

---

# 📌 Key Takeaways

* Most REST APIs return JSON.
* Use `.json()` to convert responses into Python objects.
* JSON objects become dictionaries.
* JSON arrays become lists.
* Use `.get()` for safer key access.
* Loop through lists to process multiple objects.
* Learn to navigate nested JSON structures.
* JSON parsing is an essential skill for DevOps automation.

---

## ⏭️ Next Chapter

In the next lesson, you'll learn **API Authentication**, including:

* API Keys
* Bearer Tokens
* Authorization Headers
* Sending secure requests to protected APIs

These concepts are required when working with GitHub, AWS, Azure, Docker Hub, and many other production APIs.
