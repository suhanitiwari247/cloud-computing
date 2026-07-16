# ☁️ Cloud Computing Notes

> 📚 Complete Cloud Computing Notes for B.Tech Students, Interview Preparation, and Exam Revision.

---

## 📖 Table of Contents

- [Unit 1: Introduction to Cloud Computing](#unit-1-introduction-to-cloud-computing)
- [Unit 2: Cloud Service Models](#unit-2-cloud-service-models)
- [Unit 3: Cloud Deployment Models](#unit-3-cloud-deployment-models)
- [Unit 4: Virtualization](#unit-4-virtualization)
- [Unit 5: Containers](#unit-5-containers)
- [Unit 6: Cloud Storage](#unit-6-cloud-storage)
- [Unit 7: Cloud Security](#unit-7-cloud-security)
- [Unit 8: Load Balancing](#unit-8-load-balancing)
- [Unit 9: Auto Scaling](#unit-9-auto-scaling)
- [Unit 10: Backup and Disaster Recovery](#unit-10-backup-and-disaster-recovery)
- [Unit 11: Content Delivery Network (CDN)](#unit-11-content-delivery-network-cdn)
- [Unit 12: Serverless Computing](#unit-12-serverless-computing)
- [Unit 13: Edge Computing](#unit-13-edge-computing)
- [Unit 14: Major Cloud Providers](#unit-14-major-cloud-providers)
- [Applications of Cloud Computing](#applications-of-cloud-computing)
- [Interview Questions](#interview-questions)
- [Quick Revision](#quick-revision)

---

# Unit 1: Introduction to Cloud Computing

## What is Cloud Computing?

Cloud Computing is the delivery of computing services such as servers, storage, databases, networking, software, analytics, and intelligence over the Internet ("the Cloud") to provide faster innovation, flexible resources, and economies of scale.

### Simple Definition

Cloud computing means using computing resources over the Internet instead of owning and maintaining physical hardware.

### Examples

- Google Drive
- Gmail
- Dropbox
- Microsoft OneDrive
- Netflix
- YouTube
- Amazon Prime Video

---

## Need for Cloud Computing

Traditional IT infrastructure has several limitations:

- High hardware cost
- High maintenance cost
- Limited storage
- Difficult scalability
- High power consumption
- Backup issues
- Security management
- Software updates

Cloud computing solves these problems by providing resources on demand.

---

## Characteristics of Cloud Computing

### 1. On-Demand Self-Service

Users can provision computing resources automatically without human interaction.

**Example:** Creating an AWS EC2 instance within minutes.

### 2. Broad Network Access

Cloud services are accessible through:

- Laptop
- Desktop
- Mobile
- Tablet

### 3. Resource Pooling

Cloud providers pool computing resources to serve multiple customers.

> Also known as **Multi-Tenancy**.

### 4. Rapid Elasticity

Resources can be increased or decreased automatically according to demand.

**Example:** Amazon increases servers during festive sales.

### 5. Measured Service

Users pay only for the resources they consume.

> **Pay-As-You-Go Model**

---

## Advantages of Cloud Computing

- ✅ Cost Effective
- ✅ Scalability
- ✅ Flexibility
- ✅ High Availability
- ✅ Fast Deployment
- ✅ Automatic Backup
- ✅ Disaster Recovery
- ✅ Global Accessibility
- ✅ Better Collaboration
- ✅ High Performance

---

## Disadvantages of Cloud Computing

- ❌ Internet dependency
- ❌ Downtime
- ❌ Vendor Lock-in
- ❌ Security concerns
- ❌ Privacy issues
- ❌ Limited control over infrastructure

---

# Unit 2: Cloud Service Models

## Infrastructure as a Service (IaaS)

Infrastructure is provided as a service.

### Customer Manages

- Operating System
- Applications
- Data

### Provider Manages

- Servers
- Storage
- Networking
- Virtualization

### Examples

- AWS EC2
- Azure Virtual Machines
- Google Compute Engine

---

## Platform as a Service (PaaS)

Platform for application development.

Provider manages:

- Infrastructure
- Operating System
- Runtime
- Middleware

Developer only writes application code.

### Examples

- Google App Engine
- Azure App Service
- Heroku

---

## Software as a Service (SaaS)

Ready-to-use software delivered over the Internet.

No installation required.

### Examples

- Gmail
- Microsoft Office 365
- Zoom
- Canva
- Google Docs

---

## Difference Between IaaS, PaaS and SaaS

| Feature | IaaS | PaaS | SaaS |
|---------|------|------|------|
| Infrastructure | ✔ | ✔ | ✔ |
| Operating System | User | Provider | Provider |
| Runtime | User | Provider | Provider |
| Applications | User | User | Provider |
| End Users | Developers | Developers | Everyone |

---

# Unit 3: Cloud Deployment Models

## Public Cloud

Examples

- AWS
- Microsoft Azure
- Google Cloud Platform

### Advantages

- Low Cost
- Easy to Use
- Highly Scalable

### Disadvantages

- Lower security than private cloud

---

## Private Cloud

Dedicated to a single organization.

### Advantages

- High Security
- Better Control

### Disadvantages

- High Cost

---

## Hybrid Cloud

Combination of Public Cloud and Private Cloud.

### Advantages

- Flexibility
- Cost Optimization
- Better Security

---

## Community Cloud

Shared by organizations with similar objectives.

Examples:

- Government Organizations
- Educational Institutions
- Hospitals

---

# Unit 4: Virtualization

## What is Virtualization?

Virtualization is the process of creating virtual versions of physical resources such as servers, storage, operating systems, or networks.

It allows multiple Virtual Machines (VMs) to run on a single physical server.

---

## Benefits

- Better Resource Utilization
- Lower Hardware Cost
- Easy Backup
- High Availability
- Energy Efficient
- Disaster Recovery

---

## Hypervisor

Software that creates and manages Virtual Machines.

### Type 1 (Bare Metal)

- VMware ESXi
- Microsoft Hyper-V
- Xen

### Type 2

- Oracle VirtualBox
- VMware Workstation

---

# Unit 5: Containers

## Docker

Docker packages applications with all dependencies into lightweight containers.

### Advantages

- Lightweight
- Portable
- Fast Deployment
- Easy Scaling

---

## Docker vs Virtual Machine

| Docker | Virtual Machine |
|---------|-----------------|
| Lightweight | Heavy |
| Shares Host OS | Separate OS |
| Fast Startup | Slow Startup |
| Less Memory | More Memory |

---

## Kubernetes

Container orchestration platform.

### Features

- Automatic Deployment
- Auto Scaling
- Load Balancing
- Self Healing
- Container Management

---

# Unit 6: Cloud Storage

## Types

### Object Storage

Examples

- Amazon S3
- Google Cloud Storage

### Block Storage

Used for

- Virtual Machines
- Databases

Example

- Amazon EBS

### File Storage

Example

- Amazon EFS

---

# Unit 7: Cloud Security

## CIA Triad

### Confidentiality

Methods

- Passwords
- Encryption
- Authentication

### Integrity

Methods

- Hashing
- Checksums

### Availability

Methods

- Backup
- Redundant Servers
- Load Balancing

---

## IAM (Identity and Access Management)

Functions

- Authentication
- Authorization
- User Management
- Role Management

Examples

- AWS IAM
- Azure Active Directory

---

## Encryption

Converts Plain Text into Cipher Text.

### Types

- Symmetric Encryption
- Asymmetric Encryption (Public Key & Private Key)

---

# Unit 8: Load Balancing

Distributes incoming traffic across multiple servers.

### Advantages

- High Availability
- Better Performance
- Prevents Server Overload
- Fault Tolerance

---

# Unit 9: Auto Scaling

Automatically increases or decreases computing resources according to workload.

### Advantages

- Cost Saving
- Better Performance
- Automatic Resource Management

---

# Unit 10: Backup and Disaster Recovery

## Backup

A copy of data stored for future recovery.

### Purpose

- Recover deleted files
- Restore corrupted data

---

## Disaster Recovery

Restores systems after disasters.

### Examples

- Fire
- Flood
- Cyber Attack
- Hardware Failure

### Benefits

- Business Continuity
- Data Protection
- Reduced Downtime

---

# Unit 11: Content Delivery Network (CDN)

Stores copies of website content on multiple servers worldwide.

### Examples

- Amazon CloudFront
- Cloudflare
- Akamai

### Advantages

- Faster Loading
- Lower Latency
- Better User Experience

---

# Unit 12: Serverless Computing

Run code without managing servers.

### Examples

- AWS Lambda
- Azure Functions
- Google Cloud Functions

### Advantages

- No Server Management
- Automatic Scaling
- Pay Only When Code Runs

---

# Unit 13: Edge Computing

Processes data near the source.

### Applications

- IoT
- Smart Cities
- Autonomous Vehicles
- Healthcare

### Advantages

- Low Latency
- Faster Processing
- Reduced Bandwidth Usage

---

# Unit 14: Major Cloud Providers

## Amazon Web Services (AWS)

- EC2
- S3
- RDS
- Lambda
- IAM
- CloudFront

---

## Microsoft Azure

- Virtual Machines
- Blob Storage
- Azure SQL Database
- Azure Functions
- Azure Active Directory

---

## Google Cloud Platform (GCP)

- Compute Engine
- Cloud Storage
- BigQuery
- Vertex AI
- Cloud Functions

---

# Applications of Cloud Computing

- Email Services
- Video Streaming
- Online Gaming
- E-Commerce
- Social Media
- Online Banking
- Healthcare
- Education
- Artificial Intelligence
- Machine Learning
- Big Data Analytics
- Disaster Recovery
- File Storage
- Mobile Applications

---

# Interview Questions

1. What is Cloud Computing?
2. Explain the characteristics of Cloud Computing.
3. What are the advantages and disadvantages of Cloud Computing?
4. Explain IaaS, PaaS, and SaaS with examples.
5. Differentiate Public Cloud and Private Cloud.
6. What is Hybrid Cloud?
7. What is Virtualization?
8. What is a Hypervisor? Explain its types.
9. What is Docker?
10. Difference between Docker and Virtual Machine.
11. What is Kubernetes?
12. Explain Cloud Storage types.
13. What is IAM?
14. Explain the CIA Triad.
15. What is Encryption?
16. Explain Load Balancing.
17. What is Auto Scaling?
18. What is Disaster Recovery?
19. What is Serverless Computing?
20. Explain CDN and Edge Computing.

---

# Quick Revision

| Topic | Definition |
|--------|------------|
| Cloud Computing | Delivery of IT services over the Internet |
| IaaS | Infrastructure as a Service |
| PaaS | Platform as a Service |
| SaaS | Software as a Service |
| Public Cloud | Available to everyone |
| Private Cloud | Dedicated to one organization |
| Hybrid Cloud | Combination of Public and Private Clouds |
| Virtualization | Multiple VMs on one physical machine |
| Hypervisor | Creates and manages VMs |
| Docker | Containerization platform |
| Kubernetes | Container orchestration platform |
| IAM | Identity and Access Management |
| CIA | Confidentiality, Integrity, Availability |
| Load Balancer | Distributes traffic across servers |
| Auto Scaling | Automatically adjusts resources |
| Backup | Copy of data for recovery |
| Disaster Recovery | Restores systems after failures |
| CDN | Delivers content from nearby servers |
| Edge Computing | Processes data closer to users |
| Serverless | Run code without managing servers |
| Top Providers | AWS, Azure, GCP |

---

⭐ **If these notes helped you, consider giving this repository a Star!**
