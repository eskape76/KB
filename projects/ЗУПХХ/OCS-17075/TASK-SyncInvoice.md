# OCS-17075 — этап 2: Sync счетов (`invoice_*`) по дням checksum

Задача для соседнего чата: SP (или пара SP+jobstep), которая **заполняет `invoice_number` / `invoice_desc`** в витрине бонусов, выбирая дни через **те же таблицы контрольных сумм и temp**, что боевой / песочный Sync.

Jira: https://jira.hh.ru/browse/OCS-17075  
БД: `dwh_import`  
1С-источник: linked server → `hhbuh_30`  
Запуск: только **SQL Agent job**.

---

## Контекст (уже сделано)

| Этап | Что |
|---|---|
| Песочница | таблицы `*_OCS-17075`, колонки `RegLineNum`, `invoice_*`, `currency_*` |
| Проба LineNo | multi ≈ 0.056% при ключе Reg+Mgr+Dogovor |
| Backfill RegLineNum | `MAX(_LineNo)` без смены зерна; SP с `@suffix` — [ManagerSales_Bonus_2019_BackfillRegLineNum.sql](file:///Users/eskape/Documents/Cursor/ЗУПХХ/OCS-17075/ManagerSales_Bonus_2019_BackfillRegLineNum.sql) |
| Этап 1 Sync | лёгкий getdata регистра; **invoice в getdata не тащить** (OPENQUERY+VT убивает время) |

Этап 2 — **отдельный проход по дням**, не раздувать remote getdata регистра join’ами на ТЧ документов.

---

## Цель

Для строк витрины с регистраторами **184** (ПоступлениеНаРасчетныйСчет) и **211** (СписаниеСРасчетногоСчета):

1. Из **расшифровок платежа / ххРасчеты** документа взять ссылки на **СчетНаОплатуПокупателю**.
2. На документ взять **`MAX` непустой** ссылки на счёт (как во вью ЦОЗ / infra S5).
3. Из шапки `_Document215` заполнить:
   - `invoice_number` ← `RTRIM(_Number)`
   - `invoice_desc` ← `Счет покупателю {Number} от {Date}` (маска как во вью)
4. Зерно витрины **не менять** (только UPDATE полей). Число строк до = после.
5. Цикл дней — **как в Sync**: сверка `Checksum` / `ChecksumCurrent`, temp, пакет `@maxcountconditions`, опционально `@force_period`.

**`invoice_*` в binary checksum витрины не входят** (checksum по-прежнему Period+Recorder+Manager+Dogovor+Sum с регистра). Таблицы checksum используются как **механизм выбора дней** и, при необходимости, тот же refresh checksum с регистра (не «checksum по счетам»).

---

## Канон источников счёта (покупателю)

| RegType | Документ | ТЧ (SQL) | Поле счёта | Примечание |
|---|---|---|---|---|
| 184 | `_Document184` | `_Document184_VT4465` (РасшифровкаПлатежа) | `_Fld4482RRef` | основной |
| 211 | `_Document211` | `_Document211_VT11897` (ххРасчетыСКонтрагентами) | `_Fld11899RRef` | покупателю |
| — | шапка счёта | `_Document215` | `_Number`, `_Date_Time` | для number/desc |

Пустой RRef: `0x00000000000000000000000000000000` — отфильтровать до `MAX`.

Списание / РасшифровкаПлатежа (`_Document211_VT5518`, счёт **поставщика**) — **не** источник `invoice_*` покупателю (см. diag).

Подробности storage: [storage_pp_spisanie_raschifrovka.md](file:///Users/eskape/Documents/Cursor/ЗУПХХ/OCS-17075/storage_pp_spisanie_raschifrovka.md)  
Эталон SELECT: [view_coz_ocs17075_select.sql](file:///Users/eskape/Documents/Cursor/ЗУПХХ/OCS-17075/view_coz_ocs17075_select.sql) (CTE `InvoiceByRecorder`)  
Проба производительности (TOP N регистраторов дня): [sql_jobstep_probe_linked_infra_OCS17075.sql](file:///Users/eskape/Documents/Cursor/ЗУПХХ/OCS-17075/sql_jobstep_probe_linked_infra_OCS17075.sql) стадия S5  
Multi-счёт в одном доке: [diag_multi_schet_v_odnom_dokumente.md](file:///Users/eskape/Documents/Cursor/ЗУПХХ/OCS-17075/diag_multi_schet_v_odnom_dokumente.md)

`MAX(InvoiceRRef)` — осознанный представитель при нескольких счетах в одном документе (редко); не раздувать витрину.

---

## Целевая SP

**Имя (рабочее):** `dbo.ManagerSales_Bonus_2019_SyncInvoice`  
(или `…_BackfillInvoice` — если только UPDATE без пересборки строк дня; предпочтительно имя Sync*, т.к. цикл checksum как у Sync)

**Параметры:**

| Параметр | Смысл |
|---|---|
| `@source_server` | напр. `N'[1c-prod-sql-01]'` (нормализация имени LS как в Probe/Backfill) |
| `@source_database` | напр. `N'hhbuh_30'` (для four-part, если понадобится) |
| `@suffix` | `N'_OCS-17075'` песочница; `N''` бой — **отдельные запуски** |
| `@maxcountconditions` | лимит дней за прогон (как Sync, default 50) |
| `@force_period` | опционально один календарный день |

**Таблицы по `@suffix`:**

- `ManagerSales_Bonus_2019{suffix}` — витрина (UPDATE `invoice_*`)
- `ManagerSales_Bonus_2019_temp{suffix}` — temp цикла (как Sync)
- `Manager_SalesBonus_2019_Checksum{suffix}`
- `Manager_SalesBonus_2019_ChecksumCurrent{suffix}`

Песочница уже с колонками `invoice_number` / `invoice_desc`. Бой — ALTER до продового прогона (отдельное согласование).

---

## Алгоритм (обязательные свойства)

1. **Выбор дней** — скопировать паттерн из [ManagerSales_Bonus_2019_Sync.sql](file:///Users/eskape/Documents/Cursor/ЗУПХХ/OCS-17075/ManagerSales_Bonus_2019_Sync.sql) / [ManagerSales_Bonus_2019_Sync_OCS17075.sql](file:///Users/eskape/Documents/Cursor/ЗУПХХ/OCS-17075/ManagerSales_Bonus_2019_Sync_OCS17075.sql):
   - remote checksum по дням с регистра (лёгкий, **без** invoice);
   - сравнение Current vs Checksum;
   - курсор/пакет дней → temp.

2. **На каждый день (или пачку):**
   - взять множество регистраторов витрины/`_AccumRg12227` за день (`ObjectType`/`RTRef` = 84, RegType in 184/211);
   - для этих RegRef посчитать `MAX` счёта из VT (semi-join / four-part как S5 — **не** полный скан всех VT без фильтра по дню/регистраторам);
   - join `_Document215` → number/desc;
   - **UPDATE** витрины `{suffix}`: `SET invoice_number, invoice_desc` по `RegRef` (+ `RegType` при необходимости) для строк этого дня.

3. Не удалять и не вставлять строки витрины ради invoice.  
   Строки с RegType не 184/211 — `invoice_*` оставить NULL (или не трогать).

4. После обработки дня — как в Sync: зафиксировать checksum дня (перенос Current→Checksum для обработанных period), чтобы цикл сходился.  
   **Состав checksum с регистра не расширять полями invoice.**

5. Лог `xp_logevent`: start / day / updated / done; FAIL с текстом.

6. Идемпотентность: повторный прогон перезаписывает те же `MAX`-счета.

---

## Производительность (стоп-условия из опыта)

- Не делать один OPENQUERY «регистр ⨝ все VT184 ⨝ все VT211 ⨝ 215» на длинный интервал — так этап 1 уже упирался в таймауты/OLEDB.
- Предпочтительно: **день → список RegRef → MAX по VT только для них** (four-part или узкий OPENQUERY).
- Linked server: имя без `.database` внутри OPENQUERY; four-part: `[ls].hhbuh_30.dbo.…`.

---

## Порядок прогонов

1. Создать SP + jobstep песочницы (`@suffix = N'_OCS-17075'`).  
2. Прогон на песочнице, сверка.  
3. Прод: `@suffix = N''` отдельным job — после ALTER боевой витрины.

Currency (`currency_number` / `currency_code`) — **вне скоупа** этой задачи (этап 2b / отдельный TASK).

---

## Сверка на песочнице

- `COUNT(*)` витрины до/после одинаков.  
- Checksum-таблицы: логика дней как у Sync; значения checksum по-прежнему от регистра.  
- Доля заполненных `invoice_number` среди RegType 184/211 (ориентир — вью ЦОЗ / точечные RegRef).  
- Кейсы multi-счёт: в витрине один представитель = `MAX(RRef)` (см. diag).  
- Регрессия: `RegLineNum` и суммы не затираются.

Пример проверки:

```sql
SELECT RegType
	, COUNT_BIG(*) AS cnt
	, SUM(CASE WHEN invoice_number IS NULL THEN 1 ELSE 0 END) AS no_inv
	, SUM(CASE WHEN invoice_number IS NOT NULL THEN 1 ELSE 0 END) AS has_inv
FROM dbo.[ManagerSales_Bonus_2019_OCS-17075] WITH (NOLOCK)
WHERE ObjectType = 84
GROUP BY RegType
ORDER BY RegType;
```

---

## Артефакты на выходе чата

1. `ManagerSales_Bonus_2019_SyncInvoice.sql` — `CREATE OR ALTER PROCEDURE` с `@suffix`.  
2. `sql_jobstep_sync_invoice_OCS17075.sql` — EXEC песочницы + закомментированный прод.  
3. Кратко в шапке SP: источники VT, правило `MAX`, что checksum не включает invoice.

---

## Ориентиры

- Паттерн цикла Sync: [ManagerSales_Bonus_2019_Sync_OCS17075.sql](file:///Users/eskape/Documents/Cursor/ЗУПХХ/OCS-17075/ManagerSales_Bonus_2019_Sync_OCS17075.sql)  
- Backfill с `@suffix` (стиль параметров/лога): [ManagerSales_Bonus_2019_BackfillRegLineNum.sql](file:///Users/eskape/Documents/Cursor/ЗУПХХ/OCS-17075/ManagerSales_Bonus_2019_BackfillRegLineNum.sql)  
- ТЗ этапа 1 backfill: [TASK-BackfillRegLineNum.md](file:///Users/eskape/Documents/Cursor/ЗУПХХ/OCS-17075/TASK-BackfillRegLineNum.md)  
- Не путать: `Bill` витрины = договор `_Fld9430` (ххИД), это **не** замена `invoice_*` из `_Document215`.

---

## Критерий готовности

- SP принимает `@suffix`, гоняет дни через Checksum*/temp как Sync.  
- На `*_OCS-17075` заполнены `invoice_*` через `MAX` счёта из расшифровок 184/211 → 215.  
- Зерно и checksum-формула регистра сохранены; job только Agent.
