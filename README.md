# 🛡️ SentinelEdge – Secure & Highly Available AWS Web Application Architecture

[![Architecture diagram of nikhilthakare2389/sentineledge-aws](https://gitdiagram.com/nikhilthakare2389/sentineledge-aws/diagram.png)](https://gitdiagram.com/nikhilthakare2389/sentineledge-aws?utm_source=readme&utm_medium=picture)

**SentinelEdge** is a secure, scalable, and highly available cloud infrastructure project built using Amazon Web Services (AWS).

The project demonstrates how to design and deploy a production-oriented AWS architecture using services such as Amazon Route 53, CloudFront, AWS WAF, Application Load Balancer, EC2 Auto Scaling, private subnets, and AWS Systems Manager.

A major focus of this project is securing backend EC2 instances by deploying them in private subnets and managing them through AWS Systems Manager (SSM) using VPC Endpoints instead of relying on public internet connectivity.

---

## 📌 Project Overview

SentinelEdge follows a multi-layer AWS architecture designed to improve application availability, security, and scalability.

The architecture separates public-facing components from backend application infrastructure.

Users access the application through a custom domain. Requests are processed through CloudFront and AWS WAF before reaching the Application Load Balancer, which distributes traffic across EC2 instances deployed in private subnets across multiple Availability Zones.

AWS Systems Manager provides secure administrative access to private EC2 instances without requiring public IP addresses or inbound SSH access.

### 🎯 Project Objectives

- Design a secure AWS cloud infrastructure.
- Implement public and private subnet architecture.
- Protect application traffic using AWS WAF.
- Deliver application content through CloudFront.
- Distribute application traffic using an Application Load Balancer.
- Implement high availability using multiple Availability Zones.
- Configure EC2 Auto Scaling.
- Securely manage private EC2 instances using AWS Systems Manager.
- Implement VPC Endpoints for private SSM connectivity.
- Monitor infrastructure using Amazon CloudWatch.

---

## 🏗️ Architecture Overview

The SentinelEdge architecture uses multiple AWS services to provide secure application delivery and backend infrastructure management.



### AWS Services Used

| AWS Service | Purpose |
|---|---|
| Amazon Route 53 | Domain name resolution |
| Amazon CloudFront | Content delivery and caching |
| AWS WAF | Web application protection |
| AWS Certificate Manager (ACM) | SSL/TLS certificate management |
| Application Load Balancer | Distributes application traffic |
| Amazon EC2 | Hosts application servers |
| EC2 Auto Scaling | Maintains application capacity |
| Amazon VPC | Provides isolated network infrastructure |
| Public Subnets | Hosts internet-facing resources |
| Private Subnets | Hosts backend EC2 instances |
| AWS Systems Manager | Secure EC2 administration |
| VPC Endpoints | Private connectivity to AWS services |
| Amazon CloudWatch | Infrastructure monitoring |
| Internet Gateway | Internet connectivity for public subnets |

---

## 🔄 Architecture Workflow

The SentinelEdge architecture follows a secure and highly available request flow.

1. Users access the application through the domain configured in Amazon Route 53.
2. Route 53 resolves the domain and directs traffic to Amazon CloudFront.
3. CloudFront delivers cached content and integrates with AWS WAF to inspect and filter incoming web requests.
4. Valid application requests are forwarded to the Application Load Balancer (ALB).
5. The ALB distributes incoming traffic across EC2 instances deployed in private subnets across multiple Availability Zones.
6. EC2 Auto Scaling automatically maintains application capacity based on demand and instance health.
7. Application responses travel back through the ALB and CloudFront to users.

---

## 🌐 VPC and Network Architecture

The project uses Amazon VPC to create an isolated network environment.

The VPC is divided into public and private subnets across multiple Availability Zones.

### Public Subnets

Public subnets are used for internet-facing resources that require public connectivity.

Components:
- Internet Gateway
- Application Load Balancer nodes (when configured as internet-facing)
- NAT Gateway, if required for outbound internet access

### Private Subnets

Private subnets host backend application EC2 instances.

Components:
- EC2 application servers
- EC2 Auto Scaling instances
- Systems Manager VPC Endpoints

### Why EC2 Instances Are Deployed in Private Subnets

EC2 application servers are deployed in private subnets to prevent direct internet exposure and improve infrastructure security.

Key advantages:

- EC2 instances do not require public IP addresses.
- Application servers cannot be directly accessed from the internet.
- Only authorized traffic from the Application Load Balancer is allowed through security group rules.
- Reduces the attack surface of application infrastructure.
- Provides network isolation between public-facing and backend resources.

---

## 🔐 AWS Systems Manager (SSM) Integration

AWS Systems Manager is used for secure administration of EC2 instances deployed in private subnets.

Instead of exposing SSH port 22 or assigning public IP addresses, Systems Manager Session Manager provides secure remote access to instances.

### SSM Configuration

- Attached an IAM instance profile with the required Systems Manager permissions to EC2 instances.
- Ensured SSM Agent was installed and running.
- Configured outbound connectivity between private EC2 instances and AWS Systems Manager.
- Used Session Manager for secure remote server administration.
- Used Run Command for remote command execution and operational tasks.

### 🔄 SSM Connectivity Options

There are two common ways to establish connectivity between private EC2 instances and AWS Systems Manager.

#### Option 1: SSM Through NAT Gateway

Workflow:

1. EC2 instances are deployed in private subnets.
2. EC2 instances send outbound HTTPS requests on port 443.
3. Traffic is routed through the NAT Gateway.
4. NAT Gateway forwards requests through the Internet Gateway.
5. EC2 instances communicate with public AWS Systems Manager service endpoints.

**Advantages:**
- Easy to configure when a NAT Gateway already exists.
- No need to create separate SSM interface endpoints.
- Provides general outbound internet access.
- Useful when EC2 instances need external package repositories or internet services.

**Disadvantages:**
- NAT Gateway has hourly and data-processing charges.
- Requires appropriate route table configuration.
- Introduces dependency on NAT Gateway availability.
- Provides a general outbound internet path to private instances.

#### Option 2: SSM Through VPC Endpoints (AWS PrivateLink)

Workflow:

1. EC2 instances are deployed in private subnets.
2. Interface VPC Endpoints are created for AWS Systems Manager services.
3. EC2 instances send HTTPS requests on port 443 to private endpoint IP addresses.
4. AWS PrivateLink securely connects instances to Systems Manager.
5. Instances communicate with SSM without requiring public internet access or a NAT Gateway for SSM connectivity.

**Advantages:**
- No NAT Gateway required for SSM connectivity.
- No public internet access required.
- Provides private connectivity to AWS Systems Manager.
- Improves network isolation and security.
- Suitable for production environments with strict security requirements.

**Disadvantages:**
- Interface endpoints have hourly and data-processing charges.
- Multiple endpoints may be required.
- Requires additional DNS and security group configuration.
- Endpoint availability and configuration must be maintained.

### 📊 NAT Gateway vs VPC Endpoint Comparison

| Feature | NAT Gateway | VPC Endpoint |
|---|---|---|
| Internet access | Required for public SSM endpoints | Not required |
| Public IP on EC2 | Not required | Not required |
| Security | Good | Better network isolation |
| Cost | NAT hourly + processing | Endpoint hourly + processing |
| Configuration | Simple | More configuration |
| SSM connectivity | Yes | Yes |
| General internet access | Yes | No |
| Private connectivity | Uses public service endpoints | Uses PrivateLink |

### 🎯 Why I Chose VPC Endpoints for SentinelEdge

I chose AWS Systems Manager VPC Endpoints instead of a NAT Gateway for SSM connectivity because the EC2 instances in my architecture are deployed in private subnets and should not require public internet access for server administration.

By using VPC Endpoints (AWS PrivateLink), EC2 instances can communicate with AWS Systems Manager through private network connectivity over HTTPS (port 443).

**Reasons for choosing VPC Endpoints:**

- **Enhanced Security:** No need to expose EC2 instances to public internet connectivity for SSM.
- **Private Communication:** EC2 instances communicate with Systems Manager through private VPC endpoints.
- **No NAT Dependency:** SSM connectivity does not depend on a NAT Gateway.
- **Reduced Attack Surface:** Avoids providing unnecessary general outbound internet access to backend instances.
- **Cost Consideration:** Avoids NAT Gateway processing charges specifically for SSM traffic, although VPC Endpoints also have hourly and processing charges.
- **Production Readiness:** Supports a more isolated network architecture suitable for security-focused environments.

**My Architecture Decision:**

I implemented VPC Endpoints for AWS Systems Manager because SentinelEdge follows a private-subnet architecture where backend EC2 instances should remain isolated from the public internet while still allowing secure administrative access.

This allows me to manage EC2 instances using Session Manager and Run Command without requiring public IP addresses, inbound SSH access, or a NAT Gateway solely for SSM communication.

### Required SSM VPC Endpoints

| Endpoint | Purpose |
|---|---|
| `com.amazonaws.region.ssm` | Systems Manager API communication |
| `com.amazonaws.region.ssmmessages` | Session Manager communication |
| `com.amazonaws.region.ec2messages` | Messaging support where applicable |
| S3 Gateway Endpoint | Private S3 access for applicable operations |

Additional endpoints such as CloudWatch Logs and KMS can be configured depending on logging and encryption requirements.

**Note:** `ec2messages` is not supported in AWS Regions launched in 2024 or later. The SSM Agent version and Region determine which messaging endpoints are needed.

---

## ⚖️ Load Balancing and Auto Scaling

### Application Load Balancer

The Application Load Balancer distributes incoming application traffic across EC2 instances deployed in private subnets.

Benefits:
- Distributes incoming requests.
- Performs health checks on registered instances.
- Improves application availability.
- Supports multiple Availability Zones.

### EC2 Auto Scaling

EC2 Auto Scaling maintains the required number of application instances.

Benefits:
- Automatically launches instances when demand increases.
- Replaces unhealthy instances.
- Maintains desired application capacity.
- Supports application availability across Availability Zones.

---

## 📊 Monitoring and Availability

Amazon CloudWatch is used to monitor infrastructure performance and resource health.

Monitoring components:

- EC2 CPU utilization.
- Application Load Balancer health checks.
- ALB request metrics.
- Auto Scaling activity.
- CloudWatch alarms.
- Application and system logs, where configured.

Availability improvements:

- Deployed EC2 instances across multiple Availability Zones.
- Configured ALB health checks.
- Implemented EC2 Auto Scaling.
- Used security groups to restrict network traffic.

---

## 🔒 Security Best Practices

SentinelEdge follows several AWS security practices:

- Deploy backend EC2 instances in private subnets.
- Avoid assigning public IP addresses to application servers.
- Restrict inbound application traffic to the ALB security group.
- Avoid exposing SSH port 22 to the internet.
- Use IAM instance profiles for EC2 permissions.
- Use AWS Systems Manager Session Manager for administration.
- Use VPC Endpoints for private SSM connectivity.
- Use HTTPS for application and AWS service communication.
- Use AWS WAF to filter malicious web requests.
- Use ACM certificates for SSL/TLS.
- Apply least-privilege IAM permissions.

---

## 🧰 Technologies Used

- Amazon Web Services (AWS)
- Amazon VPC
- Amazon EC2
- EC2 Auto Scaling
- Application Load Balancer
- Amazon CloudFront
- Amazon Route 53
- AWS WAF
- AWS Certificate Manager
- AWS Systems Manager
- AWS PrivateLink
- VPC Endpoints
- Amazon CloudWatch
- IAM
- Security Groups
- Route Tables

---

## 🎯 Key Learning Outcomes

Through this project, I gained practical knowledge of:

- Designing secure and highly available AWS VPC architecture.
- Implementing public and private subnet segmentation.
- Configuring Route 53 and CloudFront.
- Integrating AWS WAF for web application security.
- Implementing Application Load Balancer.
- Configuring EC2 Auto Scaling across multiple Availability Zones.
- Managing private EC2 instances using AWS Systems Manager.
- Understanding NAT Gateway versus VPC Endpoint connectivity.
- Implementing private AWS service connectivity using AWS PrivateLink.
- Applying IAM roles and security groups.
- Monitoring infrastructure using Amazon CloudWatch.

---

## 🚀 Future Improvements

Potential improvements to SentinelEdge include:

- Infrastructure as Code using Terraform or AWS CloudFormation.
- CI/CD pipeline integration.
- Centralized application logging.
- AWS GuardDuty integration.
- AWS Config for configuration compliance.
- Automated backups and disaster recovery.
- Additional CloudWatch dashboards and alarms.

---

## 👨‍💻 Project Information

**Project Name:** SentinelEdge

**Category:** AWS Cloud Infrastructure | Cloud Security | High Availability

**Platform:** Amazon Web Services (AWS)

**Focus:** Secure, scalable, and highly available cloud architecture.

---

## ⭐ Conclusion

SentinelEdge demonstrates how AWS services can be integrated to build a secure, scalable, and highly available application infrastructure.

The architecture separates public-facing resources from backend application servers, uses CloudFront and AWS WAF for application delivery and protection, and distributes traffic through an Application Load Balancer.

One of the key architectural decisions was using AWS Systems Manager VPC Endpoints instead of relying on a NAT Gateway solely for SSM connectivity. This enables private EC2 administration without requiring public internet connectivity for Systems Manager.

The project helped strengthen my understanding of AWS networking, security, private connectivity, load balancing, Auto Scaling, and infrastructure monitoring.
