# MCP Nexus

![Architecture](../assets/03-mcp-nexus.svg)

[Return to portfolio](../README.md)

## Problem and solution

Expose read-only inventory tools through a consistent tool interface; an optional MCP stdio server/client demonstrates protocol integration.

## Architecture

```mermaid
flowchart LR
    A["Request"] --> B["Tool discovery"] --> C["Allowlisted call"] --> D["Inventory result"]
```

## Step-by-step setup

1. Install Python 3.11+ and clone the repository.
2. Open this folder in a terminal: `cd 03-mcp-nexus`.
3. Run the demonstration after source publishing is complete:

```bash
python mcp_nexus.py --tool lookup_stock --sku SKU-101
```

4. Run `python -m unittest discover -v`.
5. Run the local router, try a price query and unknown SKU, then install optional dependencies and run client.py.

## Source and tests

- Main module: `mcp_nexus.py`
- Unit tests use Python's standard library.
- Offline fixtures are synthetic; no customer data or paid service is required.

## What to learn

- Request
- Tool discovery
- Allowlisted call
- Inventory result

## Limitations

Educational reference implementation. Offline validation does not establish production readiness, security robustness, real-model performance or live interoperability. Optional integrations require separate testing.
