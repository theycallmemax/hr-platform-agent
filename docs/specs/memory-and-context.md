# Spec: Memory / Context

> Ответственность: Session state, memory policy, context budget management

---

## 1. Session State

### 1.1. Хранение (Redis)

```python
# Ключ в Redis
SESSION_KEY = "copilot:session:{session_id}"
SESSION_TTL = 3600  # 1 час

class SessionState(BaseModel):
    session_id: str               # UUID, генерируется при первом запросе
    user_id: str                  # Email пользователя (из JWT)
    role: str                     # recruiter | hiring_manager | admin
    scope: UserScope              # Org/team scope из JWT claims
    created_at: datetime
    last_activity: datetime
    
    conversation_history: list[Message]  # Макс. 10 сообщений
    tool_state: ToolState               # Текущее состояние tool-взаимодействия

class UserScope(BaseModel):
    org_id: int
    team_ids: list[int]
    # Используется для RLS WHERE injection

class Message(BaseModel):
    role: str           # user | assistant | system
    content: str        # Текст сообщения
    timestamp: datetime
    metadata: Optional[dict]  # tool_name, tool_result_summary, etc.

class ToolState(BaseModel):
    """Состояние текущего multi-turn взаимодействия."""
    deflection_offered: bool = False
    deflection_sources: list[str] = []    # source_ids предложенных решений
    ticket_draft: Optional[dict] = None   # Draft заявки, ожидающий подтверждения
    last_report_id: Optional[str] = None  # ID последнего отчёта (для «покажи SQL»)
    retry_count: int = 0
```

### 1.2. Жизненный цикл сессии

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│  Нет сессии  │────▶│   Активная   │────▶│   Истекла    │
│              │     │   (TTL 1h)   │     │  (удалена    │
│              │     │              │     │   Redis TTL) │
└──────────────┘     └──────────────┘     └──────────────┘
   Первый запрос      Каждый запрос         TTL expired
   → create           → refresh TTL
                      → append history
```

### 1.3. Операции с сессией

| Операция | Когда | Что делает |
|----------|-------|------------|
| **Create** | Первый запрос (нет cookie `session_id`) | Генерирует UUID, сохраняет в Redis с TTL |
| **Read** | Каждый запрос | Загружает state из Redis по session_id |
| **Update** | После каждого ответа | Append message, update tool_state, refresh TTL |
| **Delete** | TTL expiry | Автоматическое удаление Redis |
| **Trim** | len(history) > 20 | Удаление старейших сообщений (sliding window) |

---

## 2. Memory Policy

### 2.1. Что запоминается (внутри сессии)

| Данные | Хранилище | TTL |
|--------|-----------|-----|
| Conversation history (последние 10 сообщений) | Redis | 1 час |
| Tool state (deflection, ticket draft) | Redis | 1 час |
| User context (role, scope) | Redis (из JWT) | 1 час |

### 2.2. Что НЕ запоминается

| Данные | Причина |
|--------|---------|
| История между сессиями | PoC scope; нет long-term memory |
| Предпочтения пользователя | PoC scope |
| Результаты прошлых отчётов | Хранятся в PostgreSQL (metadata), не в memory |
| Полные тексты ответов LLM | Только summary в history |

### 2.3. Sliding Window

```python
MAX_HISTORY_SIZE = 10  # сообщений (user + assistant)

def trim_history(history: list[Message]) -> list[Message]:
    """Удаляем старейшие сообщения, сохраняя последние MAX_HISTORY_SIZE."""
    if len(history) > MAX_HISTORY_SIZE:
        # Всегда сохраняем system message (если есть)
        system_msgs = [m for m in history if m.role == "system"]
        other_msgs = [m for m in history if m.role != "system"]
        return system_msgs + other_msgs[-(MAX_HISTORY_SIZE - len(system_msgs)):]
    return history
```

---

## 3. Context Budget

### 3.1. Token Budget по компонентам

| Компонент | Бюджет (tokens) | Описание |
|-----------|----------------|----------|
| System prompt | ~500 | Сжатые инструкции, роль, ограничения |
| Tool definitions | ~350 | Краткие JSON-схемы tools для tool selection |
| Schema whitelist (t2sql) | ~250 | Только нужная витрина и ключевые поля |
| Conversation history | ~800 | Sliding window последних сообщений |
| Retrieved KB chunks | ~1 000 | Top-5 чанков после усечения / compaction |
| Tool call result | ~700 | Компактный результат выполнения tool |
| **Total input** | **~3 600** | Целевой бюджет на один вызов |
| **Output** | **~800** | Краткий ответ LLM |
| **Total per call** | **~4 400** | Агрессивный budget для PoC |

### 3.2. Стратегия управления контекстом

```python
# Приоритеты при превышении бюджета (от высшего к низшему):
CONTEXT_PRIORITIES = [
    "system_prompt",        # Никогда не урезаем
    "tool_definitions",     # Никогда не урезаем
    "current_tool_result",  # Результат текущего вызова — критичен
    "schema_whitelist",     # Нужен для t2sql
    "kb_chunks",            # Можно уменьшить top-K (5 → 3)
    "conversation_history", # Можно урезать (20 → 10 → 5)
]

def fit_context(components: dict[str, str], max_tokens: int = 8000) -> dict[str, str]:
    """Урезает компоненты с низшим приоритетом, пока не влезет в бюджет."""
    total = sum(count_tokens(v) for v in components.values())
    if total <= max_tokens:
        return components
    
    # 1. Урезаем history
    # 2. Урезаем kb_chunks (top-5 → top-3)
    # 3. Если всё ещё не влезает — ошибка (не должно произойти)
    ...
```

### 3.3. Формирование сообщений для LLM

```python
def build_messages(state: CopilotState) -> list[dict]:
    messages = []
    
    # 1. System prompt (всегда)
    messages.append({
        "role": "system",
        "content": build_system_prompt(
            user_role=state["user_context"].role,
            tool_definitions=TOOL_DEFINITIONS,
            schema_whitelist=SCHEMA_WHITELIST,  # только для report intent
        )
    })
    
    # 2. Conversation history (sliding window)
    for msg in state["messages"][-MAX_HISTORY_SIZE:]:
        messages.append({"role": msg.role, "content": msg.content})
    
    # 3. Current query (уже в messages)
    
    return messages
```

---

## 4. Multi-turn взаимодействия

### 4.1. ServiceDesk Deflection Flow

Дефлекция требует multi-turn: Copilot предлагает решение → пользователь отвечает «помогло / не помогло».

```python
# После sd_search_tool (дефлекция предложена):
tool_state.deflection_offered = True
tool_state.deflection_sources = ["kb:doc-42", "ticket:123"]

# Следующее сообщение пользователя:
# "Нет, не помогло" → Agent видит tool_state.deflection_offered=True
#                    → Вызывает sd_create_tool с tried_solutions
```

### 4.2. Report Follow-up

Пользователь может уточнять отчёт в рамках сессии.

```python
# После report_tool:
tool_state.last_report_id = "rpt-abc-123"

# Следующее сообщение: "А теперь сгруппируй по месяцам"
# → Agent видит context из history + last_report_id
# → Формирует новый ReportSpec с group_by=["month"]
```

### 4.3. Ticket Draft Edit

```python
# После sd_create_tool (draft создан):
tool_state.ticket_draft = {
    "title": "Не выгружается отчёт",
    "description": "...",
    "category": "bug",
    "priority": "medium"
}

# Пользователь: "Измени приоритет на высокий"
# → Agent обновляет draft в tool_state
# → Показывает обновлённый draft для подтверждения
```

---

## 5. Отказоустойчивость

| Сценарий | Поведение |
|----------|-----------|
| Redis недоступен | In-memory fallback (dict в процессе FastAPI); сессия не переживёт restart |
| Session не найдена (TTL expired) | Создаём новую; пользователь теряет контекст, начинает заново |
| Corrupted session data | Удаляем, создаём новую; логируем WARN |
| History превышает бюджет | Sliding window trimming (автоматически) |
