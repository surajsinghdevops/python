# 09 - AWS Automation Best Practices

## 📖 Introduction

Writing a script that works is only the first step. Professional DevOps Engineers write automation that is **secure, maintainable, reusable, scalable, and reliable**.

As AWS environments grow, poorly written automation becomes difficult to manage and increases the risk of outages, security issues, and unnecessary costs.

In this lesson, you'll learn the best practices used by DevOps teams when building AWS automation with Python and boto3.

---

# 🎯 Learning Objectives

After completing this lesson, you will be able to:

- Organize AWS automation projects
- Write reusable Python code
- Manage configuration properly
- Secure AWS credentials
- Follow IAM best practices
- Implement logging and monitoring
- Build reliable automation scripts
- Follow production-ready coding standards

---

# Why Best Practices Matter

Imagine two automation scripts.

### Script A

- 500 lines of code
- Hardcoded credentials
- No error handling
- No logging
- Duplicate code
- Difficult to maintain

### Script B

- Modular design
- Secure authentication
- Proper logging
- Exception handling
- Configuration files
- Easy to reuse

Professional DevOps teams always build automation like **Script B**.

---

# Organize Your Project Structure

Instead of placing everything in one file, organize your project.

Example:

```
aws-automation/
│
├── app.py
├── config.py
├── ec2.py
├── s3.py
├── iam.py
├── cloudwatch.py
├── utils.py
├── requirements.txt
├── .gitignore
├── README.md
└── logs/
```

Benefits:

- Easier maintenance
- Better readability
- Easier collaboration
- Reusable modules

---

# Keep Configuration Separate

Avoid hardcoding values.

❌ Bad

```python
region = "ap-south-1"

bucket = "company-backups"

instance = "i-0123456789"
```

✅ Better

```python
REGION = "ap-south-1"

BUCKET_NAME = "company-backups"

INSTANCE_ID = "i-0123456789"
```

Or store them in a configuration file.

Example:

```python
# config.py

REGION = "ap-south-1"

INSTANCE_ID = "i-0123456789"

BUCKET_NAME = "company-backups"
```

Import it:

```python
import config

print(config.REGION)
```

---

# Never Hardcode AWS Credentials

❌ Never do this:

```python
aws_access_key_id = "AKIA........"

aws_secret_access_key = "SECRET"
```

Instead:

- Use `aws configure`
- Use IAM Roles
- Use environment variables
- Use AWS Secrets Manager when appropriate

---

# Use IAM Roles

For AWS services like:

- EC2
- Lambda
- ECS
- EKS

Use IAM Roles instead of long-term Access Keys.

Benefits:

- Better security
- Temporary credentials
- Automatic credential rotation
- Easier management

---

# Follow the Principle of Least Privilege

Give users and applications only the permissions they need.

Example:

Instead of:

```
AdministratorAccess
```

Use:

```
AmazonS3ReadOnlyAccess
```

if the application only needs to read from S3.

---

# Reuse boto3 Clients

❌ Bad

```python
for i in range(100):

    ec2 = boto3.client("ec2")
```

✅ Better

```python
ec2 = boto3.client("ec2")

for i in range(100):

    print(i)
```

Create the client once and reuse it.

---

# Use Functions

Avoid writing duplicate code.

❌ Bad

```python
ec2.start_instances(...)

ec2.start_instances(...)

ec2.start_instances(...)
```

✅ Better

```python
def start_instance(instance_id):

    ec2.start_instances(
        InstanceIds=[instance_id]
    )
```

Reusable code is easier to maintain.

---

# Handle Exceptions

Always use exception handling.

```python
try:

    ec2.describe_instances()

except Exception as error:

    print(error)
```

Production scripts should catch specific exceptions whenever possible.

---

# Use Logging

Instead of:

```python
print("Instance started.")
```

Use:

```python
import logging

logging.info("Instance started.")
```

Logging helps with:

- Troubleshooting
- Auditing
- Monitoring
- Debugging

---

# Validate User Input

Before calling AWS APIs:

- Check instance IDs
- Validate bucket names
- Validate regions
- Verify file paths

This reduces API failures and improves reliability.

---

# Use Meaningful Variable Names

❌ Bad

```python
x = boto3.client("ec2")
```

✅ Better

```python
ec2_client = boto3.client("ec2")
```

Good names improve readability.

---

# Add Comments Where Necessary

Explain **why**, not **what**.

Example:

```python
# Stop development servers every night
ec2.stop_instances(...)
```

Avoid unnecessary comments like:

```python
# Create EC2 client
ec2 = boto3.client("ec2")
```

The code already makes this clear.

---

# Use Version Control

Store automation projects in Git.

```
git init

git add .

git commit -m "Initial commit"
```

Benefits:

- Track changes
- Team collaboration
- Rollback if needed
- CI/CD integration

---

# Create a requirements.txt File

List project dependencies.

Example:

```
boto3

botocore
```

Install them with:

```bash
pip install -r requirements.txt
```

---

# Use Virtual Environments

Create an isolated Python environment.

```bash
python -m venv venv
```

Activate it.

Windows:

```bash
venv\Scripts\activate
```

Linux/macOS:

```bash
source venv/bin/activate
```

Benefits:

- Dependency isolation
- Reproducible environments
- Cleaner projects

---

# Protect Sensitive Files

Example `.gitignore`

```gitignore
venv/

__pycache__/

*.pyc

.env

.aws/

logs/
```

Never commit credentials or temporary files to Git.

---

# Test Before Production

Always test automation:

- Development environment
- Staging environment
- Small resource set

Only then deploy to production.

---

# Monitor Your Automation

Monitor:

- Script execution
- Errors
- AWS API failures
- Performance
- Resource usage

Consider using:

- CloudWatch Logs
- CloudWatch Metrics
- CloudTrail

---

# Document Your Scripts

Every project should include:

- Purpose
- Requirements
- Installation steps
- Usage instructions
- Examples

Example:

```
README.md
```

Good documentation helps other developers understand and use your automation.

---

# Real-World DevOps Workflow

```
Plan

↓

Develop

↓

Test

↓

Commit to Git

↓

CI/CD Pipeline

↓

Deploy

↓

Monitor

↓

Improve
```

This workflow helps ensure reliable and repeatable automation.

---

# Best Practices Checklist

✅ Use IAM Roles

✅ Never hardcode credentials

✅ Use configuration files

✅ Handle exceptions

✅ Log important events

✅ Use functions

✅ Validate input

✅ Test before production

✅ Use Git

✅ Use virtual environments

✅ Create documentation

✅ Follow least privilege

---

# Summary

In this lesson, you learned:

- How to organize automation projects
- How to secure AWS credentials
- Why IAM Roles are preferred
- How to write reusable code
- Why logging and exception handling matter
- How to protect sensitive information
- How to prepare automation for production

Following these best practices will help you build automation that is secure, maintainable, and suitable for real-world DevOps environments.

---

# 💻 Practice Exercises

### Exercise 1

Refactor an existing AWS script by moving reusable values into a `config.py` file.

---

### Exercise 2

Create a `.gitignore` file for an AWS automation project.

---

### Exercise 3

Convert repetitive EC2 operations into reusable Python functions.

---

### Exercise 4

Create a `requirements.txt` file for a project that uses boto3.

---

### Exercise 5

Set up a Python virtual environment and install boto3 inside it.

---

# 🚀 Mini Challenge

Create a **Production-Ready AWS Automation Project** with the following structure:

```
aws-project/
│
├── app.py
├── config.py
├── ec2.py
├── s3.py
├── logger.py
├── requirements.txt
├── .gitignore
├── README.md
└── logs/
```

Your project should:

- Use a virtual environment
- Read configuration from `config.py`
- Reuse boto3 clients
- Handle exceptions
- Log all important actions
- Avoid hardcoded credentials
- Follow the Principle of Least Privilege

---

# Key Takeaways

- Good automation is secure, reusable, and maintainable.
- Never hardcode AWS credentials in your code.
- Use IAM Roles whenever possible instead of long-term Access Keys.
- Organize projects into logical modules and configuration files.
- Use logging, exception handling, and input validation to build reliable scripts.
- Protect sensitive files with `.gitignore` and version control your projects with Git.
- Following best practices makes your automation easier to maintain, scale, and deploy in production environments.
