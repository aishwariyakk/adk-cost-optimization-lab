# System Architecture, Cost-Quality Engineering & Lab Guide (`L400-APEX008`)

This document provides the comprehensive engineering specification, end-to-end telemetry workflows, empirical optimization analysis, and step-by-step execution guide for the **Code Assistant Agent — Cost/Token Estimation, Analysis, and Optimization Challenge Lab (`L400-APEX008`)**.

---

## 1. System Architecture & High-Level Design (HLD)

The **Code Assistant Agent** is a hierarchical Retrieval-Augmented Generation (RAG) system implemented with the **Google Agent Development Kit (ADK)** (`google-adk==2.3.0`) on the Gemini Enterprise Agent Platform (`global` endpoint). Rather than transferring conversation ownership away via one-way sub-agent handoffs, the orchestrator wraps specialized domain agents inside `AgentTool(...)` interfaces so control always returns to the **Coordinator** for grounded, source-attributed synthesis.

```mermaid
flowchart TB
    subgraph ClientLayer["Execution & Runner Layer"]
        User["Developer Query (Error / How-To)"]
        Runner["ADK InMemoryRunner (Session & Event Loop)"]
    end

    subgraph AgentTopology["ADK Multi-Agent Topology (code_assistant/agents.py)"]
        Coord["Coordinator Agent (gemini-3.5-flash | Thinking: LOW | Cap: 3,072)"]
        Docs["DocsAgent via AgentTool (gemini-3.1-flash-lite | Cap: 2,048)"]
        Comm["CommunityAgent via AgentTool (gemini-3.1-flash-lite | Cap: 2,048)"]
    end

    subgraph RetrievalLayer["Heterogeneous Grounding Backends"]
        VAIS["Managed Agent Search (code_assistant-docs / code_assistant-docs-engine)"]
        Embed["Vertex AI Embeddings (gemini-embedding-001)"]
        Chroma["In-Memory ChromaDB Vector Store (assets/stackoverflow.jsonl)"]
    end

    subgraph ObservabilityLayer["Cost Telemetry & Quality Assurance"]
        Ledger["UsageLedger + cost_of() Contract (Tokens + vais_query + embed_tokens)"]
        Eval["Gen AI Evaluation Service (LLM Judge PointwiseMetric 1-5 -> 0..1)"]
    end

    User --> Runner --> Coord
    Coord <-->|"AgentTool Call"| Docs
    Coord <-->|"AgentTool Call"| Comm
    Docs <-->|"docsagent_lookup (top_k=3)"| VAIS
    Comm <-->|"Query Vectorization"| Embed
    Comm <-->|"communityagent_lookup (top_k=3)"| Chroma
    Coord -.->|"after_model_callback"| Ledger
    Docs -.->|"after_model_callback + vais_query"| Ledger
    Comm -.->|"after_model_callback + embed_tokens"| Ledger
    Coord ==>|"Synthesized Cited Answer"| Eval
```

### 1.1 Component Breakdown

#### Coordinator Agent (`gemini-3.5-flash`)
- **Role & Responsibilities:** Receives raw developer coding questions or stack traces, decomposes multi-part problems, invokes `DocsAgent` and/or `CommunityAgent` selectively (`"Call a tool only when it helps"`), and synthesizes a single concise response that explicitly cites whether claims originate from **official documentation** or **community discussions**.
- **Generation Safety Ceiling:** Configured with `COORDINATOR_MAX_OUTPUT = 3072` (`max_output_tokens`), which jointly bounds `thought_tokens + output_tokens`. This prevents rare runaway generation loops (observed reaching ~65k tokens or `~$0.59` in unbounded Flash calls) while leaving ample headroom for normal synthesis (`850–1,500` total tokens).
- **Why `gemini-3.1-flash-lite` Is Disqualified for Orchestration:** Empirical testing in **Lever 1b** demonstrates that pairing a compact budget model with multi-agent tool routing and high reasoning requirements produces extreme cost and quality instability:
  - During calibration, `gemini-3.1-flash-lite` as Coordinator swung wildly between **`$0.007` and `$0.048` per query** (nearly 2x baseline cost on bad runs).
  - In the recorded notebook run, `gemini-3.1-flash-lite` burned **13,627 `thought_tokens`** across 15 queries (2.7x more reasoning tokens than `gemini-3.5-flash`) while dropping quality from `1.0000` to `0.9333` (`-0.07`), alongside heightened risk of malformed tool calls and broken citation synthesis. Consequently, Part 6 enforces an explicit `assert` requiring either `gemini-3.1-pro-preview` or `gemini-3.5-flash` in the Coordinator seat.

#### DocsAgent (`gemini-3.1-flash-lite`)
- **Role & Grounding:** Answers strictly from authoritative engineering notes and runbooks (`assets/docs.jsonl`, 20 synthetic Python error guides) via the `docsagent_lookup` `FunctionTool`.
- **Managed Agent Search Backend (`code_assistant/vais.py`):** Backed by **Agent Search** (Google Cloud Discovery Engine `v1` API) in the `global` location:
  - **Data Store ID:** `code_assistant-docs` (`IndustryVertical.GENERIC`, `SolutionType.SOLUTION_TYPE_SEARCH`, `ContentConfig.NO_CONTENT`, populated inline via `ImportDocumentsRequest` with `INCREMENTAL` reconciliation).
  - **Search Engine ID:** `code_assistant-docs-engine` (`SearchTier.SEARCH_TIER_STANDARD`).
  - **Idempotent Provisioning:** `vais.ensure(...)` probes `servingConfigs/default_search` first; if searchable, it reuses the existing engine in seconds, otherwise it provisions both resources and polls `wait_until_searchable(...)` until indexing completes.
- **Sub-Agent Tiering Advantage:** Because `DocsAgent` performs narrow, single-tool extractive summarization under `SUBAGENT_MAX_OUTPUT = 2048` and bills **zero `thought_tokens`**, tiering it from `gemini-3.5-flash` down to `gemini-3.1-flash-lite` slashes its LLM token cost by **6x** without degrading retrieval fidelity.

#### CommunityAgent (`gemini-3.1-flash-lite`)
- **Role & Grounding:** Summarizes accepted community workarounds from prior Stack Overflow discussions (`assets/stackoverflow.jsonl`, 20 curated Q&A threads) via the `communityagent_lookup` `FunctionTool`.
- **Local Vector Store Backend (`code_assistant/retrieval.py`):** Uses an ephemeral in-memory **ChromaDB** collection (`community`) built once during setup (`query_id="__index__"`, excluded from per-query averages).
- **Embedding Pipeline:** Both corpus indexing and live query lookups call Vertex AI `gemini-embedding-001` via `google-genai` with automatic exponential-backoff retries (`HttpRetryOptions`), recording exact `statistics.token_count` into `embed_tokens`.

#### Usage Ledger & Cost Model (`code_assistant/ledger.py`)
- **Event-Level Attribution:** Every ADK agent attaches an `after_model_callback` (`_model_cb`) that inspects `llm_response.usage_metadata` after every LLM turn. Because `prompt_token_count` in the Gemini API includes cached tokens, the callback splits input buckets disjointly so no token is double-billed:
  - `input_tokens = max(0, prompt_token_count - cached_content_token_count)`
  - `cached_tokens = cached_content_token_count`
  - `output_tokens = candidates_token_count`
  - `thought_tokens = thoughts_token_count` (billed at the model's **output** rate)
- **Two-Call Tool Pattern:** Whenever an agent invokes a tool, ADK executes **two** model calls—Call 1 to emit the function/agent tool call, and Call 2 to read the tool output and generate its response. A full query consulting both sub-agents therefore produces **8 ledger events**: 2 Coordinator model calls, 2 DocsAgent model calls + 1 `vais_query` retrieval event, and 2 CommunityAgent model calls + 1 `embedding` event.
- **Published Cost Contract (July 2026 List Rates, `global`, `<=200k` context):**

| Resource / Model ID | Uncached Input | Cached Input | Output & Thought Tokens | Unit / Service Charge |
| :--- | :---: | :---: | :---: | :--- |
| `gemini-3.1-pro-preview` | `$2.00 / 1M` | `$0.20 / 1M` | `$12.00 / 1M` | LLM Generation & Reasoning |
| `gemini-3.5-flash` | `$1.50 / 1M` | `$0.15 / 1M` | `$9.00 / 1M` | LLM Generation & Reasoning |
| `gemini-3.1-flash-lite` | `$0.25 / 1M` | `$0.025 / 1M` | `$1.50 / 1M` | LLM Generation & Reasoning |
| `gemini-embedding-001` | `$0.15 / 1M` | — | — | Per embedded input token |
| `vais_query` (Agent Search) | — | — | — | `$1.50 / 1K` queries (`$0.0015`/lookup) |

#### Evaluation Harness (`code_assistant/quality.py`)
- **Reference-Anchored LLM-as-a-Judge:** Uses the Vertex AI **Gen AI Evaluation Service** (`vertexai.evaluation.EvalTask` + `PointwiseMetric`) with a custom `PointwiseMetricPromptTemplate` (`question_answering_correctness`) that evaluates `{prompt}`, `{response}`, and `{reference}` across two strict criteria:
  1. **Correctness:** Technical claims and recommended fixes agree with the reference answer without contradiction.
  2. **Completeness:** Covers all essential points of the reference answer, addressing every sub-question in multi-part prompts.
- **Normalization & Separation of Concerns:** Raw integer autorater scores (`1` = Wrong to `5` = Fully correct and complete) are linearly normalized to `[0, 1]` via `(mean_score - 1) / 4`. Judge API calls are intentionally isolated from `UsageLedger` so evaluation overhead never contaminates production agent cost telemetry.
- **Split Datasets:** Parts 1–5 iterate on the 15-query development set (`assets/eval_dataset.jsonl`), whereas Part 6 grades strictly on the unseen 16-query held-out set (`assets/eval_holdout.jsonl`) against `BUDGET = $0.0135` and `QUALITY_FLOOR = 0.90`.

---

## 2. End-to-End Workflows

### 2.1 Workflow 1 — Multi-Agent Query & Telemetry Sequence

The sequence below traces a single developer question through `answer_query(...)`, showing every model turn, retrieval lookup, and `UsageLedger` billing record.

```mermaid
sequenceDiagram
    autonumber
    actor Dev as Developer
    participant Runner as InMemoryRunner
    participant Coord as Coordinator (gemini-3.5-flash)
    participant Docs as DocsAgent (gemini-3.1-flash-lite)
    participant VAIS as Agent Search (code_assistant-docs-engine)
    participant Comm as CommunityAgent (gemini-3.1-flash-lite)
    participant Vec as Vertex Embedding + ChromaDB
    participant Ledger as UsageLedger

    Dev->>Runner: Submit coding error / question (query_id)
    Runner->>Coord: Turn 1 — Plan grounding strategy (thinking_level="LOW")
    Coord-->>Ledger: after_model_callback (input, thought, output tokens)

    par AgentTool: Official Docs Grounding
        Coord->>Docs: Invoke AgentTool(DocsAgent)
        Docs-->>Ledger: Call 1 — Tool selection tokens
        Docs->>VAIS: docsagent_lookup(query, top_k=3)
        VAIS-->>Ledger: Record retrieval (1 vais_query = $0.0015)
        VAIS-->>Docs: Top-3 official doc snippets
        Docs-->>Ledger: Call 2 — Grounded summary tokens
        Docs-->>Coord: Concise official docs summary
    and AgentTool: Community Grounding
        Coord->>Comm: Invoke AgentTool(CommunityAgent)
        Comm-->>Ledger: Call 1 — Tool selection tokens
        Comm->>Vec: communityagent_lookup(query, top_k=3)
        Vec-->>Ledger: Record embedding (embed_tokens @ $0.15/1M)
        Vec-->>Comm: Top-3 Stack Overflow Q&A matches
        Comm-->>Ledger: Call 2 — Grounded summary tokens
        Comm-->>Coord: Concise community workaround summary
    end

    Coord->>Coord: Turn 2 — Synthesize unified cited answer
    Coord-->>Ledger: after_model_callback (input, thought, output tokens)
    Coord-->>Runner: Final cited answer text
    Runner-->>Dev: Return response + aggregated query cost
```

### 2.2 Workflow 2 — Cost-Quality Optimization & Grading Pipeline

The flowchart below maps the experimental progression across Parts 0–6 of `code_assistant_cost_optimization.ipynb`, culminating in the automated validation gates and Cloud Storage artifact submission.

```mermaid
flowchart TD
    Start(["Part 0: Provision Agent Search & ChromaDB + UsageLedger"]) --> Base

    Base["Part 1 — Baseline (Pro @ HIGH, Flash Sub-Agents): $0.0274/query | Quality 1.00"] --> L1A

    L1A["Part 2 — Lever 1a (Coordinator -> Flash @ HIGH): $0.0191/query (-30%) | Quality 0.98"] --> L1B

    L1B["Part 2 — Lever 1b Trap (Coordinator -> Flash-Lite @ HIGH): Volatile Cost | Quality 0.93"] --> L2

    L2["Part 3 & 5 — Lever 2 Caching: -90% Input Prefix Cost (>=4,096 tok) + Semantic Cache"] --> L3A

    L3A["Part 4 — Lever 3a (Flash Coordinator @ LOW Thinking): $0.0127/query (-54%) | Quality 1.00"] --> L3B

    L3B["Part 4 — Lever 3b (Flash @ LOW + top_k=2): $0.0128/query (-53%) | Quality 1.00"] --> P6Config

    P6Config["Part 6 — Final Config (Coord: Flash @ LOW | Sub-Agents: Flash-Lite | top_k=3)"] --> AssertGate

    AssertGate{"Pre-Flight Assert Gates (Knobs Set, Coord != Flash-Lite, Valid Embedding)"}
    AssertGate -->|"Fail"| FixKnobs["Adjust MY_MODELS / MY_THINKING / MY_TOPK"] --> P6Config
    AssertGate -->|"Pass"| HoldoutRun["Evaluate on 16 Unseen Held-Out Queries (assets/eval_holdout.jsonl)"]

    HoldoutRun --> CheckPass{"check_challenge_pass(): cost <= $0.0135 AND quality >= 0.90?"}
    CheckPass -->|"FAIL"| FixKnobs
    CheckPass -->|"PASS ($0.0114 | 0.9844)"| Export["Export final_metrics.json to gs://PROJECT_ID-metrics-result/results/"]
```

---

## 3. Optimization Levers & Engineering Trade-Offs

### 3.1 Empirical Progression Across All Measured Configurations

| Stage / Configuration | Dataset | Coordinator (`Thinking`) | Sub-Agents (`Docs` / `Community`) | `top_k` | Cost / Query | vs. Baseline | Quality Score |
| :--- | :---: | :--- | :--- | :---: | :---: | :---: | :---: |
| **Part 1: Baseline** | 15 Dev | `gemini-3.1-pro-preview` (`HIGH`) | `gemini-3.5-flash` | `3` | `$0.027421` | `+0%` | `1.0000` |
| **Part 2: Lever 1a** | 15 Dev | `gemini-3.5-flash` (`HIGH`) | `gemini-3.5-flash` | `3` | `$0.019139` | `-30%` | `0.9833` |
| **Part 2: Lever 1b (Trap)** | 15 Dev | `gemini-3.1-flash-lite` (`HIGH`) | `gemini-3.5-flash` | `3` | `$0.010542` | `-62%` | `0.9333` |
| **Part 4: Lever 3a** | 15 Dev | `gemini-3.5-flash` (`LOW`) | `gemini-3.5-flash` | `3` | `$0.012656` | `-54%` | `1.0000` |
| **Part 4: Lever 3b** | 15 Dev | `gemini-3.5-flash` (`LOW`) | `gemini-3.5-flash` | `2` | `$0.012836` | `-53%` | `1.0000` |
| **Part 6: Final Challenge** | **16 Held-Out** | **`gemini-3.5-flash` (`LOW`)** | **`gemini-3.1-flash-lite`** | **`3`** | **`$0.011360`** | **`-58.6%`** | **`0.9844`** |

### 3.2 Deep-Dive Lever Analysis

#### Lever 1 — Asymmetric Model Tiering
- **Coordinator (`gemini-3.1-pro-preview` -> `gemini-3.5-flash`):** Moving down one tier at fixed `HIGH` thinking cut query cost by **30%** (`$0.0274 -> $0.0191`) with virtually indistinguishable quality (`0.9833` vs. `1.0000`). Flash delivers a double dividend: lower per-token rates (`$1.50/$9.00` vs. `$2.00/$12.00`) **and** leaner reasoning traces.
- **Why Sub-Agent Tiering (`gemini-3.5-flash` -> `gemini-3.1-flash-lite`) Unlocks Part 6:** In Lever 3a (`$0.0127/query` on the dev set), sub-agents running on `gemini-3.5-flash` accounted for **`$0.0926`** (`48.8%`) of the `$0.1898` total dataset bill (`$0.0588` CommunityAgent + `$0.0337` DocsAgent). Because sub-agents execute deterministic single-tool lookups and concise extraction rather than multi-tool planning, moving both sub-agents to `gemini-3.1-flash-lite` (`$0.25/$1.50` per 1M) drops their LLM generation spend by **>80%** and eliminates sub-agent `thought_tokens` (`0` thought tokens billed across all 16 held-out queries), pushing held-out cost down to **`$0.01136/query`** with comfortable headroom below `$0.0135`.
- **Key Lesson on Token Volume vs. Unit Rate:** Per-token price does not equal per-query cost. Calibration showed `gemini-3-flash-preview` had 3x lower unit rates than `gemini-3.5-flash` yet cost roughly the same per query because it emitted ~3x as many tokens, while `gemini-3.1-flash-lite` at `HIGH` thinking exhibited severe run-to-run volatility (`$0.007–$0.048/query`).

#### Lever 2 — Context Caching & Semantic Response Caching
- **Explicit Context Caching (`client.caches.create`):** Bills repeated static prefixes at **10% of the standard input rate** (`$0.15/1M` vs. `$1.50/1M` on `gemini-3.5-flash`). Tested on an 8,409-token prompt (`8,402` cached tokens), input cost dropped **90%** (`$0.012613 -> $0.001271`).
  - *Engineering Caveat:* Gemini 3 explicit caches require a minimum **4,096-token** stable prefix. Because Code Assistant Agent's concise system instruction is ~150 tokens, explicit context caching does not apply directly to this agent's prompt—it pays off when agents carry large static manuals, schemas, or long multi-turn trajectories. Note also that Gemini performs implicit prefix caching automatically, so accurate A/B accounting must compute uncached baseline cost arithmetically from `prompt_token_count` rather than assuming a second live API call is uncached.
- **Semantic Response Caching (`SemanticCache`):** Embeds incoming questions with `gemini-embedding-001` (`$0.15/1M` tokens) and checks cosine similarity (`threshold=0.85`) against previously answered queries. Paraphrased repeat queries (e.g., `"fixing a KeyError when reading a dict"`) return cached answers for the price of a single 9-token embedding (`~$0.00000135`), roughly **four orders of magnitude cheaper** than a `$0.0114` multi-agent execution.

#### Lever 3 — Reasoning Effort, Retrieval Breadth & Output Ceilings
- **Reasoning Effort (`MY_THINKING = "LOW"`):** Because Gemini bills `thought_tokens` at the **output** token rate (`$9.00/1M` on `gemini-3.5-flash`), dialing Coordinator thinking from `HIGH` to `LOW` collapsed Coordinator `thought_tokens` on the 15-query set from **`5,045` down to `2,145` (`-57.5%`)**, cutting total query cost from `$0.0191` to `$0.0127` (`-33.5%` incremental, `-54%` vs. baseline) while achieving a `1.0000` quality score.
- **Retrieval Breadth (`MY_TOPK = 3` within `1..5`):** `top_k` controls how many documents/posts each lookup injects into sub-agent `input_tokens`. Lowering `top_k` from `3` to `2` in Lever 3b yielded negligible savings (`$0.0128` vs. `$0.0127`) because input tokens are already inexpensive (especially at Flash-Lite's `$0.25/1M` rate) and neither the flat `$0.0015` Agent Search query fee nor the query embedding fee scales with `top_k`. Keeping **`MY_TOPK = 3`** preserves richer grounding coverage for hard multi-part held-out questions (`0.9844` quality) at virtually zero extra cost (`< $0.0001/query`).
- **Output Token Ceiling (`MY_MAXOUT = None` -> `3,072` Safety Cap):** `max_output_tokens` governs `thought_tokens + output_tokens` from a shared pool where thinking tokens spend first. Setting an aggressive cap (e.g., `512`) starves and truncates the final synthesized answer whenever a complex multi-part query requires several hundred reasoning tokens, severely tanking the completeness rubric. Leaving `MY_MAXOUT = None` retains the package's `COORDINATOR_MAX_OUTPUT = 3,072` safety ceiling—protecting against runaway 65k-token bills without clipping legitimate answers.

### 3.3 Final Part 6 Configuration & Held-Out Cost Attribution

#### Winning Control Knobs
```python
MY_MODELS = {
    "coordinator": "gemini-3.5-flash",
    "docs":        "gemini-3.1-flash-lite",
    "community":   "gemini-3.1-flash-lite",
    "embedding":   "gemini-embedding-001",
}
MY_THINKING = "LOW"
MY_TOPK     = 3
MY_MAXOUT   = None   # Enforces COORDINATOR_MAX_OUTPUT = 3,072 safety ceiling
```

#### Held-Out Telemetry Breakdown (16 Queries in `assets/eval_holdout.jsonl`)

| Agent / Seat | Model Tier | `input_tokens` | `thought_tokens` | `output_tokens` | Retrieval / Embed Events | Total Cost (16 Queries) | Avg Cost / Query | Share of Spend |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Coordinator** | `gemini-3.5-flash` | `15,963` | `4,539` | `9,697` | — | `$0.15206850` | `$0.009504` | `83.7%` |
| **DocsAgent** | `gemini-3.1-flash-lite` | `4,145` | `0` | `3,487` | `12` `vais_query` (`$0.0180`) | `$0.02426675` | `$0.001517` | `13.3%` |
| **CommunityAgent** | `gemini-3.1-flash-lite` | `2,533` | `0` | `3,188` | `53` `embed_tokens` (`$0.000008`) | `$0.00542320` | `$0.000339` | `3.0%` |
| **Total / Portfolio** | **Hybrid Tiered** | **`22,641`** | **`4,539`** | **`16,372`** | **Managed + Local RAG** | **`$0.18175845`** | **`$0.011360`** | **`100.0%`** |

---

## 4. Step-by-Step Lab Execution Guide (`L400-APEX008`)

### Step 1: Launch JupyterLab on Agent Platform Workbench
1. Sign in to the Google Cloud Console using your temporary lab credentials in an Incognito window.
2. Navigate to **Agent Platform > Notebooks > Workbench** (or search for **Agent Platform Workbench** in the top search bar).
3. Locate the pre-provisioned **`generative-ai-jupyterlab`** instance and click **Open JupyterLab**.

### Step 2: Verify or Sync Workspace Files
1. In the JupyterLab File Browser (`/home/jupyter`), confirm the presence of:
   - `code_assistant_cost_optimization.ipynb`
   - `code_assistant/` (`__init__.py`, `agents.py`, `data.py`, `display.py`, `ledger.py`, `quality.py`, `retrieval.py`, `vais.py`)
   - `assets/` (`docs.jsonl`, `stackoverflow.jsonl`, `eval_dataset.jsonl`, `eval_holdout.jsonl`)
2. If any files are missing, open **File > New > Terminal** in JupyterLab and sync them from your lab bucket:
   ```bash
   gcloud storage cp --recursive "gs://<YOUR_PROJECT_ID>-bucket/*" ~/
   ```

### Step 3: Install Dependencies, Restart Kernel & Run Baseline / Lever Cells
1. Open `code_assistant_cost_optimization.ipynb` using the default **Python 3** kernel.
2. Execute the **Part 0** dependency installation cell:
   ```python
   %pip install -q google-adk==2.3.0 "google-cloud-aiplatform[evaluation]>=1.158.0" "google-genai>=2.10.0" "chromadb>=1.5.9" "google-cloud-discoveryengine>=0.20.0" pandas matplotlib
   ```
3. Run the **kernel-restart cell** immediately below it and wait for the kernel status indicator to return to `Idle` (skip both one-time setup cells on any subsequent re-runs).
4. Execute the project configuration, `PRICING` / `cost_of` contract, and `measure(...)` harness cells sequentially.

### Step 4: Provision Managed Agent Search Resources (Task 4 Objective)
1. Run the **Provision retrieval and assemble the agent** cell under Part 0:
   ```python
   VAIS_LOCATION, DS_ID, ENGINE_ID = "global", "code_assistant-docs", "code_assistant-docs-engine"
   DOCS_SC = vais.ensure(PROJECT, VAIS_LOCATION, DS_ID, ENGINE_ID, load_jsonl("assets/docs.jsonl"))
   ```
2. Wait ~2–4 minutes on first run while `vais.ensure(...)` creates the Discovery Engine data store (`code_assistant-docs`), imports the 20 official doc records inline, provisions the standard search engine (`code_assistant-docs-engine`), and verifies search readiness, followed by indexing the 20 Stack Overflow posts into ChromaDB.
3. Click **Check my progress** on **Task 4** in the lab panel, then run **Parts 1 through 5** in order to build the comparative cost-vs-quality scorecard across Baseline, Lever 1a/1b, Lever 2, Lever 3a/3b, and the Semantic Cache demo.

### Step 5: Complete Part 6 Final Challenge & Upload `final_metrics.json` (Task 5 Objective)
1. In **Part 6: Final challenge**, run the target definition cell (`BUDGET = 0.0135`, `QUALITY_FLOOR = 0.90`).
2. Populate the `[TODO: YOUR OPTIMIZATION]` block with the validated hybrid configuration:
   ```python
   MY_MODELS = {
       "coordinator": "gemini-3.5-flash",
       "docs":        "gemini-3.1-flash-lite",
       "community":   "gemini-3.1-flash-lite",
       "embedding":   "gemini-embedding-001",
   }
   MY_THINKING = "LOW"
   MY_TOPK     = 3
   MY_MAXOUT   = None
   ```
3. Run the challenge evaluation cell (~8 minutes across all 16 held-out queries) and confirm the green **`PASS`** banner (`<= $0.0135` per query and `>= 0.90` quality; if LLM judge variance lands within `0.01–0.02` below `0.90` while cost is well under budget, re-run the cell once).
4. Execute the final grading export cell (unmodified) to write `/home/jupyter/final_metrics.json` and upload it to `gs://<YOUR_PROJECT_ID>-metrics-result/results/final_metrics.json`:
   ```json
   {
     "cost_per_query": 0.011359903125,
     "quality": 0.9844,
     "budget": 0.0135,
     "quality_floor": 0.9,
     "passed": true
   }
   ```
5. Click **Check my progress** on **Task 5** to verify `100/100` lab completion.
