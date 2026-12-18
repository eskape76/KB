# OCS-17075 — Backfill `RegLineNum` (отдельная SP)

Задача для соседнего чата: спроектировать и написать SP, которая **заполняет `RegLineNum`** в уже существующей витрине, не меняя зерно строк и не трогая checksum.

Jira: https://jira.hh.ru/browse/OCS-17075  
БД: `dwh_import`  
Источник регистра: linked server → `hhbuh_30.dbo._AccumRg12227` (менеджеры: `_Fld12228_RTRef = 84`)  
Запуск: только через **SQL Agent job** (как остальные пробы OCS-17075).

---

## Зачем

Боевой `ManagerSales_Bonus_2019_Sync` группирует регистр **без** `_LineNo` (`sum(_Fld12234)`). Несколько номеров строк на одну группу уже схлопнуты.

Нужно поле **`RegLineNum`** (номер строки регистра) для дальнейшей стыковки со счётом (этап 2), **не раздувая** число строк витрины.

Решение: в агрегате брать **`MAX(_LineNo)`** в `SELECT`, **не** добавлять `_LineNo` в `GROUP BY`.

Проба `ManagerSales_Bonus_2019_ProbeLineNoStats` (ключ RegRef + менеджер + договор): multi `_LineNo` ≈ **0.056%** троек — для checksum/сумм это уже учтено боем через `SUM`.

---

## Целевая SP

**Имя (рабочее):** `dbo.ManagerSales_Bonus_2019_BackfillRegLineNum`

**Параметры:**

| Параметр | Смысл |
|---|---|
| `@source_server` | linked server, напр. `N'[1c-prod-sql-01]'` (как в пробе: нормализовать к `[name]` без `.db`) |
| `@suffix` | суффикс таблиц: `N'_OCS-17075'` для песочницы; `N''` для боя |
| опционально `@force_period` / пакет дней | если нужен инкремент, иначе полный проход по витрине или по периодам checksum |

**Таблицы по суффиксу:**

- витрина: `ManagerSales_Bonus_2019` + `@suffix`  
  → песочница `ManagerSales_Bonus_2019_OCS-17075`, бой `ManagerSales_Bonus_2019`
- колонка уже есть после ALTER песочницы: `RegLineNum int NULL`  
  (для боя — убедиться, что колонка добавлена **до** продового прогона; отдельный шаг/согласование)

**Checksum / ChecksumCurrent не менять.** `RegLineNum` в checksum **не входит** (как Period+Recorder+Manager+Dogovor+Sum в бою).

---

## Логика заполнения

1. Считать с remote (OPENQUERY, стиль боевого Sync — короткий запрос без тяжёлых join на invoice) агрегат по **тому же зерну, что боевой getdata**:

   - `_Period`, FirstPay, IsRenewal, Barter, Category, NotCredited, PriorityRegion  
   - причина незачёта  
   - `_Fld12290RRef` (договор)  
   - ObjectType / RegRef / RegType / ObjectUID (менеджер)  
   - **`MAX(CAST(_LineNo AS int))` AS RegLineNum**  
   - (сумму можно не тащить, если UPDATE только по ключу; либо `SUM` для сверки)

2. Сопоставить строки агрегата со строками витрины `{suffix}` и сделать **`UPDATE … SET RegLineNum = …`**.

   Ключ сопоставления должен соответствовать боевому зерну (как минимум: `Period`, `RegRef`, `ObjectUID`, договор→`Bill` или `DogovorIDRRef` если есть, плюс измерения FirstPay/… при необходимости).  
   Не плодить INSERT новых строк. Не DELETE.

3. Идемпотентность: повторный запуск перезаписывает `RegLineNum` тем же `MAX`.

4. Лог через `xp_logevent` (как Sync/Probe): start / progress / updated rows / done; ошибки — в лог, не молчать.

---

## Порядок прогонов

1. **Песочница:** `@suffix = N'_OCS-17075'` — отладка и сверка.  
2. **Прод:** отдельный job / отдельный запуск с `@suffix = N''` — только после ок на песочнице и после ALTER боевой витрины (`RegLineNum`).

Один и тот же текст SP; суффикс только параметром (как обсуждали для цикла песочница → прод).

---

## Сверка после прогона (песочница)

- Доля `RegLineNum IS NULL` среди `ObjectType = 84` → ожидание ≈ 0 (или явный разбор остатка).  
- Число строк витрины **до = после** (зерно не менялось).  
- Checksum-таблицы `{suffix}` не изменились.  
- Выборочно: кейсы из пробы LMULTI (`ObjectCode = N'LMULTI'` в temp) — на витрине один `RegLineNum` = `MAX` по группе, сумма как в бою.

Пример кейсов RegRef из разбора:  
`0x93090050569ba81911eef5a398ccc63a`, `0x92e60050569ba81911eea5ae74e64a24`.

---

## Вне скоупа этой SP

- Перепись боевого `ManagerSales_Bonus_2019_Sync` (позже: в getdata тоже `MAX(_LineNo)` без GROUP BY по LineNo — чтобы новые дни сразу писали поле).  
- Этап 2: `invoice_number` / `invoice_desc` / currency.  
- Backfill через `GROUP BY _LineNo` (раздувает зерно) — **не делать**.

---

## Ориентиры в репозитории

- Боевая группировка: [ManagerSales_Bonus_2019_Sync.sql](file:///Users/eskape/Documents/Cursor/ЗУПХХ/OCS-17075/ManagerSales_Bonus_2019_Sync.sql) (второй `@remotequery_getdata`)  
- Песочный Sync (сейчас LineNo **в** GROUP BY — это этап 1 черновик, не образец backfill): [ManagerSales_Bonus_2019_Sync_OCS17075.sql](file:///Users/eskape/Documents/Cursor/ЗУПХХ/OCS-17075/ManagerSales_Bonus_2019_Sync_OCS17075.sql)  
- Проба multi LineNo + LMULTI/navlink: [ManagerSales_Bonus_2019_ProbeLineNoStats.sql](file:///Users/eskape/Documents/Cursor/ЗУПХХ/OCS-17075/ManagerSales_Bonus_2019_ProbeLineNoStats.sql)  
- Jobstep пробы: [sql_jobstep_probe_lineno_stats_OCS17075.sql](file:///Users/eskape/Documents/Cursor/ЗУПХХ/OCS-17075/sql_jobstep_probe_lineno_stats_OCS17075.sql)  
- ALTER песочницы (RegLineNum): [sql_sandbox_reset_copy_alter_OCS17075.sql](file:///Users/eskape/Documents/Cursor/ЗУПХХ/OCS-17075/sql_sandbox_reset_copy_alter_OCS17075.sql)  
- Navlink формат: [navlinks_two_regrefs.md](file:///Users/eskape/Documents/Cursor/ЗУПХХ/OCS-17075/navlinks_two_regrefs.md)

---

## Критерий готовности

- SP создаётся `CREATE OR ALTER`, принимает `@suffix`.  
- Jobstep-пример для песочницы и (закомментированный) для прода.  
- На `*_OCS-17075` после прогона: строки те же, `RegLineNum` заполнен через `MAX(_LineNo)`, checksum не тронут.
