# Module 5 – Projects

## 📖 Introduction

Welcome to the projects section of **Module 5 – AWS Automation with Python (boto3)**.

These projects are designed to simulate real-world DevOps and Cloud Engineering tasks. Each project combines multiple AWS services and Python concepts you've learned throughout this module.

By completing these projects, you'll gain practical experience with AWS automation, improve your problem-solving skills, and build a strong portfolio for DevOps, Cloud, and Platform Engineering roles.

> **Prerequisites**
>
> Before starting these projects, you should be comfortable with:
>
> - Python fundamentals
> - Functions and modules
> - Exception handling
> - File handling
> - APIs
> - AWS CLI
> - boto3
> - EC2, S3, IAM, and CloudWatch basics

---

# 🚀 Project 1 – EC2 Inventory Manager

## Objective

Build a tool that generates a detailed inventory of all EC2 instances.

## Features

- List all EC2 instances
- Display:
  - Instance ID
  - Name Tag
  - Instance Type
  - State
  - Public IP
  - Private IP
  - Availability Zone
- Export report to CSV

## Skills Practiced

- EC2 Automation
- CSV
- Loops
- Dictionaries
- File Handling

---

# 🚀 Project 2 – Smart EC2 Power Manager

## Objective

Create a menu-driven application for managing EC2 instances.

## Features

```
1. List Instances

2. Start Instance

3. Stop Instance

4. Reboot Instance

5. Terminate Instance

6. Exit
```

### Bonus

- Confirm before termination
- Log every operation
- Handle invalid Instance IDs

## Skills Practiced

- Functions
- User Input
- Exception Handling
- Logging

---

# 🚀 Project 3 – S3 Backup & Restore Tool

## Objective

Create a backup utility that uploads files to Amazon S3 and restores them when needed.

## Features

- Upload files
- Download files
- List bucket contents
- Delete objects
- Display upload progress
- Retry failed uploads

## Bonus

- Backup an entire directory
- Skip duplicate files

## Skills Practiced

- S3 Automation
- File Handling
- Exception Handling

---

# 🚀 Project 4 – AWS Resource Inventory Generator

## Objective

Generate a complete AWS infrastructure report.

## Include

- EC2 Instances
- S3 Buckets
- IAM Users
- VPCs
- Subnets
- Security Groups
- EBS Volumes
- Elastic IPs

## Export

- CSV
- JSON

## Skills Practiced

- Multiple AWS Services
- Reporting
- JSON
- CSV

---

# 🚀 Project 5 – CloudWatch Monitoring Dashboard

## Objective

Create a monitoring dashboard using CloudWatch metrics.

## Display

- Instance ID
- CPU Utilization
- Network In
- Network Out
- Current Status
- Alarm Status

## Bonus

- Generate daily reports
- Export CSV
- Highlight high CPU usage

## Skills Practiced

- CloudWatch
- Reporting
- Monitoring

---

# 🚀 Project 6 – IAM Security Auditor

## Objective

Audit IAM resources for security issues.

## Detect

- Users without MFA
- Old Access Keys
- Administrator Users
- Unused Users
- Attached Policies

## Generate Report

```
Security Audit

Users without MFA : 2

Old Keys          : 3

Admin Users       : 1
```

## Skills Practiced

- IAM
- Security
- Reporting

---

# 🚀 Project 7 – AWS Cost Optimization Analyzer

## Objective

Identify resources that may be increasing AWS costs.

## Detect

- Stopped EC2 Instances
- Unattached EBS Volumes
- Unused Elastic IPs
- Old Snapshots

## Bonus

Estimate potential monthly savings.

## Skills Practiced

- EC2
- EBS
- Cost Optimization

---

# 🚀 Project 8 – Daily AWS Report Generator

## Objective

Generate a daily infrastructure summary.

## Include

- EC2 Summary
- S3 Summary
- IAM Summary
- CloudWatch Summary
- Cost Optimization Report

## Export

- CSV
- JSON

## Bonus

- Upload reports to S3
- Schedule automatic execution

## Skills Practiced

- Reporting
- JSON
- CSV
- Automation

---

# 🚀 Project 9 – AWS Resource Tagging Tool

## Objective

Automatically apply standard tags to AWS resources.

## Supported Resources

- EC2
- EBS
- S3
- Snapshots

## Example Tags

```
Environment = Development

Project = SchoolManagement

Owner = DevOps

ManagedBy = Python
```

## Bonus

- Remove unwanted tags
- Update existing tags
- Read tags from a configuration file

## Skills Practiced

- Resource Management
- Automation
- Configuration

---

# 🚀 Project 10 – AWS Cloud Management Console (CLI)

## Objective

Build a complete menu-driven AWS management application.

## Dashboard

```
====================================
 AWS CLOUD MANAGEMENT CONSOLE
====================================

1. EC2 Management

2. S3 Management

3. IAM Management

4. CloudWatch Monitoring

5. Infrastructure Inventory

6. Security Audit

7. Cost Optimization

8. Generate Reports

9. Settings

10. Exit
```

## Functional Requirements

### EC2

- List Instances
- Start Instance
- Stop Instance
- Reboot Instance
- Terminate Instance

### S3

- List Buckets
- Upload File
- Download File
- Delete Object

### IAM

- List Users
- Create User
- Delete User
- List Roles

### CloudWatch

- CPU Report
- Alarm Status
- List Metrics

### Reports

- CSV Export
- JSON Export

---

# ⭐ Capstone Project

## Enterprise AWS Automation Platform

Build a modular Python application that combines everything you've learned in this module.

### Suggested Folder Structure

```
enterprise-aws-platform/
│
├── app.py
├── config.py
├── settings.py
├── logger.py
├── utils.py
├── requirements.txt
├── README.md
│
├── ec2/
│   ├── inventory.py
│   ├── lifecycle.py
│   └── monitoring.py
│
├── s3/
│   ├── backup.py
│   ├── explorer.py
│   └── restore.py
│
├── iam/
│   ├── users.py
│   ├── roles.py
│   └── audit.py
│
├── cloudwatch/
│   ├── metrics.py
│   ├── alarms.py
│   └── reports.py
│
├── reports/
│
├── logs/
│
└── tests/
```

## Features

### Infrastructure

- EC2 Inventory
- Resource Discovery
- Resource Tagging

### Storage

- S3 Backup
- File Restore
- Storage Reports

### Security

- IAM Audit
- Access Key Audit
- MFA Verification

### Monitoring

- CPU Monitoring
- Alarm Reports
- CloudWatch Metrics

### Reporting

- CSV Reports
- JSON Reports
- Daily Reports

### Logging

- File Logging
- Error Logging
- Activity Logs

### Configuration

- Configuration File
- Environment Variables
- Multiple AWS Profiles

---

# 💡 Best Practices

While developing these projects:

- Follow a modular project structure.
- Use virtual environments.
- Never hardcode AWS credentials.
- Handle exceptions gracefully.
- Log important operations.
- Validate user input.
- Export reports for future reference.
- Test scripts in a development AWS account.
- Document your project with a README.
- Push your work to GitHub regularly.

---

# 🎯 Skills You'll Gain

By completing these projects, you'll strengthen your skills in:

- Python Programming
- boto3
- AWS CLI
- EC2 Automation
- S3 Automation
- IAM Administration
- CloudWatch Monitoring
- Logging
- Exception Handling
- Configuration Management
- Report Generation
- Infrastructure Automation
- Cloud Security
- Cost Optimization

---

# 📂 Portfolio Suggestions

For each project, include:

- Project Description
- Features
- Folder Structure
- Installation Steps
- Requirements
- Screenshots (if applicable)
- Sample Output
- Technologies Used
- Future Improvements

A well-documented GitHub repository makes your projects easier to understand and demonstrates professionalism.

---

# 🏆 Module Completion Challenge

Before moving to the next module, build a project that includes all of the following:

- ✅ EC2 Automation
- ✅ S3 Automation
- ✅ IAM Automation
- ✅ CloudWatch Monitoring
- ✅ Error Handling
- ✅ Logging
- ✅ Configuration File
- ✅ CSV Export
- ✅ JSON Export
- ✅ Menu-Driven Interface
- ✅ Modular Project Structure

---

# 🎉 Congratulations!

You have successfully completed **Module 5 – AWS Automation with Python (boto3)**.

You now have the knowledge to automate common AWS tasks using Python and build practical cloud automation tools.

In **Module 6**, you'll move beyond AWS-specific automation and build **real DevOps automation projects** by combining Python with:

- Linux
- Docker
- Kubernetes
- Jenkins
- Terraform
- GitHub
- Monitoring tools
- CI/CD workflows

These projects will closely resemble the automation tasks performed by DevOps Engineers in production environments.
