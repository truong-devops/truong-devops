<div align="center">

# Tran Van Truong

**Final-year Information Systems Student · Backend & DevOps**

[![GitHub](https://img.shields.io/badge/GitHub-truong--devops-181717?style=flat-square&logo=github)](https://github.com/truong-devops)
[![Email](https://img.shields.io/badge/Email-vantruong1305.vn%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:vantruong1305.vn@gmail.com)
[![Docker](https://img.shields.io/badge/Docker-Containerization-2496ED?style=flat-square&logo=docker&logoColor=white)](https://www.docker.com/)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-Orchestration-326CE5?style=flat-square&logo=kubernetes&logoColor=white)](https://kubernetes.io/)
[![Go](https://img.shields.io/badge/Go-Backend-00ADD8?style=flat-square&logo=go&logoColor=white)](https://go.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-NestJS%20%7C%20NextJS-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)

</div>

---

## 👋 About Me

I am a final-year Information Systems student with a strong interest in backend development, DevOps, and cloud-native systems.

My current focus is building microservices, containerized environments, CI/CD pipelines, and monitoring setups that are practical to run, easy to debug, and clear enough for others to understand.

I am looking for internship opportunities where I can work with real systems, improve my engineering mindset, and learn from experienced teams.

---

## 🧰 Tech Stack

| Area | Technologies |
|------|--------------|
| **Backend** | Go, NestJS, Node.js, REST APIs, JWT/RBAC |
| **Frontend** | ReactJS, NextJS, HTML, CSS, JavaScript |
| **DevOps & CI/CD** | Docker, Docker Compose, Jenkins, GitHub Actions, GitLab CI/CD, Argo CD |
| **Orchestration** | Kubernetes, K3s, Docker Swarm, NGINX Ingress |
| **Observability** | Prometheus, Grafana, OpenTelemetry |
| **Data & Messaging** | PostgreSQL, MongoDB, Redis, Apache Kafka |
| **Tools** | Linux, Git, GitHub, VS Code |

---

## 🚀 Featured Projects

### 🚖 CAB Booking System

**Ride-hailing microservices platform focused on backend architecture, event-driven communication, and system observability.**

![Node.js](https://img.shields.io/badge/Node.js-Backend-339933?style=flat-square&logo=node.js&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka-Event--Driven-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker&logoColor=white)
![React](https://img.shields.io/badge/ReactJS-Frontend-61DAFB?style=flat-square&logo=react&logoColor=black)
![Prometheus](https://img.shields.io/badge/Prometheus-Monitoring-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-Dashboard-F46800?style=flat-square&logo=grafana&logoColor=white)

**What I built**

- Designed a 13-service backend for ride booking, drivers, trips, payments, and supporting workflows.
- Used Apache Kafka for asynchronous communication between services.
- Applied database-per-service design, outbox/inbox processing, idempotency handling, and Saga compensation.
- Built a NextJS frontend for booking actions, trip status tracking, and API data display.
- Containerized the system with Docker Compose and added observability with OpenTelemetry, Prometheus, and Grafana.

🔗 Repository: [github.com/truong-devops/cab-booking-system](https://github.com/truong-devops/cab-booking-system)

---

### 🛍️ Ecommerce Microservices Platform

**Cloud-native ecommerce system covering backend services, ReactJS frontend, CI/CD, Kubernetes deployment, and monitoring.**

![Go](https://img.shields.io/badge/Go-Microservices-00ADD8?style=flat-square&logo=go&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-Backend-E0234E?style=flat-square&logo=nestjs&logoColor=white)
![NextJS](https://img.shields.io/badge/NextJS-Frontend-000000?style=flat-square&logo=next.js&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka-Saga%20Flow-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-CI%2FCD-D24939?style=flat-square&logo=jenkins&logoColor=white)
![Argo CD](https://img.shields.io/badge/Argo%20CD-GitOps-EF7B4D?style=flat-square&logo=argo&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-Deployment-326CE5?style=flat-square&logo=kubernetes&logoColor=white)

**What I built**

- Developed Go and NestJS microservices for product, order, inventory, payment, and checkout workflows.
- Implemented a Kafka-based checkout Saga across order, inventory, and payment services.
- Built ReactJS frontend screens for user/admin workflows, form handling, API calls, and data rendering.
- Created Jenkins and Argo CD pipelines to build, test, scan, and deploy Docker images to Kubernetes.
- Deployed a production-like environment across VPS nodes using kubeadm, NGINX Ingress/TLS, workload separation, and Prometheus/Grafana monitoring.

🔗 Repository: [github.com/truong-devops/ecommerce-microservices](https://github.com/truong-devops/ecommerce-microservices)

---

### 🐳 Docker Swarm Microservices Platform

**Lab assessment project for container orchestration, service scaling, high availability, and monitoring with Docker Swarm.**

![Docker Swarm](https://img.shields.io/badge/Docker%20Swarm-Orchestration-2496ED?style=flat-square&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-Routing-009639?style=flat-square&logo=nginx&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-Metrics-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-Dashboard-F46800?style=flat-square&logo=grafana&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-Service-DC382D?style=flat-square&logo=redis&logoColor=white)

**What I built**

- Designed a Docker Swarm topology with 3 manager nodes and 7 worker nodes.
- Deployed 5 sample services: RNG, Hasher, Worker, WebUI, and Redis.
- Configured encrypted overlay networking, service discovery, and routing mesh.
- Added rolling updates, rollback strategy, health checks, and autoscaling from 1 to 20 replicas.
- Set up Prometheus, Grafana, and InfluxDB to observe service behavior under load.

🔗 Repository: [github.com/truong-devops/docker-swarm-microservices-platform](https://github.com/truong-devops/docker-swarm-microservices-platform)

---

## 📌 Currently Learning

- Microservices design and distributed workflow patterns
- Kubernetes deployment and GitOps practices
- Backend development with Go and TypeScript
- Monitoring, logging, and reliability practices for containerized systems

---

## 📬 Contact

| Platform | Link |
|----------|------|
| GitHub | [github.com/truong-devops](https://github.com/truong-devops) |
| Email | [vantruong1305.vn@gmail.com](mailto:vantruong1305.vn@gmail.com) |

---

<div align="center">

**Open to Backend / DevOps internship opportunities.**

</div>
