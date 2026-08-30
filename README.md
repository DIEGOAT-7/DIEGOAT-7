<div align="center">

# Diego Ortiz

### AI Software Engineer · Forward Deployed Engineer

**I build production systems that run their own AI — locally.**
Ontologies, knowledge graphs and specialized models embedded inside the system,
not called out to someone else's API.

<br />

<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
<img src="https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white" alt="Rust" />
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
<img src="https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white" alt="SQL" />

</div>

---

## What I Work On

I design and ship systems where the intelligence layer is part of the architecture — a
knowledge graph with a real ontology, a RAG pipeline with measured thresholds, a set of
small specialized models running on CPU next to the database.

The constraint I keep choosing on purpose: **the data does not leave the server.** Not as
ideology — because of data-protection law, because a recurring API bill is a system that
switches off when a card expires, and because a model that hallucinates an answer to a real
person is a real problem. That constraint forces better engineering, and it is the thread
running through everything below.

---

## The Map

Two tracks, deliberately kept separate: systems that run for real clients, and training
grounds where I take a domain apart before I need it.

```mermaid
flowchart TB
    ME["<b>Diego Ortiz</b><br/>AI Software Engineer · FDE"]

    ME --> PROD["<b>PRODUCTION</b><br/><i>shipped · running · maintained</i>"]
    ME --> LABS["<b>LABS</b><br/><i>training grounds · study</i>"]

    PROD --> CRM["<b>CRM_ai</b><br/>multi-brand CRM · 100% local AI<br/><i>in production</i>"]
    PROD --> WEB["<b>Client Web</b><br/>Astro · headless WordPress<br/><i>2 sites live</i>"]
    PROD --> AL["<b>Agents Lab</b><br/>agent system · private<br/><i>in progress</i>"]

    LABS --> ONT["<b>palantir_lab</b><br/>ontology · knowledge graphs<br/>GraphRAG"]
    LABS --> SYS["<b>anduril_lab</b><br/>Rust · real-time autonomy<br/>sensor fusion · edge AI"]
    LABS --> DATA["<b>Data Engineering</b><br/>pipelines · warehousing · SQL"]

    style ME fill:#0d1b2a,stroke:#5b8dc9,color:#fff
    style PROD fill:#0d3b2e,stroke:#2d9d78,color:#fff
    style LABS fill:#1e2a3d,stroke:#5b8dc9,color:#fff
    style CRM fill:#2d1e3d,stroke:#8b5cf6,color:#fff
    style ONT fill:#1e3a5f,stroke:#4a90d9,color:#fff
    style SYS fill:#3d2f1e,stroke:#d9a441,color:#fff
```

---

# Production

> Systems with users, uptime and consequences. Client repositories stay private —
> what is public is the engineering.

## CRM_ai — Multi-brand CRM with a 100% local AI layer

![Status](https://img.shields.io/badge/status-in_production-2d9d78?style=flat-square)
![AI](https://img.shields.io/badge/AI-100%25_local-8b5cf6?style=flat-square)
![Stack](https://img.shields.io/badge/FastAPI_·_Next.js_14_·_PostgreSQL_16-4169E1?style=flat-square)
![Tests](https://img.shields.io/badge/tests-1012-2d9d78?style=flat-square)

A CRM serving two brands of one client ecosystem off a single database — acquisition,
funnels, conversations, campaigns and measurement — with every AI capability running on the
same VPS as the application.

**The engineering problem.** Paid traffic lands on one brand; the volume product is sold by
the other. Neither Meta Business Suite nor any off-the-shelf CRM can measure the crossing
between them, because they measure each page separately. The whole data model is built to
answer that one question.

**The AI pipeline** — four small models, CPU only, **1.98 GB RSS measured under load**:

```mermaid
flowchart LR
    IN["📩 inbound<br/><i>WhatsApp · IG · email</i>"] --> ID["resolve<br/>identity"]
    ID --> CL["classify intent<br/><b>e5-small</b> + softmax vote"]
    CL --> G{"guards"}
    G -->|"low confidence ·<br/>sensitive · off-hours"| ESC["🙋 <b>escalate to a human</b><br/>+ copilot draft"]
    G -->|"resolves"| SQL["student record<br/><i>fresh from SQL</i>"]
    SQL --> RAG["<b>RAG</b> over Chroma<br/>brand filter + similarity floor"]
    RAG --> GEN["<b>extractive generation</b><br/><i>composes, never invents</i>"]
    GEN --> OUT["📤 reply + CRM actions"]

    style G fill:#5c3d00,stroke:#d9a441,color:#fff
    style ESC fill:#3d1e1e,stroke:#c65353,color:#fff
    style GEN fill:#2d1e3d,stroke:#8b5cf6,color:#fff
```

| Model | Task | Why this one |
|---|---|---|
| `multilingual-e5-small` | RAG · intent · triage | 118M, genuinely multilingual, `query:`/`passage:` prefixes |
| `robertuito-sentiment` | Sentiment | Trained on Spanish *social* text, not translated reviews |
| `robertuito-emotion` | Emotion | Separates anger from disappointment — early churn signal |
| `bert-spanish-cased-ner` | Entities | Pulls name and city out of a DM with no form |

**No generative model in that list, on purpose.** Generation is extractive: the reply is
composed from the passages RAG retrieved. `GenerationProvider` is a `Protocol` with two
implementations, so switching to a local Qwen2.5-3B is one environment variable the day the
VPS has spare RAM.

**How it is measured.** No model, exemplar or threshold change ships without running the
evaluation before and after and leaving both numbers in the commit. Golden set built from
real inbox cases; thresholds set by what being wrong actually costs — including **100%
recall on phishing**, because one false negative hands over the client's portfolio.

> **Private repository.** Client data and business logic. Architecture and results
> documented here; walkthrough available on request.

<br />

## Client Web

Side work, kept deliberately small — the sites are the deliverable, not the code.

| Project | Stack | Live |
|---|---|---|
| **Fabricando Princesas** — high-complexity plastic surgery, Cali | Astro 4 + TS strict · headless WordPress · GSAP/Lenis · Vercel | [fabricandoprincesas.com.co](https://fabricandoprincesas.com.co) |
| **Grupo Sinergia Consultores** — property-management firm | Astro 6 · Tailwind v4 · Netlify | [gruposinergiaconsultores.com](https://gruposinergiaconsultores.com) |

Both headless and fully static: WordPress edits content, one build-time request bakes it
into HTML. No runtime dependency on the CMS.

<br />

## Agents Lab — *private, in progress*

A system of specialized agents organized the way a company is: accounting, payroll,
inventory, billing, CRM, analytics — each its own service, coordinated over a shared
knowledge base. Not public yet.

What it has taught me, and what I bring out of it: multi-agent orchestration across
service boundaries, agent-facing domain modeling, Colombian regulatory domains
(DIAN e-invoicing, electronic payroll), and unified knowledge bases read as one system.

---

# Labs

> Training grounds. Production standards, no production users. Each one exists to take a
> domain apart before I need it in front of a client.

## Two Flagship Labs

Both are built the same way and to the same rule: **integrate through contracts, never
through databases.** One covers the intelligence layer, the other the operational layer —
knowing, and acting.

### `palantir_lab` — the intelligence layer

Ontology, knowledge graphs and semantic reasoning over complex data. Six progressive
foundation modules — TypeScript/OSDK, operational ontology, Neo4j + GDS, vector databases,
semantic layers, GraphRAG — feeding three portfolio domains: conflict intelligence over
OSINT and synthetic data, hospital supply chain, and AML / fraud detection.

`Neo4j 5 + GDS` · `ChromaDB / pgvector` · `LlamaIndex · LangGraph` · `Llama-3.1-8B` ·
`RoBERTa-BNE NER` · `Polars · DuckDB` · `FastAPI`

### `anduril_lab` — the operational layer

Real-time autonomy, sensor fusion and edge AI over distributed systems, on an entity-based
data model. Where `palantir_lab` is *knowing*, this is *acting* — under uncertainty, on the
edge, with degraded comms. **This is where Rust lives**, and it is my current focus.

`Rust 2021 · tokio · tonic · prost` · `Protobuf/gRPC` · `NATS mesh · CRDTs` ·
`ONNX Runtime · ByteTrack` · `Kalman/EKF · track fusion` · `Behavior trees · A*/RRT` ·
`Prometheus + Grafana`

> Both repositories are private while the work is in progress. Walkthrough available on request.

<br />

## Foundations

Earlier ground, still standing.

| Lab | What it covers |
|---|---|
| [`data-engineering-lab`](https://github.com/DIEGOAT-7/data-engineering-lab) | End-to-end pipelines with Airflow and Docker |
| [`pipelines_lab`](https://github.com/DIEGOAT-7/pipelines_lab) | Ingestion, transformation and orchestration patterns |
| [`sql_lab`](https://github.com/DIEGOAT-7/sql_lab) | SQL from a notebook — relational work next to Python |
| [`agente-contable-ai`](https://github.com/DIEGOAT-7/agente-contable-ai) | Accounting agent — the seed of Agents Lab |

Before these, a run of applied analytics and ML projects — churn prediction, A/B testing,
cohort and event analysis, an epidemiological early-warning system for dengue in Colombia
built on XGBoost and GitHub Actions. They are still on the profile; they are where the data
discipline came from.

---

## Stack

| Layer | Technologies |
|---|---|
| **Languages** | ![Python](https://img.shields.io/badge/Python_3.12-3776AB?style=flat-square&logo=python&logoColor=white) ![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white) |
| **Local AI** | ![Transformers](https://img.shields.io/badge/Transformers-FFD21E?style=flat-square&logo=huggingface&logoColor=black) ![sentence-transformers](https://img.shields.io/badge/sentence--transformers-FFD21E?style=flat-square&logo=huggingface&logoColor=black) ![ONNX](https://img.shields.io/badge/ONNX_Runtime-005CED?style=flat-square&logo=onnx&logoColor=white) ![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch_CPU-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) |
| **Retrieval & Graph** | ![Chroma](https://img.shields.io/badge/ChromaDB-6E44FF?style=flat-square) ![pgvector](https://img.shields.io/badge/pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Neo4j](https://img.shields.io/badge/Neo4j_+_GDS-4581C3?style=flat-square&logo=neo4j&logoColor=white) ![LlamaIndex](https://img.shields.io/badge/LlamaIndex-3D3D3D?style=flat-square) ![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white) |
| **Backend** | ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Pydantic](https://img.shields.io/badge/Pydantic_v2-E92063?style=flat-square&logo=pydantic&logoColor=white) ![gRPC](https://img.shields.io/badge/gRPC_·_Protobuf-244C5A?style=flat-square&logo=grpc&logoColor=white) ![NATS](https://img.shields.io/badge/NATS-27AAE1?style=flat-square&logo=natsdotio&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white) |
| **Frontend** | ![Next.js](https://img.shields.io/badge/Next.js_14-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![Astro](https://img.shields.io/badge/Astro-BC52EE?style=flat-square&logo=astro&logoColor=white) ![Tailwind](https://img.shields.io/badge/Tailwind_v4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white) ![deck.gl](https://img.shields.io/badge/MapLibre_·_deck.gl-295DAA?style=flat-square&logo=maplibre&logoColor=white) |
| **Data** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL_16-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Polars](https://img.shields.io/badge/Polars-CD792C?style=flat-square&logo=polars&logoColor=white) ![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=flat-square&logo=duckdb&logoColor=black) ![Airflow](https://img.shields.io/badge/Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white) ![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat-square&logo=dbt&logoColor=white) |
| **Infrastructure** | ![Docker](https://img.shields.io/badge/Docker_Compose-2496ED?style=flat-square&logo=docker&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black) ![Caddy](https://img.shields.io/badge/Caddy-1F88C0?style=flat-square&logo=caddy&logoColor=white) ![Prometheus](https://img.shields.io/badge/Prometheus_+_Grafana-E6522C?style=flat-square&logo=prometheus&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) |

---

<div align="center">

**Currently:** Rust and real-time autonomy in `anduril_lab` · scaling the local AI layer in production

[![Email](https://img.shields.io/badge/diegoortizare@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:diegoortizare@gmail.com)

</div>
