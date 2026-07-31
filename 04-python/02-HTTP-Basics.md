# 📘 02 - HTTP Basics

## 📖 What is HTTP?

**HTTP (HyperText Transfer Protocol)** is the protocol used for communication between a **client** and a **server** on the web.

Whenever you open a website, use a mobile app, or send an API request, HTTP is used to exchange information.

Example:

```text
Browser  ─────────►  Web Server
          HTTP Request

Browser  ◄─────────  Web Server
          HTTP Response
```

---

# 🎯 Why Do We Need HTTP?

HTTP defines **how data is requested and transferred** over the internet.

Without HTTP:

* Websites wouldn't load.
* APIs couldn't communicate.
* Web applications wouldn't work.
* Cloud services couldn't exchange information.

---

# 🔒 HTTP vs HTTPS

## HTTP

* Data is sent as plain text.
* Less secure.
* Can be intercepted.

Example:

```text
http://example.com
```

---

## HTTPS

HTTPS stands for **HyperText Transfer Protocol Secure**.

It encrypts the communication between the client and the server using **SSL/TLS**.

Example:

```text
https://example.com
```

### Benefits of HTTPS

* Encrypts data
* Protects passwords
* Protects payment information
* Prevents data tampering
* Builds user trust

Today, almost all public websites and APIs use HTTPS.

---

# 🌐 What is a URL?

A **URL (Uniform Resource Locator)** is the address of a resource on the internet.

Example:

```text
https://api.github.com/users/octocat
```

### URL Breakdown

```text
https://api.github.com/users/octocat
│      │              │
│      │              └── Resource Path
│      └──────────────── Domain Name
└─────────────────────── Protocol
```

---

# 📡 HTTP Request

An HTTP request is sent by the client to the server.

It contains information such as:

* HTTP Method
* URL
* Headers
* Query Parameters
* Request Body (optional)

Example:

```text
GET https://api.github.com/users/octocat
```

---

# 📥 HTTP Response

After receiving the request, the server returns a response.

A response usually contains:

* Status Code
* Headers
* Response Body

Example:

```json
{
    "login": "octocat",
    "public_repos": 8
}
```

---

# 🛠️ HTTP Methods

HTTP methods describe the action the client wants to perform.

| Method | Purpose              |
| ------ | -------------------- |
| GET    | Retrieve data        |
| POST   | Create new data      |
| PUT    | Update existing data |
| DELETE | Delete data          |

---

## GET

Used to retrieve information.

Example:

```text
GET /users
```

Returns a list of users.

---

## POST

Used to create new data.

Example:

```text
POST /users
```

Creates a new user.

---

## PUT

Used to update existing data.

Example:

```text
PUT /users/5
```

Updates user with ID 5.

---

## DELETE

Used to delete data.

Example:

```text
DELETE /users/5
```

Deletes user with ID 5.

---

# 📋 HTTP Headers

Headers provide additional information about the request or response.

Common headers include:

| Header        | Purpose                |
| ------------- | ---------------------- |
| Content-Type  | Data format            |
| Authorization | Authentication         |
| Accept        | Expected response type |
| User-Agent    | Client information     |

Example:

```text
Authorization: Bearer abc123xyz
```

---

# 🔑 Content-Type

The **Content-Type** header tells the server what type of data is being sent.

Common values:

```text
application/json
```

```text
text/plain
```

```text
multipart/form-data
```

Most REST APIs use:

```text
application/json
```

---

# 🔍 Query Parameters

Query parameters send additional information in the URL.

Example:

```text
https://api.example.com/users?page=2&limit=10
```

Here:

* `page=2`
* `limit=10`

These values help filter or control the returned data.

---

# 📦 Request Body

Some requests send data to the server.

Example JSON Body:

```json
{
    "name": "Suraj",
    "role": "DevOps Engineer"
}
```

The request body is commonly used with:

* POST
* PUT

---

# 📄 Response Body

The response body contains the data returned by the server.

Example:

```json
{
    "id": 101,
    "name": "Suraj",
    "course": "Python"
}
```

---

# 📊 HTTP Status Codes

Status codes indicate the result of the request.

| Code | Meaning               |
| ---- | --------------------- |
| 200  | OK                    |
| 201  | Created               |
| 204  | No Content            |
| 400  | Bad Request           |
| 401  | Unauthorized          |
| 403  | Forbidden             |
| 404  | Not Found             |
| 500  | Internal Server Error |

---

## 200 OK

The request was successful.

---

## 201 Created

A new resource was created successfully.

---

## 204 No Content

The request succeeded, but there is no response body.

---

## 400 Bad Request

The request contains invalid data.

---

## 401 Unauthorized

Authentication is required or invalid.

---

## 403 Forbidden

The server understood the request but refuses to allow it.

---

## 404 Not Found

The requested resource does not exist.

---

## 500 Internal Server Error

The server encountered an unexpected error.

---

# ☁️ DevOps Example 1 - GitHub API

Request:

```text
GET https://api.github.com/users/octocat
```

Response:

```text
200 OK
```

Returns GitHub user information.

---

# ☁️ DevOps Example 2 - AWS API

Request:

```text
POST /create-instance
```

Response:

```text
201 Created
```

A new EC2 instance is created.

---

# ☁️ DevOps Example 3 - Kubernetes API

Request:

```text
DELETE /api/v1/pods/web01
```

Response:

```text
200 OK
```

The Pod is deleted successfully.

---

# ☁️ DevOps Example 4 - Authentication Failure

Request:

```text
GET /private-repository
```

Without a valid token:

```text
401 Unauthorized
```

---

# ⚠️ Common Beginner Mistakes

## Confusing HTTP with HTTPS

HTTP is **not encrypted**.

Always use HTTPS when available.

---

## Memorizing Status Codes Without Understanding Them

Don't just memorize the numbers.

Understand what they represent.

For example:

* 404 → Resource not found.
* 401 → Authentication failed.
* 500 → Server-side error.

---

## Sending Sensitive Data Through the URL

Avoid:

```text
https://example.com/login?password=admin123
```

Sensitive data should be sent securely in the request body over HTTPS.

---

## Ignoring Status Codes

Always check whether the request succeeded before using the response data.

---

# 🧪 Practice Exercises

### Exercise 1

What is HTTP?

---

### Exercise 2

Explain the difference between HTTP and HTTPS.

---

### Exercise 3

Identify the protocol, domain, and path in this URL:

```text
https://api.github.com/users/octocat
```

---

### Exercise 4

Name the four main HTTP methods and describe their purpose.

---

### Exercise 5

What are HTTP headers?

Give two examples.

---

### Exercise 6

What is the purpose of query parameters?

---

### Exercise 7

Match the status code with its meaning:

* 200
* 201
* 401
* 404
* 500

---

# 🎯 Interview Questions

### 1. What does HTTP stand for?

HyperText Transfer Protocol.

---

### 2. What is the difference between HTTP and HTTPS?

HTTP sends data without encryption, while HTTPS encrypts communication using SSL/TLS.

---

### 3. What is a URL?

A URL is the address of a resource on the internet.

---

### 4. Name the four commonly used HTTP methods.

* GET
* POST
* PUT
* DELETE

---

### 5. What is the purpose of HTTP headers?

Headers provide additional information about the request or response, such as authentication, content type, and accepted formats.

---

### 6. What is the purpose of the `Authorization` header?

It is used to send authentication credentials, such as bearer tokens or API keys.

---

### 7. What does a `404 Not Found` status code mean?

The requested resource could not be found on the server.

---

### 8. What does a `500 Internal Server Error` indicate?

An unexpected error occurred on the server while processing the request.

---

# 📌 Key Takeaways

* HTTP is the protocol used for communication between clients and servers.
* HTTPS is the secure version of HTTP.
* A URL identifies a resource on the internet.
* HTTP methods define the action to perform.
* Headers provide additional request and response information.
* Query parameters help filter or customize requests.
* Status codes indicate whether a request succeeded or failed.
* Understanding HTTP is essential before working with REST APIs in Python.

---

## ⏭️ Next Chapter

In the next lesson, you'll learn **Installing and Using the `requests` Library**, where you'll write your first Python program that sends an HTTP request, receives a response, and processes real API data.
