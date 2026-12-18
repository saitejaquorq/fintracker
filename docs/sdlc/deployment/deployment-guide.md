# Deployment Guide

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start how-it-deploys -->
Pushes to `main` run `.github/workflows/deploy.yml`, which builds the API image (if there is a backend) and deploys the SPA to AWS Amplify. Commits touching only `docs/sdlc/**` don't deploy. Deployments can also be started from the platform's Deployment tab.
<!-- sdlc:auto:end how-it-deploys -->

<!-- sdlc:auto:start environments -->
| Name | Service | Runtime | Scaling | Environment |
|---|---|---|---|---|
| Web SPA Host | React 19 static build (S3 + CloudFront) | Static assets | CDN-cached, single bucket | dev |
| API Service | FastAPI 0.115 on a small AWS compute instance | Python 3.12 / Uvicorn | Single small instance (single-user low scale) | dev |
| Worker | FastAPI 0.115 Python worker process | Python 3.12 | Single worker; provisioned for deferred scheduled jobs | dev |
| PostgreSQL | Amazon RDS for PostgreSQL 16 | PostgreSQL 16 | Single small instance, encryption at rest enabled | dev |
| Redis | Redis 7 (redis:7-alpine container) | Redis 7 | Single node queue | dev |
| S3 Bucket | Amazon S3 | Managed object storage | Elastic | dev |
| SendGrid | SendGrid transactional email | SaaS API | Managed | dev |
<!-- sdlc:auto:end environments -->

<!-- sdlc:auto:start live -->
_Not deployed yet._
<!-- sdlc:auto:end live -->

<!-- sdlc:auto:start topology -->
```mermaid
graph LR
  n_Web_SPA_Host["Web SPA Host<br/>React 19 static build (S3 + CloudFront)"]
  n_API_Service["API Service<br/>FastAPI 0.115 on a small AWS compute instance"]
  n_Worker["Worker<br/>FastAPI 0.115 Python worker process"]
  n_PostgreSQL["PostgreSQL<br/>Amazon RDS for PostgreSQL 16"]
  n_Redis["Redis<br/>Redis 7 (redis:7-alpine container)"]
  n_S3_Bucket["S3 Bucket<br/>Amazon S3"]
  n_SendGrid["SendGrid<br/>SendGrid transactional email"]
  n_Web_SPA_Host -->|"HTTPS"| n_API_Service
  n_API_Service -->|"TLS/PostgreSQL"| n_PostgreSQL
  n_API_Service -->|"TCP"| n_Redis
  n_API_Service -->|"HTTPS"| n_S3_Bucket
  n_API_Service -->|"HTTPS"| n_SendGrid
  n_Worker -->|"TCP"| n_Redis
  n_Worker -->|"TLS/PostgreSQL"| n_PostgreSQL
  n_Worker -->|"HTTPS"| n_S3_Bucket
  n_Worker -->|"HTTPS"| n_SendGrid
```
<!-- sdlc:auto:end topology -->
