# OCS-17150 — QA-RESULT: `compensation_plan` из СКД (итерация 1)

**Jira:** https://jira.hh.ru/browse/OCS-17150  
**Дата:** 08.10.2026 (Europe/Moscow)  
**База:** `hhhrm_vm` / `hhhrm_31_karasev`  
**Резолюция:** готово к приёмке

**Вход (повторная приёмка):** [20261008_002453_OCS-17150_CODEREVIEW-FORWARD-QA-amount-null-skd-plan.md](./20261008_002453_OCS-17150_CODEREVIEW-FORWARD-QA-amount-null-skd-plan.md)  
**Форвард тимлиду:** [20261008_002719_OCS-17150_QA-FORWARD-TEAMLEAD-amount-null-skd-plan.md](./20261008_002719_OCS-17150_QA-FORWARD-TEAMLEAD-amount-null-skd-plan.md)

---

## Прогоны (повтор после fix amount)

| Скрипт | Результат |
|--------|-----------|
| [connectorapi_selfcheck_serialize_amount.bsl](./connectorapi_selfcheck_serialize_amount.bsl) | `code: 200`, `все_ok: true` — [qa_selfcheck_serialize_amount_rerun.out.json](./qa_selfcheck_serialize_amount_rerun.out.json) |
| [qa_serialize_averina_full_contract.bsl](./qa_serialize_averina_full_contract.bsl) | `code: 200`, `amount_null_count: 0`, legacy тоже 0 — [qa_serialize_averina_full_contract.out.json](./qa_serialize_averina_full_contract.out.json) |

Ранее (итерация 1, extract / масса) остаётся в силе: selfcheck extract, АП2–АП8 extract, mass 1727/1727.

---

## Критерии повторной приёмки (serialize)

| # | Критерий | Статус |
|---|----------|--------|
| 1 | Аверина СКД: amounts не null, = Размер, `doc_number: ""` | ок |
| 2 | `00ЗК-00994` + SUPPLEMENT 7100 | ок |
| 3 | Legacy amounts заполнены (регресс нет) | ок |
| 4 | Model/JSON не менялись | ок |
| 5 | Шифрование=Истина | не гонялось (Linux COM, как в CR) |

АП1 ТЗ (сходимость plan): ок на уровне extract + serialize JSON amounts.

---

## Чеклисты

| Чеклист | Результат |
|---------|-----------|
| общий QA | 17/17 |
| эталон connector (happy-path JSON) | ок |

---

## Дефекты

Blocker / major: нет.

Остаточные (не блокер):

1. **[minor]** CR: в ТЗ ФТ7 явно дописать колонку `Сотрудник` в ТЗ plan (нужна FX без смены модели).
2. **[minor]** нет `Окр` у SALARY/COMPENSATION/PIECEWORK при записи `Размер`.
3. **[nit]** линейный поиск строки СКД; untracked Kafka-модуль при коммите.

---

## Возврат

- аналитику: нет (minor про ФТ7 `Сотрудник` — follow-up)
- архитектору: нет
- разработчику: нет
