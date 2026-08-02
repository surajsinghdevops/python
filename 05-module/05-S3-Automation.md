# 05 - Amazon S3 Automation with boto3

## 📖 Introduction

Amazon Simple Storage Service (**Amazon S3**) is one of the most popular AWS services. It provides highly durable, scalable, and secure object storage for files such as images, videos, backups, logs, documents, and application data.

In DevOps, S3 is commonly used for:

- Application backups
- Terraform state files
- CI/CD artifacts
- Log storage
- Static website hosting
- Configuration files
- Database backups

Instead of managing S3 through the AWS Management Console, DevOps engineers automate storage operations using **boto3**.

In this lesson, you'll learn how to create buckets, upload files, download files, list objects, delete objects, and manage S3 resources using Python.

---

# 🎯 Learning Objectives

After completing this lesson, you will be able to:

- Connect to Amazon S3
- Create S3 buckets
- List buckets
- Upload files
- Download files
- List objects in a bucket
- Delete files
- Delete buckets
- Handle S3 exceptions
- Follow S3 automation best practices

---

# What is Amazon S3?

Amazon S3 is an **object storage service**.

Unlike traditional file systems, S3 stores data as **objects** inside **buckets**.

```
AWS Account
      │
      ▼
   S3 Bucket
      │
      ├── image.jpg
      ├── backup.zip
      ├── logs.txt
      └── app.tar.gz
```

Every object consists of:

- Object Key (filename)
- File Data
- Metadata

---

# Creating an S3 Client

```python
import boto3

s3 = boto3.client("s3")
```

This client provides access to all Amazon S3 API operations.

---

# Listing All Buckets

```python
import boto3

s3 = boto3.client("s3")

response = s3.list_buckets()

for bucket in response["Buckets"]:
    print(bucket["Name"])
```

Example output:

```
company-backups

terraform-state

application-logs
```

---

# Creating an S3 Bucket

```python
import boto3

s3 = boto3.client("s3")

bucket_name = "my-demo-bucket-12345"

s3.create_bucket(
    Bucket=bucket_name
)

print("Bucket created successfully.")
```

> **Note:** Bucket names must be globally unique across all AWS accounts.

---

# Creating a Bucket in a Specific Region

For regions other than `us-east-1`, specify the location constraint.

```python
import boto3

s3 = boto3.client(
    "s3",
    region_name="ap-south-1"
)

s3.create_bucket(
    Bucket="my-demo-bucket-12345",
    CreateBucketConfiguration={
        "LocationConstraint": "ap-south-1"
    }
)
```

---

# Uploading a File

Suppose you have a file named:

```
report.pdf
```

Upload it to S3.

```python
import boto3

s3 = boto3.client("s3")

s3.upload_file(
    "report.pdf",
    "my-demo-bucket-12345",
    "report.pdf"
)

print("File uploaded successfully.")
```

---

# Uploading with a Different Object Name

```python
s3.upload_file(
    "report.pdf",
    "my-demo-bucket-12345",
    "documents/monthly-report.pdf"
)
```

The object key in S3 will be:

```
documents/monthly-report.pdf
```

---

# Downloading a File

```python
import boto3

s3 = boto3.client("s3")

s3.download_file(
    "my-demo-bucket-12345",
    "report.pdf",
    "downloaded-report.pdf"
)

print("Download completed.")
```

---

# Listing Objects in a Bucket

```python
import boto3

s3 = boto3.client("s3")

response = s3.list_objects_v2(
    Bucket="my-demo-bucket-12345"
)

for obj in response.get("Contents", []):
    print(obj["Key"])
```

Example output:

```
report.pdf

backup.zip

images/logo.png
```

Using `.get()` prevents errors when the bucket is empty.

---

# Getting Object Information

```python
response = s3.head_object(
    Bucket="my-demo-bucket-12345",
    Key="report.pdf"
)

print(response["ContentLength"])
```

Example output:

```
245678
```

This returns metadata such as file size, last modified time, and content type.

---

# Deleting an Object

```python
import boto3

s3 = boto3.client("s3")

s3.delete_object(
    Bucket="my-demo-bucket-12345",
    Key="report.pdf"
)

print("Object deleted.")
```

---

# Deleting a Bucket

```python
import boto3

s3 = boto3.client("s3")

s3.delete_bucket(
    Bucket="my-demo-bucket-12345"
)

print("Bucket deleted.")
```

> **Important:** An S3 bucket must be empty before it can be deleted.

---

# Working with S3 Resources

You can also use the higher-level Resource interface.

```python
import boto3

s3 = boto3.resource("s3")

for bucket in s3.buckets.all():
    print(bucket.name)
```

---

# Uploading a File Using Resources

```python
import boto3

s3 = boto3.resource("s3")

bucket = s3.Bucket(
    "my-demo-bucket-12345"
)

bucket.upload_file(
    "report.pdf",
    "report.pdf"
)
```

---

# Downloading Using Resources

```python
bucket.download_file(
    "report.pdf",
    "downloaded-report.pdf"
)
```

---

# Common S3 Errors

## NoSuchBucket

Example:

```
NoSuchBucket
```

Cause:

The specified bucket does not exist.

---

## NoSuchKey

Example:

```
NoSuchKey
```

Cause:

The specified object key is incorrect.

---

## AccessDenied

Example:

```
AccessDenied
```

Cause:

The IAM user does not have permission to access the bucket.

---

## BucketAlreadyExists

Example:

```
BucketAlreadyExists
```

Cause:

The bucket name is already in use by another AWS account.

Solution:

Choose a globally unique bucket name.

---

## BucketNotEmpty

Example:

```
BucketNotEmpty
```

Cause:

The bucket contains one or more objects.

Solution:

Delete all objects before deleting the bucket.

---

# Best Practices

- Use meaningful and globally unique bucket names.
- Never make buckets public unless required.
- Enable versioning for important data.
- Encrypt sensitive data using AWS-managed or customer-managed keys.
- Use lifecycle policies to automatically archive or delete old objects.
- Store backups in S3 instead of local systems.
- Apply least-privilege IAM permissions.
- Handle exceptions in production scripts.

---

# Real-World DevOps Examples

S3 automation is commonly used for:

- Uploading application backups
- Storing Terraform state files
- Uploading CI/CD build artifacts
- Archiving application logs
- Hosting static websites
- Sharing deployment packages
- Database backup storage
- Disaster recovery automation

---

# Summary

In this lesson, you learned:

- What Amazon S3 is
- How to create S3 buckets
- How to upload and download files
- How to list buckets and objects
- How to retrieve object metadata
- How to delete objects and buckets
- How to use S3 Clients and Resources
- Common S3 errors and their solutions
- S3 automation best practices

In the next lesson, you'll learn how to automate AWS Identity and Access Management (IAM), including creating users, managing roles, and attaching policies using boto3.

---

# 💻 Practice Exercises

### Exercise 1

Write a Python script that lists all S3 buckets in your AWS account.

---

### Exercise 2

Create a new S3 bucket in the `ap-south-1` region.

---

### Exercise 3

Upload a file named `backup.zip` to your S3 bucket.

---

### Exercise 4

Write a script that lists all object names inside an S3 bucket.

---

### Exercise 5

Download an object from S3 and save it with a different filename on your local system.

---

# 🚀 Mini Challenge

Create an **S3 Bucket Explorer** application that:

- Lists all buckets
- Lets the user select a bucket
- Displays every object in the bucket
- Shows each object's:
  - Name
  - Size
  - Last Modified Date

**Sample Output**

```
Bucket: company-backups

--------------------------------------------------------
Object Name               Size (KB)      Last Modified
--------------------------------------------------------
backup.zip                2500           2026-07-15
logs.txt                  120            2026-07-18
images/logo.png           45             2026-07-20
```

---

# Key Takeaways

- Amazon S3 is AWS's object storage service.
- Data is stored as objects inside buckets.
- boto3 can automate bucket and object management.
- Bucket names must be globally unique.
- An S3 bucket must be empty before it can be deleted.
- Use Clients for full API access and Resources for a more object-oriented interface.
- Follow security best practices such as encryption, versioning, and least-privilege IAM permissions.
- S3 automation is widely used in DevOps for backups, CI/CD artifacts, logs, and infrastructure management.
