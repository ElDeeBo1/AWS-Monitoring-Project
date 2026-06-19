# AWS Monitoring & Automation Platform

## Project Overview

This project demonstrates a highly available AWS infrastructure designed for web application hosting, monitoring, alerting, and log auditing.

The environment uses multiple AWS services to provide secure networking, load balancing, monitoring, alerting, storage, and auditing capabilities.

---
## Topology

<img width="1264" height="842" alt="image" src="https://github.com/user-attachments/assets/9d2fdb59-7402-4636-ad07-9afc66b1bf53" />

---

## Architecture

### Network Layer

* VPC: `10.0.0.0/16`

#### Public Subnets

* Public Subnet A: `10.0.0.0/24`
* Public Subnet B: `10.0.1.0/24`

#### Private Subnets

* Private Subnet A: `10.0.16.0/20`
* Private Subnet B: `10.0.32.0/20`

#### Networking Components

* Internet Gateway (IGW)
* Public Route Table
* Private Route Table

---

## Compute Layer

### Application Load Balancer (ALB)

The Application Load Balancer distributes incoming traffic across multiple EC2 instances to ensure high availability and fault tolerance.

### EC2 Instances

Two Amazon EC2 instances are deployed across private subnets.

Installed software:

* Docker
* Nginx
* CloudWatch Agent

---

## Security

### ALB Security Group (ALB-SG)

Allows:

* HTTP (80)
* HTTPS (443)

### Web Security Group (Web-SG)

Allows:

* HTTP (80)
* HTTPS (443)
* SSH (22) only from my public IP

---

## Monitoring & Alerting

### Amazon CloudWatch

Used for:

* CPU Monitoring
* Memory Monitoring
* Disk Monitoring
* Network Monitoring
* Log Collection

### CloudWatch Dashboard

Provides real-time visualization of:

* CPU Utilization
* Memory Usage
* Network Traffic
* Disk Metrics

### CloudWatch Alarm

Configured to trigger when:

```text
CPU Utilization > 70%
```

### Amazon EventBridge

Receives CloudWatch alarm state changes and forwards events to SNS.

### Amazon SNS

Sends email notifications when alarm thresholds are exceeded.

Notification Flow:

```text
CloudWatch Alarm
        ↓
   EventBridge
        ↓
      SNS
        ↓
 Email Notification
```

---

## Storage

### Amazon S3

Used as a media storage bucket for:

* Images
* Videos
* Application Assets
* Backups

---

## Auditing

### AWS CloudTrail

Tracks and records AWS API activity for auditing and security analysis.

Examples:

* EC2 actions
* S3 actions
* IAM activities
* Network changes

---

## AWS Services Used

* Amazon VPC
* Internet Gateway (IGW)
* Public Route Tables
* Private Route Tables
* Public Subnets
* Private Subnets
* Amazon EC2
* Application Load Balancer (ALB)
* Security Groups
* Docker
* Nginx
* Amazon CloudWatch
* CloudWatch Agent
* CloudWatch Dashboard
* CloudWatch Alarm
* Amazon EventBridge
* Amazon SNS
* Amazon S3
* AWS CloudTrail

---

## Architecture Benefits

* High Availability
* Load Balancing
* Secure Network Design
* Real-Time Monitoring
* Automated Email Alerts
* Centralized Logging
* Media Storage
* Infrastructure Auditing

