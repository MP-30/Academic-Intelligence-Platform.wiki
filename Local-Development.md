# Local Development

## Prerequisites

- Python 3.14+
- `uv`
- Docker Compose
- AWS CLI
- `jq`

## Setup

```bash
uv sync --locked
cp .env.example .env
docker compose up -d postgres localstack
make dev
```

The local stack uses PostgreSQL and LocalStack. Real AWS Cognito, Bedrock, and Tavily calls require credentials and may incur charges.

## Test

```bash
make test
make test-isolation
make lint
make format-check
```

See the repository README for environment setup, LocalStack resources, endpoint examples, and evaluation commands.
