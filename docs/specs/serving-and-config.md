# Spec: Serving / Config

> Ответственность: Запуск, конфигурация, секреты, версии моделей, деплой

---

## 1. Архитектура деплоя (PoC, Docker)

```
docker-compose.yml
├── copilot-api        (FastAPI + Agent Core + Services)
├── frontend-web       (existing React frontend with Copilot module)
├── postgres           (PostgreSQL 15)
├── redis              (Redis 7)
├── qdrant             (Qdrant)
├── keycloak           (Keycloak — уже в стеке платформы)
└── langfuse           (Langfuse — self-hosted)
```

На PoC деплой выполняется на одном Docker-host через `docker compose`. Все Python-модули (Gateway, Guard, Agent Core, Report Service, RAG Service, SD Adapter) работают в **одном** FastAPI-приложении (`copilot-api`). UI Copilot не выделяется в отдельный сервис: это React-модуль внутри существующего frontend приложения.

---

## 2. Docker Compose — сервис copilot-api

```yaml
copilot-api:
  build:
    context: .
    dockerfile: Dockerfile
  ports:
    - "8000:8000"
  environment:
    - DATABASE_URL=postgresql+asyncpg://copilot_rw:${DB_PASSWORD}@postgres:5432/hr_platform
    - DATABASE_URL_RO=postgresql+asyncpg://copilot_ro:${DB_RO_PASSWORD}@postgres:5432/hr_platform
    - REDIS_URL=redis://redis:6379/0
    - QDRANT_URL=http://qdrant:6333
    - QDRANT_COLLECTION_KB=kb_chunks
    - QDRANT_COLLECTION_TICKETS=sd_tickets
    - KEYCLOAK_URL=${KEYCLOAK_URL}
    - KEYCLOAK_REALM=${KEYCLOAK_REALM}
    - KEYCLOAK_CLIENT_ID=${KEYCLOAK_CLIENT_ID}
    - OPENAI_API_KEY=${OPENAI_API_KEY}
    - LANGFUSE_PUBLIC_KEY=${LANGFUSE_PUBLIC_KEY}
    - LANGFUSE_SECRET_KEY=${LANGFUSE_SECRET_KEY}
    - LANGFUSE_HOST=http://langfuse:3000
    - LOG_LEVEL=INFO
    - ENVIRONMENT=poc
  depends_on:
    - postgres
    - redis
    - qdrant
  restart: unless-stopped
  healthcheck:
    test: ["CMD", "curl", "-f", "http://localhost:8000/health"]
    interval: 30s
    timeout: 10s
    retries: 3
```

---

## 3. Конфигурация приложения

### 3.1. Settings (Pydantic Settings)

```python
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    # Database
    database_url: str                    # Read-write (метаданные, аудит)
    database_url_ro: str                 # Read-only (SQL executor для отчётов)
    
    # Redis
    redis_url: str = "redis://localhost:6379/0"
    session_ttl: int = 3600              # 1 час

    # Qdrant
    qdrant_url: str = "http://localhost:6333"
    qdrant_collection_kb: str = "kb_chunks"
    qdrant_collection_tickets: str = "sd_tickets"
    qdrant_timeout: int = 2              # секунды
    
    # Keycloak
    keycloak_url: str
    keycloak_realm: str
    keycloak_client_id: str
    
    # LLM
    openai_api_key: str
    openai_base_url: str = "https://api.openai.com/v1"  # Переопределяемо для self-hosted
    
    # Model versions
    model_planner: str = "gpt-4o"
    model_t2sql: str = "gpt-4o"
    model_insights: str = "gpt-4o-mini"
    model_rag_answer: str = "gpt-4o-mini"
    model_sd_ticket: str = "gpt-4o-mini"
    model_embedding: str = "bge-m3"
    
    # Langfuse
    langfuse_public_key: str = ""
    langfuse_secret_key: str = ""
    langfuse_host: str = "http://localhost:3000"
    
    # Guardrails
    max_input_length: int = 2000
    max_tool_calls: int = 5
    max_retries: int = 2
    tool_timeout: int = 30               # секунд
    sql_timeout: int = 20                # секунд
    sql_row_limit: int = 1000
    rate_limit_per_minute: int = 20
    
    # RAG
    chunk_size: int = 512
    chunk_overlap: int = 64
    retrieval_top_k: int = 10
    rerank_top_n: int = 5
    similarity_threshold: float = 0.3
    
    # General
    environment: str = "poc"             # poc | staging | production
    log_level: str = "INFO"
    
    class Config:
        env_file = ".env"
        env_file_encoding = "utf-8"
```

### 3.2. Переключение моделей

Все модели конфигурируются через environment variables, что позволяет:
- Переключаться между cloud API и self-hosted без изменения кода.
- A/B тестировать модели (например, `gpt-4o` vs `gpt-4o-mini` для t2sql).
- Использовать разные модели для разных окружений.

```bash
# Cloud API
OPENAI_API_KEY=sk-...
OPENAI_BASE_URL=https://api.openai.com/v1
MODEL_T2SQL=gpt-4o

# Self-hosted (vLLM / Ollama)
OPENAI_API_KEY=dummy
OPENAI_BASE_URL=http://gpu-server:8080/v1
MODEL_T2SQL=Qwen/Qwen2.5-Coder-32B
```

---

## 4. Секреты

### 4.1. Классификация

| Секрет | Где хранится (PoC) | Где хранится (Prod) |
|--------|--------------------|--------------------|
| `OPENAI_API_KEY` | `.env` (не в git) | Docker secrets / Vault |
| `DB_PASSWORD` | `.env` | Docker secrets / Vault |
| `DB_RO_PASSWORD` | `.env` | Docker secrets / Vault |
| `LANGFUSE_SECRET_KEY` | `.env` | Docker secrets / Vault |
| `KEYCLOAK_CLIENT_SECRET` (если нужен) | `.env` | Docker secrets / Vault |

### 4.2. Правила

- `.env` добавлен в `.gitignore`.
- В репозитории — только `.env.example` с плейсхолдерами.
- Для PoC допустим `.env`; для Docker deployment предпочтительны `Docker secrets`. Vault остаётся опциональным расширением.
- Секреты не логируются (sanitization в structured logging).
- Секреты не передаются в LLM промпты.

---

## 5. Запуск

### 5.1. Development

```bash
# 1. Копируем .env
cp .env.example .env
# Заполняем секреты

# 2. Поднимаем инфраструктуру
docker compose up -d postgres redis qdrant langfuse

# 3. Применяем миграции
alembic upgrade head

# 4. Индексируем KB (одноразово)
python -m copilot.scripts.index_kb --kb-dir ./data/kb/

# 5. Запускаем API
uvicorn copilot.main:app --reload --host 0.0.0.0 --port 8000

# 6. Подключаем Copilot UI к существующему frontend
# Copilot живёт как React-модуль в основном web-приложении
```

### 5.2. Docker Compose (полный стек)

```bash
docker compose up -d
# API: http://localhost:8000
# UI: через существующий frontend route / embedded entry points
# Langfuse: http://localhost:3000
```

### 5.3. Health Check

```python
@app.get("/health")
async def health():
    checks = {
        "postgres": await check_postgres(),
        "redis": await check_redis(),
        "qdrant": await check_qdrant(),
    }
    healthy = all(checks.values())
    return {"status": "ok" if healthy else "degraded", "checks": checks}
```

---

## 6. Структура проекта

```
copilot/
├── main.py                     # FastAPI app, middleware, routes
├── config.py                   # Settings (Pydantic)
├── dependencies.py             # DI: DB sessions, Redis, LLM clients
│
├── api/
│   ├── routes.py               # REST endpoints
│   ├── middleware.py            # Auth (Keycloak), rate limiter, logging
│   └── schemas.py              # Request/Response Pydantic models
│
├── agent/
│   ├── graph.py                # LangGraph definition
│   ├── nodes.py                # guard, agent_plan, tool_execute, respond, error
│   ├── state.py                # CopilotState TypedDict
│   └── prompts.py              # System prompts, tool descriptions
│
├── tools/
│   ├── report_tool.py          # report_tool (BaseTool)
│   ├── kb_search_tool.py       # kb_search_tool
│   ├── sd_create_tool.py       # sd_create_tool
│   └── sd_search_tool.py       # sd_search_tool
│
├── services/
│   ├── report/
│   │   ├── t2sql.py            # t2sql engine (LLM + schema)
│   │   ├── validator.py        # SQL AST validation, RLS injection
│   │   ├── executor.py         # SQL execution (read-only, timeout)
│   │   └── insights.py         # Insights generator (LLM)
│   ├── rag/
│   │   ├── retriever.py        # Vector search + reranking
│   │   ├── embedder.py         # Embedding service
│   │   └── answer.py           # Answer generation (LLM)
│   ├── servicedesk/
│   │   ├── deflection.py       # KB + similar tickets search
│   │   ├── ticket.py           # Ticket generation (LLM)
│   │   ├── dedup.py            # Duplicate detection
│   │   └── router.py           # Queue routing
│   └── guard/
│       ├── validator.py        # Input validation, sanitization
│       ├── injection.py        # Injection detection
│       └── classifier.py       # Intent classification
│
├── db/
│   ├── models.py               # SQLAlchemy models
│   ├── session.py              # DB sessions (async)
│   └── migrations/             # Alembic
│
├── storage/
│   ├── redis_store.py          # Session state operations
│
├── observability/
│   ├── langfuse_client.py      # Langfuse integration
│   ├── audit.py                # Audit log writer
│   └── logging.py              # Structured logging config
│
├── scripts/
│   ├── index_kb.py             # KB indexing script
│   └── seed_data.py            # Seed test data
│
├── frontend/
│   └── src/
│       └── modules/
│           └── copilot/
│               ├── api/        # HTTP client к copilot-api
│               ├── components/ # Панель Copilot, KB helper, SD modal
│               ├── hooks/      # useCopilot*, useKbHelper, useServiceDeskDraft
│               ├── routes/     # Встраивание в существующие страницы
│               └── types.ts    # UI-контракты
│
└── tests/
    ├── test_guard.py
    ├── test_agent.py
    ├── test_report.py
    ├── test_rag.py
    ├── test_servicedesk.py
    └── conftest.py
```

---

## 7. Версионирование

| Компонент | Версия (PoC) |
|-----------|-------------|
| Python | 3.11+ |
| FastAPI | 0.115+ |
| LangChain | 0.3+ |
| LangGraph | 0.2+ |
| Pydantic | 2.0+ |
| SQLAlchemy | 2.0+ (async) |
| asyncpg | 0.30+ |
| React | 18+ |
| Qdrant | 1.8+ |
| PostgreSQL | 15+ |
| Redis | 7+ |
| Langfuse | 2.0+ (self-hosted) |
