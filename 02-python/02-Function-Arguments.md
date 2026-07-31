# 📘 02 - Function Arguments

## 📖 What are Function Arguments?

A **function argument** is a value passed to a function when it is called.

Arguments allow a function to work with different data instead of using fixed values.

Without arguments, a function always performs the same task. With arguments, the same function can produce different results based on the values you provide.

---

# 🎯 Why Do We Need Arguments?

Imagine you want to greet different people.

### ❌ Without Arguments

```python
def greet():
    print("Hello Suraj")

greet()
```

This function can only greet **Suraj**.

---

### ✅ With Arguments

```python
def greet(name):
    print("Hello", name)

greet("Suraj")
greet("Rahul")
greet("Anjali")
```

### Output

```text
Hello Suraj
Hello Rahul
Hello Anjali
```

One function can now greet anyone.

---

# 🧠 Parameters vs Arguments

Many beginners confuse these two terms.

### Parameters

Parameters are variables defined in the function declaration.

```python
def greet(name):
    print(name)
```

Here, **name** is a **parameter**.

---

### Arguments

Arguments are the actual values passed to the function.

```python
greet("Suraj")
```

Here, **"Suraj"** is the **argument**.

---

# 📝 Positional Arguments

Values are passed according to their position.

```python
def employee(name, age):
    print("Name :", name)
    print("Age  :", age)

employee("Suraj", 25)
```

### Output

```text
Name : Suraj
Age  : 25
```

The first argument goes to the first parameter, the second argument goes to the second parameter.

---

# ⚠️ Incorrect Order

```python
employee(25, "Suraj")
```

### Output

```text
Name : 25
Age  : Suraj
```

Python matches values by position, so the output becomes incorrect.

---

# 🏷️ Keyword Arguments

Keyword arguments specify the parameter name.

```python
def employee(name, age):
    print(name)
    print(age)

employee(age=25, name="Suraj")
```

### Output

```text
Suraj
25
```

Order no longer matters because Python matches arguments by name.

---

# ⭐ Default Arguments

A parameter can have a default value.

If no argument is provided, Python uses the default value.

```python
def country(name="India"):
    print(name)

country()
country("Japan")
```

### Output

```text
India
Japan
```

---

# 👥 Multiple Parameters

Functions can accept multiple parameters.

```python
def student(name, age, course):
    print("Name   :", name)
    print("Age    :", age)
    print("Course :", course)

student("Suraj", 25, "Python")
```

---

# ➕ Variable-Length Arguments (*args)

Sometimes you don't know how many arguments will be passed.

Use `*args`.

```python
def numbers(*num):
    print(num)

numbers(10)
numbers(10, 20)
numbers(10, 20, 30, 40)
```

### Output

```text
(10,)
(10, 20)
(10, 20, 30, 40)
```

`*args` stores all values inside a tuple.

---

# 🗂️ Keyword Variable Arguments (**kwargs)

Use `**kwargs` when you want to accept any number of keyword arguments.

```python
def details(**data):
    print(data)

details(name="Suraj", age=25, city="Bangalore")
```

### Output

```text
{'name': 'Suraj', 'age': 25, 'city': 'Bangalore'}
```

`**kwargs` stores all values inside a dictionary.

---

# 🔄 Mixing Different Types of Arguments

```python
def employee(name, age=25):
    print(name)
    print(age)

employee("Suraj")
employee("Rahul", 30)
```

### Output

```text
Suraj
25

Rahul
30
```

---

# ☁️ DevOps Example 1 - Creating an EC2 Instance

```python
def create_ec2(instance_type, region):
    print("Instance Type :", instance_type)
    print("Region        :", region)

create_ec2("t3.micro", "ap-south-1")
```

---

# ☁️ DevOps Example 2 - Restarting a Service

```python
def restart_service(service):
    print("Restarting", service)

restart_service("nginx")
restart_service("docker")
```

---

# ☁️ DevOps Example 3 - Deploy Application

```python
def deploy(environment, version):
    print("Environment :", environment)
    print("Version     :", version)

deploy("Production", "v2.0")
```

---

# 💡 Real-Life Example

```python
def send_email(to, subject):
    print("To      :", to)
    print("Subject :", subject)

send_email("admin@example.com", "Server Alert")
```

---

# ⚠️ Common Beginner Mistakes

## Forgetting an Argument

```python
def greet(name):
    print(name)

greet()
```

### Error

```text
TypeError: greet() missing 1 required positional argument
```

---

## Passing Too Many Arguments

```python
def add(a, b):
    print(a + b)

add(10, 20, 30)
```

Python raises an error because the function expects only two arguments.

---

## Mixing Positional and Keyword Incorrectly

Incorrect:

```python
employee(name="Suraj", 25)
```

Correct:

```python
employee("Suraj", 25)
```

or

```python
employee(name="Suraj", age=25)
```

---

# 🧪 Practice Exercises

### Exercise 1

Create a function that accepts a name and prints:

```text
Welcome <name>
```

---

### Exercise 2

Create a function that accepts two numbers and prints their sum.

---

### Exercise 3

Create a function that accepts a city name and prints:

```text
Welcome to <city>
```

---

### Exercise 4

Create a function that accepts three subjects and prints them.

---

### Exercise 5

Create a function with a default argument for the country.

If no country is provided, print **India**.

---

### Exercise 6

Create a function using `*args` that prints all numbers passed to it.

---

### Exercise 7

Create a function using `**kwargs` that prints employee information.

Example:

```python
employee(name="Rahul", department="IT", salary=50000)
```

---

# 🎯 Interview Questions

### 1. What is the difference between a parameter and an argument?

A **parameter** is a variable in the function definition, while an **argument** is the actual value passed when calling the function.

---

### 2. What are positional arguments?

Arguments that are matched to parameters based on their position.

---

### 3. What are keyword arguments?

Arguments passed using the parameter name, allowing any order.

---

### 4. What are default arguments?

Parameters that have predefined values used when no argument is supplied.

---

### 5. What is `*args`?

`*args` allows a function to accept any number of positional arguments. The values are stored as a tuple.

---

### 6. What is `**kwargs`?

`**kwargs` allows a function to accept any number of keyword arguments. The values are stored as a dictionary.

---

### 7. Can a function have multiple parameters?

Yes. A function can accept one or more parameters depending on its purpose.

---

# 📌 Key Takeaways

* Arguments make functions flexible and reusable.
* Parameters are defined in the function; arguments are passed when calling it.
* Positional arguments depend on order.
* Keyword arguments use parameter names.
* Default arguments provide fallback values.
* `*args` accepts multiple positional arguments.
* `**kwargs` accepts multiple keyword arguments.
* Function arguments are widely used in automation scripts, APIs, cloud operations, and DevOps tools.

---

## ⏭️ Next Chapter

In the next lesson, you'll learn **Return Values**, where functions send data back to the caller using the `return` statement.
