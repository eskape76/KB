# ADR-006: HH-контур приёмки OCS-16463 (ЗУП ХХ VM)

**Статус:** принято, 29.06.2026  
**Jira:** https://jira.hh.ru/browse/OCS-16463  
**Связано:** ADR-003, ADR-005 v2, `TZ-HH-CONTOUR-v1.md`, Dubai pass 29.06

**Контекст:** Dubai-контур (`hhhrm_dubai_vm`, org HH Tech FZ-LLC, AED, FX) закрыт: АП1 + АП2 v2 pass. Владелец требует **второй контур** на `hhhrm_vm`: RUB-org без FX, те же колонки «Оклад»/«Компенсации», prod-код не трогать.

---

## Решение: отдельный ADR, не только addendum к TZ

| Вариант | Плюсы | Минусы | Вердикт |
|---------|-------|--------|---------|
| Раздел в `TZ.md` | Один документ | Смешивает FX-prod scope и HH-only приёмку | Отклонён |
| **ADR-006** | Явные дельты vs ADR-003/005; fork-скрипты ссылаются на один источник | Ещё один ADR | **Выбран** |
| Только README в OCS-16463 | Быстро | Нет формальной traceability | Отклонён |

---

## Дельты vs Dubai (ADR-003 / ADR-005)

| Аспект | Dubai | HH v1 (ADR-006) |
|--------|-------|-----------------|
| ИБ / профиль | `hhhrm_dubai_karasev` / `hhhrm_dubai_vm` | `hhhrm_31_karasev` / `hhhrm_vm` |
| Org | HH Tech FZ-LLC | «Хэдхантер» + «Хедхантер технологии» |
| FX | `нужен_fx = Да` | `нужен_fx = Нет` (АП3) |
| Inline-эталон | S * K, comp: S * K / U | **S as-is** (K=1, U=1; без ПВХ курсов в эталоне) |
| Serializer FX | `_ПрименитьПересчет...` | Тот же вызов; as-is при `нужен_fx = Нет` |
| АП1: когорта | Строки СКД-отчёта (~74 сотр.) | **Все работающие** на `НаДату` в org |
| АП1: СКД на VM | Cross-check (не blocker) | **Не обязателен**; cross-check опционален |
| АП2: когорта | `history > plan` + Даньщин @ 2023-06-01 | **Все** события history у работающих |
| АП2: исключения | Бокшицкий | **Нет** |
| Prod / git | Правки `ххИнтеграцияEDP` | **Только partial load** + fork `.bsl` |
| Скрипты | `connectorapi_dubai_*` | **`connectorapi_hh_*`** (новые файлы) |

---

## Inline-эталон без FX (ADR-006 п.1)

**Контекст:** на HH org может существовать показатель `КурсУЕ` ≠ 1 без `ХХ_Валюта`. Dubai-inline умножает на K/U из документов — для RUB-org это даёт ложные расхождения с serializer (FX off).

**Решение:** в fork `connectorapi_hh_*` эталонные суммы:

- salary-path: `S` из periodica / ПН (как запросы ADR-003), **без** `* K`;
- comp-path: `ВкладВФОТ` из PFOT max-периода, **без** `/ U`;
- округление: `Окр(..., 2)` как в prod.

Serializer и слой A по-прежнему используют `_ПрименитьПересчетСуммыВалютныйEDP` — при `нужен_fx = Нет` возвращает входную сумму.

---

## Org: один скрипт, цикл (ADR-006 п.2)

**Варианты:**

1. Два прогона CLI (разные `.bsl` или параметр) — проще отладка, два QA-артефакта.
2. **Один `.bsl`, массив org, внешний цикл** — один pass/fail, один CSV.

**Решение:** вариант 2. Массив в начале скрипта:

```bsl
ИменаOrg = Новый Массив;
ИменаOrg.Добавить("Хэдхантер");           // уточнить точное наименование на VM
ИменаOrg.Добавить("Хедхантер технологии");
```

Поиск: `Справочники.Организации.НайтиПоНаименованию(Имя, Истина)`; при пустой ссылке — `code 500`, `reason org not found`.

Итоговые метрики (`report_fail`, `history_event_fail`) — **сумма по org**; в CSV каждая строка с колонкой `org`.

---

## АП2: полная когорта и батчи (ADR-006 п.3)

**Контекст:** Dubai ограничивал primary когортой `history > plan` (~45 сотр.) + Даньщин. На HH владелец: **все работающие**, без spot-check.

**Решение:**

| Уровень | Правило |
|---------|---------|
| Отбор сотрудников | Действующие «Работа» на `ТекущаяДата()` в org (см. fork spec) |
| Отбор событий | Каждое `compensation_history` с `changed_at` + `compensation_type_id`; skip доплат из `ПолучитьНачисленияДоплаты()` |
| Blocker | `history_event_fail = 0` глобально |
| Батчи | **Минимум:** один executeCode на org (2 вызова скрипта допустимы через обёртку CLI). При timeout QA: второй уровень — срез по N сотрудников (N=50), параметр в комментарии скрипта |

**Не делать:** фильтр `history > plan`; принудительное включение Даньщина/Бокшица.

---

## Partial load (ADR-006 п.4)

Минимальный listfile (пути относительно `hrm_dev/` или `hrm_dubai/`):

```text
CommonModules/ххИнтеграцияEDP.xml
CommonModules/ххИнтеграцияEDP/Ext/Module.bsl
CommonTemplates/ххModel_edp_incoming_compensation.xml
CommonTemplates/ххModel_edp_incoming_compensation/Ext/Template.xml
```

Источник `CFG`: `/media/psf/Documents/Cursor/ЗУПХХ/hrm_dev` (или `hrm_dubai`).  
После load: `/UpdateDBCfg -server`.  
`ххОтчетПоПремированиюСвернутый` — **не грузить** для v1.

---

## Smoke-цепочка (порядок)

1. Partial load (admin + dev)
2. `connectorapi_edp_init_smoke.bsl`
3. `connectorapi_pvh_hh_valuta_check.bsl` (ПВХ `ХХ_Валюта` отсутствует или пуст на org)
4. `connectorapi_hh_fx_helper_smoke.bsl`
5. `connectorapi_hh_serialize_vs_report.bsl` (АП1 baseline)
6. `connectorapi_hh_history_vs_report_date_slice.bsl` (АП2)
7. `connectorapi_hh_serialize_vs_report.bsl` (регресс АП1)

---

## Последствия

- Fork-скрипты — **копия** Dubai + дельты из таблицы выше; Dubai-файлы **не менять**.
- QA закрывает HH v1 по метрикам `TZ-HH-CONTOUR-v1.md`, не по Dubai CSV.
- Техдолг: дублирование inline-запросов в `hh_*` и `dubai_*`; общий include-модуль — вне scope v1 (executeCode без `Функция`).
- Sync git dev↔dubai для EDP-пары — no-op; решение Q7 владельца — отдельно.

---

## Критерии готовности ADR-006

| # | Критерий | Статус |
|---|----------|--------|
| 1 | Дельты vs ADR-003/005 | да |
| 2 | Inline без FX | да |
| 3 | Org loop / имена скриптов | да |
| 4 | АП2 полная когорта + батчи | да |
| 5 | Partial load + smoke chain | да |
| 6 | Форвард разработчику | `20260629_212000_OCS-16463_ARCHITECT-FORWARD-DEVELOPER-hhhrm-test-vm.md` |
