# Testing and Evaluation

## Automated tests

Run the complete suite with:

```bash
uv run pytest
```

Tenant isolation is a critical property and has a dedicated test target:

```bash
make test-isolation
```

CI runs linting, import smoke tests, the automated test suite, and a Docker build.

## RAGAS evaluations

The project includes RAGAS and LLM-as-judge evaluation workflows:

- Local eval scripts use a running API and AWS credentials.
- A separate GitHub Actions workflow supports scheduled and manual evaluations.
- Evaluations cover retrieval quality and answer correctness rather than only unit behavior.

For the evaluation commands and configuration, see the repository README.
