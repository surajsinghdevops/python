# Module 5 – Exercises

## 📖 Instructions

These exercises are designed to reinforce the concepts covered in **Module 5 – AWS Automation with Python (boto3)**.

Try to solve each problem on your own before referring to the lesson notes. The goal is to develop practical cloud automation skills by writing Python scripts that interact with AWS services.

> **Note:** Perform these exercises in a personal AWS account or a sandbox environment. Avoid testing automation scripts in production unless you fully understand their impact.

---

# 🟢 Beginner Level

## Exercise 1 – Verify boto3 Installation

- Install boto3.
- Verify the installation.
- Print the installed boto3 version.

---

## Exercise 2 – Configure AWS Credentials

- Install the AWS CLI.
- Configure AWS credentials using `aws configure`.
- Verify the configuration by calling `sts.get_caller_identity()`.

---

## Exercise 3 – Create an S3 Client

- Create an S3 client.
- List all S3 buckets in your AWS account.

---

## Exercise 4 – Create an EC2 Client

- Create an EC2 client.
- Display all EC2 instance IDs.

---

## Exercise 5 – List IAM Users

Write a Python script that displays every IAM user in your AWS account.

---

# 🟡 Intermediate Level

## Exercise 6 – EC2 Inventory

Display the following details for every EC2 instance:

- Instance ID
- Name Tag
- Instance Type
- Current State
- Public IP Address

---

## Exercise 7 – Running Instances

Display only EC2 instances that are currently running.

---

## Exercise 8 – Start an EC2 Instance

Write a script that starts a stopped EC2 instance using its Instance ID.

---

## Exercise 9 – Stop an EC2 Instance

Write a script that stops a running EC2 instance.

---

## Exercise 10 – Reboot an EC2 Instance

Write a script that reboots an EC2 instance.

---

## Exercise 11 – Upload a File to S3

Upload a local file named `report.pdf` to an S3 bucket.

---

## Exercise 12 – Download a File from S3

Download an object from an S3 bucket and save it locally with a different filename.

---

## Exercise 13 – List S3 Objects

Display every object stored in an S3 bucket.

---

## Exercise 14 – Create an IAM User

Create an IAM user named `python-devops`.

---

## Exercise 15 – List IAM Roles

Display all IAM roles available in your AWS account.

---

# 🟠 Advanced Level

## Exercise 16 – Retrieve CPU Utilization

Retrieve the average CPU utilization of an EC2 instance for the last one hour using CloudWatch.

---

## Exercise 17 – Publish a Custom Metric

Publish a custom CloudWatch metric named `ApplicationUsers`.

---

## Exercise 18 – Create a CloudWatch Alarm

Create a CloudWatch alarm that triggers when CPU utilization exceeds 75%.

---

## Exercise 19 – Handle AWS Exceptions

Write a script that:

- Lists S3 buckets
- Handles `NoCredentialsError`
- Handles `ClientError`
- Displays user-friendly error messages

---

## Exercise 20 – Retry Failed Requests

Implement retry logic that retries an AWS API request three times before failing.

---

## Exercise 21 – Logging

Modify an AWS automation script to log all successful operations and errors using Python's `logging` module.

---

## Exercise 22 – Configuration File

Move the following values into a `config.py` file:

- AWS Region
- EC2 Instance ID
- S3 Bucket Name

Import these values into your main script.

---

## Exercise 23 – Virtual Environment

Create a Python virtual environment and install:

- boto3
- botocore

Verify that your project runs successfully inside the virtual environment.

---

## Exercise 24 – requirements.txt

Generate a `requirements.txt` file containing the dependencies required for your AWS automation project.

---

## Exercise 25 – Project Structure

Create the following project structure:

```
aws-project/
│
├── app.py
├── config.py
├── ec2.py
├── s3.py
├── iam.py
├── cloudwatch.py
├── logger.py
├── utils.py
├── requirements.txt
├── README.md
└── logs/
```

---

# 🔴 Challenge Exercises

## Challenge 1 – EC2 Inventory Report

Generate a report containing:

- Instance ID
- Name
- State
- Instance Type
- Public IP
- Availability Zone

Display the report in a neatly formatted table.

---

## Challenge 2 – S3 Bucket Explorer

Display:

- Bucket Name
- Object Name
- Object Size
- Last Modified Date

---

## Challenge 3 – IAM Audit

Generate a report containing:

- User Name
- Creation Date
- Number of Access Keys
- MFA Enabled

---

## Challenge 4 – AWS Resource Inventory

Generate an inventory report for:

- EC2
- S3
- IAM

Display the total count for each service.

---

## Challenge 5 – Cost Optimization

Find:

- Stopped EC2 instances
- Unattached EBS volumes
- Unused Elastic IPs

Display the results in a report.

---

## Challenge 6 – EC2 Health Report

Display:

- Instance ID
- CPU Utilization
- Current State
- Health Status

---

## Challenge 7 – Daily AWS Report

Generate a report containing:

- EC2 Summary
- S3 Summary
- IAM Summary
- CloudWatch Summary

Export the report to a CSV file.

---

## Challenge 8 – Menu-Driven AWS Dashboard

Build a command-line application with the following menu:

```
==============================
 AWS AUTOMATION DASHBOARD
==============================

1. EC2 Inventory

2. Start EC2

3. Stop EC2

4. S3 Explorer

5. Upload File

6. IAM Report

7. CloudWatch Metrics

8. Cost Optimization

9. Exit
```

---

## Challenge 9 – Error Recovery

Modify one of your projects to:

- Retry failed AWS API requests
- Log all exceptions
- Continue execution where possible

---

## Challenge 10 – Production-Ready Script

Choose one automation project and improve it by:

- Using a configuration file
- Adding logging
- Handling exceptions
- Validating user input
- Exporting results to CSV
- Writing a README
- Following AWS best practices

---

# 🏆 Final Assessment

Create a complete **AWS Cloud Management Console (CLI Version)**.

Your application should support:

- EC2 Management
- S3 Management
- IAM Management
- CloudWatch Monitoring
- AWS Resource Inventory
- Cost Optimization Report
- Security Audit
- CSV Report Export
- Logging
- Exception Handling
- Configuration File

### Bonus Features

- Colored terminal output
- JSON export
- Command-line arguments
- Scheduled execution
- Progress indicators
- Email notifications
- Unit tests

---

# ✅ Module Completion Checklist

Before moving to the next module, ensure you can confidently:

- Configure AWS credentials securely
- Connect Python applications to AWS using boto3
- Automate EC2 management
- Automate S3 operations
- Manage IAM users and roles
- Retrieve CloudWatch metrics
- Create CloudWatch alarms
- Handle AWS exceptions
- Apply AWS automation best practices
- Build complete automation scripts
- Organize production-ready Python projects

---

# 🎯 Congratulations!

If you've completed these exercises, you've built a strong foundation in **AWS automation using Python and boto3**.

You are now ready to move on to **Module 6 – Real DevOps Automation Projects**, where you'll combine Python with Linux, Docker, Kubernetes, Jenkins, Terraform, GitHub, and other DevOps tools to build end-to-end automation solutions.
