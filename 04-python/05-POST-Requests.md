# 📘 05 - POST Requests

## 📖 What is a POST Request?

A **POST request** is an HTTP request used to **send data to a server**.

Unlike a GET request, which retrieves information, a POST request usually creates a new resource or submits data for processing.

Common examples:

* Create a new user
* Submit a registration form
* Upload data
* Create a GitHub issue
* Trigger a Jenkins build
* Send a Slack notification

---

# 🎯 Why Do We Need POST Requests?

POST requests allow applications to send information to servers.

Examples:

* Login forms
* Registration forms
* Online payments
* Feedback forms
* Creating cloud resources
* Creating GitHub repositories

---

# 🧠 Basic POST Request

```python
import requests

url = "https://reqres.in/api/users"

data = {
    "name": "Suraj",
    "job": "DevOps Engineer"
}

response = requests.post(url, json=data)

print(response.status_code)
print(response.json())
```

### Example Output

```text
201
{
    "name": "Suraj",
    "job": "DevOps Engineer",
    "id": "123",
    "createdAt": "2026-07-31T10:30:00Z"
}
```

A **201 Created** status code means the resource was created successfully.

---

# 📦 Sending JSON Data

Most modern APIs accept JSON.

```python
import requests

url = "https://reqres.in/api/users"

payload = {
    "username": "suraj",
    "role": "DevOps"
}

response = requests.post(
    url,
    json=payload
)

print(response.status_code)
```

Using the `json=` parameter automatically:

* Converts the dictionary into JSON.
* Sets the `Content-Type: application/json` header.

---

# 📋 Sending Form Data

Some APIs accept form data instead of JSON.

```python
import requests

url = "https://httpbin.org/post"

data = {
    "username": "suraj",
    "password": "mypassword"
}

response = requests.post(
    url,
    data=data
)

print(response.json())
```

The `data=` parameter sends form-encoded data.

---

# 📄 Sending Custom Headers

Many APIs require request headers.

```python
import requests

url = "https://httpbin.org/post"

headers = {
    "User-Agent": "Python Requests Demo"
}

payload = {
    "message": "Hello API"
}

response = requests.post(
    url,
    json=payload,
    headers=headers
)

print(response.status_code)
```

---

# 📥 Reading the Response

```python
import requests

response = requests.post(
    "https://reqres.in/api/users",
    json={
        "name": "Suraj",
        "job": "Python Developer"
    }
)

print(response.text)
```

---

# ⏱️ Setting a Timeout

Always use a timeout.

```python
import requests

response = requests.post(
    "https://reqres.in/api/users",
    json={"name": "Suraj"},
    timeout=5
)

print(response.status_code)
```

---

# ❌ Handling Exceptions

```python
import requests

try:
    response = requests.post(
        "https://reqres.in/api/users",
        json={"name": "Suraj"},
        timeout=5
    )

    print(response.status_code)

except requests.exceptions.RequestException as error:
    print("Request Failed")
    print(error)
```

---

# ☁️ DevOps Example 1 - Trigger a Jenkins Build

Many Jenkins servers expose an API.

```python
import requests

url = "http://jenkins.example.com/job/MyJob/build"

response = requests.post(url)

print(response.status_code)
```

> **Note:** Real Jenkins servers usually require authentication and CSRF protection (crumb tokens). This example shows the basic request structure.

---

# ☁️ DevOps Example 2 - Send a Slack Webhook

```python
import requests

webhook = "https://hooks.slack.com/services/your/webhook/url"

payload = {
    "text": "Deployment Completed Successfully!"
}

response = requests.post(
    webhook,
    json=payload
)

print(response.status_code)
```

---

# ☁️ DevOps Example 3 - Create a Test User

```python
import requests

url = "https://reqres.in/api/users"

user = {
    "name": "Rahul",
    "job": "Cloud Engineer"
}

response = requests.post(
    url,
    json=user
)

print(response.json())
```

---

# ☁️ DevOps Example 4 - Submit Feedback

```python
import requests

url = "https://httpbin.org/post"

feedback = {
    "name": "Suraj",
    "message": "Excellent Python Course!"
}

response = requests.post(
    url,
    json=feedback
)

print(response.json())
```

---

# 🆚 `json=` vs `data=`

| `json=`                                             | `data=`                            |
| --------------------------------------------------- | ---------------------------------- |
| Sends JSON                                          | Sends form data                    |
| Automatically sets `Content-Type: application/json` | Sends form-encoded data by default |
| Used by most REST APIs                              | Used by HTML forms and older APIs  |

---

# ⚠️ Common Beginner Mistakes

## Using GET Instead of POST

Incorrect

```python
requests.get(url)
```

Correct

```python
requests.post(url)
```

---

## Forgetting to Send Data

Incorrect

```python
requests.post(url)
```

If the API expects data, include it using `json=` or `data=`.

---

## Using `data=` When the API Expects JSON

Incorrect

```python
requests.post(
    url,
    data=payload
)
```

Correct

```python
requests.post(
    url,
    json=payload
)
```

Always read the API documentation to know which format is expected.

---

## Ignoring Status Codes

Always verify that the request succeeded.

```python
if response.status_code == 201:
    print("User Created Successfully")
```

---

## Not Handling Exceptions

Network failures and timeouts can happen.

Always wrap API calls in:

```python
try:
    ...
except requests.exceptions.RequestException:
    ...
```

---

# 🧪 Practice Exercises

### Exercise 1

Send a POST request to:

```text
https://reqres.in/api/users
```

Create a user named **Suraj**.

---

### Exercise 2

Send a JSON payload containing:

* Name
* Course
* Experience

Display the response.

---

### Exercise 3

Send form data to:

```text
https://httpbin.org/post
```

Display the returned JSON.

---

### Exercise 4

Send custom headers with a POST request.

---

### Exercise 5

Set a timeout of five seconds.

---

### Exercise 6

Handle connection errors using `try` and `except`.

---

### Exercise 7

Check whether the API returned **201 Created**.

---

# 🚀 Mini Project - Feedback Form API Client

## 🎯 Objective

Build a Python application that:

* Asks the user for their name.
* Asks for feedback.
* Sends the data to a test API.
* Displays the server response.

Example:

```text
Enter Name: Suraj
Enter Feedback: Excellent Course

Feedback Submitted Successfully!
```

---

# 🎯 Interview Questions

### 1. What is a POST request?

A POST request sends data to a server, usually to create a new resource or submit information.

---

### 2. Which function sends a POST request?

```python
requests.post()
```

---

### 3. Which status code usually indicates successful resource creation?

**201 Created**

---

### 4. What is the difference between `json=` and `data=`?

* `json=` sends JSON data.
* `data=` sends form-encoded data by default.

---

### 5. Why should you check the status code?

To confirm that the request was processed successfully before using the response.

---

### 6. Why should you use a timeout?

To prevent your application from waiting indefinitely for a response.

---

### 7. Give three examples of DevOps tasks that use POST requests.

* Triggering Jenkins builds
* Sending Slack notifications
* Creating resources through cloud APIs

---

# 📌 Key Takeaways

* POST requests send data to servers.
* Use `requests.post()` to create or submit resources.
* Use `json=` for JSON payloads.
* Use `data=` for form data.
* Check the response status code.
* Handle exceptions gracefully.
* Set timeouts for production applications.
* POST requests are widely used in DevOps automation.

---

## ⏭️ Next Chapter

In the next lesson, you'll learn **PUT & DELETE Requests**, where you'll update existing resources and remove resources using REST APIs.
