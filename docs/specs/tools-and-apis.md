# Spec: Tools / APIs

> Ответственность: Контракты всех tools, обработка ошибок, timeout, side effects, защита

---

## 1. Архитектура Tool Layer

Все tools реализуют интерфейс LangChain `BaseTool` и регистрируются в Agent Core (LangGraph).
Agent Core (Planner) выбирает tool на основе intent и контекста, формирует аргументы через structured output.

```python
# Базовый контракт
class CopilotTool(BaseTool):
    name: str
    description: str           # Описание для LLM (tool selection)
    args_schema: type[BaseModel]  # Pydantic schema входных данных
    
    def _run(self, **kwargs) -> BaseModel:
        """Синхронный вызов tool."""
        ...
    
    async def _arun(self, **kwargs) -> BaseModel:
        """Асинхронный вызов tool (основной)."""
        ...
```

---

## 2. report_tool

### Назначение
Построение аналитических отчётов по естественноязыковому запросу через t2sql pipeline.

### Контракт

```python
class ReportToolInput(BaseModel):
    query: str                    # Исходный запрос пользователя
    metrics: list[str]            # Запрошенные метрики (e.g. ["count_candidates", "avg_score"])
    group_by: list[str] = []      # Группировки (e.g. ["vacancy_title", "status"])
    filters: dict[str, Any] = {}  # Фильтры (e.g. {"status": "active"})
    limit: int = Field(default=100, le=1000)  # Лимит строк
    
class ReportToolOutput(BaseModel):
    success: bool
    table: list[dict[str, Any]]    # Данные таблицы
    row_count: int
    sql: str                       # SQL (для аудита; не показывается user, кроме admin)
    chart_spec: Optional[dict[str, Any]]  # Конфигурация графика для отрисовки в UI
    insights: str                  # Выводы (LLM-generated)
    next_steps: list[str]          # Рекомендуемые следующие шаги
    error: Optional[str]           # Описание ошибки (если success=False)
```

### Внутренний pipeline

```
ReportToolInput
    │
    ▼
┌──────────────────┐
│ 1. Schema Lookup │  — Загрузка whitelist витрины: таблицы, поля, типы
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ 2. t2sql Engine  │  — LLM генерирует SQL по ReportSpec + schema
│    (LLM call)    │     Structured output → SQL string
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ 3. SQL Validator  │  — AST-парсинг (sqlparse):
│                   │    ✓ SELECT-only
│                   │    ✓ Только whitelist таблицы/поля
│                   │    ✓ Нет подзапросов к неразрешённым таблицам
│                   │    ✓ Инъекция RLS WHERE из user claims
│                   │    ✓ LIMIT ≤ 1000
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ 4. SQL Executor   │  — Read-only DB user
│                   │    Timeout: 20s
│                   │    Connection pool: отдельный для Copilot
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ 5. Insights Gen   │  — LLM анализирует rows + query context
│    (LLM call)     │    Structured output: insights + next_steps
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ 6. Chart Builder │  — Построение chart spec
│    (optional)    │    для отрисовки в React UI
└──────────────────┘
```

### Ошибки и fallback

| Ошибка | Код | Retry | Fallback |
|--------|-----|-------|----------|
| t2sql сгенерировал невалидный SQL | INVALID_SQL | Да (до 2 раз, с контекстом ошибки) | «Не удалось построить отчёт» |
| SQL execution timeout (>20s) | SQL_TIMEOUT | Нет | «Запрос слишком сложный» |
| SQL вернул 0 строк | EMPTY_RESULT | Нет | Объяснение (RLS / фильтры) |
| LLM API недоступен | LLM_UNAVAILABLE | Да (3x exp backoff) | «Сервис временно недоступен» |
| Chart build failed | CHART_ERROR | Нет | Отчёт без графика |

### Side effects

- **Запись в audit_log**: SQL-текст, whitelist-статус, row_count, latency.
- **Langfuse trace**: t2sql LLM call + insights LLM call.

---

## 3. kb_search_tool

### Назначение
Поиск ответа в базе знаний (KB) по вопросу пользователя.

### Контракт

```python
class KBSearchInput(BaseModel):
    query: str                        # Вопрос пользователя
    page_context: Optional[str] = None  # Контекст страницы (для кнопки «?»)

class KBSearchOutput(BaseModel):
    success: bool
    answer: str                       # Ответ на вопрос
    sources: list[SourceRef]          # Источники
    confidence: float                 # 0.0-1.0
    no_answer: bool                   # True если ответ не найден
    error: Optional[str]

class SourceRef(BaseModel):
    source_id: str
    title: str
    snippet: str                      # ≤200 chars
```

### Ошибки и fallback

| Ошибка | Код | Retry | Fallback |
|--------|-----|-------|----------|
| 0 релевантных чанков | NO_CHUNKS | Нет | «Не нашёл в KB» + предложение создать заявку |
| Embedding API error | EMBED_ERROR | Да (3x) | «Сервис временно недоступен» |
| Reranker недоступен | RERANK_ERROR | Нет | Top-5 по vector similarity (без reranking) |
| LLM API error | LLM_UNAVAILABLE | Да (3x) | «Сервис временно недоступен» |
| Qdrant timeout | VECTOR_DB_TIMEOUT | Да (1x) | «Сервис временно недоступен» |

### Side effects

- **Langfuse trace**: embedding + answer gen LLM calls.
- **Audit log**: query, chunk_count, source_ids, confidence.

---

## 4. sd_search_tool

### Назначение
Поиск решения перед созданием заявки (дефлекция): сначала проверяет, нет ли готового ответа в KB, похожих уже известных инцидентов и можно ли помочь пользователю сразу, без новой заявки.

### Контракт

```python
class SDSearchInput(BaseModel):
    description: str                  # Описание проблемы

class SDSearchOutput(BaseModel):
    success: bool
    kb_suggestions: list[KBSuggestion]
    similar_tickets: list[SimilarTicket]
    deflection_possible: bool         # Есть ли решение
    error: Optional[str]

class KBSuggestion(BaseModel):
    answer: str
    source_id: str
    title: str
    confidence: float

class SimilarTicket(BaseModel):
    ticket_id: str
    title: str
    status: str                       # resolved | open | in_progress
    resolution: Optional[str]         # Решение (если resolved)
    similarity: float
```

### Ошибки и fallback

| Ошибка | Код | Retry | Fallback |
|--------|-----|-------|----------|
| KB search failed | KB_ERROR | Да (1x) | Пропускаем KB, только similar tickets |
| Similar tickets search failed | SIMILAR_ERROR | Нет | Пропускаем similar, только KB |
| Оба failed | BOTH_ERROR | Нет | `deflection_possible=False`, переходим к созданию заявки |

---

## 5. sd_create_tool

### Назначение
Генерация и создание заявки в ServiceDesk.

### Контракт

```python
class SDCreateInput(BaseModel):
    description: str                  # Описание проблемы
    page_context: str                 # Текущая страница
    error_context: Optional[str] = None  # Текст ошибки (если есть)
    tried_solutions: list[str] = []   # Что пользователь уже попробовал

class SDCreateOutput(BaseModel):
    success: bool
    ticket_draft: TicketDraft
    duplicates: list[SimilarTicket]   # Потенциальные дубликаты
    suggested_queue: str              # Предложенная очередь/команда
    needs_confirmation: bool = True   # Всегда True (human-in-the-loop)
    error: Optional[str]

class TicketDraft(BaseModel):
    title: str                        # Заголовок заявки (≤120 chars)
    description: str                  # Полное описание
    category: str                     # Категория (из predefined list)
    priority: str                     # low | medium | high | critical
    context: dict[str, str]           # Системный контекст (page, error, etc.)
```

### Категории заявок (predefined)

```python
TICKET_CATEGORIES = [
    "access",           # Проблемы с доступом
    "bug",              # Ошибки в работе платформы
    "data",             # Проблемы с данными
    "integration",      # Проблемы с интеграциями (Huntflow, hh.ru)
    "feature_request",  # Запрос на новую функциональность
    "other",            # Прочее
]
```

### Ошибки и fallback

| Ошибка | Код | Retry | Fallback |
|--------|-----|-------|----------|
| LLM не смог сгенерировать заявку | GEN_ERROR | Да (2x) | Шаблонная заявка с description пользователя |
| Dedup search failed | DEDUP_ERROR | Нет | Создаём без проверки дубликатов |
| Routing failed | ROUTE_ERROR | Нет | Default queue |

### Side effects

- **Создание тикета** (после подтверждения пользователем) — запись в SD-систему.
- **Audit log**: ticket_id, category, priority, deflected (yes/no).
- **Langfuse trace**: ticket gen LLM call.

---

## 6. Общие параметры защиты

| Параметр | Значение | Применяется к |
|----------|----------|--------------|
| Max input length | 2 000 chars | Все tools |
| Max tool calls per request | 5 | Agent Core |
| Tool execution timeout | 30s (суммарно на tool) | Все tools |
| Structured output validation | Pydantic | Все LLM-ответы внутри tools |
| PII filter on output | Regex + heuristic | report_tool, kb_search_tool |
| Rate limit | 20 req/min per user | На уровне Gateway |

---

## 7. Tool Descriptions (для LLM tool selection)

```python
TOOL_DESCRIPTIONS = {
    "report_tool": (
        "Построение аналитических отчётов по данным HR-платформы. "
        "Используй для запросов о вакансиях, кандидатах, воронке найма, "
        "статистике и метриках. Возвращает таблицу, график и аналитические выводы."
    ),
    "kb_search_tool": (
        "Поиск ответа в базе знаний HR-платформы. "
        "Используй для вопросов о работе платформы, инструкциях, регламентах, "
        "значении терминов и процедурах. Возвращает ответ со ссылками на источники."
    ),
    "sd_search_tool": (
        "Поиск решения проблемы перед созданием заявки. "
        "Используй когда пользователь сообщает о проблеме — сначала проверь, "
        "нет ли готового ответа в KB, похожих известных инцидентов и возможности "
        "помочь без новой заявки. Если решение найдено, предложи его пользователю."
    ),
    "sd_create_tool": (
        "Создание заявки в ServiceDesk. "
        "Используй ТОЛЬКО если sd_search_tool не нашёл решения или пользователь "
        "подтвердил, что предложенное решение не помогло. Генерирует заявку для подтверждения."
    ),
}
```
