# 04 - EC2 Automation with boto3

## 📖 Introduction

Amazon Elastic Compute Cloud (**EC2**) is one of the most widely used AWS services. It allows you to launch virtual servers in the cloud within minutes.

In real-world DevOps environments, engineers rarely manage EC2 instances manually through the AWS Management Console. Instead, they automate common tasks such as launching, starting, stopping, rebooting, terminating, and monitoring instances using Python and **boto3**.

In this lesson, you'll learn how to automate EC2 management and build scripts that can save time, reduce manual effort, and improve consistency.

---

# 🎯 Learning Objectives

After completing this lesson, you will be able to:

- Connect to Amazon EC2 using boto3
- List EC2 instances
- Retrieve instance information
- Launch EC2 instances
- Start and stop instances
- Reboot instances
- Terminate instances
- Filter EC2 instances
- Handle EC2 API errors
- Follow EC2 automation best practices

---

# What is Amazon EC2?

Amazon EC2 (Elastic Compute Cloud) is a service that provides scalable virtual machines in the cloud.

You can:

- Launch servers
- Stop servers
- Start servers
- Reboot servers
- Terminate servers
- Resize servers
- Attach storage
- Configure networking

Everything can be automated using boto3.

---

# Creating an EC2 Client

```python
import boto3

ec2 = boto3.client("ec2")
```

This client gives access to all EC2 API operations.

---

# Listing All EC2 Instances

```python
import boto3

ec2 = boto3.client("ec2")

response = ec2.describe_instances()

print(response)
```

The response contains detailed information about every EC2 instance.

---

# Display Instance IDs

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
i-0a123456789abcdef

i-0f987654321abcdef
```

---

# Display Instance State

```python
import boto3

ec2 = boto3.client("ec2")

response = ec2.describe_instances()

for reservation in response["Reservations"]:
    for instance in reservation["Instances"]:
        print(
            instance["InstanceId"],
            instance["State"]["Name"]
        )
```

Example output:

```
i-0123456789abcd123 running

i-0fedcba987654321 stopped
```

---

# Display Public IP Address

```python
import boto3

ec2 = boto3.client("ec2")

response = ec2.describe_instances()

for reservation in response["Reservations"]:
    for instance in reservation["Instances"]:
        print(
            instance["InstanceId"],
            instance.get("PublicIpAddress", "No Public IP")
        )
```

Using `.get()` avoids errors if the instance does not have a public IP.

---

# Display Instance Type

```python
import boto3

ec2 = boto3.client("ec2")

response = ec2.describe_instances()

for reservation in response["Reservations"]:
    for instance in reservation["Instances"]:
        print(
            instance["InstanceId"],
            instance["InstanceType"]
        )
```

Example output:

```
i-0123456789abcd123 t3.micro

i-0fedcba987654321 t2.small
```

---

# Launching an EC2 Instance

The following example launches one EC2 instance.

```python
import boto3

ec2 = boto3.client("ec2")

response = ec2.run_instances(
    ImageId="ami-xxxxxxxx",
    InstanceType="t2.micro",
    MinCount=1,
    MaxCount=1
)

print(response)
```

> **Note:** Replace `ami-xxxxxxxx` with a valid Amazon Machine Image (AMI) ID for your AWS region.

---

# Launch an Instance with a Key Pair

```python
response = ec2.run_instances(
    ImageId="ami-xxxxxxxx",
    InstanceType="t2.micro",
    KeyName="my-keypair",
    MinCount=1,
    MaxCount=1
)
```

This allows you to connect to the instance using SSH.

---

# Starting an EC2 Instance

```python
import boto3

ec2 = boto3.client("ec2")

ec2.start_instances(
    InstanceIds=[
        "i-0123456789abcd123"
    ]
)

print("Instance started successfully.")
```

---

# Stopping an EC2 Instance

```python
import boto3

ec2 = boto3.client("ec2")

ec2.stop_instances(
    InstanceIds=[
        "i-0123456789abcd123"
    ]
)

print("Instance stopped successfully.")
```

Stopping an instance helps reduce AWS costs when the server is not in use.

---

# Rebooting an EC2 Instance

```python
import boto3

ec2 = boto3.client("ec2")

ec2.reboot_instances(
    InstanceIds=[
        "i-0123456789abcd123"
    ]
)

print("Instance rebooted successfully.")
```

---

# Terminating an EC2 Instance

```python
import boto3

ec2 = boto3.client("ec2")

ec2.terminate_instances(
    InstanceIds=[
        "i-0123456789abcd123"
    ]
)

print("Instance terminated.")
```

> **Warning:** Terminating an EC2 instance permanently deletes the instance. Unless the root EBS volume is configured to persist, the attached root storage is also deleted.

---

# Filtering Running Instances

Retrieve only instances that are currently running.

```python
import boto3

ec2 = boto3.client("ec2")

response = ec2.describe_instances(
    Filters=[
        {
            "Name": "instance-state-name",
            "Values": ["running"]
        }
    ]
)

for reservation in response["Reservations"]:
    for instance in reservation["Instances"]:
        print(instance["InstanceId"])
```

---

# Filtering by Instance Type

Display only `t2.micro` instances.

```python
response = ec2.describe_instances(
    Filters=[
        {
            "Name": "instance-type",
            "Values": ["t2.micro"]
        }
    ]
)
```

---

# Using EC2 Resources

You can also work with EC2 using the higher-level Resource interface.

```python
import boto3

ec2 = boto3.resource("ec2")

for instance in ec2.instances.all():
    print(instance.id)
```

---

# Starting an Instance Using Resources

```python
import boto3

ec2 = boto3.resource("ec2")

instance = ec2.Instance(
    "i-0123456789abcd123"
)

instance.start()
```

---

# Stopping an Instance Using Resources

```python
instance.stop()
```

---

# Common EC2 Errors

## UnauthorizedOperation

Example:

```
UnauthorizedOperation
```

Cause:

The IAM user does not have permission.

Solution:

Attach the required EC2 IAM policy.

---

## InvalidInstanceID.NotFound

Example:

```
InvalidInstanceID.NotFound
```

Cause:

The specified instance ID does not exist in the selected region.

---

## InsufficientInstanceCapacity

Example:

```
InsufficientInstanceCapacity
```

Cause:

AWS does not currently have enough capacity for the requested instance type in the selected Availability Zone.

Solution:

- Try another Availability Zone.
- Use a different instance type.

---

## InvalidAMI

Cause:

The specified AMI ID is incorrect or unavailable in the selected region.

---

# Best Practices

- Never hardcode AWS credentials.
- Use IAM roles whenever possible.
- Verify the AWS region before running automation scripts.
- Stop unused EC2 instances to reduce costs.
- Use tags to organize resources.
- Add exception handling for production scripts.
- Log important operations such as instance creation and termination.
- Test scripts in a non-production AWS account first.

---

# Real-World DevOps Examples

DevOps engineers commonly automate:

- Nightly shutdown of development servers
- Morning startup of development environments
- EC2 inventory generation
- Health monitoring scripts
- Automatic tagging of new instances
- Cost optimization reports
- Auto-remediation of unhealthy instances
- Scheduled backups

---

# Summary

In this lesson, you learned:

- How to connect to Amazon EC2
- How to list EC2 instances
- How to retrieve instance details
- How to launch EC2 instances
- How to start, stop, reboot, and terminate instances
- How to filter EC2 instances
- How to use EC2 Clients and Resources
- Common EC2 errors and solutions
- EC2 automation best practices

In the next lesson, you'll learn how to automate Amazon S3, including creating buckets, uploading files, downloading objects, and managing storage with boto3.

---

# 💻 Practice Exercises

### Exercise 1

Write a Python script that lists all EC2 instance IDs and their current states.

---

### Exercise 2

Display the public IP address and instance type of every EC2 instance.

---

### Exercise 3

Write a script that starts a stopped EC2 instance.

---

### Exercise 4

Write a script that stops all running EC2 instances in your AWS account.

> **Tip:** Use filters to retrieve only running instances before stopping them.

---

### Exercise 5

Write a script that lists only `t2.micro` instances using EC2 filters.

---

# 🚀 Mini Challenge

Create an **EC2 Inventory Report** that displays the following information in a formatted table:

- Instance ID
- Instance Name (from the `Name` tag)
- Instance Type
- Current State
- Public IP Address
- Availability Zone

**Sample Output**

```
Instance ID         Name         Type       State      Public IP        AZ
----------------------------------------------------------------------------
i-0123abcd...       WebServer    t3.micro   running    54.xx.xx.xx      ap-south-1a
i-0456efgh...       AppServer    t2.micro   stopped    No Public IP     ap-south-1b
```

---

# Key Takeaways

- EC2 is AWS's virtual machine service.
- boto3 can automate nearly every EC2 operation.
- `describe_instances()` retrieves detailed instance information.
- `run_instances()` launches new EC2 instances.
- You can start, stop, reboot, and terminate instances programmatically.
- Filters help retrieve only the instances you need.
- Proper IAM permissions are required for EC2 automation.
- Automation reduces manual work and helps optimize cloud costs.
