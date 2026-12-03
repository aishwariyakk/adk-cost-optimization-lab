# Code Assistant Agent — Cost & Quality Optimization (ADK)

![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![Agent Development Kit (ADK)](https://img.shields.io/badge/Agent_Development_Kit_(ADK)-2.3.0-0F9D58?style=flat-square&logo=google&logoColor=white)
![Gemini 3](https://img.shields.io/badge/Gemini_3-Pro_%7C_Flash_%7C_Flash--Lite-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![Agent Search](https://img.shields.io/badge/Agent_Search-Discovery_Engine-F4B400?style=flat-square&logo=googlecloud&logoColor=black)
![Python 3](https://img.shields.io/badge/Python-3.12-3776AB?style=flat-square&logo=python&logoColor=white)

An enterprise cost-engineering and quality-assurance study for a multi-agent developer assistant built on Google's **Agent Development Kit (ADK)** (`L400-APEX008`). Using event-level token telemetry and LLM-as-a-Judge evaluation, this project reduces average cost per query by **58.6%** (`$0.0274` to `$0.0114`) while sustaining **0.9844** reference-anchored answer quality on held-out queries.

---

## Problem & Solution Overview

- **The Multi-Agent Fan-Out Problem:** A single developer question triggers repeated Coordinator planning/synthesis turns, parallel sub-agent tool invocations (`DocsAgent` and `CommunityAgent`), retrieval charges, and thousands of hidden reasoning (`thought`) tokens billed at premium output token rates—driving unoptimized queries to **`$0.0274` per answer**.
- **The Optimization Strategy:** By instrumenting every model, embedding, and search event in a granular `UsageLedger` and scoring every change with the Gen AI Evaluation Service, we systematically apply **model tiering** (right-sizing the Coordinator to `gemini-3.5-flash` and sub-agents to `gemini-3.1-flash-lite`), **context & semantic caching**, and **reasoning/retrieval tuning** (`thinking_level="LOW"`, `top_k=3`)—cutting per-query spend well below the `$0.0135` production budget without breaching the `0.90` quality floor.

---

## High-Level Architecture Snapshot

```mermaid
graph LR
    Dev["Developer Query"] --> Coord["Coordinator Agent (gemini-3.5-flash)"]
    Coord <-->|"AgentTool"| Docs["DocsAgent (gemini-3.1-flash-lite)"]
    Coord <-->|"AgentTool"| Comm["CommunityAgent (gemini-3.1-flash-lite)"]
    Docs <-->|"vais_query"| VAIS["Managed Agent Search (Discovery Engine)"]
    Comm <-->|"gemini-embedding-001"| Vec["Local Vector Store (ChromaDB)"]
    Coord -.->|"Token & Tool Telemetry"| Ledger["Usage Ledger & Cost Model"]
    Docs -.->|"Token & Tool Telemetry"| Ledger
    Comm -.->|"Token & Tool Telemetry"| Ledger
    Coord ==>|"Cited Synthesis"| Judge["LLM Judge (Gen AI Evaluation)"]
```

---

## Optimization Results Summary

Metrics extracted from executed lab runs in `code_assistant_cost_optimization.ipynb` and the graded held-out submission in `final_metrics.json`:

| Dimension | Baseline Configuration (Part 1) | Optimized Configuration (Part 6 Held-Out) | Production Target |
| :--- | :--- | :--- | :--- |
| **Coordinator Model** | `gemini-3.1-pro-preview` | `gemini-3.5-flash` | Pro or Flash (No Flash-Lite) |
| **Sub-Agent Models (`Docs` / `Community`)** | `gemini-3.5-flash` / `gemini-3.5-flash` | `gemini-3.1-flash-lite` / `gemini-3.1-flash-lite` | Unrestricted |
| **Embedding Model** | `gemini-embedding-001` | `gemini-embedding-001` | `gemini-embedding-001` |
| **Coordinator Thinking Level** | `HIGH` | `LOW` | Tunable (`MINIMAL`–`HIGH`) |
| **Retrieval Breadth (`top_k`)** | `3` | `3` | Tunable (`1`–`5`) |
| **Average Cost per Query (USD)** | `$0.0274` (`$0.027421`) | **`$0.0114` (`$0.011360`) (-58.6%)** | **`<= $0.0135`** (`PASS`) |
| **Average Quality Score (`[0, 1]`)** | `1.0000` | **`0.9844`** | **`>= 0.90`** (`PASS`) |

---

## Repository Structure & Navigation

```text
adk-cost-optimization-lab/
├── README.md                                 # Executive summary & headline optimization metrics
├── ARCHITECTURE.md                           # Deep-dive HLD, Mermaid workflows, trade-offs & lab guide
├── code_assistant_cost_optimization.ipynb    # Executed L400-APEX008 notebook with full telemetry & scorecard
├── final_metrics.json                        # Verified Part 6 held-out challenge submission artifact
├── code_assistant/                           # Modular ADK multi-agent, retrieval, ledger & eval package
│   ├── __init__.py
│   ├── agents.py                             # Coordinator, DocsAgent, CommunityAgent & callback wiring
│   ├── ledger.py                             # Event-level UsageLedger & per-query/per-agent aggregation
│   ├── quality.py                            # Gen AI Evaluation Service wrapper & 1-5 correctness rubric
│   ├── retrieval.py                          # Vertex AI embeddings & ChromaDB lookup tool builder
│   ├── vais.py                               # Managed Agent Search (Discovery Engine) provisioning & search
│   ├── display.py                            # HTML metric & PASS/FAIL verdict cards for JupyterLab
│   └── data.py                               # JSONL corpus and dataset loader
└── assets/                                   # Retrieval corpora & reference-anchored evaluation sets
    ├── docs.jsonl                            # 20 official-style Python error documentation entries
    ├── stackoverflow.jsonl                   # 20 community Q&A discussions indexed into ChromaDB
    ├── eval_dataset.jsonl                    # 15-query development set for Parts 1-5 lever analysis
    └── eval_holdout.jsonl                    # 16-query held-out evaluation set for Part 6 grading
```

> **Deep-Dive Documentation:** See **[ARCHITECTURE.md](./ARCHITECTURE.md)** for the complete High-Level Design (HLD), sequence and grading pipeline diagrams, lever-by-lever token economics, and the step-by-step `L400-APEX008` execution guide.
