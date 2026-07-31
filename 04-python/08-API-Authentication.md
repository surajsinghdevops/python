# 🔐 08 - API Authentication

## 📖 Introduction

In previous chapters, we worked with public APIs that did not require authentication.

Example:

```text
GitHub Public API
Weather API
Random User API
```

However, real-world APIs usually contain sensitive data and require authentication.

Examples:

* AWS API
* GitHub Private Repository API
* Jenkins API
* Kubernetes API
* Docker Hub API
* Cloud Provider APIs

Authentication verifies:

* Who you are
* What permissions you have
* What actions you are allowed to perform

---

# 🎯 Why Do APIs Need Authentication?

Imagine an AWS API that can create EC2 instances.

Without authentication:

Anyone could:

* Create servers
* Delete resources
* Access private data

Authentication protects APIs from unauthorized access.

---

# 🔑 Common API Authentication Methods

The most common authentication methods are:

1. API Keys
2. Bearer Tokens
3. Basic Authentication
4. OAuth 2.0
5. JWT Tokens

---

# 1️⃣ API Key Authentication

## 📖 What is an API Key?

An API key is a unique secret value provided by an API provider.

It identifies your application.

Example:

```text
API_KEY = abc123xyz789
```

The client sends this key with every request.

---

# 📤 Sending API Key in Headers

Example:

```python
import requests

url = "https://api.example.com/data"

headers = {
    "X-API-Key": "YOUR_API_KEY"
}

response = requests.get(
    url,
    headers=headers
)

print(response.json())
```

---

# 📋 API Key in Query Parameters

Some APIs accept keys through URLs.

Example:

```text
https://api.example.com/weather?apikey=YOUR_KEY
```

Python:

```python
import requests

params = {
    "apikey": "YOUR_API_KEY",
    "city": "Bengaluru"
}

response = requests.get(
    "https://api.example.com/weather",
    params=params
)

print(response.json())
```

---

# ⚠️ Why Should API Keys Be Protected?

Never expose API keys publicly.

Avoid:

```python
api_key = "123456789"
```

inside your GitHub repository.

Attackers can use your key and consume your resources.

---

# ✅ Better Approach - Environment Variables

Store secrets outside your code.

Example:

```bash
export API_KEY="mysecretkey"
```

Python:

```python
import os

api_key = os.getenv("API_KEY")

print(api_key)
```

---

# 2️⃣ Bearer Token Authentication

## 📖 What is a Bearer Token?

A bearer token is a security token sent with API requests.

It is commonly used with:

* GitHub API
* Kubernetes API
* Cloud APIs

Format:

```text
Authorization: Bearer TOKEN_VALUE
```

---

# 📤 Sending Bearer Token

```python
import requests

url = "https://api.example.com/users"

headers = {
    "Authorization": "Bearer YOUR_TOKEN"
}

response = requests.get(
    url,
    headers=headers
)

print(response.json())
```

---

# ☁️ Example - GitHub API Authentication

Without authentication:

```python
import requests

response = requests.get(
    "https://api.github.com/user"
)

print(response.status_code)
```

Response:

```text
401 Unauthorized
```

---

With token:

```python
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

# 3️⃣ Basic Authentication

Basic authentication sends:

* Username
* Password

Example:

```python
import requests

response = requests.get(
    "https://api.example.com",
    auth=("username", "password")
)

print(response.status_code)
```

---

# ⚠️ Is Basic Authentication Secure?

Basic authentication should only be used with HTTPS.

The username and password are encoded, not encrypted.

Modern APIs usually prefer:

* Tokens
* OAuth
* API Keys

---

# 4️⃣ OAuth Authentication

## 📖 What is OAuth?

OAuth allows applications to access resources without sharing passwords.

Examples:

* Login with Google
* Login with GitHub
* Third-party applications

Flow:

```text
User
 |
 |
Application
 |
 |
Authorization Server
 |
 |
Access Token
 |
 |
API Access
```

---

# 5️⃣ JWT Authentication

JWT stands for:

**JSON Web Token**

A JWT token contains:

* User information
* Permissions
* Expiration time

Format:

```text
xxxxx.yyyyy.zzzzz
```

Commonly used in:

* Web applications
* Microservices
* Cloud platforms

---

# 🔐 Authorization Header

Most token-based authentication uses headers.

Example:

```python
headers = {
    "Authorization": "Bearer TOKEN"
}
```

Complete request:

```python
import requests

headers = {
    "Authorization": "Bearer abc123"
}

response = requests.get(
    "https://api.example.com/data",
    headers=headers
)

print(response.status_code)
```

---

# ☁️ DevOps Example 1 - AWS Authentication

AWS APIs use:

* Access Key ID
* Secret Access Key
* IAM Permissions

Example:

```text
AWS_ACCESS_KEY_ID
AWS_SECRET_ACCESS_KEY
```

Python uses these credentials through:

* AWS CLI configuration
* Environment variables
* IAM Roles

Later we will learn this using **Boto3**.

---

# ☁️ DevOps Example 2 - Kubernetes API Authentication

Kubernetes uses:

* Service Account Tokens
* Certificates
* kubeconfig files

Example:

```text
Authorization: Bearer Kubernetes_Token
```

---

# ☁️ DevOps Example 3 - Jenkins API Token

Jenkins supports API tokens.

Example:

```python
import requests

response = requests.get(
    "http://jenkins-server/job/demo/api/json",
    auth=("username", "API_TOKEN")
)

print(response.json())
```

---

# 🔒 Managing Secrets in DevOps

Never store secrets directly in code.

Bad:

```python
password = "Admin@123"
token = "abc123"
```

---

Better approaches:

## Environment Variables

```bash
export TOKEN=mytoken
```

---

## Secret Managers

Examples:

* AWS Secrets Manager
* HashiCorp Vault
* Kubernetes Secrets
* Azure Key Vault

---

# ⚠️ Common Beginner Mistakes

## Hardcoding API Keys

Bad:

```python
api_key="123456"
```

Anyone with access to the code can see it.

---

## Uploading Secrets to GitHub

Never commit:

* API keys
* Passwords
* Tokens
* AWS credentials

---

## Forgetting Authorization Headers

Incorrect:

```python
requests.get(url)
```

Correct:

```python
requests.get(
    url,
    headers=headers
)
```

---

## Using Expired Tokens

Tokens may expire.

Always handle:

* 401 Unauthorized
* Token refresh
* Authentication failures

---

# 🧪 Practice Exercises

### Exercise 1

Create a request with a custom API key header.

---

### Exercise 2

Send a bearer token using the Authorization header.

---

### Exercise 3

Read an API key from an environment variable.

---

### Exercise 4

Explain why API keys should not be stored in GitHub.

---

### Exercise 5

Create a Python script that handles a 401 Unauthorized response.

---

### Exercise 6

Explain the difference between API keys and bearer tokens.

---

# 🚀 Mini Project - Secure API Client

## 🎯 Objective

Build a Python API client that:

* Reads an API token from an environment variable.
* Sends an authenticated request.
* Checks the response status.
* Handles authentication failures.

Example:

```text
Enter API Token:

Connecting...

Authentication Successful ✅

User Details:
Name: Suraj
Role: DevOps Engineer
```

---

# 🎯 Interview Questions

### 1. Why do APIs require authentication?

To verify users and prevent unauthorized access.

---

### 2. What is an API key?

A unique identifier used to authenticate an application.

---

### 3. What is a bearer token?

A token sent in the Authorization header to access protected resources.

---

### 4. Where should API keys be stored?

They should be stored securely using:

* Environment variables
* Secret managers
* Vault systems

---

### 5. What HTTP status code indicates authentication failure?

**401 Unauthorized**

---

### 6. What is OAuth?

OAuth is an authorization framework that allows applications to access resources without sharing passwords.

---

### 7. Why should secrets not be committed to GitHub?

Because anyone with access to the repository may misuse them.

---

# 📌 Key Takeaways

* Authentication protects APIs from unauthorized access.
* API keys identify applications.
* Bearer tokens provide secure access.
* Use Authorization headers for tokens.
* Never hardcode secrets.
* Store credentials using environment variables or secret managers.
* DevOps tools heavily depend on authenticated APIs.

---

## ⏭️ Next Chapter

In the next lesson, you'll learn **GitHub API**, where you'll use authentication concepts to automate GitHub operations such as:

* Reading user information
* Listing repositories
* Creating automation scripts
* Working with GitHub data using Python
