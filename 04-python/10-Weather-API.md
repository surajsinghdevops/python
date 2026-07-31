# 🌤️ 10 - Weather API

## 📖 Introduction

Weather APIs are a great way to learn real-world API integration.

A weather application works by:

1. Sending a request to a weather API.
2. Receiving weather data in JSON format.
3. Extracting required information.
4. Displaying it to the user.

Python can communicate with weather services using the `requests` library.

---

# 🎯 Why Learn Weather API?

Weather APIs teach important concepts used in real DevOps automation:

* Sending API requests
* Working with API keys
* Reading JSON responses
* Handling errors
* Processing real-time data

---

# 🌐 Popular Weather APIs

Some popular weather APIs:

* OpenWeather API
* WeatherAPI
* Tomorrow.io Weather API
* AccuWeather API

For this module, we will use:

**OpenWeather API**

---

# 🔑 Creating an API Key

Most weather APIs require authentication.

Steps:

1. Create an account on the weather API provider.
2. Generate an API key.
3. Use the key in your Python application.

Example:

```text
API_KEY = your_secret_key
```

---

# 📦 Installing Requests

Install the requests library:

```bash
pip install requests
```

Import:

```python
import requests
```

---

# 🌐 Weather API Structure

Example API URL:

```text
https://api.openweathermap.org/data/2.5/weather
```

Parameters:

```text
city
appid
units
```

Example:

```text
https://api.openweathermap.org/data/2.5/weather?q=Bengaluru&appid=API_KEY
```

---

# 🔍 Basic GET Request

```python
import requests

api_key = "YOUR_API_KEY"

city = "Bengaluru"

url = "https://api.openweathermap.org/data/2.5/weather"

params = {
    "q": city,
    "appid": api_key,
    "units": "metric"
}

response = requests.get(
    url,
    params=params
)

print(response.status_code)

print(response.json())
```

---

# 📄 Understanding Weather JSON Response

Example:

```json
{
    "name": "Bengaluru",
    "main": {
        "temp": 28,
        "humidity": 60
    },
    "weather": [
        {
            "description": "clear sky"
        }
    ]
}
```

---

# 📦 Extracting Weather Information

```python
data = response.json()

city = data["name"]

temperature = data["main"]["temp"]

humidity = data["main"]["humidity"]

description = data["weather"][0]["description"]

print(city)
print(temperature)
print(humidity)
print(description)
```

---

# 🌡️ Complete Weather Application

```python
import requests


api_key = "YOUR_API_KEY"

city = input("Enter City Name: ")


url = "https://api.openweathermap.org/data/2.5/weather"


params = {
    "q": city,
    "appid": api_key,
    "units": "metric"
}


response = requests.get(
    url,
    params=params
)


if response.status_code == 200:

    data = response.json()

    print("---------------------")
    print("Weather Report")
    print("---------------------")

    print("City:",
          data["name"])

    print("Temperature:",
          data["main"]["temp"],
          "°C")

    print("Humidity:",
          data["main"]["humidity"],
          "%")

    print("Condition:",
          data["weather"][0]["description"])

else:

    print("City not found")
```

---

# 🔐 Using Environment Variables

Never store API keys inside code.

Bad:

```python
api_key = "123456789"
```

---

Better:

Linux:

```bash
export WEATHER_API_KEY="your_key"
```

Python:

```python
import os

api_key = os.getenv(
    "WEATHER_API_KEY"
)
```

---

# ☁️ DevOps Example 1 - Weather Monitoring Script

A DevOps engineer can create monitoring scripts.

Example:

```python
import requests


city = "Bengaluru"


response = requests.get(
    "https://api.openweathermap.org/data/2.5/weather",
    params={
        "q": city,
        "appid": "YOUR_KEY",
        "units": "metric"
    }
)


data = response.json()


temperature = data["main"]["temp"]


if temperature > 40:

    print("Warning: High Temperature")

else:

    print("Temperature Normal")
```

---

# ☁️ DevOps Example 2 - Logging Weather Data

```python
import requests
import datetime


response = requests.get(
    "https://api.openweathermap.org/data/2.5/weather",
    params={
        "q": "Bengaluru",
        "appid": "YOUR_KEY",
        "units": "metric"
    }
)


data = response.json()


with open(
    "weather.log",
    "a"
) as file:

    file.write(
        str(datetime.datetime.now())
        + " "
        + str(data["main"]["temp"])
        + "\n"
    )
```

---

# ❌ Handling API Errors

Common errors:

| Status Code | Meaning            |
| ----------- | ------------------ |
| 200         | Success            |
| 401         | Invalid API Key    |
| 404         | City Not Found     |
| 429         | API Limit Exceeded |
| 500         | Server Error       |

Example:

```python
if response.status_code == 401:

    print("Invalid API Key")

elif response.status_code == 404:

    print("City Not Found")

elif response.status_code == 200:

    print("Success")
```

---

# ⏱️ Adding Timeout

Production scripts should always use timeout.

```python
response = requests.get(
    url,
    params=params,
    timeout=5
)
```

---

# ⚠️ Common Beginner Mistakes

## Hardcoding API Keys

Avoid:

```python
api_key="secret123"
```

Use environment variables.

---

## Forgetting Units

Without:

```python
"units":"metric"
```

temperature is returned in Kelvin.

---

## Not Checking Status Code

Incorrect:

```python
data=response.json()
```

Better:

```python
if response.status_code == 200:
    data=response.json()
```

---

## Incorrect JSON Navigation

Incorrect:

```python
data["temperature"]
```

Correct:

```python
data["main"]["temp"]
```

---

# 🧪 Practice Exercises

### Exercise 1

Create a program that displays weather information for a city.

Display:

* City Name
* Temperature
* Humidity
* Weather Condition

---

### Exercise 2

Take city name from user input.

---

### Exercise 3

Handle invalid city names.

---

### Exercise 4

Read API key from environment variables.

---

### Exercise 5

Save weather details into a log file.

---

### Exercise 6

Display a warning if temperature exceeds 40°C.

---

### Exercise 7

Create a weather report text file.

---

# 🚀 Mini Project - Weather Monitoring Dashboard

## 🎯 Objective

Build a Python weather monitoring application.

Features:

* Accept city name from user
* Fetch live weather data
* Display formatted output
* Save report to file
* Handle API failures

Example:

```text
========================
 Weather Dashboard
========================

City        : Bengaluru
Temperature : 28°C
Humidity    : 60%
Condition   : Clear Sky

Report Saved Successfully
```

---

# 🎯 Interview Questions

### 1. What is a Weather API?

A service that provides weather information through HTTP requests.

---

### 2. Which HTTP method is used to retrieve weather data?

GET request.

---

### 3. Why are API keys required?

To authenticate applications and control API usage.

---

### 4. How do you parse weather API responses?

Using:

```python
response.json()
```

---

### 5. What does HTTP 401 mean?

Authentication failure or invalid API key.

---

### 6. Why should API keys be stored in environment variables?

To prevent exposing secrets in source code.

---

### 7. Why is JSON important in APIs?

Because it provides a standard format for exchanging structured data.

---

# 📌 Key Takeaways

* Weather APIs provide real-time information through HTTP.
* Use `requests.get()` to retrieve weather data.
* API keys authenticate applications.
* JSON responses are converted into Python dictionaries.
* Always handle API errors.
* Store secrets securely.
* Real-world DevOps tools use the same API workflow.

---

## ⏭️ Next Chapter

In the next lesson, you'll build **API Automation Projects**, combining everything learned:

* Requests library
* Authentication
* JSON parsing
* Error handling
* Automation scripts
