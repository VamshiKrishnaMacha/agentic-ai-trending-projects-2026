# AgentBench Lab

![Architecture](../assets/01-agentbench-lab.svg)

[Return to portfolio](../README.md)

## Problem and solution

Evaluate whether the agent changes only the intended support ticket, rather than judging its response by appearance.

## Architecture

```mermaid
flowchart LR
    A["Task fixture"] --> B["Agent planner"] --> C["State verifier"] --> D["Pass@K + latency"]
```

## Step-by-step setup

1. Install Python 3.11+ and clone the repository.
2. Open this folder in a terminal: `cd 01-agentbench-lab`.
3. Run the demonstration after source publishing is complete:

```bash
python agentbench_lab.py --trials 3
```

4. Run `python -m unittest discover -v`.
5. Inspect TASKS, add a ticket scenario, run the benchmark, inspect final-state results and add a verifier test.

## Source and tests

- Main module: `agentbench_lab.py`
- Unit tests use Python's standard library.
- Offline fixtures are synthetic; no customer data or paid service is required.

## What to learn

- Task fixture
- Agent planner
- State verifier
- Pass@K + latency

## Limitations

Educational reference implementation. Offline validation does not establish production readiness, security robustness, real-model performance or live interoperability. Optional integrations require separate testing.
