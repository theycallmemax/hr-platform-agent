# C4 Container Diagram — Copilot Agent

Frontend, backend, orchestrator, retriever, tool layer, storage, observability.

```mermaid
C4Container
    title Container Diagram — Copilot Agent

    Person(user, "Пользователь", "Рекрутер / Hiring-менеджер / Админ")

    System_Boundary(copilot_system, "Copilot Agent System") {

        Container(ui, "React UI Module", "TypeScript, React", "Три точки входа: Аналитика/Copilot, Кнопка «?», Сообщить о проблеме")

        Container(api, "FastAPI Gateway", "Python, FastAPI, Uvicorn", "REST API, авторизация (Keycloak middleware), rate limiting, request logging")

        Container(guard, "Guard / Router", "Python", "Input validation, injection detection, intent classification (report/kb/sd/off-topic)")

        Container(agent, "Agent Core", "Python, LangGraph", "LLM-оркестратор: выбор tools, управление state, retry logic, формирование ответа")

        Container(report_svc, "Report Copilot Service", "Python, FastAPI", "t2sql engine + SQL validator + executor + insights generator")

        Container(rag_svc, "RAG Service", "Python, LangChain", "Dense+sparse embedding + hybrid search (Qdrant) + reranking + answer generation")

        Container(sd_adapter, "ServiceDesk Adapter", "Python", "Дефлекция (KB + similar), генерация заявки, dedup, routing")

        ContainerDb(postgres, "PostgreSQL", "PostgreSQL 15", "Аналитические витрины, метаданные отчётов, copilot_audit_log")
        ContainerDb(qdrant, "Qdrant", "Qdrant", "KB embeddings, payload filters, поиск похожих инцидентов")

        ContainerDb(redis, "Redis", "Redis 7", "Session state, conversation history, cache")

    }

    System_Ext(llm, "LLM API", "OpenAI-compatible")
    System_Ext(keycloak, "Keycloak", "OIDC IdP")
    System_Ext(langfuse, "Langfuse", "LLM Observability")

    Rel(user, ui, "Взаимодействует", "HTTPS / Browser")
    Rel(ui, api, "REST API calls", "HTTPS")
    Rel(api, keycloak, "Валидация JWT", "OIDC")
    Rel(api, guard, "Передаёт запрос", "Internal")
    Rel(guard, agent, "Validated query + intent", "Internal")

    Rel(agent, report_svc, "report_tool call", "Internal")
    Rel(agent, rag_svc, "kb_search_tool call", "Internal")
    Rel(agent, sd_adapter, "sd_create/sd_search call", "Internal")
    Rel(agent, redis, "R/W session state", "TCP")
    Rel(agent, llm, "LLM calls (planning, response)", "HTTPS")

    Rel(report_svc, llm, "t2sql + insights generation", "HTTPS")
    Rel(report_svc, postgres, "SQL execution (read-only)", "TCP")
    Rel(rag_svc, llm, "Answer generation", "HTTPS")
    Rel(rag_svc, qdrant, "Hybrid search + payload filtering", "HTTP/gRPC")

    Rel(sd_adapter, llm, "Ticket generation, routing", "HTTPS")
    Rel(sd_adapter, rag_svc, "Дефлекция через KB", "Internal")
    Rel(sd_adapter, qdrant, "Similar tickets search / dedup", "HTTP/gRPC")

    Rel(agent, langfuse, "Traces (async)", "HTTPS")
    Rel(report_svc, langfuse, "Traces (async)", "HTTPS")
    Rel(rag_svc, langfuse, "Traces (async)", "HTTPS")

    Rel(api, postgres, "Audit log write", "TCP")
```

## Описание контейнеров

| Контейнер | Технология | Порт | Масштабирование (PoC) |
|-----------|-----------|------|----------------------|
| React UI Module | React | — (в составе existing frontend) | Использует frontend platform app |
| FastAPI Gateway | FastAPI + Uvicorn | 8000 | 1 instance, N workers |
| Guard / Router | Python (часть FastAPI) | — | В составе Gateway |
| Agent Core | LangGraph | — | В составе Gateway |
| Report Copilot Service | Python | — | В составе Gateway |
| RAG Service | Python + LangChain | — | В составе Gateway |
| ServiceDesk Adapter | Python | — | В составе Gateway |
| PostgreSQL | PostgreSQL 15 | 5432 | 1 instance |
| Qdrant | Qdrant | 6333 | 1 instance |
| Redis | Redis 7 | 6379 | 1 instance |

> **Примечание:** На PoC все Python-модули работают в одном процессе FastAPI. React UI живёт в существующем frontend приложения; разделение на контейнеры в диаграмме логическое.
