# Client Bridge — требования v1 (согласовано)

> Статус: **реализация MVP** по ответам владельца 2026-05-31.

## Решения

| # | Тема | Решение |
|---|------|---------|
| 1 | Базы | Любая с Коннектором |
| 2 | Запуск EPF | Вручную пользователем; журнал на форме (время поступления/выполнения, без кода) |
| 3 | Экземпляры EPF | Одна на базу; конкуренция нескольких форм — не решаем |
| 4 | Выполнение шагов | **EPF** выполняет весь массив `command` (Сервер + Клиент), не connectorapi |
| 5 | Транспорт | Только **СообщениеПользователю**; без регистров |
| 6 | Таймаут HTTP | Нет; запрос ждёт до результата |
| 7 | Безопасность | Токены connectorapi |
| 8 | Аудит | Нет (пока) |
| 9 | Артефакты | `~/Documents/cursor/clientbridge/` → EPF через `build_epf.sh` на Ubuntu |
| 10 | Коннектор | Без правок расширения; `executeCode` + произвольный JSON (`S.jsonDocument`) |
| 11 | Knowledgebase | `docs/connectorapi/client-bridge.md` |

## Архитектура

```
Cursor → POST { executeCode: dispatch, command: [...] }
       → ООП.ФоновоеЗадание(Объект) — код в jsonDocument.clientBridge.modules
       → EPF опрашивает ФЗ, выполняет command[]
       → ООП.ФоновоеЗадание(ClientBridgeResult) — RESULT в сообщениях
       → HTTP poll → response.result
```

## Артефакты

| Путь | Назначение |
|------|------------|
| `~/Documents/cursor/clientbridge/` | Исходники EPF + `oop_modules/` |
| `conf_boxes/CommonModules/ClientBridgeФоновые` | **удалён** — ФЗ через `ООП.ФоновоеЗадание`, код в JSON |
| `scripts/code/clientbridge/oop_module_*.bsl` | Тела модулей для `БиблиотекаКлассов.Модули` |
| `scripts/connectorapi_1c.py` | `json-file` для сложного JSON |
| `knowledgebase/docs/connectorapi/` | Документация для агентов |

## Следующие шаги

- [x] Собрать EPF (`DISPLAY=:0` на Ubuntu)
- [x] E2E pipeline: `scripts/run_clientbridge_e2e.sh` (simulate)
- [ ] E2E с **вручную** открытой EPF на рабочем месте
- [ ] Шаблон «найти и открыть ПоступлениеНаРасчетныйСчет»
- [ ] ООП-объекты в jsonDocument (план)
