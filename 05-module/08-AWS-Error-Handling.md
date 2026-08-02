# 08 - AWS Error Handling with boto3

## 📖 Introduction

When automating AWS with Python, things don't always go as planned. A bucket may not exist, an EC2 instance ID may be invalid, credentials may expire, or a user may not have the required permissions.

If your scripts do not handle these situations properly, they may crash unexpectedly, making automation unreliable.

Python provides the **try-except** mechanism for handling exceptions, while **boto3** and **botocore** provide AWS-specific exceptions that help identify and manage cloud-related errors.

In this lesson, you'll learn how to build robust AWS automation scripts using exception handling, logging, and retry techniques.

---

# 🎯 Learning Objectives

After completing this lesson, you will be able to:

- Understand AWS exceptions
- Handle common boto3 errors
- Catch AWS service exceptions
- Use `ClientError`
- Handle credential-related errors
- Implement retry logic
- Log errors effectively
- Write production-ready automation scripts

---

# Why Error Handling is Important

Consider the following script:

```python
import boto3

ec2 = boto3.client("ec2")

ec2.start_instances(
    InstanceIds=["i-invalid123"]
)
```

If the instance ID is incorrect, the program stops with an exception.

A better approach is to handle the error gracefully and display a meaningful message.

---

# Python Exception Handling

Basic syntax:

```python
try:
    # Code that may fail
except Exception:
    # Handle the error
```

Example:

```python
try:
    print(10 / 0)
except ZeroDivisionError:
    print("Cannot divide by zero.")
```

---

# boto3 Exceptions

Most AWS service errors are raised as **ClientError** exceptions.

Import it like this:

```python
from botocore.exceptions import ClientError
```

---

# Handling ClientError

```python
import boto3
from botocore.exceptions import ClientError

ec2 = boto3.client("ec2")

try:
    ec2.start_instances(
        InstanceIds=["i-invalid123"]
    )

except ClientError as error:
    print(error)
```

This prevents the script from crashing and displays the AWS error.

---

# Reading the Error Code

The error object contains useful information.

```python
import boto3
from botocore.exceptions import ClientError

ec2 = boto3.client("ec2")

try:
    ec2.start_instances(
        InstanceIds=["i-invalid123"]
    )

except ClientError as error:
    print(error.response["Error"]["Code"])
    print(error.response["Error"]["Message"])
```

Example output:

```
InvalidInstanceID.NotFound

The instance ID does not exist.
```

---

# Handling Missing Credentials

If credentials are not configured:

```python
from botocore.exceptions import NoCredentialsError

try:
    boto3.client("s3").list_buckets()

except NoCredentialsError:
    print("AWS credentials not found.")
```

---

# Handling Partial Credentials

Sometimes only part of the credentials are configured.

```python
from botocore.exceptions import PartialCredentialsError

try:
    boto3.client("ec2").describe_instances()

except PartialCredentialsError:
    print("Incomplete AWS credentials.")
```

---

# Handling Connection Errors

```python
from botocore.exceptions import EndpointConnectionError

try:
    boto3.client("ec2").describe_instances()

except EndpointConnectionError:
    print("Unable to connect to AWS endpoint.")
```

---

# Handling Multiple Exceptions

You can catch multiple exception types.

```python
from botocore.exceptions import (
    ClientError,
    NoCredentialsError
)

try:
    boto3.client("s3").list_buckets()

except NoCredentialsError:
    print("Credentials missing.")

except ClientError as error:
    print(error)
```

---

# Using a Generic Exception

For unexpected errors:

```python
try:
    # AWS code

except Exception as error:
    print(error)
```

Use this as a final fallback, not as a replacement for specific exception handling.

---

# Logging Errors

Instead of printing errors, log them.

```python
import logging

logging.basicConfig(
    level=logging.ERROR
)

try:
    boto3.client("s3").list_buckets()

except Exception as error:
    logging.error(error)
```

Example output:

```
ERROR:root:Unable to locate credentials
```

Logging is especially useful for production systems.

---

# Retry Logic

Some AWS errors are temporary.

Simple retry example:

```python
import time

for attempt in range(3):

    try:
        boto3.client("s3").list_buckets()
        break

    except Exception:

        print("Retrying...")

        time.sleep(2)
```

The script retries up to three times before giving up.

---

# Using Exponential Backoff

Instead of waiting the same amount of time, increase the delay after each failed attempt.

```python
import time

for attempt in range(5):

    try:
        boto3.client("ec2").describe_instances()
        break

    except Exception:

        wait_time = 2 ** attempt

        print(f"Retrying in {wait_time} seconds...")

        time.sleep(wait_time)
```

Example delays:

```
1 second

2 seconds

4 seconds

8 seconds

16 seconds
```

This is a common practice for handling temporary AWS API failures.

---

# Common AWS Error Codes

| Error Code | Meaning |
|------------|---------|
| AccessDenied | Permission denied |
| NoSuchBucket | Bucket does not exist |
| NoSuchKey | Object not found |
| InvalidInstanceID.NotFound | Invalid EC2 instance |
| BucketAlreadyExists | Bucket name already taken |
| BucketNotEmpty | Bucket still contains objects |
| ThrottlingException | API rate limit exceeded |
| ResourceNotFoundException | AWS resource not found |
| ValidationError | Invalid input parameters |

---

# Production Error Handling Example

```python
import boto3
import logging

from botocore.exceptions import (
    ClientError,
    NoCredentialsError
)

logging.basicConfig(level=logging.INFO)

try:

    s3 = boto3.client("s3")

    response = s3.list_buckets()

    for bucket in response["Buckets"]:
        print(bucket["Name"])

except NoCredentialsError:

    logging.error("Credentials not found.")

except ClientError as error:

    logging.error(
        error.response["Error"]["Message"]
    )

except Exception as error:

    logging.error(error)
```

This is a much more reliable approach for production automation.

---

# Best Practices

- Catch specific exceptions before generic ones.
- Never ignore exceptions silently.
- Log important errors.
- Retry temporary failures.
- Avoid exposing sensitive information in logs.
- Validate user input before making API calls.
- Use meaningful error messages.
- Test error scenarios as part of development.

---

# Real-World DevOps Examples

Error handling is used in:

- Infrastructure provisioning
- EC2 lifecycle automation
- S3 backup scripts
- CI/CD pipelines
- Deployment automation
- Monitoring tools
- Disaster recovery scripts
- Cost optimization tools

---

# Summary

In this lesson, you learned:

- Why error handling is important
- How to use Python's `try-except`
- How to catch boto3 and botocore exceptions
- How to handle credential errors
- How to log AWS errors
- How to implement retry logic
- Common AWS error codes
- Best practices for writing reliable automation scripts

In the next lesson, you'll learn AWS automation best practices, including project structure, reusable code, configuration management, and secure development techniques.

---

# 💻 Practice Exercises

### Exercise 1

Write a Python script that handles `NoCredentialsError` when listing S3 buckets.

---

### Exercise 2

Handle `ClientError` while starting an EC2 instance and display the error code and message.

---

### Exercise 3

Create a retry mechanism that attempts to list S3 buckets up to three times before failing.

---

### Exercise 4

Modify an EC2 automation script to log errors instead of printing them.

---

### Exercise 5

Write a script that catches both `ClientError` and `EndpointConnectionError` while describing EC2 instances.

---

# 🚀 Mini Challenge

Create an **AWS Safe Executor** script that:

- Executes an AWS API call
- Handles missing credentials
- Handles permission errors
- Logs all errors to a file
- Retries failed requests three times
- Displays a success or failure message

**Sample Output**

```
Connecting to AWS...

Attempt 1...

Connection failed.

Retrying...

Attempt 2...

Connected successfully.

Listing EC2 instances...

Completed.
```

---

# Key Takeaways

- AWS automation should always include proper exception handling.
- `ClientError` is the most common boto3 exception for AWS service errors.
- Handle credential and connection issues separately for clearer diagnostics.
- Logging provides better visibility than using `print()` statements in production.
- Retry logic with exponential backoff improves resilience against temporary failures.
- Well-designed error handling makes automation scripts reliable, maintainable, and production-ready.
