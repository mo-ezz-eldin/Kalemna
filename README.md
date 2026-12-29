<h1 align="center">🤖 Kalemna — AI Customer Support Agent</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11-blue?logo=python" alt="Python">
  <img src="https://img.shields.io/badge/FastAPI-0.115-009688?logo=fastapi" alt="FastAPI">
  <img src="https://img.shields.io/badge/LangGraph-Agentic_Workflow-purple" alt="LangGraph">
  <img src="https://img.shields.io/badge/vLLM-0.32.0-orange" alt="vLLM">
  <img src="https://img.shields.io/badge/ONNX_Runtime-INT8_Quantized-green" alt="ONNX">
  <img src="https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker" alt="Docker">
  <img src="https://img.shields.io/badge/Prometheus-Grafana-E6522C?logo=prometheus" alt="Prometheus">
  <img src="https://img.shields.io/badge/Tests-129_passing-brightgreen" alt="Tests">
  <img src="https://img.shields.io/badge/CI/CD-GitHub_Actions-black?logo=githubactions" alt="CI/CD">
</p>

<p align="center">
  A production-grade, multi-agent AI customer support system built with <strong>LangGraph</strong>, <strong>FastAPI</strong>, and <strong>Clean Architecture</strong>. It combines ONNX-optimized ML classifiers with an LLM judge in a hybrid agentic pipeline — handling <strong>17 intent categories</strong> in English and Egyptian Arabic with <strong>9 tools</strong>, full observability, Circuit Breaker fault tolerance, and SSE streaming.
</p>

---

## 🎯 Problem Statement

Customer service teams handle large daily volumes of repetitive tickets—such as tracking orders, checking refund policies, retrieving invoices, updating shipping addresses, and modifying or canceling orders—alongside urgent complaints. Handling every routine request manually leads to slow response times, high support costs, and agent burnout, leaving human employees with less time for complex or sensitive customer issues.

**Kalemna's Goal:** Automate repetitive customer support workflows end-to-end across **17 customer intents** (in both English and Egyptian Arabic) and **9 automated business actions**, while escalating only complex, ambiguous, or sensitive cases (such as formal complaints or explicit human-agent requests) to support staff. In evaluation, only **7.69%** of requests required human escalation—allowing support teams to focus on high-priority problems.

---

## 📊 Key Metrics at a Glance

| Category | Metric | Value |
|----------|--------|-------|
| **Business** | Human Escalation Rate | **7.69%** |
| **Classifier** | Intent Latency (ONNX INT8 on CPU) | **1.92 ms** (PyTorch: 12.76 ms → ONNX O2: 5.76 ms → INT8: 1.92 ms; **6.63× vs PyTorch**, **2.99× vs ONNX O2**) |
| **Classifier** | Sentiment Latency (ONNX INT8 on CPU) | **1.66 ms** (PyTorch: 12.38 ms → ONNX O2: 5.55 ms → INT8: 1.66 ms; **7.45× vs PyTorch**, **3.34× vs ONNX O2**) |
| **Classifier** | Quantized Fidelity / Accuracy (edge-case set) | Intent: **55.6%** (77.8% agreement vs PyTorch 48.9%) · Sentiment: **81.0%** (95.2% agreement vs PyTorch 76.2%) |
| **LLM Judge** | Override Precision | **83.7%** |
| **LLM Judge** | Entity Extraction F1 | **84.5%** |
| **LLM Serving** | P99 TTFT Reduction (KV cache quant.) | **~50%** (79.2s → 39.8s) |
| **LLM Serving** | Concurrent Requests (doubled) | **15 → 30** |
| **Load Test** | 50-user Locust test | **136 requests, 0 failures** |
| **Prefix Cache** | Hit Rate (system prompts) | **85–91%** |
| **Testing** | Test Count / Coverage | **129 tests / 77%** |
| **CI/CD** | Pipeline Stages | **3** (Lint → Test → Build+Push) |

---

## 🏗️ System Architecture

<p align="center">
  <img src="./system_design.jpg" alt="Kalemna High-Level System Design" width="800">
</p>

### Detailed Request & Graph Pipeline

```
┌─────────────────────────────────────────────────────────────────┐
│                        User (Frontend)                         │
│                     HTML/CSS/JS · Port 3000                    │
└────────────────────────────┬────────────────────────────────────┘
                             │ HTTP / SSE
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                   FastAPI Backend · Port 8000                   │
│          JWT Auth · Rate Limiting · Semaphore Concurrency       │
│              Prometheus Instrumentator · Loguru                 │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                   LangGraph Agentic Pipeline                    │
│                                                                 │
│  ┌──────────┐   ┌────────────────────┐   ┌──────────────────┐  │
│  │Preprocess├──►│ Intent (ONNX INT8) │   │Sentiment (ONNX)  │  │
│  │  Node    │   │ + Sentiment (ONNX) │   │  INT8 Quantized  │  │
│  └──────────┘   └────────┬───────────┘   └──────────────────┘  │
│                          │                                      │
│                          ▼                                      │
│              ┌───────────────────────┐                          │
│              │   LLM Judge Node      │                          │
│              │ (Validate + Override  │                          │
│              │  + Extract Entities)  │                          │
│              └───────────┬───────────┘                          │
│                          │                                      │
│              ┌───────────▼───────────┐                          │
│              │   Decision Maker      │                          │
│              │  (Route by Intent)    │                          │
│              └───┬───────────────┬───┘                          │
│                  │               │                               │
│           ┌──────▼──────┐ ┌─────▼──────┐                       │
│           │  Tool Node  │ │  Finalize  │                       │
│           │  (9 tools)  │ │  (Direct)  │                       │
│           └──────┬──────┘ └─────┬──────┘                       │
│                  │              │                                │
│                  └──────┬───────┘                                │
│                         ▼                                       │
│              ┌──────────────────┐                               │
│              │  Finalize Node   │                               │
│              │ (SSE Streaming)  │                               │
│              └──────────────────┘                               │
└─────────────────────────────────────────────────────────────────┘
         │                              │
         ▼                              ▼
┌─────────────────┐          ┌─────────────────────┐
│   PostgreSQL    │          │  LLM Proxy (Circuit  │
│  (Data + State  │          │  Breaker Fallback)   │
│  + Checkpointer)│          │                      │
└─────────────────┘          │ Local vLLM → Gemini  │
                             │  → Cohere            │
                             └─────────────────────┘
```

### Monitoring Stack

```
┌──────────────┐     ┌──────────────────┐     ┌──────────────┐
│  Prometheus  │◄────│ kalemna_backend  │     │   Grafana    │
│  (5 targets) │◄────│ vllm_server      │────►│  Dashboards  │
│              │◄────│ cadvisor         │     │  Port 3001   │
│              │◄────│ postgres_exporter│     │              │
│  Port 9090   │     └──────────────────┘     └──────────────┘
└──────────────┘
```

---

## ✨ Features

### AI & NLP
- **Hybrid ML + LLM Pipeline** — ONNX classifiers for speed, LLM judge for accuracy
- **17 Intent Categories** — place_order, track_order, cancel_order, change_order, get_invoice, track_refund, check_refund_policy, change_shipping_address, check_cancellation_fee, delivery_options, delivery_period, get_refund, complaint, contact_customer_service, review, greeting, needing_guidance
- **7 Sentiment Labels** — anger, disgust, fear, joy, neutral, sadness, surprise
- **9 LangGraph Tools** — cancel_order, track_order, get_invoice, change_shipping_address, track_refund, check_refund_policy, retrieve_all_products, place_order, change_order
- **Bilingual Support** — English and Egyptian Arabic
- **LLM Judge** — Validates/overrides ML predictions, extracts entities with structured output (JSON schema)
- **Conversational Memory** — AsyncPostgresSaver checkpointer persists state across turns

### Infrastructure & DevOps
- **Circuit Breaker Fault Tolerance** — 3-provider fallback chain (Local vLLM → Gemini → Cohere) with exponential backoff, half-open state probing, self-healing, and 240s cooldown
- **SSE Streaming** — Real-time token-by-token response streaming via `astream_events`
- **JWT Authentication** — Signup/Login with bcrypt hashing and OAuth2 bearer tokens
- **Rate Limiting** — SlowAPI-based per-endpoint rate limiting
- **Concurrency Control** — asyncio.Semaphore (10 concurrent requests) with Prometheus `WAITING_REQUESTS` gauge
- **3-Stage CI/CD** — GitHub Actions: Ruff lint → pytest + real PostgreSQL → Docker build + push
- **Multi-stage Docker Build** — Python 3.11-slim with `uv` for fast dependency resolution, CPU-only PyTorch

### Monitoring & Observability
- **Prometheus** — 5 scrape targets (prometheus, kalemna_backend, vllm_server, cAdvisor, postgres_exporter)
- **Custom Metrics** — Per-node execution time Histogram, WAITING_REQUESTS Gauge
- **FastAPI Instrumentator** — Automatic HTTP metrics (latency, status codes, request size)
- **Grafana Dashboards** — TTFT, E2E latency, cache utilization, request concurrency, scheduler state
- **LangSmith Tracing** — Full agent execution tracing
- **Loguru** — Structured logging with file rotation

### Software Engineering
- **Clean Architecture** — 5-layer separation (Presentation → Application → Domain → Infrastructure → Config)
- **Interface-based DI** — `ITextClassifier`, `ILlm`, `IDatabase` enable runtime provider swapping
- **Design Patterns** — Chain of Responsibility (LLM fallback), Circuit Breaker, Factory (LLMHub), Proxy
- **Output Guardrails** — Safety layer with reasoning field for structured output validation
- **129 Tests** — Unit + Integration tests with real PostgreSQL across 6 test suites

---

## 🛠️ Tech Stack

| Category | Technologies |
|----------|-------------|
| **Orchestration** | LangGraph, LangChain |
| **Backend** | FastAPI, Gunicorn, Uvicorn |
| **LLM Serving** | vLLM 0.32.0, Qwen3-14B-AWQ, ChatOpenAI (LangChain) |
| **ML Inference** | ONNX Runtime, Optimum, INT8 Quantization |
| **Database** | PostgreSQL 16, SQLAlchemy (asyncpg), Alembic |
| **Auth** | JWT (python-jose), bcrypt (passlib), OAuth2 |
| **Monitoring** | Prometheus, Grafana, cAdvisor, postgres_exporter, prometheus_client, prometheus-fastapi-instrumentator |
| **Load Testing** | Locust |
| **Testing** | pytest, pytest-asyncio, pytest-cov |
| **CI/CD** | GitHub Actions (3-stage pipeline) |
| **Containerization** | Docker, Docker Compose (7 services) |
| **Tracing** | LangSmith |
| **Logging** | Loguru |
| **Linting** | Ruff |
| **Frontend** | HTML/CSS/JS (vanilla) |

---

## 📂 Project Structure

```
kalemna/
├── .github/workflows/
│   └── ci_cd.yaml                    # 3-stage CI/CD pipeline
├── src/
│   ├── application/                  # Business orchestration layer
│   │   ├── graphs/
│   │   │   ├── customer_graph.py     # LangGraph StateGraph definition
│   │   │   ├── Nodes.py             # 4 node classes (Preprocess, Judge, Tool, Finalize)
│   │   │   ├── State.py             # Customer_State TypedDict
│   │   │   ├── routes.py            # Conditional edge routing
│   │   │   ├── tools.py             # 9 LangGraph tools
│   │   │   ├── graph_schemas.py     # Pydantic schemas (JudgeExtract, Place_Order, etc.)
│   │   │   ├── intents_without_needing_tools.py
│   │   │   └── tool_calling_per_intent.py
│   │   ├── guardrails/
│   │   │   └── output_safety_layer.py  # Structured output validation
│   │   ├── prompts/                  # LLM prompt templates
│   │   │   ├── judge_and_extract_entities_prompt.py
│   │   │   ├── decide_excute_prompt.py
│   │   │   └── finalize_prompt.py
│   │   ├── decision_maker.py         # Intent-to-action routing
│   │   └── orchestrator.py           # Preprocessing + classification orchestration
│   │
│   ├── config/
│   │   ├── settings.py               # Pydantic BaseSettings (.env loading)
│   │   ├── Constant.py               # INTENT_LABELS (17), SENTIMENT_LABELS (7)
│   │   ├── intents_metadata.py       # Per-intent required entities
│   │   └── intents_actions.py        # Intent-to-action mapping
│   │
│   ├── domain/interfaces/            # Clean Architecture contracts
│   │   ├── ITextClassifier.py        # predict(text) → dict
│   │   ├── ILlm.py                  # generate() + execute_tools()
│   │   └── IDatabase.py             # Full DB interface
│   │
│   ├── infrastructure/
│   │   ├── ai_models/
│   │   │   ├── intent_model.py       # ONNX INT8 intent classifier
│   │   │   ├── sentiment_model.py    # ONNX INT8 sentiment classifier
│   │   │   ├── local_llm.py         # vLLM-backed ChatOpenAI (structured output + disable thinking)
│   │   │   ├── llm_proxy.py         # Circuit Breaker + Chain of Responsibility
│   │   │   ├── Llm_factory.py       # LLMHub Factory pattern
│   │   │   ├── Google_Llm.py        # Gemini fallback provider
│   │   │   └── Cohere_llm.py        # Cohere fallback provider
│   │   ├── databases/
│   │   │   ├── posgres_db.py        # Async PostgreSQL implementation
│   │   │   └── orm_models.py        # SQLAlchemy ORM models
│   │   ├── monitoring/
│   │   │   ├── instrumentator.py     # prometheus_fastapi_instrumentator setup
│   │   │   └── adding_custom_metrics.py  # NODE_EXECUTION_TIME, WAITING_REQUESTS
│   │   ├── preprocessing/
│   │   │   └── preprocessing.py      # Text normalization and cleaning
│   │   ├── security/
│   │   │   ├── user_security_credentials.py  # JWT + bcrypt
│   │   │   └── rate_limit.py         # SlowAPI rate limiter
│   │   └── logging/
│   │       └── logger_setup.py       # Loguru configuration
│   │
│   └── presentation/
│       ├── api/
│       │   ├── app.py               # FastAPI app + lifespan context
│       │   ├── dependency.py        # DI + Semaphore concurrency control
│       │   ├── schemas.py           # Request/Response Pydantic models
│       │   └── routes/
│       │       ├── auth.py          # /signup, /login
│       │       ├── chat.py          # /chat (SSE), /predict_intent, /predict_feeling
│       │       └── adminstration.py # DB management endpoints
│       └── exceptions/
│           └── exception_handlers.py
│
├── tests/                            # 129 tests
│   ├── conftest.py                   # Shared fixtures
│   ├── business logic/              # Decision maker + orchestrator tests
│   ├── database/                    # PostgreSQL integration tests
│   ├── endpoints/                   # API endpoint tests
│   ├── graph_components/            # Node, route, tool, integration tests
│   └── guardrails/                  # Output safety layer tests
│
├── benchmarks/                       # Evaluation scripts
│   ├── compare_base_intent_model_with_quantized_model.py     # Accuracy/fidelity (PT vs ONNX O2 vs INT8)
│   ├── compare_base_sentiment_model_with_quantized_model.py  # Accuracy/fidelity (PT vs ONNX O2 vs INT8)
│   ├── test_onnx_intent_model.py                             # Latency (100 runs, PT vs ONNX O2 vs INT8)
│   ├── test_onnx_sentiment.py                                # Latency (100 runs, PT vs ONNX O2 vs INT8)
│   ├── evaluate_ml_classifiers_and_judge_node.py
│   └── evaluate_human_escalation_rate.py
│
├── metrics/                          # Benchmark results (JSON)
│   ├── compare_latency_of_intent_model.json
│   ├── compare_latency_of_sentiment_model.json
│   ├── evaluate_ml_classifiers_and_judge_node.json
│   └── calculate_human_escalation_rate.json
│
├── Synthetic_Evaluation_Data/        # 300-sample eval dataset (15 intents × 20 samples)
│
├── frontend/                         # Vanilla JS frontend
│   ├── Dockerfile
│   ├── index.html / login.html / signup.html
│   ├── css/ & js/
│
├── onnx_intent_model/               # ⚠️ Not in Docker image — download separately
├── onnx_sentiment_model/            # ⚠️ Not in Docker image — download separately
│
├── docker-compose.yaml              # 7 services
├── Dockerfile                       # Multi-stage build (builder + runner)
├── prometheus_config.yaml           # 5 scrape targets
├── prometheus_config.example.yaml   # Template config
├── .env.example                     # Environment variable template
├── locustfile.py                    # 50-user load test script
├── locust.config                    # Locust configuration
├── requirements.in                  # 50 direct dependencies
├── requirements.txt                 # Full lockfile (pip-compiled)
├── alembic.ini                      # Database migration config
├── ruff.toml                        # Linter configuration
├── pytest.ini                       # Test configuration
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

- **Python 3.11+**
- **Docker** & **Docker Compose**
- **GPU with ≥16GB VRAM** (for vLLM) OR **Google Colab with T4/higher** (free tier works)
- **Git**

### 1. Clone the Repository

```bash
git clone https://github.com/mo-ezz-eldin/Kalemna.git
cd Kalemna
```

### 2. Download ONNX Models from HuggingFace

The ONNX classifiers are **not included** in the Docker image — they are bind-mounted via `docker-compose.yaml`. Download them from HuggingFace:

```bash
# Install the HuggingFace CLI (if not installed)
pip install huggingface_hub[cli]

# Download Intent Classifier (ONNX + INT8 Quantized)
huggingface-cli download Mohammedezz123/kalemna-intent-classifier-onnx --local-dir onnx_intent_model

# Download Sentiment Classifier (ONNX + INT8 Quantized)
huggingface-cli download Mohammedezz123/kalemna-sentiment-classifier-onnx --local-dir onnx_sentiment_model
```

Each folder contains:
- `model.onnx` — Original ONNX model (used in benchmarks)
- `model_quantized.onnx` / `sentiment_quantized_onnx.onnx` — INT8 quantized model (used in production)
- `config.json`, `tokenizer.json`, `vocab.txt`, etc. — Tokenizer and model config files

> **Why not bake them into Docker?** ONNX model files are large binary artifacts (~321 MB intent + ~392 MB sentiment). The standard practice is to keep application code in Docker images and distribute models via a model registry (HuggingFace). The `docker-compose.yaml` bind-mounts the local folders into the container:
> ```yaml
> volumes:
>   - ./onnx_intent_model:/kalemna_app/onnx_intent_model
>   - ./onnx_sentiment_model:/kalemna_app/onnx_sentiment_model
> ```
>
> Both the original (`model.onnx`) and quantized (`model_quantized.onnx` / `sentiment_quantized_onnx.onnx`) versions are included so developers can benchmark ONNX O2 vs INT8 (**2.99×** intent, **3.34×** sentiment speedup; **6.63× / 7.45×** vs PyTorch).
>
> > ⚠️ **Note on local folder names:** Keep the folders named `onnx_intent_model/` and `onnx_sentiment_model/` in the project root (matching `docker-compose.yaml` volume mounts). The backend loads `model_quantized.onnx` for intent and `sentiment_quantized_onnx.onnx` for sentiment.

### 3. Configure Environment Variables

```bash
cp .env.example .env
```

Edit `.env` and fill in your values. The critical ones:

| Variable | Description | Example |
|----------|-------------|---------|
| `OPENAI_URL` | vLLM server URL (**no** `https://`) | `localhost:8070` or `abc-xyz.trycloudflare.com` |
| `GEMINI_API_KEY` | Google Gemini API key (fallback) | `AIza...` |
| `COHERE_API_KEY` | Cohere API key (fallback) | `abc123...` |
| `SECRET_KEY` | JWT signing secret | Any random string |
| `LANGCHAIN_API_KEY` | LangSmith key (optional) | `ls__...` |

> ⚠️ **`OPENAI_URL` format**: Do NOT include `https://`. The code prepends it automatically:
> ```python
> base_url='https://' + url + '/v1'
> ```

### 4. Set Up vLLM (LLM Serving)

Choose **one** of the two options:

<details>
<summary><strong>Option A: Local Machine (≥16GB VRAM GPU)</strong></summary>

#### Install vLLM

```bash
pip install vllm==0.32.0
```

#### Start the vLLM Server

```bash
vllm serve Qwen/Qwen3-14B-AWQ \
  --quantization awq \
  --max-model-len 2048 \
  --gpu-memory-utilization 0.85 \
  --enable-prefix-caching \
  --reasoning-parser qwen3 \
  --served-model-name kalemna_llm_assistant \
  --host 0.0.0.0 \
  --port 8070 \
  --enable-auto-tool-choice \
  --tool-call-parser hermes \
  --kv-cache-dtype int8_per_token_head
```

#### Update `.env`

```
OPENAI_URL=localhost:8070
```

> ⚠️ **Important:** `src/infrastructure/ai_models/local_llm.py` currently builds `base_url='https://' + url + '/v1'` (designed for Cloudflare HTTPS tunnels). If running vLLM locally over plain HTTP (no TLS), change `'https://'` to `'http://'` in `local_llm.py` (or put an HTTPS reverse proxy in front of port `8070`). Also, from inside Docker, use `host.docker.internal:8070` instead of `localhost:8070`.

</details>

<details>
<summary><strong>Option B: Google Colab (Free T4 GPU)</strong></summary>

Open a new Colab notebook with a **T4 GPU runtime** (or higher). Execute each step in a separate cell:

---

**Cell 1 — Install vLLM**

```python
!pip install vllm==0.32.0
```

This installs vLLM with all its dependencies. Takes ~3–5 minutes on Colab.

---

**Cell 2 — Start vLLM Server (Background)**

```python
!nohup vllm serve Qwen/Qwen3-14B-AWQ \
  --quantization awq \
  --max-model-len 2048 \
  --gpu-memory-utilization 0.85 \
  --enable-prefix-caching \
  --reasoning-parser qwen3 \
  --served-model-name kalemna_llm_assistant \
  --host 0.0.0.0 \
  --port 8070 \
  --enable-auto-tool-choice \
  --tool-call-parser hermes \
  --kv-cache-dtype int8_per_token_head > vllm.log 2>&1 &
```

This starts the server in the background. The model download + loading takes ~5–8 minutes.

---

**Cell 3 — Check Server Logs**

```python
!tail -n 50 vllm.log
```

Wait until you see: `Uvicorn running on http://0.0.0.0:8070`. This confirms the server is ready.

---

**Cell 4 — Download Cloudflare Tunnel**

```python
!wget -q -nc https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64
```

Downloads the Cloudflare tunnel binary to expose the Colab server to the internet.

---

**Cell 5 — Make it Executable**

```python
!chmod +x cloudflared-linux-amd64
```

---

**Cell 6 — Start the Tunnel (Background)**

```python
!nohup ./cloudflared-linux-amd64 tunnel --url http://localhost:8070 > cloudflared.log 2>&1 &
```

Creates a public tunnel to your local vLLM server.

---

**Cell 7 — Get Your Public URL**

```python
!sleep 5 && grep -o 'https://.*\.trycloudflare.com' cloudflared.log
```

This prints a URL like: `https://abc-random-words.trycloudflare.com`

---

**Cell 8 — Update your `.env`**

Copy the URL from Cell 7 and paste it into your `.env` file **without** `https://`:

```
OPENAI_URL=abc-random-words.trycloudflare.com
```

> **Note**: The Cloudflare URL changes every time you restart the tunnel. Update `.env` and `prometheus_config.yaml` accordingly.

</details>

### 5. Configure Prometheus

```bash
cp prometheus_config.example.yaml prometheus_config.yaml
```

Edit `prometheus_config.yaml` and update the vLLM server target with your URL (**without** `https://`):

```yaml
- job_name: vllm_server
  scrape_interval: 5s
  scheme: https
  static_configs:
    - targets: ['your-cloudflare-url.trycloudflare.com']
```

> If running vLLM locally, change `scheme` to `http` and the target to `host.docker.internal:8070`.

### 6. Start All Services

```bash
docker compose up -d
```

This starts **7 services**:

| Service | Port | Description |
|---------|------|-------------|
| `postgres` | 5433 | PostgreSQL 16 database |
| `kalemna_backend` | 8000 | FastAPI backend (4 Gunicorn workers) |
| `kalmena_frontend` | 3000 | Web UI |
| `prometheus_monitor` | 9090 | Prometheus metrics server |
| `cadvisor` | 8080 | Container resource monitoring |
| `postgres_exporter` | 9187 | PostgreSQL metrics exporter |
| `grafana` | 3001 | Dashboards (admin/admin) |

### 7. Verify

```bash
# Check all services are running
docker compose ps

# Test the backend health
curl http://localhost:8000/docs
```

Open **http://localhost:3000** in your browser to use the chat UI.

---

## 📡 API Endpoints

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| `POST` | `/signup` | ❌ | Create a new user account |
| `POST` | `/login` | ❌ | Authenticate and get JWT token |
| `POST` | `/chat` | ✅ Bearer | Send a message and receive SSE streaming response |
| `POST` | `/predict_intent` | ❌ | Classify text intent (standalone ONNX) |
| `POST` | `/predict_feeling` | ❌ | Classify text sentiment (standalone ONNX) |
| `POST` | `/add_product` | ✅ Bearer | Add a product to the catalog |
| `GET` | `/get_all_products` | ✅ Bearer | Retrieve all products |
| `PUT` | `/update_product` | ✅ Bearer | Update an existing product |
| `DELETE` | `/delete_product/{product_id}` | ✅ Bearer | Delete a product by ID |

### Example: Chat

```bash
# 1. Sign up
curl -X POST http://localhost:8000/signup \
  -H "Content-Type: application/json" \
  -d '{"username": "test", "password": "test123", "email": "test@test.com", "phone": "01012345678", "default_address": "Cairo"}'

# 2. Login (get token)
TOKEN=$(curl -s -X POST http://localhost:8000/login \
  -d "username=test&password=test123" | python -c "import sys,json; print(json.load(sys.stdin)['access_token'])")

# 3. Chat (SSE stream)
curl -N -X POST http://localhost:8000/chat \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"text": "I want to track my order 42"}'
```

---

## 🧪 Testing

```bash
# Run all 129 tests with coverage
pytest tests/ -v --cov=src --cov-report=term-missing --cov-fail-under=70

# Run specific test suites
pytest tests/database/ -v               # PostgreSQL integration tests
pytest tests/graph_components/ -v        # LangGraph node/route/tool tests
pytest tests/endpoints/ -v               # API endpoint tests
pytest tests/guardrails/ -v              # Output safety layer tests
pytest tests/business\ logic/ -v         # Decision maker + orchestrator tests
```

### Test Suites

| Suite | Tests | What It Covers |
|-------|-------|----------------|
| `database/` | DB integration | Users, orders, products, invoices, refunds against real PostgreSQL |
| `graph_components/` | Node + integration | Preprocessor, Judge, Decision, Tools, full graph flow |
| `endpoints/` | API | Auth flow, admin endpoints |
| `guardrails/` | Safety | Output validation with reasoning fields |
| `business logic/` | Orchestration | Decision maker routing, orchestrator classification |

---

## 🔬 Benchmarks & Evaluation

### ONNX Classifier Benchmarks

Run the benchmark scripts to compare PyTorch, ONNX O2 (`model.onnx`), and INT8 quantized models:

```bash
# Latency comparison (100 runs)
python benchmarks/test_onnx_intent_model.py
python benchmarks/test_onnx_sentiment.py

# Accuracy & fidelity comparison (edge-case dataset)
python benchmarks/compare_base_intent_model_with_quantized_model.py
python benchmarks/compare_base_sentiment_model_with_quantized_model.py
```

| Model | PyTorch | ONNX O2 (`model.onnx`) | INT8 Quantized | Speedup (INT8 vs PT / O2) | Fidelity vs PT |
|-------|---------|------------------------|----------------|---------------------------|----------------|
| Intent (`distilbert-base-uncased`) | 12.76 ms | 5.76 ms | **1.92 ms** | **6.63× / 2.99×** | 77.8% (Acc: 55.6% vs 48.9%) |
| Sentiment (`roberta-base`) | 12.38 ms | 5.55 ms | **1.66 ms** | **7.45× / 3.34×** | 95.2% (Acc: 81.0% vs 76.2%) |

> **Note**: Both original and quantized ONNX files must be present in `onnx_intent_model/` and `onnx_sentiment_model/`. This is why all 4 ONNX model variants are uploaded to HuggingFace. The scripts above also load the local PyTorch base checkpoints (`customer_intents/distilbert-base-uncased/checkpoint-1452` and `models/sentiment-analysis-model`) to compare against PyTorch; update those paths if running from another machine.

### LLM Judge Evaluation

```bash
# Evaluate judge override precision, entity F1, and task completion
python benchmarks/evaluate_ml_classifiers_and_judge_node.py

# Evaluate human escalation rate
python benchmarks/evaluate_human_escalation_rate.py
```

Uses the **300-sample evaluation dataset** in `Synthetic_Evaluation_Data/` (15 intents × 20 samples each).

### Load Testing (Locust)

```bash
# Run 50-user load test
locust -f locustfile.py --config locust.config
```

The load test:
1. Each user signs up with a unique UUID username
2. Logs in and obtains a JWT token
3. Sends random chat queries from the evaluation dataset
4. Measures response latency and failure rates

Results from the last run: **136 requests, 0 failures, P95 chat latency ~143s** under 50 concurrent users.

---

## 🔍 Monitoring

### Prometheus Metrics

Access Prometheus at **http://localhost:9090**. Key metrics:

| Metric | Type | Description |
|--------|------|-------------|
| `http_request_duration_seconds` | Histogram | Per-endpoint latency (auto-instrumented) |
| `langgraph_node_duration_seconds` | Histogram | Per-node execution time (`node_name` label) |
| `app_waiting_requests_total` | Gauge | Number of requests waiting for the semaphore slot |
| `vllm:time_to_first_token_seconds` | Histogram | TTFT from vLLM (P50/P90/P95/P99) |
| `vllm:gpu_cache_usage_perc` | Gauge | GPU KV cache utilization |
| `vllm:num_requests_running` | Gauge | Currently running requests on vLLM |

### Grafana Dashboards

Access Grafana at **http://localhost:3001** (admin/admin).

Add Prometheus as a data source (`http://prometheus_monitor:9090`) and import dashboards for:
- **vLLM Metrics**: TTFT latency (P50/P90/P95/P99), cache utilization, scheduler state, finish reasons, prompt/generation length distribution
- **Backend Metrics**: Request latency, waiting requests, per-node execution time
- **Infrastructure**: cAdvisor container metrics, PostgreSQL metrics

### vLLM KV Cache Optimization Results

| Metric | Baseline | After KV Cache Quantization | Improvement |
|--------|----------|----------------------------|-------------|
| KV Cache Token Capacity | 4,464 tokens | 8,672 tokens | **1.94×** |
| Max Concurrent Requests | 15 | 30 | **2×** |
| P99 TTFT | ~79.2s | ~39.8s | **~50% reduction** |
| GPU Cache Utilization | 96.8% (saturated) | 95.9% (with 2× capacity) | Headroom gained |
| Prefix Cache Hit Rate | 85% | 91% | +6% |

---

## ⚙️ CI/CD Pipeline

The GitHub Actions pipeline (`.github/workflows/ci_cd.yaml`) runs on every push/PR to `main`:

```
Stage 1: Lint          Stage 2: Test              Stage 3: Build & Push
┌──────────────┐      ┌────────────────────┐      ┌──────────────────┐
│  Ruff Check  │─────►│ pytest + coverage  │─────►│ Docker Compose   │
│  --fix       │      │ PostgreSQL service  │      │ build + push     │
└──────────────┘      │ 129 tests, ≥70% cov│      │ to Docker Hub    │
                      └────────────────────┘      └──────────────────┘
```

- **Stage 1 (Lint)**: Runs `ruff check --fix` for code quality
- **Stage 2 (Test)**: Spins up a real PostgreSQL 16 service container, installs dependencies via `uv`, runs `pytest tests/ -v --cov=src --cov-fail-under=70`
- **Stage 3 (Build & Push)**: Builds Docker images via `docker compose build` and pushes `kalemna_backend` and `kalmena_frontend` to Docker Hub

---

## 🏛️ Design Patterns & Architecture Decisions

| Pattern | Where | Why |
|---------|-------|-----|
| **Clean Architecture** | 5-layer project structure | Separation of concerns, testability, swappable implementations |
| **Circuit Breaker** | `llm_proxy.py` | Prevents cascading failures across LLM providers |
| **Chain of Responsibility** | `providers_chain` in LLMProxy | Graceful fallback: Local → Gemini → Cohere |
| **Factory** | `LLMHub.create_object()` | Runtime LLM provider instantiation by name |
| **Proxy** | `LLMProxy` class | Transparent fault-tolerant wrapper around LLM calls |
| **Interface Segregation** | `ITextClassifier`, `ILlm`, `IDatabase` | Swap implementations without touching business logic |
| **Dependency Injection** | FastAPI `Depends()` | Loose coupling between API layer and implementations |
| **Strategy** | Intent routing in `DecisionMaker` | Different execution strategies per intent category |
| **Observer** | Prometheus metrics | Non-intrusive metric collection at each node |

---

## 📄 License

This project is for educational and portfolio demonstration purposes.

---

## 👤 Author

**Mohammed Ahmed Ezz-Eldin**

- GitHub: [mo-ezz-eldin](https://github.com/mo-ezz-eldin)
- LinkedIn: [mohammed-ezz-83546b283](https://www.linkedin.com/in/mohammed-ezz-83546b283/)
- HuggingFace: [Mohammedezz123](https://huggingface.co/Mohammedezz123)
