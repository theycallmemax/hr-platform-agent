# Навигация по диаграммам

В этой папке лежат схемы milestone 2. Они дополняют `system-design.md` и показывают архитектуру на разных уровнях абстракции.

## Список диаграмм

- [c4-context.md](c4-context.md) — контекст системы: пользователи, внешние сервисы, границы.
- [c4-container.md](c4-container.md) — контейнеры PoC: UI, gateway, orchestrator, services, storage, observability.
- [c4-component.md](c4-component.md) — внутреннее устройство Agent Core и Guard.
- [workflow.md](workflow.md) — основной execution flow и ветки ошибок.
- [data-flow.md](data-flow.md) — движение данных, артефактов, логов и traces.

## Как читать

1. Начать с `c4-context.md`, чтобы понять внешние зависимости.
2. Перейти к `c4-container.md`, чтобы увидеть разбиение системы на логические модули.
3. Затем открыть `c4-component.md` и `workflow.md`.
4. `data-flow.md` использовать как опорную схему для вопросов хранения, аудита и PII.

## Примечание

Диаграммы намеренно не дублируют весь текст спецификаций. Источник истины для контрактов и ограничений — документы в `../specs/`.
