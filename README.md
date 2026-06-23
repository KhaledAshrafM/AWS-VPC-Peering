# AWS VPC Peering

## 📖 Overview

This project focuses on connecting two separate Amazon VPCs using VPC Peering. The objective was to enable private communication between resources located in different VPCs without sending traffic over the public internet.

Using AWS VPC Peering, route table updates, and EC2 connectivity testing, this project demonstrates how cloud engineers build secure communication channels between isolated networks while maintaining AWS networking best practices.

For branding purposes, all resources were named using the **Orange** naming convention.

---

## 🏗️ Architecture

```text
                    Orange-1 VPC
                   (10.1.0.0/16)
                           │
                           │
                    Orange-1 Public Subnet
                    (10.1.0.0/24)
                           │
                           ▼
                  Orange-1 EC2 Instance
                           │
                           │
                   VPC Peering Connection
                           │
                           │
                           ▼
                  Orange-2 EC2 Instance
                           │
                    Orange-2 Public Subnet
                    (10.2.0.0/24)
                           │
                           ▼
                    Orange-2 VPC
                   (10.2.0.0/16)
```

---

## 🎯 Project Objectives

- Create multiple VPCs with unique CIDR blocks.
- Configure VPC resources using the AWS VPC Wizard.
- Establish a VPC Peering Connection.
- Update route tables to support inter-VPC communication.
- Launch EC2 instances inside each VPC.
- Test connectivity across peered VPCs.
- Understand private communication between AWS networks.

---

## 🛠️ Resources Created

| Resource | Name |
|-----------|--------|
| VPC 1 | Orange-1 VPC |
| VPC 2 | Orange-2 VPC |
| Public Subnet 1 | Orange-1 Public Subnet |
| Public Subnet 2 | Orange-2 Public Subnet |
| Internet Gateway 1 | Orange-1 IG |
| Internet Gateway 2 | Orange-2 IG |
| Route Table 1 | Orange-1 Route Table |
| Route Table 2 | Orange-2 Route Table |
| Security Group 1 | Orange-1 Security Group |
| Security Group 2 | Orange-2 Security Group |
| EC2 Instance 1 | Orange-1 Server |
| EC2 Instance 2 | Orange-2 Server |
| VPC Peering Connection | Orange Peering Connection |

---

## ☁️ Step 1: Creating Two VPCs

Two independent VPCs were created using the AWS **VPC and More** workflow.

### VPC Configuration

| VPC | CIDR Block |
|------|------------|
| Orange-1 VPC | 10.1.0.0/16 |
| Orange-2 VPC | 10.2.0.0/16 |

### Why Different CIDR Blocks?

VPCs participating in peering must have non-overlapping CIDR ranges.

Overlapping CIDR blocks create routing conflicts because AWS cannot determine the correct destination for network traffic.

---

## 🌉 Step 2: Creating the VPC Peering Connection

A VPC Peering Connection was established between:

```text
Orange-1 VPC
        ↔
Orange-2 VPC
```

### Purpose

VPC Peering creates a private networking path between VPCs.

Traffic remains entirely on the AWS backbone network and does not traverse the public internet.

### Benefits

- Low latency communication
- Secure private traffic
- No VPN required
- No public IP dependency

---

## 🚏 Step 3: Updating Route Tables

After creating the peering connection, both VPC route tables were updated.

### Orange-1 Route Table

| Destination | Target |
|------------|---------|
| 10.1.0.0/16 | local |
| 10.2.0.0/16 | Orange Peering Connection |

### Orange-2 Route Table

| Destination | Target |
|------------|---------|
| 10.2.0.0/16 | local |
| 10.1.0.0/16 | Orange Peering Connection |

### Why?

Without route table updates, traffic would not know how to reach the remote VPC.

The peering connection provides the path, while the route tables tell AWS when to use it.

---

## 💻 Step 4: Launching EC2 Instances

One EC2 instance was launched in each VPC.

### Orange-1 Server

| Setting | Value |
|----------|--------|
| VPC | Orange-1 VPC |
| Subnet | Orange-1 Public Subnet |
| AMI | Amazon Linux 2023 |
| Instance Type | t2.micro |

### Orange-2 Server

| Setting | Value |
|----------|--------|
| VPC | Orange-2 VPC |
| Subnet | Orange-2 Public Subnet |
| AMI | Amazon Linux 2023 |
| Instance Type | t2.micro |

---

## 🧪 Step 5: Testing Connectivity

Connectivity was validated by accessing both EC2 instances and testing communication between them.

### Commands Used

```bash
ping <remote-private-ip>
```

Example:

```bash
ping 10.2.x.x
```

### Expected Result

```text
64 bytes from 10.2.x.x: icmp_seq=1 ttl=127 time=0.5 ms
64 bytes from 10.2.x.x: icmp_seq=2 ttl=127 time=0.4 ms
64 bytes from 10.2.x.x: icmp_seq=3 ttl=127 time=0.4 ms
```

Successful replies confirmed that:

- The peering connection was active.
- Route tables were configured correctly.
- Security groups allowed ICMP traffic.
- Both VPCs could communicate privately.

---

## 🔍 Troubleshooting Summary

| Issue | Root Cause | Fix |
|---------|------------|-----|
| No connectivity between VPCs | Missing peering route | Added route to remote CIDR |
| Ping failed | ICMP blocked by Security Group | Added ICMP inbound rule |
| Peering not functional | Peering request not accepted | Accepted VPC Peering request |
| Routing failure | Incorrect destination CIDR | Corrected route entries |

---

## 🔒 Security Design

This project demonstrates secure communication without exposing internal resources to the internet.

### Security Layers

| Layer | Component |
|---------|-----------|
| Network Isolation | Separate VPCs |
| Traffic Routing | Route Tables |
| Access Control | Security Groups |
| Private Connectivity | VPC Peering |

Only explicitly allowed traffic can traverse the peering connection.

---

## 🔄 Traffic Flow

### EC2 Communication Across Peered VPCs

```text
Orange-1 Server
        ↓
Orange-1 Route Table
        ↓
Orange Peering Connection
        ↓
Orange-2 Route Table
        ↓
Orange-2 Server
```

Traffic never leaves the AWS private network.

---

## 📚 Key Concepts Learned

### VPC Peering

A networking connection between two VPCs that enables private communication using AWS infrastructure.

### CIDR Blocks

IP address ranges assigned to VPCs and subnets.

### Route Tables

Rules that determine where network traffic should be directed.

### Security Groups

Stateful firewalls attached to AWS resources.

### ICMP

Internet Control Message Protocol used by tools such as `ping` to test connectivity.

---

## 🎓 Lessons Learned

- VPCs require unique CIDR blocks before peering can be established.
- Creating a peering connection alone is not enough; route tables must also be updated.
- Security groups can still block traffic even when routing is correct.
- VPC Peering enables secure communication without using the public internet.
- Connectivity testing is essential for validating network configurations.

---

## 🚀 Skills Demonstrated

- Amazon VPC Administration
- VPC Peering Configuration
- Route Table Management
- EC2 Deployment
- AWS Networking Fundamentals
- Security Group Configuration
- ICMP Connectivity Testing
- Cloud Network Troubleshooting
- AWS Resource Map Analysis

---

## 🧹 Cleanup

After completing the project, all resources were deleted to avoid unnecessary AWS charges:

- EC2 Instances
- VPC Peering Connection
- VPCs
- Subnets
- Route Tables
- Internet Gateways
- Security Groups

---

## 📌 Technologies Used

- Amazon Web Services (AWS)
- Amazon VPC
- VPC Peering
- Amazon EC2
- Route Tables
- Security Groups
- Internet Gateway
- Linux
- ICMP (Ping)

---

## 🌟 Real-World Use Case

VPC Peering is commonly used when organizations need multiple isolated environments to communicate securely.

Examples include:

- Production ↔ Shared Services VPC
- Application VPC ↔ Database VPC
- Multi-team AWS environments
- Hybrid cloud network segmentation

By using VPC Peering, organizations can maintain isolation while enabling secure and efficient communication between workloads.

---

### Author

**Khaled Ashraf**

Technical Support Engineer | AWS Learner | Cloud & DevOps Enthusiast
