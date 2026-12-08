# ResearchSwarm AI

![Architecture](../assets/02-researchswarm-ai.svg)

[Return to portfolio](../README.md)

## Problem and solution

Build evidence-grounded reports by retrieving fictional documents and rejecting unsupported claims.

## Architecture

```mermaid
flowchart LR
    A["Query"] --> B["Researcher"] --> C["Analyst + reviewer"] --> D["Evidence report"]
```

## Step-by-step setup

1. Install Python 3.11+ and clone the repository.
2. Open this folder in a terminal: `cd 02-researchswarm-ai`.
3. Run the demonstration after source publishing is complete:

```bash
python researchswarm_ai.py "renewable energy storage"
```

4. Run `python -m unittest discover -v`.
5. Inspect the corpus, try a new query, inspect source IDs, introduce a fabricated claim and verify the reviewer rejects it.

## Source and tests

- Main module: `researchswarm_ai.py`
- Unit tests use Python's standard library.
- Offline fixtures are synthetic; no customer data or paid service is required.

## What to learn

- Query
- Researcher
- Analyst + reviewer
- Evidence report

## Limitations

Educational reference implementation. Offline validation does not establish production readiness, security robustness, real-model performance or live interoperability. Optional integrations require separate testing.
