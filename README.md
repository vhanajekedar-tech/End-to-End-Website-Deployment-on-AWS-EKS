# WASO Strategy – Automated Website Deployment Using DevOps

## 📸 Project Screenshots

### Project Architecture
![WASO CI/CD Architecture](<screenshots/WASO Website CI_CD Architecture Flow.png>)

### Project Screenshot 1
![Screenshot 1](<screenshots/Screenshot 2026-12-16 100627.png>)

### Project Screenshot 2
![Screenshot 2](<screenshots/Screenshot 2026-12-16 100709.png>)

### Project Screenshot 3
![Screenshot 3](<screenshots/Screenshot 2026-12-16 100738.png>)

### Project Screenshot 4
![Screenshot 4](<screenshots/Screenshot 2026-12-16 100853.png>)

### Project Screenshot 5
![Screenshot 5](<screenshots/Screenshot 2026-12-16 101144.png>)

### Project Screenshot 6
![Screenshot 6](<screenshots/Screenshot 2026-12-16 102823.png>)

### Project Screenshot 7
![Screenshot 7](<screenshots/Screenshot 2026-12-16 104211.png>)

---

## Project Overview

WASO Strategy is a website deployment project that demonstrates the implementation of DevOps practices using AWS cloud services and automation tools.

The project automates the application delivery workflow using Jenkins, Docker, Docker Hub, Kubernetes, and Amazon EKS.

The website source code is maintained in GitHub, Jenkins manages the CI/CD pipeline, Docker containerizes the application, and Kubernetes manages application deployment.

## Tech Stack

- **Operating System:** Ubuntu Linux
- **Web Server:** Apache2
- **Containerization:** Docker
- **Container Registry:** Docker Hub
- **CI/CD:** Jenkins
- **Orchestration:** Kubernetes
- **Cloud Platform:** AWS
- **Kubernetes Service:** Amazon EKS
- **Version Control:** Git and GitHub
- **Infrastructure:** AWS EC2

## Key Features

- Website source code management using GitHub
- Automated CI/CD pipeline using Jenkins
- Docker-based application containerization
- Docker image creation and publishing
- Docker Hub integration
- Kubernetes application deployment
- Two application replicas configured
- Amazon EKS integration
- Kubernetes LoadBalancer service configuration
- Automated application delivery workflow

## Project Architecture

The project follows this DevOps workflow:

1. **Development:** Website source code is maintained on an Ubuntu EC2 development server.
2. **GitHub:** Source code is pushed to the GitHub repository.
3. **Jenkins:** Jenkins retrieves the latest source code.
4. **Docker Build:** Jenkins builds the Docker image using the Dockerfile.
5. **Docker Hub:** The generated image is pushed to Docker Hub.
6. **Amazon EKS:** Kubernetes manages the application deployment.
7. **LoadBalancer:** The application is exposed through a Kubernetes LoadBalancer service.
8. **End User:** Users access the deployed website.

## CI/CD Pipeline

Jenkins automates the application delivery process through these stages:

1. **Checkout:** Retrieves source code from GitHub.
2. **Build:** Builds the Docker image.
3. **Docker Login:** Authenticates with Docker Hub using Jenkins credentials.
4. **Push Image:** Pushes the Docker image to Docker Hub.
5. **Deploy:** Applies Kubernetes deployment configuration.
6. **Verification:** Checks the deployment status.

## Docker Configuration

The application is containerized using Docker.

The Dockerfile uses Ubuntu as the base image and installs Apache2 to serve the website.

Website files are copied to:

`/var/www/html`

Apache runs in the foreground to keep the container active.

## Kubernetes Deployment

The application deployment is configured using Kubernetes on Amazon EKS.

The configuration includes:

- Two application replicas
- Docker Hub container image
- Kubernetes Deployment
- LoadBalancer service
- Application deployment management through Kubernetes

## AWS Infrastructure

AWS services used in this project:

- **Amazon EC2:** Hosts the development and Jenkins servers.
- **Amazon EKS:** Provides the managed Kubernetes environment.
- **AWS IAM:** Manages access and permissions.
- **LoadBalancer:** Exposes the application to users.

## GitHub Repository

[View WASO Strategy Project Source Code](https://github.com/vhanajekedar-tech/End-to-End-Website-Deployment-on-AWS-EKS)

## Learning Outcomes

Through this project, I gained practical experience in:

- Working with Ubuntu Linux and AWS EC2
- Managing source code using Git and GitHub
- Creating Docker images using Dockerfiles
- Automating CI/CD pipelines with Jenkins
- Managing Docker images using Docker Hub
- Understanding Kubernetes deployments and services
- Working with Amazon EKS
- Implementing an automated DevOps workflow
- Understanding cloud infrastructure and application deployment

## 👨‍💻 Author

**Kedar Vhanaje**

Cloud Computing & DevOps Enthusiast

- **GitHub:** [vhanajekar-tech](https://github.com/vhanajekar-tech)
- **LinkedIn:** [Kedar Vhanaje](https://linkedin.com/in/kedar-vhanaje-13408a274)

---

⭐ If you find this project interesting, feel free to explore the repository!

**Project:** WASO Strategy – Automated Website Deployment Using DevOps

**Focus:** AWS, Docker, Jenkins, Kubernetes, CI/CD and Cloud Computing
