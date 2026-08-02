# 02 - AWS Credentials Configuration

## 📖 Introduction

Before a Python program can interact with AWS services, AWS must verify **who is making the request**. This process is called **authentication**.

AWS uses **credentials** to authenticate users, applications, and services. Without valid credentials, boto3 cannot perform operations such as creating EC2 instances, uploading files to S3, or managing IAM users.

In this lesson, you'll learn how AWS credentials work, how to configure them securely, and the best practices every DevOps engineer should follow.

---

# 🎯 Learning Objectives

After completing this lesson, you will be able to:

- Understand AWS authentication
- Learn what AWS credentials are
- Create an IAM user for programmatic access
- Generate Access Keys
- Configure AWS CLI
- Configure boto3 credentials
- Verify your AWS connection
- Follow AWS security best practices

---

# 🔐 What are AWS Credentials?

AWS credentials are used to prove your identity when making API requests.

The two most common credentials are:

- **Access Key ID**
- **Secret Access Key**

These credentials allow applications such as boto3 to securely communicate with AWS services.

Think of them like this:

| Credential | Similar To |
|------------|------------|
| Access Key ID | Username |
| Secret Access Key | Password |

Never share your Secret Access Key with anyone.

---

# Why are Credentials Required?

Whenever you run a boto3 script, AWS checks:

- Who is making the request?
- Is the request authenticated?
- Does the user have permission?
- Which AWS account owns the resources?

If authentication fails, AWS rejects the request.

---

# IAM Users

AWS recommends creating an **IAM (Identity and Access Management) User** instead of using the root account for automation.

Example:

```
AWS Account
      │
      ▼
 IAM Users
      │
      ├── DevOps User
      ├── Developer
      ├── ReadOnly User
      └── Admin
```

Each IAM user has its own permissions.

This follows the **Principle of Least Privilege**, meaning users receive only the permissions they need.

---

# Creating an IAM User

Steps:

1. Sign in to the AWS Management Console.
2. Open the **IAM** service.
3. Click **Users**.
4. Select **Create User**.
5. Enter a username (for example, `python-devops`).
6. Grant the required permissions.
7. Create the user.

---

# Creating Access Keys

After creating the IAM user:

1. Open the user.
2. Go to the **Security credentials** tab.
3. Click **Create access key**.
4. Choose the appropriate use case.
5. Download or copy the credentials.

AWS provides:

```
Access Key ID

AKIA****************
```

```
Secret Access Key

********************************
```

Store these credentials securely. The Secret Access Key cannot be viewed again after creation.

---

# Installing AWS CLI

The AWS Command Line Interface (CLI) is the easiest way to configure credentials for boto3.

Download and install AWS CLI for your operating system.

Verify the installation:

```bash
aws --version
```

Example output:

```
aws-cli/2.x.x
```

---

# Configuring AWS CLI

Run the following command:

```bash
aws configure
```

You will be prompted to enter:

```
AWS Access Key ID:
AWS Secret Access Key:
Default Region:
Default Output Format:
```

Example:

```
AWS Access Key ID: AKIA****************
AWS Secret Access Key: ********************
Default region: ap-south-1
Default output format: json
```

---

# Where Credentials are Stored

After running `aws configure`, AWS stores the credentials locally.

**Linux/macOS**

```
~/.aws/credentials
```

**Windows**

```
C:\Users\<username>\.aws\credentials
```

Example:

```ini
[default]
aws_access_key_id = YOUR_ACCESS_KEY
aws_secret_access_key = YOUR_SECRET_KEY
```

---

# AWS Configuration File

AWS also stores configuration settings separately.

Example:

```ini
[default]
region = ap-south-1
output = json
```

This file contains the default AWS region and output format.

---

# How boto3 Uses Credentials

When you create a boto3 client:

```python
import boto3

s3 = boto3.client("s3")
```

boto3 automatically looks for credentials in the following order:

1. Environment Variables
2. AWS Credentials File
3. AWS Config File
4. IAM Role (for EC2, ECS, or Lambda)
5. Other supported credential providers

If valid credentials are found, boto3 uses them automatically.

---

# Verifying the AWS Connection

A simple way to verify your credentials is by using the AWS Security Token Service (STS).

```python
import boto3

sts = boto3.client("sts")

response = sts.get_caller_identity()

print(response)
```

Example output:

```python
{
    "UserId": "AIDXXXXXXXXXXXXX",
    "Account": "123456789012",
    "Arn": "arn:aws:iam::123456789012:user/python-devops"
}
```

If this command succeeds, your credentials are configured correctly.

---

# Common Credential Errors

## 1. NoCredentialsError

Occurs when boto3 cannot find any credentials.

Example:

```
botocore.exceptions.NoCredentialsError
```

Solution:

- Run `aws configure`
- Verify the credentials file
- Check environment variables

---

## 2. Invalid Access Key

Example:

```
InvalidAccessKeyId
```

Solution:

- Verify the Access Key ID
- Ensure the key belongs to the correct AWS account

---

## 3. Invalid Secret Key

Example:

```
SignatureDoesNotMatch
```

Solution:

- Verify the Secret Access Key
- Recreate the key if necessary

---

## 4. Access Denied

Example:

```
AccessDenied
```

Solution:

- Check IAM permissions
- Attach the required IAM policy

---

# Environment Variables

Instead of storing credentials in configuration files, you can use environment variables.

Linux/macOS:

```bash
export AWS_ACCESS_KEY_ID=YOUR_ACCESS_KEY
export AWS_SECRET_ACCESS_KEY=YOUR_SECRET_KEY
export AWS_DEFAULT_REGION=ap-south-1
```

Windows Command Prompt:

```cmd
set AWS_ACCESS_KEY_ID=YOUR_ACCESS_KEY
set AWS_SECRET_ACCESS_KEY=YOUR_SECRET_KEY
set AWS_DEFAULT_REGION=ap-south-1
```

This approach is commonly used in CI/CD pipelines.

---

# IAM Roles

In production, AWS recommends using **IAM Roles** instead of Access Keys.

Examples:

- EC2 Instances
- Lambda Functions
- ECS Tasks
- EKS Pods

Benefits:

- No hardcoded credentials
- Temporary credentials
- Automatic key rotation
- Improved security

---

# Security Best Practices

Always follow these practices:

- Never use the root account for automation.
- Create a dedicated IAM user or IAM role.
- Never hardcode credentials in source code.
- Never commit credentials to GitHub.
- Rotate Access Keys regularly.
- Grant only the required permissions.
- Use IAM roles whenever possible.
- Enable Multi-Factor Authentication (MFA) for IAM users.

---

# Example Project Structure

```
aws-project/
│
├── app.py
├── requirements.txt
└── .gitignore
```

Example `.gitignore`:

```gitignore
.env
*.pem
*.key
.aws/
```

This helps prevent sensitive files from being committed to version control.

---

# Summary

In this lesson, you learned:

- What AWS credentials are
- Why authentication is required
- How to create an IAM user
- How to generate Access Keys
- How to install and configure AWS CLI
- Where credentials are stored
- How boto3 locates credentials
- How to verify AWS authentication
- Common credential-related errors
- AWS security best practices

In the next lesson, you'll learn how to connect Python to AWS using boto3 clients, resources, and sessions.

---

# 💻 Practice Exercises

### Exercise 1

Install the AWS CLI and verify the installation.

---

### Exercise 2

Create an IAM user with programmatic access.

---

### Exercise 3

Run `aws configure` and configure your credentials.

---

### Exercise 4

Write a Python script that calls `sts.get_caller_identity()` and displays your AWS account information.

---

### Exercise 5

List three reasons why IAM Roles are preferred over Access Keys in production.

---

# Key Takeaways

- AWS credentials authenticate API requests.
- boto3 uses credentials automatically once configured.
- `aws configure` is the simplest way to set up credentials.
- IAM users should be used instead of the root account.
- IAM Roles are the preferred authentication method in production.
- Never expose or hardcode AWS Access Keys.
