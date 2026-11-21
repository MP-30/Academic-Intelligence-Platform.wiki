# Deployment

The deployed application runs on AWS ECS Fargate behind an Application Load Balancer.

## Infrastructure

Terraform infrastructure is maintained in the separate [academic-intelligence-platform-terraform](https://github.com/MP-30/academic-intelligence-platform-terraform) repository.

The application stack includes:

- ECS Fargate tasks for the API, worker, and UI
- Application Load Balancer
- RDS PostgreSQL
- S3 document storage
- SQS ingestion queue and dead-letter queue
- AWS Cognito authentication
- Amazon Bedrock models
- CloudWatch logging

## CI/CD

GitHub Actions builds and tests pull requests and pushes to `main`. Deployment uses GitHub Actions OIDC so no long-lived AWS access keys are stored in the repository.

Before deployment, configure the required GitHub environment variables and AWS secrets described in the repository README and infrastructure documentation.
