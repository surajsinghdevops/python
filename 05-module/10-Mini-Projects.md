# 10 - AWS Automation Mini Projects

## 📖 Introduction

Now that you've learned how to automate AWS services using **boto3**, it's time to apply those skills to practical projects.

Mini projects are an excellent way to reinforce your understanding of AWS automation and prepare for real-world DevOps tasks. These projects combine multiple concepts you've learned throughout this module, including EC2, S3, IAM, CloudWatch, error handling, and best practices.

By completing these projects, you'll gain hands-on experience building automation scripts similar to those used by DevOps Engineers in production environments.

---

# 🎯 Learning Objectives

After completing these mini projects, you will be able to:

- Build complete AWS automation scripts
- Combine multiple AWS services in a single project
- Write reusable and maintainable code
- Implement proper error handling and logging
- Improve problem-solving skills
- Prepare for real-world DevOps automation tasks

---

# 📁 Project 1 - EC2 Inventory Tool

## Objective

Create a script that lists all EC2 instances in your AWS account.

### Display

- Instance ID
- Name Tag
- Instance Type
- State
- Public IP
- Private IP
- Availability Zone

### Sample Output

```
--------------------------------------------------------------
Instance ID        Name       State      Type       Public IP
--------------------------------------------------------------
i-01234abcd...     Web-01     running    t3.micro   54.xx.xx.xx
i-04567efgh...     App-01     stopped    t2.micro   No Public IP
```

### Skills Used

- boto3 EC2 Client
- Loops
- Dictionaries
- Tags
- Exception Handling

---

# 📁 Project 2 - S3 Bucket Explorer

## Objective

Display all S3 buckets and list the files inside each bucket.

### Display

- Bucket Name
- Number of Objects
- File Name
- File Size
- Last Modified Date

### Sample Output

```
Bucket: backups

backup.zip

database.sql

logs.txt
```

### Skills Used

- S3 Client
- Object Listing
- Loops
- Metadata Retrieval

---

# 📁 Project 3 - EC2 Start/Stop Manager

## Objective

Create a menu-driven program.

```
1. Start EC2

2. Stop EC2

3. Reboot EC2

4. Exit
```

User enters an Instance ID and selects an action.

### Skills Used

- Functions
- User Input
- EC2 Automation
- Exception Handling

---

# 📁 Project 4 - AWS Resource Inventory

## Objective

Generate an inventory report containing:

- EC2 Instances
- S3 Buckets
- IAM Users

### Sample Output

```
AWS Resource Inventory

EC2 Instances : 6

S3 Buckets    : 4

IAM Users     : 9
```

### Skills Used

- EC2
- S3
- IAM
- Functions

---

# 📁 Project 5 - CloudWatch CPU Monitor

## Objective

Retrieve CPU utilization for all running EC2 instances.

Display:

- Instance ID
- CPU %
- Current State

### Sample Output

```
Instance ID      CPU %

i-01234abcd      18.4

i-04567efgh      76.2
```

### Skills Used

- CloudWatch
- EC2
- Metrics
- Date & Time

---

# 📁 Project 6 - S3 Backup Utility

## Objective

Upload an entire folder to an S3 bucket.

Features:

- Upload multiple files
- Skip missing files
- Display upload progress
- Generate upload summary

### Sample Output

```
Uploading...

report.pdf

backup.zip

config.json

Completed.

3 Files Uploaded.
```

### Skills Used

- File Handling
- S3 Upload
- Loops
- Exception Handling

---

# 📁 Project 7 - IAM User Report

## Objective

Generate a report of all IAM users.

Display:

- Username
- Creation Date
- Number of Access Keys
- MFA Enabled

### Sample Output

```
User           Created

admin          2025-01-10

developer      2025-02-15

devops         2025-03-01
```

### Skills Used

- IAM
- Loops
- Reports

---

# 📁 Project 8 - Unused EBS Volume Finder

## Objective

Find unattached EBS volumes.

Display:

- Volume ID
- Size
- Availability Zone
- Creation Date

### Sample Output

```
vol-01234abcd

20 GB

ap-south-1a
```

### Skills Used

- EC2 API
- Filtering
- Cost Optimization

---

# 📁 Project 9 - EC2 Health Checker

## Objective

Generate a health report.

Display:

- Instance Name
- Instance ID
- Running/Stopped
- Public IP
- Status Checks

### Sample Output

```
Server       Status

Web-01       Healthy

App-01       Stopped
```

### Skills Used

- EC2
- CloudWatch
- Reporting

---

# 📁 Project 10 - AWS Cost Optimization Report

## Objective

Generate a report showing:

- Stopped Instances
- Unattached Volumes
- Unused Elastic IPs

### Sample Output

```
Cost Optimization Report

Stopped EC2 : 4

Unused EBS  : 3

Unused EIP  : 2
```

### Skills Used

- EC2
- Elastic IP
- EBS
- Inventory

---

# 🏆 Bonus Challenges

Try adding these features to your projects:

- Export reports to CSV
- Export reports to JSON
- Save logs to a file
- Add colored terminal output
- Add timestamps
- Accept command-line arguments
- Read configuration from a file
- Send email notifications
- Upload reports to S3
- Schedule scripts using Cron or Windows Task Scheduler

---

# 📂 Suggested Project Structure

```
project/
│
├── app.py
├── config.py
├── ec2.py
├── s3.py
├── iam.py
├── cloudwatch.py
├── utils.py
├── logger.py
├── requirements.txt
├── README.md
└── logs/
```

---

# 💡 Project Development Tips

Before starting each project:

- Understand the problem statement.
- Break the project into smaller tasks.
- Reuse functions wherever possible.
- Validate user input.
- Handle exceptions gracefully.
- Test using a development AWS account.
- Add logging for important actions.
- Document how to run the project.

---

# 📝 Recommended Workflow

```
Understand Problem

↓

Design Solution

↓

Write Code

↓

Test

↓

Debug

↓

Refactor

↓

Document

↓

Push to GitHub
```

Following this workflow helps produce cleaner and more reliable automation scripts.

---

# 🎯 Skills You'll Practice

By completing these projects, you'll strengthen your understanding of:

- Python Programming
- boto3
- EC2 Automation
- S3 Automation
- IAM Automation
- CloudWatch Monitoring
- Exception Handling
- Logging
- File Handling
- Report Generation
- AWS Best Practices

---

# 🚀 Final Challenge

Build an **AWS Automation Dashboard** that combines multiple AWS services into one menu-driven application.

### Features

```
=============================
 AWS AUTOMATION DASHBOARD
=============================

1. EC2 Inventory

2. Start EC2

3. Stop EC2

4. List S3 Buckets

5. Upload File to S3

6. IAM Users

7. CloudWatch CPU Report

8. Cost Optimization Report

9. Exit
```

### Bonus Features

- User-friendly menu
- Logging
- CSV export
- JSON export
- Exception handling
- Configuration file
- Colored terminal output
- Progress messages

This project combines everything you've learned in this module and serves as an excellent portfolio project for aspiring DevOps Engineers.

---

# 🏁 Module Completion Checklist

Before moving to the next module, make sure you can:

- ✅ Connect Python to AWS using boto3
- ✅ Configure AWS credentials securely
- ✅ Automate EC2 operations
- ✅ Automate S3 operations
- ✅ Manage IAM users and roles
- ✅ Retrieve CloudWatch metrics
- ✅ Handle AWS exceptions
- ✅ Apply AWS automation best practices
- ✅ Build complete automation projects

Congratulations! 🎉 You have completed the practical portion of **Module 5 – AWS Automation with Python (boto3)** and are now ready to build larger, real-world DevOps automation solutions.
