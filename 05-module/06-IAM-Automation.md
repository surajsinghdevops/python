# 06 - IAM Automation with boto3

## 📖 Introduction

AWS Identity and Access Management (**IAM**) is the service responsible for authentication and authorization in AWS. It enables you to securely control who can access AWS resources and what actions they are allowed to perform.

In DevOps, IAM automation is essential for creating users, managing roles, attaching policies, and enforcing security standards across cloud environments.

Instead of manually creating IAM users or assigning permissions through the AWS Management Console, you can automate these tasks using **boto3**.

In this lesson, you'll learn how to manage IAM users, roles, and policies with Python.

---

# 🎯 Learning Objectives

After completing this lesson, you will be able to:

- Connect to IAM using boto3
- List IAM users
- Create IAM users
- Delete IAM users
- List IAM roles
- Create IAM roles
- Attach IAM policies
- Detach IAM policies
- Handle IAM exceptions
- Follow IAM security best practices

---

# What is IAM?

IAM (Identity and Access Management) is AWS's security service.

It controls:

- Authentication
- Authorization
- User management
- Roles
- Policies
- Groups
- Permissions

Every AWS account contains an IAM service.

---

# IAM Components

```
AWS Account
      │
      ▼
      IAM
      │
      ├── Users
      ├── Groups
      ├── Roles
      └── Policies
```

---

# IAM Users

IAM Users represent individual people or applications.

Examples:

- DevOps Engineer
- Developer
- CI/CD Pipeline
- Automation Script

Each user can have different permissions.

---

# IAM Roles

IAM Roles provide temporary permissions.

Roles are commonly attached to:

- EC2 Instances
- Lambda Functions
- ECS Tasks
- EKS Pods

Unlike IAM users, roles do not have long-term credentials.

---

# IAM Policies

Policies define **what actions are allowed or denied**.

Example:

```
Allow:

- Start EC2
- Stop EC2
- Read S3

Deny:

- Delete S3 Bucket
- Delete IAM User
```

Policies are written in JSON.

---

# Creating an IAM Client

```python
import boto3

iam = boto3.client("iam")
```

---

# Listing IAM Users

```python
import boto3

iam = boto3.client("iam")

response = iam.list_users()

for user in response["Users"]:
    print(user["UserName"])
```

Example output:

```
admin

developer

devops

automation
```

---

# Creating an IAM User

```python
import boto3

iam = boto3.client("iam")

iam.create_user(
    UserName="python-user"
)

print("IAM user created.")
```

---

# Deleting an IAM User

```python
import boto3

iam = boto3.client("iam")

iam.delete_user(
    UserName="python-user"
)

print("IAM user deleted.")
```

> **Note:** Before deleting a user, you may need to remove attached policies, access keys, login profiles, MFA devices, and group memberships.

---

# Listing IAM Roles

```python
import boto3

iam = boto3.client("iam")

response = iam.list_roles()

for role in response["Roles"]:
    print(role["RoleName"])
```

Example output:

```
EC2Role

LambdaRole

EKSNodeRole
```

---

# Creating an IAM Role

To create a role, AWS requires an **Assume Role Policy Document**.

```python
import boto3
import json

iam = boto3.client("iam")

trust_policy = {
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Principal": {
                "Service": "ec2.amazonaws.com"
            },
            "Action": "sts:AssumeRole"
        }
    ]
}

response = iam.create_role(
    RoleName="PythonEC2Role",
    AssumeRolePolicyDocument=json.dumps(trust_policy)
)

print(response["Role"]["RoleName"])
```

---

# Attaching a Managed Policy

Attach the AWS-managed **AmazonS3ReadOnlyAccess** policy.

```python
import boto3

iam = boto3.client("iam")

iam.attach_role_policy(
    RoleName="PythonEC2Role",
    PolicyArn="arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess"
)

print("Policy attached.")
```

---

# Detaching a Managed Policy

```python
import boto3

iam = boto3.client("iam")

iam.detach_role_policy(
    RoleName="PythonEC2Role",
    PolicyArn="arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess"
)

print("Policy detached.")
```

---

# Listing Attached Policies

```python
import boto3

iam = boto3.client("iam")

response = iam.list_attached_role_policies(
    RoleName="PythonEC2Role"
)

for policy in response["AttachedPolicies"]:
    print(policy["PolicyName"])
```

---

# Listing Access Keys

```python
import boto3

iam = boto3.client("iam")

response = iam.list_access_keys(
    UserName="python-user"
)

for key in response["AccessKeyMetadata"]:
    print(key["AccessKeyId"])
```

---

# Creating an Access Key

```python
import boto3

iam = boto3.client("iam")

response = iam.create_access_key(
    UserName="python-user"
)

print(response["AccessKey"]["AccessKeyId"])
```

> **Important:** Store the Secret Access Key securely. AWS only displays it once when the key is created.

---

# Deleting an Access Key

```python
import boto3

iam = boto3.client("iam")

iam.delete_access_key(
    UserName="python-user",
    AccessKeyId="AKIAEXAMPLE123456789"
)

print("Access key deleted.")
```

---

# Common IAM Errors

## AccessDenied

Example:

```
AccessDenied
```

Cause:

The IAM identity lacks permission to perform the requested action.

---

## EntityAlreadyExists

Example:

```
EntityAlreadyExists
```

Cause:

The IAM user or role already exists.

---

## NoSuchEntity

Example:

```
NoSuchEntity
```

Cause:

The specified IAM user, role, or policy does not exist.

---

## DeleteConflict

Example:

```
DeleteConflict
```

Cause:

The IAM user or role still has dependencies such as attached policies or access keys.

Solution:

Remove the dependencies before deleting the resource.

---

# Best Practices

- Never use the root account for automation.
- Prefer IAM Roles over long-term Access Keys.
- Grant only the minimum permissions required.
- Rotate Access Keys regularly.
- Enable Multi-Factor Authentication (MFA).
- Review IAM permissions periodically.
- Use AWS-managed policies when appropriate.
- Log IAM changes using AWS CloudTrail.

---

# Real-World DevOps Examples

IAM automation is commonly used for:

- Creating users for new employees
- Creating service accounts for automation
- Assigning permissions to EC2 instances
- Attaching policies to application roles
- Rotating Access Keys
- Auditing IAM users and permissions
- Generating security reports
- Managing temporary access

---

# Summary

In this lesson, you learned:

- What IAM is
- How to list IAM users
- How to create and delete IAM users
- How to create IAM roles
- How to attach and detach policies
- How to create and manage Access Keys
- Common IAM errors
- IAM security best practices

In the next lesson, you'll learn how to automate AWS CloudWatch to retrieve metrics, monitor resources, and build monitoring scripts using boto3.

---

# 💻 Practice Exercises

### Exercise 1

Write a Python script that lists all IAM users.

---

### Exercise 2

Create an IAM user named `devops-trainee`.

---

### Exercise 3

List all IAM roles in your AWS account.

---

### Exercise 4

Create an IAM role for EC2 and attach the `AmazonS3ReadOnlyAccess` managed policy.

---

### Exercise 5

Write a script that lists all Access Keys for a specified IAM user.

---

# 🚀 Mini Challenge

Create an **IAM Audit Tool** that displays:

- IAM User Name
- User Creation Date
- Number of Access Keys
- MFA Enabled (Yes/No)
- Attached Managed Policies

**Sample Output**

```
User Name         Created On       Access Keys     MFA     Policies
-----------------------------------------------------------------------
admin             2025-04-10       2               Yes     AdministratorAccess
developer         2025-05-15       1               No      AmazonS3ReadOnlyAccess
automation        2025-06-01       0               Yes     AmazonEC2ReadOnlyAccess
```

---

# Key Takeaways

- IAM controls authentication and authorization in AWS.
- boto3 can automate user, role, policy, and Access Key management.
- IAM Roles are preferred over long-term Access Keys for AWS services.
- Policies define permissions using JSON documents.
- Follow the Principle of Least Privilege to improve security.
- Automating IAM tasks improves consistency and reduces manual effort.
- Always audit IAM resources regularly to maintain a secure AWS environment.
