# OCS-16900 — результат QA (reference global)

**Jira:** https://jira.hh.ru/browse/OCS-16900  
**Дата:** 04.08.2026 (Europe/Moscow)  
**Вход:** `20260804_010706_OCS-16900_CODEREVIEW-FORWARD-QA-reference-global.md`  
**Резолюция CR:** передаю QA  
**База:** `hhhrm_31_karasev` / профиль `hhhrm_vm`  
**Скрипт:** `OCS-16900/connectorapi_qa_reference_global_acceptance.bsl`  
**Лог:** `OCS-16900/connectorapi_qa_reference_global_acceptance.out`

**Переименуй чат в `OCS-16900 qa`.**

---

## Резолюция: готово к приёмке

Критерии приёмки ТЗ §(а)(б)(в) пройдены на `hhhrm_vm`. Blocker/major нет. АП13 (границы diff) закрыт CR + статикой scope.

---

## Покрытие критериев приёмки

| КП | Результат | Комментарий |
|----|-----------|-------------|
| АП1 FA serialize ключи/даты | ок | count=6, пустые даты `""` / формат 10 |
| АП2 PG serialize | ок | count=39 |
| АП3 RC serialize + name=Наименование + coefficient | ок | count=10, name сверка с каталогом |
| АП4 office serialize code/даты пустые | ок | count=14 |
| АП5 position_level новый каталог + даты | ок | count=35, `ххУровеньДолжности` |
| АП6 positions.description stub | ок | `""` |
| АП7 FA Process create/update + без дубля | ок | code=200, дубль=1, имя после UPDATE |
| АП8 PG + RC (coefficient=0) | ок | PG/RC созданы, Коэффицент=0 |
| АП9 office Владелец=Территория | ок | ЗСО + ПВХ |
| АП10 position_level даты через `_Дата` | ок | 2025-06-01 / 2026-12-31 |
| АП11 grade local | ок | IGNORED as External, объект не создан |
| АП12 РС типы / нет старого | ок | 4 новых типа, старый отсутствует, записей 0 |
| АП13 границы (Process_Entity / employee) | ок | закрыто CR; вне живого Process |

---

## Прогон connectorapi

```bash
env -u OFFICE_EKARASEV_PASSWORD -u CONNECTOR_HTTP_PASSWORD -u CONNECTOR_HTTP_USER \
  python3 ~/Documents/Cursor/v8_SelfStorage_Acc/scripts/connectorapi_1c.py \
  --profile hhhrm_vm --timeout 300 \
  code-file OCS-16900/connectorapi_qa_reference_global_acceptance.bsl
```

Итог: `успех=true`, `ошибки=""`.

Ключевые факты Process:

| Метрика | Факт |
|---------|------|
| FA create/update | 200 / 200, дубль=1 |
| PG / RC | 200 / 200, coefficient=0 |
| office | 200, владелец Территория |
| level | 200, тип `ххУровеньДолжности` |
| grade local | reason: IGNORED as not GLOBAL / External |

---

## Негативные кейсы

1. Повторный UPDATE office тем же `edp_id` — один объект (`негатив_office_идемпотентность=true`).
2. RC с пустым `name` — Process не падает исключением (`code=200`), создаётся элемент с пустым наименованием. Не блокер ТЗ (обязательность name в контракте не запрещает пустую строку на уровне ЗУП).
3. grade без локального соответствия — не создаётся (АП11).
4. (из CR, контракт) office `start_date`/`end_date` Params `_Дата("")` — при непустой дате из EDP разбор Params может упасть; по контракту даты пустые. Наблюдение CR, не дефект итерации.

---

## Чеклисты

- общий QA: **13/15** (безопасность/роли N/A для этой итерации; пароли/токены не трогали)
- эталон connector QA smoke: **2/5** применимых (happy-path Process + serialize; token / неактивное правило / Duration HTTP вне scope)

---

## Дефекты

Нет blocker/major/minor по результатам прогона.

Открытый вопрос ТЗ (не блокер): `positions.description` — тимлид спросит в Jira (ADR-003).

---

## Возврат

- аналитику: —
- архитектору: —
- разработчику: —

---

## Связанные файлы

- `ARCHITECT-tz-reference-global.md`
- `DEVELOPER-SUMMARY.md`
- `20260804_010706_OCS-16900_CODEREVIEW-FORWARD-QA-reference-global.md`
- `connectorapi_qa_reference_global_acceptance.bsl`
- `ADR-001` / `ADR-002` / `ADR-003`
