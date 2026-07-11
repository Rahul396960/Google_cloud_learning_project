# Deployment Guide – Google Cloud vProfile Project

## Project Purpose

This document contains the complete implementation steps used to deploy the vProfile application on Google Cloud Platform using Google Cloud CLI.

The deployment includes:

* Custom VPC
* Public and Private Subnets
* Cloud Router
* Cloud NAT
* Firewall Rules
* Bastion Host
* Cloud SQL (MySQL)
* Memorystore (Memcache)
* Cloud DNS
* Golden Application Server
* Custom Images
* Managed Instance Groups
* Auto Scaling
* HTTP Load Balancer
* HTTPS Load Balancer
* Google Certificate Manager
* GoDaddy DNS Integration

---

# Environment Variables

The following variables were defined before starting the deployment.

| Variable       | Value                |
| -------------- | -------------------- |
| PROJECT_ID     | `<GCPprojectName>`   |
| REGION         | us-central1          |
| ZONE           | us-central1-a        |
| APP_NAME       | vprofile             |
| DOMAIN         | `<YourDomainName>`   |
| SUBDOMAIN      | vprogcp              |
| MY_IP          | 0.0.0.0/0            |
| VPC            | vprofile-vpc         |
| PUB_SUBNET_01  | public-01            |
| PUB_SUBNET_02  | public-02            |
| PRIV_SUBNET_01 | private-01           |
| PRIV_SUBNET_02 | private-02           |
| ROUTER         | vprofile-router      |
| NAT            | vprofile-nat         |
| BASTION        | bastion              |
| DB             | vprofile-db          |
| MEMCACHE       | vprofile-memcache    |
| GOLDEN         | vprofile-golden      |
| SNAPSHOT       | vprofile-snapshot    |
| IMAGE          | vprofile-image       |
| TEMPLATE       | vprofile-template    |
| MIG            | vprofile-mig         |
| HEALTH_CHECK   | vprofile-hc          |
| BACKEND        | vprofile-backend     |
| URL_MAP        | vprofile-urlmap      |
| HTTP_PROXY     | vprofile-http-proxy  |
| HTTPS_PROXY    | vprofile-https-proxy |
| LB_IP          | vprofile-lb-ip       |
| HTTP_LB        | vprofile-http-lb     |
| HTTPS_LB       | vprofile-https-lb    |
| PRIVATE_ZONE   | vprofile-private     |
| PRIVATE_DNS    | vprofile.internal    |
| TAG_BASTION    | bastion              |
| TAG_APP        | app                  |

---

# Step 1 – Enable Required Google Cloud APIs

Before creating any resources, I enabled all required Google Cloud services.

This ensures the project has permission to create networking, database, DNS, cache, certificate, and compute resources.

### Command

```bash
gcloud services enable \
compute.googleapis.com \
dns.googleapis.com \
sqladmin.googleapis.com \
sql-component.googleapis.com \
memcache.googleapis.com \
certificatemanager.googleapis.com \
servicenetworking.googleapis.com \
--quiet
```

---

# Step 2 – Create Custom VPC

I created a custom VPC named:

```text
vprofile-vpc
```

Using a custom VPC gives complete control over subnet planning, firewall rules, routing, and future network expansion.

### Command

```bash
gcloud compute networks create "vprofile-vpc" \
--subnet-mode=custom
```

---

# Step 3 – Create Public and Private Subnets

The VPC was divided into separate public and private networks.

This separation improves security by keeping application instances isolated from direct internet access.

### Subnet Layout

| Subnet     | CIDR          |
| ---------- | ------------- |
| public-01  | 172.20.1.0/24 |
| public-02  | 172.20.2.0/24 |
| private-01 | 172.20.3.0/24 |
| private-02 | 172.20.4.0/24 |

### Create Public Subnet 01

```bash
gcloud compute networks subnets create "public-01" \
--network="vprofile-vpc" \
--region="us-central1" \
--range=172.20.1.0/24
```

The same command was repeated for the remaining three subnets using their respective subnet names and CIDR ranges.

---

# Step 4 – Create Cloud Router

Cloud NAT requires a Cloud Router.

The router is responsible for managing routes between private instances and NAT services.

### Command

```bash
gcloud compute routers create "vprofile-router" \
--network="vprofile-vpc" \
--region="us-central1"
```

---

# Step 5 – Create Cloud NAT

Application servers are deployed inside private subnets and do not have public IP addresses.

Cloud NAT allows those private instances to:

* Download operating system updates
* Install software packages
* Access external repositories
* Reach internet services

without exposing them directly to the internet.

### Command

```bash
gcloud compute routers nats create "vprofile-nat" \
--router="vprofile-router" \
--region="us-central1" \
--auto-allocate-nat-external-ips \
--nat-all-subnet-ip-ranges
```

---

# Step 6 – Create Firewall Rules

Firewall rules were created to control communication between users, bastion hosts, load balancers, and application instances.

## Allow SSH Access From Internet To Bastion

This rule allows SSH access on port 22 to the bastion host.

### Command

```bash
gcloud compute firewall-rules create allow-ssh-internet \
--network="vprofile-vpc" \
--allow tcp:22 \
--source-ranges="0.0.0.0/0" \
--target-tags="bastion" \
--direction=INGRESS
```

### Reason

This rule allows administrative access to the Bastion Host from any location.

---

## Allow Bastion To Access Application Servers

Application servers are deployed inside private subnets.

Direct SSH access is not allowed.

Instead, SSH access must originate from the Bastion Host.

### Command

```bash
gcloud compute firewall-rules create allow-ssh-bastion \
--network="vprofile-vpc" \
--allow tcp:22 \
--source-tags="bastion" \
--target-tags="app" \
--direction=INGRESS
```

### Reason

This ensures only Bastion Hosts can access application instances.

---

## Allow Load Balancer To Access Application

Google Load Balancers perform health checks and send traffic using specific IP ranges.

This rule allows the Load Balancer to reach Tomcat running on port 8080.

### Command

```bash
gcloud compute firewall-rules create allow-lb-2-app \
--network="vprofile-vpc" \
--allow tcp:8080 \
--source-ranges=130.211.0.0/22,35.191.0.0/16 \
--target-tags="app" \
--direction=INGRESS
```

### Reason

Without this rule, health checks and user traffic from the Load Balancer would fail.

---


# Step 7 – Create Bastion Host

Before deploying application servers, I created a Bastion Host inside the public subnet.

The Bastion Host acts as a secure jump server from which I can access all private resources deployed inside the private subnets.

To automate the initial configuration, I created a startup script named:

```text
bastion.sh
```

The script performs the following tasks:

* Creates a `devops` user
* Grants passwordless sudo access
* Creates the `.ssh` directory
* Adds my desktop public SSH key to `authorized_keys`
* Configures required permissions

### Startup Script

```bash
#!/bin/bash
set -e

useradd -m -s /bin/bash devops

echo "devops ALL=(ALL) NOPASSWD:ALL" > /etc/sudoers.d/devops

mkdir -p /home/devops/.ssh

echo "$SSH_KEY" > /home/devops/.ssh/authorized_keys

chmod 700 /home/devops/.ssh
chmod 600 /home/devops/.ssh/authorized_keys

chown -R devops:devops /home/devops/.ssh
```

### Reason

This startup script ensures that the Bastion Host is automatically configured immediately after deployment without requiring manual intervention.

---

## Create Bastion Host VM

Once the startup script was ready, I launched the Bastion Host inside subnet:

```text
public-01
```

### Command

```bash
gcloud compute instances create "bastion" \
    --zone="us-central1-a" \
    --machine-type=e2-micro \
    --subnet="public-01" \
    --tags="bastion" \
    --image-family=ubuntu-2404-lts-amd64 \
    --image-project=ubuntu-os-cloud \
    --metadata-from-file=startup-script=bastion.sh \
    --quiet
```

### Reason

The Bastion Host is the only VM exposed to the internet and acts as the secure administrative entry point into the environment.

---

## Bastion Validation

After deployment:

1. I verified the VM from Compute Engine.
2. I verified firewall rules from Network Security.
3. I connected to the Bastion Host using my desktop private key.

### Example Command

```bash
ssh -i <private-key-file> <public-ip>
```

Successful login confirmed:

* Firewall configuration is working
* Public subnet routing is working
* SSH key authentication is working

---

# Step 8 – Configure Private Service Access

Cloud SQL requires private communication with resources inside the VPC.

To achieve this, I configured Private Service Access using VPC Peering.

### Command

```bash
gcloud services vpc-peerings connect \
    --service=servicenetworking.googleapis.com \
    --ranges=google-psa-range \
    --network="vprofile-vpc" \
    --quiet
```

### Reason

This creates connectivity between my VPC and Google-managed services so that Cloud SQL and other managed services can communicate using private IP addresses.

---

# Step 9 – Create Cloud SQL MySQL Instance

After configuring Private Service Access, I deployed a private MySQL instance.

The database was intentionally deployed without a public IP address.

### Command

```bash
gcloud beta sql instances create "vprofile-db" \
    --database-version=MYSQL_8_0 \
    --tier=db-f1-micro \
    --region="us-central1" \
    --no-assign-ip \
    --allocated-ip-range-name=google-psa-range \
    --network="projects/$PROJECT_ID/global/networks/vprofile-vpc" \
    --quiet
```

### Reason

Using:

```text
--no-assign-ip
```

ensures the database is accessible only through private networking and cannot be reached directly from the internet.

---

# Step 10 – Create Application Database

Once the Cloud SQL instance was deployed, I created the database required by the application.

### Command

```bash
gcloud sql databases create accounts \
    --instance="vprofile-db" \
    --quiet
```

### Reason

The vProfile application stores its data inside the `accounts` database.

---

# Step 11 – Configure MySQL Root Password

After creating the database, I configured the MySQL root password.

### Command

```bash
gcloud sql users set-password root \
    --host=% \
    --instance="vprofile-db" \
    --password="$DB_PASSWORD" \
    --quiet
```

### Reason

This password will be used later while importing the schema and validating database connectivity.

---

# Step 12 – Deploy Memorystore (Memcache)

The vProfile application uses Memcache for caching.

To support this requirement, I deployed Google Cloud Memorystore.

### Command

```bash
gcloud memcache instances create "vprofile-memcache" \
    --region="us-central1" \
    --node-count=1 \
    --node-cpu=2 \
    --node-memory=2GB \
    --authorized-network="projects/$PROJECT_ID/global/networks/vprofile-vpc" \
    --quiet
```

### Reason

Memcache improves application performance by reducing repeated database reads and serving frequently requested data from memory.

---

# Step 13 – Import Application Schema

While Memorystore was being provisioned, I prepared the database schema.

To do this:

1. I SSH'd into the Bastion Host.
2. Connected to Cloud SQL using its private IP.
3. Imported the SQL schema downloaded from GitHub.

### MySQL Connection

```bash
mysql -h <CloudSQL-IP> -u root -p
```

### Schema Import

```bash
mysql -h <CloudSQL-IP> \
-u root \
-p accounts < schema.sql
```

### Reason

The application requires tables, indexes, and initial schema objects before it can start successfully.

---

# Step 14 – Validate Database and Memorystore

After the schema import:

### Database Validation

I logged into MySQL and confirmed:

* Database exists
* Tables were created
* Schema import completed successfully

### Memorystore Validation

I verified from the Google Cloud Console that:

* Memorystore instance was active
* Private IP was assigned
* Instance health was normal

---

# Step 15 – Create Private Cloud DNS Zone

The application configuration references services by hostname rather than IP address.

To support internal name resolution, I created a private Cloud DNS zone.

### Command

```bash
gcloud dns managed-zones create "vprofile-private" \
    --dns-name="vprofile.internal" \
    --networks="vprofile-vpc" \
    --visibility=private \
    --description="Private DNS for vProfile"
```

### Reason

Private DNS simplifies service discovery and avoids hardcoding IP addresses inside application configuration files.

---

# Step 16 – Retrieve Cloud SQL and Memorystore Addresses

Before creating DNS records, I retrieved their addresses.

### Cloud SQL Address

```bash
DB_IP=$(gcloud sql instances describe "vprofile-db" \
--format="value(ipAddresses[0].ipAddress)")
```

### Memorystore Address

```bash
MC_IP=$(gcloud memcache instances describe "vprofile-memcache" \
--region="us-central1" \
--format="value(memcacheNodes[0].host)")
```

### Reason

These values are required when creating DNS records.

---

# Step 17 – Create DNS Record for Cloud SQL

I used Cloud DNS transactions to safely create records.

### Purpose

The hostname:

```text
vprodb.vprofile.internal
```

will resolve to the Cloud SQL private IP.

### Reason

The application configuration can reference the database using DNS rather than a static IP address.

---

# Step 18 – Create DNS Record for Memorystore

Similarly, I created a DNS entry for Memorystore.

### Purpose

The hostname:

```text
vpromc.vprofile.internal
```

will resolve to the Memorystore address.

### Reason

This provides consistent service discovery and simplifies future infrastructure changes.

---

# DNS Validation

After both records were created, I listed all records and verified:

* Cloud SQL DNS entry exists
* Memorystore DNS entry exists
* Records resolve correctly within the VPC

At this point:

* Networking was completed
* Database layer was completed
* Cache layer was completed
* Internal DNS was completed

The environment was now ready for application deployment.


# Step 19 – Create Golden Application Server

With networking, database, caching, and DNS already configured, I proceeded to create the application server.

The purpose of this server was:

* Install all required software
* Build the vProfile application
* Deploy the application into Tomcat
* Validate functionality
* Create a reusable image for Managed Instance Groups

This instance was intentionally deployed inside:

```text
private-01
```

and was not assigned any public IP address.

### Reason

End users will never access the application server directly.

All user traffic will eventually flow through the Load Balancer, while administrative access will be performed through the Bastion Host.

---

# Step 20 – Create Application Startup Script

Before creating the VM, I prepared a startup script named:

```text
app-golden.sh
```

This script automates the complete server configuration.

The script performs the following tasks:

### Operating System Configuration

* Creates the `devops` user
* Configures passwordless sudo access
* Configures SSH public key authentication

### Java Installation

Installs:

* OpenJDK 17
* OpenJDK Headless

### Utility Installation

Installs:

* Git
* Wget
* Zip
* Unzip
* Rsync

### Apache Tomcat Installation

Downloads:

```text
Apache Tomcat 10.1.26
```

Creates:

```text
/usr/local/tomcat
```

Configures:

```text
systemd service
```

and enables automatic startup.

### Maven Installation

Downloads:

```text
Apache Maven 3.9.9
```

and installs it under:

```text
/usr/local/maven3.9
```

### Application Build

The startup script clones:

```text
https://github.com/hkhcoder/vprofile-project.git
```

using:

```text
gcp branch
```

and builds the application using Maven.

### Application Deployment

The generated WAR file:

```text
vprofile-v2.war
```

is copied to:

```text
/usr/local/tomcat/webapps/ROOT.war
```

Tomcat is then restarted.

### Firewall Configuration

Port:

```text
8080
```

is opened locally for application access.

---

## Why Use a Startup Script?

The startup script allows the entire application stack to be built automatically.

This ensures:

* Consistent deployments
* Reduced manual work
* Repeatable infrastructure provisioning

---

# Step 21 – Deploy Golden Application Instance

After preparing the startup script, I created the application VM.

### Command

```bash
gcloud compute instances create "vprofile-golden" \
    --zone="us-central1-a" \
    --machine-type=e2-small \
    --subnet="private-01" \
    --no-address \
    --tags="app" \
    --image-family=ubuntu-2404-lts-amd64 \
    --image-project=ubuntu-os-cloud \
    --metadata-from-file=startup-script=app-golden.sh \
    --quiet
```

### Reason

This instance serves as the master image source for all future application instances.

The startup script performs both:

* Application build
* Application deployment

As a result, the image created later will already contain a fully configured application stack.

This significantly reduces startup time when launching new instances from Managed Instance Groups.

---

# Step 22 – Validate Application Server Connectivity

After deployment, I verified two important things.

## Internet Access Validation

Because the server resides in a private subnet, it depends entirely on Cloud NAT for internet connectivity.

Successful installation of:

* Java
* Maven
* Tomcat
* GitHub repository

confirmed that Cloud NAT was working correctly.

---

## Bastion-to-Application Connectivity

I logged into the Bastion Host using my desktop private key.

Since the application server contains my desktop public key, I copied the corresponding private key onto the Bastion Host.

After that, I used the Bastion Host to SSH into the application server.

### Reason

This validates:

* Firewall rules
* Private subnet connectivity
* Bastion architecture

---

# Step 23 – Validate Application Deployment

After logging into the application server, I verified:

### Tomcat Status

```bash
systemctl status tomcat
```

### Reason

Confirms that Tomcat started successfully after deployment.

---

### Application Validation

```bash
curl localhost:8080
```

### Reason

If the application is deployed correctly, Tomcat should return the application's HTML response.

This confirms:

* Application build completed successfully
* WAR deployment completed successfully
* Tomcat is serving requests

---

# Step 24 – Stop Golden Instance

Once all validation checks passed, I stopped the instance.

### Command

```bash
gcloud compute instances stop "vprofile-golden" \
--zone="us-central1-a"
```

### Reason

The instance must be shut down before creating a clean snapshot.

This ensures disk consistency.

---

# Step 25 – Create Snapshot

After stopping the server, I created a disk snapshot.

### Command

```bash
gcloud compute disks snapshot "vprofile-golden" \
--snapshot-names="vprofile-snapshot" \
--zone="us-central1-a"
```

### Reason

The snapshot serves as a recovery point and source for creating reusable images.

---

# Step 26 – Create Custom Image

After confirming the snapshot was successfully created, I generated a custom image.

### Command

```bash
gcloud compute images create "vprofile-image" \
--source-snapshot="vprofile-snapshot" \
--storage-location="us-central1"
```

### Reason

The custom image contains:

* Ubuntu OS
* Java
* Maven
* Tomcat
* Application deployment
* Application configuration

This allows future instances to start immediately without rebuilding the application.

---

# Step 27 – Delete Golden Instance

After the image was successfully created, the Golden Instance was no longer required.

### Command

```bash
gcloud compute instances delete "vprofile-golden" \
--zone="us-central1-a"
```

### Reason

The custom image now acts as the reusable deployment source.

Keeping the Golden Instance running would unnecessarily consume resources.

---

# Current Project Status

At this stage, the following components were fully configured:

### Networking

* VPC
* Public Subnets
* Private Subnets
* Cloud Router
* Cloud NAT
* Firewall Rules

### Access

* Bastion Host

### Database

* Cloud SQL
* Database Schema

### Cache

* Memorystore

### DNS

* Private Cloud DNS

### Application

* Tomcat
* Java
* Maven
* vProfile Deployment

### Imaging

* Snapshot
* Custom Image

The project was now ready for:

* Instance Templates
* Managed Instance Groups
* Auto Scaling
* Load Balancing
* SSL Configuration

# Step 28 – Create Instance Template

After creating the reusable custom image, I created an Instance Template.

The template acts as a blueprint that defines how future application instances should be created.

Instead of installing software every time a new VM is launched, instances can now be created directly from the custom image.

### Command

```bash
gcloud compute instance-templates create "vprofile-template" \
    --machine-type=e2-micro \
    --image="vprofile-image" \
    --subnet="private-01" \
    --region="us-central1" \
    --no-address \
    --tags="app" \
    --quiet
```

### Reason

The Instance Template ensures every new application instance is created with the exact same operating system, application, and configuration.

---

# Step 29 – Create Managed Instance Group (MIG)

With the template available, I created a Managed Instance Group.

### Command

```bash
gcloud compute instance-groups managed create "vprofile-mig" \
    --zone="us-central1-a" \
    --template="vprofile-template" \
    --size=2 \
    --quiet
```

### Reason

Managed Instance Groups provide:

* Automatic instance management
* Self-healing capabilities
* Auto-scaling support
* Simplified load balancer integration

I started with two instances to ensure application availability.

---

# Step 30 – Configure Auto Scaling

After creating the Managed Instance Group, I enabled Auto Scaling.

### Command

```bash
gcloud compute instance-groups managed set-autoscaling "vprofile-mig" \
    --zone="us-central1-a" \
    --max-num-replicas=4 \
    --min-num-replicas=2 \
    --target-cpu-utilization=0.6 \
    --target-load-balancing-utilization=0.8 \
    --quiet
```

### Reason

This configuration allows Google Cloud to automatically increase or decrease the number of application servers based on load.

### Scaling Configuration

| Parameter                 | Value |
| ------------------------- | ----- |
| Minimum Instances         | 2     |
| Maximum Instances         | 4     |
| CPU Threshold             | 60%   |
| Load Balancer Utilization | 80%   |

This ensures resources are used efficiently while maintaining application performance.

---

# Step 31 – Configure Named Port

The Load Balancer must know which application port should receive traffic.

Since Tomcat serves requests on port 8080, I created a named port.

### Command

```bash
gcloud compute instance-groups managed set-named-ports "vprofile-mig" \
    --zone="us-central1-a" \
    --named-ports=http:8080 \
    --quiet
```

### Reason

The name:

```text
http
```

is later referenced by backend services and health checks.

This mapping tells Google Cloud that HTTP traffic should be forwarded to port 8080 on application instances.

---

# Step 32 – Create HTTP Health Check

To continuously verify application availability, I created a health check.

### Command

```bash
gcloud compute health-checks create http "vprofile-hc" \
    --global \
    --port=8080 \
    --request-path=/ \
    --quiet
```

### Reason

The health check periodically sends HTTP requests to:

```text
http://instance-ip:8080/
```

If an instance stops responding, it is marked unhealthy and removed from service.

---

# Step 33 – Create Backend Service

The backend service acts as the bridge between the Load Balancer and application instances.

### Command

```bash
gcloud compute backend-services create "vprofile-backend" \
    --global \
    --protocol=HTTP \
    --port-name=http \
    --health-checks="vprofile-hc" \
    --quiet
```

### Reason

The backend service:

* Receives traffic from the Load Balancer
* Uses the health check for monitoring
* Knows that application traffic should use port 8080

---

# Step 34 – Attach Managed Instance Group to Backend

After creating the backend service, I attached the Managed Instance Group.

### Command

```bash
gcloud compute backend-services add-backend "vprofile-backend" \
    --global \
    --instance-group="vprofile-mig" \
    --instance-group-zone="us-central1-a" \
    --quiet
```

### Reason

This step informs the Load Balancer where application traffic should be delivered.

---

# Step 35 – Create URL Map

A URL Map determines how incoming requests are routed.

### Command

```bash
gcloud compute url-maps create "vprofile-urlmap" \
    --default-service="vprofile-backend" \
    --quiet
```

### Reason

For this project, all incoming requests are routed to the same backend service.

In larger environments, URL Maps can route requests to different services based on URL paths.

---

# Step 36 – Create HTTP Proxy

The HTTP Proxy receives HTTP requests from the Load Balancer frontend.

### Command

```bash
gcloud compute target-http-proxies create "vprofile-http-proxy" \
    --url-map="vprofile-urlmap" \
    --quiet
```

### Reason

The HTTP Proxy uses the URL Map to determine where requests should be forwarded.

---

# Step 37 – Reserve Global Static IP

I reserved a global static IP address for the Load Balancer.

### Command

```bash
gcloud compute addresses create "vprofile-lb-ip" \
    --global \
    --quiet
```

### Reason

A static IP ensures the application endpoint remains unchanged even if backend infrastructure changes.

This IP will later be mapped to the public domain.

---

# Step 38 – Create HTTP Forwarding Rule

I connected the Load Balancer frontend to the HTTP Proxy.

### Command

```bash
gcloud compute forwarding-rules create "vprofile-http-lb" \
    --global \
    --target-http-proxy="vprofile-http-proxy" \
    --ports=80 \
    --address="vprofile-lb-ip" \
    --quiet
```

### Reason

This rule listens on:

```text
Port 80
```

and forwards requests to the HTTP Proxy.

The HTTP Proxy then uses the URL Map and Backend Service to ultimately reach Tomcat on port 8080.

Although the application runs on port 8080, users access it through the standard HTTP port 80.

---

# Step 39 – Validate HTTP Load Balancer

After creating the Load Balancer components, I verified:

* Managed Instance Group
* Health Check
* Backend Service
* URL Map
* HTTP Proxy
* Static IP
* Forwarding Rule

from the Google Cloud Console.

I then accessed the reserved Load Balancer IP address from a browser.

Successful application access confirmed:

* Backend instances were healthy
* Load Balancer routing was working
* Tomcat was serving requests correctly

---

# Step 40 – Create DNS Authorization

To enable HTTPS, I first created a DNS Authorization.

### Command

```bash
gcloud certificate-manager dns-authorizations create auth-vprogcp \
    --domain="<YourDomainName>" \
    --quiet
```

### Reason

Google requires proof of domain ownership before issuing SSL certificates.

---

# Step 41 – Retrieve DNS Challenge

### Command

```bash
gcloud certificate-manager dns-authorizations describe auth-vprogcp
```

### Reason

This command provides the DNS verification record that must be added to GoDaddy.

I copied the challenge record and created the corresponding DNS entry inside my GoDaddy account.

---

# Step 42 – Create SSL Certificate

After domain ownership was verified, I created the SSL certificate.

### Command

```bash
gcloud certificate-manager certificates create cert-vprogcp \
    --domains="*.<YourDomainName>" \
    --dns-authorizations=auth-vprogcp \
    --quiet
```

### Reason

This certificate will secure HTTPS communication between users and the Load Balancer.

---

# Step 43 – Create Certificate Map

### Command

```bash
gcloud certificate-manager maps create map-vprogcp \
    --quiet
```

### Reason

Certificate Maps allow certificates to be associated with specific hostnames.

---

# Step 44 – Create Certificate Map Entry

### Command

```bash
gcloud certificate-manager maps entries create entry-vprogcp \
    --map=map-vprogcp \
    --hostname="*.<YourDomainName>" \
    --certificates=cert-vprogcp \
    --quiet
```

### Reason

This binds the SSL certificate to the application domain.

---

# Step 45 – Verify Certificate Status

### Command

```bash
gcloud certificate-manager certificates describe cert-vprogcp
```

### Reason

Before proceeding, I confirmed that the certificate status became ACTIVE.

---

# Step 46 – Create HTTPS Proxy

After the certificate became active, I created an HTTPS Proxy.

### Command

```bash
gcloud compute target-https-proxies create "vprofile-https-proxy" \
    --url-map="vprofile-urlmap" \
    --certificate-map=map-vprogcp \
    --quiet
```

### Reason

The HTTPS Proxy terminates SSL connections and forwards decrypted traffic to backend services.

---

# Step 47 – Create HTTPS Forwarding Rule

Finally, I created the HTTPS forwarding rule.

### Command

```bash
gcloud compute forwarding-rules create "vprofile-https-lb" \
    --global \
    --target-https-proxy="vprofile-https-proxy" \
    --ports=443 \
    --address="vprofile-lb-ip" \
    --quiet
```

### Reason

This enables secure HTTPS access on standard port 443.

---

# Step 48 – Configure GoDaddy DNS

After obtaining the Load Balancer IP address, I created the required DNS record in GoDaddy.

The DNS record mapped:

```text
vprogcp.<YourDomainName>
```

to:

```text
vprofile-lb-ip
```

### Reason

This allows users to access the application using a friendly domain name instead of an IP address.

---

# Step 49 – Final Validation

After DNS propagation completed, I tested both:

### HTTP

```text
http://vprogcp.<YourDomainName>
```

### HTTPS

```text
https://vprogcp.<YourDomainName>
```

Both URLs successfully loaded the vProfile application.

I also confirmed:

* SSL certificate was valid
* HTTPS lock icon appeared
* Load Balancer was routing traffic correctly
* Managed Instance Group instances were healthy
* Auto Scaling configuration was active
* Cloud SQL connectivity was working
* Memorystore connectivity was working
* Internal DNS resolution was working

---

# Project Completion

At the end of this project, I successfully deployed a production-style vProfile environment on Google Cloud Platform using Infrastructure as Code principles through Google Cloud CLI.

The completed environment includes:

### Networking

* Custom VPC
* Public Subnets
* Private Subnets
* Cloud Router
* Cloud NAT
* Firewall Rules

### Access Layer

* Bastion Host

### Data Layer

* Cloud SQL (MySQL)
* Memorystore (Memcache)

### Service Discovery

* Private Cloud DNS

### Application Layer

* Apache Tomcat
* Java 17
* Maven
* vProfile Application

### Compute Layer

* Custom Image
* Instance Template
* Managed Instance Group
* Auto Scaling

### Traffic Layer

* Health Checks
* Backend Service
* URL Map
* HTTP Proxy
* HTTPS Proxy
* Global Load Balancer

### Security Layer

* Google Certificate Manager
* SSL/TLS Certificate
* HTTPS Forwarding Rule
* GoDaddy Domain Integration

This project provided hands-on experience with Google Cloud networking, compute services, managed databases, caching, DNS, load balancing, SSL management, automation, and scalable application deployment.

