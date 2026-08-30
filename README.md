<div align="center">

# Diego Ortiz

### AI Software Engineer · Forward Deployed Engineer

**I build production systems that run their own AI — locally.**

<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
<img src="https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white" alt="Rust" />
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
<img src="https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white" alt="SQL" />

</div>

---

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'ui-sans-serif, -apple-system, BlinkMacSystemFont, Segoe UI, sans-serif','fontSize':'12px','lineColor':'#3f4756'},'flowchart':{'nodeSpacing':18,'rankSpacing':26,'padding':8}}}%%
flowchart TB
    ME("<b>Diego Ortiz</b><br/>AI Software Engineer · FDE")

    subgraph PROD ["PRODUCTION"]
    direction LR
        CRM("<b>CRM_ai</b><br/>100% local AI")
        WEB("<b>Client web</b><br/>Astro · headless WP")
        AGT("<b>Agents Lab</b><br/>private")
    end

    subgraph LABS ["LABS"]
    direction LR
        ONT("<b>palantir_lab</b><br/>ontology · graphs")
        SYS("<b>anduril_lab</b><br/>Rust · autonomy")
        DAT("<b>data engineering</b><br/>pipelines · SQL")
    end

    ME --> PROD
    ME --> LABS

    classDef root fill:#1e2330,stroke:#8b5cf6,stroke-width:2px,color:#f3f4f6
    classDef prod fill:#1a2420,stroke:#4ade80,stroke-width:1px,color:#e6f0ea
    classDef lab  fill:#1a1f2b,stroke:#60a5fa,stroke-width:1px,color:#e4ebf5
    class ME root
    class CRM,WEB,AGT prod
    class ONT,SYS,DAT lab
    style PROD fill:#12161f,stroke:#2b3444,stroke-width:1px,color:#4ade80
    style LABS fill:#12161f,stroke:#2b3444,stroke-width:1px,color:#60a5fa
```

---

## Production

**CRM_ai** — Multi-brand CRM, in production. **Zero external inference**: client data never
leaves the server. RAG plus extractive generation — it composes answers from retrieved
passages instead of inventing them.
`FastAPI` · `Next.js 14` · `PostgreSQL 16` · `ChromaDB`

| Model | Task | Params |
|---|---|---|
| ![e5](https://img.shields.io/badge/multilingual--e5--small-FFD21E?style=flat-square&logo=huggingface&logoColor=black) | Embeddings — RAG, intent, social triage | 118M |
| ![sent](https://img.shields.io/badge/robertuito--sentiment-FFD21E?style=flat-square&logo=huggingface&logoColor=black) | Hostility and queue priority | 108M |
| ![emo](https://img.shields.io/badge/robertuito--emotion-FFD21E?style=flat-square&logo=huggingface&logoColor=black) | Anger vs. disappointment — early churn signal | 108M |
| ![ner](https://img.shields.io/badge/bert--spanish--NER-FFD21E?style=flat-square&logo=huggingface&logoColor=black) | Entities and city from free text, with no form | 110M |
| ![qwen](https://img.shields.io/badge/Qwen2.5--3B-000000?style=flat-square&logo=ollama&logoColor=white) | Generation via Ollama — behind a flag, off by default | 3B |

All four on CPU, **1.98 GB RSS measured under load**. Spanish-first models on purpose:
`robertuito` is trained on Spanish social text, not translated reviews.
*Private — client data. Walkthrough on request.*

**Client web** — [fabricandoprincesas.com.co](https://fabricandoprincesas.com.co) ·
[gruposinergiaconsultores.com](https://gruposinergiaconsultores.com)
Astro + headless WordPress, fully static.

**Agents Lab** — Multi-agent system organized as company departments. Private, in progress.

## Labs

**`palantir_lab`** — Ontology, knowledge graphs, GraphRAG.
`Neo4j + GDS` · `pgvector` · `LlamaIndex`

**`anduril_lab`** — Rust, real-time autonomy, sensor fusion, edge AI. *Current focus.*
`tokio` · `gRPC/Protobuf` · `NATS` · `ONNX Runtime`

*Both private while in progress.* Public: [`data-engineering-lab`](https://github.com/DIEGOAT-7/data-engineering-lab) ·
[`pipelines_lab`](https://github.com/DIEGOAT-7/pipelines_lab) ·
[`sql_lab`](https://github.com/DIEGOAT-7/sql_lab) ·
[`agente-contable-ai`](https://github.com/DIEGOAT-7/agente-contable-ai)

## Stack

| | |
|---|---|
| **Local models** | ![e5](https://img.shields.io/badge/multilingual--e5-FFD21E?style=flat-square&logo=huggingface&logoColor=black) ![robertuito](https://img.shields.io/badge/robertuito-FFD21E?style=flat-square&logo=huggingface&logoColor=black) ![bert](https://img.shields.io/badge/bert--spanish--NER-FFD21E?style=flat-square&logo=huggingface&logoColor=black) ![minilm](https://img.shields.io/badge/all--MiniLM--L6--v2-FFD21E?style=flat-square&logo=huggingface&logoColor=black) ![qwen](https://img.shields.io/badge/Qwen2.5-000000?style=flat-square&logo=ollama&logoColor=white) |
| **Inference & retrieval** | ![Transformers](https://img.shields.io/badge/Transformers-FFD21E?style=flat-square&logo=huggingface&logoColor=black) ![sbert](https://img.shields.io/badge/sentence--transformers-FFD21E?style=flat-square&logo=huggingface&logoColor=black) ![ONNX](https://img.shields.io/badge/ONNX_Runtime-005CED?style=flat-square&logo=onnx&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch_CPU-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![Chroma](https://img.shields.io/badge/ChromaDB-6E44FF?style=flat-square) ![pgvector](https://img.shields.io/badge/pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Neo4j](https://img.shields.io/badge/Neo4j-4581C3?style=flat-square&logo=neo4j&logoColor=white) |
| **Backend** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Pydantic](https://img.shields.io/badge/Pydantic_v2-E92063?style=flat-square&logo=pydantic&logoColor=white) ![gRPC](https://img.shields.io/badge/gRPC-244C5A?style=flat-square&logo=grpc&logoColor=white) ![NATS](https://img.shields.io/badge/NATS-27AAE1?style=flat-square&logo=natsdotio&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white) |
| **Frontend** | ![Next.js](https://img.shields.io/badge/Next.js_14-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black) ![Astro](https://img.shields.io/badge/Astro-BC52EE?style=flat-square&logo=astro&logoColor=white) ![Tailwind](https://img.shields.io/badge/Tailwind_v4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white) ![GSAP](https://img.shields.io/badge/GSAP-88CE02?style=flat-square&logo=greensock&logoColor=black) ![WordPress](https://img.shields.io/badge/WordPress_headless-21759B?style=flat-square&logo=wordpress&logoColor=white) ![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white) ![Netlify](https://img.shields.io/badge/Netlify-00C7B7?style=flat-square&logo=netlify&logoColor=white) |
| **Data & Infra** | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black) ![Caddy](https://img.shields.io/badge/Caddy-1F88C0?style=flat-square&logo=caddy&logoColor=white) ![Airflow](https://img.shields.io/badge/Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white) ![Polars](https://img.shields.io/badge/Polars-CD792C?style=flat-square&logo=polars&logoColor=white) ![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=flat-square&logo=duckdb&logoColor=black) ![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white) ![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white) ![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white) ![Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) |

---

<div align="center">

[![Email](https://img.shields.io/badge/diegoortizare@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:diegoortizare@gmail.com)

</div>
