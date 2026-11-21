# Architecture

The application is a modular monolith with separate API, worker, and UI entry points in a single Docker image.

## Components

- **API:** FastAPI routes for authentication, documents, search, questions, agent conversations, and health checks.
- **Worker:** Consumes SQS ingestion jobs, parses PDFs, creates normalized embeddings, and stores chunks.
- **UI:** Gradio interface served separately from the API.
- **Database:** PostgreSQL 18 with pgvector and `tsvector` full-text search.
- **Storage:** Amazon S3 for uploaded documents.
- **Queue:** Amazon SQS with a dead-letter queue.
- **Agent:** AWS Strands routes requests to document and web-search tools.
- **Tools:** MCP SDK servers provide document retrieval and web-search capabilities.

## Ingestion

1. The API stores an uploaded PDF in S3 and creates an ingestion job.
2. The worker reads the job from SQS.
3. PDF text is extracted and split into chunks.
4. Amazon Bedrock Titan creates 1024-dimensional normalized embeddings.
5. Chunks and metadata are stored in PostgreSQL.

## Retrieval

Search combines pgvector similarity and PostgreSQL full-text search. Reciprocal rank fusion merges the ranked results so semantic and lexical matches reinforce each other.

## Responses

The agent uses retrieved chunks and tool output to answer questions. Responses include source page citations and are stored in tenant-isolated conversations.
