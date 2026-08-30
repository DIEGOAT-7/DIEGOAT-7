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
%%{init: {'theme':'base','themeVariables':{'fontFamily':'ui-sans-serif, -apple-system, BlinkMacSystemFont, Segoe UI, sans-serif','fontSize':'13px','lineColor':'#3f4756'}}}%%
flowchart TB
    ME("<b>Diego Ortiz</b><br/><i>AI Software Engineer · FDE</i>")

    subgraph PROD ["&nbsp;&nbsp;PRODUCTION&nbsp;&nbsp;"]
    direction LR
        CRM("<b>CRM_ai</b><br/>multi-brand CRM<br/><i>100% local AI</i>")
        WEB("<b>Client web</b><br/>Astro · headless WP<br/><i>2 sites live</i>")
        AGT("<b>Agents Lab</b><br/>multi-agent system<br/><i>private</i>")
    end

    subgraph LABS ["&nbsp;&nbsp;LABS&nbsp;&nbsp;"]
    direction LR
        ONT("<b>palantir_lab</b><br/>ontology · graphs<br/><i>GraphRAG</i>")
        SYS("<b>anduril_lab</b><br/>Rust · autonomy<br/><i>edge AI</i>")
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
| **Backend** | ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![gRPC](https://img.shields.io/badge/gRPC-244C5A?style=flat-square&logo=grpc&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white) |
| **Frontend** | ![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![Astro](https://img.shields.io/badge/Astro-BC52EE?style=flat-square&logo=astro&logoColor=white) ![Tailwind](https://img.shields.io/badge/Tailwind-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white) |
| **Infra & Data** | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black) ![Airflow](https://img.shields.io/badge/Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white) ![Polars](https://img.shields.io/badge/Polars-CD792C?style=flat-square&logo=polars&logoColor=white) ![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white) |

---

<div align="center">

[![Email](https://img.shields.io/badge/diegoortizare@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:diegoortizare@gmail.com)

</div>
