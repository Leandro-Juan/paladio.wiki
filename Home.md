# Paladio Technical Wiki

> **Self-Hosted Travel Intelligence & Combinatorial Optimization**
> Deterministic C++20 routing (`paladio_core`) &bull; 9-node LLM-free LangGraph swarm &bull; CPU ONNX semantic search (`fastembed`) &bull; TimescaleDB Deal Engine &bull; Optional 13-provider AI assistant and 82-tool MCP server.

## Platform architecture overview

Paladio isolates probabilistic conversational interfaces from deterministic route math so travel times, opening hours, meal spacing, and budget limits remain provably valid across every edit.

```mermaid
flowchart LR
    Client["Next.js 16 + React 19 UI"] <-->|"REST & WebSockets"| API["FastAPI Gateway"]
    MCPClient["External MCP Clients"] <-->|"Streamable HTTP / stdio"| MCP["FastMCP Server (82 tools)"]

    subgraph Core["Deterministic Trip Engine (Zero LLM)"]
        Swarm["9-Node LangGraph Swarm"] --> Pipe["8-Stage Itinerary v2 Pipeline"]
        Pipe --> RAG["CPU ONNX fastembed + Hybrid RRF"]
        Pipe --> CPP["C++20 paladio_core (TCOPTW / TSPTW)"]
    end

    subgraph OptionalAI["Optional Chat Assistant"]
        Agent["TripAgentRunner (13 LLM Providers)"] --> MCP
    end

    API <--> Core
    API <--> OptionalAI
    API <--> Storage["PostgreSQL 16 + TimescaleDB + pgvector"]
    API <--> Redis["Redis 7 Broker & Pub/Sub"]
    Worker["Celery Worker & Beat"] <--> Storage
    Worker <--> Redis
    API <--> Valhalla["Valhalla Street & Transit Router"]
    Worker <--> Valhalla
```

## Documentation navigator

| Section | Pages |
| :--- | :--- |
| **[Getting Started](Install-with-Docker)** | • [[Install with Docker|Install-with-Docker]]<br>• [[Quickstart: First Trip|Quickstart-First-Trip]]<br>• [[Local Development|Local-Development]] |
| **[User Guide](Control-Center-and-Taste-Star)** | • [[Control Center & Taste Star|Control-Center-and-Taste-Star]]<br>• [[Creating Trips (/engine)|Creating-Trips-Engine]]<br>• [[Trip Workspace & Speed Dial|Trip-Workspace-and-Speed-Dial]]<br>• [[Public Transit & Valhalla|Public-Transit-and-Valhalla]]<br>• [[Bookings Wallet & Passes|Bookings-Wallet-and-Passes]]<br>• [[Route Monitoring & Deals|Route-Monitoring-and-Deals]]<br>• [[Costs & Group Splitting|Costs-and-Group-Splitting]]<br>• [[Trip Archive, Photos & Sharing|Trip-Archive-Photos-and-Sharing]]<br>• [[AI Travel Assistant|AI-Travel-Assistant]] |
| **[Self-Hosting](Configuration-and-Env-Vars)** | • [[Configuration & Env Vars|Configuration-and-Env-Vars]]<br>• [[City POIs, Maps & GTFS|City-POIs-Maps-and-GTFS]]<br>• [[LLM Providers & MCP Clients|LLM-Providers-and-MCP-Clients]]<br>• [[Photo Sync, Relays & Secrets|Photo-Sync-Relays-and-Secrets]]<br>• [[Reverse Proxy & Security|Reverse-Proxy-and-Security]]<br>• [[Backups, Updates & Troubleshooting|Backups-Updates-and-Troubleshooting]] |
| **[Architecture](System-Overview)** | • [[System Overview|System-Overview]]<br>• [[Deterministic Trip Engine|Deterministic-Trip-Engine]]<br>• [[C++20 Combinatorial Core|C++20-Combinatorial-Core]]<br>• [[Semantic RAG & Taste Learning|Semantic-RAG-and-Taste-Learning]]<br>• [[Deal Engine & Multi-Modal Transit|Deal-Engine-and-Multi-Modal-Transit]]<br>• [[Agent & MCP Safety Model|Agent-and-MCP-Safety-Model]]<br>• [[LangGraph Agentic Workflows|LangGraph-Agentic-Workflows]]<br>• [[Frontend, PWA & Demo Mode|Frontend-PWA-and-Demo-Mode]] |
| **[Reference](REST-API-FastAPI)** | • [[REST API (FastAPI)|REST-API-FastAPI]]<br>• [[WebSocket Protocols|WebSocket-Protocols]]<br>• [[MCP Server (82 Tools)|MCP-Server-82-Tools]]<br>• [[Database, Redis & Celery|Database-Redis-and-Celery]]<br>• [[C++20 & Python API|C++20-and-Python-API]]<br>• [[.trip Package Format|Trip-Package-Format]]<br>• [[Glossary|Glossary]] |
| **[Contributing](Developer-Guide)** | • [[Developer Guide|Developer-Guide]] |

## Quickstart with Docker Compose

Launch the 8-service stack (`api`, `frontend`, `db`, `redis`, `valhalla`, `worker`, `beat`, plus one-shot `migrate`) with a single command (generates `.env` secrets and downloads prebuilt multi-arch GHCR images):

```bash
curl -fsSL https://raw.githubusercontent.com/Leandro-Juan/paladio/main/scripts/install/install.sh | bash
```

Read [[Install with Docker|Install-with-Docker]] for hardware sizing, Windows PowerShell instructions, database migrations, and `/setup` provisioning.

## Portals and links

- **Documentation Portal**: [https://leandro-juan.github.io/paladio/](https://leandro-juan.github.io/paladio/)
- **Source Code Repository**: [https://github.com/Leandro-Juan/paladio](https://github.com/Leandro-Juan/paladio)
- **Issue Tracker**: [https://github.com/Leandro-Juan/paladio/issues](https://github.com/Leandro-Juan/paladio/issues)
