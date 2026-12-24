# Экипаж 1С (aka Экипаж)

Виртуальная команда и упаковка опыта для делегирования задач в 1С через Cursor и агентов.

**Язык артефактов:** русский.
**Эволюция:** стиль развивается в процессе работы — паспорта обновляются по мере появления новых эталонов и закрытия открытых вопросов.

## Назначение

- Хранить **опыт стиля** по эталонным проектам (несколько, не только Коннектор).
- Описывать **роли** (тимлид, аналитик, архитектор, разработчик, code review, QA) с готовыми промптами.
- Давать **клиентские оверлеи** без размывания универсального ядра.
- Подключать в рабочие проекты через multi-root workspace и `.cursor/rules`.

## Структура

```
team/
  README.md                  — этот файл
  crew/                      — профили ролей и плейбук
    README.md
    PLAYBOOK.md              — сквозной процесс
    FORWARDS.md              — handoff файлами между ролями
    teamlead/  ROLE.md  PROMPT.md
    analyst/   ROLE.md  PROMPT.md  DELIVERABLES.md
    architect/ ROLE.md  PROMPT.md  DELIVERABLES.md
    developer/ ROLE.md  PROMPT.md  CHECKLIST.md
    codereview/ ROLE.md  PROMPT.md  CHECKLIST.md
    qa/        ROLE.md  PROMPT.md  CHECKLIST.md
    admin/     ROLE.md  PROMPT.md  CHECKLIST.md
    auditor/   ROLE.md  PROMPT.md  CHECKLIST.md
  experiences/               — эталоны опыта, паспорта стиля
    README.md
    _template/               — шаблон нового эталона
    connector/               — первый эталон (интеграции)
  clients/                   — оверлеи по заказчикам
    _template/
```

## Роли

| Роль | Профиль | Промпт |
|------|---------|--------|
| Тимлид | [crew/teamlead/ROLE.md](./crew/teamlead/ROLE.md) | [PROMPT.md](./crew/teamlead/PROMPT.md) |
| Аналитик | [crew/analyst/ROLE.md](./crew/analyst/ROLE.md) | [PROMPT.md](./crew/analyst/PROMPT.md) |
| Архитектор | [crew/architect/ROLE.md](./crew/architect/ROLE.md) | [PROMPT.md](./crew/architect/PROMPT.md) |
| Разработчик | [crew/developer/ROLE.md](./crew/developer/ROLE.md) | [PROMPT.md](./crew/developer/PROMPT.md) |
| Code Review | [crew/codereview/ROLE.md](./crew/codereview/ROLE.md) | [PROMPT.md](./crew/codereview/PROMPT.md) |
| QA | [crew/qa/ROLE.md](./crew/qa/ROLE.md) | [PROMPT.md](./crew/qa/PROMPT.md) |
| Admin | [crew/admin/ROLE.md](./crew/admin/ROLE.md) | [PROMPT.md](./crew/admin/PROMPT.md) |
| Аудитор | [crew/auditor/ROLE.md](./crew/auditor/ROLE.md) | [PROMPT.md](./crew/auditor/PROMPT.md) |

Процесс взаимодействия: [crew/PLAYBOOK.md](./crew/PLAYBOOK.md).

Именование идентификаторов BSL и макетов (без «ё»): [docs/bsl-identifiers-bez-bukvy-yo.md](../docs/bsl-identifiers-bez-bukvy-yo.md).

## Эталоны опыта

| Код | Источник | Паспорт |
|-----|----------|---------|
| [connector](./experiences/connector/) | `~/Documents/Cursor/connector_extension` | [STYLE-PASSPORT.md](./experiences/connector/STYLE-PASSPORT.md) |

Новый эталон — через [experiences/_template/](./experiences/_template/).

## Подключение к проекту клиента

1. **Workspace.** Добавить корень `knowledgebase` в `<проект>.code-workspace` (как уже сделано для `v8_SelfStorage_Acc`, `ЗУПХХ`).
2. **Правило.** В проекте создать `.cursor/rules/ekipazh.mdc`:
   ```mdc
   ---
   description: Экипаж 1С — роли, плейбук, паспорта стиля
   alwaysApply: false
   ---
   Перед задачей: читай team/crew/PLAYBOOK.md и подходящий паспорт из team/experiences/*/STYLE-PASSPORT.md.
   Для роли — подключай team/crew/<role>/PROMPT.md через @.
   Клиентские правила — в team/clients/<клиент>/ (имеют приоритет над ядром).
   ```
3. **Использование.** В чате: `@team/crew/architect/PROMPT.md` и т.д.

## Правило записи

Изменения в `knowledgebase/` (включая `team/`) — только после подтверждения владельца дословно: «Внимание добавление в общую базу знаний — вы уверены?» (см. `.cursor/rules/knowledgebase-write.mdc`).
