# 📘 01 - Introduction to APIs

## 📖 What is an API?

**API** stands for **Application Programming Interface**.

An API is a set of rules that allows two software applications to communicate with each other.

Think of an API as a **messenger**:

* You send a request.
* The API delivers the request to another application.
* That application processes the request.
* The API returns the response.

Without APIs, modern applications would not be able to exchange data efficiently.

---

# 🎯 Why Do We Need APIs?

Imagine you're using a weather application on your phone.

When you open the app:

* The app does **not** know today's weather.
* It sends a request to a weather service.
* The weather service sends back the latest weather information.
* The app displays the result.

This communication happens through an API.

The same idea applies to:

* GitHub
* AWS
* Docker Hub
* Kubernetes
* Jenkins
* Payment gateways
* Social media platforms

---

# 🍽️ Real-Life Analogy

Imagine you're sitting in a restaurant.

### You (Client)

You want food.

↓

### Waiter (API)

The waiter takes your order.

↓

### Kitchen (Server)

The kitchen prepares the food.

↓

### Waiter (API)

The waiter brings the food back.

↓

### You (Client)

Receive the food.

The waiter acts as the communication bridge between you and the kitchen.

Similarly:

* **Client** → Sends a request
* **API** → Transfers the request
* **Server** → Processes it
* **API** → Returns the response
* **Client** → Displays the result

---

# 🖥️ Client and Server

## Client

A client is the application that requests data.

Examples:

* Web Browser
* Mobile App
* Python Script
* Postman
* VS Code Extension

---

## Server

A server stores data and processes requests.

Examples:

* GitHub Server
* AWS Server
* Google Server
* Banking Server
* Weather Service

---

# 🔄 Request and Response

Every API works using two main steps.

## Step 1 — Request

The client asks for something.

Example:

```text id="jv2p4s"
Give me today's weather.
```

---

## Step 2 — Response

The server sends the requested data.

Example:

```json id="y8m3dw"
{
    "city": "Bengaluru",
    "temperature": 28,
    "condition": "Cloudy"
}
```

This response is usually returned in **JSON** format.

---

# 🌍 Where Are APIs Used?

APIs are everywhere in modern software.

Examples:

| Application      | API Usage                       |
| ---------------- | ------------------------------- |
| Weather Apps     | Weather information             |
| Google Maps      | Maps and directions             |
| Payment Gateways | Online payments                 |
| Banking Apps     | Account information             |
| Social Media     | Posts, comments, likes          |
| GitHub           | Repository information          |
| AWS              | Cloud infrastructure management |
| Kubernetes       | Cluster management              |
| Docker Hub       | Image information               |

---

# ☁️ APIs in DevOps

DevOps engineers use APIs every day.

Examples:

### GitHub API

* List repositories
* Create repositories
* Read commits
* Manage issues

---

### AWS API

* Launch EC2 instances
* Create S3 buckets
* Manage IAM users
* Monitor CloudWatch metrics

---

### Kubernetes API

* Create Pods
* Delete Deployments
* Scale Applications
* View Cluster Information

---

### Jenkins API

* Trigger builds
* Check build status
* Download artifacts

---

# 📡 How API Communication Works

```text id="q4h7zb"
Python Script
      │
      │ Request
      ▼
 REST API
      │
      │
      ▼
 Server
      │
      │ Response
      ▼
Python Script
```

---

# 📦 API Response Format

Most APIs return data in **JSON**.

Example:

```json id="w3x6an"
{
    "name": "Suraj",
    "role": "DevOps Engineer",
    "country": "India"
}
```

Python can easily convert this JSON into a dictionary.

---

# 🔍 Public vs Private APIs

## Public APIs

Anyone can use them.

Examples:

* Random Joke API
* Public Weather APIs
* Public GitHub endpoints

---

## Private APIs

Require authentication.

Examples:

* AWS API
* Azure API
* GitHub API (private repositories)
* Banking APIs

---

# 🌐 REST API

The most common type of API is a **REST API**.

REST stands for:

**Representational State Transfer**

REST APIs use HTTP methods such as:

* GET
* POST
* PUT
* DELETE

You'll learn these methods in the next chapters.

---

# 🧩 API Endpoint

An **endpoint** is the specific URL where an API can be accessed.

Example:

```text id="e6k1cm"
https://api.example.com/users
```

Different endpoints perform different tasks.

Examples:

```text id="i2t8vl"
GET /users
```

Retrieve all users.

```text id="r5q9hs"
POST /users
```

Create a new user.

```text id="n7m4wp"
DELETE /users/10
```

Delete user with ID 10.

---

# ☁️ DevOps Example 1 - GitHub API

A Python script requests:

```text id="v1c7pf"
List my repositories.
```

GitHub returns repository information in JSON format.

---

# ☁️ DevOps Example 2 - AWS API

A script sends:

```text id="m9b2xt"
Create a new EC2 instance.
```

AWS launches a virtual machine.

---

# ☁️ DevOps Example 3 - Kubernetes API

A deployment tool sends:

```text id="z4n6rw"
Create 3 Pods.
```

The Kubernetes API creates the requested Pods.

---

# ☁️ DevOps Example 4 - Weather API

A Python application requests:

```text id="a8p5du"
Current weather in Bengaluru.
```

The API returns:

* Temperature
* Humidity
* Wind Speed
* Weather Condition

---

# ⚠️ Common Beginner Mistakes

## Thinking an API Is a Database

An API is **not** a database.

An API is a communication layer that allows applications to exchange data.

---

## Thinking APIs Return Only JSON

Although JSON is the most common format, APIs may also return:

* XML
* HTML
* Plain Text
* Images
* PDF files

---

## Confusing Website URLs with API Endpoints

Website:

```text id="d5u8kx"
https://github.com
```

API:

```text id="b2j9fq"
https://api.github.com
```

API endpoints are designed for applications, not for human browsing.

---

## Assuming Every API Is Free

Some APIs are free, while others require:

* API Keys
* User Accounts
* Paid Plans
* Rate Limits

Always read the API documentation before using it.

---

# 🧪 Practice Exercises

### Exercise 1

Define an API in your own words.

---

### Exercise 2

Explain the difference between a client and a server.

---

### Exercise 3

Give five examples of applications that use APIs.

---

### Exercise 4

Explain the restaurant analogy for APIs.

---

### Exercise 5

What is an API endpoint?

Provide an example.

---

### Exercise 6

List four DevOps tools that expose APIs.

---

### Exercise 7

Explain the difference between public and private APIs.

---

# 🎯 Interview Questions

### 1. What does API stand for?

Application Programming Interface.

---

### 2. What is an API?

An API is a set of rules that allows software applications to communicate with each other.

---

### 3. What is the difference between a client and a server?

* A client sends requests.
* A server processes requests and returns responses.

---

### 4. What is a REST API?

A REST API is a web API that uses HTTP methods such as GET, POST, PUT, and DELETE to communicate between applications.

---

### 5. What is an API endpoint?

An endpoint is the URL where a specific API resource can be accessed.

---

### 6. Name four companies or platforms that provide APIs.

* GitHub
* AWS
* Google
* Docker Hub

---

### 7. Why are APIs important in DevOps?

APIs allow DevOps engineers to automate cloud infrastructure, CI/CD pipelines, monitoring, deployments, and integrations between tools.

---

# 📌 Key Takeaways

* API stands for Application Programming Interface.
* APIs allow software applications to communicate.
* Clients send requests.
* Servers process requests and return responses.
* Most modern APIs return JSON.
* REST APIs are the most common type of API.
* APIs are essential for cloud computing, DevOps, and modern application development.

---

## ⏭️ Next Chapter

In the next lesson, you'll learn **HTTP Basics**, including:

* HTTP vs HTTPS
* URLs
* Headers
* Status Codes
* Query Parameters
* Request Body

These concepts form the foundation for working with REST APIs using Python.
