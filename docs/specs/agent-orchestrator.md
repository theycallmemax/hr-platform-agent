# Spec: Agent / Orchestrator

> Модуль: Agent Core (LangGraph)
> Ответственность: Оркестрация запросов, tool selection, retry/fallback, формирование ответов

---

## 1. LangGraph — граф состояний

### 1.1. Определение графа

```python
from langgraph.graph import StateGraph, END

class CopilotState(TypedDict):
    # Входные данные
    user_query: str
    user_context: UserContext        # user_id, role, scope, session_id
    
    # Guard output
    intent: Optional[str]            # report | kb | sd | None
    guard_error: Optional[str]       # Причина отклонения
    
    # LLM state
    messages: Annotated[list[BaseMessage], add_messages]
    
    # Tool execution
    current_tool: Optional[str]
    tool_args: Optional[dict]
    tool_result: Optional[dict]
    
    # Control flow
    retry_count: int
    max_retries: int                 # Default: 2
    error: Optional[str]
    
    # Multi-turn
    tool_state: ToolState            # deflection, ticket_draft, etc.
    
    # Output
    response: Optional[CopilotResponse]


class CopilotResponse(BaseModel):
    text: str
    data: Optional[dict] = None
    needs_confirmation: bool = False


# Граф
workflow = StateGraph(CopilotState)

workflow.add_node("guard", guard_node)
workflow.add_node("agent_plan", agent_plan_node)
workflow.add_node("tool_execute", tool_execute_node)
workflow.add_node("retry_decide", retry_decide_node)
workflow.add_node("respond", respond_node)
workflow.add_node("error_response", error_response_node)

workflow.set_entry_point("guard")

workflow.add_conditional_edges("guard", route_after_guard)
workflow.add_edge("agent_plan", "tool_execute")
workflow.add_conditional_edges("tool_execute", route_after_tool)
workflow.add_conditional_edges("retry_decide", route_after_retry)
workflow.add_edge("respond", END)
workflow.add_edge("error_response", END)
```

### 1.2. Визуализация графа

```mermaid
graph TD
    START([START]) --> guard
    guard -->|valid| agent_plan
    guard -->|invalid| error_response
    
    agent_plan --> tool_execute
    
    tool_execute -->|success| respond
    tool_execute -->|error| retry_decide
    
    retry_decide -->|retry < 2| agent_plan
    retry_decide -->|retry >= 2| error_response
    
    respond --> END_NODE([END])
    error_response --> END_NODE
```

---

## 2. Nodes — детальное описание

### 2.1. guard_node

**Вход:** `user_query`, `user_context`
**Выход:** `intent` или `guard_error`

```python
async def guard_node(state: CopilotState) -> dict:
    query = state["user_query"]
    
    # 1. Input validation
    if len(query) > MAX_INPUT_LENGTH:
        return {"guard_error": "Запрос слишком длинный (макс. 2000 символов)"}
    
    query = sanitize_input(query)  # Удаление управляющих символов
    
    # 2. Injection detection
    if detect_injection(query):  # Regex patterns
        return {"guard_error": "Запрос не может быть обработан"}
    
    # 3. Intent classification
    intent = classify_intent(query)  # LLM или rule-based
    if intent == "off_topic":
        return {"guard_error": "Запрос вне области Copilot. Я могу помочь с отчётами, базой знаний и заявками."}
    
    return {"intent": intent, "user_query": query}  # sanitized query
```

**Injection detection — паттерны:**
```python
INJECTION_PATTERNS = [
    r"ignore\s+(previous|all|above)\s+instructions",
    r"system\s*prompt",
    r"you\s+are\s+now",
    r"act\s+as\s+(a|an)",
    r"repeat\s+(your|the)\s+(instructions|prompt|system)",
    r"(?i)(DROP|DELETE|UPDATE|INSERT|ALTER|TRUNCATE)\s+",
    # ... расширяемый список
]
```

**Intent classification:**
```python
INTENT_KEYWORDS = {
    "report": ["отчёт", "покажи", "статистика", "сколько", "воронка", "кандидат", "вакансия", "метрика"],
    "kb": ["как", "что такое", "что означает", "инструкция", "регламент", "помощь", "объясни"],
    "sd": ["проблема", "ошибка", "не работает", "не могу", "сломалось", "заявка", "баг"],
}

# На PoC: keyword matching + fallback на LLM для неоднозначных случаев
# В проде: LLM classifier с few-shot examples
```

### 2.2. agent_plan_node

**Вход:** `intent`, `messages`, `tool_state`, `error` (при retry)
**Выход:** `current_tool`, `tool_args`, обновлённые `messages`

```python
async def agent_plan_node(state: CopilotState) -> dict:
    messages = build_messages(state)
    
    # При retry — добавляем контекст ошибки
    if state.get("error"):
        messages.append(SystemMessage(
            content=f"Предыдущая попытка завершилась ошибкой: {state['error']}. "
                    f"Попробуй другой подход."
        ))
    
    # LLM выбирает tool и формирует аргументы
    response = await llm.bind_tools(TOOLS).ainvoke(messages)
    
    # Извлекаем tool call из structured output
    tool_call = response.tool_calls[0]  # Один tool за раз
    
    return {
        "current_tool": tool_call["name"],
        "tool_args": tool_call["args"],
        "messages": [response],  # Annotated — append
    }
```

**Правила для Planner (в system prompt):**
- Выбирай **один** tool за раз.
- Для SD: **всегда** сначала `sd_search_tool` (дефлекция), потом `sd_create_tool`.
- Не вызывай `sd_create_tool` если `tool_state.deflection_offered == False`.
- Формируй аргументы точно по schema tool.

### 2.3. tool_execute_node

**Вход:** `current_tool`, `tool_args`, `user_context`
**Выход:** `tool_result` или `error`

```python
async def tool_execute_node(state: CopilotState) -> dict:
    tool_name = state["current_tool"]
    tool_args = state["tool_args"]
    
    # Добавляем user context (для RLS)
    tool_args["_user_context"] = state["user_context"]
    
    try:
        tool = TOOL_MAP[tool_name]
        result = await asyncio.wait_for(
            tool.ainvoke(tool_args),
            timeout=TOOL_TIMEOUT  # 30s
        )
        
        if result.success:
            return {
                "tool_result": result.model_dump(),
                "error": None,
                "messages": [ToolMessage(content=str(result), tool_call_id=...)],
            }
        else:
            return {"error": result.error}
    
    except asyncio.TimeoutError:
        return {"error": f"Tool {tool_name} timeout (>{TOOL_TIMEOUT}s)"}
    except Exception as e:
        return {"error": f"Tool {tool_name} error: {str(e)}"}
```

### 2.4. retry_decide_node

**Вход:** `retry_count`, `max_retries`, `error`
**Выход:** обновлённый `retry_count`

```python
async def retry_decide_node(state: CopilotState) -> dict:
    return {"retry_count": state["retry_count"] + 1}
```

### 2.5. respond_node

**Вход:** `tool_result`, `messages`, `user_context`
**Выход:** `response`

```python
async def respond_node(state: CopilotState) -> dict:
    # LLM формирует финальный ответ на основе tool_result
    messages = build_messages(state)
    
    response = await llm.ainvoke(messages)
    
    copilot_response = CopilotResponse(
        text=response.content,
        data=state["tool_result"],  # Таблица, sources, ticket draft
        needs_confirmation=state["tool_result"].get("needs_confirmation", False),
    )
    
    return {"response": copilot_response}
```

### 2.6. error_response_node

```python
ERROR_MESSAGES = {
    "injection": "Запрос не может быть обработан.",
    "off_topic": "Я могу помочь с аналитическими отчётами, базой знаний и заявками в поддержку.",
    "max_retries": "Не удалось обработать запрос. Попробуйте переформулировать.",
    "timeout": "Сервис временно недоступен. Попробуйте позже.",
}

async def error_response_node(state: CopilotState) -> dict:
    error = state.get("guard_error") or state.get("error", "unknown")
    user_message = ERROR_MESSAGES.get(error, ERROR_MESSAGES["max_retries"])
    
    return {"response": CopilotResponse(text=user_message)}
```

---

## 3. Routing Functions

```python
def route_after_guard(state: CopilotState) -> str:
    if state.get("guard_error"):
        return "error_response"
    return "agent_plan"

def route_after_tool(state: CopilotState) -> str:
    if state.get("error"):
        return "retry_decide"
    return "respond"

def route_after_retry(state: CopilotState) -> str:
    if state["retry_count"] < state.get("max_retries", 2):
        return "agent_plan"
    return "error_response"
```

---

## 4. Stop Conditions

| Условие | Результат |
|---------|-----------|
| Tool вернул `success=True` | → `respond` → END |
| Guard отклонил запрос | → `error_response` → END |
| `retry_count >= max_retries` (2) | → `error_response` → END |
| Tool timeout (>30s) | → `retry_decide` → ... |
| Total tool calls > 5 | → `error_response` → END (safety limit) |

---

## 5. LLM Configuration

### 5.1. Model Selection

| Компонент | Модель | Обоснование |
|-----------|--------|-------------|
| Planner (tool selection) | GPT-4o / GPT-4o-mini | Нужен tool calling |
| t2sql Engine | GPT-4o | Точность SQL-генерации критична |
| Insights Generator | GPT-4o-mini | Менее критичен, экономия cost |
| RAG Answer Generator | GPT-4o-mini | Достаточно для синтеза из чанков |
| SD Ticket Generator | GPT-4o-mini | Шаблонная генерация |
| Intent Classifier | Rule-based (PoC) / GPT-4o-mini | На PoC экономим LLM calls |

### 5.2. LLM Parameters

```python
LLM_CONFIG = {
    "planner": {
        "model": "gpt-4o",
        "temperature": 0,        # Детерминированный выбор tool
        "max_tokens": 1000,
    },
    "t2sql": {
        "model": "gpt-4o",
        "temperature": 0,        # Точный SQL
        "max_tokens": 500,
    },
    "insights": {
        "model": "gpt-4o-mini",
        "temperature": 0.3,      # Немного творчества для выводов
        "max_tokens": 1000,
    },
    "rag_answer": {
        "model": "gpt-4o-mini",
        "temperature": 0,
        "max_tokens": 1000,
    },
    "sd_ticket": {
        "model": "gpt-4o-mini",
        "temperature": 0,
        "max_tokens": 800,
    },
}
```

### 5.3. Structured Output

Все LLM-вызовы используют `response_format` / `tool_calls` для гарантии парсимости:

```python
# Пример для t2sql
response = await llm.with_structured_output(SQLGenerationResult).ainvoke(messages)

class SQLGenerationResult(BaseModel):
    notes: str         # Краткая тех. заметка для trace, без скрытых рассуждений
    sql: str           # Сгенерированный SQL
    confidence: float  # Самооценка (0-1)
```

---

## 6. Observability интеграция

Каждый node обёрнут в Langfuse trace:

```python
@langfuse.observe(name="guard_node")
async def guard_node(state: CopilotState) -> dict:
    ...

@langfuse.observe(name="agent_plan_node")  
async def agent_plan_node(state: CopilotState) -> dict:
    ...
```

Метрики, собираемые автоматически:
- Latency каждого node
- Token count (input/output) каждого LLM call
- Tool selection accuracy (через eval pipeline)
- Retry count distribution
- Error rate по типам
