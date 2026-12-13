# kubernetes-docker-web-application
Deploying a Docker web application using Kubernetes on Docker Desktop.
# Kubernetes Docker Web Application

## Project Overview
Deployed a containerized web application using Kubernetes on Docker Desktop.

## Technologies Used
- Docker
- Kubernetes
- Docker Desktop
- kubectl
- YAML
- Nginx
- Windows 11

## Project Implementation
1. Created a Docker image for a web application.
2. Configured Kubernetes on Docker Desktop.
3. Created a Kubernetes Deployment using a YAML configuration file.
4. Deployed the Docker image as a Kubernetes Pod.
5. Imported the local Docker image into the Kubernetes container runtime.
6. Exposed the application using a Kubernetes NodePort Service.
7. Verified application access through localhost.

## Kubernetes Configuration
- Deployment: `k8s-docker-website`
- Container image: `jenkins-docker-website:latest`
- Replicas: 1
- Container port: 80
- Service type: NodePort

## Useful Kubernetes Commands
```bash
kubectl get nodes
kubectl get pods
kubectl get deployments
kubectl get services
kubectl apply -f deployment.yaml
kubectl rollout restart deployment k8s-docker-website
kubectl port-forward service/k8s-docker-website 8082:80
```

## Project Outcome
Successfully deployed and accessed a Docker-based web application through Kubernetes.

## Skills Demonstrated
- Container orchestration
- Kubernetes Deployments and Pods
- Kubernetes Services
- YAML configuration
- Docker image management
- Application deployment and troubleshooting
