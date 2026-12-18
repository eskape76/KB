# OCS-16900 — DEVELOPER-SUMMARY (employee + structure Expression)

**Jira:** https://jira.hh.ru/browse/OCS-16900  
**Дата:** 04.08.2026 (Europe/Moscow)  
**Эталон:** `hrm_dev`  
**Статус:** ключ helper API — **`Бэнд`** (буква **э**, не **ё**; правило без «ё» не применимо); залито; selfcheck ok → code review

**Форвард CR:** `OCS-16900/20260804_050523_OCS-16900_DEVELOPER-FORWARD-CODEREVIEW-employee-structure-band-yo.md`  
(возврат CR `20260804_045754_…-yo.md` — **ошибка CR**: в `Бэнд` нет «ё», есть «э»)

---

## После CR по «ё» (04.08.2026)

CR потребовал `Бенд` по `bsl-identifiers-bez-bukvy-yo.md`. Ошибка: в слове **`Бэнд`** стоит буква **э** (как в МД `ххГрейды.Бэнд`), а не **ё**. Это разные буквы; правило «без ё» на `Бэнд` не распространяется. Код остаётся с `Бэнд`. `Бенд` (через «е») — неверное написание.

## Изменённые / созданные файлы

| Файл | Действие |
|------|----------|
| `hrm_dev/CommonModules/ххИнтеграцияEDP/Ext/Module.bsl` | helper `_ГрейдШтатнойЕдиницы` (+ кэш ADR-005); FX `staff_unit_grade` (ADR-006) |
| `hrm_dev/CommonTemplates/ххJSON_edp_incoming_employee` | + `office_affiliation_edp_id` |
| `hrm_dev/CommonTemplates/ххModel_edp_incoming_employee` | Expression office; Params пусто |
| `hrm_dev/CommonTemplates/ххJSON_edp_incoming_structure` | + gap FA/PG/RC/universal/grade_* |
| `hrm_dev/CommonTemplates/ххModel_edp_incoming_structure` | Expression gap; раскоммент level; band/grade id; Params пусто |
| `OCS-16900/listfile_partial_load_employee_structure.txt` | listfile partial load |
| `OCS-16900/connectorapi_employee_structure_selfcheck.bsl` | самопроверка |

`hrm_coz` / `hrm_dubai` — не трогал. `ххФормы` — не вызывал и не менял.

---

## Ключевые решения

1. office: `_EDP_ID(_ДРеквизит(Объект, "Территория"), Кэш, ЗначениеЗаполнено(...))` — не `_СотрТерритория`.
2. Грейд: серверный `_ГрейдШтатнойЕдиницы(Объект, Поле, Кэш)` — запрос как форма элемента ШЕ, кэш по `Объект.Ссылка`.
3. Деньги grade: `_ЗашифроватьСуммуВалютныйEDP` + `_ПараметрыFXВалютныйEDP(..., "staff_unit_grade")`.
4. FX: отдельные `ИначеЕсли` во всех `_FX*ПоОбъекту` (орг=`Владелец`, рег/начисление пусто, дата=`ТекущаяДатаСеанса()`).
5. Params scope — пустые. `is_maternity` не добавляли. Существующие ключи ххJSON не удаляли.

---

## QA / приёмка: эталон сверки грейдов

Serialize `staff_units.grade_*` / band сверять с **отчётом «Премии свёрнутый»** (там есть грейды) на тех же ШЕ / FA+PG+level+дате. Не опираться только на форму элемента ШЕ как на единственный UI-эталон чисел.

---

## Самопроверка connectorapi

Профиль: `hhhrm_vm` (`hhhrm_31_karasev`), 04.08.2026.

| Шаг | Результат |
|-----|-----------|
| partial load module+Model+JSON | DESIGNER exit=0, UpdateDBCfg ok |
| CheckModules | exit=101 на **чужих** ошибках (`OPI_S3`, `ххПодразделение`); в `ххИнтеграцияEDP` ошибок нет |
| selfcheck | `успех: true` |

Метрики: `office_filled_ok=true`, `office_empty_ok=true`, `grade_number_ser=18`, `grade_1c_filled=true`, `grade_min_через_шифр=true` (тип String при `Шифрование=Ложь`), FX `staff_unit_grade` org/reg/date ok, `is_maternity` отсутствует, `last_busy_day` на месте.

Замечание: на Ubuntu VM `Шифрование=Истина` падает на COM (`COM objects are only supported in Windows OS`) — путь Expression через `_ЗашифроватьСуммуВалютныйEDP` проверен с `Шифрование=Ложь` (строка числа). Полный AES — на Windows / боевом окружении с OpenSSL.

```bash
cd ~/Documents/Cursor/v8_SelfStorage_Acc
./scripts/vm_partial_load_config.sh --profile dev \
  --listfile ~/Documents/Cursor/ЗУПХХ/OCS-16900/listfile_partial_load_employee_structure.txt

env -u OFFICE_EKARASEV_PASSWORD -u CONNECTOR_HTTP_PASSWORD -u CONNECTOR_HTTP_USER \
  python3 ~/Documents/Cursor/v8_SelfStorage_Acc/scripts/connectorapi_1c.py \
  --profile hhhrm_vm code-file OCS-16900/connectorapi_employee_structure_selfcheck.bsl
```

---

## Чеклист разработчика

- [x] Запросы 1.7 + `|` в литералах
- [x] EXTCODE `{EXTCODE` / `}EXTCODE`, без `}` после email; FX — чистое добавление
- [x] Без формы / `ххФормы.*`
- [x] Без Params / Process_edp_outgoing
- [x] Selfcheck connectorapi после загрузки
