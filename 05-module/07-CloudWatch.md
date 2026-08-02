# 07 - Amazon CloudWatch Automation with boto3

## 📖 Introduction

Monitoring is one of the most important responsibilities of a DevOps Engineer. Deploying applications is only the beginning—you also need to monitor the health, performance, and availability of your infrastructure.

**Amazon CloudWatch** is AWS's monitoring and observability service. It collects metrics, logs, and events from AWS resources and applications, helping you identify issues before they impact users.

Using **boto3**, you can automate monitoring tasks such as retrieving CPU utilization, creating alarms, publishing custom metrics, and generating monitoring reports.

In this lesson, you'll learn how to work with CloudWatch using Python.

---

# 🎯 Learning Objectives

After completing this lesson, you will be able to:

- Connect to Amazon CloudWatch
- Understand CloudWatch metrics
- Retrieve EC2 metrics
- Retrieve S3 metrics
- Publish custom metrics
- Create CloudWatch alarms
- List CloudWatch alarms
- Delete CloudWatch alarms
- Handle CloudWatch exceptions
- Follow monitoring best practices

---

# What is Amazon CloudWatch?

Amazon CloudWatch is AWS's monitoring and observability service.

It helps monitor:

- EC2 Instances
- Lambda Functions
- ECS Services
- EKS Clusters
- RDS Databases
- S3 Buckets
- Load Balancers
- Custom Applications

CloudWatch collects:

- Metrics
- Logs
- Events
- Alarms

---

# CloudWatch Components

```
AWS Resources
       │
       ▼
   CloudWatch
       │
       ├── Metrics
       ├── Logs
       ├── Events
       └── Alarms
```

---

# What are Metrics?

Metrics are numerical measurements collected over time.

Examples:

- CPU Utilization
- Network In
- Network Out
- Disk Read Operations
- Disk Write Operations
- Status Check Failed
- Memory Usage (Custom Metric)

CloudWatch automatically collects many AWS service metrics.

---

# Creating a CloudWatch Client

```python
import boto3

cloudwatch = boto3.client("cloudwatch")
```

---

# Listing Available Metrics

```python
import boto3

cloudwatch = boto3.client("cloudwatch")

response = cloudwatch.list_metrics()

for metric in response["Metrics"]:
    print(metric["MetricName"])
```

This displays the available metrics in your AWS account.

---

# Retrieving EC2 CPU Utilization

The following example retrieves CPU utilization for an EC2 instance.

```python
import boto3
from datetime import datetime, timedelta, timezone

cloudwatch = boto3.client("cloudwatch")

response = cloudwatch.get_metric_statistics(
    Namespace="AWS/EC2",
    MetricName="CPUUtilization",
    Dimensions=[
        {
            "Name": "InstanceId",
            "Value": "i-0123456789abcdef0"
        }
    ],
    StartTime=datetime.now(timezone.utc) - timedelta(hours=1),
    EndTime=datetime.now(timezone.utc),
    Period=300,
    Statistics=["Average"]
)

print(response["Datapoints"])
```

Example output:

```python
[
    {
        "Average": 18.45,
        "Timestamp": "2026-08-01T12:00:00Z"
    }
]
```

---

# Retrieving Network In

```python
response = cloudwatch.get_metric_statistics(
    Namespace="AWS/EC2",
    MetricName="NetworkIn",
    Dimensions=[
        {
            "Name": "InstanceId",
            "Value": "i-0123456789abcdef0"
        }
    ],
    StartTime=datetime.now(timezone.utc) - timedelta(hours=1),
    EndTime=datetime.now(timezone.utc),
    Period=300,
    Statistics=["Sum"]
)
```

---

# Publishing a Custom Metric

Applications can send their own metrics to CloudWatch.

```python
import boto3

cloudwatch = boto3.client("cloudwatch")

cloudwatch.put_metric_data(
    Namespace="MyApplication",
    MetricData=[
        {
            "MetricName": "ActiveUsers",
            "Value": 250,
            "Unit": "Count"
        }
    ]
)

print("Custom metric published.")
```

---

# Creating a CloudWatch Alarm

The following alarm triggers when CPU utilization exceeds 80%.

```python
import boto3

cloudwatch = boto3.client("cloudwatch")

cloudwatch.put_metric_alarm(
    AlarmName="HighCPUAlarm",
    MetricName="CPUUtilization",
    Namespace="AWS/EC2",
    Statistic="Average",
    Period=300,
    Threshold=80,
    ComparisonOperator="GreaterThanThreshold",
    EvaluationPeriods=2,
    Dimensions=[
        {
            "Name": "InstanceId",
            "Value": "i-0123456789abcdef0"
        }
    ]
)

print("Alarm created.")
```

> **Note:** In production, alarms often include actions such as sending SNS notifications or triggering Auto Scaling.

---

# Listing CloudWatch Alarms

```python
import boto3

cloudwatch = boto3.client("cloudwatch")

response = cloudwatch.describe_alarms()

for alarm in response["MetricAlarms"]:
    print(alarm["AlarmName"])
```

---

# Deleting an Alarm

```python
import boto3

cloudwatch = boto3.client("cloudwatch")

cloudwatch.delete_alarms(
    AlarmNames=[
        "HighCPUAlarm"
    ]
)

print("Alarm deleted.")
```

---

# Working with CloudWatch Logs

CloudWatch Logs stores application and system logs.

Example:

```python
logs = boto3.client("logs")
```

List log groups:

```python
response = logs.describe_log_groups()

for group in response["logGroups"]:
    print(group["logGroupName"])
```

---

# Common CloudWatch Errors

## AccessDenied

Example:

```
AccessDenied
```

Cause:

The IAM user or role does not have CloudWatch permissions.

---

## ResourceNotFoundException

Example:

```
ResourceNotFoundException
```

Cause:

The specified metric, alarm, or log group does not exist.

---

## InvalidParameterValue

Example:

```
InvalidParameterValue
```

Cause:

One or more API parameters are incorrect.

---

## ThrottlingException

Example:

```
ThrottlingException
```

Cause:

Too many API requests were sent in a short period.

Solution:

Implement retries with exponential backoff.

---

# Best Practices

- Create alarms for critical resources.
- Monitor CPU, memory, disk, and network usage.
- Use custom metrics for application health.
- Store application logs in CloudWatch Logs.
- Configure SNS notifications for important alarms.
- Avoid excessive API requests.
- Regularly review alarms and remove unused ones.
- Use dashboards to visualize key metrics.

---

# Real-World DevOps Examples

CloudWatch automation is commonly used for:

- Monitoring EC2 CPU utilization
- Monitoring application logs
- Sending high CPU alerts
- Tracking API response times
- Monitoring Auto Scaling groups
- Building infrastructure dashboards
- Monitoring Lambda execution
- Detecting unhealthy resources

---

# Summary

In this lesson, you learned:

- What Amazon CloudWatch is
- How to retrieve CloudWatch metrics
- How to publish custom metrics
- How to create, list, and delete alarms
- How to access CloudWatch Logs
- Common CloudWatch errors
- Monitoring best practices

In the next lesson, you'll learn how to write robust AWS automation scripts by implementing proper exception handling, retries, and logging with boto3.

---

# 💻 Practice Exercises

### Exercise 1

Write a Python script that lists all available CloudWatch metrics.

---

### Exercise 2

Retrieve the average CPU utilization for an EC2 instance over the last hour.

---

### Exercise 3

Publish a custom metric named `WebsiteVisitors` with a value of `500`.

---

### Exercise 4

Create a CloudWatch alarm that triggers when CPU utilization exceeds 70%.

---

### Exercise 5

List all CloudWatch log groups in your AWS account.

---

# 🚀 Mini Challenge

Create an **EC2 Monitoring Dashboard Script** that displays:

- Instance ID
- CPU Utilization
- Network In
- Network Out
- Current Alarm Status

**Sample Output**

```
Instance ID           CPU (%)   Network In   Network Out   Alarm
-------------------------------------------------------------------
i-0123456789abcd123    12.4      2.5 MB       1.8 MB        OK
i-0fedcba987654321     87.6      8.9 MB       6.2 MB        HighCPUAlarm
```

> **Bonus:** Export the report to a CSV file for daily monitoring.

---

# Key Takeaways

- Amazon CloudWatch is AWS's monitoring and observability service.
- Metrics help monitor the health and performance of AWS resources.
- boto3 can retrieve metrics, publish custom metrics, and manage alarms.
- CloudWatch Logs centralizes application and system logs.
- Alarms help detect issues automatically and can trigger notifications or automated actions.
- Monitoring and alerting are essential skills for every DevOps Engineer.
- Effective CloudWatch automation improves system reliability and operational visibility.
