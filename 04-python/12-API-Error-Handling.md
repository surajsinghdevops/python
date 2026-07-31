# 🛡️ 12 - API Error Handling

## 📖 Introduction

When working with APIs, failures are common.

A production automation script must handle errors properly.

Examples:

* API server is down
* Network connection fails
* Authentication token expires
* User sends invalid data
* API request limit is reached
* Resource does not exist

A good DevOps automation script should:

* Detect errors
* Display meaningful messages
* Retry failed requests
* Log failures
* Continue execution safely

---

# 🎯 Why API Error Handling Matters in DevOps?

DevOps automation runs in production environments.

Examples:

* Deployment scripts
* Cloud automation
* Monitoring tools
* CI/CD pipelines

A failed API call should not break the entire system.

---

# 📊 Common HTTP Error Codes

| Status Code | Meaning             | Example              |
| ----------- | ------------------- | -------------------- |
| 200         | Success             | Request completed    |
| 201         | Created             | Resource created     |
| 204         | No Content          | Delete successful    |
| 400         | Bad Request         | Invalid input        |
| 401         | Unauthorized        | Invalid token        |
| 403         | Forbidden           | Permission denied    |
| 404         | Not Found           | Resource missing     |
| 408         | Timeout             | Server took too long |
| 429         | Too Many Requests   | Rate limit exceeded  |
| 500         | Server Error        | API server failure   |
| 503         | Service Unavailable | Temporary outage     |

---

# 1️⃣ Checking Status Codes

Basic error handling:

```python
import requests


response = requests.get(
    "https://api.github.com/users/octocat"
)


if response.status_code == 200:

    print("Request Successful")

else:

    print("Request Failed")
```

---

# 2️⃣ Handling Different Status Codes

```python
import requests


response = requests.get(
    "https://api.github.com/users/testuser"
)


if response.status_code == 200:

    print("User Found")


elif response.status_code == 404:

    print("User Does Not Exist")


elif response.status_code == 403:

    print("Access Forbidden")


else:

    print("Unknown Error")
```

---

# 3️⃣ Using `raise_for_status()`

The `requests` library provides:

```python
response.raise_for_status()
```

It automatically raises exceptions for failed requests.

Example:

```python
import requests


try:

    response = requests.get(
        "https://api.github.com/users/octocat"
    )

    response.raise_for_status()

    print(response.json())


except requests.exceptions.HTTPError as error:

    print("HTTP Error:")
    print(error)
```

---

# 4️⃣ Handling Connection Errors

Network failures can happen.

Examples:

* No internet connection
* DNS failure
* Server unreachable

Example:

```python
import requests


try:

    response = requests.get(
        "https://example.com",
        timeout=5
    )

    print(response.status_code)


except requests.exceptions.ConnectionError:

    print("Unable to connect to server")
```

---

# 5️⃣ Handling Timeout Errors

Sometimes APIs respond slowly.

Example:

```python
import requests


try:

    response = requests.get(
        "https://example.com",
        timeout=1
    )


except requests.exceptions.Timeout:

    print("Request timed out")
```

---

# 6️⃣ Handling General Request Exceptions

Production scripts should catch all request-related problems.

```python
import requests


try:

    response = requests.get(
        "https://api.github.com",
        timeout=5
    )


except requests.exceptions.RequestException as error:

    print("API Error:")
    print(error)
```

---

# 7️⃣ Validating JSON Response

Sometimes APIs return invalid JSON.

Example:

```python
import requests


response = requests.get(
    "https://example.com"
)


try:

    data = response.json()

    print(data)


except ValueError:

    print("Invalid JSON Response")
```

---

# 8️⃣ Handling Authentication Errors

Common errors:

```text
401 Unauthorized
403 Forbidden
```

Example:

```python
import requests


response = requests.get(
    "https://api.example.com/data"
)


if response.status_code == 401:

    print("Invalid API Token")


elif response.status_code == 403:

    print("Permission Denied")
```

---

# 9️⃣ Handling API Rate Limits

Many APIs limit requests.

Example:

```text
429 Too Many Requests
```

Example:

```python
import requests


response = requests.get(
    "https://api.github.com"
)


if response.status_code == 429:

    print("API limit reached")
    print("Try again later")
```

---

# 🔄 Retry Failed API Requests

Temporary failures should be retried.

Example:

```python
import requests
import time


url = "https://api.example.com"


for attempt in range(3):

    try:

        response = requests.get(
            url,
            timeout=5
        )

        print(response.json())

        break


    except requests.exceptions.RequestException:

        print(
            "Attempt failed"
        )

        time.sleep(2)
```

---

# 🚀 DevOps Example 1 - API Health Checker

```python
import requests


url = "https://api.github.com"


try:

    response = requests.get(
        url,
        timeout=5
    )


    if response.status_code == 200:

        print(
            "API is Healthy"
        )


    else:

        print(
            "API Problem:",
            response.status_code
        )


except Exception as error:

    print(error)
```

---

# 🚀 DevOps Example 2 - Kubernetes API Check

```python
import requests


url = "https://kubernetes-api-server"


headers = {

    "Authorization":
    "Bearer TOKEN"

}


try:

    response = requests.get(
        url,
        headers=headers,
        timeout=5
    )


    response.raise_for_status()


    print(
        "Kubernetes API Available"
    )


except requests.exceptions.HTTPError:

    print(
        "Kubernetes API Error"
    )


except requests.exceptions.Timeout:

    print(
        "API Timeout"
    )
```

---

# 🚀 DevOps Example 3 - Jenkins Build Status Check

```python
import requests


url = (
"http://jenkins/job/demo/api/json"
)


try:

    response = requests.get(
        url,
        auth=(
            "username",
            "token"
        ),
        timeout=5
    )


    response.raise_for_status()


    data = response.json()


    print(
        data["lastBuild"]
    )


except requests.exceptions.RequestException as error:

    print(
        "Jenkins API Failed",
        error
    )
```

---

# 📝 Logging API Errors

DevOps scripts should maintain logs.

Example:

```python
import logging


logging.basicConfig(
    filename="api_errors.log",
    level=logging.ERROR
)


logging.error(
    "GitHub API Failed"
)
```

---

# 🔐 Production Best Practices

## Always:

✅ Use timeout
✅ Validate status codes
✅ Handle exceptions
✅ Log failures
✅ Retry temporary failures
✅ Protect API credentials

---

# ⚠️ Common Beginner Mistakes

## No Exception Handling

Bad:

```python
response = requests.get(url)
```

A network failure crashes the script.

---

## Ignoring Status Codes

Bad:

```python
data=response.json()
```

Always check first.

---

## Infinite Retries

Bad:

```python
while True:
    retry()
```

Use limited retries.

---

## Exposing Error Details

Avoid printing:

* API tokens
* Passwords
* Secret keys

---

# 🧪 Practice Exercises

### Exercise 1

Create a script that checks GitHub API availability.

---

### Exercise 2

Handle:

* 404 errors
* 401 errors
* 500 errors

---

### Exercise 3

Create a retry mechanism for failed requests.

---

### Exercise 4

Add timeout handling.

---

### Exercise 5

Save API failures into a log file.

---

### Exercise 6

Create an API health monitoring script.

---

# 🚀 Mini Project - API Monitoring Tool

## 🎯 Objective

Build a Python API monitoring tool.

Features:

* Check API availability
* Measure response status
* Handle failures
* Retry failed requests
* Save logs

Example:

```text
=========================
 API Monitor
=========================

GitHub API     : UP ✅
Jenkins API    : UP ✅
Weather API    : DOWN ❌

Error Logged Successfully
```

---

# 🎯 Interview Questions

### 1. Why is API error handling important?

Because production automation must handle failures without crashing.

---

### 2. Which function raises HTTP errors automatically?

```python
response.raise_for_status()
```

---

### 3. What does HTTP 401 mean?

Authentication failure.

---

### 4. What does HTTP 429 mean?

API rate limit exceeded.

---

### 5. Why should we use timeout?

To prevent scripts from waiting forever.

---

### 6. Why should we retry API requests?

Because temporary failures may recover automatically.

---

### 7. What Python exception handles request failures?

```python
requests.exceptions.RequestException
```

---

# 📌 Key Takeaways

* APIs can fail for many reasons.
* Always check HTTP status codes.
* Use exception handling with requests.
* Add timeout to API calls.
* Retry temporary failures.
* Log API failures.
* Secure production automation requires proper error handling.

---

# 🎉 Module 4 Complete!

You have learned:

✅ REST API Basics
✅ HTTP Methods
✅ Requests Library
✅ GET Requests
✅ POST Requests
✅ PUT & DELETE Requests
✅ JSON Processing
✅ API Authentication
✅ GitHub API
✅ Weather API
✅ DevOps API Examples
✅ API Error Handling

---

## ⏭️ Next Module

# Module 5: AWS Automation with Python (Boto3)

Topics:

* Introduction to Boto3
* AWS Authentication
* EC2 Automation
* S3 Automation
* IAM Automation
* CloudWatch Automation
* Automating AWS Infrastructure

```
```
