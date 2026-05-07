# ☁️ OCI Platform Lab: ARM64 Cloud Native Architecture

> **Note:** This repository serves as a showcase of my cloud infrastructure, platform engineering, and DevOps practices using Oracle Cloud Infrastructure (OCI), Coolify, and GitHub Actions.

## 🏗️ Architecture Overview

This lab demonstrates a production-grade, zero-cost (Always Free) cloud architecture designed for high availability and automated deployments. It serves as the foundation for modern web applications and AI-driven platforms.

### 📊 Topology

```mermaid
graph TD
    subgraph "Oracle Cloud Infrastructure (OCI)"
        subgraph "Virtual Cloud Network (VCN)"
            direction TB
            LB[Load Balancer / Traefik]
            
            subgraph "Compute Instance 1 (ARM64 - 4 OCPU, 24GB RAM)"
                Coolify[Coolify Control Plane]
                Web[Next.js Frontend]
                API[FastAPI Backend]
            end
            
            subgraph "Compute Instance 2 (ARM64 - 2 OCPU, 12GB RAM) - Optional/Scaling"
                DB[(PostgreSQL + pgvector)]
                Cache[(Redis)]
                Workers[ARQ Workers]
            end
            
            LB --> Web
            LB --> API
            Web --> API
            API --> DB
            API --> Cache
            Workers --> DB
            Workers --> Cache
        end
    end

    GitHub[GitHub Actions CI/CD] -->|Webhook Trigger| Coolify
```

## 🛠️ Tech Stack & Tooling

*   **Cloud Provider:** Oracle Cloud Infrastructure (OCI) ARM64
*   **Platform as a Service (PaaS):** Coolify (Self-hosted Vercel/Heroku alternative)
*   **Containerization:** Docker & Docker Compose
*   **CI/CD:** GitHub Actions
*   **Reverse Proxy:** Traefik (managed via Coolify)

## 🚀 CI/CD Pipeline (GitHub Actions)

The deployment process is fully automated using GitHub Actions. Upon pushing to the `main` branch, the workflow triggers a secure webhook to the Coolify instance, which handles the zero-downtime deployment, image building, and traffic routing.

### Security Guard Conditions
The workflow implements strict guard conditions to prevent unauthorized or accidental deployments:
- Checks for the presence of required deployment secrets before execution.
- Prevents failures caused by missing environment variables.

*Check the [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml) for the full pipeline definition.*

## 🐳 Infrastructure as Code (Docker Compose)

The application stack is defined using Docker Compose, ensuring consistency between local development and the OCI production environment. Services are segmented into logical networks (e.g., public-facing web, internal databases) to enhance security.

*Check the [`docker-compose.yml`](docker-compose.yml) for the service definitions and network segmentation strategy.*
