# Terraform Implementation of AWS 3-Tier Architecture
## Day-wise Learning Notes – Part 1

### 1. Project Overview

The objective of this task is to understand and implement a basic AWS 3-Tier Architecture using Terraform (Infrastructure as Code).

The architecture separates the application into three logical layers:

1. **Presentation Layer:** Handles incoming user requests.
2. **Application Layer:** Processes application logic.
3. **Database Layer:** Stores application data.

Terraform is used to define AWS infrastructure through configuration files instead of creating every resource manually from the AWS Console.

**Important:** This stage focuses on writing and validating Terraform configuration. AWS resources have not been deployed using `terraform apply`.

---

### 2. VPC (Virtual Private Cloud)

A VPC is a logically isolated virtual network in AWS where we can launch resources such as EC2 instances, subnets, and databases.

It provides control over:
- IP address ranges
- Subnets
- Route tables
- Network connectivity
- Network security

**VPC CIDR Block:**

`10.0.0.0/16`

This CIDR block defines the available private IP address range for our VPC.

**Terraform Resource:**

```hcl
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"

  enable_dns_support   = true
  enable_dns_hostnames = true

  tags = {
    Name        = "three-tier-vpc"
    Environment = "Learning"
    ManagedBy   = "Terraform"
  }
}
```

**Important Concepts:**
- `aws_vpc` is the Terraform resource type.
- `main` is the local resource name.
- `cidr_block` defines the IP address range.
- DNS support enables DNS resolution inside the VPC.
- DNS hostnames enables DNS hostnames for supported instances.

---

### 3. Subnets

A subnet is a smaller IP address range created inside a VPC.

We cannot create a subnet independently without associating it with a VPC.

Our architecture uses six subnets across two Availability Zones in the Mumbai region.

| Subnet | CIDR Block | Availability Zone | Type |
|---|---|---|---|
| Public Subnet A | 10.0.1.0/24 | ap-south-1a | Public |
| Public Subnet B | 10.0.2.0/24 | ap-south-1b | Public |
| App Subnet A | 10.0.11.0/24 | ap-south-1a | Private |
| App Subnet B | 10.0.12.0/24 | ap-south-1b | Private |
| DB Subnet A | 10.0.21.0/24 | ap-south-1a | Private |
| DB Subnet B | 10.0.22.0/24 | ap-south-1b | Private |

**Why do we create two subnets for each tier?**

Using multiple Availability Zones helps improve availability and supports resilient architecture.

**Public Subnets:**
- Intended for internet-facing resources such as an Application Load Balancer.
- Configured with automatic public IP assignment.

**Application Private Subnets:**
- Intended for backend EC2 instances.
- Do not automatically assign public IP addresses.
- Backend instances are not directly exposed to the internet.

**Database Private Subnets:**
- Intended for RDS database instances.
- Do not automatically assign public IP addresses.
- Keep database resources isolated from direct public internet access.

**Terraform Example:**

```hcl
resource "aws_subnet" "public_a" {
  vpc_id                  = aws_vpc.main.id
  cidr_block              = "10.0.1.0/24"
  availability_zone       = "ap-south-1a"
  map_public_ip_on_launch = true

  tags = {
    Name = "public-subnet-a"
    Tier = "Public"
  }
}
```

**Important:** `map_public_ip_on_launch = true` only controls automatic public IP assignment. A subnet is considered public when its associated route table provides a route to an Internet Gateway. Actual internet connectivity also depends on the resource's IP configuration and security rules.

---

### 4. Internet Gateway (IGW)

An Internet Gateway is an AWS networking component attached to a VPC that enables communication between the VPC and the internet.

It is required for public subnet resources to communicate with the internet using appropriate public IP addressing and routing.

**Terraform Resource:**

```hcl
resource "aws_internet_gateway" "igw" {
  vpc_id = aws_vpc.main.id

  tags = {
    Name = "three-tier-igw"
  }
}
```

**Key Points:**
- An Internet Gateway is attached to a VPC.
- It enables internet connectivity when routing and IP requirements are satisfied.
- It is used by public subnet resources.
- Creating an Internet Gateway alone does not make a subnet public; route table configuration is also required.

---

### 5. Route Tables

A route table contains rules that determine where network traffic should be directed.

Each subnet is associated with a route table. A subnet without an explicit association uses the VPC's main route table.

**Why do we need Route Tables?**

They determine how traffic travels between:
- Resources inside the VPC
- The internet
- Other network destinations

#### Public Route Table

The public route table contains a default route to the Internet Gateway.

```hcl
resource "aws_route_table" "public_rt" {
  vpc_id = aws_vpc.main.id

  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.igw.id
  }

  tags = {
    Name = "public-route-table"
  }
}
```

The route `0.0.0.0/0` represents all IPv4 destinations not covered by a more specific route.

#### Route Table Association

Creating a route table does not automatically associate it with a subnet.

We use `aws_route_table_association` to explicitly connect a route table with a subnet.

```hcl
resource "aws_route_table_association" "public_a_association" {
  subnet_id      = aws_subnet.public_a.id
  route_table_id = aws_route_table.public_rt.id
}
```

The same public route table can be associated with both public subnets.

#### Private Route Tables

We create separate private route tables for the Application and Database tiers.

- App Route Table: Associated with App Subnet A and B.
- DB Route Table: Associated with DB Subnet A and B.

By default, these private route tables do not have a direct internet route to an Internet Gateway or NAT Gateway.

The VPC's local route still allows communication between resources inside the VPC, subject to security rules.

---

### 6. NAT Gateway (Network Address Translation Gateway)

A NAT Gateway allows resources in private subnets to initiate outbound connections to the internet without being directly accessible from the internet.

**Example:**

Suppose a backend EC2 instance is running in a private subnet and needs to download Linux updates or application packages.

The instance does not have a public IP address and should not be directly exposed to the internet.

A NAT Gateway allows this outbound internet communication.

#### NAT Gateway Working Flow

1. A private EC2 instance sends an outbound request.
2. The request reaches the private subnet's route table.
3. The route table forwards the request to the NAT Gateway.
4. The NAT Gateway translates the private source IP to its public Elastic IP.
5. The request travels through the Internet Gateway to the internet.
6. The response returns through the NAT Gateway to the original private instance.

#### NAT Gateway Placement

- NAT Gateway is created in a public subnet.
- It is assigned an Elastic IP.
- Its public subnet must have a route to the Internet Gateway.
- The private subnet's route table points outbound internet traffic to the NAT Gateway.

**Example Route:**

`0.0.0.0/0 → NAT Gateway`

#### Internet Gateway vs NAT Gateway

| Internet Gateway | NAT Gateway |
|---|---|
| Provides internet connectivity to a VPC | Enables private subnet resources to initiate outbound internet connections |
| Attached to the VPC | Created in a public subnet |
| Used in public subnet routing | Used as a target in private subnet routing |
| Supports internet communication for appropriately configured public resources | Does not allow unsolicited inbound internet connections to private instances |

**Cost Consideration:**

NAT Gateway is a paid AWS service. It has hourly and data processing charges. For this learning project, we are understanding its functionality without deploying it.

---

### 7. Architecture Flow

The intended architecture is:

```text
                    INTERNET
                       |
                Internet Gateway
                       |
                 Public Subnets
                 /             \
          Public A           Public B
                 \             /
              Application Load Balancer
                       |
              Private App Subnets
                 /             \
             App A             App B
                 \             /
              Private DB Subnets
                 /             \
              DB A              DB B
                       |
                    RDS
```

For private application instances that need outbound internet access, a NAT Gateway can be added in a public subnet and configured in the App Route Table.

---

### 8. Terraform Concepts Learned

| Concept | Explanation |
|---|---|
| Resource | Defines an infrastructure object to be managed by Terraform |
| Resource Type | Specifies the kind of resource, e.g. `aws_subnet` |
| Local Name | Name used to reference a resource in Terraform configuration |
| Resource Reference | Accesses attributes of another resource, e.g. `aws_vpc.main.id` |
| CIDR Block | Defines an IP address range |
| Tags | Metadata used to identify and organize AWS resources |
| Route Table | Controls network traffic destinations |
| Route Table Association | Connects a subnet to a route table |
| Availability Zone | A separate location within an AWS Region |

---

### 9. Terraform Commands Practiced

Run these commands in the VS Code terminal from the Terraform project directory.

```powershell
terraform fmt
terraform validate
```

- `terraform fmt`: Formats Terraform configuration files.
- `terraform validate`: Checks the syntax and internal consistency of Terraform configuration.

**Note:** `terraform validate` does not deploy AWS resources.

---
