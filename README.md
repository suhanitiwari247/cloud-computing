CLOUD COMPUTING NOTES (FINAL COPY-PASTE VERSION)
UNIT 1: INTRODUCTION TO CLOUD COMPUTING
What is Cloud Computing?

Cloud Computing is the delivery of computing services such as servers, storage, databases, networking, software, analytics, and intelligence over the Internet ("the Cloud") to provide faster innovation, flexible resources, and economies of scale.

Simple Definition:
Cloud computing means using computing resources over the Internet instead of owning and maintaining physical hardware.

Examples:

Google Drive
Gmail
Dropbox
Microsoft OneDrive
Netflix
YouTube
Amazon Prime Video
Need for Cloud Computing

Traditional IT infrastructure has several limitations:

High hardware cost
High maintenance cost
Limited storage
Difficult scalability
Power consumption
Backup issues
Security management
Software updates

Cloud computing solves these problems by providing resources on demand.

Characteristics of Cloud Computing
1. On-Demand Self-Service

Users can provision computing resources automatically without human interaction.

Example:
Creating an AWS EC2 instance within minutes.

2. Broad Network Access

Cloud services are accessible over the Internet through:

Laptop
Desktop
Mobile
Tablet
3. Resource Pooling

Cloud providers pool computing resources to serve multiple customers.

This is called Multi-Tenancy.

4. Rapid Elasticity

Resources can be increased or decreased automatically according to demand.

Example:
Amazon increases servers during festive sales.

5. Measured Service

Users pay only for the resources they consume.

This is known as the Pay-As-You-Go Model.

Advantages of Cloud Computing
Cost Effective
Scalability
Flexibility
High Availability
Fast Deployment
Automatic Backup
Disaster Recovery
Global Accessibility
Better Collaboration
High Performance
Disadvantages of Cloud Computing
Internet dependency
Downtime
Vendor Lock-in
Security concerns
Privacy issues
Limited control over infrastructure
UNIT 2: CLOUD SERVICE MODELS
1. Infrastructure as a Service (IaaS)

Infrastructure is provided as a service.

The customer manages:

Operating System
Applications
Data

The provider manages:

Servers
Storage
Networking
Virtualization

Examples:

AWS EC2
Azure Virtual Machines
Google Compute Engine
2. Platform as a Service (PaaS)

Platform for application development.

The provider manages:

Infrastructure
Operating System
Runtime
Middleware

The developer only writes application code.

Examples:

Google App Engine
Azure App Service
Heroku
3. Software as a Service (SaaS)

Ready-to-use software delivered over the Internet.

No installation is required.

Examples:

Gmail
Microsoft Office 365
Zoom
Canva
Google Docs
Difference Between IaaS, PaaS and SaaS
Feature	IaaS	PaaS	SaaS
Infrastructure	✔	✔	✔
Operating System	User	Provider	Provider
Runtime	User	Provider	Provider
Applications	User	User	Provider
End User	Developers	Developers	Everyone
UNIT 3: CLOUD DEPLOYMENT MODELS
1. Public Cloud

Cloud infrastructure owned by third-party providers.

Examples:

AWS
Azure
Google Cloud Platform

Advantages:

Low Cost
Easy to Use
Highly Scalable

Disadvantages:

Lower security compared to private cloud
2. Private Cloud

Cloud infrastructure dedicated to a single organization.

Advantages:

High Security
Better Control

Disadvantages:

High Cost
3. Hybrid Cloud

Combination of Public Cloud and Private Cloud.

Advantages:

Flexibility
Cost Optimization
Better Security
4. Community Cloud

Shared by organizations with similar objectives.

Examples:

Government Organizations
Educational Institutions
Hospitals
UNIT 4: VIRTUALIZATION
What is Virtualization?

Virtualization is the process of creating virtual versions of physical resources like servers, storage, operating systems, or networks.

It allows multiple virtual machines to run on a single physical server.

Benefits of Virtualization
Better Resource Utilization
Lower Hardware Cost
Easy Backup
High Availability
Energy Efficient
Improved Disaster Recovery
Hypervisor

A Hypervisor is software that creates and manages virtual machines.

Type 1 Hypervisor (Bare Metal)

Runs directly on hardware.

Examples:

VMware ESXi
Microsoft Hyper-V
Xen
Type 2 Hypervisor

Runs on top of an operating system.

Examples:

Oracle VirtualBox
VMware Workstation
UNIT 5: CONTAINERS
Docker

Docker is a containerization platform that packages applications with all their dependencies.

Advantages:

Lightweight
Portable
Faster Deployment
Easy Scaling
Virtual Machine vs Docker
Docker	Virtual Machine
Lightweight	Heavy
Shares Host OS	Separate OS
Fast Startup	Slow Startup
Less Memory	More Memory
Kubernetes

Kubernetes is a container orchestration platform.

Functions:

Automatic Deployment
Auto Scaling
Load Balancing
Self Healing
Container Management
UNIT 6: CLOUD STORAGE
Types of Cloud Storage
Object Storage

Stores files as objects.

Examples:

Amazon S3
Google Cloud Storage
Block Storage

Stores data in blocks.

Used for:

Virtual Machines
Databases

Example:
Amazon EBS

File Storage

Stores files in a shared file system.

Example:
Amazon EFS

UNIT 7: CLOUD SECURITY
CIA Triad
Confidentiality

Ensures only authorized users access information.

Methods:

Passwords
Encryption
Authentication
Integrity

Ensures data is accurate and unaltered.

Methods:

Hashing
Checksums
Availability

Ensures services are available whenever needed.

Methods:

Backup
Redundant Servers
Load Balancing
Identity and Access Management (IAM)

IAM controls who can access cloud resources.

Functions:

Authentication
Authorization
User Management
Role Management

Examples:

AWS IAM
Azure Active Directory
Encryption

Encryption converts readable data (Plain Text) into unreadable data (Cipher Text).

Types of Encryption

Symmetric Encryption

Same key for encryption and decryption.

Asymmetric Encryption

Public Key
Private Key
UNIT 8: LOAD BALANCING
What is Load Balancing?

Load Balancing distributes incoming traffic across multiple servers.

Advantages:

High Availability
Better Performance
Prevents Server Overload
Fault Tolerance
UNIT 9: AUTO SCALING
What is Auto Scaling?

Automatically increases or decreases computing resources according to workload.

Advantages:

Cost Saving
Better Performance
Automatic Resource Management
UNIT 10: BACKUP AND DISASTER RECOVERY
Backup

A backup is a copy of data stored for future recovery.

Purpose:

Recover deleted files
Restore corrupted data
Disaster Recovery (DR)

Disaster Recovery is the process of restoring systems after disasters.

Examples:

Fire
Flood
Cyber Attack
Hardware Failure

Benefits:

Business Continuity
Data Protection
Reduced Downtime
UNIT 11: CONTENT DELIVERY NETWORK (CDN)
What is CDN?

A Content Delivery Network stores copies of website content on multiple servers worldwide.

Examples:

Amazon CloudFront
Cloudflare
Akamai

Advantages:

Faster Loading
Lower Latency
Better User Experience
UNIT 12: SERVERLESS COMPUTING
What is Serverless Computing?

Serverless computing allows developers to run code without managing servers.

The cloud provider automatically manages infrastructure.

Examples:

AWS Lambda
Azure Functions
Google Cloud Functions

Advantages:

No Server Management
Automatic Scaling
Pay Only When Code Runs
UNIT 13: EDGE COMPUTING
What is Edge Computing?

Edge Computing processes data near the source instead of sending it to a centralized cloud.

Applications:

IoT
Smart Cities
Autonomous Vehicles
Healthcare

Advantages:

Low Latency
Faster Processing
Reduced Bandwidth Usage
UNIT 14: MAJOR CLOUD PROVIDERS
Amazon Web Services (AWS)

Popular Services:

EC2
S3
RDS
Lambda
IAM
CloudFront
Microsoft Azure

Popular Services:

Virtual Machines
Blob Storage
Azure SQL Database
Azure Functions
Azure Active Directory
Google Cloud Platform (GCP)

Popular Services:

Compute Engine
Cloud Storage
BigQuery
Vertex AI
Cloud Functions
APPLICATIONS OF CLOUD COMPUTING
Email Services
Video Streaming
Online Gaming
E-Commerce
Social Media
Online Banking
Healthcare
Education
Artificial Intelligence
Machine Learning
Big Data Analytics
Disaster Recovery
File Storage
Mobile Applications
INTERVIEW QUESTIONS
What is Cloud Computing?
Explain the characteristics of Cloud Computing.
What are the advantages and disadvantages of Cloud Computing?
Explain IaaS, PaaS, and SaaS with examples.
Differentiate Public Cloud and Private Cloud.
What is Hybrid Cloud?
What is Virtualization?
What is a Hypervisor? Explain its types.
What is Docker?
Difference between Docker and Virtual Machine.
What is Kubernetes?
Explain Cloud Storage types.
What is IAM?
Explain the CIA Triad.
What is Encryption?
Explain Load Balancing.
What is Auto Scaling?
What is Disaster Recovery?
What is Serverless Computing?
Explain CDN and Edge Computing.
QUICK REVISION
Cloud Computing = Delivery of IT services over the Internet.
IaaS = Infrastructure as a Service.
PaaS = Platform as a Service.
SaaS = Software as a Service.
Public Cloud = Available to everyone.
Private Cloud = Dedicated to one organization.
Hybrid Cloud = Combination of Public and Private Clouds.
Virtualization = Multiple virtual machines on one physical machine.
Hypervisor = Software that creates and manages virtual machines.
Docker = Containerization platform.
Kubernetes = Container orchestration platform.
IAM = Identity and Access Management.
CIA = Confidentiality, Integrity, Availability.
Load Balancer = Distributes traffic across servers.
Auto Scaling = Automatically adjusts resources based on demand.
Backup = Copy of data for recovery.
Disaster Recovery = Restores systems after failures.
CDN = Delivers content from nearby servers.
Edge Computing = Processes data closer to users/devices.
Serverless Computing = Run code without managing servers.
Top Cloud Providers = AWS, Microsoft Azure, Google Cloud Platform (GCP).
