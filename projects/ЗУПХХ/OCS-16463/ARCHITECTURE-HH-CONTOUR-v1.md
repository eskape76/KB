# OCS-16463 — архитектура HH-контур v1

**Jira:** https://jira.hh.ru/browse/OCS-16463  
**ТЗ:** `TZ-HH-CONTOUR-v1.md`  
**ADR:** `ADR-006-hh-contour-acceptance.md`

---

## Контур

```mermaid
flowchart LR
  subgraph git [Git ЗУПХХ]
    HRM[hrm_dev / hrm_dubai]
    BSL[connectorapi_hh_*.bsl]
  end
  subgraph vm [Ubuntu VM]
    IB[hhhrm_31_karasev]
    API[connectorapi execquery]
  end
  HRM -->|partial load| IB
  BSL -->|POST token=cursor| API
  API --> MOD[ххИнтеграцияEDP]
  MOD --> JSON[edp_incoming_compensation JSON]
  BSL --> INLINE[inline-эталон oklad/comp]
  JSON --> CMP{АП1 / АП2}
  INLINE --> CMP
```

Dubai-контур изолирован: те же git-модули, другая ИБ, другие `.bsl`.

---

## Метаданные

| Объект | Действие | Назначение |
|--------|----------|------------|
| `CommonModules.ххИнтеграцияEDP` | partial load на VM | Serializer + FX helper (без правок git) |
| `CommonTemplates.ххModel_edp_incoming_compensation` | partial load на VM | Макет десериализации |
| `Reports.ххОтчетПоПремированиюСвернутый` | **не грузить** v1 | Inline-эталон в скрипте |
| `OCS-16463/connectorapi_hh_serialize_vs_report.bsl` | **создать** | АП1 HH |
| `OCS-16463/connectorapi_hh_history_vs_report_date_slice.bsl` | **создать** | АП2 v2 HH |
| `OCS-16463/connectorapi_hh_fx_helper_smoke.bsl` | **создать** | FX smoke HH |
| `OCS-16463/partial_load_hhhrm_vm_listfile.txt` | **создать** | Listfile partial load |
| `connectorapi_dubai_*.bsl` | без изменений | Dubai regression |

---

## Слои

| Модуль / артефакт | Ответственность |
|-------------------|-----------------|
| `ххИнтеграцияEDP` | Prod serializer, `_Извлечь*`, FX helper — **read-only** на HH тесте |
| `ххПремирование` | Классификация oklad/comp (`ПолучитьНачисленияОклады` и др.) — as-is |
| `connectorapi_hh_serialize_vs_report.bsl` | АП1: inline-эталон без FX, слой A/B, опциональный СКД cross-check |
| `connectorapi_hh_history_vs_report_date_slice.bsl` | АП2 v2: event-level, inline@D без FX |
| `connectorapi_edp_init_smoke.bsl` | Smoke модуля (общий) |
| `connectorapi_pvh_hh_valuta_check.bsl` | Диагностика ПВХ (общий) |
| Admin: `vm_partial_load_config.sh --profile dev` | Заливка listfile на VM |

---

## Точки расширения

- **Массив org** в начале каждого `connectorapi_hh_*.bsl` — единственная точка смены scope org v1.
- **`ДопускРуб`** — константа в скрипте (1).
- **`ЛимитСотрудников`** — 0 = все; для батча при timeout — N>0 (ADR-006).
- **Hook `OCS16463.НаДатуСреза`** — не использовать в HH АП2 (primary history@D без hook, как ADR-005).

---

## Контракты

| Контракт | HH v1 |
|----------|-------|
| connectorapi | `POST …/hhhrm_31_karasev/hs/connectorapi/execquery?token=cursor` |
| Ответ | `{ code, reason, response: { CSV } }` |
| Serialize cache | `Шифрование=Ложь`, `Обезличить=Ложь`, `event_type=UPDATE` |
| EDP JSON | Без изменений контракта (`TZ.md` НФТ1) |
| Pass АП1 | `e2e_plan_fail=0`, `report_fail=0` |
| Pass АП2 | `history_event_fail=0` |

---

## Спека fork-скриптов (дельты от Dubai)

### `connectorapi_hh_serialize_vs_report.bsl` ← `connectorapi_dubai_serialize_vs_report.bsl`

| # | Dubai | HH fork |
|---|-------|---------|
| 1 | Одна org `HH Tech FZ-LLC` | Цикл по `ИменаOrg` (2 RUB-org) |
| 2 | Когорта из СКД `Вывести` | Запрос работающих сотрудников org на `НаДату` |
| 3 | Inline oklad: `S * K` | Inline oklad: `S` (без K) |
| 4 | Inline comp: `V * K / U` | Inline comp: `V` (без U) |
| 5 | ПВХ K/U в эталоне | Убрать блоки ПВХ курсов из **эталона** |
| 6 | СКД cross-check в CSV | Опционально: обернуть в `Если Ложь` или оставить с пометкой `скд_информативно` |
| 7 | Заголовок CSV | `HH contour`, колонка `org` |
| 8 | FX smoke строка | Per org: `нужен_fx = Нет` |

**Запрос работающих (рекомендация):**

```bsl
// срез кадровых состояний на НаДату; уточнить при отсутствии поля в базе
выбрать
	Сотрудники.Ссылка Сотрудник
	, Сотрудники.Наименование Наименование
из Справочник.Сотрудники Сотрудники

	внутреннее соединение РегистрСведений.КадроваяИсторияСотрудников.СрезПоследних(
		&НаДату, ) Как Кадр по
		Кадр.Сотрудник = Сотрудники.Ссылка
		и Кадр.ВидСобытия <> ЗНАЧЕНИЕ(Перечисление.ВидыКадровыхСобытий.Увольнение)

где
	Сотрудники.ГоловнаяОрганизация = &Организация
	и НЕ Сотрудники.ПометкаУдаления
```

Если регистр/поле отличается в конфигурации — эквивалентный отбор «не уволен на дату»; зафиксировать в комментарии EXTCODE-free в `.bsl`.

**Слой A/B, `_ЭтоПутьОкладаОтчета`, `_ПрименитьПересчет...`** — без изменений логики классификации; FX helper вернёт as-is.

---

### `connectorapi_hh_history_vs_report_date_slice.bsl` ← `connectorapi_history_vs_report_date_slice.bsl`

| # | Dubai | HH fork |
|---|-------|---------|
| 1 | Org HH Tech | Цикл `ИменаOrg` |
| 2 | Когорта `history > plan` | **Все** работающие в org |
| 3 | + Даньщин принудительно | **Убрать** |
| 4 | Исключить `%Бокшицкий%` | **Убрать** фильтр |
| 5 | Эталон@D с FX (K/U) | Эталон@D **без** K/U (как АП1 HH) |
| 6 | Метрики `даньщин_*` | **Убрать**; оставить `history_event_ok/fail` |
| 7 | CSV заголовок | `HH contour`, колонка `org` |
| 8 | Event-level primary | **Без изменений** семантики ADR-005 v2 |

Первый проход по org: собрать всех работающих → для каждого serialize → все события history → сравнение.

---

### `connectorapi_hh_fx_helper_smoke.bsl` ← `connectorapi_fx_helper_smoke.bsl`

| # | Dubai | HH fork |
|---|-------|---------|
| 1 | Одна org HH Tech | Обе org v1 |
| 2 | Ожидание `нужен_fx = Да` | **`нужен_fx = Нет`** для каждой |
| 3 | Имена ключей CSV | `нужен_fx_<краткое_имя_org>` |

---

## Риски и техдолг

| Риск | Влияние | Митигирование |
|------|---------|---------------|
| Timeout АП2 на полной когорте | fail QA | 2 вызова (по org); лимит N сотрудников |
| Неточное имя org | code 500 | `НайтиПоНаименованию(..., Истина)` + ручная проверка на VM |
| ИБ HH старше 16463 | ложный fail | Partial load перед smoke (blocker) |
| КурсУЕ ≠ 1 без FX | расхождение если не упростить эталон | ADR-006: эталон без U |
| Дублирование inline в 3+ файлах | drift при смене отчёта | Техдолг; sync при изменении Template.xml |
| Путаница Dubai vs HH `.bsl` | прогон не той базы | Префикс `hh_` / `dubai_`; профиль CLI в RUNBOOK |
