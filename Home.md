# liteflow Documentation

Workflow automation as a Claude Code plugin. An n8n-lite that requires zero infrastructure.

liteflow turns Claude into a conversational workflow automation platform. The entire system runs on Python + SQLite -- no server, no Docker, no web UI. Install the plugin and you have a running workflow automation engine immediately.

[![Ask DeepWiki](https://deepwiki.com/badge.svg)](https://deepwiki.com/jaredmixpanel/liteflow)

---

## Quick Start

```
claude --plugin-dir /path/to/liteflow
/liteflow:flow-setup
/liteflow:flow-build
```

See [Installation and Setup](Getting-Started-Installation) for full instructions.

---

## I Want To...

| Goal | Start Here |
|------|------------|
| Install liteflow and get running | [Installation](Getting-Started-Installation) |
| Build my first workflow | [First Workflow](Getting-Started-First-Workflow) |
| Use a pre-built template | [Templates](Getting-Started-Templates) |
| Store API credentials | [Credentials](Getting-Started-Credentials) |
| Schedule a workflow to run automatically | [Scheduling](Getting-Started-Scheduling) |
| Understand how the system works | [Architecture](Concepts-Architecture) |
| Look up a step type | [Step Types Reference](Reference-Step-Types) |
| Look up a command | [Command Reference](Reference-Commands) |
| Debug a failed workflow | [Debugging Guide](Guides-Debugging-Workflows) |
| Improve workflow performance | [Optimization Guide](Guides-Optimizing-Workflows) |
| Create a reusable template | [Creating Templates](Guides-Creating-Templates) |
| Add a new step type or command | [Extending liteflow](Guides-Extending-liteflow) |
| Look up a Python API | [Module Reference](Reference-Modules) |

---

## Architecture at a Glance

liteflow has two layers: a **plugin layer** of Markdown files that Claude Code auto-discovers, and a **Python runtime** that executes workflows as DAGs backed by SQLite.

```mermaid
graph TD
    subgraph Plugin Layer
        CMD[16 Commands]
        AGT[3 Agents]
        SKL[2 Skills]
        HK[1 Hook]
    end

    subgraph Python Runtime
        CLI[cli.py]
        ENG[engine.py]
        STP[steps.py]
        GRP[graph.py]
        STA[state.py]
        QUE[queue.py]
        CRD[creds.py]
        HLP[helpers.py]
        DEP[deps.py]
    end

    subgraph SQLite Databases
        WDB[(workflows.db)]
        EDB[(execution.db)]
        QDB[(queue.db)]
        CDB[(credentials.db)]
    end

    CMD --> CLI
    CLI --> ENG
    ENG --> GRP --> WDB
    ENG --> STA --> EDB
    ENG --> QUE --> QDB
    ENG --> STP --> HLP
    STP --> CRD --> CDB
    GRP --> DEP
    STA --> DEP
    QUE --> DEP
    CRD --> DEP
```

See [Architecture Overview](Concepts-Architecture) for details.

---

## Documentation Map

### [Getting Started](Getting-Started-Installation)

For new users building their first workflows.

- [Installation and Setup](Getting-Started-Installation) -- install, initialize, verify
- [Building Your First Workflow](Getting-Started-First-Workflow) -- create, run, inspect
- [Managing Credentials](Getting-Started-Credentials) -- store and use API tokens
- [Scheduling Workflows](Getting-Started-Scheduling) -- cron, desktop, cloud, events
- [Using Workflow Templates](Getting-Started-Templates) -- morning briefing, PR review, health check

### [Core Concepts](Concepts-Architecture)

Understand how liteflow works under the hood.

- [Architecture Overview](Concepts-Architecture) -- two-layer design, module map, databases
- [Workflows and DAGs](Concepts-Workflows-and-DAGs) -- graph model, step types, edges
- [The Execution Engine](Concepts-Execution-Engine) -- run loop, fan-out/fan-in, error policies
- [Context and Data Flow](Concepts-Context-and-Data-Flow) -- context accumulation, templates, StepContext

### [Reference](Reference-Commands)

Complete reference documentation for all components.

- [Command Reference](Reference-Commands) -- 16 commands, 3 agents, 2 skills, 1 hook
- [Step Types Reference](Reference-Step-Types) -- comparison table, step contract
  - [Script, Shell, Claude](Reference-Script-Shell-Claude) -- execution step types
  - [Query, HTTP, Transform](Reference-Query-HTTP-Transform) -- data step types
  - [Gate, Fan-Out, Fan-In](Reference-Gate-FanOut-FanIn) -- flow control step types
- [Python Module Reference](Reference-Modules) -- all classes, functions, signatures

### [Guides](Guides-Debugging-Workflows)

Practical guides for common tasks.

- [Debugging Failed Workflows](Guides-Debugging-Workflows) -- triage, error catalog, DB queries
- [Optimizing Performance](Guides-Optimizing-Workflows) -- parallelism, timeouts, data flow
- [Creating Templates](Guides-Creating-Templates) -- template structure and authoring
- [Extending liteflow](Guides-Extending-liteflow) -- new commands, step types, agents

---

## Step Types

| Type | Category | Purpose |
|------|----------|---------|
| [script](Reference-Script-Shell-Claude) | Execution | Run a Python file (step contract) |
| [shell](Reference-Script-Shell-Claude) | Execution | Run a shell command or .sh script |
| [claude](Reference-Script-Shell-Claude) | Execution | LLM reasoning with templated prompt |
| [query](Reference-Query-HTTP-Transform) | Data | SQL against any SQLite database |
| [http](Reference-Query-HTTP-Transform) | Data | HTTP request with auto-auth |
| [transform](Reference-Query-HTTP-Transform) | Data | Python expression for data reshaping |
| [gate](Reference-Gate-FanOut-FanIn) | Flow Control | Conditional branching |
| [fan-out](Reference-Gate-FanOut-FanIn) | Flow Control | Split array into parallel executions |
| [fan-in](Reference-Gate-FanOut-FanIn) | Flow Control | Collect parallel results |

---

## Version

liteflow v0.1.0 -- MIT License
