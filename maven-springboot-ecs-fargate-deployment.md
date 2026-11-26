# Maven, Spring Boot Application Deployment on AWS ECS Fargate

## 1. Introduction

In this task, I deployed a Spring Boot application on Amazon Elastic Container Service (Amazon ECS) using AWS Fargate.

The objective was to understand how a Java Spring Boot application can be packaged using Maven, containerized using Docker, stored in Amazon Elastic Container Registry (ECR), and deployed on ECS Fargate.

AWS Fargate is a serverless compute engine that allows us to run containers without managing EC2 instances.

## 2. Technologies and AWS Services Used

- **Java 17:** Programming language used to develop the Spring Boot application.
- **Spring Boot:** Framework used to develop the Java web application.
- **Maven:** Build automation and dependency management tool.
- **Docker:** Used to containerize the Spring Boot application.
- **Amazon ECR:** Container image registry used to store the Docker image.
- **Amazon ECS:** Container orchestration service used to manage the application deployment.
- **AWS Fargate:** Serverless compute engine used to run the Docker container.
- **AWS IAM:** Used to manage permissions for accessing Amazon ECR.
- **AWS CLI:** Used to interact with AWS services through PowerShell.

## 3. What is Maven?

Maven is a build automation and dependency management tool used in Java projects.

It helps developers:
- Download and manage project dependencies.
- Compile Java source code.
- Run tests.
- Package applications into JAR or WAR files.

In this task, Maven was used to package the Spring Boot application into an executable JAR file.

Command used:

```bash
.\mvnw.cmd clean package
```

The generated JAR file was stored inside the `target` directory.

## 4. What is Spring Boot?

Spring Boot is a Java framework used to develop standalone, production-ready applications with minimal configuration.

For this task, I created a simple Spring Boot web application with a REST endpoint.

The application returned a success message when accessed through the root URL.

## 5. What is Docker?

Docker is a containerization platform that packages an application along with its required runtime environment and dependencies into a Docker image.

A Docker container provides a consistent environment for running applications across different systems.

### Dockerfile

I created a Dockerfile to package the Spring Boot executable JAR.

```dockerfile
FROM eclipse-temurin:17-jre
WORKDIR /app
COPY target/fargate-demo-0.0.1-SNAPSHOT.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

**Explanation:**

- `FROM`: Specifies the Java 17 runtime base image.
- `WORKDIR`: Sets the working directory inside the container.
- `COPY`: Copies the generated JAR file into the container.
- `EXPOSE`: Documents the application port (8080).
- `ENTRYPOINT`: Executes the Spring Boot application.

### Docker Commands

Build Docker image:

```bash
docker build -t fargate-demo:latest .
```

Run the container locally:

```bash
docker run --rm -p 8080:8080 fargate-demo:latest
```

This helped verify that the application was working inside a Docker container before deploying it to AWS.

## 6. What is Amazon ECR?

Amazon Elastic Container Registry (ECR) is a fully managed container image registry provided by AWS.

It allows developers to store, manage, and retrieve Docker container images.

In this task, I created a private ECR repository named `fargate-demo`.

The Docker image was tagged and pushed to the ECR repository.

### ECR Commands

Authenticate Docker with ECR:

```bash
aws ecr get-login-password --region ap-south-1 --profile fargate-ecr-push | docker login --username AWS --password-stdin <AWS_ACCOUNT_ID>.dkr.ecr.ap-south-1.amazonaws.com
```

Tag the Docker image:

```bash
docker tag fargate-demo:latest <AWS_ACCOUNT_ID>.dkr.ecr.ap-south-1.amazonaws.com/fargate-demo:latest
```

Push the image:

```bash
docker push <AWS_ACCOUNT_ID>.dkr.ecr.ap-south-1.amazonaws.com/fargate-demo:latest
```

After pushing, the Docker image became available in Amazon ECR.

## 7. What is Amazon ECS?

Amazon Elastic Container Service (ECS) is a fully managed container orchestration service provided by AWS.

It helps deploy, manage, and scale containerized applications.

ECS uses the following important components:

### ECS Cluster

A cluster is a logical grouping of ECS services and tasks.

I created an ECS cluster named `fargate-demo-cluster`.

### Task Definition

A task definition is a blueprint that describes how an application container should run.

It specifies:
- Container image location.
- CPU and memory requirements.
- Container name.
- Port mappings.
- IAM task execution role.
- Logging configuration.

I created a task definition named `fargate-demo-task` with revision 1.

Configuration:
- Launch type: AWS Fargate
- CPU: 0.25 vCPU
- Memory: 0.5 GiB
- Container port: 8080
- Network mode: awsvpc
- Operating system: Linux
- Architecture: X86_64

### ECS Service

An ECS service maintains the desired number of running tasks in a cluster.

I created a service named `fargate-demo-service` and configured the desired task count to 1.

The service ensured that one application task remained running.

## 8. What is AWS Fargate?

AWS Fargate is a serverless compute engine for containers that works with Amazon ECS and Amazon EKS.

With Fargate:
- There is no need to create or manage EC2 instances.
- AWS manages the underlying infrastructure.
- CPU and memory resources can be specified for each task.
- Applications can run in isolated container environments.

In this task, I used AWS Fargate to run the Spring Boot Docker container without managing any EC2 instance.

## 9. Networking Configuration

To make the Spring Boot application accessible through the internet, I configured networking for the Fargate task.

The following configurations were used:

- **VPC:** Default VPC.
- **Subnets:** Selected available subnets in different Availability Zones.
- **Security Group:** Created a security group named `fargate-demo-sg`.
- **Inbound Rule:** Allowed TCP traffic on port 8080.
- **Source:** `0.0.0.0/0` for temporary testing.
- **Public IP:** Enabled.

The public IP assigned to the Fargate task was used to access the application from a web browser.

Note: Allowing traffic from `0.0.0.0/0` is suitable only for temporary testing. Production deployments should use restricted inbound access and appropriate security controls.

## 10. Deployment Workflow

The complete deployment process followed these steps:

1. Created a Spring Boot application using Spring Initializr.
2. Added a REST endpoint to return a success message.
3. Tested the application locally.
4. Generated an executable JAR using Maven.
5. Created a Dockerfile.
6. Built and tested the Docker image locally.
7. Created a private ECR repository.
8. Configured IAM permissions for ECR access.
9. Authenticated Docker with Amazon ECR.
10. Tagged and pushed the Docker image to ECR.
11. Created an ECS Fargate cluster.
12. Created an ECS task definition.
13. Created an ECS service with one desired task.
14. Configured VPC, subnets, security group, and public IP.
15. Waited for the ECS deployment to complete.
16. Accessed the application using the public IP and port 8080.

## 11. Application Testing

After deployment, I accessed the application through the browser using:

```text
http://<PUBLIC_IP>:8080/
```

Expected response:

```text
Hello! Spring Boot application is running successfully on AWS ECS Fargate preparation.
```

The expected response was received successfully, confirming that the Spring Boot application was running on AWS ECS Fargate and accessible through the public IP.

## 12. AWS Resource Cleanup

After successful testing, I cleaned up the resources to avoid unnecessary AWS charges.

The following cleanup operations were performed:

1. Updated the ECS service desired task count to 0.
2. Waited until the running Fargate task stopped.
3. Deleted the ECS service.
4. Deleted the ECS cluster.
5. Deleted the ECR repository.
6. Deleted the IAM access key created for ECR authentication.
7. Deleted the temporary IAM user.
8. Logged out of the ECR registry from Docker.

This ensured that the deployed compute resources and temporary deployment credentials were cleaned up.

## 13. Key Learnings

Through this task, I learned:

- How Maven packages a Spring Boot application into an executable JAR.
- How to create and run Docker containers.
- How to build and tag Docker images.
- How to push container images to Amazon ECR.
- How to configure IAM permissions for ECR.
- How Amazon ECS manages containerized applications.
- How ECS Task Definitions and Services work.
- How to deploy containers using AWS Fargate.
- How to configure networking and security groups for a Fargate task.
- How to test a cloud-hosted Spring Boot application.
- Why AWS resource cleanup is important for cost management.

## 14. Conclusion

Successfully deployed a Java Spring Boot application on Amazon ECS using AWS Fargate.

The task provided practical experience with Maven, Docker, Amazon ECR, Amazon ECS, Fargate, IAM, and AWS networking.

It also helped me understand the complete container deployment workflow, from local application development to cloud deployment and resource cleanup.
