# Экипаж в проекте v8_SelfStorage_Acc

Роли, плейбук и паспорта стиля — в общем репозитории **knowledgebase** (`../knowledgebase/team/`).

Здесь — **артефакты микропроектов** этого репозитория (ТЗ, ADR, скрипты Cursor, внешние обработки).

## Микропроекты

| Код | Назначение | Статус |
|-----|------------|--------|
| [client-bridge](./projects/client-bridge/) | Мост connectorapi → клиент 1С (фоновые задания + внешняя обработка) | согласование требований |
| [deposit-balance-control](./projects/deposit-balance-control/) | Контроль остатка депозита (не уводить 62.02 деп &lt; 0) | VM: merge-ready (2026-10-06); прод вне итерации |

## Как подключать роли в чате

```
@../knowledgebase/team/crew/teamlead/PROMPT.md
@../knowledgebase/team/crew/architect/PROMPT.md
```

См. также `.cursor/rules/ekipazh.mdc`.
