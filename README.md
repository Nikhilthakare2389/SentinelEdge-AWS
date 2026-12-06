# SentinelEdge – Secure and Highly Available AWS Web Infrastructure

A professional AWS cloud infrastructure project demonstrating secure networking, high availability, web application protection, DNS management, HTTPS encryption, threat detection, audit logging, and centralized monitoring.

## Project Overview

SentinelEdge is a secure and highly available AWS web infrastructure project. It combines private EC2 instances, Application Load Balancing, Auto Scaling, AWS WAF, CloudFront, Route 53, ACM, GuardDuty, CloudTrail, and CloudWatch to demonstrate practical cloud security and infrastructure management.

## Architecture

```text
                    Internet Users
                          |
                    Amazon Route 53
                     Custom DNS
                          |
                    Amazon CloudFront
                     HTTPS / CDN
                          |
                Application Load Balancer
                          |
                  AWS WAF (Regional)
                          |
                 Auto Scaling Group
                    /          \
             Private EC2    Private EC2
             Web Server 1   Web Server 2
                    |
                 Private VPC
                    |
            VPC Endpoints (SSM/S3)

Security: AWS Shield Standard
Certificates: AWS Certificate Manager
Threat Detection: Amazon GuardDuty
Audit Logging: AWS CloudTrail
Monitoring: Amazon CloudWatch
Notifications: Amazon SNS
```

## AWS Services and Implementation

| AWS Service | Implementation |
|---|---|
| Amazon VPC | Private network infrastructure |
| Amazon EC2 | Two private web servers |
| Application Load Balancer | Distributes incoming web traffic |
| Auto Scaling Group | Minimum 2, desired 2, maximum 4 |
| Target Tracking | CPU utilization target of 50% |
| AWS WAF | Regional Web ACL associated with ALB |
| Amazon CloudFront | CDN distribution and HTTPS viewer redirect |
| Amazon Route 53 | Custom-domain DNS configuration |
| AWS Certificate Manager | SSL/TLS certificate configuration |
| Amazon GuardDuty | Threat detection enabled |
| AWS CloudTrail | AWS account activity auditing configured |
| AWS Shield Standard | Automatic baseline DDoS protection for supported services |
| AWS Systems Manager | Private EC2 management using Session Manager |
| VPC Endpoints | SSM, SSMMessages, EC2Messages and S3 |
| Amazon CloudWatch | Monitoring dashboard and ALB 5XX alarm |
| Amazon SNS | Email notifications using SecureShield-Alerts |

## Security Implementation

### 1. AWS WAF – Web Application Protection

- Web ACL: `SecureShield-WAF`
- Associated resource: `SecureShield-ALB`
- AWS Managed Rules for common web attacks.
- SQL injection and known-bad-input protection.
- Linux-related managed rules.
- Custom IP and geographic rules.
- Rate-based and request-body-size rules in Count mode.

**Important:** Count-mode rules monitor matching requests without blocking them.

### 2. Amazon GuardDuty – Threat Detection

GuardDuty is enabled to help identify suspicious activity and potential threats in the AWS environment.

- Threat detection and security findings.
- Monitoring for potentially malicious activity.
- Centralized security visibility through GuardDuty findings.

### 3. AWS CloudTrail – Audit Logging

CloudTrail is configured to record AWS account activity and API events.

- Tracks account activity.
- Records AWS API actions.
- Helps investigate infrastructure changes.
- Supports security auditing and operational troubleshooting.

### 4. Amazon Route 53 – DNS Management

- Custom-domain DNS configuration.
- DNS records direct users toward the CloudFront distribution.
- Provides domain-based access to the application.

### 5. AWS Certificate Manager – SSL/TLS

- ACM certificate configured for the custom domain.
- Certificate integrated with CloudFront.
- Supports secure HTTPS connections.

### 6. AWS Shield Standard – DDoS Protection

AWS Shield Standard provides automatic baseline DDoS protection for supported AWS services. Shield Advanced is not configured.

### 7. Network Security

- Private EC2 instances without public IP addresses.
- Private subnet deployment.
- Security-group-based traffic restrictions.
- Systems Manager Session Manager for administrative access.
- VPC endpoints for private AWS service connectivity.

## Load Balancing and Auto Scaling

**Auto Scaling Group:** `SecureShield-ASG`

| Configuration | Value |
|---|---|
| Minimum capacity | 2 |
| Desired capacity | 2 |
| Maximum capacity | 4 |
| Scaling policy | Target tracking |
| CPU target | 50% |
| Subnets | Two private subnets |

## CloudFront CDN

**Distribution:** `SecureShield-CDN`

- Distribution created and enabled.
- Origin: `SecureShield-ALB`
- Origin protocol: HTTP.
- Viewer protocol policy: Redirect HTTP to HTTPS.
- Custom-domain HTTPS configured using ACM.

## Monitoring and Notifications

**CloudWatch Dashboard:** `SecureShield-Monitoring`

Configured monitoring widgets:

- ALB RequestCount
- HealthyHostCount
- WAF AllowedRequests
- WAF BlockedRequests

**CloudWatch Alarm:** `SecureShield-ALB-5XX-Alarm`

- Metric: HTTPCode_ELB_5XX_Count
- Evaluation period: 5 minutes
- Threshold: 5 or more errors
- Notification destination: `SecureShield-Alerts` SNS topic

## Repository Structure

```text
SentinelEdge/
│
├── README.md
├── architecture/
│   └── architecture-diagram.png
│
├── screenshots/
│   ├── 01-alb.png
│   ├── 02-ec2.png
│   ├── 03-autoscaling.png
│   ├── 04-waf.png
│   ├── 05-cloudfront.png
│   ├── 06-cloudwatch-dashboard.png
│   ├── 07-cloudwatch-alarm.png
│   ├── 08-vpc-endpoints.png
│   ├── 09-session-manager.png
│   ├── 10-route53.png
│   ├── 11-acm-certificate.png
│   ├── 12-guardduty.png
│   └── 13-cloudtrail.png
│
└── docs/
    └── implementation-notes.md
```

## Future Improvements

- Validate CloudFront-to-ALB origin delivery.
- Review WAF Count-mode rules before considering enforcement changes.
- Improve security reporting and monitoring.
- Expand audit-log retention and analysis.

## Project Outcome

SentinelEdge demonstrates a practical AWS infrastructure implementation combining:

- Secure VPC networking and private compute.
- Load balancing and automatic scaling.
- Web application firewall protection.
- CDN delivery and HTTPS.
- Custom DNS and SSL/TLS certificates.
- Threat detection using GuardDuty.
- Audit logging using CloudTrail.
- Centralized monitoring and SNS notifications.

---

**Project:** SentinelEdge  
**Cloud Platform:** Amazon Web Services (AWS)  
**AWS Region:** Asia Pacific (Sydney) – `ap-southeast-2`  
**Focus:** Cloud Security | AWS Networking | High Availability | Threat Detection | DNS | SSL/TLS | Monitoring

*Implementation claims should be supported by screenshots from the AWS console. CloudTrail trail configuration and GuardDuty coverage can vary by region and account.*
