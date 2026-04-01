# Data Flow Diagram — Copilot Agent

Как данные проходят через систему, что хранится, что логируется.

## Общий Data Flow

```mermaid
flowchart TB
    subgraph USER [Пользователь]
        browser[Браузер]
    end

    subgraph UI [React UI Module]
        analytics_tab[Аналитика / Copilot]
        kb_btn[Кнопка «?»]
        sd_btn[Сообщить о проблеме]
    end

    subgraph GATEWAY [FastAPI Gateway]
        auth[Auth MW]
        rate[Rate Limiter]
    end

    subgraph GUARD [Guard]
        sanitize[Sanitization]
        inject_detect[Injection Detect]
        classify[Intent Classify]
    end

    subgraph AGENT [Agent Core - LangGraph]
        planner[Planner LLM]
        executor[Tool Executor]
        responder[Responder LLM]
    end

    subgraph TOOLS [Tool Layer]
        report_t[report_tool]
        kb_t[kb_search_tool]
        sd_t[sd_create/search_tool]
    end

    subgraph SERVICES [Services]
        direction TB
        subgraph REPORT [Report Copilot]
            t2sql[t2sql Engine LLM]
            sql_val[SQL Validator]
            sql_exec[SQL Executor]
            insights[Insights Gen LLM]
        end
        subgraph RAG [RAG Service]
            qr[Query Rewriter LLM]
            embedder[Embedder]
            vec_search[Qdrant Hybrid Search]
            reranker[Reranker]
            answer_gen[Answer Gen LLM]
        end
        subgraph SD [SD Adapter]
            deflect[Deflection KB + Similar]
            ticket_gen[Ticket Gen LLM]
            dedup[Dedup Search]
            router[Router]
        end
    end

    subgraph STORAGE [Data Layer]
        pg[(PostgreSQL)]
        qdrant[(Qdrant)]
        redis[(Redis)]
    end

    subgraph OBS [Observability]
        langfuse[Langfuse]
        audit[(copilot_audit_log)]
        logs[Structured Logs → ELK]
    end

    subgraph EXT [External]
        llm_api[LLM API]
        keycloak[Keycloak]
    end

    browser --> analytics_tab & kb_btn & sd_btn
    analytics_tab & kb_btn & sd_btn -->|HTTP + JWT| auth
    auth -->|validate JWT| keycloak
    auth --> rate --> sanitize --> inject_detect --> classify

    classify -->|intent + query + user_ctx| planner
    planner -->|tool + args| executor

    executor --> report_t & kb_t & sd_t

    report_t --> t2sql
    t2sql -->|SQL| sql_val
    sql_val -->|valid SQL + RLS| sql_exec
    sql_exec -->|rows| insights
    insights -->|insights text| report_t

    kb_t --> qr --> embedder --> vec_search --> reranker --> answer_gen --> kb_t

    sd_t --> deflect
    sd_t --> ticket_gen --> dedup --> router --> sd_t

    report_t & kb_t & sd_t -->|result| responder
    responder -->|formatted answer| browser

    %% Data storage flows
    sql_exec <-->|read-only SQL| pg
    vec_search <-->|hybrid retrieval + payload filters| qdrant
    planner & responder <-->|session state| redis
    dedup <-->|similar tickets / dedup| qdrant

    %% LLM calls
    t2sql & insights & qr & answer_gen & ticket_gen & planner & responder -->|API calls| llm_api

    %% Observability
    t2sql & insights & qr & answer_gen & ticket_gen & planner & responder -.->|traces| langfuse
    auth & sql_exec & executor -.->|audit events| audit
    auth & rate & sanitize & inject_detect -.->|structured logs| logs

    style pg fill:#336,color:#fff
    style qdrant fill:#336,color:#fff
    style redis fill:#633,color:#fff
    style langfuse fill:#663,color:#fff
```

## Что хранится

| Хранилище | Данные | Retention | Доступ |
|-----------|--------|-----------|--------|
| **PostgreSQL — витрины** | Агрегированные HR-данные (без PII) | Постоянно | Read-only user (copilot_ro) |
| **PostgreSQL — метаданные** | ReportSpec, SQL-текст, статус, user_id | Постоянно | Read-write (copilot_rw) |
| **PostgreSQL — audit_log** | Все действия Copilot: action_type, input_summary, output_summary, feedback | 1 год | Admin + compliance |
| **Qdrant** | KB embeddings и ticket embeddings с payload metadata (`source_id`, `title`, `role_access`, `ticket_id`) | Постоянно (обновляется при re-index) | Read-only query path для runtime, write path для indexing |
| **Redis** | Session state: conversation_history, tool_state, retry_count | TTL 1 час | Agent Core |
| **Langfuse** | LLM traces: model, tokens, latency, cost, eval scores | 90 дней | Команда разработки |
| **ELK / Loki** | Application logs (JSON) | 90 дней | Команда разработки |

## Что логируется

```mermaid
flowchart LR
    subgraph LOGGED [Логируется]
        l1[session_id]
        l2[user_id + role]
        l3[intent + action_type]
        l4[SQL текст + whitelist status]
        l5[rows count + latency]
        l6[tool_name + success/error]
        l7[KB source_ids]
        l8[ticket_id + category + priority]
        l9[LLM model + tokens + cost]
        l10[feedback thumbs up/down]
    end

    subgraph NOT_LOGGED [НЕ логируется]
        n1[Raw SQL result rows]
        n2[PII кандидатов]
        n3[Полный текст LLM-ответов с PII]
        n4[Содержимое KB документов]
        n5[Пароли / секреты]
    end

    style NOT_LOGGED fill:#f66,color:#fff
    style LOGGED fill:#9f9,color:#333
```

## Потоки данных по модулям

### Report Copilot

| Шаг | Вход | Выход | Хранится? |
|-----|------|-------|-----------|
| 1. User query | NL текст (≤2000 chars) | — | Да (audit_log: input_summary) |
| 2. Intent classify | Query | intent=report | Да (audit_log) |
| 3. Planner | Query + schema | ReportSpec (metrics, groups, filters) | Нет |
| 4. t2sql | ReportSpec + schema whitelist | SQL string | Да (audit_log: sql_text) |
| 5. SQL Validator | SQL + user claims | Validated SQL + RLS WHERE | Да (audit_log: whitelist_status) |
| 6. SQL Executor | SQL | ResultSet (rows) | Нет (только row_count в логе) |
| 7. Insights | Rows + query context | Insights text + next steps | Нет (summary в audit_log) |
| 8. UI response | Table + chart spec | Inline response payload | Нет |

### RAG KB

| Шаг | Вход | Выход | Хранится? |
|-----|------|-------|-----------|
| 1. User query | NL текст | — | Да (audit_log) |
| 2. Query rewrite | Query | Rewritten query | Нет |
| 3. Embedding | Rewritten query | Vector (1536-dim) | Нет (transient) |
| 4. Hybrid search | Dense + sparse query + role payload filter | Top-20 candidates | Нет (source_ids в логе) |
| 5. Reranking | 20 candidates | Top-5 chunks | Нет |
| 6. Answer gen | 5 chunks + query | Answer + source refs | Нет (summary в audit_log) |

### ServiceDesk

| Шаг | Вход | Выход | Хранится? |
|-----|------|-------|-----------|
| 1. Problem description | NL текст + page context | — | Да (audit_log) |
| 2. KB deflection | Description | KB suggestions | Да (deflected: yes/no) |
| 3. Similar search | Description embedding | Similar tickets (Qdrant search) | Нет |
| 4. Ticket generation | Description + context + tried | Ticket draft | Нет (до подтверждения) |
| 5. Dedup | Ticket embedding | Duplicates | Нет |
| 6. Create ticket | Confirmed draft | ticket_id | Да (audit_log: ticket_id, category, priority) |
