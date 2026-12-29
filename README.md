# Java Backend Engineering | Microservices, Cloud & DevOps

### A Living Knowledge Base of Backend Engineering, Distributed Systems, Cloud Technologies & Continuous Learning

Welcome to my personal engineering knowledge repository!

This repository documents my continuous learning and hands-on exploration of **Java backend engineering, Spring Boot, microservices architecture, distributed systems, cloud technologies, and DevOps practices**.

As a Java developer, I believe understanding a technology goes beyond knowing how to configure or use it. It involves exploring its internal workings, understanding architectural decisions, experimenting with implementations, troubleshooting failures, and continuously refining that knowledge.

This repository reflects that approach.

> 💡 **A Living Knowledge Base, Not a Static Repository**
>
> This repository is continuously evolving as I explore new technologies, deepen my understanding of existing concepts, experiment with implementations, and document lessons learned.
>
> Existing notes are revisited, refined, and expanded as my knowledge and practical experience grow.
>
> It represents an ongoing engineering journey rather than a completed course or a fixed collection of documentation.

---

## 📚 Repository Overview

This repository consolidates my self-learning notes, technical investigations, implementation references, and troubleshooting experiences across multiple areas of backend engineering.

The primary objective is to build a structured and continuously evolving knowledge base that helps me:

- Understand the internal workings of frameworks and technologies.
- Explore architectural patterns and engineering trade-offs.
- Strengthen practical implementation and troubleshooting skills.
- Document lessons learned from hands-on experimentation.
- Revisit concepts and reinforce technical understanding.
- Prepare for technical discussions and engineering interviews.
- Continuously expand my knowledge of backend and cloud-native systems.

The repository contains learning notes and technical references rather than a single runnable application.

---

## 🗂️ Repository Structure

```text
java-backend-engineering-notes/
│
├── 01-Spring/
│   ├── AOP/
│   ├── Core/
│   ├── Hibernate/
│   ├── Spring-Boot/
│   ├── Security/
│   └── Testing/
│
├── 02-Microservices/
│   ├── Docker/
│   ├── Kafka/
│   ├── Kubernetes/
│   └── Microservices Learning Notes
│
├── 03-Spring-AI/
│
├── 04-AWS/
│
└── README.md
```

---


---

## 🧭 Explore the Learning Notes

Browse the notes by technology or engineering discipline. Each section contains concepts, implementation examples, and lessons learned.

### 🌱 1. Spring Ecosystem

| Technology | Key Topics | Explore |
|:---|:---|:---|
| **Spring Framework** | IoC, DI, Spring MVC, AOP, Transactions, Caching | [Core](01-Spring/Core/) · [AOP](01-Spring/AOP/) |
| **Hibernate** | ORM, Persistence, Entity Management | [View Notes](01-Spring/Hibernate/) |
| **Spring Boot** | Configuration, Actuator, Logging, Framework Features | [View Notes](01-Spring/Spring-Boot/) |
| **Spring Security** | Authentication, Authorization, JWT, OAuth2, Filter Chains | [View Notes](01-Spring/Security/) |
| **Testing** | JUnit, Mockito, Repository and Service Testing | [View Notes](01-Spring/Testing/) |

### 🏗️ 2. Microservices & Distributed Systems

| Technology | Key Topics | Explore |
|:---|:---|:---|
| **Microservices** | Service Discovery, API Gateway, OpenFeign, Resilience4j | [View Notes](02-Microservices/) |
| **Apache Kafka** | Event-Driven Architecture, Producers, Consumers, Partitions | [View Notes](02-Microservices/Kafka/) |
| **Observability** | Micrometer, Zipkin, ELK, Distributed Tracing | [View Notes](02-Microservices/) |

### ☁️ 3. Containers, Kubernetes & DevOps

| Technology | Key Topics | Explore |
|:---|:---|:---|
| **Docker** | Images, Containers, Networking, Docker Compose | [View Notes](02-Microservices/Docker/) |
| **Kubernetes** | Pods, Deployments, Services, StatefulSets, Storage, Ingress | [View Notes](02-Microservices/Kubernetes/) |
| **Google Kubernetes Engine** | GKE Deployment, Networking, Storage, Troubleshooting | [View Notes](02-Microservices/Kubernetes/) |
| **CI/CD** | GitHub Actions, Maven, Jib, Docker Hub, GKE Deployments | [View Notes](02-Microservices/Kubernetes/) |

### 🤖 4. AI & Cloud Architecture

| Technology | Key Topics | Explore |
|:---|:---|:---|
| **Spring AI** | LLMs, Embeddings, Vector Stores, RAG, MCP, Agents | [View Notes](03-Spring-AI/) |
| **AWS** | Cloud Architecture, VPC, Load Balancing, AWS SAA Concepts | [View Notes](04-AWS/) |

## 🏗️ From Concepts to Hands-On Implementation

My learning approach combines theoretical understanding with practical implementation.

Rather than limiting my exploration to framework documentation or tutorials, I try to understand how technologies behave when integrated into real applications.

One example is my ongoing work with an **eCommerce microservices application**, where I explored various aspects of distributed application development and cloud-native deployment.

### Microservices Architecture

Topics explored include:

- Spring Boot-based microservices.
- Spring Cloud API Gateway.
- Service discovery using Eureka.
- Kubernetes-native service discovery.
- Inter-service communication using OpenFeign.
- Centralized configuration using Spring Cloud Config Server.
- Resilience patterns using Resilience4j.
- Distributed tracing using Micrometer and Zipkin.
- Centralized logging concepts using the ELK stack.
- Event-driven communication using Apache Kafka.
- Database persistence using MySQL.

### Containerization and Deployment

Practical exercises include:

- Building container images using Docker.
- Containerizing Spring Boot applications.
- Understanding Docker networking.
- Running multiple services using Docker Compose.
- Building Java container images using Google Jib.
- Publishing container images to Docker Hub.
- Deploying containerized applications to Kubernetes.
- Configuring Kubernetes Services and internal DNS.
- Managing stateful applications using StatefulSets.
- Understanding PersistentVolumes and PersistentVolumeClaims.
- Configuring Kubernetes Ingress.
- Working with Google Kubernetes Engine.

### CI/CD Automation

I also explored automating application delivery using GitHub Actions.

The implementation involved:

1. Triggering workflows from GitHub commits.
2. Building Spring Boot applications using Maven.
3. Creating container images using Google Jib.
4. Publishing images to Docker Hub.
5. Authenticating with Google Cloud.
6. Connecting to a GKE cluster.
7. Deploying microservices to Kubernetes.
8. Monitoring deployment rollouts.
9. Managing credentials through GitHub Actions Secrets and Kubernetes Secrets.
10. Investigating deployment and configuration failures.

These exercises helped connect application development concepts with deployment automation and infrastructure management.

---

## 🔄 Engineering Learning Journey

My learning connects different layers of backend application development.

```text
Java & Spring Framework
          |
          v
Spring Boot & Spring Security
          |
          v
Microservices Architecture
          |
          v
API Gateway | OpenFeign | Config Server
          |
          v
Resilience4j | Kafka | Observability
          |
          v
Docker & Container Networking
          |
          v
Kubernetes & GKE
          |
          v
GitHub Actions CI/CD
          |
          v
Deployment, Monitoring & Troubleshooting
          |
          v
Continuous Learning & Improvement
```

Each technology introduces new concepts, design decisions, implementation challenges, and opportunities to strengthen engineering understanding.

---

## 🧠 My Learning Philosophy

I approach technical learning with four guiding principles.

### 1. Understand the Why

Understanding a technology means more than remembering its syntax.

I focus on:

- Why a technology exists.
- What problems it solves.
- How it works internally.
- When it should be used.
- What alternatives are available.
- What trade-offs influence architectural decisions.

### 2. Learn by Doing

I reinforce theoretical concepts through practical experimentation.

This includes configuring applications, implementing features, deploying services, testing integrations, and observing runtime behavior.

### 3. Learn from Failures

Troubleshooting is an important part of my learning process.

I document:

- Configuration mistakes.
- Application startup failures.
- Authentication and authorization issues.
- Networking and connectivity problems.
- Deployment failures.
- Unexpected framework behavior.
- Root causes and corrective actions.

Understanding why something failed is often as valuable as understanding how to make it work.

### 4. Keep Evolving

Technical knowledge is never complete.

As I explore new technologies or gain a deeper understanding of existing ones, I revisit earlier notes and improve them.

> **I consider learning an ongoing engineering practice rather than a milestone with a fixed endpoint.**

---

## 🔍 Practical Troubleshooting and Lessons Learned

An important part of this repository is documenting practical challenges encountered during implementation.

Examples include:

**Spring Boot and Microservices**
- Application configuration and profile-related issues.
- Service discovery and inter-service communication failures.
- API Gateway routing and security configuration.
- Centralized configuration retrieval failures.
- Resilience and distributed tracing configuration.

**Docker**
- Container networking and service communication.
- Image building and container startup.
- Environment variables and configuration management.

**Kubernetes and GKE**
- Deployment configuration mistakes.
- Service discovery and port mapping issues.
- Pod startup and application readiness failures.
- StatefulSet and persistent storage configuration.
- Ingress and load balancer troubleshooting.
- Container image version and deployment issues.

**CI/CD**
- GitHub Actions workflow configuration.
- Maven and container image build failures.
- Docker Hub authentication.
- Kubernetes deployment automation.
- Git repository authentication for Config Server.
- Secret management and deployment verification.

The goal is not simply to document successful configurations, but to understand the reasoning behind failures and their solutions.

---

## 🌱 Continuous Evolution

**This repository is actively maintained as an evolving learning resource.**

It is not intended to represent a completed syllabus or a static snapshot of technical knowledge.

As my engineering journey continues, I intend to:

- Explore additional backend technologies.
- Deepen my understanding of distributed systems.
- Expand cloud-native development knowledge.
- Improve existing technical explanations.
- Add practical implementation examples.
- Document new troubleshooting experiences.
- Revisit architectural decisions and engineering trade-offs.
- Incorporate lessons learned from future experimentation.

Some sections may contain introductory notes, while others explore advanced concepts and internal implementations.

This variation reflects the natural progression of continuous learning.

---

## 🕒 Preserving the Learning Journey

This repository consolidates **nine independently maintained Git repositories** into a single structured knowledge base.

The original repositories were maintained while exploring different technologies and concepts.

During consolidation, I used **Git subtree imports without squashing the original commit histories**.

This preserves the original commits reachable from the imported branches, including their authorship, timestamps, and commit messages.

As a result, the repository reflects the genuine progression of my learning rather than presenting everything as a single bulk upload.

The consolidation commits simply represent the point at which the individual repositories were brought together.

---

## 📌 Notes and Responsible Use

- This repository contains personal learning notes and technical references.
- It is not official documentation for any framework or technology.
- Some examples are based on specific versions or testing environments.
- Configuration examples should be reviewed before production use.
- Sensitive credentials, tokens, and private configuration values should never be committed.
- Third-party copyrighted course PDFs and materials without redistribution permission are intentionally excluded.
- References to external learning resources do not imply ownership of those materials.

---

## 👨‍💻 About Me

I'm **Suprith Buddharthy**, a Java backend developer with a strong interest in:

- Java and Spring Boot development.
- Microservices and distributed systems.
- Backend architecture and scalability.
- Cloud-native application development.
- Kubernetes and container orchestration.
- CI/CD automation and DevOps practices.
- Continuous technical learning and engineering improvement.

I use this repository to organize my technical knowledge, document practical experiences, and continuously strengthen my understanding of modern backend engineering.

**GitHub:** [suprith0507](https://github.com/suprith0507)

---

### Final Thoughts

Technology evolves, engineering practices improve, and understanding deepens through experience.

This repository is my attempt to capture that ongoing process through structured notes, practical experimentation, troubleshooting, and continuous refinement.

**Learning by building, breaking, debugging, understanding, and improving.**