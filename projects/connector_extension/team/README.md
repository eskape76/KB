# Экипаж в проекте connector_extension

Роли, плейбук и паспорта стиля — в общем репозитории **knowledgebase** (`../knowledgebase/team/`).

Этот репозиторий — **источник эталона** `experiences/connector`. Здесь — артефакты микропроектов (ТЗ, ADR, скрипты), не дубли паспорта.

## Микропроекты

| Код | Назначение | Статус |
|-----|------------|--------|
| [OCS-16933](../OCS-16933/) | Точный `НайтиПоНаименованию` при импорте JSON (перенос из ЗУП ХХ) | в работе (developer) |
| [CONNECTOR-MinAge](../CONNECTOR-MinAge/) | `MinAge` / `MaxAge` в команде «Найти файлы» (FTP / UNC) | в работе (analyst) |

## Как подключать роли в чате

```
@knowledgebase/team/crew/teamlead/PROMPT.md
@knowledgebase/team/crew/architect/PROMPT.md
@knowledgebase/team/experiences/connector/STYLE-PASSPORT.md
```

См. также `.cursor/rules/ekipazh.mdc`.
