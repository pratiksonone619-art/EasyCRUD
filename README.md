# EasyCRUD Student ERP

CI/CD deployment with **Jenkins**, **Kubernetes** and **Amazon EKS**.

## Contents
- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Infrastructure](#infrastructure)
- [Database](#database-mariadb-on-rds)
- [Jenkins Credentials](#jenkins-credentials)
- [Backend Pipeline](#backend-pipeline-job1)
- [Frontend Pipeline](#frontend-pipeline-job2)
- [Result](#result)
- [Summary](#summary)

## Overview

This guide sets up a CI/CD pipeline for the Student Registration application on AWS. Jenkins builds Docker images for the backend and frontend, pushes them to Docker Hub, and deploys both to Amazon EKS. MariaDB on Amazon RDS stores the data.

Two independent pipelines (`job1` for the backend, `job2` for the frontend) each roll the latest image out to the cluster.

## Prerequisites

- AWS account with an EC2 instance for Jenkins (region: `us-east-1`)
- Docker Hub account
- Amazon EKS cluster with at least one worker node group
- Amazon RDS MariaDB instance reachable from the cluster
- Jenkins with the AWS Credentials plugin

## Installation

Run these on the Jenkins EC2 host.

### Java
```bash
sudo apt update
sudo apt install openjdk-21-jdk
java -version
```

### Jenkins
```bash
sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc \
  https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key
echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc]" \
  https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null
sudo apt-get update
sudo apt-get install jenkins
```

### Change the Jenkins port
Port 8080 was already in use, so Jenkins was moved to 8081. Edit the service file, replace `8080` with `8081`, then restart.
```bash
sudo nano /lib/systemd/system/jenkins.service
sudo systemctl daemon-reload
sudo systemctl restart jenkins
```

### Docker
```bash
sudo apt install docker.io -y
sudo usermod -aG docker jenkins
```

### Sudo privileges for Jenkins
Run `sudo visudo` and add this line at the end:
```
jenkins ALL=(ALL) NOPASSWD: ALL
```

### kubectl
```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl.sha256"
echo "$(cat kubectl.sha256) kubectl" | sha256sum --check
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
kubectl version --client
```

### AWS CLI
```bash
sudo snap install aws-cli --classic
aws configure
```
Enter the access key, secret key, region and output format of the deployment account.

### Connect kubectl to EKS
```bash
aws eks update-kubeconfig --region us-east-1 --name cluster
```
Running this once by hand catches IAM or network problems early.

## Infrastructure

### EC2 instances
Three instances run in the account: two EKS worker nodes and one Jenkins controller.

![EC2 instances](images/ec2-instances.jpg)

### EKS cluster
The cluster is named `cluster` and runs Kubernetes 1.36.

![EKS cluster](images/eks-cluster.jpg)

Confirm both worker nodes report **Ready** before deploying.

![Worker nodes](images/eks-nodes.jpg)

## Database (MariaDB on RDS)

![RDS MariaDB instance](images/rds-mariadb.jpg)

```sql
CREATE DATABASE student_db;
GRANT ALL PRIVILEGES ON student_db.* TO 'username'@'%' IDENTIFIED BY 'your_password';
FLUSH PRIVILEGES;
```

Add the connection details to the backend's `application.properties`:
```properties
spring.datasource.url=jdbc:mariadb://<rds-endpoint>:3306/student_db?sslMode=trust
spring.datasource.username=<username>
spring.datasource.password=<password>
spring.jpa.hibernate.ddl-auto=update
```

## Jenkins Credentials

After the initial admin setup on port 8081, install the AWS Credentials plugin and add:

| ID | Type | Used for |
|---|---|---|
| `dockerhub-cred` | Username and password | Docker Hub login |
| `aws-cred` | AWS credentials | Deploy to EKS |

## Backend Pipeline (job1)

```groovy
pipeline {
    agent any
    stages {
        stage('Clone Repo') {
            steps {
                git url: "https://github.com/pratiksonone619-art/EasyCRUD-Updated.git", branch: "main"
            }
        }
        stage('Build Backend Image') {
            steps {
                sh "docker build --no-cache -t adrian619/easycrud2-jenkins:backend ./backend"
            }
        }
        stage('Docker Hub Login & Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-cred', passwordVariable: 'PASSWORD', usernameVariable: 'USERNAME')]) {
                    sh 'echo $PASSWORD | docker login -u $USERNAME --password-stdin'
                    sh 'docker push adrian619/easycrud2-jenkins:backend'
                }
            }
        }
        stage('Deploy to EKS') {
            steps {
                withCredentials([aws(accessKeyVariable: 'AWS_ACCESS_KEY_ID', credentialsId: 'aws-cred', secretKeyVariable: 'AWS_SECRET_ACCESS_KEY')]) {
                    sh '''
                        aws eks update-kubeconfig --region us-east-1 --name cluster
                        echo "=== Nodes ==="
                        kubectl get nodes
                        kubectl delete pod backend --ignore-not-found=true
                        kubectl apply -f backend/backend-pod.yaml
                        kubectl apply -f backend/backend-svc.yaml
                        echo "=== Pods ==="
                        kubectl get pods
                        echo "=== Services ==="
                        kubectl get svc
                    '''
                }
            }
        }
    }
}
```
The run takes about 50 seconds.

![job1 stage view](images/jenkins-job1.jpg)

## Frontend Pipeline (job2)

This pipeline also starts a local container as a smoke test before deploying.

```groovy
pipeline {
    agent any
    stages {
        stage('Clone Repo') {
            steps {
                git url: "https://github.com/pratiksonone619-art/EasyCRUD-Updated.git", branch: "main"
            }
        }
        stage('Build Frontend Image') {
            steps {
                sh "docker build --no-cache -t adrian619/easycrud2-jenkins:frontend ./frontend"
            }
        }
        stage('Docker Hub Login & Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-cred', passwordVariable: 'PASSWORD', usernameVariable: 'USERNAME')]) {
                    sh 'echo $PASSWORD | docker login -u $USERNAME --password-stdin'
                    sh 'docker push adrian619/easycrud2-jenkins:frontend'
                }
            }
        }
        stage('Run Frontend Container') {
            steps {
                sh '''
                    docker rm -f easycrud2-frontend || true
                    docker run -d --name easycrud2-frontend -p 80:80 adrian619/easycrud2-jenkins:frontend
                '''
            }
        }
        stage('Deploy to EKS') {
            steps {
                withCredentials([aws(accessKeyVariable: 'AWS_ACCESS_KEY_ID', credentialsId: 'aws-cred', secretKeyVariable: 'AWS_SECRET_ACCESS_KEY')]) {
                    sh '''
                        aws eks update-kubeconfig --region us-east-1 --name cluster
                        echo "=== Nodes ==="
                        kubectl get nodes
                        kubectl apply -f frontend/frontend-deploy.yml
                        kubectl apply -f frontend/frontend-svc.yml
                        echo "=== Pods ==="
                        kubectl get pods
                        echo "=== Services ==="
                        kubectl get svc
                    '''
                }
            }
        }
    }
}
```
The run takes about 20 seconds.

![job2 stage view](images/jenkins-job2.jpg)

### Jenkins dashboard
![Jenkins dashboard](images/jenkins-dashboard.jpg)

## Result

Each Kubernetes Service gets its own classic Load Balancer. Open the frontend load balancer's DNS name in a browser; the frontend calls the backend load balancer for API requests.

![Load balancers](images/load-balancers.jpg)

Submitting the registration form saves the record to MariaDB and shows it in the table.

![Running application](images/app-running.jpg)

## Summary

- EC2 hosts the Jenkins controller and the EKS worker nodes
- EKS runs the backend and frontend as separate Services, each with its own load balancer
- RDS (MariaDB) holds the application data
- Two Jenkins pipelines handle build, push and deploy
