# 📘 04 - GET Requests

## 📖 What is a GET Request?

A **GET request** is an HTTP request used to **retrieve data** from a server.

It is the most commonly used HTTP method and is considered a **read-only** operation because it requests information without modifying the server's data.

Examples of GET requests:

* Fetch weather information
* Get GitHub user details
* Retrieve blog posts
* Search for products
* View server information

---

# 🎯 Why Use GET Requests?

GET requests allow applications to retrieve information from APIs.

Common use cases include:

* Displaying weather
* Loading user profiles
* Listing GitHub repositories
* Viewing stock prices
* Retrieving cloud resource information

---

# 🧠 Basic GET Request

```python id="f7k2mz"
import requests

response = requests.get("https://api.github.com")

print(response.status_code)
```

### Output

```text id="v8q5rn"
200
```

---

# 📦 Reading JSON Data

```python id="m4x9tp"
import requests

response = requests.get(
    "https://api.github.com/users/octocat"
)

user = response.json()

print(user["login"])
print(user["public_repos"])
```

---

# 📊 Viewing All Response Data

```python id="z1p6vh"
import requests

response = requests.get(
    "https://api.github.com/users/octocat"
)

print(response.json())
```

---

# 🔍 Using Query Parameters

Many APIs accept query parameters to filter or customize results.

Instead of manually building the URL:

```text id="e6r8dn"
https://api.example.com/users?page=2
```

Use the `params` argument.

```python id="j3m5qa"
import requests

params = {
    "page": 2
}

response = requests.get(
    "https://reqres.in/api/users",
    params=params
)

print(response.url)
```

The final URL becomes:

```text id="u5c1zw"
https://reqres.in/api/users?page=2
```

---

# 📥 Checking the Response Status

Always verify that the request succeeded.

```python id="g2y7kr"
import requests

response = requests.get(
    "https://api.github.com"
)

if response.status_code == 200:
    print("Request Successful")
else:
    print("Request Failed")
```

---

# ⏱️ Using Timeouts

```python id="a8t4pd"
import requests

response = requests.get(
    "https://api.github.com",
    timeout=5
)

print(response.status_code)
```

---

# ❌ Handling Exceptions

```python id="q5w9lx"
import requests

try:
    response = requests.get(
        "https://api.github.com",
        timeout=5
    )

    print(response.status_code)

except requests.exceptions.RequestException as error:
    print(error)
```

---

# 📋 Sending Request Headers

Some APIs require additional headers.

```python id="n9v2cm"
import requests

headers = {
    "User-Agent": "Python Requests Demo"
}

response = requests.get(
    "https://api.github.com",
    headers=headers
)

print(response.status_code)
```

---

# ☁️ DevOps Example 1 - GitHub User Information

```python id="c7x4mp"
import requests

username = "octocat"

response = requests.get(
    f"https://api.github.com/users/{username}"
)

user = response.json()

print("Username :", user["login"])
print("Followers:", user["followers"])
print("Repositories:", user["public_repos"])
```

---

# ☁️ DevOps Example 2 - Public IP Address

```python id="p2k8vf"
import requests

response = requests.get(
    "https://api.ipify.org?format=json"
)

data = response.json()

print("Public IP:", data["ip"])
```

---

# ☁️ DevOps Example 3 - Random User Generator

```python id="y8m5qn"
import requests

response = requests.get(
    "https://randomuser.me/api/"
)

user = response.json()

person = user["results"][0]

print(person["name"]["first"])
print(person["email"])
print(person["country"])
```

---

# ☁️ DevOps Example 4 - Random Joke Generator

```python id="d4r1zk"
import requests

response = requests.get(
    "https://official-joke-api.appspot.com/random_joke"
)

joke = response.json()

print(joke["setup"])
print(joke["punchline"])
```

---

# ☁️ DevOps Example 5 - Display GitHub Repositories

```python id="l6w3tp"
import requests

username = "octocat"

response = requests.get(
    f"https://api.github.com/users/{username}/repos"
)

repos = response.json()

for repo in repos:
    print(repo["name"])
```

---

# 🆚 Query Parameters vs URL Strings

Instead of:

```python id="k1v8sb"
url = "https://api.example.com/users?page=2"
```

Prefer:

```python id="q9m2hd"
params = {
    "page": 2
}

requests.get(url, params=params)
```

This approach is easier to read, safer, and automatically encodes parameter values.

---

# ⚠️ Common Beginner Mistakes

## Ignoring the Status Code

Incorrect

```python id="v5n7rt"
data = response.json()
```

Correct

```python id="r3q9mx"
if response.status_code == 200:
    data = response.json()
```

---

## Forgetting `.json()`

Incorrect

```python id="x8p4dy"
print(response["login"])
```

Correct

```python id="t2m6ak"
data = response.json()

print(data["login"])
```

---

## Manually Building URLs

Avoid:

```python id="g4w8cl"
url = "https://api.example.com/users?page=1"
```

Better:

```python id="e7r1qp"
params = {
    "page": 1
}

requests.get(url, params=params)
```

---

## Not Handling Exceptions

Network issues can happen.

Always use:

```python id="u9k3hn"
try:
    ...
except requests.exceptions.RequestException:
    ...
```

---

## Not Setting a Timeout

Always include:

```python id="b2m5fs"
timeout=5
```

to avoid waiting indefinitely.

---

# 🧪 Practice Exercises

### Exercise 1

Send a GET request to:

```text id="c8r4vw"
https://api.github.com
```

Display the status code.

---

### Exercise 2

Retrieve the GitHub profile of **octocat**.

Display:

* Username
* Followers
* Public Repositories

---

### Exercise 3

Fetch your public IP address.

---

### Exercise 4

Display a random joke.

---

### Exercise 5

Retrieve a random user's:

* First Name
* Email
* Country

---

### Exercise 6

Use query parameters with the ReqRes API to retrieve page 2 of users.

---

### Exercise 7

Handle connection errors using `try` and `except`.

---

# 🚀 Mini Project - GitHub Profile Viewer

## 🎯 Objective

Build a Python application that:

* Asks the user for a GitHub username.
* Retrieves user information using the GitHub API.
* Displays:

  * Username
  * Name
  * Followers
  * Following
  * Public Repositories
  * Profile URL

Example:

```text id="m5x2yv"
Enter GitHub Username: octocat

Username : octocat
Followers: 18000
Following: 9
Repositories: 8
```

---

# 🎯 Interview Questions

### 1. What is a GET request?

A GET request retrieves data from a server without modifying it.

---

### 2. Which Python function sends a GET request?

```python id="k8v1zr"
requests.get()
```

---

### 3. What does `response.status_code` indicate?

It indicates whether the request succeeded or failed.

---

### 4. Why should you check for a `200` status code?

Because it confirms that the server processed the request successfully.

---

### 5. What is the purpose of query parameters?

They provide additional information to filter or customize the API response.

---

### 6. Why should you use `timeout`?

To prevent your application from hanging indefinitely if the server does not respond.

---

### 7. Why are GET requests widely used in DevOps?

They allow automation scripts to retrieve information from services such as GitHub, AWS, Jenkins, Docker Hub, and Kubernetes without changing resources.

---

# 📌 Key Takeaways

* GET requests retrieve information from servers.
* Use `requests.get()` to send GET requests.
* Parse JSON using `.json()`.
* Check `response.status_code` before processing data.
* Use `params` for query parameters.
* Set `timeout` for reliable applications.
* Handle exceptions gracefully.
* GET requests are widely used in cloud and DevOps automation.

---

## ⏭️ Next Chapter

In the next lesson, you'll learn **POST Requests**, where you'll send data to APIs, create new resources, submit JSON payloads, and interact with web services that accept user input.
