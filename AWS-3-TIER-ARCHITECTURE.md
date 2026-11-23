# Task 1: AWS 3-Tier Architecture Creation

## Overview
Designed and configured a 3-tier architecture on AWS using the AWS Management Console. The architecture separates network infrastructure, application servers, and database services to improve security, scalability, and infrastructure management.

## AWS Services Used
- Amazon VPC
- Subnets (Public and Private)
- Internet Gateway
- Route Tables
- Amazon EC2
- AWS IAM
- Amazon RDS
- Application Load Balancer (ALB)
- Security Groups

## Implementation Steps

### 1. VPC Creation
- Created a VPC named `three-tier-vpc` with CIDR block `10.0.0.0/16`.
- Created public and private subnets across Availability Zones.
- Configured an Internet Gateway and attached it to the VPC.
- Created and configured a public route table with an internet route.
- Associated the public subnets with the public route table.

### 2. IAM Role Configuration
- Created an IAM role named `three-tier-ec2-ssm-role`.
- Attached the `AmazonSSMManagedInstanceCore` policy.
- Configured the role to allow EC2 instances to access AWS Systems Manager.

### 3. EC2 Instance Creation
- Launched an EC2 instance in the VPC.
- Configured the instance in a public subnet.
- Attached the IAM role to the EC2 instance.
- Configured Security Groups to control network traffic.

### 4. Amazon RDS Configuration
- Configured a DB Subnet Group using private subnets.
- Created an Amazon RDS database instance.
- Configured database connectivity through Security Groups.
- Restricted database access to the application server security group.

### 5. Application Load Balancer Configuration
- Created an Application Load Balancer in public subnets.
- Configured the Load Balancer Security Group to allow HTTP traffic on port 80.
- Created a Target Group and registered the EC2 instance.
- Configured an HTTP listener to forward requests to the Target Group.
- Configured health checks to monitor target availability.

## Architecture Flow

User → Application Load Balancer → EC2 Application Server → Amazon RDS

## Key Learnings
- AWS VPC networking and subnet configuration.
- Public and private network segmentation.
- Route tables and Internet Gateway configuration.
- IAM roles and EC2 permissions.
- EC2 instance deployment.
- Managed relational database configuration using Amazon RDS.
- Security Groups and traffic restriction.
- Application Load Balancer, Target Groups, Listeners, and Health Checks.
- Understanding the fundamentals of AWS 3-tier architecture.

## Outcome
Successfully configured the foundational components of a 3-tier AWS architecture using the AWS Management Console, understanding how networking, compute, database, and traffic routing components work together.
