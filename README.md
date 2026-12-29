# AetherOS — The Agent-Native Operating Environment

> **A lightweight, model-agnostic operating environment built from the ground up for autonomous daily knowledge work—powered natively by MCP (Model Context Protocol) and A2A (Agent-to-Agent) communication.**

[![License: Apache 2.0](https://shields.io)](https://opensource.org)
[![Protocol: MCP](https://shields.io)](https://modelcontextprotocol.io)
[![Protocol: A2A](https://shields.io)]()
[![Status: Active Development](https://shields.io)]()

---

## Vision & Problem Statement

Modern operating systems (Windows, macOS, Linux) were built for human point-and-click workflows. Today, AI agents are treated as bolted-on chat sidebars, forcing users to duct-tape together fragile scripts, browser extensions, and disconnected cloud wrappers to get real work done.

**AetherOS** flips this paradigm. Instead of apps built for humans, AetherOS provides an **agent-first runtime** that can either:
1. **Run in Parallel** alongside your existing OS (via lightweight microVMs / OCI containers with shared workspace mounts), or
2. **Boot Standalone** on dedicated hardware as a sovereign, minimal Linux-based agentic appliance.

Bring your own frontier API keys (**Anthropic Claude**, OpenAI, Gemini) or local models (**Ollama**, **vLLM**, **llama.cpp**), and let specialized agents autonomously handle your daily workflows across **Word documents, Excel spreadsheets, Email, and Social Media** under strict OS-level permission guardrails.

---

## System Architecture

AetherOS replaces traditional desktop window managers with an **Agentic System Bus** built around **MCP** (for tool & data access) and **A2A** (for multi-agent delegation).

```text
+-----------------------------------------------------------------------------------+

|                         USER INTERFACE & CONTROL PLANE                            |
|        [ Terminal / TUI ]      [ Web Dashboard ]      [ Approval Gateways ]       |
+-----------------------------------------------------------------------------------+
                                          |
                                          v
+-----------------------------------------------------------------------------------+

|                      ORCHESTRATION & MODEL ROUTING LAYER                          |
|  +-----------------------+   +-----------------------+   +---------------------+  |
|  |  Master Orchestrator  |   |   Smart Model Router  |   |   Memory & State    |  |
|  |  (Task Decomposition) |-->| (Claude API / Local)  |   | (SQLite + VectorDB) |  |
|  +-----------------------+   +-----------------------+   +---------------------+  |
+-----------------------------------------------------------------------------------+
                     |                                           ^

                     | A2A Protocol (JSON-RPC / Task Delegation) |
                     v                                           |
+-----------------------------------------------------------------------------------+

|                        SPECIALIZED WORKER AGENT SWARM                             |
|  +---------------+   +---------------+   +---------------+   +-----------------+  |
|  |  Doc & Sheet  |   |  Comms & Mail |   | Social Media  |   |  System & Web   |  |
|  |     Agent     |   |     Agent     |   |     Agent     |   |      Agent      |  |
|  +---------------+   +---------------+   +---------------+   +-----------------+  |
+-----------------------------------------------------------------------------------+

                     |                                           |
                     | MCP (Model Context Protocol - Stdio/SSE)  |
                     v                                           v
+-----------------------------------------------------------------------------------+

|                     NATIVE OS-LEVEL MCP TOOL & SANDBOX LAYER                      |
|  [ mcp-office ]       [ mcp-mail ]        [ mcp-social ]      [ mcp-filesystem ]  |
|  (.docx / .xlsx)      (IMAP / SMTP)       (X / LinkedIn)      (Scoped Workspace)  |
+-----------------------------------------------------------------------------------+
                                          |
                                          v
+-----------------------------------------------------------------------------------+

|                     SUBSTRATE / EXECUTION RUNTIME LAYER                           |
|   Mode A: Parallel Host Mode (Docker / Podman / Firecracker MicroVM + Bind Mount) |
|   Mode B: Bare-Metal Appliance (Minimal Alpine / Debian Linux + Systemd Services) |
+-----------------------------------------------------------------------------------+
```

---

## Core Pillars

### 1. Native Model Context Protocol (MCP) Bus
Every capability in AetherOS is exposed as a standardized **MCP Server** running as an isolated system service:
* **`mcp-office`**: Native read/write/formula evaluation for `.docx` (`python-docx`) and `.xlsx` (`openpyxl`/`pandas`) without needing heavy GUI office suites.
* **`mcp-mail`**: Secure IMAP/SMTP and OAuth connectors for triaging inboxes, drafting replies, and extracting attachments.
* **`mcp-social`**: Rate-limited connectors for scheduling posts, monitoring mentions, and drafting threads.
* **`mcp-fs`**: Capability-scoped filesystem access restricted strictly to `/workspace` so agents cannot touch sensitive host OS files.

### 2. Agent-to-Agent (A2A) Collaboration
Instead of one monolithic prompt failing on complex tasks, AetherOS uses the **A2A Protocol** so agents discover each other via `AgentCards` and delegate subtasks asynchronously:
> *Example Workflow:* *"Analyze `Q4_Sales.xlsx`, write an executive summary in `Report.docx`, email it to the leadership list, and draft a LinkedIn announcement."*
> 1. **Orchestrator** breaks the goal into 4 linked tasks.
> 2. **Data Agent** runs Python/MCP tools on `Q4_Sales.xlsx` and passes structured metrics via A2A to the **Doc Agent**.
> 3. **Doc Agent** generates `Report.docx` and notifies the **Comms Agent**.
> 4. **Comms & Social Agents** prepare the email and post, pausing at the **Human-in-the-Loop Gateway** before external transmission.

### 3. Bring Your Own Model (BYOM) & Smart Routing
Configure models in `config/models.toml` based on privacy, cost, and intelligence:
* **High-Reasoning / Planning:** `claude-sonnet` / `claude-opus` via Anthropic API.
* **High-Speed / Private Local Tasks:** `qwen2.5` or `llama-3` running locally via Ollama/vLLM.
* **Automatic Fallback:** Seamless failover if API rate limits are hit or internet connectivity drops.

### 4. Zero-Trust Guardrails & Human-in-the-Loop (HITL)
Autonomous execution requires strict safety boundaries:
* **Read/Draft Actions:** Executed autonomously inside the sandbox.
* **External Side-Effects (Sending Emails, Publishing Posts, Deleting Files):** Automatically intercepted by the OS Approval Daemon, requiring confirmation via CLI or Web UI.

---

## Repository Structure

```text
aetheros/
├── README.md
├── requirements.txt
├── docker-compose.yml          # Runs the OS in parallel on any host machine
├── Dockerfile                  # Minimal Linux base + Python runtimes
├── config/
│   └── models.toml             # API keys (Anthropic, OpenAI) & Ollama endpoints
├── core/
│   ├── orchestrator.py         # Master planner, MCP client & HITL guardrail
│   └── a2a_protocol.py         # AgentCard discovery & A2A task schemas
├── mcp_servers/
│   └── mcp_office.py           # FastMCP server for .docx & .xlsx
└── workspace/                  # Shared sandboxed folder mounted from host OS
```

---

## Quickstart (Parallel Mode)

Run AetherOS alongside your current Windows, macOS, or Linux setup in under 2 minutes:

```bash
# 1. Clone the repository
git clone https://github.com
cd aetheros

# 2. Set your Anthropic API key (or configure local Ollama in config/models.toml)
export ANTHROPIC_API_KEY="your-api-key-here"

# 3. Launch the Agentic OS runtime in parallel with your host OS
docker compose run --rm aetheros-core
```

---

## Roadmap

- [x] **Phase 1: Core Architecture & Protocol Spec** — Define MCP server interfaces, A2A JSON-RPC task schemas, and sandboxed workspace structure.
- [ ] **Phase 2: Parallel Container Runtime** — Ship single-command Docker/Podman environment with `mcp-office`, `mcp-mail`, and Anthropic Claude integration.
- [ ] **Phase 3: Multi-Agent A2A Swarm & HITL Gateway** — Implement inter-agent task handoffs and web/CLI approval queues for external actions.
- [ ] **Phase 4: Bootable Minimal ISO** — Build lightweight Debian/Alpine live image with `systemd` agent daemons for dedicated hardware deployment.

---

## Contributing & License

Contributions, custom MCP servers, and A2A agent templates are welcome! Released under the **Apache 2.0 License**.
