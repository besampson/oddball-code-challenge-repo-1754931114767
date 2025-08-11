# oddball-code-challenge-repo-1754931114767

# Coding Challenge

## Problem Description
As a DevOps Engineer, you will be responsible for automating the deployment of a sample microservices application using a CI/CD pipeline. Your goal is to create an efficient and reliable pipeline that utilizes GitHub Actions, Docker, and Terraform to deploy the application to an AWS environment. You will also need to write an Ansible playbook to manage the configuration of the deployed services. 

## Requirements
1. **CI/CD Pipeline**: Create a GitHub Actions workflow that:
   - Builds the Docker images for two microservices.
   - Pushes the built images to a container registry (e.g., Docker Hub).
   - Deploys the application to an AWS ECS cluster using Terraform.
   
2. **Infrastructure as Code**: Write Terraform scripts to:
   - Set up an AWS ECS cluster.
   - Create a load balancer for the microservices.
   - Provision necessary IAM roles and policies.

3. **Configuration Management**: Develop an Ansible playbook that:
   - Installs required packages on the ECS instances.
   - Configures the services to run with the correct environment variables.

4. **Bug Fixing**: Identify and fix the bugs present in the provided starter code files.

## Technical Specifications
- **Languages**: Python, YAML, HCL (HashiCorp Configuration Language)
- **Tools & Technologies**:
  - GitHub Actions
  - Docker
  - Terraform
  - Ansible
  - AWS (ECS, IAM, ELB)
- **Version Control**: Use Git for version control and submit your code via a GitHub repository.

## Evaluation Criteria
- **Functionality**: Does the pipeline successfully build, push, and deploy the application?
- **Code Quality**: Is the code well-structured, readable, and maintainable?
- **Documentation**: Are the CI/CD processes and infrastructure setup documented clearly?
- **Bug Fixing**: Have the bugs in the starter code files been identified and resolved?
- **Best Practices**: Are DevOps best practices applied in the CI/CD pipeline and infrastructure setup?

## Submission Instructions
1. Fork the provided GitHub repository containing the starter code.
2. Implement your solution in the repository.
3. Ensure that your code passes all tests and builds successfully.
4. Submit the link to your GitHub repository with a brief README explaining your approach and any assumptions made.

---

### Starter Code Files

1. **Dockerfile for Service A**
   ```Dockerfile
   # Dockerfile for Service A
   FROM python:3.8-slim

   WORKDIR /app

   COPY requirements.txt .
   RUN pip install -r requirements.txt

   COPY . .

   CMD ["python", "app.py"]
   ```

2. **Dockerfile for Service B**
   ```Dockerfile
   # Dockerfile for Service B
   FROM node:14

   WORKDIR /app

   COPY package.json .
   RUN npm install

   COPY . .

   CMD ["node", "server.js"]
   ```

3. **Terraform Configuration**
   ```hcl
   # main.tf for AWS ECS Setup
   provider "aws" {
     region = "us-west-2"
   }

   resource "aws_ecs_cluster" "main" {
     name = "my-ecs-cluster"
   }

   resource "aws_ecs_task_definition" "service_a" {
     family                   = "service_a"
     container_definitions    = jsonencode([
       {
         name      = "service_a"
         image     = "myrepo/service_a:latest"
         memory    = 512
         cpu       = 256
         essential = true
         portMappings = [
           {
             containerPort = 80
             hostPort      = 80
           }
         ]
       }
     ])
   }
   ```

4. **Ansible Playbook**
   ```yaml
   # playbook.yml
   - hosts: ecs_instances
     become: yes
     tasks:
       - name: Install Python
         apt:
           name: python3
           state: present

       - name: Install Node.js
         apt:
           name: nodejs
           state: present

       - name: Start Service A
         command: python3 /path/to/service_a/app.py
   ```

Good luck with your challenge! We look forward to seeing your solution.