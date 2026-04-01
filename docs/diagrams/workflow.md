# Workflow Diagram — Пошаговое выполнение запроса

Включая ветки ошибок и retry.

## Общий workflow (все модули)

```mermaid
graph TD
    START([Пользователь отправляет запрос]) --> AUTH{Auth Middleware}
    AUTH -->|JWT invalid| ERR_401[401 Unauthorized]
    AUTH -->|JWT valid| RATE{Rate Limiter}
    RATE -->|exceeded| ERR_429[429 Too Many Requests]
    RATE -->|ok| GUARD[Guard / Router]

    GUARD --> VALIDATE{Input Validator}
    VALIDATE -->|too long / invalid chars| ERR_400[400 Bad Request]
    VALIDATE -->|ok| INJECT{Injection Detector}
    INJECT -->|injection detected| ERR_INJECT[400 Запрос не может быть обработан]
    INJECT -->|clean| INTENT{Intent Classifier}
    INTENT -->|off-topic| ERR_OFFTOPIC[Запрос вне области Copilot]
    INTENT -->|report| AGENT_REPORT[Agent: Planner → report_tool]
    INTENT -->|kb| AGENT_KB[Agent: Planner → kb_search_tool]
    INTENT -->|sd| AGENT_SD[Agent: Planner → sd_search_tool]

    AGENT_REPORT --> REPORT_FLOW
    AGENT_KB --> KB_FLOW
    AGENT_SD --> SD_FLOW

    subgraph REPORT_FLOW [Report Copilot Flow]
        R1[t2sql: NL → SQL] --> R2{SQL Validator}
        R2 -->|invalid| R_RETRY{Retry count < 2?}
        R_RETRY -->|yes| R1
        R_RETRY -->|no| R_FAIL[Не удалось построить отчёт]
        R2 -->|valid + RLS WHERE| R3[SQL Executor]
        R3 -->|timeout / error| R_RETRY
        R3 -->|0 rows| R_EMPTY[Данных не найдено + объяснение]
        R3 -->|rows| R4[Insights Generator LLM]
        R4 --> R5[Таблица + график + выводы]
    end

    subgraph KB_FLOW [RAG KB Flow]
        K1[Query Rewriter LLM] --> K2[Embedding]
        K2 --> K3[Qdrant search top-10]
        K3 --> K4{Chunks found?}
        K4 -->|similarity < threshold| K_EMPTY[Не нашёл в KB → предложить создать заявку]
        K4 -->|found| K5[Reranker → top-5]
        K5 --> K6[Answer Generator LLM]
        K6 --> K7[Ответ + источники]
    end

    subgraph SD_FLOW [ServiceDesk Flow]
        S1[KB search по проблеме] --> S2[Similar tickets search]
        S2 --> S3{Решение найдено?}
        S3 -->|yes| S4[Предложить решение дефлекция]
        S4 --> S5{Помогло?}
        S5 -->|yes| S_DEFL[Дефлекция успешна — END]
        S5 -->|no| S6[Генерация заявки LLM]
        S3 -->|no| S6
        S6 --> S7[Поиск дубликатов]
        S7 --> S8[Определение категории + приоритета + маршрута]
        S8 --> S9[Показать draft пользователю]
        S9 --> S10{Подтверждение?}
        S10 -->|confirm| S11[Создание тикета]
        S10 -->|edit| S9
        S10 -->|cancel| S_CANCEL[Отмена — END]
    end

    R5 --> RESPOND[Responder: формирование ответа]
    R_FAIL --> RESPOND
    R_EMPTY --> RESPOND
    K7 --> RESPOND
    K_EMPTY --> RESPOND
    S_DEFL --> RESPOND
    S11 --> RESPOND
    S_CANCEL --> RESPOND

    RESPOND --> LOG[Audit log + Langfuse trace]
    LOG --> END_RESP([Ответ пользователю])

    style ERR_401 fill:#f66,color:#fff
    style ERR_429 fill:#f66,color:#fff
    style ERR_400 fill:#f66,color:#fff
    style ERR_INJECT fill:#f66,color:#fff
    style ERR_OFFTOPIC fill:#f96,color:#fff
    style R_FAIL fill:#f96,color:#fff
    style R_EMPTY fill:#ff9,color:#333
    style K_EMPTY fill:#ff9,color:#333
    style S_DEFL fill:#9f9,color:#333
    style S_CANCEL fill:#ff9,color:#333
```

## LangGraph State Machine (граф переходов)

```mermaid
stateDiagram-v2
    [*] --> guard
    guard --> agent_plan : valid input
    guard --> error_response : injection / off-topic / invalid

    agent_plan --> tool_execute : tool selected
    tool_execute --> respond : success
    tool_execute --> retry_decide : error

    retry_decide --> agent_plan : retry_count < 2
    retry_decide --> fallback : retry_count >= 2

    fallback --> error_response
    respond --> [*]
    error_response --> [*]

    note right of agent_plan
        LLM выбирает tool и аргументы.
        На retry — получает контекст ошибки.
    end note

    note right of tool_execute
        Вызывает один из:
        report_tool, kb_search_tool,
        sd_create_tool, sd_search_tool
    end note

    note right of respond
        LLM формирует финальный ответ
        на основе tool_result.
    end note
```

## Таймлайн типичного запроса (Report Copilot)

```mermaid
gantt
    title Report Copilot — Timeline (p95 ≤ 15s)
    dateFormat X
    axisFormat %s с

    section Gateway
    Auth + Rate Limit       :a1, 0, 200
    section Guard
    Validation + Intent     :a2, 200, 400
    section Agent
    Planner (LLM)           :a3, 400, 2000
    section Report Service
    t2sql (LLM)             :a4, 2000, 5000
    SQL Validation          :a5, 5000, 5100
    SQL Execution           :a6, 5100, 10000
    Insights (LLM)          :a7, 10000, 13000
    section Agent
    Responder               :a8, 13000, 14500
    section Gateway
    Audit + Response        :a9, 14500, 15000
```
