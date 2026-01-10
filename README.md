# aws-production-networking

Production-grade AWS VPC architecture implementing secure public and private subnet isolation, Application Load Balancing, and Auto Scaling across multiple Availability Zones.

This repository demonstrates infrastructure design patterns commonly used in real-world AWS production environments, with a focus on security boundaries, availability, and operational correctness.

<img width="983" height="776" alt="Screenshot 2026-01-02 at 9 57 26 PM" src="https://github.com/user-attachments/assets/4f6f9d03-ff4f-4c12-9011-482660a975f0" />

---

## Architecture Overview

The infrastructure follows AWS best practices for network and compute isolation:

- Internet-facing Application Load Balancer in public subnets
- Application servers deployed in private subnets
- No direct internet access to compute resources
- Multi-AZ deployment for fault tolerance
- Auto Scaling Group for elasticity and self-healing

Traffic flow:

Client → Application Load Balancer → EC2 Instances (Private Subnets) → Outbound via NAT Gateways

---

## AWS Services Used

- Amazon VPC (custom, non-default)
- Public and Private Subnets across multiple AZs
- Internet Gateway
- NAT Gateways (one per AZ)
- Application Load Balancer (ALB)
- Target Groups with health checks
- EC2 instances
- Auto Scaling Group
- Launch Templates
- Security Groups
- Network ACLs

Region: us-west-1  
Availability Zones: us-west-1a, us-west-1c

---

## Design Decisions

### Private Subnets for Compute
Application instances are deployed in private subnets to eliminate direct internet exposure and enforce controlled ingress through the load balancer.

### Single Ingress Point
The Application Load Balancer acts as the sole entry point, enabling centralized traffic management, health checks, and future extensibility (TLS, WAF).

### Multi-AZ High Availability
Subnets, NAT Gateways, and Auto Scaling span multiple Availability Zones to avoid single points of failure.

### AZ-Aligned NAT Gateways
Each private subnet routes outbound traffic through a NAT Gateway in the same AZ, preventing cross-AZ dependencies.

---

## Networking Configuration

- VPC CIDR: 10.0.0.0/16
- 2 Public Subnets (ALB, NAT Gateways)
- 2 Private Subnets (Application EC2 instances)
- Separate route tables for public and private subnets
- DNS resolution and DNS hostnames enabled

---

## Security Model

Security is implemented using a layered, defense-in-depth approach.

### Security Groups
- HTTP (80) exposed only via the Application Load Balancer
- Application traffic on port 8000 restricted to ALB
- SSH (22) enabled for administrative access and can be further restricted

### Network ACLs
- Explicit inbound and outbound rules at the subnet level
- Acts as an additional security boundary beyond security groups

---

## Compute and Scaling

- Auto Scaling Group deployed across multiple AZs
- Desired capacity: 2
- Minimum capacity: 1
- Maximum capacity: 4
- Instances launched using a standardized Launch Template
- Health checks integrated with ALB target groups

The system automatically replaces unhealthy instances without service disruption.

---

## Application Layer

A lightweight web application is deployed on EC2 instances within private subnets to validate:

- Load balancer routing
- Health check behavior
- Auto Scaling replacement
- Network isolation

The application is intentionally minimal to keep the focus on infrastructure design rather than application logic.

---

## Validation Scenarios

- Access the application using the ALB DNS endpoint
- Terminate an EC2 instance and observe automatic replacement
- Confirm uninterrupted service availability
- Verify that EC2 instances are not directly reachable from the internet

---

## Operational Relevance

This architecture mirrors patterns used in:

- Production SaaS platforms
- Enterprise internal services
- Microservice-based backends
- Environments requiring strict network isolation

The focus is on designing infrastructure that is secure, scalable, and operationally sound.

---

## Future Improvements

- Infrastructure as Code using Terraform
- HTTPS with ACM and TLS termination
- Bastion-less access via AWS SSM Session Manager
- CloudWatch alarms and scaling policies
- WAF integration
- CI/CD pipeline for application deployments

---

## Author

Amanjot Ubhi
DevOps / Cloud Engineer
