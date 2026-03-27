# 🚀 DevOps Pipeline Project (Node.js + Docker + AWS + CI/CD)

This project demonstrates a **minimal DevOps pipeline** with:

* ✅ CI/CD using GitHub Actions
* 🐳 Docker containerization
* ☁️ AWS infrastructure using Terraform
* 📦 Deployment on EC2
* 📊 Monitoring with Prometheus & Grafana

---

# 📂 Project Structure

```
.
├── .github/workflows/ci-cd.yml   # CI/CD pipeline
├── Dockerfile                    # App containerization
├── docker-compose.yml            # Multi-container setup
├── terraform/                    # Infrastructure as Code
│   ├── main.tf
│   ├── variables.tf
│   └── outputs.tf
├── monitoring/
│   └── prometheus.yml
└── app/                          # Sample Node.js app
```

---

# ⚙️ Prerequisites

Install these tools:

* Node.js (v18+)
* Docker & Docker Compose
* Git
* Terraform
* AWS CLI

---

# 🔧 Setup & Installation

## 1️⃣ Clone Repository

```
git clone https://github.com/your-username/devops-project.git
cd devops-project
```

---

## 2️⃣ Run Locally (Without Docker)

```
npm install
npm run build
npm start
```

---

## 3️⃣ Run with Docker

### Build Image

```
docker build -t sample-app .
```

### Run Container

```
docker run -d -p 80:80 sample-app
```

---

## 4️⃣ Run with Docker Compose

```
docker-compose up -d
```

Services:

* App → http://localhost
* Prometheus → http://localhost:9090
* Grafana → http://localhost:3000

---

# ☁️ Terraform (AWS Setup)

## Initialize Terraform

```
cd terraform
terraform init
```

## Plan Infrastructure

```
terraform plan
```

## Apply (Create Resources)

```
terraform apply
```

👉 This will create:

* EC2 instance
* Security group
* Docker installed via user_data

---

# 🔄 CI/CD Pipeline (GitHub Actions)

Pipeline steps:

* Install dependencies
* Lint & Test
* Build app
* Build Docker image
* Push to DockerHub
* Deploy to EC2

📌 Required GitHub Secrets:

```
DOCKER_USERNAME
DOCKER_PASSWORD
EC2_HOST
EC2_SSH_KEY
```

---

# 📊 Monitoring Setup

## Start Node Exporter

```
docker run -d -p 9100:9100 prom/node-exporter
```

## Access Grafana

```
http://<EC2-IP>:3000
```

Default login:

```
admin / admin
```

---

# 📈 Metrics Monitored

* CPU & Memory usage
* Disk usage
* Container health
* Application performance

---

# 🎯 Key Features

* ✅ End-to-end DevOps pipeline
* ✅ Infrastructure as Code (Terraform)
* ✅ Dockerized deployment
* ✅ Automated CI/CD
* ✅ Monitoring with Grafana

---

# 👨‍💻 Author

**Saurabh Agrawal**
DevOps Engineer | AWS | Kubernetes | Terraform | CI/CD

---

⭐ If you like this project, give it a star!
