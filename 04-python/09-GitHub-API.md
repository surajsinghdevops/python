# 🐙 09 - GitHub API

## 📖 Introduction

GitHub is one of the most widely used platforms for:

* Source code management
* Version control
* CI/CD pipelines
* Open-source collaboration
* DevOps workflows

GitHub provides a powerful REST API that allows developers and DevOps engineers to automate GitHub operations using Python.

With the GitHub API, you can:

* Get user information
* List repositories
* Search repositories
* Create issues
* Manage organizations
* Automate GitHub workflows

---

# 🎯 Why Learn GitHub API?

DevOps engineers use GitHub APIs for automation tasks such as:

* Repository management
* CI/CD integrations
* Release automation
* Developer reporting
* Security automation
* Monitoring repositories

Examples:

* Automatically create repositories
* Check repository activity
* Generate reports
* Trigger workflows

---

# 🌐 GitHub API Documentation

GitHub provides REST API endpoints.

Base URL:

```text id="z5y9pa"
https://api.github.com
```

Example endpoint:

```text id="f4m2nx"
https://api.github.com/users/octocat
```

---

# 📦 Installing Requests

We use Python's `requests` library.

Install:

```bash id="j6k8vm"
pip install requests
```

Import:

```python id="w7n4qd"
import requests
```

---

# 🔍 Getting GitHub User Information

## API Endpoint

```text id="r2v8cm"
GET /users/{username}
```

Example:

```text id="h8q4sa"
https://api.github.com/users/octocat
```

---

## Python Example

```python id="b5t9kx"
import requests

username = "octocat"

url = f"https://api.github.com/users/{username}"

response = requests.get(url)

user = response.json()

print("Username:", user["login"])
print("Name:", user["name"])
print("Followers:", user["followers"])
print("Repositories:", user["public_repos"])
```

---

# 📊 Understanding GitHub Response

Example JSON:

```json id="m4p8cy"
{
    "login": "octocat",
    "name": "The Octocat",
    "followers": 100,
    "public_repos": 8
}
```

Python:

```python id="k7m2vz"
user["login"]
user["followers"]
user["public_repos"]
```

---

# 📚 Listing User Repositories

## API Endpoint

```text id="p8y3nx"
GET /users/{username}/repos
```

---

## Python Example

```python id="x3v6ra"
import requests

username = "octocat"

url = f"https://api.github.com/users/{username}/repos"

response = requests.get(url)

repositories = response.json()

for repo in repositories:
    print(repo["name"])
```

---

# 🌳 Display Repository Details

```python id="u8c4mw"
import requests

username = "octocat"

url = f"https://api.github.com/users/{username}/repos"

repos = requests.get(url).json()

for repo in repos:

    print("----------------")
    print("Name:", repo["name"])
    print("Language:", repo["language"])
    print("Stars:", repo["stargazers_count"])
    print("URL:", repo["html_url"])
```

---

# 🔐 GitHub Authentication

Public APIs have limits.

Authentication provides:

* Higher API limits
* Access to private repositories
* Permission-based operations

GitHub uses:

* Personal Access Tokens (PAT)

Header:

```text id="s4x7pq"
Authorization: Bearer TOKEN
```

---

# 🔑 Using GitHub Token

```python id="d6q9rm"
import requests

token = "YOUR_GITHUB_TOKEN"

headers = {
    "Authorization": f"Bearer {token}"
}

response = requests.get(
    "https://api.github.com/user",
    headers=headers
)

print(response.json())
```

---

# 🔒 Using Environment Variables

Never store tokens directly in code.

Bad:

```python id="r9t5mw"
token = "ghp_xxxxxxxxx"
```

---

Better:

Linux:

```bash id="v6k8dp"
export GITHUB_TOKEN="your_token"
```

Python:

```python id="n3m7qa"
import os
import requests

token = os.getenv("GITHUB_TOKEN")

headers = {
    "Authorization": f"Bearer {token}"
}

response = requests.get(
    "https://api.github.com/user",
    headers=headers
)

print(response.json())
```

---

# 🐞 Checking API Status

```python id="c5v9hx"
import requests

response = requests.get(
    "https://api.github.com/users/octocat"
)

if response.status_code == 200:
    print("Success")

elif response.status_code == 404:
    print("User Not Found")

else:
    print("Something went wrong")
```

---

# 🚀 GitHub API Automation Examples

## Example 1 - Search GitHub User

```python id="p4k8rz"
import requests

username = input("Enter GitHub Username: ")

url = f"https://api.github.com/users/{username}"

response = requests.get(url)

if response.status_code == 200:

    data = response.json()

    print("User:", data["login"])
    print("Repositories:", data["public_repos"])

else:
    print("User not found")
```

---

# Example 2 - Repository Report Generator

```python id="z8x3km"
import requests

username = "octocat"

url = f"https://api.github.com/users/{username}/repos"

repos = requests.get(url).json()

with open("github_report.txt", "w") as file:

    for repo in repos:
        file.write(repo["name"] + "\n")

print("Report Generated")
```

---

# Example 3 - Count Total Stars

```python id="n6r2yp"
import requests

username = "octocat"

url = f"https://api.github.com/users/{username}/repos"

repos = requests.get(url).json()

total_stars = 0

for repo in repos:
    total_stars += repo["stargazers_count"]

print("Total Stars:", total_stars)
```

---

# ☁️ DevOps Use Cases

## CI/CD Automation

GitHub API can:

* Trigger workflows
* Check build status
* Manage releases

---

## Security Automation

Scripts can:

* Scan repositories
* Check permissions
* Monitor changes

---

## Reporting

Generate:

* Repository reports
* Developer activity reports
* Contribution reports

---

# ⚠️ Common Beginner Mistakes

## Hardcoding Tokens

Never do:

```python id="g7m2va"
token="secret"
```

Use environment variables.

---

## Ignoring API Limits

GitHub limits unauthenticated requests.

Use authentication for production scripts.

---

## Not Checking Status Codes

Always handle:

* 200 Success
* 401 Unauthorized
* 403 Forbidden
* 404 Not Found

---

## Forgetting Pagination

Large accounts may have hundreds of repositories.

GitHub returns data in pages.

Example:

```text id="q4z8na"
?page=2
```

---

# 🧪 Practice Exercises

### Exercise 1

Get GitHub user information.

Display:

* Username
* Followers
* Repository count

---

### Exercise 2

List all repositories of a GitHub user.

---

### Exercise 3

Display:

* Repository name
* Language
* Stars

---

### Exercise 4

Create a text report containing repository names.

---

### Exercise 5

Calculate total stars from all repositories.

---

### Exercise 6

Use a GitHub token from an environment variable.

---

### Exercise 7

Handle invalid usernames.

---

# 🚀 Mini Project - GitHub Profile Analyzer

## 🎯 Objective

Create a Python application that analyzes a GitHub profile.

Features:

* Accept username from user
* Fetch profile information
* Display account details
* List repositories
* Calculate total stars
* Generate report file

Example:

```text id="w5m7cx"
Enter Username: octocat

GitHub Report

Username: octocat
Repositories: 8
Followers: 500

Repositories:

1. Hello-World
2. Test-Project

Report saved successfully!
```

---

# 🎯 Interview Questions

### 1. What is GitHub API?

GitHub API is a REST API that allows applications to interact with GitHub programmatically.

---

### 2. What is the GitHub API base URL?

```text id="x7c3mv"
https://api.github.com
```

---

### 3. How do you authenticate with GitHub API?

Using a Personal Access Token sent through the Authorization header.

---

### 4. Why use GitHub API in DevOps?

To automate repository management, CI/CD workflows, reporting, and integrations.

---

### 5. What library is commonly used in Python for GitHub API calls?

The `requests` library.

---

### 6. What happens if the GitHub API returns 404?

The requested user or resource does not exist.

---

# 📌 Key Takeaways

* GitHub provides REST APIs for automation.
* Python can interact with GitHub using `requests`.
* User and repository information can be retrieved using API endpoints.
* Authentication uses Personal Access Tokens.
* Never expose tokens in source code.
* GitHub API is widely used in DevOps automation.

---

## ⏭️ Next Chapter

In the next lesson, you'll learn **Weather API**, where you'll build another practical API project by retrieving live weather information using Python.
