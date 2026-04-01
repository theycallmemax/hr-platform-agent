# C4 Component Diagram — Agent Core

Внутреннее устройство ядра системы (Agent Core + Guard).

```mermaid
C4Component
    title Component Diagram — Agent Core (LangGraph)

    Container_Boundary(gateway, "FastAPI Gateway") {
        Component(auth_mw, "Auth Middleware", "Python", "Валидация JWT Keycloak, извлечение claims (user_id, role, scope)")
        Component(rate_limiter, "Rate Limiter", "Python", "20 req/min per user, Redis counter")
        Component(req_logger, "Request Logger", "Python", "Structured JSON logging каждого запроса")
    }

    Container_Boundary(guard_boundary, "Guard / Router") {
        Component(input_validator, "Input Validator", "Python", "Длина ≤2000, sanitization управляющих символов")
        Component(injection_detector, "Injection Detector", "Python, regex + classifier", "Детекция prompt injection, jailbreak, data exfil паттернов")
        Component(intent_classifier, "Intent Classifier", "LLM / rule-based", "Классификация: report | kb | sd | off-topic")
    }

    Container_Boundary(agent_core, "Agent Core (LangGraph)") {
        Component(state_manager, "State Manager", "LangGraph", "CopilotState: messages, retry_count, tool_result, intent")
        Component(planner, "Planner Node", "LLM", "Выбирает tool + формирует аргументы на основе intent и контекста")
        Component(tool_executor, "Tool Executor Node", "LangGraph", "Вызывает выбранный tool, обрабатывает результат")
        Component(retry_handler, "Retry Handler", "Python", "retry_count < 2 → replан с ошибкой, ≥2 → fallback")
        Component(responder, "Responder Node", "LLM", "Формирует финальный ответ пользователю из tool_result")
        Component(session_store, "Session Store", "Redis client", "R/W conversation history, tool state, TTL=1h")
    }

    Container_Boundary(tools, "Tool Layer") {
        Component(report_tool, "report_tool", "LangChain BaseTool", "Обёртка Report Copilot Service")
        Component(kb_tool, "kb_search_tool", "LangChain BaseTool", "Обёртка RAG Service")
        Component(sd_create, "sd_create_tool", "LangChain BaseTool", "Обёртка SD Adapter (создание)")
        Component(sd_search, "sd_search_tool", "LangChain BaseTool", "Обёртка SD Adapter (поиск/дефлекция)")
    }

    Rel(auth_mw, rate_limiter, "User context", "")
    Rel(rate_limiter, req_logger, "Allowed request", "")
    Rel(req_logger, input_validator, "Request", "")
    Rel(input_validator, injection_detector, "Clean input", "")
    Rel(injection_detector, intent_classifier, "Safe input", "")

    Rel(intent_classifier, state_manager, "Query + intent + user context", "")
    Rel(state_manager, planner, "CopilotState", "")
    Rel(planner, tool_executor, "Tool choice + args", "")

    Rel(tool_executor, report_tool, "if tool=report", "")
    Rel(tool_executor, kb_tool, "if tool=kb", "")
    Rel(tool_executor, sd_create, "if tool=sd_create", "")
    Rel(tool_executor, sd_search, "if tool=sd_search", "")

    Rel(tool_executor, retry_handler, "on error", "")
    Rel(retry_handler, planner, "retry < 2", "")
    Rel(tool_executor, responder, "on success", "")
    Rel(responder, state_manager, "Update history", "")
    Rel(state_manager, session_store, "Persist state", "")
```

## Потоки данных внутри Agent Core

### Основной (happy path)
```
Auth MW → Rate Limiter → Req Logger → Input Validator → Injection Detector → Intent Classifier
    → State Manager → Planner (LLM) → Tool Executor → [tool] → Responder (LLM) → State Manager → Response
```

### Retry path
```
Tool Executor → error → Retry Handler → (count < 2) → Planner (LLM, с контекстом ошибки)
    → Tool Executor → ...
```

### Rejection path
```
Injection Detector → injection detected → Error Response (400)
Intent Classifier → off-topic → Error Response ("Запрос вне области Copilot")
Retry Handler → (count ≥ 2) → Fallback → Error Response ("Не удалось обработать")
```

## Ключевые компоненты

| Компонент | Ответственность | Вызывает LLM? |
|-----------|----------------|---------------|
| Auth Middleware | JWT validation, claims extraction | Нет |
| Rate Limiter | Throttling per user | Нет |
| Input Validator | Length, sanitization | Нет |
| Injection Detector | Pattern matching + optional LLM classifier | Опционально (PoC: regex-only) |
| Intent Classifier | Routing по модулям | Да (или rule-based на PoC) |
| Planner | Tool selection + argument generation | Да |
| Tool Executor | Tool invocation, error handling | Нет (но tools внутри вызывают LLM) |
| Retry Handler | Retry logic, fallback decision | Нет |
| Responder | Final answer formatting | Да |
| Session Store | State persistence | Нет |
