# 📘 05 - Lambda Functions

## 📖 What is a Lambda Function?

A **Lambda Function** is a small **anonymous function** in Python.

Unlike normal functions created using the `def` keyword, lambda functions are created using the **`lambda`** keyword.

They are usually written in **one line** and are commonly used for short, simple operations.

---

# 🎯 Why Do We Need Lambda Functions?

Sometimes creating a complete function using `def` is unnecessary.

Instead of writing:

```python
def square(x):
    return x * x
```

You can write:

```python
square = lambda x: x * x
```

Lambda functions make your code shorter and cleaner for simple tasks.

---

# 🧠 Syntax

```python
lambda arguments: expression
```

### Explanation

* `lambda` → Keyword used to create an anonymous function.
* `arguments` → Input values.
* `expression` → The value to return.

Unlike normal functions, lambda functions **do not require a `return` statement**. The result of the expression is returned automatically.

---

# 📝 Normal Function vs Lambda Function

### Normal Function

```python
def square(number):
    return number * number

print(square(5))
```

### Output

```text
25
```

---

### Lambda Function

```python
square = lambda number: number * number

print(square(5))
```

### Output

```text
25
```

Both functions produce the same result.

---

# ➕ Lambda with One Argument

```python
cube = lambda x: x ** 3

print(cube(4))
```

### Output

```text
64
```

---

# ➕ Lambda with Multiple Arguments

```python
add = lambda a, b: a + b

print(add(10, 20))
```

### Output

```text
30
```

---

# ✖️ Lambda for Multiplication

```python
multiply = lambda a, b: a * b

print(multiply(6, 5))
```

### Output

```text
30
```

---

# ❓ Lambda with Conditional Expression

```python
largest = lambda a, b: a if a > b else b

print(largest(50, 20))
```

### Output

```text
50
```

Lambda functions can use Python's conditional expression (`if ... else`) in a single line.

---

# 🔄 Using Lambda with map()

The `map()` function applies a function to every item in an iterable.

### Without Lambda

```python
def square(x):
    return x * x

numbers = [1, 2, 3, 4]

result = list(map(square, numbers))

print(result)
```

### Output

```text
[1, 4, 9, 16]
```

---

### With Lambda

```python
numbers = [1, 2, 3, 4]

result = list(map(lambda x: x * x, numbers))

print(result)
```

### Output

```text
[1, 4, 9, 16]
```

The lambda version is shorter and avoids creating a separate function.

---

# 🔍 Using Lambda with filter()

The `filter()` function selects only the elements that satisfy a condition.

```python
numbers = [10, 15, 20, 25, 30]

result = list(filter(lambda x: x > 20, numbers))

print(result)
```

### Output

```text
[25, 30]
```

Only values greater than `20` are returned.

---

# 📊 Using Lambda with sorted()

The `sorted()` function can sort data using a custom key.

```python
students = [
    ("Rahul", 70),
    ("Anjali", 95),
    ("Suraj", 85)
]

result = sorted(students, key=lambda student: student[1])

print(result)
```

### Output

```text
[
    ('Rahul', 70),
    ('Suraj', 85),
    ('Anjali', 95)
]
```

The list is sorted by marks.

---

# 📖 Sorting in Descending Order

```python
students = [
    ("Rahul", 70),
    ("Anjali", 95),
    ("Suraj", 85)
]

result = sorted(
    students,
    key=lambda student: student[1],
    reverse=True
)

print(result)
```

### Output

```text
[
    ('Anjali', 95),
    ('Suraj', 85),
    ('Rahul', 70)
]
```

---

# ☁️ DevOps Example 1 - Sorting EC2 Instances

```python
instances = [
    {"name": "Server-1", "cpu": 70},
    {"name": "Server-2", "cpu": 30},
    {"name": "Server-3", "cpu": 90}
]

result = sorted(instances, key=lambda server: server["cpu"])

print(result)
```

Servers are sorted based on CPU usage.

---

# ☁️ DevOps Example 2 - Filtering Running Servers

```python
servers = [
    {"name": "Web-1", "status": "Running"},
    {"name": "DB-1", "status": "Stopped"},
    {"name": "API-1", "status": "Running"}
]

running = list(
    filter(
        lambda server: server["status"] == "Running",
        servers
    )
)

print(running)
```

Only running servers are returned.

---

# ☁️ DevOps Example 3 - Increasing CPU Values

```python
cpu = [20, 35, 40]

updated = list(
    map(lambda value: value + 10, cpu)
)

print(updated)
```

### Output

```text
[30, 45, 50]
```

---

# ⚠️ When Should You Use Lambda?

✅ Good Use Cases

* Simple calculations
* `map()`
* `filter()`
* `sorted()`
* Short one-line functions

---

❌ Avoid Lambda When

* The logic is complex
* The function contains multiple statements
* Better readability is required

In such cases, use a normal function with `def`.

---

# ⚠️ Common Beginner Mistakes

## Forgetting the Colon

Incorrect

```python
square = lambda x x * x
```

Correct

```python
square = lambda x: x * x
```

---

## Using Multiple Statements

Incorrect

```python
lambda x:
print(x)
return x
```

Lambda functions can contain only **one expression**.

---

## Overusing Lambda

Not every function should be a lambda.

If the function is long or difficult to read, use a normal function.

---

# 🧪 Practice Exercises

### Exercise 1

Create a lambda function that returns the square of a number.

---

### Exercise 2

Create a lambda function that adds two numbers.

---

### Exercise 3

Use `map()` with a lambda function to double every number in a list.

---

### Exercise 4

Use `filter()` with a lambda function to return only even numbers.

---

### Exercise 5

Sort a list of students based on their marks using `sorted()` and a lambda function.

---

### Exercise 6

Create a list of servers with CPU usage and sort them from lowest to highest CPU usage.

---

### Exercise 7

Filter a list of AWS instances to display only those in the `"Running"` state.

---

# 🎯 Interview Questions

### 1. What is a lambda function?

A lambda function is a small anonymous function created using the `lambda` keyword.

---

### 2. Why are lambda functions called anonymous?

Because they are created without a function name.

---

### 3. Can a lambda function contain multiple statements?

No. A lambda function can contain only a single expression.

---

### 4. What is the difference between `def` and `lambda`?

| `def`                           | `lambda`                  |
| ------------------------------- | ------------------------- |
| Named function                  | Anonymous function        |
| Multiple statements allowed     | Only one expression       |
| More readable for complex logic | Best for short operations |
| Uses `return`                   | Returns automatically     |

---

### 5. Where are lambda functions commonly used?

* `map()`
* `filter()`
* `sorted()`
* Short callback functions
* Data processing

---

### 6. Can a lambda function accept multiple arguments?

Yes. Lambda functions can accept one or more arguments.

Example:

```python
lambda a, b: a + b
```

---

# 📌 Key Takeaways

* Lambda functions are anonymous functions.
* They are created using the `lambda` keyword.
* They consist of a single expression.
* Lambda functions automatically return the result of the expression.
* They are commonly used with `map()`, `filter()`, and `sorted()`.
* Use lambda functions for short, simple operations.
* For complex logic, prefer normal functions created with `def`.

---

## ⏭️ Next Chapter

In the next lesson, you'll learn **Modules**, where you'll discover how to organize Python code into reusable files and import built-in or custom modules into your projects.
