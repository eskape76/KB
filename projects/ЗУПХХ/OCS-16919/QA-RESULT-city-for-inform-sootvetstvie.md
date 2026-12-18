# OCS-16919 — результат QA

**Jira:** https://jira.hh.ru/browse/OCS-16919  
**Дата:** 23.07.2026 (Europe/Moscow)  
**Вход:** `20260723_025500_OCS-16919_CODEREVIEW-FORWARD-QA-city-for-inform-sootvetstvie.md`  
**Резолюция review:** передаю QA  
**База:** `hhhrm_31_karasev` / `hhhrm_vm`  
**Доп. критерий владельца:** still_empty при непустом `area`/`city`/`region` в JSON = сбой (`missed_json`)

**Переименуй чат в `OCS-16919 qa`.**

---

## Резолюция: готово к приёмке

Прогон по порядку ТЗ: Гюллу → все ФЛ. Дефектов нет. Доп. критерий владельца: `missed_json=0`.

---

## Покрытие критериев приёмки

| АП | Результат | Комментарий |
|----|-----------|-------------|
| АП1 Гюллу = `город Баку` | ок | UID `368653d2-…`, `_КИ` + `ПарситьJSON` |
| АП2 РФ из ТЧ без подмены JSON | ок | Пичугин = `Москва г` |
| АП3 вызов без 6-го аргумента | ок | default_off: пусто (как до доработки) |
| АП4 битый JSON | ок | без падения, результат пустой |
| АП5 scope / Соответствие | ок | закрыто code review (передаю QA) |
| АП6 доп. владелец: empty + JSON keys | ок | `missed_json=0` из 31 still_empty |

---

## Прогоны connectorapi

### 1. Гюллу (+ негативы)

Скрипт: `connectorapi_city_for_inform_gullu.bsl`

| Кейс | ok |
|------|----|
| Гюллу `город Баку` | 1 |
| default без 6-го | 1 |
| Пичугин `Москва г` | 1 |
| битый JSON | 1 |
| **fail** | **0** |

HTTP `code=200`, `reason=ok`.

### 2. Все ФЛ + missed_json

Скрипт: `connectorapi_city_for_inform_all_fl_qa.bsl` (базовый all_fl + проверка JSON у still_empty)

| Метрика | Факт | Ориентир аналитика |
|---------|------|--------------------|
| total | 4928 | 4928 |
| from_tc | 4729 | already_filled 4729 |
| from_json | 168 | json_enrich 168 |
| still_empty | 31 | empty_no_json_keys 31 |
| still_empty_ok | 31 | — |
| missed_json | **0** | — |
| regress_tc | 0 | 0 |
| exceptions | 0 | 0 |
| **fail** | **0** | — |

HTTP `code=200`, `reason=ok`.

Срез совпал с `ANALYST-city-for-inform-coverage.md`: все 168 кандидатов на обогащение дали непустой результат; 31 пустых — без ключей `city`/`area`/`region` в JSON.

---

## Негативные кейсы (вне явного списка ТЗ)

- Пустой 6-й аргумент / дефолт `ПарситьJSON=Ложь` — покрыт в gullu.
- Битый JSON на объекте в памяти — покрыт в gullu.
- Регресс ТЧ (РФ с заполненным Город/Регион) — 4729 строк, `regress_tc=0`.
- Empty + заполненные leaf JSON — 0 сбоев (`missed_json`).

---

## Чеклисты

- общий QA: **8/9** (безопасность/роли — N/A для этой точечной доработки `_КИ`; остальное ок)
- эталон connector (QA smoke): **3/5** применимых (happy-path + JSON round-trip логики извлечения ок; token/неактивное правило/Duration HTTP — вне scope задачи)

---

## Дефекты

Нет.

---

## Возврат

- аналитику: —
- архитектору: —
- разработчику: —

---

## Маршрутизация дальше

QA → тимлид / приёмка.

Связанные файлы: `CODEREVIEW-RESULT-city-for-inform-sootvetstvie.md`, `ARCHITECT-tz-city-for-inform.md`, `connectorapi_city_for_inform_gullu.bsl`, `connectorapi_city_for_inform_all_fl_qa.bsl`.
