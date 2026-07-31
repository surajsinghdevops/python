# 📘 03 - Requests Library

## 📖 What is the `requests` Library?

The **`requests`** library is one of the most popular Python libraries for sending HTTP requests.

It makes it easy to communicate with:

* REST APIs
* Websites
* Cloud Services
* GitHub
* AWS APIs
* Jenkins
* Docker Hub
* Kubernetes APIs

Instead of writing complex networking code, you can send HTTP requests with just a few lines of Python.

---

# 🎯 Why Use `requests`?

Without `requests`, making HTTP requests in Python is more complicated.

With `requests`, you can:

* Send GET requests
* Send POST requests
* Upload files
* Download files
* Send headers
* Authenticate with APIs
* Handle API responses easily

---

# 📦 Installing `requests`

Install using **pip**:

```bash id="y8t3pk"
pip install requests
```

Verify the installation:

```bash id="x4v9hs"
pip show requests
```

---

# 🧠 Importing the Library

```python id="j6m8ra"
import requests
```

---

# 🌐 Your First HTTP Request

Let's fetch data from the GitHub API.

```python id="k3p9wn"
import requests

response = requests.get("https://api.github.com")

print(response)
```

### Output

```text id="r7f5xd"
<Response [200]>
```

A `200` status code means the request was successful.

---

# 📊 Checking the Status Code

```python id="c8y2mq"
import requests

response = requests.get("https://api.github.com")

print(response.status_code)
```

### Output

```text id="v2k6zh"
200
```

---

# 📄 Reading the Response Body

Most APIs return text or JSON.

```python id="m5d4lt"
import requests

response = requests.get("https://api.github.com")

print(response.text)
```

This prints the raw response from the server.

---

# 📦 Reading JSON Responses

Most REST APIs return JSON data.

Use:

```python id="h1q7vb"
import requests

response = requests.get("https://api.github.com")

data = response.json()

print(data)
```

The `.json()` method converts the JSON response into a Python dictionary.

---

# 🔍 Accessing JSON Data

```python id="f8n3cp"
import requests

response = requests.get("https://api.github.com")

data = response.json()

print(data["current_user_url"])
```

---

# 📋 Viewing Response Headers

Headers contain metadata about the response.

```python id="z4r6wy"
import requests

response = requests.get("https://api.github.com")

print(response.headers)
```

---

# 🌐 Fetching a Web Page

The `requests` library can also retrieve web pages.

```python id="t9m5as"
import requests

response = requests.get("https://example.com")

print(response.status_code)
```

---

# ⏱️ Setting a Timeout

Always set a timeout for production applications.

```python id="w2p8kn"
import requests

response = requests.get(
    "https://api.github.com",
    timeout=5
)

print(response.status_code)
```

If the server does not respond within five seconds, a timeout exception is raised.

---

# ❌ Handling Request Errors

```python id="p6k4rv"
import requests

try:
    response = requests.get(
        "https://api.github.com",
        timeout=5
    )

    print(response.status_code)

except requests.exceptions.RequestException as error:
    print("Request Failed")
    print(error)
```

---

# 📥 Downloading a File

```python id="g7x2hc"
import requests

url = "https://example.com"

response = requests.get(url)

with open("page.html", "w", encoding="utf-8") as file:
    file.write(response.text)
```

---

# ☁️ DevOps Example 1 - GitHub API

```python id="u5v9tm"
import requests

response = requests.get(
    "https://api.github.com/users/octocat"
)

print(response.status_code)

user = response.json()

print(user["login"])
print(user["public_repos"])
```

---

# ☁️ DevOps Example 2 - Public IP Address

```python id="r8m1dz"
import requests

response = requests.get(
    "https://api.ipify.org?format=json"
)

data = response.json()

print(data["ip"])
```

This returns your public IP address.

---

# ☁️ DevOps Example 3 - Random User API

```python id="n4p6yb"
import requests

response = requests.get(
    "https://randomuser.me/api/"
)

user = response.json()

print(user["results"][0]["name"]["first"])
```

---

# ☁️ DevOps Example 4 - Random Joke API

```python id="q3w7lk"
import requests

response = requests.get(
    "https://official-joke-api.appspot.com/random_joke"
)

joke = response.json()

print(joke["setup"])
print(joke["punchline"])
```

---

# 🆚 `.text` vs `.json()`

| `.text`                     | `.json()`                          |
| --------------------------- | ---------------------------------- |
| Returns response as text    | Converts JSON into a Python object |
| Used for HTML or plain text | Used for JSON APIs                 |
| Returns a string            | Returns a dictionary or list       |

---

# ⚠️ Common Beginner Mistakes

## Forgetting to Install `requests`

Incorrect

```python id="e2n8qa"
import requests
```

without installing the package first.

Install it:

```bash id="w8c5sy"
pip install requests
```

---

## Forgetting to Import the Library

Incorrect

```python id="d7p1vk"
response = requests.get(url)
```

Correct

```python id="k5x9zr"
import requests
```

---

## Ignoring Status Codes

Always verify the response.

```python id="m1r4ct"
if response.status_code == 200:
    print("Success")
```

---

## Forgetting `.json()`

Incorrect

```python id="z8n2fx"
print(response["login"])
```

Correct

```python id="p4v6kh"
data = response.json()

print(data["login"])
```

---

## Not Setting a Timeout

Avoid:

```python id="t5m3dy"
requests.get(url)
```

Better:

```python id="a9w7lr"
requests.get(url, timeout=5)
```

---

# 🧪 Practice Exercises

### Exercise 1

Install the `requests` library.

---

### Exercise 2

Send a GET request to:

```text id="g9f2mw"
https://api.github.com
```

Display the status code.

---

### Exercise 3

Display the raw response using `.text`.

---

### Exercise 4

Convert the response to JSON and display one field.

---

### Exercise 5

Display the response headers.

---

### Exercise 6

Fetch your public IP address using:

```text id="b6q8np"
https://api.ipify.org?format=json
```

---

### Exercise 7

Handle connection errors using `try` and `except`.

---

# 🎯 Interview Questions

### 1. What is the `requests` library?

It is a Python library used to send HTTP requests and communicate with web APIs.

---

### 2. How do you install the `requests` library?

```bash id="v4m8xy"
pip install requests
```

---

### 3. Which function sends a GET request?

```python id="h2k5rs"
requests.get()
```

---

### 4. What does `response.status_code` return?

It returns the HTTP status code returned by the server.

---

### 5. What is the difference between `.text` and `.json()`?

* `.text` returns the response as a string.
* `.json()` converts a JSON response into a Python object.

---

### 6. Why should you use the `timeout` parameter?

To prevent your program from waiting indefinitely if the server does not respond.

---

### 7. Why is the `requests` library popular?

Because it provides a simple, readable, and powerful way to communicate with HTTP services and REST APIs.

---

# 📌 Key Takeaways

* `requests` is the most popular Python library for HTTP communication.
* Install it using `pip install requests`.
* Use `requests.get()` to send GET requests.
* Check `response.status_code` before processing data.
* Use `.text` for text responses.
* Use `.json()` for JSON responses.
* Set a timeout for production applications.
* Handle request exceptions gracefully.

---

## ⏭️ Next Chapter

In the next lesson, you'll learn **GET Requests** in depth, including:

* Sending query parameters
* Fetching API data
* Processing JSON responses
* Building practical API-based applications using public APIs.
