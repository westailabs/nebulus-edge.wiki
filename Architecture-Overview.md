# Architecture Overview

Comprehensive overview of Nebulus Edge's system architecture, components, and data flow.

## System Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                    Nebulus Edge Appliance                     │
│                                                                │
│  ┌─────────────────┐         ┌──────────────────────────┐   │
│  │   Body (UI)     │         │    Brain (LLM Server)    │   │
│  │                 │────────▶│                          │   │
│  │  Open WebUI     │         │  FastAPI + MLX           │   │
│  │  Port 3000      │         │  Port 8080               │   │
│  │  (Docker)       │         │  (PM2)                   │   │
│  └─────────────────┘         └──────────────────────────┘   │
│         │                              ▲                      │
│         │                              │                      │
│         ▼                              │                      │
│  ┌──────────────────────────────────────────┐                │
│  │   Intelligence Service (Data Analytics)  │                │
│  │                                           │                │
│  │   FastAPI + nebulus-core                 │                │
│  │   Port 8081                               │                │
│  │   (PM2)                                   │                │
│  └──────────────────────────────────────────┘                │
│                                                                │
└──────────────────────────────────────────────────────────────┘
           All data stays on device - never leaves the box
```

## Core Components

### 1. Brain Service (LLM Inference)

**Technology**: FastAPI + MLX (Apple Silicon optimized)
**Port**: 8080
**Purpose**: Local LLM inference with OpenAI-compatible API

**Features**:
- Multi-model support (Qwen3-Coder-30B, Qwen2.5-Coder-32B, Llama3.1-8B)
- Model warmup for fast first response
- OpenAI-compatible `/v1/chat/completions` endpoint
- Automatic audit logging of all completions

**Key Files**:
- `brain/server.py` - Main FastAPI server
- `brain/requirements.txt` - MLX and dependencies
- `brain/audit/` - Audit logs (auto-created)

**Memory Requirements**:
- Qwen3-Coder-30B (4-bit): ~18GB
- Qwen2.5-Coder-32B (4-bit): ~20GB
- Llama3.1-8B (4-bit): ~6GB

### 2. Intelligence Service (Data Analytics)

**Technology**: FastAPI + nebulus-core + ChromaDB
**Port**: 8081
**Purpose**: Multi-source data analysis with semantic search

**Features**:
- CSV data ingestion with automatic schema detection
- PII detection (email, SSN, credit cards, phone numbers)
- Vector embeddings for semantic search
- Natural language query interface
- SQL query execution
- Domain knowledge integration
- Strategic recommendations

**Key Files**:
- `intelligence/server.py` - Main FastAPI server
- `intelligence/api/` - API routes (data, query, knowledge, feedback, insights)
- `intelligence/storage/` - SQLite databases, ChromaDB vectors, audit logs

**Storage Structure**:
```
intelligence/storage/
├── databases/         # SQLite databases for uploaded data
├── vectors/           # ChromaDB vector store for semantic search
├── knowledge/         # Domain knowledge JSON files
├── feedback/          # User feedback data
└── audit/             # Audit logs (HIPAA compliance)
```

### 3. Body Service (Web UI)

**Technology**: Open WebUI (Docker container)
**Port**: 3000
**Purpose**: Chat interface for interacting with Brain and Intelligence

**Features**:
- Modern chat interface
- Multi-model selection
- Conversation history
- File uploads
- Markdown rendering
- Code syntax highlighting

**Key Files**:
- `body/docker-compose.yml` - Docker configuration
- `infrastructure/start_body.sh` - Startup script

### 4. Shared Infrastructure

**Audit Logging System**:
- Middleware-based automatic audit context enrichment
- Separate audit databases per service
- SHA-256 hashing for integrity verification
- HMAC-SHA256 signed exports for compliance
- 7-year retention (HIPAA requirement)

**Process Management**:
- PM2 for Brain and Intelligence services
- Docker for Body (Open WebUI)
- Ansible for system provisioning
- Makefile for common operations

## Data Flow

### 1. Chat Completion Flow

```
User (Browser)
    │
    ▼
Open WebUI (Port 3000)
    │
    ▼
Brain Service (Port 8080)
    │
    ├─▶ Audit Middleware (captures request context)
    ├─▶ MLX Model (local inference)
    ├─▶ Audit Logger (logs completion with hashes)
    │
    ▼
Response (JSON)
    │
    ▼
Open WebUI (displays response)
    │
    ▼
User (sees response)
```

**Audit Trail**:
- Request ID, user, session, IP captured
- SHA-256 hashes of request/response computed
- Event logged: `QUERY_NATURAL` with model, tokens, duration
- Full bodies NOT stored (only hashes)

### 2. Data Upload & Analysis Flow

```
User uploads CSV
    │
    ▼
Intelligence Service (Port 8081)
    │
    ├─▶ Audit Middleware (captures context)
    ├─▶ DataIngestor (schema detection, PII scan)
    ├─▶ SQLite (stores structured data)
    ├─▶ VectorEngine (generates embeddings)
    ├─▶ ChromaDB (stores vectors)
    ├─▶ Audit Logger (logs DATA_UPLOAD + PII_DETECTED)
    │
    ▼
Response (table_name, row_count, PII summary)
    │
    ▼
User queries data
    │
    ├─▶ Natural language → QuestionClassifier → SQL generation
    ├─▶ Or direct SQL query → SQLEngine (safe execution)
    ├─▶ Or semantic search → VectorEngine → ChromaDB
    ├─▶ Audit Logger (logs QUERY_NATURAL / QUERY_SQL / QUERY_SEMANTIC)
    │
    ▼
Response (results + context)
```

**Audit Trail**:
- Upload: Rows, columns, PII detected, embeddings count
- Queries: Query hash, rows returned, classification type
- All operations: User, session, IP, request/response hashes

## Security Architecture

### Defense in Depth

**Layer 1: Network Isolation**
- All processing local (no cloud connectivity required)
- Optional: Firewall rules to block outbound connections
- Appliance can run air-gapped

**Layer 2: Data Protection**
- PII detection on ingestion
- Automatic audit logging (cannot be disabled via API)
- SHA-256 hashing of all request/response data
- No sensitive data in logs (only hashes)

**Layer 3: Audit & Compliance**
- 7-year audit retention (HIPAA)
- Tamper-proof exports (HMAC-SHA256 signatures)
- User/session/IP tracking for accountability
- Separate audit databases per service

**Layer 4: Access Control** (Phase 2 - Planned)
- Multi-user authentication
- Role-based access control (RBAC)
- API key management
- Encrypted storage at rest

### Threat Model

**Threats Mitigated**:
- ✅ Unauthorized data access (audit logs prove access)
- ✅ Data exfiltration (local-only processing)
- ✅ Audit tampering (signed exports detect modifications)
- ✅ PII exposure (hashing strategy)

**Threats NOT Mitigated** (Requires additional controls):
- ⚠️ Physical access to device (full disk encryption recommended)
- ⚠️ OS-level compromise (endpoint security needed)
- ⚠️ Insider threats with audit DB access (OS-level RBAC needed)

## Technology Stack

### Backend
- **Language**: Python 3.10+
- **Web Framework**: FastAPI (async/await)
- **LLM Framework**: MLX (Apple Silicon optimized)
- **Vector Database**: ChromaDB (embedded mode)
- **SQL Database**: SQLite 3
- **Process Management**: PM2

### Frontend
- **UI**: Open WebUI (Docker container)
- **Framework**: Svelte/SvelteKit
- **Styling**: TailwindCSS

### Infrastructure
- **Provisioning**: Ansible
- **Containerization**: Docker (UI only)
- **Build**: Make
- **Testing**: pytest
- **Linting**: flake8, black

### Core Dependencies
- `mlx-lm` - Apple MLX for LLM inference
- `chromadb` - Vector database for semantic search
- `fastapi` + `uvicorn` - API server
- `pandas` - Data manipulation
- `pydantic` - Data validation
- `nebulus-core` - Shared intelligence library

## Deployment Modes

### 1. Development Mode

```bash
# Enable hot-reload for rapid iteration
export INTELLIGENCE_RELOAD=true
python -m intelligence.server

# Or use pytest watch mode
pytest --watch
```

### 2. Production Mode (Default)

```bash
# PM2 manages processes with auto-restart
pm2 start infrastructure/pm2_config.json

# Docker for UI
./infrastructure/start_body.sh

# Or use Makefile
make up
```

### 3. Air-Gapped Mode

For maximum security (no internet access):

1. Pre-download models on a connected machine
2. Transfer to appliance via USB
3. Block all outbound network at firewall level
4. Appliance operates fully offline

## Performance Characteristics

### Latency
- **Cold start** (first inference): ~30 seconds (model loading)
- **Warm inference**: 2-10 seconds (depending on prompt length)
- **Audit overhead**: <10ms per request
- **Data upload**: ~1-2 seconds per 1000 rows
- **Semantic search**: ~100-500ms for ChromaDB query

### Memory Usage
- **Brain** (Qwen3-Coder-30B): ~18GB unified memory
- **Intelligence**: ~2-4GB (depends on data size)
- **Body** (Open WebUI): ~1GB
- **Total**: ~25GB minimum for comfortable operation

### Storage
- **Models**: ~20GB (Qwen3-Coder-30B 4-bit quantized)
- **Application**: ~500MB
- **Data**: Variable (user-uploaded CSVs + vectors)
- **Audit logs**: ~10MB per 100K events

## Scalability Considerations

### Current Limits (Single Appliance)
- **Concurrent users**: 5-10 (depends on query complexity)
- **Data size**: ~1GB CSV files (limited by unified memory)
- **Audit retention**: Unlimited (SQLite handles GBs easily)
- **Vector embeddings**: ~1M records (ChromaDB scales to millions)

### Future: Multi-Appliance (Phase 3)
- Load balancing across multiple Mac minis
- Distributed vector search
- Centralized audit log aggregation
- Kubernetes deployment option

## Integration Points

### OpenAI-Compatible API

Brain service implements OpenAI's API:

```python
from openai import OpenAI

client = OpenAI(
    base_url="http://localhost:8080/v1",
    api_key="not-needed"  # Local only
)

response = client.chat.completions.create(
    model="qwen3-coder-30b",
    messages=[{"role": "user", "content": "Hello!"}]
)
```

### REST APIs

All services expose REST APIs:

- Brain: `http://localhost:8080/v1/`
- Intelligence: `http://localhost:8081/`
- Open WebUI: `http://localhost:3000/`

See [Brain API Reference](Brain-API-Reference) and [Intelligence API Reference](Intelligence-API-Reference) for details.

## Related Documentation

- [Installation Guide](Installation-Guide)
- [Configuration Guide](Configuration-Guide)
- [Audit Logging](Audit-Logging)
- [Security Best Practices](Security-Best-Practices)

---

**Last Updated**: February 6, 2026
**Version**: 0.1.0
