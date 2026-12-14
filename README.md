# AimecLabs

Infrastructure for building, connecting, governing, and running AI agents.

AimecLabs is focused on the systems required to move AI agents beyond isolated chat interfaces and into real-world software: local inference, durable context, capability orchestration, secure computer use, agent interoperability, and governed execution.

[Website](https://aimec.io) · [WebMCP Demo](https://github.com/AimecLabs/aimec-webmcp-demo)

## AIMEC Agent Toolbox

[Browse the Agent Toolbox](https://aimec.io/developers/mcp/) or [submit a tool, API or MCP server for review](https://aimec.io/developers/).

For a first integration, check the capability’s input schema and confirm which connection method your client supports. A directory listing lets an agent discover a capability. Running a restricted external tool requires a separate execution grant.

## What we are building

### Agent infrastructure

Systems for registering capabilities, delegating work, managing execution, enforcing approval boundaries, and exposing tools to agents through protocols such as MCP, WebMCP, UCP, ACP, and A2A.

### Local AI

Privacy-first runtimes that keep models, context, memory, retrieval, and sensitive data close to the user while still allowing agents to connect to governed external capabilities when required.

### Agent execution

Secure runtimes that give agents controlled access to browsers, files, documents, applications, and other computers while preserving authentication, traces, artifacts, and human oversight.

### Agent interoperability

Infrastructure and experiments for allowing agents, tools, browsers, workflows, and services to discover and communicate with each other through structured, machine-readable interfaces.

## Platform components

| Component | Role |
| --- | --- |
| **AIMEC Intelligence Platform** | Capability orchestration, governance, protocol adapters, discovery, and execution infrastructure |
| **AIMEC Local Agent Harness** | Privacy-first local agents with durable memory, retrieval, knowledge graphs, and local inference |
| **AIMEC Agent Computer** | Secure computer-use runtime for browser, document, file, and shell tasks |
| **AIMEC Decision Engine** | Lightweight structured decision, routing, scoring, and evaluation service |
| **AIMEC Agent Builder** | Define, test, govern, and publish portable AI agents |
| **AIMEC Private Agent Network** | Authenticated coordination, messaging, discovery, and capability exchange between private agents |
| **AIMEC Flow** | Visual environment for building and testing agentic workflows and integrations |

## Open reference implementations

### WebMCP Business-Agent Demo

A public reference implementation showing how a browser agent can discover typed capabilities, delegate work, retrieve durable results, and inspect execution evidence through WebMCP.

The demo combines deterministic business diagnostics, local-model analysis, durable job state, execution evidence, and browser-native tool discovery.

[Explore the WebMCP demo repository](https://github.com/AimecLabs/aimec-webmcp-demo)

## Research and experiments

[Five calls, four tasks, three usable answers](labs/accepted-task-cost.md) is a hands-on Python exercise. Use it to see how retries, failed outputs and review time affect the cost of delivering an accepted result. It runs offline with no dependencies outside the standard library.

AimecLabs also explores emerging infrastructure around:

- browser agents and computer use
- local inference and private AI
- capability registries and tool discovery
- agent memory and context systems
- MCP, WebMCP, UCP, ACP, and A2A
- agent evaluation and lightweight decision models
- machine-readable websites and services
- workflow orchestration
- secure multi-agent communication

## Design principles

We prefer explicit capabilities over opaque tool access, durable state over disposable agent loops, inspectable execution over hidden automation, and local-first architectures where privacy or latency makes them the better fit.

The goal is not another wrapper around an LLM.

The goal is infrastructure that makes AI agents useful inside real systems.


## Local cross-stack integration

A root Docker Compose environment is available under `deploy/local` for the Intelligence Platform, World Model, Decision Engine, TimesFM Engine, and Agent Computer.

```bash
cd deploy/local
cp .env.example .env
docker compose up -d
python smoke.py
```

Override the image variables in `.env` with locally built tags when required. Services that call Ollama use the host runtime at `host.docker.internal:11434`.
