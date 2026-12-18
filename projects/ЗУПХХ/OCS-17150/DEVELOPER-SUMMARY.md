# OCS-17150 — DEVELOPER-SUMMARY

**Jira:** https://jira.hh.ru/browse/OCS-17150  
**Дата:** 04.11.2026 13:17 (Europe/Moscow)  
**Форвард code review (triggers settings):** [20261104_131754_OCS-17150_DEVELOPER-FORWARD-CODEREVIEW-compensation-triggers-skd.md](./20261104_131754_OCS-17150_DEVELOPER-FORWARD-CODEREVIEW-compensation-triggers-skd.md)  
**Предыдущий форвард (FX legacy-safe):** [20261008_022108_OCS-17150_DEVELOPER-FORWARD-CODEREVIEW-fix-bonus-amount-fx-legacy.md](./20261008_022108_OCS-17150_DEVELOPER-FORWARD-CODEREVIEW-fix-bonus-amount-fx-legacy.md)

---

## Итерация 5 — compensation triggers objectType + preprocess

### Изменённые / созданные файлы

| Файл | Суть |
|------|------|
| `edp_connector_settings/preprod.edp_incoming_compensation.json` | целевой канон: 9 objectType, bonuses.document, Индексация, РК/СН |
| `edp_connector_settings/prod_Участники_edp_incoming_compensation.json` | тот же состав (ИБ prod не трогали) |
| `OCS-17150/connectorapi_apply_compensation_triggers_settings.bsl` | запись канона в участника |
| `OCS-17150/connectorapi_selfcheck_compensation_triggers_settings.bsl` | матрица после записи |

Конфигурация / serialize / model / JSON / ядро **не** менялись.

### Реализация

1. `_objectType` Утверждение/Изменение ШР → активные `objectType`.
2. Добавлены: Индексация ШР, ЗначенияПериодическихПоказателей…Сотрудников, ПроцентыСевернойНадбавкиФизическихЛиц.
3. `preprocess.bonuses.document`: `Позиция` или `ПозицияШтатногоРасписания` (через метаданные ТЧ); пустой массив → прерывание сессии.
4. Индексация: `&preprocess.bonuses` + `&preprocess.bonuses.document`.
5. Показатели: алиас `&preProcess.…ПлановыеНачисления`.
6. СН: `query.sn_employees` (стиль 1.7) + preprocess физлица→сотрудники.
7. Убран мусор `_preProcess.…ПлановыеНачисления` (тень из выгрузки марта).
8. Порядок ТЧ: kafka/criteria → objectType (employee / шум / staff_unit) → shared bonuses + query → preprocess по тем же группам.

### Ubuntu VM (что реально сделано)

- Макет `КоннекторНастройкиEDP_Settings_20261104` (копия 20260929, diff только `edp_incoming_compensation`): partial load DESIGNER 8.5.1 + UpdateDBCfg отдельно (связка Load+Update в одном вызове на 8.5.1 падает segfault).
- Участник `000000011` сейчас называется `edp_incoming_compensation` (раньше был `copy_…`; в этом шаге имя карточки не менял).
- Apply канона в ТЧ Параметры + selfcheck `все_ok: true`, `нет_camel_preProcess: true`, query в конце.

### Самопроверка connectorapi

| | |
|--|--|
| Профиль | `hhhrm_vm` (`hhhrm_31_karasev`) |
| Участник на VM | `copy_edp_incoming_compensation` (канонического `edp_incoming_compensation` нет) |
| Apply | `code-file OCS-17150/connectorapi_apply_compensation_triggers_settings_vm_copy.bsl` → `code: 200`, `COUNT_objectType=9` |
| Selfcheck | `…_selfcheck_…_vm_copy.bsl` → `code: 200`, `все_ok: true`, `_objectType_count=0`, bonuses.document/query.sn/Индексация ok |
| Канон `edp_incoming_compensation` | selfcheck → `500` «участник не найден» (ожидаемо на этой ИБ) |

Артефакты: `connectorapi_apply_…_vm_copy.out.json`, `connectorapi_selfcheck_…_vm_copy.out.json`.  
Заливка боевого/preprod участника: после CR — apply без `_vm_copy`.

### Чеклист

- [x] Только Params участника / зеркала JSON
- [x] Запросы 1.7 в `query.sn_employees`
- [x] Нет ё в идентификаторах затронутых артефактов
- [x] Форвард CR

---

## Итерация 4b — safe FX `bonus_amount` (legacy `Ссылка`/`Период`)

### Изменённые файлы

| Файл | Суть |
|------|------|
| `hrm_dev/CommonModules/ххИнтеграцияEDP/Ext/Module.bsl` | `_БезопасноеЗначениеРеквизитаОбъектаFX`; conditional `bonus_amount` |
| `OCS-17150/connectorapi_selfcheck_serialize_staff_unit_bonus_amount.bsl` | SKD + legacy smoke |
| `OCS-17150/connectorapi_selfcheck_serialize_staff_unit_bonus_amount.out.json` | результат |

### Реализация

1. **`_БезопасноеЗначениеРеквизитаОбъектаFX`** — Структура.`Свойство` / `Объект[Имя]` / fallback.
2. **`_FXРегистраторПоОбъекту` `bonus_amount`:** читать `Ссылка` если есть и заполнена; иначе `Неопределено`.
3. **`_FXДатаПериодаПоОбъекту` `bonus_amount`:** читать `Период` если есть; иначе `ТекущаяДатаСеанса()`.
4. СКД `ПропуститьFX = Истина` без изменений.

### Самопроверка connectorapi

| | |
|--|--|
| Профиль | `hhhrm_vm` |
| Partial load | listfile `bonus_amount_fx`, DESIGNER exit=0 |
| Команда | `env -u OFFICE_EKARASEV_PASSWORD … code-file OCS-17150/connectorapi_selfcheck_serialize_staff_unit_bonus_amount.bsl` |
| Результат | `code: 200`, `все_ok: true` |

- SKD: 306600.96 / 817602.56; null=0; stoppers=0
- Legacy: registrar_filled=2, period_filled=2, fx_params_ok, serialize null=0

### Чеклист

- [x] Нет безусловного fallback при наличии полей
- [x] EXTCODE OCS-17150, было/стало
- [x] SKD + legacy selfcheck на VM

---

## Итерация 4 — fix serialize `staff_unit.bonus.amount` (кратко)

Безусловный `bonus_amount` → `Неопределено` / `ТекущаяДатаСеанса()` + `ПропуститьFX` на СКД. Закрыл null на SKD; CR вернул из-за регресса legacy-курса → 4b.

---

## Итерация 3 — staff_unit.bonus + plan ШЕ из СКД (+ Окр)

### Изменённые файлы

| Файл | Суть |
|------|------|
| `hrm_dev/CommonModules/ххИнтеграцияEDP/Ext/Module.bsl` | ADR-001 ядро; СКД-пути bonus/plan ШЕ; Окр; развилки extract |
| `OCS-17150/listfile_partial_load_ocs17150_staff_unit_skd.txt` | listfile partial load |
| `OCS-17150/connectorapi_selfcheck_staff_unit_bonus_plan_skd.bsl` | самопроверка |
| `OCS-17150/connectorapi_selfcheck_staff_unit_bonus_plan_skd.out.json` | результат |

Model / JSON / histories / `job_price_history` **не** менялись.

### Реализация

1. **`_СкомпоноватьОтчетПоПремиямСвернутый`** — fact / ФильтрРабота / ПоляВыбора; без записи в кэш; ошибка → `ЗаписьЛога(..., Истина)` + `Неопределено`.
2. **`_ПолучитьДанныеСКДОтчетПоПремиям`** — тонкая обёртка: кэш → ядро (fact=true, Работа, поля employee) → запись `ДанныеСКДОтчетПоПремиям`.
3. **`_ИзвлечьПремированияШР` / `_ИзвлечьНачисленияШР`** — развилка `ДанныеНачисленийИзСКД <> Ложь` → СКД; иначе legacy.
4. **Bonus ШЕ** — fact=true, без Работа; все строки по `Позиция`; разворот Месяц/Квартал/Год; `Процент = коэффициент × 100`; колонка `Позиция` для FX `bonus_amount`.
5. **Plan ШЕ** — fact=false, без Работа; корзины как employee; `Код = Объект.Код`, `Дата` из `ДатаВступленияВДолжность`; `ПозицияШтатногоРасписания` для FX.
6. **Окр** — SALARY / COMPENSATION / PIECEWORK при записи `Размер` (`_РазмерКорзиныСКДСОкруглением`).
7. Общий расчёт корзин — `_РазмерыКорзинСКД`; валидация колонок — `_ПроверитьКолонкиСКД`.

### Самопроверка connectorapi

| | |
|--|--|
| Профиль | `hhhrm_vm` (`hhhrm_31_karasev`) |
| Partial load | 08.10.2026, `vm_partial_load_config.sh --profile dev --listfile OCS-17150/listfile_partial_load_ocs17150_staff_unit_skd.txt`, DESIGNER exit=0, UpdateDBCfg ok |
| Команда | `env -u OFFICE_EKARASEV_PASSWORD -u CONNECTOR_HTTP_PASSWORD -u CONNECTOR_HTTP_USER python3 …/connectorapi_1c.py --profile hhhrm_vm --timeout 600 code-file OCS-17150/connectorapi_selfcheck_staff_unit_bonus_plan_skd.bsl` |
| Результат | `code: 200`, `reason: ok`, `все_ok: true` |

Метрики:

- Аверина bonus: Квартал 120 / 306600.96; Год 320 / 817602.56
- Аверина plan ШЕ fact=false: SALARY=159688, RK=47906.4, SN=47906.4, COMPENSATION=500
- Лавренова / вакантная (200 / 472000, без стопора) / employee кэш+Окр / legacy flag — ok
- После ШЕ-extract ключ `ДанныеСКДОтчетПоПремиям` отсутствует

### Чеклист разработчика

- [x] Запросы 1.7 / выравнивание `=` / ведущие запятые
- [x] EXTCODE OCS-17150, `}EXTCODE`, `// было:` / `// стало:` на заменах
- [x] Нет правок model/JSON
- [x] ADR-001 (ядро, нет кэша ШЕ)
- [x] Самопроверка connectorapi выполнена

---

## Итерация 2 — fix `amount: null` (кратко)

Колонка `Сотрудник` в ТЗ plan СКД; Structure→`Неопределено` в `_FXРегистраторПоОбъекту`. Serialize selfcheck ok.

---

## Итерация 1 — extract СКД employee (кратко)

`accrualsFromSkd` → `ДанныеНачисленийИзСКД`, `#Область НачисленияСКД`.
