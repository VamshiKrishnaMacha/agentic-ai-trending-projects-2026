# AgentShield AI

![Architecture](../assets/05-agentshield-ai.svg)

[Return to portfolio](../README.md)

## Problem and solution

Evaluate access policy decisions for agent-proposed tool actions using trusted origin, role and resource constraints.

## Architecture

```mermaid
flowchart LR
    A["Proposed action"] --> B["Origin + role"] --> C["Schema + resource"] --> D["Allow / deny"]
```

## Step-by-step setup

1. Install Python 3.11+ and clone the repository.
2. Open this folder in a terminal: `cd 05-agentshield-ai`.
3. Run the demonstration after source publishing is complete:

```bash
python agentshield_ai.py
```

4. Run `python -m unittest discover -v`.
5. Read the case fixtures, compare expected and actual decisions, add an unauthorized case and rerun tests.

## Source and tests

- Main module: `agentshield_ai.py`
- Unit tests use Python's standard library.
- Offline fixtures are synthetic; no customer data or paid service is required.

## What to learn

- Proposed action
- Origin + role
- Schema + resource
- Allow / deny

## Limitations

Educational reference implementation. Offline validation does not establish production readiness, security robustness, real-model performance or live interoperability. Optional integrations require separate testing.
