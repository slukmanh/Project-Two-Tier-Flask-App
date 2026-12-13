# 🚀 Two-Tier Flask Application — Automated CI/CD & DevSecOps Pipeline

![AWS EC2](https://img.shields.io/badge/AWS-EC2-FF9900?style=for-the-badge&logo=amazonec2&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-CI%2FCD-D24939?style=for-the-badge&logo=jenkins&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Trivy](https://img.shields.io/badge/Security-Trivy_Scan-1904DA?style=for-the-badge&logo=aquasecurity&logoColor=white)
![Python](https://img.shields.io/badge/Python-Flask-3776AB?style=for-the-badge&logo=python&logoColor=white)

An automated end-to-end CI/CD pipeline deploying a containerized **Two-Tier Flask & MySQL** web application on **AWS EC2**. Every `git push` triggers a **GitHub Webhook** to **Jenkins**, which builds the Docker image, runs a **Trivy** vulnerability scan, and deploys the multi-container stack via **Docker Compose**.

---

## 🏗️ CI/CD & System Architecture

```mermaid
graph LR
    A[👨‍💻 Developer<br/>Git Push] -->|GitHub Webhook| B[⚙️ Jenkins CI/CD<br/>Pipeline Trigger]
    B --> C[🐳 Docker Build<br/>Flask App Image]
    C --> D[🛡️ Trivy Security<br/>Image Scan]
    D --> E[🚀 Docker Compose<br/>Multi-Container Deploy]
    E --> F[(🗄️ MySQL Database<br/>Tier 2)]
    E --> G[🌐 Flask Web App<br/>Tier 1 - Port 5000]
```

---

## 🛠️ Tech Stack & Tools

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Cloud Infrastructure** | AWS EC2 & Security Groups | Hosting the Linux server and managing inbound firewall rules |
| **Version Control** | Git & GitHub Webhooks | Source code management and automated build triggers |
| **CI/CD Automation** | Jenkins | Declarative pipeline orchestration (Clone, Build, Scan, Deploy) |
| **Containerization** | Docker & Docker Compose | Isolating and networking the Flask frontend and MySQL backend |
| **DevSecOps** | Trivy | Automated container image vulnerability scanning prior to deployment |

---

## ⚙️ Pipeline Stages

1. **Code Checkout:** GitHub Webhook notifies Jenkins immediately upon a push to `main` and pulls the latest source code.
2. **Docker Image Build:** Builds a fresh Docker image for the Python Flask application.
3. **Security Scan (Trivy):** Scans the newly built Docker image for OS and library vulnerabilities (`HIGH` / `CRITICAL` CVEs) and logs the audit report.
4. **Multi-Container Deployment:** Uses `docker-compose` to spin up the Flask web container and MySQL database container on a shared bridge network.

---

## 📸 Proof of Work

### 1. AWS Infrastructure & Networking
| AWS EC2 Instance Running | EC2 Security Group Rules |
| :---: | :---: |
| ![EC2 Instance](Documents/Ec2-Instance.png) | ![EC2 Security Group](Documents/ec2-security-group.png) |

### 2. GitHub Webhook & Jenkins CI/CD Pipeline
| GitHub Webhook Delivery | Jenkins Stage View |
| :---: | :---: |
| ![GitHub Webhook](Documents/github-webhook.png) | ![Jenkins Stage View](Documents/Jenkins-Stage-View.png) |

| Jenkins Console Output (Success) | Pipeline Stage Overview |
| :---: | :---: |
| ![Jenkins Console Success](Documents/enkins-console-success.png) | ![Jenkins Stage View Alt](Documents/jenkins-stage-view.png) |

### 3. Container Runtime & Live Application
| Active Docker Containers | Live Two-Tier Flask Application |
| :---: | :---: |
| ![Docker Containers](Documents/docker-containers.png) | ![Live Flask App](Documents/Live-Flask-App.png) |

### 4. DevSecOps Vulnerability Audit
* 📄 **[View Full Trivy Image Scan Report (`trivy-image-report.txt`)](Documents/trivy-image-report.txt)**

---

## 🚀 How to Run Locally

```bash
# 1. Clone the repository
git clone [https://github.com/slukmanh/Project-Two-Tier-Flask-App.git](https://github.com/slukmanh/Project-Two-Tier-Flask-App.git)
cd Project-Two-Tier-Flask-App

# 2. Start the Flask and MySQL containers
docker-compose up -d --build

# 3. Verify running containers
docker ps
```

Access the application in your browser at `http://<YOUR-EC2-PUBLIC-IP>:5000`.