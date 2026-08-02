# 03 - Connecting to AWS with boto3

## 📖 Introduction

Now that you've configured your AWS credentials, you're ready to connect your Python applications to AWS using **boto3**.

When working with boto3, you'll primarily use **Clients**, **Resources**, and sometimes **Sessions**. These objects allow your Python scripts to communicate with AWS services such as EC2, S3, IAM, CloudWatch, Lambda, and more.

In this lesson, you'll learn how to establish connections to AWS, understand the difference between clients and resources, create sessions, and make your first API calls.

---

# 🎯 Learning Objectives

After completing this lesson, you will be able to:

- Connect Python applications to AWS
- Understand boto3 Clients
- Understand boto3 Resources
- Create boto3 Sessions
- Specify AWS Regions
- Verify AWS connectivity
- Make your first AWS API calls
- Follow connection best practices

---

# How boto3 Connects to AWS

The communication flow looks like this:

```
Python Program
      │
      ▼
    boto3
      │
      ▼
AWS Credentials
      │
      ▼
AWS API
      │
      ▼
AWS Service
      │
      ▼
Response
```

When you execute a boto3 function:

1. boto3 loads your AWS credentials.
2. It authenticates your request.
3. The request is sent to the AWS API.
4. AWS processes the request.
5. AWS returns a response.
6. boto3 converts the response into Python objects.

---

# Creating a Client

A **Client** provides low-level access to AWS services.

Syntax:

```python
import boto3

client = boto3.client("service_name")
```

Example:

```python
import boto3

ec2 = boto3.client("ec2")
```

This creates an EC2 client that can interact with Amazon EC2.

---

# Creating an S3 Client

```python
import boto3

s3 = boto3.client("s3")
```

Now the `s3` object can call S3 API operations.

---

# Creating an IAM Client

```python
import boto3

iam = boto3.client("iam")
```

This client allows you to manage IAM users, groups, roles, and policies.

---

# Creating a Resource

A **Resource** is a higher-level, object-oriented interface provided by boto3 for selected AWS services.

Syntax:

```python
import boto3

resource = boto3.resource("service_name")
```

Example:

```python
import boto3

ec2 = boto3.resource("ec2")
```

Resources provide a more Pythonic way of interacting with AWS objects.

---

# Client vs Resource

| Feature | Client | Resource |
|----------|---------|----------|
| Interface | Low-level | High-level |
| API Coverage | Complete | Limited to supported services |
| Style | Function-based | Object-oriented |
| Performance | Slightly faster | Slightly slower |
| Recommended For | Full AWS API access | Easier application development |

**General recommendation:**

- Use **Clients** when you need complete AWS API support.
- Use **Resources** when available and you prefer object-oriented code.

---

# Creating a Session

A **Session** represents a connection to AWS with a specific configuration.

You can define:

- Credentials
- Region
- Profile
- Other configuration settings

Example:

```python
import boto3

session = boto3.Session()

ec2 = session.client("ec2")
```

Using sessions is especially useful when working with multiple AWS accounts or regions.

---

# Creating a Session with a Region

```python
import boto3

session = boto3.Session(region_name="ap-south-1")

ec2 = session.client("ec2")
```

This session uses the Mumbai (`ap-south-1`) region.

---

# Using Named AWS Profiles

If you've configured multiple AWS profiles, you can choose one explicitly.

Example:

```python
import boto3

session = boto3.Session(profile_name="dev")

s3 = session.client("s3")
```

This uses the `dev` profile from your AWS CLI configuration.

---

# Specifying a Region Directly

Instead of creating a session, you can specify the region while creating the client.

```python
import boto3

ec2 = boto3.client(
    "ec2",
    region_name="ap-south-1"
)
```

This is useful when working with services in a specific AWS region.

---

# Making Your First API Call

Let's list all S3 buckets.

```python
import boto3

s3 = boto3.client("s3")

response = s3.list_buckets()

print(response)
```

If your credentials are correct, AWS returns information about your buckets.

---

# Display Bucket Names

A cleaner way to display the bucket names:

```python
import boto3

s3 = boto3.client("s3")

response = s3.list_buckets()

for bucket in response["Buckets"]:
    print(bucket["Name"])
```

Example output:

```
project-backups

company-logs

terraform-state
```

---

# Listing EC2 Instances

```python
import boto3

ec2 = boto3.client("ec2")

response = ec2.describe_instances()

print(response)
```

This returns detailed information about all EC2 instances in the selected region.

---

# Display Only Instance IDs

```python
import boto3

ec2 = boto3.client("ec2")

response = ec2.describe_instances()

for reservation in response["Reservations"]:
    for instance in reservation["Instances"]:
        print(instance["InstanceId"])
```

Example output:

```
i-0ab1234567890abcd

i-0ef9876543210wxyz
```

---

# Checking the Current AWS Identity

The AWS Security Token Service (STS) helps verify which account and IAM identity your script is using.

```python
import boto3

sts = boto3.client("sts")

identity = sts.get_caller_identity()

print(identity)
```

Example output:

```python
{
    "UserId": "AIDXXXXXXXXXXXX",
    "Account": "123456789012",
    "Arn": "arn:aws:iam::123456789012:user/python-devops"
}
```

This is a great way to confirm that your script is connected to the correct AWS account.

---

# Common Connection Errors

## NoCredentialsError

Example:

```
Unable to locate credentials
```

Solution:

- Run `aws configure`
- Verify your credentials file
- Check environment variables

---

## Invalid Region

Example:

```
InvalidRegionError
```

Solution:

- Verify the AWS region name.
- Ensure the service is available in that region.

---

## AccessDenied

Example:

```
AccessDenied
```

Solution:

- Check the IAM user's permissions.
- Attach the required IAM policies.

---

## EndpointConnectionError

Example:

```
Could not connect to the endpoint URL
```

Solution:

- Verify your internet connection.
- Confirm the region is correct.
- Check if AWS service endpoints are reachable.

---

# Best Practices

- Use IAM roles whenever possible.
- Avoid hardcoding credentials.
- Specify the AWS region explicitly for predictable behavior.
- Reuse client and session objects instead of creating them repeatedly.
- Handle exceptions properly in production code.
- Test scripts in a development account before production.

---

# Summary

In this lesson, you learned:

- How boto3 connects to AWS
- The difference between Clients and Resources
- How to create Sessions
- How to specify AWS regions
- How to use named AWS profiles
- How to verify your AWS identity
- How to make your first API calls
- Common connection errors and their solutions

In the next lesson, you'll learn how to automate Amazon EC2 using boto3, including launching, starting, stopping, rebooting, and terminating instances.

---

# 💻 Practice Exercises

### Exercise 1

Create an S3 client and list all bucket names in your AWS account.

---

### Exercise 2

Create an EC2 client and print all EC2 instance IDs in your default region.

---

### Exercise 3

Create a boto3 Session that uses the `ap-south-1` region and connect to EC2.

---

### Exercise 4

Use `sts.get_caller_identity()` to display your AWS account ID and IAM user ARN.

---

### Exercise 5

Write a short note explaining the differences between a boto3 Client and a Resource.

---

# Key Takeaways

- A **Client** provides low-level access to the complete AWS API.
- A **Resource** provides a higher-level, object-oriented interface for supported services.
- A **Session** manages configuration such as credentials, profiles, and regions.
- Always verify your AWS identity before performing automation tasks.
- Reuse client and session objects for cleaner and more efficient code.
- Proper credential and region configuration are essential for successful AWS API calls.
