# aws-vpc-architecture
# AWS VPC Architecture

This repository explains the architecture of Amazon Virtual Private Cloud (VPC) and how resources are organized inside a secure AWS network.

The project demonstrates a basic production-style VPC design with public and private subnets, internet access control, and security components.

---

## What is VPC?

Amazon VPC is a logically isolated virtual network where AWS resources are launched and managed securely.

Think of it as your private network inside AWS.

---
## VPC Architecture (High-Level Design)

                Internet
                    |
             Internet Gateway
                    |
            ┌───────────────────┐
            │       VPC         │
            │   (10.0.0.0/16)   │
            │                   │
            │  Public Subnet    │
            │  (10.0.1.0/24)    │
            │   - Load Balancer │
            │   - Bastion Host  │
            │          │
            │          │
            │      NAT Gateway
            │          │
            │  Private Subnet   │
            │  (10.0.2.0/24)    │
            │   - App Servers   │
            │                   │
            │  Private Subnet   │
            │  (10.0.3.0/24)    │
            │   - RDS Database  │
            │                   │
            └───────────────────┘

## Architecture Overview

The architecture includes:

- VPC with custom CIDR block
- Public Subnet (for internet-facing resources)
- Private Subnet (for internal resources)
- Internet Gateway for public access
- NAT Gateway for outbound internet from private subnet
- Security Groups and NACLs for traffic control

---

## Components Used

| Component | Purpose |
|----------|---------|
| VPC | Isolated network environment |
| Public Subnet | Hosts Load Balancer / Bastion |
| Private Subnet | Hosts application servers |
| Internet Gateway | Enables public internet access |
| NAT Gateway | Allows private resources to access internet |
| Security Groups | Instance-level firewall |
| NACL | Subnet-level firewall |

---

## Request Flow Example

User → Internet → Load Balancer (Public Subnet) →  
Application Server (Private Subnet) → Database (Private Subnet)

All communication happens inside the VPC.

---

## Purpose of this Repository

- Understanding AWS networking fundamentals
- Learning real-world VPC architecture
- Part of my Cloud and DevOps learning journey

---

If you find this project useful, please give it a ⭐.
