# Welcome to the Paladio Technical Wiki

> **100% Sovereign Travel Intelligence & Combinatorial Optimization Platform**  
> Sub-millisecond C++20 routing &bull; LangGraph multi-agent swarm &bull; Continuous 768-D semantic taste learning &bull; Zero cloud API dependencies.

---

## 🏛️ Macro Architecture Overview

Paladio bridges the gap between **conversational generative AI** and **provable mathematical optimization**. Large Language Models handle unstructured intent extraction, while compiled C++20 algorithms perform exact routing and scheduling under hard temporal and budgetary constraints.

```mermaid
graph TD
    User(["Traveler / Client"]) <-->|WebSocket & REST| FE["Next.js 15 Frontend + Radar Telemetry"]
    FE <-->|FastAPI Gateway| SWARM["LangGraph Multi-Agent Swarm"]
    
    subgraph SwarmCore ["LangGraph Multi-Agent Engine"]
        PA["Prompt Analyzer Agent"] --> KG["POI Discovery & Vector RAG"]
        KG --> ML["Continuous Taste Engine (EMA 768-D)"]
        ML --> CORE["C++20 Combinatorial Solver (paladio-core)"]
    end
    
    subgraph Storage ["Sovereign Data Storage"]
        PG[("PostgreSQL 16 + pgvector")]
        RD[("Redis State Store")]
    end
    
    KG <--> PG
    SWARM <--> RD
    CORE -->|Deterministic Itinerary| FE
```

---

## 🧭 Diátaxis Documentation Navigator

All Paladio documentation is categorized according to the **Diátaxis framework**:

| Quadrant | Focus | Key Topics |
| :--- | :--- | :--- |
| **🚀 [Tutorials](Quickstart-with-Docker)** | *Learning-oriented* | • [[Quickstart with Docker|Quickstart-with-Docker]]<br>• [[First Autonomous Swarm Trip|First-Autonomous-Swarm-Trip]] |
| **🛠️ [How-To Guides](Run-Offline-Swarm)** | *Problem-oriented* | • [[Run Offline Swarm|Run-Offline-Swarm]]<br>• [[Add Custom LangGraph Agent|Add-Custom-LangGraph-Agent]]<br>• [[Modify Engine Constraints|Modify-Engine-Constraints]]<br>• [[Tune ML Taste Learning|Tune-ML-Taste-Learning]]<br>• [[Configure Hybrid Scoring Weights|Configure-Hybrid-Scoring-Weights]]<br>• [[Handle Human-in-the-Loop|Handle-Human-in-the-Loop]]<br>• [[Hydrate POI Embeddings|Hydrate-POI-Embeddings]] |
| **📖 [Technical Reference](LangGraph-Swarm-Architecture)** | *Information-oriented* | • [[LangGraph Swarm Architecture|LangGraph-Swarm-Architecture]]<br>• [[16-D Feature Tensor|16-D-Feature-Tensor]]<br>• [[Semantic Learning Engine|Semantic-Learning-Engine]]<br>• [[POI Database & Vault Schema|POI-Database-and-Vault-Schema]]<br>• [[Next.js Frontend Architecture|Next.js-Frontend-Architecture]]<br>• [[WebSocket Gateway Telemetry|WebSocket-Gateway-Telemetry]]<br>• [[FastAPI Gateway|FastAPI-Gateway]]<br>• [[Scraper JSON Formats|Scraper-JSON-Formats]]<br>• [[C++ Combinatorial Core|C++-Combinatorial-Core]] |
| **💡 [Architectural Explanations](Macro-System-Architecture)** | *Understanding-oriented* | • [[Macro System Architecture|Macro-System-Architecture]]<br>• [[LangGraph vs. Linear Chains|LangGraph-vs-Linear-Chains]]<br>• [[Sovereign ML & Semantic RAG|Sovereign-ML-and-Semantic-RAG]]<br>• [[Continuous-to-Discrete Harmonics|Continuous-to-Discrete-Harmonics]]<br>• [[Resilient Scraping Architecture|Resilient-Scraping-Architecture]]<br>• [[Strategic Roadmap & Future Horizons|Strategic-Roadmap-and-Future-Horizons]] |

---

## ⚡ Quickstart

Get the entire sovereign cluster running locally in under 5 minutes:

```bash
# 1. Clone repository
git clone https://github.com/Leandro-Juan/Paladio.git
cd Paladio

# 2. Configure environment
cp .env.example .env

# 3. Spin up full container cluster
docker compose up -d
```

For complete instructions, verification healthchecks, and troubleshooting, visit the [[Quickstart with Docker|Quickstart-with-Docker]] guide.

---

## 🔗 Portals & External Links
- **Official Documentation Portal:** [https://leandro-juan.github.io/paladio/](https://leandro-juan.github.io/paladio/)
- **Source Code Repository:** [https://github.com/Leandro-Juan/Paladio](https://github.com/Leandro-Juan/Paladio)
- **Issue Tracker & Roadmaps:** [https://github.com/Leandro-Juan/Paladio/issues](https://github.com/Leandro-Juan/Paladio/issues)
