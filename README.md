<p align="center"><img src="assets/cover.svg" alt="Agentic AI engineering portfolio" width="100%"></p>

# Agentic AI — Trending Projects 2026

**Vamshi Krishna Macha | Personal learning & engineering portfolio**

![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white) ![License](https://img.shields.io/badge/License-MIT-22c55e) ![Scope](https://img.shields.io/badge/Scope-reference%20implementations-6366f1) ![Mode](https://img.shields.io/badge/Default-offline%20%2F%20synthetic-64748b)

Five independent educational reference projects exploring agent evaluation, evidence-grounded orchestration, MCP tool discovery, durable workflows and policy enforcement. The default mode uses synthetic data. Optional live LLM and MCP paths require dependencies and configuration.

## Engineering portfolio

### [AgentBench Lab](01-agentbench-lab/)

[![AgentBench Lab architecture](assets/01-agentbench-lab.svg)](01-agentbench-lab/)

Evaluate whether the agent changes only the intended support ticket, rather than judging its response by appearance.

**Engineering focus:** Task fixture · Agent planner · State verifier · Pass@K + latency

### [ResearchSwarm AI](02-researchswarm-ai/)

[![ResearchSwarm AI architecture](assets/02-researchswarm-ai.svg)](02-researchswarm-ai/)

Build evidence-grounded reports by retrieving fictional documents and rejecting unsupported claims.

**Engineering focus:** Query · Researcher · Analyst + reviewer · Evidence report

### [MCP Nexus](03-mcp-nexus/)

[![MCP Nexus architecture](assets/03-mcp-nexus.svg)](03-mcp-nexus/)

Expose read-only inventory tools through a consistent tool interface; an optional MCP stdio server/client demonstrates protocol integration.

**Engineering focus:** Request · Tool discovery · Allowlisted call · Inventory result

### [AutoFlow AI](04-autoflow-ai/)

[![AutoFlow AI architecture](assets/04-autoflow-ai.svg)](04-autoflow-ai/)

Prevent unapproved or duplicate simulated expense operations with durable workflow state and an audit log.

**Engineering focus:** Submit · Human approval · SQLite transaction · Audit ledger

### [AgentShield AI](05-agentshield-ai/)

[![AgentShield AI architecture](assets/05-agentshield-ai.svg)](05-agentshield-ai/)

Evaluate access policy decisions for agent-proposed tool actions using trusted origin, role and resource constraints.

**Engineering focus:** Proposed action · Origin + role · Schema + resource · Allow / deny


## System map

```mermaid
flowchart LR
    A[Agent engineering] --> B[Evaluation]
    A --> C[Research orchestration]
    A --> D[MCP tools]
    A --> E[Durable workflows]
    A --> F[Security policy]
    B --> G[Measured reliability]
    C --> G
    D --> G
    E --> G
    F --> G
```

## Quick start

Install Python 3.11+ and Git. Clone the repository, then run the offline suite once source publishing is complete.

```bash
git clone https://github.com/VamshiKrishnaMacha/agentic-ai-trending-projects-2026.git
cd agentic-ai-trending-projects-2026
python -m venv .venv
python run_all.py
```

On Windows, activate with `.venv\Scripts\Activate.ps1`; on macOS/Linux use `source .venv/bin/activate`. The offline demos need no paid API. Optional live integration dependencies are listed in `requirements-optional.txt`. Set API credentials only in your environment; never commit secrets.

## Validation and responsible claims

The original local reference package passed 25 offline unit tests and all five offline demos. Live LLM calls and MCP interoperability were not tested. These are personal educational prototypes, not production deployments or official benchmark results. AI-assisted implementation; reproduce and extend the experiments before making personal expertise claims.

## References

- [OpenAI agent engineering](https://developers.openai.com/tracks/building-agents)
- [Model Context Protocol](https://modelcontextprotocol.io/)
- [AgentDojo](https://agentdojo.spylab.ai/)
