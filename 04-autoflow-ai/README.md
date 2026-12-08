# AutoFlow AI

![Architecture](../assets/04-autoflow-ai.svg)

[Return to portfolio](../README.md)

## Problem and solution

Prevent unapproved or duplicate simulated expense operations with durable workflow state and an audit log.

## Architecture

```mermaid
flowchart LR
    A["Submit"] --> B["Human approval"] --> C["SQLite transaction"] --> D["Audit ledger"]
```

## Step-by-step setup

1. Install Python 3.11+ and clone the repository.
2. Open this folder in a terminal: `cd 04-autoflow-ai`.
3. Run the demonstration after source publishing is complete:

```bash
python autoflow_ai.py submit R1 1200
python autoflow_ai.py approve R1
python autoflow_ai.py execute R1
python autoflow_ai.py status R1
```

4. Run `python -m unittest discover -v`.
5. Submit a request, attempt execution before approval, approve, execute twice and check the audit trail.

## Source and tests

- Main module: `autoflow_ai.py`
- Unit tests use Python's standard library.
- Offline fixtures are synthetic; no customer data or paid service is required.

## What to learn

- Submit
- Human approval
- SQLite transaction
- Audit ledger

## Limitations

Educational reference implementation. Offline validation does not establish production readiness, security robustness, real-model performance or live interoperability. Optional integrations require separate testing.
