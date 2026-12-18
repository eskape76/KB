# OCS-16900 — [EDP][Двушка] Расширение контракта, Kafka

[Jira OCS-16900](https://jira.hh.ru/browse/OCS-16900)

## Суть

Расширить исходящие контракты ЗУП → EDP (`edp_incoming_employee|structure|reference`): новые поля ШЕ/грейда/справочников и `office_affiliation`, заполнять при отправке в топик. Денежные `grade_*` — шифровать как сейчас.

## Папка задачи

| Артефакт | Назначение |
|---|---|
| `TEAMLEAD-COMPARE-xxJSON-vs-wiki.md` | Сверка макетов ххJSON vs вики |
| `compare_contracts.json` | Машинный diff путей полей |
| `hrm_dev_xxJSON/` | Снимок 7 макетов `ххJSON_*` из `hrm_dev` |
| `wiki_kafka_prod/` | Выгрузка JSON с wiki «Kafka - прод» |

## План Экипажа

Паспорт стиля: `knowledgebase/team/experiences/connector/STYLE-PASSPORT.md` (интеграция EDP / коннектор).

1. **Тимлид** — сверка контрактов (готово)
2. **Reference** — аналитик → архитектор → разработчик → CR → QA → приёмка (готово: Model/BSL, триггеры `20260803`, `_ИзвлечьСсылки`)
3. **Employee + structure** — аналитик → архитектор → разработчик → CR → QA → **приёмка владельца** (сейчас)

## Текущий шаг

**Приёмка владельца — employee + structure Expression** (04.08.2026).

Форвард: `20260804_052457_OCS-16900_TEAMLEAD-FORWARD-OWNER-acceptance-employee-structure.md`  
QA: готово к приёмке; batch 300 ШЕ vs «Премии свёрнутый» — номер + min MSK 300/300.  
Отчёт: `QA-RESULT-employee-structure.md`. ТЗ: `ARCHITECT-tz-employee-structure.md` + ADR-005/006.

Reference-трек принят ранее. Serialize reference ок; **deserialize между базами ещё не прогнан**.

## План текущего трека

1. Аналитик — (**готово**)
2. Архитектор — (**готово**)
3. Разработчик → CR → QA — (**готово**)
4. Приёмка владельца — (**сейчас**)

## Перед продом (reference + employee/structure)

1. **Форс подсистемы грейды** — `zaprosnik_force_podsistema_greydy.query.txt`
2. **Зачистка РС** (ADR-001) — файлы Запросника + `JIRA-NOTE-cleanup-attachment.md`. В Jira по зачистке пока не публиковать.
3. **Deserialize reference между базами** — тест владельца/QA (ещё не сделан).
4. Опционально: smoke filled FA/PG/RC/level `*_edp_id` на стенде, где объекты в РС висят на ШЕ.

## Открытые вопросы

1. `positions.description` — stub `""` (ADR-003); вопрос в Jira (comment 11992748), ждём ответ
2. При выкладке ЦОЗ/Дубай: сверить `Строка(ПВХ Территория)`
3. Вне текущего scope: `is_vacant` / `staff_available`; `is_maternity`; `edp_vibe_city` (OCS-16927); смена типа доп. реквизита `УровеньДолжности`
