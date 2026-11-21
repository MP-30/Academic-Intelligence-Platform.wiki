# Academic Intelligence Platform

Academic Intelligence Platform is a tenant-isolated RAG application for asking questions about academic PDFs and receiving answers with page citations.

## Quick links

- [Architecture](Architecture)
- [Local Development](Local-Development)
- [Deployment](Deployment)
- [Testing and Evaluation](Testing-and-Evaluation)
- [GitHub repository](https://github.com/MP-30/Academic-Intelligence-Platform)
- [Infrastructure repository](https://github.com/MP-30/academic-intelligence-platform-terraform)

## Features

- Secure PDF upload and ingestion
- Hybrid PostgreSQL retrieval with vector similarity and full-text search
- Reciprocal rank fusion across retrieval methods
- AWS Bedrock agent routing and citation-grounded answers
- Tenant-isolated document and conversation storage
- MCP tool servers for document search and web search
- RAGAS and LLM-as-judge evaluations

## Technology

FastAPI, Pydantic, SQLAlchemy, Alembic, PostgreSQL 18, pgvector, AWS Bedrock, AWS Strands, MCP, Gradio, Amazon S3, SQS, Cognito, ECS Fargate, Docker, Terraform, and GitHub Actions.
