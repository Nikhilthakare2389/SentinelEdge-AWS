# SentinelEdge – Secure and Highly Available AWS Infrastructure

## Project Overview

SentinelEdge is an AWS cloud infrastructure project focused on building a secure, scalable, and highly available web application environment.

The project combines AWS networking, compute, application security, threat detection, auditing, and monitoring services. The main objective is to understand how different AWS services work together to protect cloud infrastructure and manage security risks.

## Project Objectives

- Build a secure AWS network architecture.
- Deploy web servers in private subnets.
- Configure load balancing and auto scaling.
- Protect web traffic using AWS WAF.
- Monitor suspicious activities using GuardDuty.
- Track account activity using CloudTrail.
- Configure custom DNS and SSL/TLS certificates.
- Monitor infrastructure performance and security events.
- Apply basic cloud security risk management practices.

## Architecture

```text
Internet Users
      |
  Route 53
      |
  CloudFront
      |
Application Load Balancer
      |
   AWS WAF
      |
 Auto Scaling Group
    /         \
 EC2 Server  EC2 Server
    \         /
    Private VPC

Security and Monitoring:
GuardDuty | CloudTrail
CloudWatch | SNS
ACM | AWS Shield Standard
Systems Manager | VPC Endpoints
```

The Regional WAF Web ACL is associated with the Application Load Balancer. CloudFront is configured in front of the ALB.

## AWS Services Used

| Service | Purpose |
|---|---|
| Amazon VPC | Network isolation |
| Amazon EC2 | Web server hosting |
| Application Load Balancer | Traffic distribution |
| Auto Scaling Group | Automatic scaling |
| AWS WAF | Web application protection |
| Amazon CloudFront | Content delivery |
| Amazon Route 53 | DNS management |
| AWS Certificate Manager | SSL/TLS certificates |
| Amazon GuardDuty | Threat detection |
| AWS CloudTrail | Account activity auditing |
| Amazon CloudWatch | Monitoring and alarms |
| Amazon SNS | Email notifications |
| AWS Shield Standard | Baseline DDoS protection |
| AWS Systems Manager | Secure instance management |
| VPC Endpoints | Private AWS service connectivity |

## 1. Network Infrastructure

Created an Amazon VPC with private subnets for hosting EC2 web servers.

Implemented:
- Private EC2 instances without public IP addresses.
- Security groups to control inbound traffic.
- Internet-facing Application Load Balancer.
- Systems Manager Session Manager for instance access.
- VPC endpoints for SSM and S3 connectivity.

## 2. Web Application Firewall

Created a Regional AWS WAF Web ACL named `SecureShield-WAF` and associated it with `SecureShield-ALB`.

Configured:
- AWS Managed Rules.
- Common web vulnerability protection.
- SQL injection protection.
- Known bad input detection.
- Linux-related managed rules.
- IP-based filtering.
- Geographic filtering.
- Rate-based request monitoring.
- Request body-size inspection.

The rate-based and body-size rules are currently in Count mode. They monitor matching requests but do not block them.

## 3. Threat Detection with GuardDuty

Enabled Amazon GuardDuty for cloud threat detection.

GuardDuty helps identify suspicious activities and potential security threats by analyzing supported AWS data sources.

This service adds a detection layer to the infrastructure and helps investigate security findings.

## 4. AWS CloudTrail

Configured AWS CloudTrail for account activity monitoring and auditing.

CloudTrail helps with:
- Tracking AWS API activity.
- Monitoring infrastructure changes.
- Reviewing account actions.
- Supporting security investigations.
- Maintaining audit visibility.

## 5. Risk Management and Security Assessment

During the project, I considered common cloud infrastructure risks and implemented security controls to reduce exposure.

| Risk | Security Control |
|---|---|
| Public exposure of servers | Private subnets |
| Unauthorized access | Security groups |
| Web application attacks | AWS WAF |
| Suspicious cloud activity | GuardDuty |
| Limited audit visibility | CloudTrail |
| Application traffic overload | ALB and Auto Scaling |
| Limited monitoring | CloudWatch alarms |
| Insecure web connections | HTTPS and ACM |

The assessment focused on identifying potential risks, applying preventive controls, monitoring activity, and improving security visibility.

This is a practical infrastructure security review, not a formal penetration test.

## 6. DNS and SSL/TLS Configuration

### Amazon Route 53

Configured Route 53 for custom-domain DNS management and application routing toward CloudFront.

### AWS Certificate Manager

Configured an ACM certificate for custom-domain HTTPS integration with CloudFront.

## 7. Load Balancing and Auto Scaling

Created the Auto Scaling Group named `SecureShield-ASG`.

| Configuration | Value |
|---|---|
| Minimum capacity | 2 |
| Desired capacity | 2 |
| Maximum capacity | 4 |
| Scaling policy | Target Tracking |
| CPU target | 50% |
| Deployment | Two private subnets |

Application Load Balancer:
- Name: `SecureShield-ALB`
- Target Group: `SecureShield-TG`
- Target port: 80
- Health check path: `/`

## 8. CloudFront

Created and enabled a CloudFront distribution named `SecureShield-CDN`.

Configured:
- ALB as the origin.
- HTTP communication between CloudFront and the ALB.
- Redirect HTTP to HTTPS for viewer requests.
- Custom-domain HTTPS using ACM.

## 9. Monitoring and Alerts

Created a CloudWatch dashboard named `SecureShield-Monitoring`.

Dashboard metrics:
- ALB RequestCount.
- HealthyHostCount.
- WAF AllowedRequests.
- WAF BlockedRequests.

Created a CloudWatch alarm named `SecureShield-ALB-5XX-Alarm`.

Configuration:
- Metric: HTTPCode_ELB_5XX_Count.
- Period: 5 minutes.
- Threshold: 5 or more errors.
- Notification: `SecureShield-Alerts` SNS topic.

## 10. Repository Structure

```text
SentinelEdge-AWS/
|
|-- README.md
|
|-- architecture/
|   |-- architecture-diagram.png
|
|-- screenshots/
|   |-- 01-vpc.png
|   |-- 02-ec2-instances.png
|   |-- 03-load-balancer.png
|   |-- 04-auto-scaling.png
|   |-- 05-waf.png
|   |-- 06-cloudfront.png
|   |-- 07-route53.png
|   |-- 08-acm.png
|   |-- 09-guardduty.png
|   |-- 10-cloudtrail.png
|   |-- 11-cloudwatch.png
|   |-- 12-vpc-endpoints.png
|   |-- 13-session-manager.png
|
|-- docs/
    |-- implementation-notes.md
```

## 11. Key Learnings

Through this project, I gained practical experience in:

- AWS infrastructure deployment.
- Cloud network security.
- Web application firewall configuration.
- Threat detection and security findings.
- AWS activity auditing.
- Risk identification and mitigation.
- DNS and SSL/TLS configuration.
- Load balancing and auto scaling.
- Cloud monitoring and alerting.
- Secure management of private EC2 instances.

## Conclusion

SentinelEdge helped me understand how cloud infrastructure and cybersecurity services work together.

The project demonstrates a layered security approach covering prevention, detection, monitoring, and auditing.

It was a valuable hands-on learning experience in AWS Cloud Security and infrastructure management.

## Project Details

Project Name: SentinelEdge

Cloud Platform: Amazon Web Services

Region: Asia Pacific (Sydney) – ap-southeast-2

Focus: Cloud Security, Cybersecurity, AWS Networking, Risk Management, Threat Detection and High Availability.


