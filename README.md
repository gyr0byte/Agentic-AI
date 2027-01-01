# Agentic-AI-Learning

![Python](https://img.shields.io/badge/Python-3.12%2B-3776AB?style=flat-square&logo=python&logoColor=white)
![uv](https://img.shields.io/badge/Package_Manager-uv-DE5FE9?style=flat-square)
![LangChain](https://img.shields.io/badge/LangChain-In_Progress-EAB308?style=flat-square)
![LangGraph](https://img.shields.io/badge/LangGraph-Not_Started-1C3C3C?style=flat-square)
![RAG](https://img.shields.io/badge/RAG_%26_Vectorless_RAG-Not_Started-2B5B84?style=flat-square)
![Deep Agents](https://img.shields.io/badge/Deep_Agents-Not_Started-4B32C3?style=flat-square)
![Safety and Eval](https://img.shields.io/badge/Guardrails_%7C_Eval_%7C_Gateways-Not_Started-0F766E?style=flat-square)

An independent, hands-on engineering repository dedicated to learning and prototyping modern Agentic AI systems in Python. This workspace covers foundational LLM orchestration, stateful agent graphs, vector and vectorless retrieval architectures, long-horizon agent harnesses, runtime safety guardrails, automated evaluation, and LLM gateway infrastructure. 

> **Repository Status:** In progress (`01-langchain` started). Completed notebooks are tracked in the [Learning Roadmap and Progress Tracker](#learning-roadmap-and-progress-tracker).

## Table of Contents

- [Overview](#overview)
- [Learning Objectives](#learning-objectives)
- [Topics Covered](#topics-covered)
  - [LangChain](#langchain)
  - [LangGraph](#langgraph)
  - [Retrieval-Augmented Generation (RAG)](#retrieval-augmented-generation-rag)
  - [Vectorless RAG](#vectorless-rag)
  - [Deep Agents](#deep-agents)
  - [AI Guardrails](#ai-guardrails)
  - [LLM Evaluation](#llm-evaluation)
  - [LLM Gateways](#llm-gateways)
- [Technologies and Frameworks](#technologies-and-frameworks)
- [Learning Roadmap and Progress Tracker](#learning-roadmap-and-progress-tracker)
- [Getting Started](#getting-started)
- [Future Goals](#future-goals)

## Overview

`Agentic-AI-Learning` serves as a structured sandbox for studying how single-turn LLM calls evolve into reliable, observable, multi-step agentic architectures. Rather than focusing on isolated prompts, the curriculum is organized around end-to-end systems engineering: how agents reason over state, retrieve grounded context (both with and without vector embeddings), manage long-running tasks safely, validate inputs and outputs, and operate behind resilient inference gateways.

Each topic in the roadmap is planned as a focused, self-contained exploration backed by reproducible experiments and quantitative evaluations once implementation begins.

## Learning Objectives

- Build clean, composable LLM workflows using structured outputs, tool calling, and deterministic execution boundaries.
- Design stateful, cyclic, and multi-actor agent workflows with explicit state schemas, conditional routing, durable persistence, and human-in-the-loop checkpoints.
- Implement and compare classic embedding-based RAG pipelines against vectorless, structure-aware retrieval strategies.
- Architect long-horizon agent loops (Deep Agents) using task decomposition, hierarchical subagent isolation, context offloading, and progressive tool disclosure.
- Protect agentic applications with defense-in-depth AI guardrails covering schema validation, PII handling, prompt-injection defense, and policy enforcement.
- Measure retrieval quality, response groundedness, agent trajectory accuracy, latency, and token cost through repeatable LLM evaluation pipelines.
- Understand LLM gateway control planes for multi-provider routing, fallback handling, rate limiting, caching, and centralized telemetry.

## Topics Covered

### LangChain

Core abstractions and composition patterns for building model-agnostic LLM workflows:

- Chat model interfaces, message schemas, and system/developer prompt structuring
- Structured output generation and schema validation
- Tool definitions, function-calling loops, and error handling
- Runnable composition, streaming, batching, and asynchronous execution

Reference: [LangChain Documentation](https://docs.langchain.com/)

### LangGraph

Low-level stateful orchestration for cyclic, durable, and controllable agent architectures:

- Graph modeling with typed shared state, nodes, deterministic edges, and conditional routing
- Cyclic reasoning-and-acting loops and bounded iteration controls
- Durable execution via state checkpointing, thread persistence, and time-travel debugging
- Human-in-the-loop interrupts, state inspection/editing, and multi-agent topologies

Reference: [LangGraph & LangChain Documentation](https://docs.langchain.com/)

### Retrieval-Augmented Generation (RAG)

End-to-end architectures for grounding LLM responses in external knowledge bases:

- Document ingestion, parsing, and structure-preserving chunking strategies
- Dense embedding indexing, sparse lexical retrieval (BM25), and hybrid fusion search
- Query transformation, decomposition, and cross-encoder reranking
- Source attribution, citation verification, and failure-mode diagnostics

### Vectorless RAG

Retrieval pipelines that eliminate dense vector embeddings and vector databases in favor of structural and reasoning-driven navigation:

- Hierarchical document indexing (tables of contents, section trees, and metadata maps)
- Top-down, LLM-guided tree traversal and targeted section expansion
- Exact lexical/structured lookup for legal, financial, and specification-heavy corpora
- Architectural trade-offs vs. vector RAG: multi-hop accuracy, explainable retrieval paths, re-indexing overhead, and query-time token latency

### Deep Agents

Opinionated agent harness patterns built to sustain reliability across complex, multi-step, long-horizon tasks:

- Explicit task planning and iterative plan refinement
- Hierarchical orchestrator-subagent delegation to isolate specialized context windows
- Virtual filesystem and scratchpad offloading to mitigate context-window degradation
- Progressive skill/tool disclosure and long-term state persistence across extended runs

### AI Guardrails

Runtime validation and policy enforcement layers around models, prompts, and tool execution:

- Input guardrails: prompt-injection detection, jailbreak filtering, and topic boundary checks
- Output guardrails: schema adherence, toxicity/policy filtering, and hallucination checks
- Data protection: PII detection, redaction, and secret leakage prevention
- Execution safety: tool argument validation, allowlists, and approval gates for high-impact actions

### LLM Evaluation

Systematic, quantitative testing of non-deterministic language and agent systems:

- Golden evaluation dataset design and synthetic test case generation
- RAG evaluation metrics: context precision, context recall, faithfulness, and answer relevance
- LLM-as-a-judge rubrics, pairwise comparisons, and calibration against human labels
- Agent trajectory evaluation: tool-selection accuracy, step efficiency, latency, and cost tracking

### LLM Gateways

Centralized inference infrastructure sitting between applications and model providers:

- Unified API interfaces across local and hosted LLM providers
- Smart routing, automatic fallbacks, retries, and circuit breakers
- Rate limiting, token budget enforcement, and response/semantic caching
- Request logging, latency/cost attribution, and observability hooks

## Technologies and Frameworks

### Confirmed Repository Baseline

The following baseline configuration is currently present in [pyproject.toml](pyproject.toml) and [.python-version](.python-version):

| Component | Configuration | Purpose | Reference |
| :--- | :--- | :--- | :--- |
| **Python** | `>=3.12` (`.python-version`: `3.12`) | Primary implementation language | [Python 3.12 Docs](https://docs.python.org/3.12/) |
| **uv** | Unpackaged project (`pyproject.toml`, `requirements.txt`) | Dependency and environment management | [uv Docs](https://docs.astral.sh/uv/) |
| **Git** | Local repository initialized | Version control | [Git Docs](https://git-scm.com/docs) |

### Target Frameworks and Domain Areas (Planned)

> **Note:** Core learning dependencies are declared in [pyproject.toml](pyproject.toml) and [requirements.txt](requirements.txt). Optional module-specific tools (such as `pageindex`, `guardrails-ai`, and `deepeval`) remain commented in [requirements.txt](requirements.txt) for selective use as modules are implemented.

| Technology / Area | Role in Curriculum | Status | Reference |
| :--- | :--- | :--- | :--- |
| **LangChain** | Core LLM abstractions, structured outputs, and tool interfaces | In Progress | [LangChain Docs](https://docs.langchain.com/) / [API Reference](https://reference.langchain.com/) |
| **LangGraph** | Stateful agent graphs, persistence, and human-in-the-loop flows | Not Started | [LangChain & LangGraph Docs](https://docs.langchain.com/) |
| **RAG & Vectorless RAG** | Embedding/hybrid retrieval and structure-guided tree retrieval | Not Started | — |
| **Deep Agents** | Multi-step planning, subagent delegation, and context offloading | Not Started | — |
| **AI Guardrails** | Input/output filtering, PII protection, and policy enforcement | Not Started | — |
| **LLM Evaluation** | Automated retrieval, generation, and agent trajectory benchmarks | Not Started | — |
| **LLM Gateways** | Multi-provider routing, caching, rate limits, and observability | Not Started | — |

## Learning Roadmap and Progress Tracker

### Module Overview

| Module | Topic | Focus Areas | Status |
| :--- | :--- | :--- | :--- |
| **01** | LangChain | Prompting, structured outputs, runnables, tool calling | In Progress |
| **02** | LangGraph | State graphs, cycles, checkpointing, human-in-the-loop | Not Started |
| **03** | Retrieval-Augmented Generation (RAG) | Chunking, dense/hybrid retrieval, reranking, grounding | Not Started |
| **04** | Vectorless RAG | Hierarchical indexing, tree navigation, embedding-free search | Not Started |
| **05** | Deep Agents | Planning, subagent isolation, scratchpads, progressive tools | Not Started |
| **06** | AI Guardrails | Prompt defense, PII redaction, output validation, tool gates | Not Started |
| **07** | LLM Evaluation | Golden datasets, RAG metrics, LLM judges, trajectory evals | Not Started |
| **08** | LLM Gateways | Provider routing, fallbacks, caching, budgets, telemetry | Not Started |

### Progress Checklist

- [ ] **Module 01 — LangChain:** Model interfaces, structured outputs, tool binding, and composable runnables
  - [x] [1-langchainintro.ipynb](01-langchain/1-langchainintro.ipynb) — LangChain v1 introduction: environment setup (`python-dotenv`, Groq), custom tool definition, and invoking an agent with `create_agent`
  - [x] [2-modelintegration.ipynb](01-langchain/2-modelintegration.ipynb) — Model integration across Groq (`ChatGroq`), Google Gemini (`ChatGoogleGenerativeAI`), and Cohere (`ChatCohere`) via `init_chat_model`, plus `invoke`, `stream`, and `batch` execution
  - [x] [3-tools.ipynb](01-langchain/3-tools.ipynb) — Tool calling with `@tool`, binding tools via `bind_tools`, inspecting `tool_calls`, and running a manual tool execution loop
  - [x] [4-messages.ipynb](01-langchain/4-messages.ipynb) — Text prompts vs. structured message types (`SystemMessage`, `HumanMessage`, `AIMessage`, `ToolMessage`), message metadata, `usage_metadata`, conversation history, and manual tool-result continuation
- [ ] **Module 02 — LangGraph:** Stateful workflows, conditional edges, persistence, and human-in-the-loop controls
- [ ] **Module 03 — Retrieval-Augmented Generation (RAG):** Ingestion, chunking, hybrid retrieval, reranking, and citation grounding
- [ ] **Module 04 — Vectorless RAG:** Structural document trees, reasoning-based traversal, and vector vs. vectorless benchmarks
- [ ] **Module 05 — Deep Agents:** Task decomposition, subagent delegation, context offloading, and long-horizon execution
- [ ] **Module 06 — AI Guardrails:** Input/output policy enforcement, PII safeguards, and tool-call safety gates
- [ ] **Module 07 — LLM Evaluation:** Automated RAG/agent evaluation pipelines, regression checks, and cost/latency profiling
- [ ] **Module 08 — LLM Gateways:** Unified routing, fallback strategies, caching, rate limiting, and request observability

## Getting Started

### Current State

This repository currently contains the project metadata, dependency lockfile, configuration, and initial learning module work:

- [01-langchain/](01-langchain/) — Module 01 notebooks (completed: [1-langchainintro.ipynb](01-langchain/1-langchainintro.ipynb), [2-modelintegration.ipynb](01-langchain/2-modelintegration.ipynb), [3-tools.ipynb](01-langchain/3-tools.ipynb), [4-messages.ipynb](01-langchain/4-messages.ipynb))
- [folderstructure.txt](folderstructure.txt) — Planned repository directory layout (`01-langchain/` through `08-llm-gateways/`; only `01-langchain/` exists so far)
- [pyproject.toml](pyproject.toml) — Project metadata (`requires-python = ">=3.12"`) and resolved dependency list
- [uv.lock](uv.lock) — Locked dependency graph resolved by `uv`
- [requirements.txt](requirements.txt) — Module-grouped Python dependencies and optional package notes
- [.python-version](.python-version) — Pinned Python baseline (`3.12`)
- [README.md](README.md) — Project overview and learning roadmap
- [.gitignore](.gitignore) — Exclusions for virtual environments, credentials, caches, model weights, local databases, vector stores, and evaluation outputs

### Prerequisites

- **Python 3.12+** (matching [.python-version](.python-version))
- **Git** for version control
- **A local Python virtual environment** (`venv/` or `.venv/`, both ignored by [.gitignore](.gitignore))
- **API credentials** for selected LLM providers or local model runtimes (stored in ignored `.env` files rather than committed)

### Setup Notes

- Directory structure, environment configuration, and module implementation are managed manually as each topic is built.
- Sensitive credentials must be kept in `.env` or `.env.*` files (excluded via [.gitignore](.gitignore)); only sanitized templates such as `.env.example` or `.env.template` should be tracked in Git.
- Optional module-specific dependencies commented in [requirements.txt](requirements.txt) can be enabled or isolated per module as needed.

## Future Goals

- **End-to-End Capstone Architecture:** Combine LangGraph orchestration, hybrid/vectorless retrieval, runtime AI guardrails, and an LLM gateway into a cohesive reference system.
- **Comparative Benchmarks:** Document empirical trade-offs between traditional vector RAG and vectorless RAG across accuracy, latency, token cost, and explainability.
- **Automated Quality Gates:** Integrate repeatable LLM evaluation suites to catch prompt, retrieval, and tool-use regressions as workflows evolve.
- **Reusable Engineering Templates:** Distill proven agent, guardrail, and evaluation patterns into clean, modular Python blueprints for future projects.
