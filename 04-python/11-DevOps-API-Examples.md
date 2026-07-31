# 🚀 11 - DevOps API Examples

## 📖 Introduction

Modern DevOps is built around automation.

Almost every DevOps tool provides an API that allows engineers to automate tasks.

Examples:

* GitHub API
* AWS API
* Jenkins API
* Docker Hub API
* Kubernetes API
* Monitoring APIs

Python is commonly used to interact with these APIs.

The basic workflow is:

```
Python Script
      |
      |
 HTTP Request
      |
      |
 DevOps Tool API
      |
      |
 JSON Response
      |
      |
 Automation Action
```

---

# 🎯 Why APIs Matter in DevOps?

Without APIs, engineers would manually perform tasks.

With APIs, we can automate:

* Creating resources
* Checking status
* Triggering deployments
* Collecting reports
* Monitoring systems
* Managing infrastructure

---

# 1️⃣ GitHub API Automation

## 📖 Use Case

DevOps engineers use GitHub APIs for:

* Repository management
* CI/CD automation
* Developer reports
* Release management

---

## Example - List GitHub Repositories

```python
import requests


username = "octocat"


url = f"https://api.github.com/users/{username}/repos"


response = requests.get(url)


repos = response.json()


for repo in repos:

    print(repo["name"])
```

---

## DevOps Applications

Using GitHub API, we can:

✅ Create repositories
✅ Check pull requests
✅ Monitor commits
✅ Trigger workflows
✅ Generate reports

---

# 2️⃣ Jenkins API Automation

## 📖 Use Case

Jenkins provides APIs for:

* Build triggering
* Job status checking
* Build reports

---

## Example - Get Jenkins Job Information

```python
import requests


url = "http://jenkins-server/job/demo/api/json"


response = requests.get(
    url,
    auth=(
        "username",
        "API_TOKEN"
    )
)


data = response.json()


print(data["name"])
```

---

## Trigger Jenkins Build

```python
import requests


url = (
"http://jenkins-server/job/demo/build"
)


response = requests.post(
    url,
    auth=(
        "username",
        "API_TOKEN"
    )
)


print(response.status_code)
```

---

## DevOps Applications

Using Jenkins API:

✅ Trigger builds
✅ Check pipeline status
✅ Automate deployments
✅ Generate build reports

---

# 3️⃣ Docker Hub API

## 📖 Use Case

Docker Hub APIs allow automation of:

* Image information
* Repository details
* Image statistics

---

## Example - Get Docker Image Information

```python
import requests


image = "nginx"


url = (
f"https://hub.docker.com/v2/repositories/library/{image}"
)


response = requests.get(url)


data = response.json()


print("Image:",
      data["name"])

print("Downloads:",
      data["pull_count"])
```

---

## DevOps Applications

Docker APIs can help:

✅ Check image versions
✅ Monitor images
✅ Automate image workflows

---

# 4️⃣ Kubernetes API

## 📖 Use Case

Kubernetes provides APIs for managing cluster resources.

Everything in Kubernetes happens through API Server.

Examples:

* Pods
* Deployments
* Services
* ConfigMaps

---

## Kubernetes API Architecture

```
kubectl
   |
   |
Kubernetes API Server
   |
   |
etcd Database
```

---

## Example - Kubernetes API Request

```python
import requests


url = (
"https://kubernetes-api-server/api/v1/pods"
)


headers = {

"Authorization":
"Bearer TOKEN"

}


response = requests.get(
    url,
    headers=headers
)


print(response.json())
```

---

## DevOps Applications

Kubernetes API allows:

✅ Creating pods
✅ Updating deployments
✅ Checking cluster status
✅ Automating operations

---

# 5️⃣ AWS API Automation

## 📖 Use Case

AWS provides APIs for every service:

Examples:

* EC2
* S3
* IAM
* Lambda
* EKS

Python commonly uses:

```
Boto3 Library
```

---

## Example - List EC2 Instances

```python
import boto3


ec2 = boto3.client(
    "ec2"
)


response = ec2.describe_instances()


print(response)
```

---

## DevOps Applications

AWS APIs allow:

✅ Creating servers
✅ Managing storage
✅ Automating backups
✅ Monitoring resources
✅ Infrastructure automation

---

# 6️⃣ Monitoring API Example

Monitoring tools provide APIs.

Examples:

* Prometheus
* Grafana
* Datadog
* New Relic

---

## Example - Prometheus Query API

```python
import requests


url = (
"http://localhost:9090/api/v1/query"
)


params = {

"query":
"up"

}


response = requests.get(
    url,
    params=params
)


data = response.json()


print(data)
```

---

## DevOps Applications

Monitoring APIs help:

✅ Collect metrics
✅ Create alerts
✅ Generate reports
✅ Automate incident response

---

# 7️⃣ Slack Notification API

## 📖 Use Case

DevOps teams use Slack APIs for:

* Deployment notifications
* Build alerts
* Monitoring messages

---

## Example

```python
import requests


webhook = (
"https://hooks.slack.com/services/TOKEN"
)


message = {

"text":
"Deployment Completed Successfully"

}


response = requests.post(
    webhook,
    json=message
)


print(response.status_code)
```

---

# 🔐 API Security Best Practices

## Never Store Secrets in Code

Bad:

```python
token="abc123"
```

---

Better:

Environment Variables:

```python
import os

token = os.getenv(
    "API_TOKEN"
)
```

---

## Use:

* Environment variables
* Secret managers
* IAM roles
* Vault
* Kubernetes Secrets

---

# ⚠️ Common DevOps API Mistakes

## Ignoring Authentication

Production APIs usually require:

* Tokens
* API keys
* IAM permissions

---

## Not Handling Errors

Always check:

```python
response.status_code
```

---

## No Timeout

Avoid:

```python
requests.get(url)
```

Use:

```python
requests.get(
    url,
    timeout=5
)
```

---

## Exposing Credentials

Never upload:

* AWS keys
* GitHub tokens
* Passwords

to GitHub.

---

# 🧪 Practice Exercises

### Exercise 1

Create a GitHub repository information script.

Display:

* Repository name
* Stars
* Language

---

### Exercise 2

Create a Jenkins job status checker.

---

### Exercise 3

Retrieve Docker Hub image information.

---

### Exercise 4

Query Prometheus metrics using Python.

---

### Exercise 5

Send a Slack notification after script execution.

---

### Exercise 6

Store API credentials using environment variables.

---

# 🚀 Final Module Project

# DevOps Automation Dashboard

## 🎯 Objective

Build a Python application that collects information from multiple DevOps APIs.

Features:

### GitHub

* User information
* Repository count

### Jenkins

* Build status

### Docker Hub

* Image information

### System

* Generate final report

---

Example Output:

```
================================
 DevOps Automation Dashboard
================================


GitHub Status

User       : Suraj
Repos      : 15


Jenkins Status

Build      : SUCCESS


Docker Image

Name       : nginx
Downloads  : 500M


Report Generated Successfully
```

---

# 🎯 Interview Questions

### 1. Why are APIs important in DevOps?

Because they allow automation of tools and infrastructure.

---

### 2. Which Python library is commonly used for REST APIs?

```
requests
```

---

### 3. What format do most APIs return?

JSON.

---

### 4. How does Kubernetes communicate internally?

Through the Kubernetes API Server.

---

### 5. Which Python library is used for AWS automation?

```
boto3
```

---

### 6. Why should secrets not be stored in code?

Because attackers can misuse exposed credentials.

---

### 7. Name some DevOps tools with APIs.

* GitHub
* Jenkins
* AWS
* Kubernetes
* Docker Hub
* Prometheus

---

# 📌 Key Takeaways

* DevOps tools are API-driven.
* Python can automate almost every DevOps platform.
* REST APIs use HTTP methods:

  * GET
  * POST
  * PUT
  * DELETE
* JSON is the standard data format.
* Authentication is required for production systems.
* API automation is a core DevOps skill.

---

# 🎉 Module 4 Completed!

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
✅ DevOps API Automation

---

## ⏭️ Next Module

**Module 5: AWS Automation with Python (Boto3)**

Topics:

* AWS SDK Introduction
* IAM Authentication
* EC2 Automation
* S3 Automation
* CloudWatch Automation
* AWS Resource Management
