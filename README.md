# Google Cloud vProfile Deployment Project

## Project Overview

This project demonstrates the deployment of the vProfile application on Google Cloud Platform (GCP) using a secure, scalable, and production-style architecture.

The implementation includes custom networking, private and public subnets, Bastion Host access, Cloud SQL, Memorystore, Cloud DNS, Managed Instance Groups (MIG), Auto Scaling, HTTP/HTTPS Load Balancing, SSL certificate management, and GoDaddy DNS integration.

The entire project was performed using the Google Cloud CLI (`gcloud`) and automated through reusable shell scripts and startup scripts.

---

# Technologies Used

* Google Cloud Platform (GCP)
* Linux
* Bash Scripting
* Apache Tomcat 10
* Java 17
* Maven 3.9
* MySQL 8
* Memcached
* Cloud SQL
* Memorystore
* Cloud DNS
* Managed Instance Groups
* Auto Scaling
* Global HTTP/HTTPS Load Balancer
* Google Certificate Manager
* GoDaddy DNS

---

# Architecture Overview

## Networking Layer

A custom VPC was created with four subnets:

### Public Subnets

* public-01 (172.20.1.0/24)
* public-02 (172.20.2.0/24)

### Private Subnets

* private-01 (172.20.3.0/24)
* private-02 (172.20.4.0/24)

Public subnets host externally accessible resources such as the Bastion Host.

Private subnets host application instances, Cloud SQL, and Memorystore integrations.

---

## Access Layer

### Bastion Host

A Bastion Host was deployed in the public subnet to provide secure administrative access to resources running inside private subnets.

SSH access to application instances is performed through the Bastion Host.

---

## Database Layer

### Cloud SQL (MySQL 8)

A private Cloud SQL MySQL instance was deployed using Private Service Access.

The application database:

```text
accounts
```

was created and initialized using the application's SQL schema.

---

## Cache Layer

### Memorystore (Memcache)

Google Cloud Memorystore was deployed to provide in-memory caching for the vProfile application.

---

## DNS Layer

### Private Cloud DNS

A private DNS zone:

```text
vprofile.internal
```

was created.

Internal DNS records were configured for:

* Cloud SQL
* Memorystore

This allows application services to communicate using DNS names rather than IP addresses.

---

## Application Layer

### Apache Tomcat

Application instances run:

* Java 17
* Apache Tomcat 10
* Maven
* vProfile Application

The application is deployed as:

```text
ROOT.war
```

inside Tomcat.

---

## Image-Based Deployment

After validating the application server:

1. Snapshot was created
2. Custom image was created
3. Instance Template was created
4. Managed Instance Group was created

This approach ensures every new instance is deployed with a preconfigured application stack.

---

## Auto Scaling Layer

Managed Instance Groups were configured with:

* Minimum Instances: 2
* Maximum Instances: 4
* CPU Utilization Target: 60%
* Load Balancing Utilization Target: 80%

Instances automatically scale based on incoming traffic and utilization.

---

## Load Balancing Layer

### Components Used

* Health Check
* Backend Service
* URL Map
* HTTP Proxy
* HTTPS Proxy
* Forwarding Rules
* Global Static IP

The load balancer distributes traffic across healthy instances inside the Managed Instance Group.

---

# Traffic Flow

## HTTP Flow

User
→ Load Balancer Static IP
→ Port 80
→ HTTP Proxy
→ URL Map
→ Backend Service
→ Managed Instance Group
→ Tomcat (8080)

---

## HTTPS Flow

User
→ GoDaddy DNS
→ HTTPS Load Balancer
→ Port 443
→ HTTPS Proxy
→ SSL Certificate Validation
→ URL Map
→ Backend Service
→ Managed Instance Group
→ Tomcat (8080)

---

# GCP Services Used

* VPC Network
* Cloud Router
* Cloud NAT
* Firewall Rules
* Compute Engine
* Cloud SQL
* Memorystore
* Cloud DNS
* Private Service Access
* Managed Instance Groups
* Instance Templates
* Health Checks
* Backend Services
* URL Maps
* Global Load Balancer
* Certificate Manager

---

# Security Features

### Network Isolation

Application servers are deployed in private subnets without public IP addresses.

### Bastion-Based Access

Administrative access is restricted through the Bastion Host.

### Cloud NAT

Private instances can access the internet for updates and package installations without exposing public IPs.

### Private Service Access

Cloud SQL communicates through private networking.

### SSL/TLS Encryption

HTTPS communication is secured using certificates managed through Google Certificate Manager.

### Firewall Rules

Access is restricted through explicit firewall policies for:

* Bastion SSH Access
* Bastion to Application Access
* Load Balancer to Application Access

---

# Deployment Workflow

1. Enable required Google Cloud APIs
2. Create custom VPC
3. Create public and private subnets
4. Configure Cloud Router
5. Configure Cloud NAT
6. Create firewall rules
7. Deploy Bastion Host
8. Configure Private Service Access
9. Deploy Cloud SQL
10. Create application database
11. Deploy Memorystore
12. Configure Cloud DNS
13. Create DNS records
14. Deploy Golden Application Server
15. Validate application deployment
16. Create snapshot
17. Create custom image
18. Create Instance Template
19. Create Managed Instance Group
20. Configure Auto Scaling
21. Configure Health Checks
22. Configure Backend Services
23. Configure URL Maps
24. Configure HTTP Load Balancer
25. Configure SSL Certificate
26. Configure HTTPS Load Balancer
27. Configure GoDaddy DNS
28. Validate HTTP and HTTPS access

---

# Key Learning Outcomes

Through this project, I gained hands-on experience with:

* Designing custom VPC architectures
* Public and private subnet implementation
* Cloud Router and Cloud NAT configuration
* Bastion Host deployment
* Cloud SQL private connectivity
* Memorystore integration
* Private Cloud DNS configuration
* Application image creation
* Managed Instance Groups
* Auto Scaling
* Health Checks
* HTTP Load Balancing
* HTTPS Load Balancing
* SSL Certificate Management
* GoDaddy DNS integration
* Infrastructure automation using gcloud CLI

---

# Conclusion

This project provided practical experience in designing and deploying a secure, scalable, and highly available application architecture on Google Cloud Platform.

By combining networking, managed services, automation, load balancing, and HTTPS security, I was able to build an end-to-end deployment environment that closely resembles a production-grade cloud implementation.
