# Flask App — AWS ECS Deployment

A lightweight **Flask web application** designed to demonstrate containerization with Docker and deployment on **Amazon Elastic Container Service (AWS ECS)**. This project showcases both single-stage and multi-stage Docker builds, making it suitable for learning modern containerization and cloud deployment practices.

![Python](https://img.shields.io/badge/Python-3.14-blue)
![Flask](https://img.shields.io/badge/Flask-3.1.1-green)
![Docker](https://img.shields.io/badge/Docker-Ready-2496ED)
![AWS ECS](https://img.shields.io/badge/AWS-ECS-FF9900)

---

## Features

* Modern responsive landing page
* Health check endpoint for load balancers
* Dockerized application
* Single-stage and multi-stage Docker builds
* Ready for deployment on AWS ECS
* Production-friendly containerization using Distroless images

---

## Tech Stack

| Component          | Technology  |
| ------------------ | ----------- |
| Backend            | Flask 3.1.1 |
| Language           | Python 3.14 |
| Containerization   | Docker      |
| Cloud Platform     | AWS ECS     |
| Image Optimization | Distroless  |

---

## Project Structure

```text
flask-app-ecs/
├── app.py
├── run.py
├── requirements.txt
├── templates/
│   └── index.html
├── Dockerfile
├── Dockerfile-multi
└── README.md
```

---

## Getting Started

### Clone the Repository

```bash
git clone https://github.com/Neeraj-Parihar/Flask-App-CICD.git

cd <repository-name>
```

---

### Run Locally

Install dependencies:

```bash
pip install -r requirements.txt
```

Start the application:

```bash
python run.py
```

The application will be available at:

```
http://localhost:80
```

---

## Run with Docker

### Build the Docker Image

```bash
docker build -t flask-app .
```

### Run the Container

```bash
docker run -d -p 80:80 flask-app
```

Visit:

```
http://localhost:80
```

---

## Multi-Stage Docker Build

Build the optimized production image:

```bash
docker build -f Dockerfile-multi -t flask-app .
```

Run the container:

```bash
docker run -d -p 80:80 flask-app
```

### Advantages

* Smaller image size
* Faster deployments
* Improved security
* Reduced attack surface
* Better layer caching

---

## Application Endpoints

| Endpoint  | Method | Description           |
| --------- | ------ | --------------------- |
| `/`       | GET    | Home page             |
| `/health` | GET    | Health check endpoint |

---

## Deploying to AWS ECS

### 1. Authenticate with Amazon ECR

```bash
aws ecr get-login-password --region <region> | docker login --username AWS --password-stdin <account-id>.dkr.ecr.<region>.amazonaws.com
```

### 2. Tag the Docker Image

```bash
docker tag flask-app:latest <account-id>.dkr.ecr.<region>.amazonaws.com/flask-app:latest
```

### 3. Push the Image

```bash
docker push <account-id>.dkr.ecr.<region>.amazonaws.com/flask-app:latest
```

### 4. Create an ECS Task Definition

Configure:

* Container image
* CPU and memory allocation
* Port mapping
* Environment variables

### 5. Create an ECS Service

Deploy the task definition to an ECS cluster and configure the desired number of running tasks.

### 6. Configure an Application Load Balancer

* Create a Target Group
* Forward traffic to port **80**
* Configure the health check path as:

```
/health
```

---

## Learning Objectives

This project demonstrates:

* Building Flask applications
* Writing production-ready Dockerfiles
* Multi-stage Docker builds
* Distroless container images
* Docker image optimization
* Container deployment to AWS ECS
* Basic cloud-native deployment workflow

---

## Author

**Neeraj Parihar**

GitHub: https://github.com/Neeraj-Parihar
