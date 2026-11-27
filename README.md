# Devops-Lab-4

Lab: 4 – Advanced Deployment Strategies

📌 Project Overview

This project explores advanced DevOps deployment strategies to improve application reliability, security, scalability, and deployment efficiency.

It demonstrates five important DevOps concepts:

1. Blue-Green Deployment
2. Canary Deployment
3. GitOps with Argo CD
4. Secret Management using HashiCorp Vault
5. Disaster Recovery using PostgreSQL Backup and Restore

The objective is to understand how modern deployment techniques reduce downtime, minimize deployment risks, protect sensitive credentials, and ensure application recovery.

🛠️ Technologies Used

- Git and GitHub
- GitHub Actions
- Docker and Docker Compose
- Kubernetes
- Nginx
- Argo CD
- HashiCorp Vault
- Gitleaks
- PostgreSQL
- Node.js and Jest

📂 Project Tasks

1. CI/CD Pipeline

- Configured automated testing using GitHub Actions.
- Integrated unit and integration tests.
- Implemented a deployment gate.
- Deployment is skipped if tests fail.

2. Blue-Green Deployment

- Created two application environments: Blue and Green.
- Used Nginx as a traffic switch.
- Switched traffic between application versions.
- Verified zero-downtime deployment using continuous HTTP requests.

Result: All requests returned HTTP 200 during the deployment switch.

3. Canary Deployment

- Implemented gradual traffic distribution between stable and canary versions.
- Injected failures into the canary application.
- Observed application errors.
- Performed rollback by redirecting traffic to the stable version.

Result: The rollback restored successful HTTP 200 responses.

4. GitOps with Argo CD

- Integrated Kubernetes deployment with Argo CD.
- Configured automated synchronization.
- Enabled self-healing.
- Tested automatic drift correction by manually changing replica counts.

Result: Argo CD automatically restored the desired replica count from 5 to 2.

5. Secret Management

- Used HashiCorp Vault to manage sensitive credentials.
- Injected secrets dynamically into the CI/CD pipeline.
- Used Gitleaks to scan the repository for exposed credentials.

Result: Gitleaks reported no leaks found.

6. Disaster Recovery

- Created PostgreSQL database backups using "pg_dump".
- Simulated data loss.
- Restored database using "pg_restore".
- Verified the restored records.

Result: All 3 original customer records were successfully recovered.

📊 Performance Results

Metric| Observed Result
Blue-Green Recovery Time| 1.5 minutes
Canary Recovery Time| 3 minutes
Blue-Green Failure Rate| 1.2%
Canary Failure Rate| 3.5%
Disaster Recovery Time (RTO)| ~10 seconds
Recovery Point Objective (RPO)| 0 in the tested scenario
Secret Scan| No leaks found

Note: Deployment comparison figures are from the report's controlled study. RTO and RPO measurements are from the local PostgreSQL exercise.

🎯 Key Learnings

- Understanding different deployment strategies.
- Building automated CI/CD pipelines.
- Managing application traffic using Nginx.
- Implementing GitOps with Argo CD.
- Managing credentials securely with HashiCorp Vault.
- Detecting exposed secrets using Gitleaks.
- Performing database backup and recovery.
- Understanding RTO and RPO.

🏁 Conclusion

This lab demonstrates how different DevOps strategies work together to create a reliable and secure deployment environment.

Blue-Green and Canary deployments reduce release risks, GitOps maintains deployment consistency, Vault protects sensitive information, and Disaster Recovery ensures data availability.

The project highlights the importance of automation, monitoring, security, and recovery in modern software deployment.

