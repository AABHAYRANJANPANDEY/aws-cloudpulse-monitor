# CloudPulse — Serverless Website Uptime & Latency Monitor

A fully serverless website health, uptime, and latency monitoring dashboard built on AWS for the **AWS Winter League 2026 (Build & Innovation Challenge)**.

- **Live Dashboard:** *(Add your AWS Amplify URL after deployment)*
- **AWS Region:** Asia Pacific (Mumbai) — `ap-south-1`

## Features
- **Real-Time Endpoint Monitoring:** Add any HTTP/HTTPS URL and immediately probe status codes and response latency (`ms`).
- **Automated Background Checks:** Scheduled via **Amazon EventBridge** to ping all saved endpoints automatically every 15 minutes—even when the dashboard is closed.
- **Rolling Latency History:** Tracks uptime percentage and visualizes the last 10 checks per endpoint in a dark-mode SRE dashboard.
- **100% Serverless & Free-Tier Friendly:** Zero servers to manage, instant scaling, and automated CI/CD from GitHub.

## AWS Architecture
| Layer | Service | Role |
| :--- | :--- | :--- |
| **Frontend & CI/CD** | AWS Amplify | Static hosting with automated deployments from `main` |
| **Monitoring API** | AWS Lambda (Python 3.15) | Performs live HTTP probes (`GET`/`POST`) via Lambda Function URL |
| **Scheduler** | Amazon EventBridge | Triggers automated periodic health checks on all targets |
| **Database** | Amazon DynamoDB | `CloudPulseTargets` table storing endpoints, uptime ratios, and check history |

## Project Structure
- `index.html` — Single-file dark-mode dashboard (HTML5, CSS3, Vanilla JS)
- `package.json` — Minimal build configuration for AWS Amplify static deployment
- Backend (`cloudpulse-api`) — Deployed directly on AWS Lambda (`Python 3.15`, `boto3`)
