# Three-Tier Architecture on AWS using Terraform

## 1. Project Overview

This project focuses on designing and defining a **Three-Tier Architecture on AWS using Terraform (Infrastructure as Code)**.

The architecture separates the application into three logical layers:

1. **Presentation Tier:** Handles incoming user requests through an Application Load Balancer (ALB).
2. **Application Tier:** Runs application servers on EC2 instances inside private subnets.
3. **Database Tier:** Stores application data using Amazon RDS MySQL in private database subnets.

Terraform is used to define AWS infrastructure through reusable and declarative configuration files.

## 2. Technologies and AWS Services Used

- **Terraform:** Infrastructure as Code (IaC).
- **Amazon VPC:** Provides an isolated network environment.
- **Public and Private Subnets:** Separate resources according to their roles.
- **Internet Gateway (IGW):** Enables internet connectivity for public subnets.
- **NAT Gateway:** Allows resources in private application subnets to access the internet outbound.
- **Route Tables:** Control network traffic routing.
- **Security Groups:** Control inbound and outbound traffic.
- **Application Load Balancer (ALB):** Distributes incoming HTTP requests.
- **Target Group:** Registers EC2 instances and performs health checks.
- **Amazon EC2:** Provides application server instances.
- **Amazon RDS MySQL:** Provides a managed relational database.
- **AMI Data Source:** Retrieves the latest matching Amazon Linux 2023 AMI.

## 3. Architecture Design

The architecture uses one VPC with six subnets distributed across two Availability Zones.

### VPC Configuration

- VPC CIDR: `10.0.0.0/16`
- AWS Region: `ap-south-1` (Mumbai)
- Availability Zones: `ap-south-1a` and `ap-south-1b`

### Subnet Configuration

| Tier | Subnet | CIDR Block | Availability Zone |
|---|---|---|---|
| Public | Public A | 10.0.1.0/24 | ap-south-1a |
| Public | Public B | 10.0.2.0/24 | ap-south-1b |
| Application | App A | 10.0.11.0/24 | ap-south-1a |
| Application | App B | 10.0.12.0/24 | ap-south-1b |
| Database | DB A | 10.0.21.0/24 | ap-south-1a |
| Database | DB B | 10.0.22.0/24 | ap-south-1b |

### Network Architecture

- Public subnets contain the internet-facing Application Load Balancer and NAT Gateway.
- Application subnets contain EC2 instances and do not assign public IP addresses.
- Database subnets are private and contain the RDS subnet group.
- Two Availability Zones provide subnet-level distribution across separate zones.

## 4. Network Configuration

### Virtual Private Cloud (VPC)

Created an isolated VPC with CIDR block `10.0.0.0/16`.

Enabled DNS support and DNS hostnames to support DNS-based communication within the VPC.

### Internet Gateway

Created an Internet Gateway and attached it to the VPC.

The public route table uses the Internet Gateway as its default route to enable internet connectivity for public subnet resources.

### Route Tables

Created three route tables:

**1. Public Route Table**
- Added a default route `0.0.0.0/0` pointing to the Internet Gateway.
- Associated it with Public Subnet A and Public Subnet B.

**2. Application Route Table**
- Added a default route `0.0.0.0/0` pointing to the NAT Gateway.
- Associated it with App Subnet A and App Subnet B.
- Allows private application instances to initiate outbound internet connections.

**3. Database Route Table**
- Associated it with DB Subnet A and DB Subnet B.
- No default internet route was added.
- Database subnets retain the automatic local VPC route for internal communication.

### NAT Gateway

Created:
- One Elastic IP.
- One NAT Gateway in Public Subnet A.

The NAT Gateway allows EC2 instances in private application subnets to initiate outbound internet connections without requiring public IP addresses.

## 5. Security Configuration

Created three Security Groups to control traffic between architecture layers.

### ALB Security Group

- Inbound: Allows HTTP traffic on port `80` from `0.0.0.0/0`.
- Outbound: Allows all outbound traffic.

### Application Security Group

- Inbound: Allows traffic on port `8080` only from the ALB Security Group.
- Outbound: Allows all outbound traffic.

### Database Security Group

- Inbound: Allows MySQL traffic on port `3306` only from the Application Security Group.
- Outbound: Allows all outbound traffic.

This configuration restricts direct public access to application servers and the database.

## 6. Application Load Balancer Configuration

Created an internet-facing Application Load Balancer.

Configuration:
- Type: Application Load Balancer.
- Scheme: Internet-facing.
- Listener Port: `80`.
- Subnets: Public Subnet A and Public Subnet B.
- Security Group: ALB Security Group.

The ALB receives incoming HTTP requests and forwards them to the registered application instances through its Target Group.

## 7. Target Group Configuration

Created a Target Group for the application EC2 instances.

Configuration:
- Protocol: HTTP.
- Port: `8080`.
- Target Type: Instance.
- Health Check Path: `/`.
- Success Matcher: `200`.
- Health Check Interval: `30` seconds.
- Healthy Threshold: `2`.
- Unhealthy Threshold: `2`.

Registered both application EC2 instances with the Target Group using Target Group Attachments.

The ALB forwards traffic to targets that pass health checks.

**Note:** The application must be running and responding successfully on port 8080 for the targets to become healthy. The health-check path may need adjustment according to the actual application.

## 8. Application Tier – EC2 Instances

Created two Amazon EC2 instances in separate private application subnets.

| Configuration | Value |
|---|---|
| Instance 1 | App A |
| Instance 2 | App B |
| AMI | Amazon Linux 2023 |
| Instance Type | t3.micro |
| App Subnets | Private |
| Public IP | Disabled |
| Security Group | Application Security Group |
| Application Port | 8080 |

Used a Terraform AMI data source to dynamically retrieve the latest matching Amazon Linux 2023 AMI.

Both EC2 instances are registered with the ALB Target Group.

## 9. Database Tier – Amazon RDS MySQL

Created an Amazon RDS MySQL database configuration.

### DB Subnet Group

Created a DB Subnet Group containing:
- DB Subnet A.
- DB Subnet B.

This provides RDS with subnets across two Availability Zones.

### RDS Configuration

| Configuration | Value |
|---|---|
| Database Engine | MySQL |
| Instance Class | db.t3.micro |
| Allocated Storage | 20 GB |
| Storage Type | gp3 |
| Database Name | appdb |
| Master Username | dbadmin |
| Publicly Accessible | No |
| Storage Encryption | Enabled |
| Security Group | Database Security Group |

The database is placed in private subnets and allows MySQL connections only from the Application Security Group.

The database password is managed through a sensitive Terraform input variable.

## 10. Complete Request Flow

The expected request flow is:

1. A user sends an HTTP request through a browser.
2. The request reaches the internet-facing Application Load Balancer.
3. The ALB Listener receives the request on port 80.
4. The Listener forwards the request to the configured Target Group.
5. The Target Group selects a healthy EC2 application instance.
6. The EC2 instance processes the application request.
7. If database access is required, the application connects to RDS MySQL on port 3306.
8. RDS returns the requested data to the application.
9. The application sends the response back through the ALB to the user.

### Request Flow Diagram

User / Browser
      |
      v
Internet Gateway
      |
      v
Application Load Balancer (Public Subnets)
      |
      v
ALB Listener (Port 80)
      |
      v
Target Group (Port 8080)
      |
      v
EC2 Application Servers
(Private App Subnets)
      |
      v
RDS MySQL Database
(Private DB Subnets)
      |
      v
Application Response
      |
      v
ALB
      |
      v
User / Browser

## 11. Terraform Project Structure

```text
terraform-three-tier/
│
├── provider.tf
├── variables.tf
├── vpc.tf
├── subnets.tf
├── internet-gateway.tf
├── route-tables.tf
├── nat-gateway.tf
├── security-groups.tf
├── alb.tf
├── target-group.tf
├── listener.tf
├── ami.tf
├── ec2.tf
├── target-group-attachment.tf
├── db-subnet-group.tf
├── rds.tf
├── outputs.tf
│
└── README.md
```

### File Responsibilities

| File | Responsibility |
|---|---|
| provider.tf | AWS provider configuration and region |
| variables.tf | Input variable declarations |
| vpc.tf | Creates the VPC |
| subnets.tf | Creates six public and private subnets |
| internet-gateway.tf | Creates and attaches Internet Gateway |
| route-tables.tf | Creates route tables, routes and subnet associations |
| nat-gateway.tf | Creates Elastic IP and NAT Gateway |
| security-groups.tf | Configures ALB, App and DB security groups |
| alb.tf | Creates Application Load Balancer |
| target-group.tf | Creates the application Target Group |
| listener.tf | Configures the ALB HTTP listener |
| ami.tf | Retrieves the Amazon Linux 2023 AMI |
| ec2.tf | Creates two application EC2 instances |
| target-group-attachment.tf | Registers EC2 instances with Target Group |
| db-subnet-group.tf | Creates the RDS DB Subnet Group |
| rds.tf | Defines the RDS MySQL instance |
| outputs.tf | Displays important infrastructure outputs |

## 12. Terraform Commands Used

The following Terraform commands are used to format, validate, plan and manage the infrastructure.

```powershell
terraform init
```
Initializes the Terraform working directory and downloads the required provider.

```powershell
terraform fmt
```
Formats Terraform configuration files.

```powershell
terraform validate
```
Checks whether the Terraform configuration is syntactically and structurally valid.

```powershell
terraform plan
```
Previews the infrastructure changes Terraform intends to make.

```powershell
terraform apply
```
Creates or updates the infrastructure after reviewing and approving the execution plan.

```powershell
terraform destroy
```
Destroys infrastructure managed by the Terraform configuration and state.

## 13. Security and Best Practices

- Used separate public and private subnets for network isolation.
- Kept application EC2 instances without public IP addresses.
- Kept the RDS database private.
- Restricted application traffic to the ALB Security Group.
- Restricted database access to the Application Security Group.
- Enabled RDS storage encryption.
- Used a sensitive Terraform variable for the database password.
- Used Terraform outputs to expose useful infrastructure information.
- Used an AMI data source instead of hardcoding an AMI ID.

**Important:** Terraform's `sensitive = true` hides a variable's value in normal CLI output, but does not encrypt it in the Terraform state file. State files and credentials must be protected and must not be committed to GitHub.

## 14. Deployment Status

The Terraform configuration was formatted and validated successfully using:

```powershell
terraform fmt
terraform validate
```

The Terraform plan identified 27 resources to add before the planning process encountered an IAM permission error related to `ec2:DescribeImages`.

The required read permission needs to be configured for the IAM user before the plan can complete successfully.

**Current status:**
- Terraform configuration files created.
- Three-tier network architecture defined.
- ALB, Target Group and Listener configurations defined.
- EC2 and RDS configurations defined.
- Formatting completed successfully.
- Terraform validation successful.
- Deployment not yet performed.

The infrastructure is currently defined as Terraform code; successful deployment and runtime verification are still pending.

**Note:** The EC2 configuration does not currently install or start a Spring Boot application. Application deployment, database connectivity configuration and successful ALB health checks must be completed separately.

## 15. Cost Considerations

AWS resources defined in this project may incur charges when deployed.

Important cost-sensitive resources include:
- NAT Gateway and data processing.
- Application Load Balancer.
- EC2 instances.
- RDS database instance and storage.
- Public IPv4 addresses and data transfer.

Always review the Terraform plan and estimated AWS costs before applying the configuration. Use `terraform destroy` when the learning environment is no longer required, and verify that billable resources have been removed.

---

## Conclusion

This project demonstrates how to design a secure and modular three-tier architecture on AWS using Terraform.

It covers VPC networking, subnet design, Internet Gateway, NAT Gateway, route tables, security groups, load balancing, EC2 application servers and an RDS MySQL database.

The project provides practical experience with Infrastructure as Code, cloud networking, resource dependencies, traffic management and basic AWS security principles.
