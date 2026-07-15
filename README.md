# Immverse AI - DevOps CI/CD Assignment

![GitHub](https://img.shields.io/badge/GitHub-Repository-blue)
![Jenkins](https://img.shields.io/badge/Jenkins-CI%2FCD-red)
![Docker](https://img.shields.io/badge/Docker-Container-blue)
![AWS](https://img.shields.io/badge/AWS-EC2-orange)
![Kubernetes](https://img.shields.io/badge/Kubernetes-Minikube-326CE5)
![Prometheus](https://img.shields.io/badge/Prometheus-Monitoring-E6522C)
![Grafana](https://img.shields.io/badge/Grafana-Dashboard-F46800)

---

# Project Overview

This project demonstrates a complete **CI/CD pipeline** for a containerized **Node.js** application.

Whenever code is pushed to GitHub, Jenkins automatically:

- Checks out the latest code
- Builds the Docker image
- Runs automated Jest tests
- Pushes the image to Docker Hub
- Deploys the latest container on AWS EC2
- Performs a health check after deployment

The project also includes:

- Docker containerization
- Kubernetes deployment (Minikube)
- Monitoring using Prometheus and Grafana

---

# Architecture

```
                    Developer
                        │
                   Git Push
                        │
                        ▼
                GitHub Repository
                        │
                GitHub Webhook
                        │
                        ▼
               Jenkins Pipeline
                        │
     ┌──────────────────┼──────────────────┐
     │                  │                  │
 Checkout          Docker Build        Jest Test
     │                  │                  │
     └──────────────────┼──────────────────┘
                        │
                        ▼
              Push to Docker Hub
                        │
                        ▼
              Deploy to AWS EC2
                        │
                        ▼
            Running Docker Container
                        │
                        ▼
      cAdvisor → Prometheus → Grafana
```

---

# Technologies Used

- Git
- GitHub
- Jenkins
- Docker
- Docker Hub
- Node.js
- Express.js
- AWS EC2
- Kubernetes (Minikube)
- Prometheus
- Grafana
- Jest

---

# Project Structure

```
immverse-ai-assignment/
│
├── app.js
├── package.json
├── package-lock.json
├── Dockerfile
├── Jenkinsfile
├── README.md
├── .dockerignore
├── .gitignore
├── .env.example
│
├── kubernetes/
│   ├── deployment.yaml
│   └── service.yaml
│
├── tests/
│   └── app.test.js
│
└── screenshots/
```

---

# CI/CD Pipeline Stages

The Jenkins pipeline performs the following stages automatically:

### 1. Checkout

Fetches the latest source code from GitHub.

### 2. Build

Builds the Docker image.

### 3. Test

Runs automated Jest tests inside the Docker container.

### 4. Push Image

Pushes the Docker image to Docker Hub.

### 5. Deploy

Deploys the latest Docker image to the AWS EC2 instance.

### 6. Health Check

Verifies the application is accessible after deployment.

---

# Docker Image

Docker Hub Repository

```
chandan240603/sample-app
```

---

# Deployment

## AWS EC2

The application is automatically deployed to an AWS EC2 instance through the Jenkins pipeline.

Deployment command:

```bash
docker run -d -p 80:3000 chandan240603/sample-app
```

---

## Kubernetes (Minikube)

The same application is deployed locally on a Kubernetes cluster using Minikube.

Resources created:

- Deployment
- Service
- Running Pods

---

# Monitoring

Monitoring is implemented using:

- cAdvisor
- Prometheus
- Grafana

Metrics monitored:

- CPU Usage
- Memory Usage
- Container Health
- Container Uptime

---

# Project Screenshots

## 1. GitHub Repository

![GitHub Repository](screenshots/01_GitHub_Repository.png)

---

## 2. Jenkins Pipeline Success

![Jenkins](screenshots/02_Jenkins_Pipeline_Success.png)

---

## 3. Jenkins Console Output

![Console](screenshots/03_Jenkins_Console_Output.png)

---

## 4. Docker Hub Repository

![Docker Hub](screenshots/04_DockerHub_Image.png)

---

## 5. Application Running on AWS EC2

![Application](screenshots/05_Application_Running_EC2.png)

---

## 6. Prometheus Targets

![Prometheus](screenshots/06_Prometheus_Targets.png)

---

## 7. Grafana Dashboard

![Grafana](screenshots/07_Grafana_Dashboard.png)

---

## 8. Kubernetes Resources

![Kubernetes](screenshots/08_Kubernetes_Resources.png)

---

## 9. Application Running on Kubernetes

![Kubernetes Application](screenshots/09_Kubernetes_Application.png)

---

## 10. GitHub Webhook

![Webhook](screenshots/10_GitHub_Webhook.png)

---

# Automated Testing

The application includes automated API testing using **Jest** and **Supertest**.

Example test:

- Verify HTTP Status Code (200)
- Verify successful response message

---

# Future Enhancements

- Amazon EKS deployment
- Helm Charts
- Terraform Infrastructure as Code
- SonarQube Code Quality
- Trivy Image Scanning
- Blue-Green Deployment
- Automated Rollback

---

# Deliverables

- GitHub Repository
- Dockerfile
- Jenkinsfile
- Docker Hub Image
- AWS EC2 Deployment
- Kubernetes Deployment Files
- Prometheus Monitoring
- Grafana Dashboard
- Working Application
- Project Documentation

---

# Author

**Chandan Gadewar**

GitHub: https://github.com/Chandangadewar

Repository:

https://github.com/Chandangadewar/immverse-ai-assignment