# 🧪 Module 4 - API Automation Exercises

## 📖 Introduction

This exercise set is designed to practice Python API automation skills.

By completing these exercises, students will learn how to:

* Send HTTP requests
* Work with REST APIs
* Parse JSON responses
* Handle API authentication
* Manage API errors
* Automate DevOps-related tasks

---

# 🟢 Beginner Level Exercises

---

# Exercise 1 - Basic API Request

## Objective

Send a GET request to a public API.

## Requirements

Use:

```
https://api.github.com
```

Display:

* Status code
* Response message

Example:

```
API Status: 200
Connection Successful
```

---

# Exercise 2 - JSON Data Extraction

## Objective

Retrieve GitHub user information.

API:

```
https://api.github.com/users/octocat
```

Display:

* Username
* Name
* Followers
* Public repositories

Example:

```
Username : octocat
Followers: 500
Repos    : 8
```

---

# Exercise 3 - User Input API Search

## Objective

Create a program that accepts a GitHub username from the user.

Example:

```
Enter Username: octocat
```

Display:

* Username
* Profile URL
* Repository count

---

# Exercise 4 - Working With Lists

## Objective

Retrieve GitHub repositories.

API:

```
/users/{username}/repos
```

Display:

* Repository name
* Programming language

Example:

```
Repository: Hello-World
Language   : Python
```

---

# Exercise 5 - Pretty Print JSON

## Objective

Display API responses in a readable format.

Use:

```python
json.dumps()
```

Example:

```python
json.dumps(data, indent=4)
```

---

# 🟡 Intermediate Level Exercises

---

# Exercise 6 - API Status Checker

## Objective

Create an API health checker.

Check:

* GitHub API
* Weather API
* Jenkins API

Display:

```
GitHub API  : UP ✅
Weather API : DOWN ❌
```

---

# Exercise 7 - HTTP Error Handling

## Objective

Handle different HTTP responses.

Handle:

```
200 Success
401 Unauthorized
403 Forbidden
404 Not Found
500 Server Error
```

Example:

```
User Not Found
```

---

# Exercise 8 - Exception Handling

## Objective

Create a script that handles:

* Connection errors
* Timeout errors
* Invalid JSON responses

Use:

```python
try:
except
```

---

# Exercise 9 - API Timeout Handling

## Objective

Create an API request with timeout.

Example:

```python
requests.get(
    url,
    timeout=5
)
```

If API does not respond:

```
Request Timeout
```

---

# Exercise 10 - Retry Failed API Requests

## Objective

Create a retry mechanism.

Requirements:

* Retry maximum 3 times
* Wait 2 seconds between attempts

Example:

```
Attempt 1 Failed
Attempt 2 Failed
Attempt 3 Successful
```

---

# 🟠 Advanced API Exercises

---

# Exercise 11 - Environment Variable Authentication

## Objective

Store API tokens securely.

Requirements:

Create environment variable:

```
GITHUB_TOKEN
```

Read using:

```python
os.getenv()
```

---

# Exercise 12 - GitHub API Authentication

## Objective

Use GitHub Personal Access Token.

Display:

* Username
* Email
* Account details

Endpoint:

```
https://api.github.com/user
```

---

# Exercise 13 - Weather Application

## Objective

Build a weather application.

Features:

Input:

```
Enter City:
```

Display:

* Temperature
* Humidity
* Weather condition

Example:

```
City        : Bengaluru
Temperature: 28°C
Humidity    : 60%
Condition   : Clear Sky
```

---

# Exercise 14 - Weather Logger

## Objective

Save weather information into a log file.

Example:

```
weather.log
```

Output:

```
2026-07-31 Bengaluru 28°C
```

---

# Exercise 15 - GitHub Repository Analyzer

## Objective

Create a GitHub analysis tool.

Input:

```
Enter Username:
```

Display:

* Total repositories
* Total stars
* Most popular repository

Example:

```
Repositories: 20
Stars       : 500
Top Repo    : DevOps-Project
```

---

# 🔵 DevOps Automation Exercises

---

# Exercise 16 - Jenkins API Status Checker

## Objective

Connect with Jenkins API.

Display:

* Jenkins status
* Last build information

Example:

```
Jenkins Status: Running
Last Build     : SUCCESS
```

---

# Exercise 17 - Docker Hub Image Checker

## Objective

Retrieve Docker image information.

Display:

* Image name
* Downloads
* Last updated date

Example:

```
Image     : nginx
Downloads : 500M
```

---

# Exercise 18 - Kubernetes API Query

## Objective

Connect with Kubernetes API.

Retrieve:

* Pod information
* Namespace information

Display:

```
Pod:
nginx-pod

Status:
Running
```

---

# Exercise 19 - Prometheus API Query

## Objective

Query Prometheus metrics.

Retrieve:

* CPU usage
* Memory usage
* Node status

Example:

```
Node Status: UP
CPU Usage  : 45%
```

---

# Exercise 20 - Slack Notification Bot

## Objective

Send a notification using Slack webhook.

Message:

```
Deployment Completed Successfully 🚀
```

---

# 🔥 Final Module Project

# DevOps API Automation Dashboard

## Objective

Build a complete API automation dashboard.

The application should collect information from multiple APIs.

---

## Features

### GitHub

Collect:

* Username
* Repository count
* Followers

---

### Jenkins

Collect:

* Build status
* Last deployment

---

### Docker Hub

Collect:

* Image information
* Downloads

---

### Weather API

Collect:

* Temperature
* Weather condition

---

## Example Output

```
================================
 DevOps Automation Dashboard
================================


GitHub

User        : Suraj
Repositories: 15


Jenkins

Build Status: SUCCESS


Docker Hub

Image       : nginx


Weather

Temperature: 28°C


Report Generated Successfully
```

---

# ⭐ Challenge Exercises

## Challenge 1

Create a command-line API tool.

Menu:

```
1. GitHub Information
2. Weather Information
3. Docker Information
4. Exit
```

---

## Challenge 2

Create API monitoring.

Requirements:

* Check APIs every 5 minutes
* Save logs
* Send alert when API fails

---

## Challenge 3

Create a CSV report generator.

Export API data:

```
github_report.csv
```

---

## Challenge 4

Create a JSON backup system.

Save API responses:

```
backup.json
```

---

# 🎯 Interview Practice Questions

### 1. What Python library is used for REST APIs?

Answer:

```
requests
```

---

### 2. What format do REST APIs commonly return?

Answer:

```
JSON
```

---

### 3. How do you send headers in requests?

Answer:

```python
headers={}
```

---

### 4. How do you handle API failures?

Answer:

* Status codes
* Exceptions
* Retry mechanism
* Logging

---

### 5. Why should secrets not be stored in code?

Answer:

To prevent credential exposure.

---

### 6. How do you securely store API tokens?

Answer:

* Environment variables
* Secret managers
* Vault

---

# 📌 Module 4 Skills Checklist

After completing these exercises, students should know:

✅ REST APIs
✅ HTTP Methods
✅ GET/POST/PUT/DELETE
✅ Requests Library
✅ JSON Parsing
✅ Authentication
✅ API Tokens
✅ GitHub Automation
✅ Weather API Integration
✅ DevOps API Automation
✅ Error Handling
✅ Retry Mechanisms
✅ Secure Secret Management

---

# 🎉 Module 4 Completed

Next Step:

# Module 5 - AWS Automation With Python (Boto3)

Topics:

* AWS SDK
* IAM Authentication
* EC2 Automation
* S3 Automation
* CloudWatch Automation
* Infrastructure Automation

```
```
