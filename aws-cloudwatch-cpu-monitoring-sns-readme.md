# AWS EC2 CPU Monitoring and Email Alerting using CloudWatch & SNS

## Project Overview

This project demonstrates how to monitor CPU utilization on an Amazon EC2 instance using Amazon CloudWatch and send email notifications through Amazon Simple Notification Service (SNS) when CPU usage reaches a configured threshold.

## AWS Services Used

- **Amazon EC2** – Hosts the virtual server.
- **Amazon CloudWatch** – Monitors EC2 CPU utilization and evaluates alarm conditions.
- **Amazon SNS** – Sends email notifications when the alarm changes state.
- **AWS IAM** – Provides identity and access management for AWS resources.

## Architecture

```text
EC2 Instance
     |
     | CPU Utilization Metrics
     v
Amazon CloudWatch
     |
     | Alarm: CPU Utilization >= 70%
     v
Amazon SNS Topic
     |
     | Email Notification
     v
Subscribed Email Address
```

## Project Configuration

| Setting | Value |
|---|---|
| EC2 Name | CloudWatch-Lab-Server |
| Operating System | Amazon Linux 2023 |
| Instance Type | t3.micro |
| CloudWatch Metric | CPUUtilization |
| Statistic | Average |
| Period | 1 minute |
| Alarm Threshold | >= 70% |
| Alarm Name | High-CPU-Alarm-Lab |
| SNS Topic | CloudWatch-CPU-Alerts |

> Update these values if your friend used different resource names or settings.

## Implementation Steps

### 1. Launch an EC2 Instance

1. Open the Amazon EC2 console.
2. Launch an instance using Amazon Linux 2023.
3. Select the required instance type.
4. Configure the security group and launch the instance.
5. Confirm that the instance is running.

### 2. Create an SNS Topic

1. Open the Amazon SNS console.
2. Create a Standard topic named `CloudWatch-CPU-Alerts`.
3. Create an email subscription using an accessible email address.
4. Open the confirmation email and confirm the subscription.

### 3. Create a CloudWatch Alarm

1. Open the Amazon CloudWatch console.
2. Navigate to **Alarms** and choose **Create alarm**.
3. Select the EC2 `CPUUtilization` metric for your instance.
4. Set the statistic to **Average** and the period to **1 minute**.
5. Configure a static threshold of **Greater than or equal to 70%**.
6. Select the SNS topic `CloudWatch-CPU-Alerts` for the **In alarm** notification.
7. Name the alarm `High-CPU-Alarm-Lab` and create it.

### 4. Generate CPU Load

Connect to the EC2 instance. Install `stress-ng`:

```bash
sudo dnf install -y stress-ng
```

Generate CPU load:

```bash
stress-ng --cpu 2 --timeout 180s
```

The command runs a CPU stress test for 180 seconds. Adjust the CPU worker count if needed.

### 5. Verify the Alert

1. Open CloudWatch and monitor the alarm state.
2. Confirm that the alarm changes to **In alarm** when the CPU metric crosses the configured threshold.
3. Check the subscribed email inbox for the SNS notification.
4. After the stress test ends and the metric falls below the threshold, check whether the alarm returns to **OK**.

**Important:** Mark the CPU test and email notification as completed only after you have personally verified them.

## Screenshots

Add your own project screenshots in a folder named `screenshots/`, then update the image paths below.

```text
screenshots/
├── ec2-instance-running.png
├── sns-subscription-confirmed.png
├── cloudwatch-alarm-configuration.png
├── cloudwatch-alarm-in-alarm.png
└── sns-email-notification.png
```

Example Markdown image:

```markdown
![EC2 Instance Running](screenshots/ec2-instance-running.png)
```

Recommended screenshots:
- EC2 instance in the Running state.
- SNS email subscription in the Confirmed state.
- CloudWatch alarm configuration.
- CloudWatch alarm in the In alarm state during testing.
- SNS email notification received.

Only include screenshots that are genuine and belong to the project.

## Learning Outcomes

- Learned how to launch and manage an EC2 instance.
- Understood how CloudWatch collects and monitors EC2 metrics.
- Learned to configure CloudWatch alarms.
- Understood how SNS sends email notifications.
- Practiced testing and verifying an alerting workflow.

## Cleanup

To avoid unnecessary AWS charges:

1. Terminate the EC2 instance after completing the lab.
2. Delete the CloudWatch alarm.
3. Delete the SNS topic when it is no longer needed.

## Project Domain

**Cloud Computing | AWS Monitoring | Alerting and Notifications**
