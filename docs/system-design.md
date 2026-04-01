# System Design: Copilot Agent для HR AI Platform

> Версия: 1.0 (PoC)
> Статус: Draft
> Связанные документы: [product-proposal.md](product-proposal.md), [governance.md](governance.md)

---

## 0. Навигация по пакету дизайна

Milestone 2 разбит на три слоя:

- `system-design.md` — основной архитектурный документ с ключевыми решениями, workflow и ограничениями.
- `diagrams/` — визуальные схемы, которые показывают систему на уровнях context/container/component/workflow/data flow.
- `specs/` — короткие технические спецификации по ключевым модулям, достаточные для перехода к реализации.

Быстрый маршрут для разработчика:

1. Прочитать этот документ целиком.
2. Открыть `diagrams/c4-container.md` и `diagrams/workflow.md`.
3. Для реализации брать контракты и ограничения из `specs/`.

---

## 1. Ключевые архитектурные решения

| # | Решение | Обоснование |
|---|---------|-------------|
| AD-1 | **LangGraph как оркестратор агента** | Граф состояний с явными переходами, поддержка циклов (retry), checkpointing, human-in-the-loop из коробки. |
| AD-2 | **Tool-based архитектура** — каждый модуль (report, kb, sd) реализован как tool, вызываемый агентом | Единый интерфейс вызова, LLM сам выбирает tool по intent; легко добавлять новые tools. |
| AD-3 | **Structured output** (Pydantic-схемы) на каждом LLM-вызове | Гарантирует парсимость ответа, снижает галлюцинации и упрощает валидацию. |
| AD-4 | **Qdrant как vector store** | Выделенная vector DB с HNSW и payload-фильтрами по `role_access`; retrieval-нагрузка отделена от PostgreSQL и масштабируется независимо. |
| AD-5 | **Guard-слой перед Agent Core** | Фильтрация injection, off-topic и валидация длины до вызова LLM снижают cost и attack surface. |
| AD-6 | **Redis для session state** | Быстрый доступ, TTL из коробки и достаточная производительность для краткоживущего conversational state. |
| AD-7 | **Langfuse для observability** | Полный трейсинг LLM-вызовов, cost tracking и eval pipeline в одном инструменте. |
| AD-8 | **React UI module в существующем frontend** | Платформа уже использует React; Copilot наследует текущий UX, маршрутизацию, auth-контекст и дизайн-систему без второго UI-стека. |
| AD-9 | **Read-only DB user + SQL AST validation** | Defense-in-depth для t2sql: даже если LLM сгенерирует DML, БД откажет, а валидатор заблокирует запрос раньше. |
| AD-10 | **Единый API-слой (FastAPI)** | Один сервис, один деплой и единая авторизация через Keycloak middleware упрощают PoC и ускоряют реализацию. |

---

## 2. Модули и их роли

### 2.1. Обзор модулей

```mermaid
flowchart LR
    subgraph FE["Frontend"]
        UI["**React UI Module**"]
    end

    subgraph BE["API & Orchestration"]
        API["**FastAPI Gateway**"]
        GUARD["**Guard / Router**"]
        AGENT["**Agent Core**"]
        ROUTER["Tool Router"]
    end

    subgraph TOOLS["Tools"]
        REPORT_TOOL["report_tool"]
        KB_TOOL["kb_search_tool"]
        SD_TOOL["sd_search_tool<br/>sd_create_tool"]
    end

    subgraph SERVICES["Services"]
        REPORT_SERVICE["**Report Copilot Service**"]
        RAG_SERVICE["**RAG Service**"]
        SD_SERVICE["**ServiceDesk Adapter**"]
    end

    subgraph PLATFORM["Platform"]
        DATA["**Data Layer**<br/>PostgreSQL / Qdrant / Redis"]
        OBS["**Observability**<br/>Langfuse / Logs / Audit"]
    end

    UI --> API
    API --> GUARD
    GUARD --> AGENT
    AGENT --> ROUTER

    ROUTER --> REPORT_TOOL
    ROUTER --> KB_TOOL
    ROUTER --> SD_TOOL

    REPORT_TOOL --> REPORT_SERVICE
    KB_TOOL --> RAG_SERVICE
    SD_TOOL --> SD_SERVICE

    REPORT_SERVICE --> DATA
    RAG_SERVICE --> DATA
    SD_SERVICE --> DATA

    AGENT --> OBS
    REPORT_SERVICE --> OBS
    RAG_SERVICE --> OBS
    SD_SERVICE --> OBS

    classDef frontend fill:#eef6ff,stroke:#2b6cb0,color:#12324a,stroke-width:1.5px;
    classDef backend fill:#f7f1ff,stroke:#6b46c1,color:#2d1b4d,stroke-width:1.5px;
    classDef tools fill:#fff7e6,stroke:#c05621,color:#4a2b0f,stroke-width:1.5px;
    classDef services fill:#edfdf2,stroke:#2f855a,color:#153826,stroke-width:1.5px;
    classDef platform fill:#f4f4f5,stroke:#52525b,color:#27272a,stroke-width:1.5px;

    class UI frontend;
    class API,GUARD,AGENT,ROUTER backend;
    class REPORT_TOOL,KB_TOOL,SD_TOOL tools;
    class REPORT_SERVICE,RAG_SERVICE,SD_SERVICE services;
    class DATA,OBS platform;
```

### 2.2. Описание модулей

| Модуль | Роль | Входы | Выходы |
|--------|------|-------|--------|
| **React UI Module** | UI-модуль Copilot в существующем frontend: иконка чат-бота открывает чат, где пользователь задаёт вопрос | Действие пользователя, текст вопроса, page context | HTTP-запрос к FastAPI |
| **FastAPI Gateway** | Единая точка входа API; авторизация (Keycloak), rate limiting, request logging | HTTP + JWT | Validated request + user context |
| **Guard / Router** | Валидация входа, sanitization, injection detection и классификация intent (`report / kb / sd / off-topic`) | User query + context | Validated query + intent или rejection |
| **Agent Core (LangGraph)** | Оркестрация запроса: decision / tool selection, retry/fallback и сборка финального ответа | Query + intent + user context | Structured response |
| **report_tool** | Tool-обёртка для Report Copilot Service | ReportRequest | ReportResponse |
| **kb_search_tool** | Tool-обёртка для RAG Service | KBSearchRequest | KBResponse |
| **sd_search_tool / sd_create_tool** | Tool-обёртки для ServiceDesk Adapter: `sd_search_tool` сначала проверяет, есть ли готовый ответ в KB, похожие известные инциденты и можно ли помочь без новой заявки; `sd_create_tool` формирует черновик заявки | SDRequest | Deflection result / ticket draft |
| **Report Copilot Service** | Построение отчёта: `ReportSpec -> t2sql -> validation -> execution -> insights` | NL query + user scope | Table + chart + insights + next steps |
| **t2sql Engine** | LLM-генерация SQL по schema whitelist | ReportSpec + schema | SQL string |
| **SQL Validator** | AST-проверка: `SELECT-only`, whitelist, RLS injection и limits | SQL + user claims | Validated SQL или rejection |
| **Report Executor** | Выполнение SQL read-only пользователем БД | Validated SQL | ResultSet |
| **Insights Generator** | LLM-генерация выводов и следующих шагов по данным отчёта | ResultSet + query context | Insights + next steps |
| **RAG Service** | Поиск по KB: `dense+sparse embedding -> Qdrant hybrid search -> reranking -> answer generation` | Query + user role | Answer + sources |
| **ServiceDesk Adapter** | Сначала пытается решить проблему без новой заявки: проверяет готовые ответы в KB, похожие инциденты и возможность self-service; если это не помогло, генерирует черновик заявки и определяет маршрут | Problem description + context | Deflection suggestion или ticket draft |
| **Data Layer** | Хранение витрин, vectors/payloads, session state и аудита | CRUD / query operations | Data |
| **Observability** | Трейсинг LLM, аудит действий, метрики, алерты | Events from all modules | Traces, logs, alerts |

---

## 3. Основной workflow выполнения запроса

### 3.1. Общий flow (LangGraph граф)

```mermaid
flowchart TD
    START([START])
    GUARD["**guard**<br/>validate + classify"]
    PLAN["**agent_plan**<br/>LLM selects tool + args"]
    EXEC["**tool_execute**<br/>invoke tool"]
    CHECK{"Tool success?"}
    RESPOND["**respond**<br/>format output"]
    RETRY["**retry_decide**"]
    FALLBACK["**fallback**"]
    ERROR["**ERROR_RESPONSE**"]
    END_NODE([END])

    START --> GUARD
    GUARD -->|valid input| PLAN
    GUARD -->|rejection| ERROR

    PLAN --> EXEC
    EXEC --> CHECK

    CHECK -->|yes| RESPOND
    CHECK -->|no| RETRY

    RETRY -->|retry_count < 2| PLAN
    RETRY -->|retry_count >= 2| FALLBACK
    FALLBACK --> ERROR

    RESPOND --> END_NODE
    ERROR --> END_NODE

    classDef core fill:#f7f1ff,stroke:#6b46c1,color:#2d1b4d,stroke-width:1.5px;
    classDef good fill:#edfdf2,stroke:#2f855a,color:#153826,stroke-width:1.5px;
    classDef warn fill:#fff7e6,stroke:#c05621,color:#4a2b0f,stroke-width:1.5px;
    classDef bad fill:#fff1f2,stroke:#b83280,color:#4a102a,stroke-width:1.5px;

    class GUARD,PLAN,EXEC core;
    class RESPOND,END_NODE good;
    class RETRY,FALLBACK warn;
    class ERROR bad;
```

### 3.2. Переходы между состояниями

| Из | В | Условие |
|----|---|---------|
| START | guard | Всегда |
| guard | agent_plan | Input валиден, intent определён |
| guard | ERROR_RESPONSE | Injection, off-topic, превышена длина |
| agent_plan | tool_execute | LLM выбрал tool и сформировал аргументы |
| tool_execute | respond | Tool вернул успешный результат |
| tool_execute | retry_decide | Tool вернул ошибку |
| retry_decide | agent_plan | retry_count < 2 (LLM переформулирует вызов) |
| retry_decide | fallback | retry_count >= 2 |
| respond | END | Финальный ответ сформирован |

### 3.3. Report Copilot — детальный flow

1. **guard** → валидация, intent = `report`
2. **agent_plan** → LLM выбирает `report_tool`, формирует `ReportSpec` (metrics, groupings, filters)
3. **report_tool** →
   - t2sql engine генерирует SQL по `ReportSpec` + schema whitelist
   - SQL Validator: AST-парсинг (SELECT-only, whitelist таблиц), инъекция RLS `WHERE`
   - Report Executor: выполнение SQL (read-only user, timeout 20s, limit 1000 rows)
   - Если SQL невалиден или executor error → retry (до 2 раз с уточнённым промптом)
   - Chart Selector: выбор одного из 3 типов визуализации (`bar`, `line`, `pie`) по форме результата; если данные не подходят для графика, остаётся только таблица
   - Insights Generator: LLM генерирует выводы + next steps по rows
4. **respond** → таблица + выбранный график + выводы + следующие шаги

### 3.4. RAG KB — детальный flow

1. **guard** → валидация, intent = `kb`
2. **agent_plan** → LLM выбирает `kb_search_tool`
3. **kb_search_tool** →
   - FAQ Fast Path: сначала поиск по списку частых вопросов через cosine similarity; при точном/high-confidence совпадении ответ возвращается сразу, без LLM
   - Query Decomposer: если в сообщении 2+ вопроса, запускается agentic RAG и запрос разбивается на подзапросы
   - Embedding query / subqueries через модель эмбеддингов
   - Hybrid search в Qdrant: dense + sparse retrieval, fusion (`top-K=20`, payload filter по `role_access`)
   - Reranking (cross-encoder, top-5 для каждого подзапроса)
   - LLM генерирует единый ответ по найденным чанкам с цитированием источников и покрывает все подзапросы
   - Если FAQ match не найден и чанков 0 → ответ «Не нашёл в KB» + предложение создать заявку
4. **respond** → ответ + ссылки на источники

### 3.5. ServiceDesk Copilot — детальный flow

1. **guard** → валидация, intent = `sd`
2. **agent_plan** → LLM сначала выбирает `sd_search_tool` для дефлекции; `sd_create_tool` доступен только после неуспешной дефлекции или явного ответа пользователя «не помогло»
3. **Дефлекция:**
   - `sd_search_tool` сначала проверяет, нет ли готового ответа в KB
   - Затем ищет похожие известные инциденты / заявки через Qdrant similarity search
   - Оценивает, можно ли помочь пользователю сразу, без новой заявки
   - Если найдено решение → предлагаем пользователю
   - Пользователь: «помогло» → END (дефлекция успешна)
   - Пользователь: «не помогло» → переход к созданию заявки
4. **Создание заявки:**
   - LLM генерирует текст заявки (structured output: title, description, category, priority)
   - Поиск дубликатов (embedding similarity, threshold)
   - Определение маршрута (LLM category → rule-based queue mapping)
   - Показ пользователю для подтверждения (human-in-the-loop)
   - После подтверждения → создание тикета
5. **respond** → draft заявки или подтверждение создания

---

## 4. Архитектурные инварианты и точки контроля

Ниже перечислены контрольные точки, через которые проходит каждый запрос. Они фиксируют не только happy path, но и требования к качеству, безопасности и стоимости.

| Этап | Контрольная точка | Что проверяется | Действие при нарушении |
|------|-------------------|-----------------|------------------------|
| Gateway | `auth_check` | JWT валиден, role/scope извлечены | `401/403`, запрос не идёт в агент |
| Gateway | `rate_limit_check` | Лимит запросов на пользователя не превышен | `429`, запрос не идёт в агент |
| Guard | `input_validation` | Длина, допустимые символы, базовая sanitization | `400`, запрос отклоняется |
| Guard | `injection_check` | Prompt injection, jailbreak, data exfiltration patterns | `400`, запрос отклоняется и логируется |
| Guard | `intent_gate` | Запрос относится к одному из поддерживаемых сценариев | Мягкий отказ с объяснением области применения |
| Planner | `tool_choice_gate` | Выбран только разрешённый tool для данного intent | Retry planner или fail-fast |
| Tool Layer | `schema_validation` | Аргументы tool соответствуют Pydantic-схеме | Retry planner с ошибкой в контексте |
| Report Service | `sql_policy_gate` | SQL — только `SELECT`, только whitelist, с RLS и лимитами | SQL блокируется, уходит на retry/fallback |
| Retrieval | `retrieval_quality_gate` | Есть чанки выше порога релевантности и доступ по роли | Возврат `no_answer`, предложение альтернативы |
| ServiceDesk | `confirmation_gate` | Side effect подтверждён пользователем | Без подтверждения тикет не создаётся |
| Response | `output_guard` | Нет PII, есть источники для KB-ответа, ответ укладывается в UI-формат | Ответ упрощается или блокируется |
| Observability | `trace_audit_gate` | Создан audit event и trace/span | При сбое observability пользовательский поток не ломается |

Инварианты PoC:

- LLM не имеет прямого доступа к БД и внешним side-effecting API.
- Все LLM-вызовы, которые управляют логикой, используют structured output.
- Любой side effect либо детерминирован и безопасен, либо подтверждается пользователем.
- Любой доступ к данным идёт с учётом роли и scope пользователя.
- Потеря observability допустима, потеря контроля доступа и guardrails недопустима.

---

## 5. State / Memory / Context Handling

### 5.1. Session State (Redis)

```json
{
  "session_id": "uuid",
  "user_id": "user@company.com",
  "role": "recruiter",
  "scope": {"org_id": 42, "team_ids": [1, 2]},
  "created_at": "2026-01-15T10:00:00Z",
  "ttl": 3600,
  "conversation_history": [
    {"role": "user", "content": "...", "timestamp": "..."},
    {"role": "assistant", "content": "...", "timestamp": "..."}
  ],
  "current_tool_state": {
    "deflection_offered": true,
    "deflection_sources": ["kb:doc-123"],
    "retry_count": 0
  }
}
```

| Параметр | Значение | Обоснование |
|----------|----------|-------------|
| TTL сессии | 1 час | Достаточно для рабочей сессии; очищает стейт после ухода |
| Макс. история | 10 сообщений | Снижает размер контекста и стоимость вызова |
| Хранилище | Redis | Быстрый r/w, TTL из коробки |

### 5.2. Context Budget (LLM)

| Компонент контекста | Бюджет токенов | Примечание |
|---------------------|---------------|------------|
| System prompt | ~500 | Инструкции + роль + ограничения в сжатом виде |
| Schema whitelist (t2sql) | ~250 | Только нужная витрина и ключевые поля |
| Tool definitions | ~350 | Краткие JSON-схемы tools |
| Conversation history | ~800 | Последние сообщения (sliding window) |
| Retrieved KB chunks | ~1 000 | Top-5 чанков после усечения / compaction |
| Tool results | ~700 | Компактный результат выполнения tool |
| **Итого (input)** | **~3 600** | Целевой бюджет для одного вызова |
| **Output** | **~800** | Краткий ответ LLM |
| **Всего** | **~4 400** | Агрессивный budget для PoC и контроля cost |

### 5.3. Memory Policy

- **Stateless между сессиями** — Copilot не запоминает прошлые разговоры после истечения TTL.
- **Stateful внутри сессии** — история переписки хранится в Redis, передаётся в контекст LLM.
- **Нет long-term user memory** — в PoC не сохраняем предпочтения пользователей. В проде — возможное расширение.
- **KB — read-only** — агент не модифицирует базу знаний.

### 5.4. LangGraph State Schema

```python
class CopilotState(TypedDict):
    # Входные данные
    user_query: str
    user_context: UserContext  # user_id, role, scope, session_id
    intent: Optional[str]  # report | kb | sd | None

    # LLM-состояние
    messages: list[BaseMessage]  # LangGraph message history
    current_tool: Optional[str]
    tool_result: Optional[dict]

    # Control flow
    retry_count: int
    error: Optional[str]
    should_deflect: Optional[bool]

    # Выходные данные
    response: Optional[CopilotResponse]
```

---

## 6. Retrieval-контур (RAG)

### 6.1. Indexing Pipeline (офлайн)

```mermaid
flowchart TD
    DOCS["KB Documents<br/>Markdown only (.md)"]
    LOADER["Loader<br/>парсинг документов"]
    CHUNKER["Chunker<br/>512 tokens, overlap 64"]
    EMBEDDER["Embedder<br/>модель эмбеддингов"]
    QDRANT_STORE["Qdrant Collection<br/>vectors + payload<br/>source_id, title, role_access"]

    DOCS --> LOADER
    LOADER --> CHUNKER
    CHUNKER --> EMBEDDER
    EMBEDDER --> QDRANT_STORE

    classDef source fill:#eef6ff,stroke:#2b6cb0,color:#12324a,stroke-width:1.5px;
    classDef process fill:#edfdf2,stroke:#2f855a,color:#153826,stroke-width:1.5px;
    classDef storage fill:#f4f4f5,stroke:#52525b,color:#27272a,stroke-width:1.5px;

    class DOCS source;
    class LOADER,CHUNKER,EMBEDDER process;
    class QDRANT_STORE storage;
```

### 6.2. Retrieval Pipeline (онлайн)

```mermaid
flowchart TD
    QUERY["User Query"]
    FAQ["FAQ Fast Path<br/>cosine match по curated FAQ<br/>при точном совпадении ответ без LLM"]
    FAQ_CHECK{"FAQ hit?"}
    FAQ_ANSWER["Return FAQ Answer"]
    DECOMPOSER["Query Rewriter / Decomposer<br/>переформулировка или разбиение на подзапросы"]
    EMBEDDER_ONLINE["Embedder<br/>та же модель, что при indexing"]
    QDRANT_SEARCH["Qdrant Hybrid Search<br/>dense + sparse, top-K=20<br/>payload filter по role_access"]
    RERANKER["Reranker<br/>cross-encoder, top-5"]
    ANSWER_GEN["Answer Generation<br/>LLM + source citations"]

    QUERY --> FAQ
    FAQ --> FAQ_CHECK
    FAQ_CHECK -->|yes| FAQ_ANSWER
    FAQ_CHECK -->|no| DECOMPOSER
    DECOMPOSER --> EMBEDDER_ONLINE
    EMBEDDER_ONLINE --> QDRANT_SEARCH
    QDRANT_SEARCH --> RERANKER
    RERANKER --> ANSWER_GEN

    classDef source fill:#eef6ff,stroke:#2b6cb0,color:#12324a,stroke-width:1.5px;
    classDef process fill:#edfdf2,stroke:#2f855a,color:#153826,stroke-width:1.5px;
    classDef decision fill:#fff7e6,stroke:#c05621,color:#4a2b0f,stroke-width:1.5px;
    classDef answer fill:#f7f1ff,stroke:#6b46c1,color:#2d1b4d,stroke-width:1.5px;

    class QUERY source;
    class FAQ,DECOMPOSER,EMBEDDER_ONLINE,QDRANT_SEARCH,RERANKER process;
    class FAQ_CHECK decision;
    class FAQ_ANSWER,ANSWER_GEN answer;
```

### 6.3. Параметры

| Параметр | Значение | Обоснование |
|----------|----------|-------------|
| Chunk size | 512 токенов | Баланс между контекстом и гранулярностью |
| Chunk overlap | 64 токена | Сохраняет связность на границах |
| Embedding model | `bge-m3` | Единая multilingual embedding model для KB, FAQ fast path и similar incident search |
| FAQ fast path | cosine match по curated FAQ | Позволяет закрывать частые вопросы без вызова LLM |
| Vector store | Qdrant collection | Отдельный retrieval-контур с payload filters и hybrid fusion |
| Vector index | HNSW (Qdrant) | Быстрый approximate NN search |
| Top-K retrieval | 20 | Повышает recall перед reranking и полезен для multi-question retrieval |
| Retrieval mode | Hybrid (dense + sparse) | Баланс semantic matching и lexical matching |
| Top-N после reranking | 5 | Укладывается в context budget |
| Reranker | Cross-encoder (bge-reranker-v2-m3 или аналог) | Повышает precision на ~15-20% vs embedding-only |
| Similarity threshold | 0.3 (cosine) | Отсекает нерелевантные чанки |
| Role-based filtering | payload.role_access ∩ user.roles ≠ ∅ | Payload filtering на уровне retrieval |

---

## 7. Tool / API интеграции

### 7.1. Контракты Tools

Все tools реализуют единый интерфейс LangChain `BaseTool`:

#### report_tool

```python
class ReportToolInput(BaseModel):
    query: str              # Исходный запрос пользователя
    metrics: list[str]      # Запрошенные метрики
    group_by: list[str]     # Группировки
    filters: dict           # Фильтры
    limit: int = 100        # Лимит строк в ответе

class ReportToolOutput(BaseModel):
    success: bool
    table: list[dict]       # Данные таблицы
    sql: str                # Сгенерированный SQL (для аудита)
    chart_spec: Optional[dict]  # Конфигурация графика для UI
    insights: str           # Выводы
    next_steps: list[str]   # Рекомендуемые следующие шаги
    row_count: int
    error: Optional[str]
```

#### kb_search_tool

```python
class KBSearchInput(BaseModel):
    query: str              # Вопрос пользователя
    page_context: Optional[str]  # Контекст страницы (для «?» кнопки)

class KBSearchOutput(BaseModel):
    success: bool
    answer: str             # Ответ на вопрос
    sources: list[Source]   # Список источников (id, title, snippet)
    confidence: float       # Оценка уверенности (0-1)
    no_answer: bool
    error: Optional[str]
```

#### sd_create_tool

```python
class SDCreateInput(BaseModel):
    description: str        # Описание проблемы от пользователя
    page_context: str       # Текущая страница
    error_context: Optional[str]  # Ошибка (если есть)
    tried_solutions: list[str]    # Что уже попробовали

class SDCreateOutput(BaseModel):
    success: bool
    ticket_draft: TicketDraft  # title, description, category, priority
    duplicates: list[SimilarTicket]  # Похожие заявки
    suggested_queue: str       # Предложенная очередь
    needs_confirmation: bool   # Всегда True (human-in-the-loop)
    error: Optional[str]
```

#### sd_search_tool

Сначала проверяет, нет ли готового ответа в KB, похожих известных инцидентов и возможности помочь пользователю без создания новой заявки.

```python
class SDSearchInput(BaseModel):
    description: str        # Описание проблемы

class SDSearchOutput(BaseModel):
    success: bool
    kb_suggestions: list[KBSuggestion]  # Решения из KB
    similar_tickets: list[SimilarTicket]  # Похожие заявки
    deflection_possible: bool  # Есть ли решение
    error: Optional[str]
```

### 7.2. Внешние интеграции

| Интеграция | Протокол | Timeout | Retry | Side effects |
|------------|----------|---------|-------|-------------|
| **LLM API** (OpenAI-compatible) | HTTPS | 30s | 3 (exp. backoff) | Нет (stateless) |
| **PostgreSQL** (витрины) | TCP/SQL | 20s | 1 (на уровне connection pool) | Нет (read-only) |
| **Qdrant** | HTTP/gRPC | 2s | 1 | Нет (read-only query path) |
| **Redis** | TCP | 2s | 2 | Запись session state |
| **Keycloak** | HTTPS (OIDC) | 5s | 2 | Нет (token validation) |
| **Langfuse** | HTTPS | 5s (async) | 3 (async, fire-and-forget) | Запись traces |

### 7.3. Защита интеграций

- Все secrets — через environment variables (не в коде, не в конфигах).
- LLM API key хранится в `Docker secrets` (или во внешнем Vault, если он уже есть в инфраструктуре) и в `.env` для локального PoC.
- Database credentials — отдельный read-only user для executor; read-write для метаданных.
- Rate limiting — на уровне FastAPI middleware: 20 req/min на пользователя.

---

## 8. Failure Modes, Fallback и Guardrails

### 8.1. Failure Modes

| Failure | Детект | Fallback | Пользователь видит |
|---------|--------|----------|---------------------|
| **LLM API недоступен** | Timeout / HTTP 5xx | Retry 3x (exp. backoff); если все failed → graceful degradation | «Сервис временно недоступен, попробуйте позже» |
| **LLM галлюцинация (t2sql)** | SQL Validator отклоняет SQL | Retry с уточнённым промптом (до 2 раз) | «Не удалось построить отчёт, попробуйте переформулировать запрос» |
| **SQL executor timeout** | > 20s | Прерывание запроса | «Запрос слишком сложный, попробуйте сузить фильтры» |
| **SQL возвращает 0 строк** | len(rows) == 0 | Нет fallback; генерируем объяснение | «По вашему запросу данных не найдено. Возможная причина: [RLS scope / фильтры]» |
| **KB retrieval — нет релевантных чанков** | similarity < threshold для всех | Нет fallback | «Не нашёл ответ в базе знаний. Хотите создать заявку?» |
| **Prompt injection detected** | Guard regex + classifier | Блокировка запроса | «Запрос не может быть обработан» |
| **Redis недоступен** | Connection error | In-memory fallback (без persistence) | Пользователь не замечает, но сессия может потеряться |
| **Langfuse недоступен** | Async error | Skip tracing (fire-and-forget) | Пользователь не замечает |
| **Rate limit exceeded** | Counter > threshold | HTTP 429 | «Превышен лимит запросов, подождите» |
| **Chart builder error** | Visualization build error | Возвращаем таблицу без графика | Отчёт без визуализации |

### 8.2. Guardrails

| Guardrail | Уровень | Описание |
|-----------|---------|----------|
| **Input length** | Guard | Макс. 2 000 символов |
| **Input sanitization** | Guard | Удаление управляющих символов, фильтрация injection-паттернов |
| **Intent classification** | Guard | Off-topic → отклонение с пояснением |
| **SQL whitelist** | SQL Validator | Только таблицы и поля из whitelist |
| **SQL SELECT-only** | SQL Validator | AST-проверка: запрет DDL/DML |
| **SQL RLS injection** | SQL Validator | Авто-добавление WHERE из user claims |
| **SQL row limit** | Executor | Default 1 000 строк |
| **SQL timeout** | Executor | 20 секунд |
| **Read-only DB user** | Executor | Defense-in-depth |
| **Structured output** | Agent Core | Pydantic-валидация всех LLM-ответов |
| **Output PII filter** | Respond | Проверка ответа на наличие PII перед отправкой |
| **Tool call limit** | Agent Core | Макс. 5 tool calls на запрос |
| **Context budget** | Agent Core | Sliding window для conversation history |
| **Human-in-the-loop** | SD Copilot | Подтверждение перед созданием заявки |
| **Rate limiting** | Gateway | 20 req/min на пользователя |
| **Cost tracking** | Observability | Алерт при 80% месячного бюджета |

### 8.3. Retry Policy

| Компонент | Макс. retries | Стратегия | Backoff |
|-----------|--------------|-----------|---------|
| LLM API call | 3 | Тот же промпт | Exponential (1s, 2s, 4s) |
| t2sql generation | 2 | Уточнённый промпт с ошибкой | Нет (мгновенно) |
| SQL execution | 1 | Тот же SQL | Нет |
| Qdrant hybrid search | 1 | Тот же запрос | Нет |
| Redis | 2 | Тот же запрос | Linear (100ms) |
| Langfuse | 3 | Fire-and-forget async | Exponential (1s, 2s, 4s) |

---

## 9. Технические и операционные ограничения

### 9.1. Latency

| Операция | Target p95 | Breakdown |
|----------|-----------|-----------|
| **Report Copilot (e2e)** | ≤ 15s | Guard (200ms) + t2sql LLM (3s) + validation (100ms) + SQL exec (5s) + Insights LLM (3s) + formatting (200ms) |
| **KB answer (e2e)** | ≤ 5s | Guard (200ms) + embedding (300ms) + Qdrant hybrid search (200ms) + reranking (500ms) + LLM answer (3s) |
| **SD ticket create (e2e)** | ≤ 10s | Guard (200ms) + deflection search (2s) + LLM ticket gen (3s) + dedup (1s) + routing (500ms) |
| **Single LLM call** | ≤ 5s | Зависит от модели и размера контекста |
| **Single tool call** | ≤ 3s | Без учёта LLM внутри tool |

### 9.2. Cost

| Ресурс | Лимит (PoC) |
|--------|-------------|
| LLM токены / месяц | ≤ $300 (cloud API) или self-hosted GPU |
| Средний cost на запрос (report) | ~$0.03-0.05 (2-3 LLM calls × ~3K tokens) |
| Средний cost на запрос (KB) | ~$0.01-0.02 (1 LLM call + embedding) |
| Средний cost на запрос (SD) | ~$0.02-0.04 (1-2 LLM calls + embedding) |
| Инфраструктура | Существующий docker-compose стек |

### 9.3. Reliability

| Параметр | Target |
|----------|--------|
| Uptime сервиса Copilot | ≥ 99% |
| Data durability (отчёты, заявки) | PostgreSQL (не теряем метаданные и аудит) |
| Session durability | Best-effort (Redis TTL, допустима потеря) |
| Trace durability | Best-effort (async, допустима потеря) |

### 9.4. Scalability (PoC)

- **Concurrent users:** до 10 (PoC).
- **Горизонтальное масштабирование:** не требуется на PoC; FastAPI + uvicorn workers.
- **Bottleneck:** LLM API latency (не масштабируется горизонтально на стороне клиента).

---

## 10. Security Model

### 10.1. Периметр безопасности

```mermaid
flowchart TD
    INTERNET["Internet / Browser"]
    KEYCLOAK["Keycloak<br/>OIDC, AuthN/AuthZ"]
    GATEWAY["FastAPI Gateway<br/>rate limit, auth, input validation"]
    GUARD["Guard<br/>injection detection, intent validation"]
    AGENT["Agent Core<br/>structured output, tool call limits"]
    DB["PostgreSQL (RO)<br/>read-only access"]
    QDRANT_SEC["Qdrant<br/>payload filters, retrieval scope"]

    INTERNET --> KEYCLOAK
    KEYCLOAK -->|JWT claims: user_id, role, scope| GATEWAY
    GATEWAY -->|validated request| GUARD
    GUARD -->|clean query| AGENT
    AGENT --> DB
    AGENT --> QDRANT_SEC

    classDef edge fill:#eef6ff,stroke:#2b6cb0,color:#12324a,stroke-width:1.5px;
    classDef control fill:#fff7e6,stroke:#c05621,color:#4a2b0f,stroke-width:1.5px;
    classDef core fill:#f7f1ff,stroke:#6b46c1,color:#2d1b4d,stroke-width:1.5px;
    classDef data fill:#f4f4f5,stroke:#52525b,color:#27272a,stroke-width:1.5px;

    class INTERNET,KEYCLOAK edge;
    class GATEWAY,GUARD control;
    class AGENT core;
    class DB,QDRANT_SEC data;
```

### 10.2. Принцип наименьших привилегий

- LLM **не имеет** прямого доступа к БД — только через tools с валидацией.
- SQL executor работает от **read-only DB user**.
- KB retrieval фильтрует по **role_access** из токена.
- Agent Core ограничен **5 tool calls** на запрос.
- Copilot **не может** модифицировать KB, витрины, пользователей.

---

## 11. Ссылки на детальные спецификации

| Спецификация | Документ |
|-------------|----------|
| Retriever (RAG) | [specs/retriever.md](specs/retriever.md) |
| Tools / APIs | [specs/tools-and-apis.md](specs/tools-and-apis.md) |
| Memory / Context | [specs/memory-and-context.md](specs/memory-and-context.md) |
| Agent / Orchestrator | [specs/agent-orchestrator.md](specs/agent-orchestrator.md) |
| Serving / Config | [specs/serving-and-config.md](specs/serving-and-config.md) |
| Observability / Evals | [specs/observability-and-evals.md](specs/observability-and-evals.md) |
| Диаграммы | [diagrams/](diagrams/) |
