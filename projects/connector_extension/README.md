# connector_extension — расширение Коннектор

Выгрузка расширения 1С **Коннектор** (обмен данными, HTTP/WS, сценарии, пакеты).

**Cursor:** открывать [`Connector_Extension.code-workspace`](Connector_Extension.code-workspace), а не только каталог — в workspace подключена общая база знаний [`knowledgebase`](../knowledgebase) и связанные репозитории.

## Базы знаний

| База | Где | Что |
|------|-----|------|
| Общая | `knowledgebase/` | инфра, VM, connectorapi, **Экипаж** (`team/crew`, паспорт `experiences/connector`) |
| Локальная | [`docs/`](./docs/) | ТЗ и заметки этого репозитория |
| Микропроекты | [`team/projects/`](./team/projects/) | артефакты задач Экипажа по этому коду |

Оглавление общей: `knowledgebase/README.md`. Локальной: [`docs/README.md`](./docs/README.md).

## Структура (кратко)

| Каталог | Назначение |
|---------|------------|
| `CommonModules/`, `Catalogs/`, … | метаданные расширения |
| `index/` | индекс выгрузки |
| `docs/` | локальная база знаний |
| `team/` | микропроекты Экипажа |
| `.cursor/rules/` | правила агента (`knowledgebase.mdc`, `ekipazh.mdc`) |
