# Spec: Observability / Evals

> Ответственность: Метрики, логи, трейсы, evaluation pipeline

---

## 1. Три столпа наблюдаемости

```mermaid
flowchart TD
    OBS["**Observability**"]

    LOGS["**Logs**<br/>Structured JSON -> ELK / Loki"]
    TRACES["**Traces**<br/>Langfuse"]
    METRICS["**Metrics**<br/>Computed from logs + traces"]
    AUDIT["**Audit Log**<br/>PostgreSQL / copilot_audit_log"]
    EVALS["**Eval Pipeline**<br/>Offline evaluation + quality monitoring"]

    OBS --> LOGS
    OBS --> TRACES
    OBS --> METRICS
    OBS --> AUDIT
    OBS --> EVALS

    classDef core fill:#f7f1ff,stroke:#6b46c1,color:#2d1b4d,stroke-width:1.5px;
    classDef pillar fill:#eef6ff,stroke:#2b6cb0,color:#12324a,stroke-width:1.5px;
    classDef support fill:#edfdf2,stroke:#2f855a,color:#153826,stroke-width:1.5px;

    class OBS core;
    class LOGS,TRACES,METRICS pillar;
    class AUDIT,EVALS support;
```

---

## 2. Structured Logging

### 2.1. Формат

Все логи — JSON, для машинного парсинга и агрегации.

```python
import structlog

logger = structlog.get_logger()

# Пример лог-записи
logger.info(
    "tool_executed",
    session_id="abc-123",
    user_id="recruiter@company.com",
    role="recruiter",
    tool_name="report_tool",
    latency_ms=3200,
    success=True,
    row_count=42,
)
```

```json
{
  "timestamp": "2026-01-15T10:05:23.456Z",
  "level": "info",
  "event": "tool_executed",
  "session_id": "abc-123",
  "user_id": "recruiter@company.com",
  "role": "recruiter",
  "tool_name": "report_tool",
  "latency_ms": 3200,
  "success": true,
  "row_count": 42,
  "service": "copilot-api",
  "environment": "poc"
}
```

### 2.2. Уровни логирования

| Уровень | Когда | Примеры |
|---------|-------|---------|
| **DEBUG** | Детальная отладка (только dev) | Промпты LLM, raw tool args |
| **INFO** | Каждое значимое событие | Tool executed, SQL generated, KB search, ticket created |
| **WARN** | Аномалии, не блокирующие | SQL blocked by validator, injection pattern detected, rate limit near threshold |
| **ERROR** | Сбои | LLM API timeout, DB connection error, unhandled exception |

### 2.3. Что логируется / не логируется

**Логируется:**
- `session_id`, `user_id`, `role` — идентификация запроса
- `intent`, `tool_name`, `action_type` — что делал Copilot
- SQL-текст + whitelist status (pass/reject)
- Row count, latency, success/error
- KB source_ids, chunk_count, confidence
- Ticket category, priority, deflected (yes/no)
- LLM model, token count (input/output), cost

**НЕ логируется:**
- Raw SQL result rows (бизнес-данные)
- PII кандидатов (ФИО, контакты, зарплата)
- Полный текст LLM-ответов с PII
- Содержимое KB-документов (только source_id)
- Секреты (API keys, passwords)

---

## 3. LLM Traces (Langfuse)

### 3.1. Структура trace

```
Trace: copilot_request
├── session_id, user_id
├── Span: guard
│   ├── input_validation (duration)
│   ├── injection_detection (duration)
│   └── intent_classification (duration, result)
├── Span: agent_plan
│   └── Generation: planner_llm
│       ├── model, temperature
│       ├── input_tokens, output_tokens
│       ├── cost
│       ├── tool_selected, tool_args
│       └── duration
├── Span: tool_execute
│   ├── tool_name
│   ├── Span: t2sql (если report)
│   │   └── Generation: t2sql_llm
│   │       ├── model, tokens, cost
│   │       └── sql_generated
│   ├── Span: sql_validation
│   │   └── whitelist_status, rls_applied
│   ├── Span: sql_execution
│   │   └── row_count, latency
│   └── Span: insights (если report)
│       └── Generation: insights_llm
│           ├── model, tokens, cost
│           └── insights_text
├── Span: respond
│   └── Generation: responder_llm (опционально)
│       ├── model, tokens, cost
│       └── response_text
└── Metadata:
    ├── total_duration
    ├── total_cost
    ├── total_tokens
    ├── retry_count
    └── feedback (thumbs up/down — добавляется позже)
```

### 3.2. Интеграция

```python
from langfuse.decorators import observe, langfuse_context

@observe(name="copilot_request")
async def handle_request(query: str, user_context: UserContext):
    langfuse_context.update_current_trace(
        session_id=user_context.session_id,
        user_id=user_context.user_id,
        metadata={"role": user_context.role, "environment": settings.environment},
    )
    
    result = await copilot_graph.ainvoke(...)
    
    # Добавляем score позже (через feedback endpoint)
    return result

@observe(name="t2sql_generate")
async def generate_sql(spec: ReportSpec, schema: SchemaWhitelist) -> str:
    # Langfuse автоматически трекает LLM call
    response = await llm.ainvoke(messages)
    return response.content
```

### 3.3. Feedback Loop

```python
@app.post("/api/copilot/feedback")
async def submit_feedback(feedback: FeedbackRequest):
    """Thumbs up/down от пользователя."""
    # Записываем в Langfuse
    langfuse.score(
        trace_id=feedback.trace_id,
        name="user_feedback",
        value=1 if feedback.positive else 0,
        comment=feedback.comment,
    )
    
    # Записываем в audit_log
    await audit_log.write(
        session_id=feedback.session_id,
        action_type="feedback",
        feedback=feedback.positive,
    )
```

---

## 4. Audit Log (PostgreSQL)

### 4.1. Schema

```sql
CREATE TABLE copilot_audit_log (
    id BIGSERIAL PRIMARY KEY,
    timestamp TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    session_id UUID NOT NULL,
    user_id VARCHAR(255) NOT NULL,
    role VARCHAR(50) NOT NULL,
    
    action_type VARCHAR(50) NOT NULL,  -- report | kb | sd_search | sd_create | deflection | feedback
    intent VARCHAR(50),
    tool_name VARCHAR(100),
    
    input_summary TEXT,                -- Краткое описание входа (без PII)
    output_summary TEXT,               -- Краткое описание выхода (без PII)
    
    -- Report-specific
    sql_text TEXT,
    sql_whitelist_status VARCHAR(20),  -- pass | reject
    row_count INTEGER,
    
    -- KB-specific
    kb_source_ids TEXT[],
    kb_confidence FLOAT,
    
    -- SD-specific
    ticket_id VARCHAR(100),
    ticket_category VARCHAR(100),
    ticket_priority VARCHAR(20),
    deflected BOOLEAN,
    
    -- Metrics
    latency_ms INTEGER,
    llm_tokens_input INTEGER,
    llm_tokens_output INTEGER,
    llm_cost_usd FLOAT,
    retry_count INTEGER DEFAULT 0,
    
    -- Feedback
    feedback_positive BOOLEAN,
    feedback_comment TEXT,
    
    -- Errors
    error_type VARCHAR(100),
    error_message TEXT
);

CREATE INDEX idx_audit_session ON copilot_audit_log(session_id);
CREATE INDEX idx_audit_user ON copilot_audit_log(user_id);
CREATE INDEX idx_audit_timestamp ON copilot_audit_log(timestamp);
CREATE INDEX idx_audit_action ON copilot_audit_log(action_type);
```

### 4.2. Retention

| Тип лога | Срок хранения | Доступ |
|----------|---------------|--------|
| Application logs (ELK/Loki) | 90 дней | Команда разработки |
| Audit log (PostgreSQL) | 1 год | Admin + compliance |
| Langfuse traces | 90 дней | Команда разработки |
| Feedback scores (Langfuse) | 90 дней | Команда разработки |

---

## 5. Метрики

### 5.1. Продуктовые метрики

| Метрика | Как считается | Target | Источник |
|---------|--------------|--------|----------|
| Время до получения отчёта | p50/p95 latency (action_type=report) | p95 ≤ 15s | audit_log |
| Время на создание заявки | p50/p95 latency (action_type=sd_create) | p95 ≤ 10s | audit_log |
| Доля вопросов, закрытых через KB | count(kb, success) / total(kb) | ≥ 50% | audit_log |
| NPS / удовлетворённость | feedback_positive ratio | ≥ 80% positive | audit_log |
| Deflection rate | count(deflected=true) / count(sd_search) | Мониторинг | audit_log |

### 5.2. Агентские метрики

| Метрика | Как считается | Target | Источник |
|---------|--------------|--------|----------|
| Tool selection accuracy | Ручная оценка + LLM-judge (выборка) | ≥ 95% | Langfuse eval |
| Tool call success rate | success / total per tool | ≥ 90% | audit_log |
| Среднее tool calls на запрос | avg(tool_calls per session) | ≤ 3 | audit_log |
| Retry rate | count(retry_count > 0) / total | ≤ 10% | audit_log |

### 5.3. Технические метрики

| Метрика | Как считается | Target | Источник |
|---------|--------------|--------|----------|
| p95 latency (report) | percentile(latency_ms, 0.95) where action=report | ≤ 15s | audit_log |
| p95 latency (kb) | percentile(latency_ms, 0.95) where action=kb | ≤ 5s | audit_log |
| p95 latency (sd) | percentile(latency_ms, 0.95) where action=sd_create | ≤ 10s | audit_log |
| Error rate | count(error) / total | ≤ 5% | audit_log |
| LLM cost per day | sum(llm_cost_usd) per day | ≤ $10/day ($300/mo) | Langfuse |
| Uptime | health check monitoring | ≥ 99% | Monitoring |

### 5.4. Метрики RAG

| Метрика | Target | Как измеряется |
|---------|--------|----------------|
| Retrieval precision@5 | ≥ 80% | Eval pipeline (LLM-judge) |
| Answer faithfulness | ≥ 90% | Eval pipeline (LLM-judge) |
| Answer relevance | ≥ 85% | Eval pipeline (LLM-judge) |

### 5.5. Метрики t2sql

| Метрика | Target | Как измеряется |
|---------|--------|----------------|
| Execution accuracy | ≥ 95% | count(sql executed without error) / total |
| Exact match accuracy | ≥ 85% | Eval pipeline (сравнение с golden SQL) |
| Validator false positive rate | ≤ 5% | Ручной аудит заблокированных запросов |

---

## 6. Evaluation Pipeline

### 6.1. Offline Evals (периодические)

```python
# Eval dataset: набор пар (question, expected_answer/golden_sql)
# Запускается вручную или по расписанию (weekly)

class EvalDataset(BaseModel):
    items: list[EvalItem]

class EvalItem(BaseModel):
    id: str
    module: str                    # report | kb | sd
    question: str                  # Входной запрос
    expected_sql: Optional[str]    # Golden SQL (для t2sql)
    expected_answer: Optional[str] # Ожидаемый ответ (для KB)
    relevant_sources: list[str]    # Ожидаемые source_ids (для KB)
    expected_category: Optional[str]  # Для SD
```

### 6.2. LLM-as-Judge

Для метрик, которые нельзя посчитать автоматически (faithfulness, relevance):

```python
JUDGE_PROMPT = """
Оцени ответ ассистента по шкале от 1 до 5:

Вопрос пользователя: {question}
Ответ ассистента: {answer}
Контекст (найденные документы): {context}

Критерий: {criterion}

Верни JSON: {"score": <1-5>, "reasoning": "<пояснение>"}
"""

CRITERIA = {
    "faithfulness": "Ответ основан ТОЛЬКО на предоставленном контексте, без выдуманных фактов",
    "relevance": "Ответ напрямую отвечает на вопрос пользователя",
    "completeness": "Ответ содержит всю необходимую информацию из контекста",
}
```

### 6.3. Langfuse Eval Integration

```python
# Создание eval dataset в Langfuse
langfuse.create_dataset(name="copilot-eval-v1")

# Запуск eval
for item in eval_dataset.items:
    trace = langfuse.trace(name="eval_run")
    
    # Прогоняем через Copilot
    result = await copilot_graph.ainvoke({"user_query": item.question, ...})
    
    # LLM-judge scoring
    for criterion, description in CRITERIA.items():
        score = await judge(item.question, result.text, criterion)
        langfuse.score(trace_id=trace.id, name=criterion, value=score)
    
    # Автоматические метрики
    if item.expected_sql:
        sql_match = compare_sql(result.sql, item.expected_sql)
        langfuse.score(trace_id=trace.id, name="sql_exact_match", value=int(sql_match))
```

### 6.4. Regression Testing

При изменении промптов, моделей или конфигурации:

1. Запустить eval pipeline на текущем dataset.
2. Сравнить scores с предыдущим baseline.
3. Если деградация > 5% по любой метрике → ревью перед деплоем.

---

## 7. Alerting

| Алерт | Условие | Канал |
|-------|---------|-------|
| High error rate | Error rate > 10% за 5 минут | Slack / Email |
| LLM API down | 3 consecutive health check failures | Slack |
| Budget threshold | LLM cost > 80% monthly budget ($240) | Email |
| SQL injection attempt | Injection pattern detected | Slack (immediate) |
| High latency | p95 > 2× target на протяжении 10 минут | Slack |
| Low feedback score | Positive ratio < 60% за день | Email (daily digest) |

---

## 8. Dashboards

### 8.1. Operational Dashboard

- Request count per minute (by intent)
- p50/p95 latency (by module)
- Error rate (by error_type)
- Active sessions count
- LLM cost (daily, cumulative monthly)

### 8.2. Quality Dashboard (Langfuse)

- Tool selection accuracy (eval scores over time)
- RAG faithfulness / relevance scores
- t2sql execution accuracy
- User feedback ratio (positive/negative)
- Deflection rate

### 8.3. Security Dashboard

- Injection attempts count
- SQL blocks count (validator rejections)
- Rate limit hits
- Anomalous query patterns
