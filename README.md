# EC2 Monitor Logs Using AWS CloudTrail

Monitor and audit Amazon EC2 instance activities using **AWS CloudTrail** and store the logs securely in **Amazon S3**. This project demonstrates how to track EC2 API actions such as launching, starting, stopping, rebooting, and terminating instances for security, compliance, and auditing purposes.

---

## 📌 Project Overview

AWS CloudTrail records every API call made within your AWS account. By integrating CloudTrail with Amazon S3, all EC2 activities are automatically logged and archived for future analysis.

This project covers:

- Creating an Amazon S3 bucket for CloudTrail logs
- Configuring AWS CloudTrail
- Launching an EC2 instance
- Generating EC2 events
- Viewing CloudTrail Event History
- Verifying log files stored in Amazon S3

---

## 🏗️ Architecture

```
                EC2 Instance
                     │
        Start / Stop / Reboot / Launch
                     │
                     ▼
             AWS CloudTrail
                     │
      Records Management Events
                     │
                     ▼
              Amazon S3 Bucket
          Stores CloudTrail Logs
```

---

# AWS Services Used

- Amazon EC2
- AWS CloudTrail
- Amazon S3
- AWS IAM (Permissions)

---

# Prerequisites

Before starting, ensure you have:

- An AWS Account
- IAM user with permissions for:
  - EC2
  - S3
  - CloudTrail
- Basic understanding of AWS Console

---

# Project Workflow

1. Create an Amazon S3 bucket.
2. Configure AWS CloudTrail.
3. Launch an Amazon EC2 instance.
4. Perform EC2 operations.
5. View CloudTrail Event History.
6. Verify logs stored in Amazon S3.

---

# Step 1 — Log in to AWS

- Sign in to the AWS Management Console.
- Select the AWS Region where you want to create the project.
- Ensure access to:
  - Amazon EC2
  - Amazon S3
  - AWS CloudTrail

---

# Step 2 — Create an Amazon S3 Bucket

1. Open **Amazon S3**.
2. Click **Create bucket**.
3. Enter a globally unique bucket name.
4. Select the preferred AWS Region.
5. Leave the remaining settings as default.
6. Create the bucket.

This bucket will store all CloudTrail log files.

---

# Step 3 — Create a CloudTrail Trail

1. Open **AWS CloudTrail**.
2. Click **Create trail**.
3. Enter a trail name.

Example:

```
EC2-Activity-Trail
```

4. Select the S3 bucket created earlier.
5. Enable:

- **Management Events**
- **Read Events**
- **Write Events**

6. Leave other settings as default.
7. Create the trail.

CloudTrail will now begin recording AWS API activity.

---

# Step 4 — Launch an Amazon EC2 Instance

1. Open **Amazon EC2**.
2. Click **Launch Instance**.
3. Enter an instance name.
4. Select:

```
Amazon Linux 2023
```

5. Choose a **Free Tier Eligible** instance type.
6. Select or create a key pair.
7. Configure the Security Group:

- Allow SSH (Port 22)

8. Launch the instance.

Wait until the instance state becomes:

```
Running
```

---

# Step 5 — Generate EC2 Activities

Perform different EC2 operations to generate CloudTrail logs.

Examples:

- Launch Instance
- Stop Instance
- Start Instance
- Reboot Instance
- Terminate Instance (Optional)

Every action is automatically captured by CloudTrail.

---

# Step 6 — View CloudTrail Event History

1. Open **AWS CloudTrail**.
2. Select **Event History**.
3. Review the recorded events.

Typical events include:

- RunInstances
- StartInstances
- StopInstances
- RebootInstances
- TerminateInstances

---

# Step 7 — View Event Details

Select any event to view detailed information.

CloudTrail displays:

- Event Name
- Event Time
- Username
- AWS Service
- Source IP Address
- AWS Region
- Resource Name
- Request Parameters
- Response Elements

These details help identify:

- Who performed the action
- When it occurred
- Which resource was affected

---

# Step 8 — Verify CloudTrail Logs in Amazon S3

Open the configured S3 bucket.

Navigate through:

```
AWSLogs/
    Account-ID/
        CloudTrail/
            Region/
                Year/
                    Month/
                        Day/
```

You will find compressed log files:

```
.json.gz
```

These files contain complete JSON records of AWS API activities.

---

# Step 9 — Test and Verify

Repeat EC2 operations:

- Start
- Stop
- Reboot

Then verify:

### CloudTrail

- New events appear in Event History.

### Amazon S3

- New `.json.gz` log files are generated.

This confirms that CloudTrail is continuously monitoring your EC2 environment.

---

# Sample CloudTrail Events

| Event Name | Description |
|------------|-------------|
| RunInstances | EC2 instance launched |
| StartInstances | Instance started |
| StopInstances | Instance stopped |
| RebootInstances | Instance rebooted |
| TerminateInstances | Instance terminated |

---

# Project Directory (Optional)

```
EC2-Monitor-CloudTrail/
│
├── README.md
├── screenshots/
│   ├── s3-bucket.png
│   ├── cloudtrail-trail.png
│   ├── ec2-instance.png
│   ├── event-history.png
│   └── s3-logs.png
│
└── sample-logs/
    └── sample-event.json
```

---

# Benefits

- Centralized AWS activity logging
- Security auditing
- Compliance monitoring
- Operational troubleshooting
- User activity tracking
- Historical record of API calls
- Secure log storage in Amazon S3

---

# Learning Outcomes

After completing this project, you will understand how to:

- Configure AWS CloudTrail
- Store logs in Amazon S3
- Monitor EC2 activities
- Analyze CloudTrail Event History
- Audit AWS account activity
- Verify API events and user actions

---

# Result

The project successfully monitors Amazon EC2 instance activities using **AWS CloudTrail**. All significant EC2 operations—including launching, starting, stopping, rebooting, and terminating instances—are automatically recorded in **CloudTrail Event History** and securely stored in **Amazon S3**. This setup provides a reliable solution for auditing, monitoring, compliance, and security analysis within an AWS environment.

---

## Ankit Modanwal

**Ankit**

AWS Cloud | DevOps | Cloud Security Enthusiast
