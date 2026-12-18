# Data loss test individuals УЗ↔РФ — отчёт 2026-12-17

**Контуры:** `hhrm_uz_ekarasev` (УЗ) ↔ `hhhrm_31_karasev` (РФ)  
**Профили connectorapi:** `hhrm_uz_vm` / `hhhrm_vm`  
**Цель:** финальный mass-прогон контракта `edp_incoming_individual` / `edp_outgoing_individual` с предохранителем пустого `ФИОРус`.

---

## Вердикт

| Фаза | Результат |
|------|-----------|
| Prep ФИОРус + УЗ→РФ (все 47 ФЛ) | **PASS** |
| Маркер `_` на РФ (через РС ФИО) + produce | **PASS** (маркер держится) |
| РФ→УЗ через Kafka Consume | **FAIL** (пакеты в topic есть, УЗ Consume = 0) |
| РФ→УЗ bridge putPackage + manual Process | **PARTIAL** 11/47 updated, 36/47 error на записи РС ФИО |

Итог: контракт УЗ→РФ на полной выборке дев-УЗ (47) отрабатывает. Обратка РФ→УЗ массово через Kafka сейчас не доезжает до УЗ Consume; обход putPackage даёт приземление маркера только у части карточек из-за ошибки `ФИОФизическихЛиц.Записать` в `_ЗаписатьФИОФизическогоЛицаБезПодписки`.

---

## Инвентаризация УЗ (до теста)

| Метрика | Значение |
|---------|----------|
| Всего ФЛ | 47 |
| Пустой `ФИОРус` | 41 |
| Уже заполнен `ФИОРус` | 6 |
| Пустой ФИОРус и пустые Ф/И/О | 0 |

Артефакт: [dataloss_uz_inventory_fl_result.json](dataloss_uz_inventory_fl_result.json)

---

## Фаза 0 — предохранитель ФИОРус

**Скрипт:** [scripts/edp_setup/dataloss_uz_prep_write_produce.bsl](scripts/edp_setup/dataloss_uz_prep_write_produce.bsl)

- Выборка всех ФЛ.
- Если `ФИОРус` пуст: умная склейка `СтрСоединить([Ф,И,О], " ")` только из непустых частей.
- `ФизическоеЛицоОбъект.Записать()` **без** `skipEventSubscription` (честная подписка → пакет).
- Дополнительно: touch-write и для 6 с уже заполненным `ФИОРус` (полный экспорт, не только пустые).

| Метрика | Значение |
|---------|----------|
| Записано OK | 47 |
| Дозаполнено ФИОРус | 41 |
| Ошибки записи | 0 |
| Pending пакетов после записи | 47 |

---

## Фаза 1 — УЗ Produce → РФ Consume/Process

### Produce

Первый Initiative выгреб только **5** пакетов (batch≈5). Дожат drain:

**Скрипт:** [scripts/edp_setup/dataloss_uz_produce_drain.bsl](scripts/edp_setup/dataloss_uz_produce_drain.bsl)

| Итер | pending_before → after | Kafka offset |
|------|------------------------|--------------|
| 1..9 | 42→0 | 105…142 |

`pending_final = 0`. Все 47 ушли в Kafka (`edp.incoming_individual`).

### РФ Consume/Process

Первый прогон упал на маппинге (`Идентификатор` vs `ИдентификаторEDP`); Consume/Process к тому моменту уже отработали частично. После фикса + drain:

| Метрика | Значение |
|---------|----------|
| Новых outgoing на РФ (2-й заход) | 42 |
| Mapped по `ххИдентификаторыEDP` | 42/42 |
| Итого с 1-й пятёркой | **47** |
| Пустой `Фамилия` после process | 0 |

Артефакты: [dataloss_rf_consume_process_result.json](dataloss_rf_consume_process_result.json), [dataloss_rf_arrived_manifest.json](dataloss_rf_arrived_manifest.json)

Замечание по данным: у части ФЛ на РФ `ФИОЛат` с «дырой» (например `Астапенко  Витальевич` без имени) — отдельный data-loss сигнал по `*_lat` / сборке ФИОЛат, не блокер записи.

---

## Фаза 2 — маркер на РФ и обратка

### Попытка 1: только `Фамилия = "_" + Фамилия`

Манифест писал `last_after=_…`, но после `Записать()` маркер **сбрасывался** типовой синхронизацией с РС `ФИОФизическихЛиц`. В JSON пакетов `last_name` без `_`.

### Попытка 2: атрибут + `_ПодготовитьФИО…` + `_ЗаписатьФИО…БезПодписки`

**Скрипт:** [scripts/edp_setup/dataloss_rf_marker_fio_reg_write_produce.bsl](scripts/edp_setup/dataloss_rf_marker_fio_reg_write_produce.bsl)

| Метрика | Значение |
|---------|----------|
| Записано | 47 |
| Маркер держится (sample) | 8/8 |
| Produce drain | 10 итераций, offsets …236, pending 0 |

Экспорт тел с маркером: **47** файлов в [_dataloss_rf_marked_pkgs/](_dataloss_rf_marked_pkgs/).

### Kafka Consume на УЗ

Offsets: `edp.incoming_individual` / `edp.outgoing_individual` end=237 (зеркало живое).  
УЗ Initiative Consume стабильно: `NO match of criteria` / `new_outgoing_count=0`.

Вероятная причина: оба контура читают один `edp.outgoing_individual`; повторный RF Consume в диагностике мог забрать/сдвинуть группу, либо УЗ-consumer уже на конце. Живой УЗ←Kafka path в этом прогоне **не подтверждён**.

### Bridge: putPackage → manual `Process_edp_outgoing_individual`

**Скрипты:**  
[dataloss_uz_put_marked_and_process.bsl](scripts/edp_setup/dataloss_uz_put_marked_and_process.bsl) (put 47/47),  
[dataloss_uz_manual_process_marked.bsl](scripts/edp_setup/dataloss_uz_manual_process_marked.bsl)

| Метрика | Значение |
|---------|----------|
| putPackage OK | 47 |
| Initiative ProcessPackages | NO match (как раньше) |
| Manual Process code 200 + updated | **11** |
| Manual Process errors | **36** |
| УЗ ФЛ с `_` в `ФИОРус` после | **11** |

Успешные (маркер в `ФИОРус`, латиница в `Фамилия`): Мурадова, Сорокин, Аншаков, Olimova, RAXMON-ZODA и др. (см. result JSON).

Ошибки 36/47: при `Записать()` набора `ФИОФизическихЛиц` внутри `_ЗаписатьФИОФизическогоЛицаБезПодписки` (стр. 9666) — падает обработчик `ПриЗаписи` типового `ЗарплатаКадры`. Это уже продукт/persist-путь, не Kafka.

---

## Операционные находки (для следующих прогонов)

1. **Produce batch ≈ 5** — нужен drain-цикл до `pending=0`.
2. **Маркер в `Фамилия` без РС ФИО не живёт** — обязательны prepare + запись РС.
3. **Не вызывать RF Consume после RF Produce обратки** на общем outgoing topic, пока не разведены consumer groups / не проверен offset УЗ.
4. **Initiative ProcessPackages** часто `NO match` — для mass-verify надёжнее ручной `Process_edp_outgoing_individual` по файлам.
5. **Имя поля карты:** `ИдентификаторEDP`, не `Идентификатор`.
6. В executeCode нельзя имя переменной `Экспорт` (зарезервировано).

---

## Артефакты протокола

| Файл | Содержание |
|------|------------|
| [dataloss_uz_inventory_fl_result.json](dataloss_uz_inventory_fl_result.json) | Срез ФЛ / пустой ФИОРус |
| [dataloss_uz_prep_write_produce_result.json](dataloss_uz_prep_write_produce_result.json) | Prep + первый produce |
| [dataloss_uz_sent_manifest.json](dataloss_uz_sent_manifest.json) | Манифест ушедших с УЗ |
| [dataloss_uz_produce_drain_result.json](dataloss_uz_produce_drain_result.json) | Drain produce |
| [dataloss_rf_consume_process_result.json](dataloss_rf_consume_process_result.json) | РФ consume/process |
| [dataloss_rf_arrived_manifest.json](dataloss_rf_arrived_manifest.json) | Прибывшие на РФ |
| [dataloss_rf_marker_fio_reg_write_produce_result.json](dataloss_rf_marker_fio_reg_write_produce_result.json) | Маркер+РС+produce |
| [dataloss_rf_export_marked_pkgs_result.json](dataloss_rf_export_marked_pkgs_result.json) | Экспорт 47 marked JSON |
| [dataloss_uz_manual_process_marked_result.json](dataloss_uz_manual_process_marked_result.json) | Обратка manual process |
| [_dataloss_rf_marked_pkgs/](_dataloss_rf_marked_pkgs/) | Тела пакетов с `_` в last_name |

---

## Рекомендации до «зелёного» полного round-trip

1. Разобрать 36 ошибок `ФИОФизическихЛиц.ПриЗаписи` на УЗ при возврате с маркером (или сменить маркер на поле без участия РС ФИО, если цель только force-update).
2. Развести consumer groups / topics симулятора для РФ и УЗ, либо запретить RF Consume на общем outgoing после RF Produce.
3. Повторить обратку только после (1)+(2); сверка data-loss по чеклисту полей (корень + AI + documents + family).
