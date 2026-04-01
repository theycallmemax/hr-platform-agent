# C4 Context Diagram — Copilot Agent

Система, пользователь, внешние сервисы и границы.

```mermaid
C4Context
    title System Context — Copilot Agent для HR AI Platform

    Person(recruiter, "Рекрутер / HR", "Строит отчёты, ищет ответы в KB, создаёт заявки")
    Person(hiring_mgr, "Hiring-менеджер", "Просматривает аналитику по своим вакансиям")
    Person(admin, "Администратор", "Полный доступ, видит SQL-запросы")

    System_Boundary(platform, "HR AI Platform") {
        System(copilot, "Copilot Agent", "Встроенный ассистент: отчёты на NL, RAG по KB, ServiceDesk с дефлекцией")
        System(core_platform, "Core Platform", "Оценка резюме, генерация вакансий, интервью, поиск на hh.ru, CRM")
    }

    System_Ext(llm_api, "LLM API", "OpenAI-compatible API для генерации текста, SQL, ответов")
    System_Ext(keycloak, "Keycloak", "OIDC провайдер: аутентификация, авторизация, RBAC")
    System_Ext(langfuse, "Langfuse", "Трейсинг LLM-вызовов, cost tracking, eval pipeline")

    Rel(recruiter, copilot, "Задаёт вопросы, строит отчёты, создаёт заявки", "HTTPS")
    Rel(hiring_mgr, copilot, "Просматривает аналитику", "HTTPS")
    Rel(admin, copilot, "Управление, просмотр SQL", "HTTPS")

    Rel(copilot, llm_api, "Генерация SQL, ответов, заявок", "HTTPS")
    Rel(copilot, keycloak, "Валидация токенов, получение claims", "OIDC")
    Rel(copilot, langfuse, "Отправка traces", "HTTPS async")
    Rel(copilot, core_platform, "Использует общую БД и инфраструктуру", "Internal")
```

## Границы системы

| Внутри границы | Вне границы |
|----------------|-------------|
| Copilot Agent (все 3 модуля) | LLM API (cloud или self-hosted, но отдельный сервис) |
| Core Platform (существующие модули) | Keycloak (отдельный сервис IdP) |
| PostgreSQL, Redis, Qdrant (shared infra) | Langfuse (отдельный сервис observability) |
| React UI module | Браузер пользователя |

## Ключевые взаимодействия

- **Пользователь → Copilot**: все взаимодействия через React UI по HTTPS, авторизованные JWT-токеном Keycloak.
- **Copilot → LLM API**: синхронные вызовы для генерации (t2sql, insights, RAG answers, ticket text). Основной bottleneck по latency.
- **Copilot → Keycloak**: валидация JWT на каждый запрос; claims (user_id, role, scope) используются для RLS.
- **Copilot → Langfuse**: асинхронная отправка traces (fire-and-forget), не влияет на latency пользователя.
