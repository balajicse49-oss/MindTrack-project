Brain Task app - Production Deployment(Devops Project)
This project demonstrates a complete CI/CD DevOps pipeline for deploying a React application using Docker, AWS EC2, DockerHub, and optional Kubernetes (EKS).
Application: React JS (Brain Tasks App)
Deployment: Docker + EC2 (Primary)
CI/CD: AWS CodeBuild + CodePipeline
Registry: DockerHub
Optional: Kubernetes (EKS)
Create new EC2 instance
GitHub → AWS CodeBuild → DockerHub → EC2 (Docker Runtime)
Optional: DockerHub → Kubernetes (EKS)
git clone https://github.com/Vennilavanguvi/Brain-Tasks-App.git
Run (npm install -g serve serve -s . -l 3000)
Build Image
Docker login
docker push balajimari/brain-tasks-app:latest
EC2 deployment(production) 
Install Docker(sudo apt update,sudo apt install -y docker.io,sudo systemctl start docker,sudo systemctl enable docker,sudo usermod -aG docker ubuntu
newgrp docker)
Pull Image
EKS Cluster setup, Cluster creation
Configure kubectl for EKS
Verify EKS Cluster , Deploy to EKS
Pipeline Flow (GitHub → CodeBuild → DockerHub → EC2 Deployment)
EC2 logs: docker logs brain-app
CodeBuild logs: AWS Console
CloudWatch for pipeline monitoring



