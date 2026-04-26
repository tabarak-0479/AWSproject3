## 19i0479 Tabarak Sikander     22i1173 Moaz Farooq
### CS-B
## Cloud Computing Project 3

## Overview

This project demonstrates the deployment of a microservices-based application on AWS using Docker, Kubernetes, Terraform, Ansible, and CI/CD tools.

The system follows an event-driven architecture where multiple services communicate asynchronously through an event bus.


## Architecture

The application consists of the following microservices:

* **Client Service** – React frontend
* **Posts Service** – Handles creation of posts
* **Comments Service** – Handles comments and moderation workflow
* **Query Service** – Aggregates data for efficient frontend access
* **Moderation Service** – Filters inappropriate content
* **Event Bus** – Facilitates communication between services

All services are containerized using Docker and deployed on Kubernetes.

## Docker

Each microservice is containerized using Docker.

Docker images are built and pushed to Docker Hub:

* i190479/client
* i190479/posts
* i190479/comments
* i190479/query
* i190479/moderation
* i190479/event-bus

---

## Kubernetes

The application is deployed on Kubernetes using:

* Deployments
* Services (ClusterIP & NodePort)
* Ingress Controller for routing

The ingress configuration enables proper routing between services and ensures seamless communication between frontend and backend components.

All Kubernetes configuration files are located in the `k8s/` directory.


## Infrastructure Provisioning (Terraform)

Terraform is used to provision AWS infrastructure, including:

* EC2 instance
* Security Groups
* Key pair configuration


## Configuration Management (Ansible)

Ansible automates the setup of the EC2 instance:

* Installs Docker
* Installs MicroK8s
* Configures Kubernetes environment


## CI/CD Pipeline

### Continuous Integration (CI)

GitHub Actions is used to automate:

* Building Docker images for all services
* Pushing images to Docker Hub

Workflow file:

```text id="ciwf"
.github/workflows/deploy.yaml
```

Whenever code is pushed to the main branch, Docker images are automatically rebuilt and updated.


### Continuous Deployment (CD)

ArgoCD was configured to enable continuous deployment using the following setup:

```bash id="argocdsetup"
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

The intended workflow is:

* ArgoCD monitors the GitHub repository
* Detects changes in Kubernetes manifests (`k8s/` directory)
* Automatically applies updates to the cluster

However, due to resource limitations of the EC2 instance (t3.small), the full ArgoCD deployment could not be stabilized. Despite this, the setup process, configuration, and integration approach were successfully implemented and demonstrated conceptually.


## How to Run

### 1. Provision Infrastructure

```bash id="tf"
terraform init  
terraform apply
```

### 2. Configure Server

```bash id="ans"
ansible-playbook -i inventory.ini playbook.yaml
```

### 3. Deploy Application

```bash id="k8s"
kubectl apply -f k8s/
```


## Features

* Microservices architecture
* Event-driven communication
* Containerized services using Docker
* Kubernetes-based orchestration
* Automated infrastructure provisioning (Terraform)
* Automated configuration (Ansible)
* CI/CD pipeline using GitHub Actions
* Conceptual implementation of ArgoCD for continuous deployment


## Conclusion

This project demonstrates a complete DevOps workflow integrating cloud infrastructure, containerization, orchestration, and CI/CD automation.

While full ArgoCD deployment was constrained by infrastructure limitations, the overall pipeline design and implementation successfully reflect real-world DevOps practices.
