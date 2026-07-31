# 📘 06 - PUT & DELETE Requests

## 📖 Introduction

In previous chapters, you learned:

* **GET** → Retrieve data
* **POST** → Create new data

In this chapter, you'll learn:

* **PUT** → Update existing data
* **DELETE** → Remove existing data

Together, these four methods form the foundation of most REST APIs.

---

# 🎯 What is a PUT Request?

A **PUT request** is used to **update an existing resource** on a server.

Examples:

* Update a user's profile
* Change a server name
* Modify application settings
* Update cloud resource configuration

Think of PUT as **editing existing information**.

---

# 🧠 Basic PUT Request

We'll use the **ReqRes** test API.

```python id="p8v2lm"
import requests

url = "https://reqres.in/api/users/2"

payload = {
    "name": "Suraj",
    "job": "Senior DevOps Engineer"
}

response = requests.put(
    url,
    json=payload
)

print(response.status_code)
print(response.json())
```

### Example Output

```text id="x4q8nt"
200
{
    "name": "Suraj",
    "job": "Senior DevOps Engineer",
    "updatedAt": "2026-07-31T10:45:00Z"
}
```

A **200 OK** status code indicates that the update was successful.

---

# 📦 Updating JSON Data

```python id="j5r7kb"
import requests

url = "https://reqres.in/api/users/2"

data = {
    "job": "Cloud Engineer"
}

response = requests.put(
    url,
    json=data
)

print(response.json())
```

---

# 📋 Sending Headers

Some APIs require authentication or custom headers.

```python id="c3m9vx"
import requests

url = "https://reqres.in/api/users/2"

headers = {
    "User-Agent": "Python Requests Demo"
}

payload = {
    "name": "Suraj"
}

response = requests.put(
    url,
    headers=headers,
    json=payload
)

print(response.status_code)
```

---

# ⏱️ Using a Timeout

```python id="u2x4hn"
import requests

response = requests.put(
    "https://reqres.in/api/users/2",
    json={"name": "Suraj"},
    timeout=5
)

print(response.status_code)
```

---

# ❌ Handling Exceptions

```python id="k7w1pf"
import requests

try:
    response = requests.put(
        "https://reqres.in/api/users/2",
        json={"name": "Suraj"},
        timeout=5
    )

    print(response.status_code)

except requests.exceptions.RequestException as error:
    print(error)
```

---

# 🗑️ What is a DELETE Request?

A **DELETE request** removes a resource from a server.

Examples:

* Delete a user account
* Remove a GitHub repository
* Delete a Kubernetes Pod
* Remove an AWS resource
* Delete a virtual machine

Think of DELETE as **removing existing information**.

---

# 🧠 Basic DELETE Request

```python id="m6q3zc"
import requests

url = "https://reqres.in/api/users/2"

response = requests.delete(url)

print(response.status_code)
```

### Example Output

```text id="v9n2dr"
204
```

A **204 No Content** status code means the resource was deleted successfully and there is no response body.

---

# 📄 DELETE with Headers

Some APIs require authentication before deleting resources.

```python id="e1t5kb"
import requests

url = "https://reqres.in/api/users/2"

headers = {
    "Authorization": "Bearer YOUR_TOKEN"
}

response = requests.delete(
    url,
    headers=headers
)

print(response.status_code)
```

---

# ☁️ DevOps Example 1 - Update a GitHub Repository

```python id="w4x8dm"
import requests

url = "https://api.github.com/repos/owner/repository"

headers = {
    "Authorization": "Bearer YOUR_GITHUB_TOKEN"
}

payload = {
    "description": "Updated Repository Description"
}

response = requests.patch(
    url,
    headers=headers,
    json=payload
)

print(response.status_code)
```

> **Note:** GitHub commonly uses **PATCH** for partial updates instead of PUT. We'll cover PATCH in advanced REST API topics.

---

# ☁️ DevOps Example 2 - Delete a Kubernetes Pod

```python id="n8v4py"
import requests

url = "https://kubernetes-api.example.com/api/v1/pods/web01"

headers = {
    "Authorization": "Bearer YOUR_TOKEN"
}

response = requests.delete(
    url,
    headers=headers
)

print(response.status_code)
```

---

# ☁️ DevOps Example 3 - Update User Information

```python id="g5m9ra"
import requests

response = requests.put(
    "https://reqres.in/api/users/2",
    json={
        "name": "Rahul",
        "job": "Cloud Engineer"
    }
)

print(response.json())
```

---

# ☁️ DevOps Example 4 - Delete a Test User

```python id="t2p6lx"
import requests

response = requests.delete(
    "https://reqres.in/api/users/2"
)

if response.status_code == 204:
    print("User Deleted Successfully")
```

---

# 📊 Common Status Codes

| Status Code | Meaning                       |
| ----------- | ----------------------------- |
| 200         | Update successful             |
| 201         | Resource created              |
| 204         | Resource deleted successfully |
| 400         | Bad request                   |
| 401         | Unauthorized                  |
| 403         | Forbidden                     |
| 404         | Resource not found            |
| 500         | Server error                  |

---

# 🆚 PUT vs DELETE

| PUT                          | DELETE                          |
| ---------------------------- | ------------------------------- |
| Updates an existing resource | Removes an existing resource    |
| Sends updated data           | Usually sends no body           |
| Common response: 200 OK      | Common response: 204 No Content |

---

# ⚠️ Common Beginner Mistakes

## Using POST Instead of PUT

Incorrect

```python id="r1f7qw"
requests.post(url)
```

Correct

```python id="v8j3cm"
requests.put(url)
```

Use PUT when updating an existing resource.

---

## Expecting Data After DELETE

Many APIs return:

```text id="b5m2xy"
204 No Content
```

This means the deletion was successful even though there is no response body.

---

## Ignoring Status Codes

Always verify the result.

```python id="d7n4hp"
if response.status_code == 200:
    print("Update Successful")
```

---

## Forgetting Authentication

Many real-world APIs require an API key or bearer token before updating or deleting resources.

---

## Not Handling Exceptions

Always wrap API requests in:

```python id="y9k6tr"
try:
    ...
except requests.exceptions.RequestException:
    ...
```

---

# 🧪 Practice Exercises

### Exercise 1

Update a user using the ReqRes API.

Display the updated response.

---

### Exercise 2

Change the user's job title to **Cloud Engineer**.

---

### Exercise 3

Delete a user using:

```text id="h3r8zc"
https://reqres.in/api/users/2
```

Display the status code.

---

### Exercise 4

Send custom headers with a PUT request.

---

### Exercise 5

Use a timeout of five seconds.

---

### Exercise 6

Handle request exceptions using `try` and `except`.

---

### Exercise 7

Display a success message if the DELETE request returns **204 No Content**.

---

# 🚀 Mini Project - User Management Client

## 🎯 Objective

Build a command-line application that allows a user to:

1. Update a user's details using a PUT request.
2. Delete a user using a DELETE request.
3. Display the server response.
4. Handle connection errors gracefully.

Example:

```text id="k4x7qm"
===== User Management =====

1. Update User
2. Delete User
3. Exit

Enter Choice: 1

Enter Name: Suraj
Enter Job : DevOps Engineer

User Updated Successfully!
```

---

# 🎯 Interview Questions

### 1. What is a PUT request?

A PUT request updates an existing resource on a server.

---

### 2. What is a DELETE request?

A DELETE request removes an existing resource from a server.

---

### 3. Which Python functions send PUT and DELETE requests?

```python id="s6m2vf"
requests.put()
requests.delete()
```

---

### 4. Which status code commonly indicates a successful DELETE request?

**204 No Content**

---

### 5. What is the difference between POST and PUT?

* POST usually creates a new resource.
* PUT updates an existing resource.

---

### 6. Why do many APIs require authentication for PUT and DELETE requests?

To ensure that only authorized users can modify or delete resources.

---

### 7. Give two DevOps examples where DELETE requests are used.

* Deleting Kubernetes Pods
* Removing cloud resources such as virtual machines or storage buckets

---

# 📌 Key Takeaways

* PUT requests update existing resources.
* DELETE requests remove resources.
* Use `requests.put()` and `requests.delete()` for these operations.
* Always check the response status code.
* Handle exceptions using `try` and `except`.
* Use timeouts in production applications.
* Many APIs require authentication for update and delete operations.

---

## ⏭️ Next Chapter

In the next lesson, you'll learn **Working with JSON API Responses**, where you'll extract data from nested JSON objects and lists, making it easy to process real-world API responses from GitHub, AWS, and other services.
