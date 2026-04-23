AWS DevOps CI/CD Pipeline Project Documentation

Project Title : End-to-End CI/CD Pipeline using AWS, Jenkins, Docker, and Maven**

---

Project Overview

This project demonstrates the implementation of a complete CI/CD pipeline for a Java-based web application using AWS infrastructure. The pipeline automates code integration, build, containerization, and deployment across multiple environments.

This project was built as a hands-on DevOps implementation to simulate a real-world CI/CD workflow using industry-standard tools.

---

Architecture Overview

Workflow

1. Developer pushes code to GitLab
2. Code is synced to GitHub repository
3. Jenkins detects changes (Poll SCM)
4. Maven builds and packages the application
5. Docker image is created
6. Docker image is pushed to DockerHub
7. Application is deployed on Docker server
8. End users access application via public IP

---

Components Used

AWS Infrastructure

* EC2 Instances (Dev, Jenkins, Docker Build, Deployment)
* Custom VPC (Networking setup)
* Security Groups & NACL

DevOps Tools

* Jenkins (CI/CD automation)
* Apache Maven (Build & dependency management)
* Docker (Containerization)
* DockerHub (Image registry)
* GitLab & GitHub (Source code management)

---

CI/CD Pipeline Stages

1. Source Code Management

* Code maintained in GitLab
* Synced to GitHub repository

2. Continuous Integration (CI)

* Jenkins pulls latest code automatically
* Maven builds the project (`clean install package`)

3. Containerization

* Docker image is built using Dockerfile

4. Image Registry

* Docker image is pushed to DockerHub

5. Continuous Deployment (CD)

* Jenkins transfers artifacts to Docker server
* Existing container is stopped and removed
* New container is deployed using latest image

---

Infrastructure Setup

EC2 Instances

- Dev Server** → Git operations
- Jenkins Server** → CI/CD pipeline execution
- Docker Build Server** → Image creation
- Docker Deployment Server** → Application hosting

Networking

* Custom VPC with subnets
* Internet Gateway for public access

---

Automation Flow

* Jenkins uses Poll SCM to detect changes
* Pipeline triggers automatically on code updates
* Jobs are chained for full automation

---
Key Features

* Automated CI/CD pipeline
* Multi-server distributed architecture
* Docker-based deployment
* Continuous deployment on code changes
* Separation of build and deployment environments

---

Architecture Diagram

<img width="1296" height="362" alt="image" src="https://github.com/user-attachments/assets/e5b73129-5fd6-4950-8f8d-c8f330da6cad" />


---

Limitations

* EC2-based setup can be costly if always running
* Uses SSH-based deployment (not ideal for production)
* Freestyle Jenkins jobs instead of pipeline as code
* No container orchestration (Kubernetes not used)

---

Future Enhancements

* Implement Kubernetes (EKS) for orchestration
* Use Terraform for Infrastructure as Code
* Replace Freestyle jobs with Jenkins Pipeline (Jenkinsfile)
* Integrate GitHub Webhooks instead of Poll SCM
* Add Load Balancer and Auto Scaling
* Improve security using IAM roles and key-based authentication

---

Proof of Work

Build Successful:
<img width="1492" height="613" alt="image" src="https://github.com/user-attachments/assets/da0fb4ab-1ac5-4a03-9c57-a77005974ef1" />

Pipeline View:
<img width="1919" height="487" alt="image" src="https://github.com/user-attachments/assets/d069163d-a21d-418e-a57b-88b3e4ba38d6" />

Jenkins Console output of deploy my code:
<img width="1916" height="716" alt="image" src="https://github.com/user-attachments/assets/0b77a878-aa9a-4896-9ced-3d9708993d9f" />

Docker hub image:
<img width="911" height="738" alt="image" src="https://github.com/user-attachments/assets/8595be0e-004c-4288-85d1-f6e220d12f27" />

Website:
<img width="1898" height="965" alt="image" src="https://github.com/user-attachments/assets/1e50452d-333e-4bc0-a2e8-87846a3c8bf4" />

Running Container and image on Docker server:
<img width="1897" height="315" alt="image" src="https://github.com/user-attachments/assets/cefa54d0-920e-4523-8c3d-17de448ed15e" />

Running EC2 instances:
<img width="1544" height="378" alt="image" src="https://github.com/user-attachments/assets/a0cfe6cf-d49b-4ad7-9028-239ca39dd264" />

---

Project Structure


project-root/
│
├── README.md
├── architecture-diagram.png
├── screenshots/
│   ├── jenkins.png
│   ├── docker.png
│   └── deployment.png
├── app-code/
├── Dockerfile
└── docs/
    └── setup-guide.md


---

Conclusion

This project demonstrates a strong foundation in DevOps practices including CI/CD, containerization, and cloud deployment using AWS. It reflects the ability to design and implement automated pipelines in a distributed environment.

---

