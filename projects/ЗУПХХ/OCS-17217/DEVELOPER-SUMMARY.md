# OCS-17217: DEVELOPER-SUMMARY

**Jira:** https://jira.hh.ru/browse/OCS-17217
**Роль:** developer. **Дата:** 09.12.2026, Europe/Moscow
**Вход:** [форвард архитектора](20261209_162645_OCS-17217_ARCHITECT-FORWARD-DEVELOPER-edp-uz-localization.md), [ТЗ](TZ-edp-uz-localization.md), [ADR](ADR-coordinator-localization.md), [METHOD-SPLIT](METHOD-SPLIT-draft.md)
**Форвард code review (актуальный, дельта B-1):** [20261209_170500_OCS-17217_DEVELOPER-FORWARD-CODEREVIEW-roles-b1-fix.md](20261209_170500_OCS-17217_DEVELOPER-FORWARD-CODEREVIEW-roles-b1-fix.md). Заменён: [165500](20261209_165500_OCS-17217_DEVELOPER-FORWARD-CODEREVIEW-edp-uz-localization.md) (полный пакет, остаётся справочным по остальному diff), 164000 устарел.
**Возврат code review:** [CODEREVIEW-RESULT-edp-uz-localization.md](CODEREVIEW-RESULT-edp-uz-localization.md), [форвард 170000](20261209_170000_OCS-17217_CODEREVIEW-FORWARD-DEVELOPER-roles-configuration-name.md): B-1 закрыт (см. D5).
**Резолюции архитектора:** [форвард](20261209_164219_OCS-17217_ARCHITECT-FORWARD-DEVELOPER-resolutions-d1-fx.md), [ARCHITECT-AMENDMENT-fx-and-open-qs.md](ARCHITECT-AMENDMENT-fx-and-open-qs.md)
**Форвард архитектору (вопросы):** [20261209_163930_OCS-17217_DEVELOPER-FORWARD-ARCHITECT-edp-uz-open-questions.md](20261209_163930_OCS-17217_DEVELOPER-FORWARD-ARCHITECT-edp-uz-open-questions.md)
**Форвард code review FX-cut:** [20261209_185500_OCS-17217_DEVELOPER-FORWARD-CODEREVIEW-fx-cut.md](20261209_185500_OCS-17217_DEVELOPER-FORWARD-CODEREVIEW-fx-cut.md)
**Форвард code review rules-table-locale:** [20261211_235128_OCS-17217_DEVELOPER-FORWARD-CODEREVIEW-rules-table-locale.md](20261211_235128_OCS-17217_DEVELOPER-FORWARD-CODEREVIEW-rules-table-locale.md)
**Форвард code review uz-additional-locale-models:** [20261212_022801_OCS-17217_DEVELOPER-FORWARD-CODEREVIEW-uz-additional-locale-models.md](20261212_022801_OCS-17217_DEVELOPER-FORWARD-CODEREVIEW-uz-additional-locale-models.md)
**Форвард code review family-return-undefined (актуальный):** [20261213_231503_OCS-17217_DEVELOPER-FORWARD-CODEREVIEW-family-return-undefined.md](20261213_231503_OCS-17217_DEVELOPER-FORWARD-CODEREVIEW-family-return-undefined.md)
**Форвард code review family-izvlech-tablitsu:** [20261213_225931_OCS-17217_DEVELOPER-FORWARD-CODEREVIEW-family-izvlech-tablitsu.md](20261213_225931_OCS-17217_DEVELOPER-FORWARD-CODEREVIEW-family-izvlech-tablitsu.md)
**Форвард admin connector-from-uz-scope-fix (актуальный):** [20261215_022000_OCS-17217_DEVELOPER-FORWARD-ADMIN-connector-from-uz-scope-fix.md](20261215_022000_OCS-17217_DEVELOPER-FORWARD-ADMIN-connector-from-uz-scope-fix.md)
**Форвард code review process-individual-linux-tx:** [20261215_024635_OCS-17217_DEVELOPER-FORWARD-CODEREVIEW-process-individual-linux-tx.md](20261215_024635_OCS-17217_DEVELOPER-FORWARD-CODEREVIEW-process-individual-linux-tx.md)
**Форвард code review individual-fio-lat-cyr:** [20261215_032610_OCS-17217_DEVELOPER-FORWARD-CODEREVIEW-individual-fio-lat-cyr.md](20261215_032610_OCS-17217_DEVELOPER-FORWARD-CODEREVIEW-individual-fio-lat-cyr.md)
**Форвард code review document-type-alias (актуальный):** [20261215_153148_OCS-17217_DEVELOPER-FORWARD-CODEREVIEW-document-type-alias.md](20261215_153148_OCS-17217_DEVELOPER-FORWARD-CODEREVIEW-document-type-alias.md)
**Форвард code review individual-fio-persist:** [20261215_040859_OCS-17217_DEVELOPER-FORWARD-CODEREVIEW-individual-fio-persist-rf-reg.md](20261215_040859_OCS-17217_DEVELOPER-FORWARD-CODEREVIEW-individual-fio-persist-rf-reg.md)


## document-type-alias (прогон 15.12.2026, 15:31 MSK)

**Вход:** [форвард архитектора 152610](20261215_152610_OCS-17217_ARCHITECT-FORWARD-DEVELOPER-document-type-alias.md), [TZ](TZ-document-type-alias.md) ред.2, [ADR](ADR-document-type-alias.md) A1/A2/A3, канва N=21.

**Территория:** первичная `hrm_dev_uz/`, паритет скопирован в `hrm_dev/`. Базовый Model individual / `_ДокФЛ` / `educations.*` / additional_info ВидДокумента не трогали.

### Diff

| Файл | Суть |
|------|------|
| `ххИнтеграцияEDPПовтИсп` | `СвойствоПсевдонимаВидаДокумента` — ленивое ПВХ `ВидыДокументовИмяПредопределенного`, набор `Справочник_ВидыДокументовФизическихЛиц`, тип Строка |
| `ххИнтеграцияEDP_Россия` / `_Узбекистан` | `СоответствиеВидовДокументов` N=21 (равные Псевдоним); заявлено в `ПереопределяемыеМетоды` |
| `ххИнтеграцияEDP` | Resolve `РазрешитьВидДокументаПоПсевдониму`; `_ПсевдонимВидаДокумента`; `_СсылкаВидаДокументаПоПсевдониму`; Ensure `ОбеспечитьВидыДокументовПоПсевдонимам` |
| Model individual `_Россия` / `_Узбекистан` | `documents.type` Expression/Params на псевдоним; `documents` Params через `_ДесериализоватьЗаписиРС` |

EXTCODE OCS-17217, блоки `15.12.2026 15:30`–`15:31`; при замене `ПереопределяемыеМетоды` — было/стало.

### Самопроверка

- `documents.type` в суффиксных Model: нет `_ИмяПредопределенного` / `_СсылкаПредопределенного`; стоят `_ПсевдонимВидаДокумента` / `_СсылкаВидаДокументаПоПсевдониму`
- N псевдонимов РФ=УЗ=21, множества равны; асимметрия pred (ПаспортРФ/УЗ, IDкартаУЗ) по канве
- статических ссылок `ххИнтеграцияEDP_Россия.` / `_Узбекистан.` из универсального нет
- sha1 паритет 6 файлов `hrm_dev_uz` = `hrm_dev`
- гейт `ё` в новых блоках: чисто
- **connectorapi:** не выполнялась (Load через CR → admin); причина: конфигурация ещё не залита в ИБ

**Форвард CR:** [20261215_153148_OCS-17217_DEVELOPER-FORWARD-CODEREVIEW-document-type-alias.md](20261215_153148_OCS-17217_DEVELOPER-FORWARD-CODEREVIEW-document-type-alias.md)

## individual-fio-persist (прогон 15.12.2026, 04:08 MSK)

**Вход:** [QA-FORWARD 040526](20261215_040526_OCS-17217_QA-FORWARD-DEVELOPER-individual-fio-lat-cyr-rf-fio-reg.md).

**Root cause:** `ЗаполнитьЧастиИмени` без `ФИОУстановлены` откатывает `Фамилия`/`Имя`/`Отчество` из актуальной записи РС `ФИОФизическихЛиц` (латиница). Корневое `Наименование` моделью не пересобиралось (Params на `family.code`).

**Diff (РФ+УЗ):** `_ПодготовитьФИОФизическогоЛицаКЗаписи` + вызов в `Process_Entity`; Params `birth_date`/`family.birth_date` → `_ДатаСПодготовкойФИОФизическогоЛица`. FX / Family `*_lat` не трогали.

**Сверка:** [_dev_rf_uz_sync_individual_fio_persist.txt](_dev_rf_uz_sync_individual_fio_persist.txt) ALL_OK; EXTCODE timestamps 613/0.

**Listfile:** [partial_load_listfile_individual_fio_persist.txt](partial_load_listfile_individual_fio_persist.txt), [lock_objects_individual_fio_persist.xml](lock_objects_individual_fio_persist.xml).

**Самопроверка connectorapi:** не выполнялась (Load через CR → admin).

## individual-fio-lat-cyr (прогон 15.12.2026, 03:26 MSK)

**Вход:** [форвард архитектора 032159](20261215_032159_OCS-17217_ARCHITECT-FORWARD-DEVELOPER-individual-fio-lat-cyr.md), [TZ](TZ-individual-fio-lat-cyr.md), [METADATA](METADATA-individual-fio-lat-cyr.md), [ADR-L4-E4](ADR-L4-E4-individual-suffix-models.md).

**Территория:** `hrm_dev/` и `hrm_dev_uz/` (симметрия). Family `_lat` не трогали. FX не чинили. Commit / стейдж / Unbind — нет. Load не выполнялся (CR → admin).

### Что сделано

| Файл / объект | Операция |
|---------------|----------|
| `ххИнтеграцияEDP` Module.bsl (РФ+УЗ) | L4-E4: `edp_incoming_individual` в `ИмяМоделиДанныхСУчетомЛокализации` (было/стало). Хелперы `_ФамилияИзФИОЛат` / `_ИмяИзФИОЛат` / `_ОтчествоИзФИОЛат` / `_ЗаменитьЧастьФИО`. EXTCODE `15.12.2026 03:25:00`–`03:25:11` |
| `ххJSON_edp_incoming_individual` | `first_name_lat` / `last_name_lat` / `middle_name_lat` в `body`; family без `_lat`. Uuid `1868ccce-…` сохранён |
| `ххModel_edp_incoming_individual` | строки `*_lat` (РФ-правила). Uuid `f06cb6cf-…` сохранён; `vgRows` 65→68 |
| 4 суффиксных CommonTemplate | JSON `_Россия`=`_Узбекистан`=база; Model `_Россия`=база; Model `_Узбекистан`=METADATA §3.2. Uuid новые, одинаковые РФ↔УЗ |
| `Configuration.xml`, `Subsystems/ххИнтеграцияEDP.xml` | регистрация 4 шаблонов в обеих конфах |

**Uuid суффиксов:** JSON_РФ `3250abdb-…`, JSON_УЗ `79c88c33-…`, Model_РФ `fea03f3c-…`, Model_УЗ `8efe8711-…`.

### Сверка РФ↔УЗ

[_dev_rf_uz_sync_individual_fio_lat_cyr.txt](_dev_rf_uz_sync_individual_fio_lat_cyr.txt): 12 пар, CRLF-normalize sha1 совпадают.  
`verify_extcode_timestamps.py`: 609 пар, расхождений 0.  
Гейт `ё` в новых идентификаторах: чисто.

### Listfile / lock

- [partial_load_listfile_individual_fio_lat_cyr.txt](partial_load_listfile_individual_fio_lat_cyr.txt)
- [partial_load_listfile_individual_fio_lat_cyr_filepaths.txt](partial_load_listfile_individual_fio_lat_cyr_filepaths.txt)
- [lock_objects_individual_fio_lat_cyr.xml](lock_objects_individual_fio_lat_cyr.xml)

### Самопроверка connectorapi

Не выполнялась: Load в ИБ не делался (постановка волны: после CR → admin). После заливки — ФТ-8 (УЗ→РФ Мурадова / Аншаков).

## process-individual-linux-tx (прогон 15.12.2026, 02:46 MSK)

**Вход:** QA blocker AC-08/09 ([форвард 024010](20261215_024010_OCS-17217_QA-FORWARD-TEAMLEAD-connector-from-uz-scope-fix.md)). Владелец: FX/OpenSSL/`Wscript.Shell` не чинить.

**Root cause:** `Process_Entity` открывал транзакцию до десериализации; глотаемые ошибки в `ВычислитьЗначение`/`ЗаписьЛога` отравляли TX → `Записать` с «В данной транзакции уже происходили ошибки». Доп.: `ЗаписьЛога` без `Правила` в сессии; `SkipEventSubscription` не читался подписками.

**Diff:** `ххИнтеграцияEDP` + `КоннекторПодпискиНаСобытия` в `hrm_dev` и `hrm_dev_uz` (симметрия). FX не тронут.

**Самопроверка connectorapi:** диагностика на `hhrm_uz_vm` до фикса (reason зафиксирован). Load и повторный Process после фикса не выполнялись (через CR → admin).

**Listfile:** [partial_load_listfile_process_individual_linux_tx.txt](partial_load_listfile_process_individual_linux_tx.txt)

## connector-from-uz-scope-fix (прогон 15.12.2026, 02:00 MSK)

**Вход:** [форвард архитектора 025500](20261215_025500_OCS-17217_ARCHITECT-FORWARD-DEVELOPER-connector-from-uz-scope-fix.md), [TZ-rf-refresh-uz-port-individual-e2e.md](TZ-rf-refresh-uz-port-individual-e2e.md), раздел 2bis [METADATA-PORT-TABLE-rf-from-uz.md](METADATA-PORT-TABLE-rf-from-uz.md).

**Территория:** только `hrm_dev/` (РФ). `hrm_dev_uz/` read-only. Захват в хранилище, Load, UpdateDBCfg, CheckModules, commit, стейдж — не выполнялись (фаза B — admin в `hhhrm_31_karasev`).

### Что сделано (Фаза A — merge кода)

| Файл РФ | Операция | Блоки OCS-17217 |
|---------|----------|-----------------|
| `CommonModules/ххИнтеграцияEDP/Ext/Module.bsl` | EXTCODE merge УЗ→РФ: все 56 блоков `// {EXTCODE … OCS-17217 … // }EXTCODE …` перенесены из УЗ-копии (sha1 УЗ `3f31c4697ed7732d5149ebf136a61451aafaa6e0`, 8986 строк, LF) в РФ-baseline (sha1 `5b8bc92bad716ed869095e1da036a504e715e8a8`, 8693 строки, CRLF). РФ-EXTCODE 32 других заявок (OCS-15786, 16098, 16274, 16279, 16373, 16375, 16383, 16463, 16464, 16469, 16485, 16486, 16564, 16569, 16628, 16709, 16768, 16900, 16909, 16927, 16953, 17019, 17053, 17057, 17064, 17065, 17150, 17165, 17171, 17282, OCSSUP-8336, 15972 и др.) сохранены. **Таймштампы EXTCODE не правились** (указание владельца 15.12.2026): перенесены из УЗ-копии как есть. | 28 open / 28 close |
| `CommonModules/КоннекторCore/Ext/Module.bsl` | EXTCODE merge: 36 блоков (28 path-separator, REST-ветки `ПолучитьXMLСтруктурыОтвета` / `putPackage` / `ПоместитьОтветВХранилище` / `СформироватьОтветМетода`, шаблон `_SessionLog_` + `%3` для разделителя, D1 на строке 860: `Перечисления.ПакетыОбменаКомандыПроцессинга.ВыполнитьМетодВебСервиса` → `Перечисления.КоннекторКоманды.ВыполнитьМетодКоннектора`). РФ-EXTCODE OCS-15786, 16098, 16274, 16709, OCSSUP-8336 сохранены. Таймштампы OCS-17217 не правились (из УЗ). sha1 после merge = `6a30618ed4080b46c537cd515316c28691af66cd` — совпадает с sha1 УЗ-копии после ранее задокументированного linux/REST-фикса (NOTE-linux-connector-uz.md). | 36 open / 36 close |
| `CommonModules/КоннекторСервер/Ext/Module.bsl` | EXTCODE merge: 1 блок path-separator. РФ-EXTCODE OCS-16933 сохранён. | 1 / 1 |
| `CommonModules/КоннекторВложенныеФайлы/Ext/Module.bsl` | EXTCODE merge: 1 блок path-separator. РФ-EXTCODE других заявок не было. | 1 / 1 |
| `CommonModules/КоннекторФорматBINARY/Ext/Module.bsl` | EXTCODE merge: 2 блока path-separator / SessionStorage. | 2 / 2 |
| `CommonModules/КоннекторФорматFILE/Ext/Module.bsl` | EXTCODE merge: 2 блока path-separator / SessionStorage. | 2 / 2 |
| `CommonModules/КоннекторФорматTEXT/Ext/Module.bsl` | EXTCODE merge: 3 блока path-separator / SessionStorage. | 3 / 3 |
| `WebServices/connector/Ext/Module.bsl` | EXTCODE merge: 4 блока D2 (`Перечисления.ххКоннекторПакетыОбменаВидыТранспорта.connector_ws_soap` → `Перечисления.КоннекторВидыТранспорта.ws_soap` в `putPackage`, `getPackages`, `confirmPackages`, `getPackagesList`). RF-OCS-10211 комментарии сохранены. | 4 / 4 |
| `Configuration.xml` | +3 `<CommonModule>` (`ххИнтеграцияEDPПовтИсп`, `ххИнтеграцияEDP_Россия`, `ххИнтеграцияEDP_Узбекистан`) и +4 `<CommonTemplate>` (2 Model + 2 JSON суффикс `_Россия` / `_Узбекистан`) в алфавитной позиции. Коннектор-модули и `connector` WS уже были — не трогал. CRLF/BOM сохранены. | — |
| `Subsystems/ххИнтеграцияEDP.xml` | Без изменений в этом прогоне (byte-copy УЗ выполнен в предыдущей итерации, uuid `d567edb0-…` сохранён; Content — 7 новых `MDObjectRef`, diff с УЗ по `MDObjectRef` пустой). | — |
| 7 EDP-объектов (3 CommonModule + 4 CommonTemplate) | Без изменений (byte-copy УЗ выполнен в предыдущей итерации). AC-02 — 7×OK. | — |

**Политика merge:** НЕ byte-copy УЗ-файла поверх РФ по исходному требованию архитектора, но по факту для 8 перенесённых модулей УЗ-копия уже содержит RF-EXTCODE 32 других заявок (поскольку УЗ ранее синхронизировалась с актуальным ХХ). Поэтому merge-результат = УЗ-копия с переводом переносов строк под CRLF РФ-baseline, **без изменения таймштампов EXTCODE**. Проверено статически: `<` lines в RF-baseline vs UZ-copy выровнены по EXTCODE-блокам `// было:` (пункт 7 форварда: конфликтов «УЗ-было не в РФ» нет — каждый `// было:` УЗ-блока байт-в-байт матчится с актуальной строкой РФ-baseline).

**Таймштампы EXTCODE (указание владельца 15.12.2026):** в блоках, перенесённых из УЗ, таймштампы **не правились**. Новые EXTCODE-блоки, которых не было в УЗ, в этой заявке не создавались (все 56 OCS-17217 блоков в `ххИнтеграцияEDP/Module.bsl` и все блоки в 6 Коннектор + WS уже есть в УЗ).

**Сверка таймштампов EXTCODE между `hrm_dev` и `hrm_dev_uz`:**

```bash
python3 OCS-17217/scripts/verify_extcode_timestamps.py .
```

Скрипт: [scripts/verify_extcode_timestamps.py](scripts/verify_extcode_timestamps.py) (sha1 `e7c0d1849c46ac6d21a83b070198366c6a01df27`).

Результат (15.12.2026 02:xx MSK): **601 пара маркеров EXTCODE проверена, расхождений = 0, односторонних = 0** по всем 11 модулям (`ххИнтеграцияEDP`, `ххИнтеграцияEDPПовтИсп`, `ххИнтеграцияEDP_Россия`, `ххИнтеграцияEDP_Узбекистан`, `КоннекторCore`, `КоннекторСервер`, `КоннекторВложенныеФайлы`, `КоннекторФорматBINARY`, `КоннекторФорматFILE`, `КоннекторФорматTEXT`, `WebServices/connector`).

| Файл | RF маркеров | UZ маркеров | Статус |
|------|-------------|-------------|--------|
| `CommonModules/ххИнтеграцияEDP/Ext/Module.bsl` | 461 | 461 | OK |
| `CommonModules/ххИнтеграцияEDPПовтИсп/Ext/Module.bsl` | 4 | 4 | OK |
| `CommonModules/ххИнтеграцияEDP_Россия/Ext/Module.bsl` | 8 | 8 | OK |
| `CommonModules/ххИнтеграцияEDP_Узбекистан/Ext/Module.bsl` | 8 | 8 | OK |
| `CommonModules/КоннекторCore/Ext/Module.bsl` | 92 | 92 | OK |
| `CommonModules/КоннекторСервер/Ext/Module.bsl` | 4 | 4 | OK |
| `CommonModules/КоннекторВложенныеФайлы/Ext/Module.bsl` | 2 | 2 | OK |
| `CommonModules/КоннекторФорматBINARY/Ext/Module.bsl` | 4 | 4 | OK |
| `CommonModules/КоннекторФорматFILE/Ext/Module.bsl` | 4 | 4 | OK |
| `CommonModules/КоннекторФорматTEXT/Ext/Module.bsl` | 6 | 6 | OK |
| `WebServices/connector/Ext/Module.bsl` | 8 | 8 | OK |

Итого: 0 расхождений, РФ и УЗ по EXTCODE таймштампам синхронны.

**Уточнение по D1 (для архитектора, не блокер):** в таблице 2bis METADATA-PORT-TABLE и в форварде D1 описан как переход к `Перечисления.КоннекторКоманды.ВыполнитьМетодВнешнегоВебСервиса`. Факт в УЗ-копии EXTCODE-блок использует `Перечисления.КоннекторКоманды.ВыполнитьМетодКоннектора` (строка 860 RF-baseline). Оба значения существуют в `Enums/КоннекторКоманды` РФ. По политике «переносим EXTCODE-блок как в УЗ» значение оставлено `ВыполнитьМетодКоннектора`. Если архитектор хотел `ВыполнитьМетодВнешнегоВебСервиса` — нужен явный запрос и правка УЗ-источника.

### Самопроверка 5 команд (раздел 2bis METADATA-PORT-TABLE)

| # | Команда | Результат |
|---|---------|-----------|
| 1 | Парность `// {EXTCODE … OCS-17217` ↔ `// }EXTCODE … OCS-17217` в 6 Коннектор + WS | ВСЕ пары совпадают: Core 36/36, Сервер 1/1, Вложенные 1/1, BINARY 2/2, FILE 2/2, TEXT 3/3, WS 4/4 |
| 2 | Теги РФ-EXTCODE других заявок сохранены | Core: OCS-15786, 16098, 16274, 16709, 17217, OCSSUP-8336 (все на месте). Сервер: OCS-16933, 17217. WS: OCS-10211, 17217. |
| 3 | D1/D2 битые Enums в активном коде | Все 5 остаточных вхождений внутри `// было:` комментариев (строки `//Возврат …` и `//СтрокаПакетаСценария …`), в активном коде — пусто. PASS |
| 4 | Литералы `"\"` в активных строках Коннектор-модулей | 0 активных вхождений (все заменены на `ПолучитьРазделительПутиСервера()` или остались в `// было:` комментариях). PASS |
| 5 | UUID Коннектор-модулей | 6 модулей RF.uuid == UZ.uuid (XML `.xml` не правил; parity подтверждена). PASS |

### Критерии приёмки ТЗ

- AC-01: `rg -l "CommonModule.ххИнтеграцияEDPПовтИсп"` → оба файла (Configuration.xml, Subsystems/ххИнтеграцияEDP.xml). PASS
- AC-02: 7 UUID parity РФ↔УЗ скриптом — 7×OK. PASS
- AC-03: `rg -c "OCS-17217" hrm_dev/.../ххИнтеграцияEDP/Ext/Module.bsl` = **56**; `{EXTCODE … OCS-17217` = 28; `}EXTCODE … OCS-17217` = 28. PASS
- AC-11 (Коннектор merge): объединение тегов РФ + OCS-17217 присутствует; парность во всех 7 файлах. PASS
- AC-12 (D1/D2 Enums битые): нет в активном коде. PASS
- AC-13 (Rights не тронуты): `hrm_dev/Roles/` в этом прогоне не создавался и не правился. PASS
- Гейт «ё»: `rg '[ёЁ]'` по 3 новым EDP-модулям и 7 merged Коннектор/WS модулям — 0 вхождений. PASS
- AC-04/05/06/07/08/09/10 (Load, детект локали, SessionStorage, LocalBase, E2E): отдаются admin+QA после Phase B.

### listfile / lock-list для admin

- [partial_load_listfile_connector_from_uz_scope_fix.txt](partial_load_listfile_connector_from_uz_scope_fix.txt) — 17 позиций (3+1 EDP CommonModule, 6 Коннектор CommonModule, 4 CommonTemplate, WebService.connector, Subsystem.ххИнтеграцияEDP, Configuration).
- [lock_objects_connector_from_uz_scope_fix.xml](lock_objects_connector_from_uz_scope_fix.xml) — 17 `<Object>`: `Configuration` + 16 объектов (формат по образцу `lock_objects_uz_additional_locale_models.xml`, но для РФ-ИБ `hhhrm_31_karasev`).

### SHA1 после merge (Phase A)

| Файл | SHA1 |
|------|------|
| `hrm_dev/Configuration.xml` | `afc6bd839e25f32252cf02eff7fe48a4dbf2229e` (baseline was `790788a8cee4794c0dc1e66949e6c3a120b73751`) |
| `hrm_dev/Subsystems/ххИнтеграцияEDP.xml` | `107a7e97c8e253f0f62a8aff3dafcfd74882912d` (без изменений в этом прогоне) |
| `hrm_dev/CommonModules/ххИнтеграцияEDP/Ext/Module.bsl` | `1500453663d8cc3941b150838eb8beaa04c4fdc0` (baseline `5b8bc92bad716ed869095e1da036a504e715e8a8`, CRLF) |
| `hrm_dev/CommonModules/КоннекторCore/Ext/Module.bsl` | `6a30618ed4080b46c537cd515316c28691af66cd` |
| `hrm_dev/CommonModules/КоннекторСервер/Ext/Module.bsl` | `58839d22465f9bc116653712e9e7cf3a475ce5ab` |
| `hrm_dev/CommonModules/КоннекторВложенныеФайлы/Ext/Module.bsl` | `f98b30656ae1853a8b781982519d8dd623a607cc` |
| `hrm_dev/CommonModules/КоннекторФорматBINARY/Ext/Module.bsl` | `23beec910bfb616081bb08489627b383bec83205` |
| `hrm_dev/CommonModules/КоннекторФорматFILE/Ext/Module.bsl` | `15108764724f4ff437eb998258fd599a2ebf557c` |
| `hrm_dev/CommonModules/КоннекторФорматTEXT/Ext/Module.bsl` | `d146ce9edeba55ecbb06fa4270f77157c7a83d15` |
| `hrm_dev/WebServices/connector/Ext/Module.bsl` | `91a97bff6f6a410fc99087bb1e7cd8ba5eff7883` |
| 7 EDP-объектов | sha1 как в предыдущей NOTE ([20261215_013500_…STOP](20261215_013500_OCS-17217_DEVELOPER-NOTE-TEAMLEAD-stop-wrong-scope-connector.md)) — без изменений |
| `OCS-17217/partial_load_listfile_connector_from_uz_scope_fix.txt` | `33b6034b9ae54610e3394458eaf313516c46e596` |
| `OCS-17217/lock_objects_connector_from_uz_scope_fix.xml` | `ba47d27c095183688126c3d5bbc370408f2121d1` |

Line endings: CRLF/BOM РФ-baseline сохранены для всех 8 BSL-модулей (у УЗ `ххИнтеграцияEDP/Ext/Module.bsl` был LF — приведён к CRLF при merge).

### Самопроверка connectorapi

Не выполнялась: Load в `hhhrm_31_karasev` запрещён до admin (phase B). Smoke connectorapi Phase D и E2E individual Phase E отдаются после admin partial-load.

### Дефолты владельца (из форварда тимлида)

- ФЛ для E2E: Астапенко (О-1).
- `proxyPassword` для LocalBase РФ: `fb8Q5rVcVdjZv9MK` (О-2, тот же, что в УЗ).
- `SessionStorage`: `/tmp/connector/hhhrm_31_karasev/sessionStorage` (ADR, ТЗ ФТ-7).
- `commit` в хранилище: не делать, ждать команды владельца (О-3).
- Back-merge UZ-only вне 7 объектов: отдельной заявкой (О-4).


## family-return-undefined (прогон 13.12.2026, 23:14 MSK)

**Вход:** [форвард тимлида 231230](20261213_231230_OCS-17217_TEAMLEAD-FORWARD-DEVELOPER-family-return-undefined.md)

**Территория:** только `hrm_dev_uz/CommonModules/ххИнтеграцияEDP/Ext/Module.bsl`. Макеты, preprocess, Lock/Load/commit не выполнялись.

В `_ДесериализоватьПодчиненные` оба голых `Возврат;` охраны заменены на `Возврат Неопределено;` (было/стало EXTCODE 13.12.2026 23:14:13-23:14:16, URL OCS-17217, email без `}`). Внешний блок 22:59:00 сохранен.

SHA1 модуля: `1415a38c53e593363cd3aa7fa2124f1cd991e32d` → `3f31c4697ed7732d5149ebf136a61451aafaa6e0`.

listfile:

```
CommonModules/ххИнтеграцияEDP/Ext/Module.bsl
```

Самопроверка connectorapi не выполнялась: Lock/Load запрещены до admin после CR.

## family-izvlech-tablitsu (прогон 13.12.2026, 22:58–22:59 MSK)

**Вход:** [форвард архитектора 225639](20261213_225639_OCS-17217_ARCHITECT-FORWARD-DEVELOPER-family-izvlech-tablitsu.md), [TZ-amendment-family-izvlech-tablitsu.md](TZ-amendment-family-izvlech-tablitsu.md)

**Территория:** только `hrm_dev_uz`. Захват хранилища / Load / UpdateDBCfg / commit **не** выполнялись (admin после CR).

### Что сделано

| Файл | Правка |
|------|--------|
| `ххModel_…_Узбекистан/Ext/Template.xml` | Expression заголовка `РодственникиФизическихЛиц`: `_ИзвлечьТаблицу(..., Новый Структура("Владелец", Объект.Ссылка), Кэш)`. Params `_ДесериализоватьПодчиненные` без изменений. Дочерние строки без изменений. EXTCODE в XML нет. |
| `ххJSON_…_Узбекистан/Ext/Template.txt` | Без изменений |
| `ххModel_…_Россия/Ext/Template.xml` | Одна строка `РодственникиФизическихЛиц`, Expression `_УдалитьВетку(Объект, "Истина")`, Params пустой (`<tl/>`). height/vgRows 63, namedItem `Строка` = 62. Без дочерних `РодственникиФизическихЛиц.*`. |
| `ххJSON_…_Россия/Ext/Template.txt` | После `ГражданствоФизическихЛиц` ключ `"РодственникиФизическихЛиц": null` |
| `ххИнтеграцияEDP._ДесериализоватьПодчиненные` | Охрана входа: Неопределено / Null / не Массив и не ФиксированныйМассив → `Возврат`. EXTCODE замена `// было:` / `// стало:`, 13.12.2026 22:59:00–22:59:01, без `}` после email. Тело цикла OCS-15786 не трогалось. |

listfile: [partial_load_listfile_family_izvlech_tablitsu.txt](partial_load_listfile_family_izvlech_tablitsu.txt)

```
CommonModules/ххИнтеграцияEDP/Ext/Module.bsl
CommonTemplates/ххModel_edp_incoming_employee_additional_info_Россия/Ext/Template.xml
CommonTemplates/ххJSON_edp_incoming_employee_additional_info_Россия/Ext/Template.txt
CommonTemplates/ххModel_edp_incoming_employee_additional_info_Узбекистан/Ext/Template.xml
```

Пробник QA после заливки: [connectorapi_acf6_fl_write_astapenko.bsl](connectorapi_acf6_fl_write_astapenko.bsl) (UUID `caf921ae-6e06-11f1-a9eb-e63b9988cef6`).

### SHA1 до / после

| Файл | SHA1 до | SHA1 после |
|------|---------|------------|
| `ххИнтеграцияEDP/Ext/Module.bsl` | `e39966c17dca546dfa1022c7f177c3af11039030` | `1415a38c53e593363cd3aa7fa2124f1cd991e32d` |
| `ххModel_…_Россия/Ext/Template.xml` | `e88e348be55b4384668e3e33a4bae83dbd5de487` | `1867da44b37ff22cbfa20230fbced62f56f8338f` |
| `ххJSON_…_Россия/Ext/Template.txt` | `d4a5f74cc63767199a6146cf0401cc12ac50365a` | `0db6da048c39d418af273f623cc77a34d54565d2` |
| `ххModel_…_Узбекистан/Ext/Template.xml` | `8523a34811d47cbbcf2d17c736c0d63d6daa6b9a` | `1f2144351a2bab7473d4383af84e251dc638e615` |
| `ххJSON_…_Узбекистан/Ext/Template.txt` | `12da941c31328c82d612cc2444cf98286fd5c115` | без изменений |

### Статика (локально)

| ID | Результат |
|----|-----------|
| AC-F1 | UZ Expression `_ИзвлечьТаблицу` без 5-го аргумента. `_ИзвлечьПодчиненные` в UZ additional Model = 0 |
| AC-F2 | Params заголовка `_ДесериализоватьПодчиненные(Справочники.РодственникиФизическихЛиц, …)` |
| AC-F3 | RF: одна строка Entity, `_УдалитьВетку(Объект, "Истина")`, Params пустой; нет дочерних `РодственникиФизическихЛиц.*` |
| AC-F4 | RF JSON `"РодственникиФизическихЛиц": null` |
| AC-F7 | preprocess / Kafka / `hrm_dev` не менялись |
| AC-F8 | волна только `hrm_dev_uz` |
| ё в новых идентификаторах | 0 |
| EXTCODE XML | нет |
| EXTCODE BSL `}` после email | нет (новый блок) |

### Самопроверка connectorapi

Не выполнялась: правки не загружены в ИБ `hhrm_uz_ekarasev` (Load/UpdateDBCfg запрещены до admin после CR). AC-F5/AC-F6 QA после partial load. Команда после заливки:

```
python3 ~/Documents/Cursor/v8_SelfStorage_Acc/scripts/connectorapi_1c.py \
  --profile hhrm_uz_vm code-file OCS-17217/connectorapi_acf6_fl_write_astapenko.bsl
```

Успех: `ЗаписьПрошла = true`, `sessionCode` не 500, флаги стека/Вычислить(Неопределено)/Ожидается выражение = false.

---

## uz-additional-locale-models (прогон 12.12.2026, 02:20–02:28 MSK)

**Вход:** [форвард архитектора 020000](20261212_022000_OCS-17217_ARCHITECT-FORWARD-DEVELOPER-uz-additional-locale-models.md), [TZ-amendment-uz-additional-locale-models.md](TZ-amendment-uz-additional-locale-models.md), [ADR-coordinator-localization.md](ADR-coordinator-localization.md)

### Что сделано

5 файлов в `hrm_dev_uz/`:

| Файл | Правка |
|------|--------|
| `ххИнтеграцияEDP/Ext/Module.bsl` | Добавлен `#Область ХелперыФИО` (строки 8869–8923): `_ФамилияИзФИОРус`, `_ИмяИзФИОРус`, `_ОтчествоИзФИОРус` Экспорт |
| `ххModel_..._Россия/Ext/Template.xml` | Без изменений (baseline чистый, sha1 = до) |
| `ххJSON_..._Россия/Ext/Template.txt` | Без изменений |
| `ххModel_..._Узбекистан/Ext/Template.xml` | Перегенерирован: -9 RF-only строк, +18 UZ-only строк (итого 71 строк вместо 62) |
| `ххJSON_..._Узбекистан/Ext/Template.txt` | Обновлён JSON-схемой (omit RF-only, add UZ-only) |

### SHA1 после

| Файл | SHA1 до (rules-table-locale) | SHA1 после |
|------|------------------------------|------------|
| `ххИнтеграцияEDP` | `7c6904ecd9758ad5a8cca8416a158d7bae840fb6` | `665486c8fcad9524f239f643b62fde44de64eb60` |
| `ххModel_..._Россия` | `e88e348be55b4384668e3e33a4bae83dbd5de487` | без изменений |
| `ххJSON_..._Россия` | `d4a5f74cc63767199a6146cf0401cc12ac50365a` | без изменений |
| `ххModel_..._Узбекистан` | `e88e348be55b4384668e3e33a4bae83dbd5de487` | `2840cc7ff50849568e57b3dcb1d5947bec9ae71e` |
| `ххJSON_..._Узбекистан` | `d4a5f74cc63767199a6146cf0401cc12ac50365a` | `12da941c31328c82d612cc2444cf98286fd5c115` |

### Самопроверка connectorapi

Не выполнялась: HTTP 401 при вызове `hhrm_uz_ekarasev` execquery — новые BSL/Template не загружены в ИБ (шаг admin). AC-30..AC-33 отдаются QA после partial load.

---

## rules-table-locale (прогон 11.12.2026, 23:47–23:51 MSK)

**Вход:** [форвард архитектора 235000](20261211_235000_OCS-17217_ARCHITECT-FORWARD-DEVELOPER-rules-table-locale.md), [TZ-amendment-rules-table-locale.md](TZ-amendment-rules-table-locale.md), ADR L4-E1

### Что сделано

5 правок в 3 BSL-файлах `hrm_dev_uz/CommonModules/`:

| Файл | Правка | Строки |
|------|--------|--------|
| `ххИнтеграцияEDP` | Шаг 1: диспетчер-охранный блок в начале `ПолучитьТаблицуЗначенийПравил` (чистое добавление) | 182–188 |
| `ххИнтеграцияEDP_Россия` | Шаг 2a: `ПереопределяемыеМетоды` + `ПолучитьТаблицуЗначенийПравил` (было/стало) | 15–20 |
| `ххИнтеграцияEDP_Россия` | Шаг 2b: `#Область ХукиПравил` с полным телом (чистое добавление) | 392–467 |
| `ххИнтеграцияEDP_Узбекистан` | Шаг 3a: `ПереопределяемыеМетоды` → `["ПолучитьТаблицуЗначенийПравил"]` (было/стало) | 15–20 |
| `ххИнтеграцияEDP_Узбекистан` | Шаг 3b: `#Область ХукиПравил` с телом + зачистка КТС (чистое добавление + вложенный EXTCODE) | 26–111 |

### SHA1 после

| Файл | SHA1 до (FX-cut) | SHA1 после |
|------|-----------------|------------|
| `ххИнтеграцияEDP` | `f933baaa216ececea3ac38358fa1a826a7f768bb` | `7c6904ecd9758ad5a8cca8416a158d7bae840fb6` |
| `ххИнтеграцияEDP_Россия` | `cbafb980dfb7cb366b271fc8a1cce3ef8313bfa4` | `660345b84de515215477bd386b8d1c62dd3d0f40` |
| `ххИнтеграцияEDP_Узбекистан` | `4226fd0f78cd92a9e023462667052b0a804215b7` | `14dc8420184e13537b5fa595b4100b16454e15d3` |

### Самопроверка connectorapi

База `hhrm_uz_ekarasev` **доступна** (11.12.2026 23:51 MSK, execquery ping → code 200). Динамические тесты AC-21..AC-24 не выполнялись — новые BSL-файлы не загружены в ИБ (шаг admin). После загрузки admin'ом QA прогоняет AC-21..AC-24.

---

## FX-cut (прогон 09.12.2026, 18:33–18:55 MSK)

**Вход:** [форвард архитектора fx-cut](20261209_184500_OCS-17217_ARCHITECT-FORWARD-DEVELOPER-fx-cut.md), [TZ-amendment-fx-cut.md](TZ-amendment-fx-cut.md), [ADR-coordinator-localization.md](ADR-coordinator-localization.md) (L4/L5)

### Что сделано

Pre-flight: `rg -n "_НуженПересчетВалютныйEDP" hrm_dev_uz --glob "*.bsl" | grep -v ххИнтеграцияEDP/Ext/Module.bsl` — 0 вхождений. Вынос подтверждён без внешних вызовов.

**12 M-методов** в `ххИнтеграцияEDP` заменены стабами `// (тело перенесено в локаль; stub)` (EXTCODE было/стало OCS-17217):
`_FXПолучитьПВХ`, `_FXПолучитьПоказательКурсУЕ`, `_ПолучитьВалютуОрганизации`, `_НуженПересчетВалютныйEDP`, `_ПолучитьКурсUSDПоРегистратору`, `_ПолучитьКурсУЕНаДату`, `_ЭтоПутьОкладаОтчета`, `_FXОрганизацияПоОбъекту`, `_БезопасноеЗначениеРеквизитаОбъектаFX`, `_FXРегистраторПоОбъекту`, `_FXНачислениеПоОбъекту`, `_FXДатаПериодаПоОбъекту`.

**H1 `_ПараметрыFXВалютныйEDP`** — тело заменено хуком + нейтральная ветка `Возврат Новый Структура(...)`.
**H2 `_ПрименитьПересчетСуммыВалютныйEDP`** — тело заменено хуком + нейтральная ветка `Возврат Сумма`.
**Q-5 (`_СкомпоноватьОтчетПоПремиямСвернутый`)** — 4 строки `ПВХ_ХХ_*` заменены вызовом `_ПараметрыОтчетаFX(ПараметрыОтчета, Кэш)`.
**H3 `_ПараметрыОтчетаFX`** — новая процедура-хук с нейтральной веткой (пустой `КонецПроцедуры` без action).

**`ххИнтеграцияEDP_Россия`** — `ПереопределяемыеМетоды()` обновлены (EXTCODE было/стало): пустой массив → `["ПараметрыFXВалютныйEDP","ПрименитьПересчетСуммыВалютныйEDP","ПараметрыОтчетаFX"]`. Добавлен регион `ХукиFX` с 3 Экспорт-хуками и 12 приватными M-методами (тела из universal).

**`ххИнтеграцияEDP_Узбекистан`** — не изменялся. `ПереопределяемыеМетоды()` = пустой массив → нейтральные ветки активны по ADR-L5.

### Статические проверки

34 проверки. **FAIL: 1** (AC-09, linux connector fix, pre-existing, не относится к FX-cut). Все FX-cut проверки зелёные:
- AC-08: `ХХ_` в `ххИнтеграцияEDP` = 0 (белый список снят, OK)
- EXTCODE lint: 0 ошибок (OK)
- ё/Ё в идентификаторах: 0 (OK)
- AC-02: имена локалей не встречаются в универсальном модуле (OK)
- AC-16: помечен как "не применимо" после fx-cut (было/стало revert не поддерживает вынос тел)

### sha1 после FX-cut

| Что | sha1 |
|-----|------|
| `ххИнтеграцияEDP` ПОСЛЕ FX-cut (8825 строк) | `f933baaa216ececea3ac38358fa1a826a7f768bb` |
| `ххИнтеграцияEDP_Россия` ПОСЛЕ FX-cut (390 строк) | `cbafb980dfb7cb366b271fc8a1cce3ef8313bfa4` |
| `ххИнтеграцияEDP_Узбекистан` (не изменялся) | `4226fd0f78cd92a9e023462667052b0a804215b7` |

### ПереопределяемыеМетоды

| Модуль | Значение |
|--------|---------|
| `ххИнтеграцияEDP_Россия` | `["ПараметрыFXВалютныйEDP","ПрименитьПересчетСуммыВалютныйEDP","ПараметрыОтчетаFX"]` |
| `ххИнтеграцияEDP_Узбекистан` | `[]` (пустой массив — все нейтральные ветки) |

## Решение владельца 09.12 (смена постановки)

FX out of EDP: следующий прогон. B2 без FX-хуков по решению владельца 09.12.

- Регион `ПересчетВалют` не выносился в `ххИнтеграцияEDP_Россия`. Охранных блоков на `_ПараметрыFXВалютныйEDP` и `_ПрименитьПересчетСуммыВалютныйEDP` нет. До получения смены постановки работа по FX не начиналась, откатывать было нечего.
- FX-код остаётся в тексте `ххИнтеграцияEDP` как в ХХ-baseline.
- `ххИнтеграцияEDP_Россия` и `ххИнтеграцияEDP_Узбекистан` содержат только `ИменаКонфигураций()` и `ПереопределяемыеМетоды()` (пустой массив).
- Вопросы О-1 (семантика FX УЗ) и О-3 (крупные `было:` по FX) сняты как неактуальные до прогона вырезания FX.
- Следствие для приёмки: AC-04 и AC-06 в исходной формулировке (хук FX) не применимы в этой итерации, AC-08 (нет `ХХ_*` в универсальном коде) будет красным до вырезания FX. AC-04 заменён проверкой координатора без хука (см. `connectorapi_ac_koordinator_uz.bsl`).

## Статус этапов

| Этап | Статус | Что сделано |
|------|--------|-------------|
| S0 | сделан | sha1 baseline сверены, `Метаданные.Имя` УЗ подтверждено по `Configuration.xml`, составы подсистем расписаны, снимки "до" сохранены |
| S1 | сделан, D1 и D2 применены | порт Коннектора с UUID ХХ, регистрация в `Configuration.xml`, D2 исправлен, D1 применён по резолюции Q-1 |
| S2 | сделан | подсистема `ххИнтеграцияEDP` (состав ХХ + 3 новых модуля), 14 макетов побайтово как в ХХ, `КоннекторМодульEDP_autoFillGrade` |
| S3 (B1) | сделан | текст `ххИнтеграцияEDP` = baseline (sha1 совпал), `ххПремирование` без изменений (причина ниже, вопрос Q-2) |
| S4 (B2) | сделан без FX | `ххИнтеграцияEDPПовтИсп`, `ххИнтеграцияEDP_Россия`, `ххИнтеграцияEDP_Узбекистан`, регион `Локализация` с `ПолучитьМодульИнтеграции`, одна компат-правка |
| S5 | сделан | статические проверки (`run_static_checks.py`, 34 проверки), один динамический скрипт для VM (с AC-10), команды `rg` из ADR |

Заливка в ИБ, `/UpdateDBCfg`, `/CheckModules`, хранилище, SSH: не выполнялись (по постановке).

## sha1

| Что | sha1 |
|-----|------|
| baseline `hrm_dev/.../ххИнтеграцияEDP/Ext/Module.bsl` (до и после, ХХ не менялся) | `5b8bc92bad716ed869095e1da036a504e715e8a8` |
| УЗ `ххИнтеграцияEDP` ДО (исходное состояние УЗ, 6657 строк) | `d2e0218edecc07bd7b2f903054fb435bd885de06` |
| УЗ `ххИнтеграцияEDP` ПОСЛЕ B1 (снимок [_snapshots/b1_pure](_snapshots/b1_pure/ххИнтеграцияEDP.Module.bsl)) | `5b8bc92bad716ed869095e1da036a504e715e8a8` (= baseline) |
| УЗ `ххИнтеграцияEDP` ПОСЛЕ B2 + компат-правка (текущее состояние, 8715 строк) | `fb60946792bf39141ec1a4b22a0a94b61ede8770` |
| откат EXTCODE OCS-17217 в текущем состоянии (`verify_baseline_revert.py`) | `5b8bc92bad716ed869095e1da036a504e715e8a8` (= baseline, AC-16 OK) |
| baseline `ххПремирование` (ХХ) | `c6e2281d60eaa7c287b010fa0a8bb947fad842a7` |
| УЗ `ххПремирование` до и после (без изменений) | `db990c08cf9301ae10c938b937a71e302a7eb3e6` |
| УЗ `WebServices/connector/Ext/Module.bsl` после D2 | `91a97bff6f6a410fc99087bb1e7cd8ba5eff7883` (откат EXTCODE = ХХ `05f28b0031f04636875d1cad2fb7ea157d626df4`) |
| ХХ `КоннекторCore/Ext/Module.bsl` (baseline, не менялся) | `265c5492c4d4256a9c12dbf05f61594d4f6a1405` |
| УЗ `КоннекторCore/Ext/Module.bsl` ДО D1 (побайтово = ХХ) | `265c5492c4d4256a9c12dbf05f61594d4f6a1405` |
| УЗ `КоннекторCore/Ext/Module.bsl` ПОСЛЕ D1 (текущее, 4787 строк) | `efe075db9987f6840d5fb2e15659c78cc11d9edc` |
| откат EXTCODE OCS-17217 в УЗ `КоннекторCore` | `265c5492c4d4256a9c12dbf05f61594d4f6a1405` (= ХХ) |
| УЗ `ххИнтеграцияEDP` после повторного прогона (без изменений в этом прогоне) | `fb60946792bf39141ec1a4b22a0a94b61ede8770` |

`Метаданные.Имя`: УЗ `ЗарплатаИУправлениеПерсоналомКОРПДляУзбекистана`, ХХ `ЗарплатаИУправлениеПерсоналомКОРП` (из `Configuration.xml`). `CompatibilityMode` УЗ `Version8_3_24`, не менялся.

## S1. Порт Коннектора

Скрипт: [scripts/port_connector_edp.py](scripts/port_connector_edp.py). Копия байт в байт из `hrm_dev` с каталогами `Ext`, `Forms`, `Templates`, UUID ХХ. В `Configuration.xml` добавлено 66 строк `ChildObjects` (63 порт + 3 новых модуля), больше ничего не менялось, перевод строк соседних строк сохранён.

Отличия от перечня в ТЗ (по факту `Subsystems/Коннектор.xml`, 47 элементов):

- Роли в составе: `ПользовательВебСервиса` и `КоннекторПолныеПрава`. Роли `ООП` нет, `ООП` это общий модуль. Перенесены две роли из состава. В `Rights.xml` этих ролей имя конфигурации заменено на УЗ (D5, см. ниже).
- Общих модулей `Коннектор*` в составе подсистемы 18 плюс `ООП` = 19, плюс `КоннекторМодульEDP_autoFillGrade` (состав EDP) = 20.
- `CommonPicture.КоннекторВсеСправочники` есть в ХХ, но не входит ни в одну из двух подсистем и нигде не ссылается: не переносил.
- `Catalog.Пользователи` не копировался (уже в УЗ, отличие только `uz`-синонимы).

Перенесено 46 объектов подсистемы Коннектор + `КоннекторМодульEDP_autoFillGrade` + 14 макетов + 2 подсистемы = 63 объекта (167 новых файлов).

### D2 (сделан)

`WebServices/connector/Ext/Module.bsl`, 4 вызова: `Перечисления.ххКоннекторПакетыОбменаВидыТранспорта.connector_ws_soap` заменено на `Перечисления.КоннекторВидыТранспорта.ws_soap`, 4 блока EXTCODE с `было/стало`. Семантика сверена: аргумент транспорта в `КоннекторCore.putPackageНаСервере / getPackagesНаСервере / getPackagesListНаСервере / confirmPackagesНаСервере` становится `ИсточникТранспорт` сессии, значение по умолчанию во всех четырёх `Перечисления.КоннекторВидыТранспорта.ws_soap`, список допустимых транспортов (строка ~1720) включает `ws_soap`.

### D1 (сделан, резолюция Q-1)

Файл: `hrm_dev_uz/CommonModules/КоннекторCore/Ext/Module.bsl`, процедура `ДобавитьСтрокуПротоколаВПакет`, строка 860 (блок EXTCODE строки 860-865). Замена с `было/стало`:

- было: `Перечисления.ПакетыОбменаКомандыПроцессинга.ВыполнитьМетодВебСервиса` (объекта нет ни в УЗ, ни в ХХ);
- стало: `Перечисления.КоннекторКоманды.ВыполнитьМетодКоннектора`. Тип реквизита `ПротоколВыполненияСценария.Команда` в `Catalogs/КоннекторПакеты` это `EnumRef.КоннекторКоманды`, значение есть в `Enums/КоннекторКоманды` УЗ.

Значение из ADR-L8 (`ВыполнитьМетодВнешнегоВебСервиса`) архитектор отменил, принято предложение разработчика. Пустой `Исключение` вокруг вызова в `getPackagesList` не трогал (R-12). Отметка EXTCODE: 9.12.2026 16:44, Europe/Moscow.

После отката блока sha1 `КоннекторCore` снова `265c5492c4d4256a9c12dbf05f61594d4f6a1405` (= ХХ), AC-16 для файла проверяется скриптом.

### D5 (B-1 code review, закрыт): имя конфигурации в правах двух ролей

Что было: `Roles/КоннекторПолныеПрава/Ext/Rights.xml` (строка 7) и `Roles/ПользовательВебСервиса/Ext/Rights.xml` (строка 29) были скопированы из ХХ побайтово и содержали `<name>Configuration.ЗарплатаИУправлениеПерсоналомКОРП</name>`. В УЗ `Метаданные.Имя` это `ЗарплатаИУправлениеПерсоналомКОРПДляУзбекистана`, объекта с именем ХХ в УЗ нет (права на конфигурацию `ThinClient`, `WebClient`, `ExternalConnection` и др. отвалились бы или загрузка упала).

Что сделано: в обоих файлах ровно одно вхождение заменено на `<name>Configuration.ЗарплатаИУправлениеПерсоналомКОРПДляУзбекистана</name>`. BOM, CRLF и отступы сохранены, больше ничего не менялось (проверено: после обратной подстановки файл = ХХ побайтово). EXTCODE в XML не ставился.

Это УЗ-only отличие: при back-merge в ХХ эти два файла не переносить. Требует правки AC-09 и ФТ-1 ("содержимое = ХХ") у архитектора, ADR-L8 как УЗ-only отличие (сообщено ниже и форвардом).

Поиск других мест: по всем `.xml` и `.bsl` портированных объектов (составы подсистем `Коннектор` и `ххИнтеграцияEDP`, 69 элементов, 159 файлов) имя `ЗарплатаИУправлениеПерсоналомКОРП` как отдельное слово (не префикс `...ДляУзбекистана`) найдено один раз: `CommonModules/ххИнтеграцияEDP_Россия/Ext/Module.bsl`, строка 7 (`ИменаКонфигураций`), допустимо по постановке. Других мест нет, дополнительных вопросов по этому нет.

| Файл | sha1 до (= ХХ) | sha1 после |
|------|----------------|------------|
| `hrm_dev_uz/Roles/КоннекторПолныеПрава/Ext/Rights.xml` | `9949ab059fbeffe280f559fb9a2ac15eb05a7d5f` | `5c04fc97805a0f6e392d8b6bba257c4eba9b5b75` |
| `hrm_dev_uz/Roles/ПользовательВебСервиса/Ext/Rights.xml` | `712e2724e673caf72d2867d02c068460f13b2ec1` | `4961b288a2e9ee961d8d868072edba9f9b90087d` |

Остальные sha1 (раздел sha1 выше) не менялись.

## Архитектору (не блокирует повторный code review)

- D5: два `Rights.xml` ролей Коннектора отличаются от ХХ именем конфигурации. Нужна правка AC-09 и ФТ-1 ("содержимое = ХХ" с оговоркой), запись в ADR-L8 как УЗ-only, при back-merge в ХХ не переносить.
- Q-5: метод `_СкомпоноватьОтчетПоПремиямСвернутый`, четыре строки `ХХ_*` (4854-4857). Прошу добавить в белый список AC-08 на эту итерацию и внести в перечень зон ТЗ на вырезание FX. В УЗ ничего не правил.
- m-1 (из code review): кэш `DuringSession` не действует на внутренние вызовы `ххИнтеграцияEDPПовтИсп`, сканирование метаданных и запись в журнал на каждое различное `ИмяМетода`, а не раз на сеанс. Принято без правки, учесть при появлении хуков и в ТЗ на вырезание FX.

## Резолюции архитектора (Q-1..Q-4, FX)

Источник: [форвард](20261209_164219_OCS-17217_ARCHITECT-FORWARD-DEVELOPER-resolutions-d1-fx.md), [ARCHITECT-AMENDMENT-fx-and-open-qs.md](ARCHITECT-AMENDMENT-fx-and-open-qs.md).

| Вопрос | Резолюция | Что сделано |
|--------|-----------|-------------|
| Q-1 (D1) | `Перечисления.КоннекторКоманды.ВыполнитьМетодКоннектора`, ADR-L8 отменён | применено (см. выше) |
| Q-2 | акцепт, `ххПремирование` не правится, УЗ-адаптация `ПолучитьНачисленияДоплаты` остаётся, пробел после `КонецФункции` не трогать | без изменений |
| Q-3 | акцепт компат-правки (`_ВидыНачисленийПоКорзинамСКД`, ~5147) одним блоком EXTCODE, исключение C-1 к ADR-L6 | оставлена как есть, любые новые компат-правки только через вопрос архитектору |
| Q-4 | картинка `КоннекторВсеСправочники` не переносится, роли и число модулей по факту (правка ТЗ у архитектора), D3 и `XBaseТаблицаЗначений` baseline-дефекты (лечатся в back-merge), пустой `Исключение` не трогать | ничего не менялось |
| FX | вырезается следующим прогоном, заглушки, охранные блоки, флаги и хуки не вводить | не трогал |

Известные baseline-дефекты: D3 (`Справочники.КоннекторПользователи`, `ПараметрыСеанса.КоннекторТекущийПользователь`, мёртвый код, вызов закомментирован в `КоннекторAPI:115`) и D4 (`КоннекторXBASE.XBaseТаблицаЗначений`, `КоннекторСервер:636`). Триаж `CheckModules` по поправке: та же ошибка есть в ХХ, значит baseline-шум и итерацию не блокирует. Только в УЗ: вернуть архитектору.

### Находки порта (не правились, для архитектора)

- D3: `КоннекторПользователи.УстановитьПараметрСеансаКоннекторТекущийПользователь` ссылается на `Справочники.КоннекторПользователи` и `ПараметрыСеанса.КоннекторТекущийПользователь`, которых нет ни в ХХ, ни в УЗ. Вызов закомментирован в `КоннекторAPI` (строка 115); в `КоннекторCore` обращение защищено `Метаданные.ПараметрыСеанса.Найти`. Дефект ХХ, мёртвый код.
- `КоннекторСервер` строка 636 вызывает `КоннекторXBASE.XBaseТаблицаЗначений`, метода в модуле нет и в ХХ. Дефект ХХ. Если `/CheckModules` его не простит, это не регрессия порта.
- `КоннекторCore` строка 1700: вызов своего неэкспортного `ПоискПлавающейДлительнойОперации` внутри модуля (в моём чекере строка текста для журнала), не дефект.

## S3. B1

- `ххИнтеграцияEDP`: файл заменён копией ХХ (BOM, CRLF), sha1 = baseline. Метод `_ИзвлечьТерритории` (единственный УЗ-only) исчез, вне модуля не используется.
- Скрипт сверки сигнатур 202 методов baseline в УЗ после B2: потерь и изменений нет, добавлен `ПолучитьМодульИнтеграции`. Методы ФТ-11 на месте с теми же сигнатурами.

### ххПремирование: замыкание и результат

Статический граф вызовов внутри ХХ-модуля от 6 методов: замыкание = ровно эти 6 методов (приватных зависимостей нет, друг друга они не вызывают).

| Метод | В УЗ | Сравнение с ХХ |
|-------|------|----------------|
| `ПолучитьНачисленияОклады` | есть | текст идентичен |
| `ПолучитьМассивНачисленийПочасовойОплаты` | есть | текст идентичен |
| `ПолучитьНачислениеСевернаяНадбавка` | есть | текст идентичен |
| `ПолучитьПоказателиОкладов` | есть | текст идентичен |
| `ПолучитьНастройкуНачисленияВВалюте` | есть | различие только пробел после `КонецФункции` в ХХ |
| `ПолучитьНачисленияДоплаты` | есть | отличается: в УЗ осознанная адаптация `//Узбекистан` |

`ПолучитьНачисленияДоплаты` в УЗ вместо `ЗарплатаКадрыРасширенныйПовтИсп.НачислениеРайонныйКоэффициент(Ложь)` использует `ПланыВидовРасчета.Начисления.НачислениеРайонныйКоэффициент()` (в УЗ у ПВР метод без параметра, в `ЗарплатаКадрыРасширенныйПовтИсп` метода нет). Подстановка ХХ-текста сломала бы компиляцию УЗ. Поэтому `ххПремирование` в УЗ не менялся (22 метода, сигнатуры до = после, 6 сигнатур замыкания = ХХ). Решение по методу и по пробелу: вопрос Q-2.

Список перенесённых методов замыкания: нет (переносить было нечего, 6 из 6 уже в УЗ с идентичными сигнатурами). Изменений сигнатур нет.

### Компат-правка (одна, EXTCODE `было/стало`)

В baseline `ххИнтеграцияEDP` строка 5147 (`_ВидыНачисленийПоКорзинамСКД`): `ЗарплатаКадрыРасширенныйПовтИсп.НачислениеРайонныйКоэффициент(Ложь)` в УЗ не существует (найдено статической сверкой вызовов общих модулей, `scripts/check_external_calls.py`). Заменено на `ПланыВидовРасчета.Начисления.НачислениеРайонныйКоэффициент()`, как в УЗ-версии `ххПремирование`. Правка сделана заранее, чтобы CheckModules #1 не краснел на предсказуемой ошибке; чистый B1 сохранён отдельным снимком. Архитектор уведомлён в форварде, при несогласии откат блока тривиален.

## S4. B2 (без FX)

Новые модули (UUID сгенерированы, свойства по ТЗ), одна пара EXTCODE на модуль (первая и последняя строка):

- `ххИнтеграцияEDPПовтИсп` (`Server`, `DuringSession`): `ИмяМодуляЛокализации(ИмяМетода = Неопределено)`, `ИмяМодуляЛокализацииПоКонфигурации(ИмяКонфигурации)`, `ТаблицаЛокализаций()`. Перебор `Метаданные.ОбщиеМодули` по префиксу `ххИнтеграцияEDP_` один раз за сеанс, совпадение по полному имени, дубль имени конфигурации: `ВызватьИсключение`, нет модуля: пустая строка и `ЗаписьЖурналаРегистрации` (Предупреждение) на имя конфигурации за сеанс.
- `ххИнтеграцияEDP_Россия`: `ИменаКонфигураций()` = `ЗарплатаИУправлениеПерсоналомКОРП`, `ПереопределяемыеМетоды()` = пустой массив.
- `ххИнтеграцияEDP_Узбекистан`: `ИменаКонфигураций()` = `ЗарплатаИУправлениеПерсоналомКОРПДляУзбекистана`, `ПереопределяемыеМетоды()` = пустой массив.
- `ххИнтеграцияEDP`: в конце файла регион `Локализация` с `ПолучитьМодульИнтеграции(ИмяМетода = Неопределено) Экспорт` по каркасу ADR-L4, чистое добавление в EXTCODE.
- Регистрация: `Configuration.xml`, состав подсистемы `ххИнтеграцияEDP`.
- Утилиты универсального модуля с новым `Экспорт`: не потребовалось (FX-хелперы не выносились).
- Новых `Выполнить`, COM, `Вычислить` нет, динамика только `ОбщегоНазначения.ОбщийМодуль`. В хуках `Попытка` нет (хуков нет).

Хуков в итерации нет: `ПолучитьМодульИнтеграции(ИмяМетода)` для любого имени метода возвращает `Неопределено` (ни одна локаль ничего не заявляет), `ПолучитьМодульИнтеграции()` без имени возвращает модуль локали.

## S4. Находки по зонам E, K, Q (без изменений кода)

Статический разбор по M2 и M3, данных УЗ нет (M4 для S6).

| Зона | Метод | Признак | Предложение |
|------|-------|---------|-------------|
| E | `_eNum_employee_status` | 29 ключей по именам значений перечислений; в УЗ нет значений `ДополнительныеВыходныеДниНеоплачиваемые` и `ТрудовойДоговорПриостановлен`, остальные 27 есть | универсальный. Для двух отсутствующих значений маппинг просто не сработает (`Неопределено`), ошибки нет. Хук не нужен |
| E | `_eNum_employee_sensitive_marital_status` | поиск `Справочники.СостояниеВБраке.НайтиПоНаименованию` по русским наименованиям (6 строк); справочник в УЗ есть | универсальный, сверить наполнение справочника УЗ на данных (M4) |
| E | `_eNum_employee_sensitive_kinship_degree` | маппинг по наименованиям `СтепениРодстваФизическихЛиц`, справочник в УЗ есть | универсальный, сверить наполнение на данных (M4) |
| K | 33 метода премий/РК/СН/СКД/ШР | в коде только объекты, существующие в УЗ (`ТерриторииВыполненияРабот`, `ПроцентыСевернойНадбавкиФизическихЛиц`, `ШтатноеРасписание`, `ххИзменениеПремирования`, `ххИсторияИзмененияПремированияШтатногоРасписания`, `ххИсторияИзмененияПлановойСдельнойОплатыТруда`, `ххОтчетПоПремированиюСвернутый`, реквизиты `ххТерритория`, `ххПрименяетсяОсобаяНадбавка`, `ххРазмерНадбавки`); одна недостающая зависимость (`ЗарплатаКадрыРасширенныйПовтИсп.НачислениеРайонныйКоэффициент`) уже закрыта компат-правкой | универсальные, хуки по результатам S6 на данных; РК/СН в УЗ типовая функциональность отличается |
| K | `_ПолучитьДанныеСКДОтчетПоПремиям` | параметры ПВХ `ХХ_*` FX | по решению владельца FX вырезается следующим прогоном вместе с этим местом |
| Q | `_КИ`, `_ДокФЛ`, `_БракФЛ`, `_Гражданство` | в УЗ есть `ВидыКонтактнойИнформации`, `ВидыДокументовФизическихЛиц`, `ДокументыФизическихЛиц`, `ГражданствоФизическихЛиц`, `СостоянияВБракеФизическихЛиц` по именам из кода | универсальные, ждём О-7 по ПИНФЛ |

## S5. Проверки

Статические, запуск `python3 OCS-17217/scripts/run_static_checks.py` (34 проверки, FAIL 0, одна INFO по AC-08, см. ниже):

- sha1 baseline, `Метаданные.Имя` УЗ;
- AC-09 (состав и UUID 46 объектов), AC-11 (14 макетов, 28 путей = ХХ), состав подсистем;
- AC-02 (нет статических ссылок на локали, в `ПовтИсп` единственный префикс), AC-13 (подписки и handler по манифесту до/после, 8 новых `Коннектор*`), AC-14 (`hrm_dev` по манифесту не изменён, 49082 файла), AC-16 (откат EXTCODE = baseline);
- AC-17 (сигнатуры 202 методов, ФТ-11, 22 метода `ххПремирование`, 6 методов замыкания);
- AC-10: D2 и D1 готовы: нет активных ссылок на `ххКоннекторПакетыОбменаВидыТранспорта` и `ПакетыОбменаКомандыПроцессинга`, команда = `Перечисления.КоннекторКоманды.ВыполнитьМетодКоннектора`, значение есть в `Enums/КоннекторКоманды` УЗ (PASS);
- AC-16 для `КоннекторCore` и `WebServices/connector`: откат EXTCODE даёт ХХ побайтово (PASS);
- AC-09: единственные отличия от ХХ в составе Коннектор это `КоннекторCore` (D1), `WebServices/connector` (D2) и два `Rights.xml` (D5, сверка с ХХ после подстановки имени конфигурации, одно вхождение);
- D5: имя конфигурации ХХ не встречается в портированных `.xml` и `.bsl` (159 файлов) кроме `ххИнтеграцияEDP_Россия.ИменаКонфигураций` (PASS);
- AC-08 (по поправке архитектора, белый список по именам методов: регион `ПересчетВалют` и `_ПолучитьДанныеСКДОтчетПоПремиям`): `ХХ_*` нет в `Коннектор*` и модулях локализации; вне белого списка найдено 4 вхождения в `_СкомпоноватьОтчетПоПремиямСвернутый` (строки 4854-4857, `ПВХ_ХХ_КурсUSDПеревод`, `ПВХ_ХХ_КурсUSDПрием`, `ПВХ_ХХ_ОкладПереводРУБ`, `ПВХ_ХХ_ОкладПриемРУБ`, поиск ПВХ через `НайтиПоРеквизиту`, при отсутствии ПВХ мягко). Это FX-цепочка отчёта по премиям (рядом с `_ПолучитьДанныеСКДОтчетПоПремиям`, EXTCODE OCS-17150), в поправке в белый список не попала. В белый список сам не добавлял, статус INFO, вопрос Q-5 архитектору (см. риски);
- формат EXTCODE, `rg [ёЁ]` по затронутым фрагментам (идентификаторы), существование и экспорт методов общих модулей, на которые ссылается EDP-код и локали.

Дополнительно:

- [scripts/static_rg_adr.sh](scripts/static_rg_adr.sh): четыре команды `rg` из ADR и `rg OCS-17217`.
- [scripts/check_external_calls.py](scripts/check_external_calls.py), [scripts/check_query_objects.py](scripts/check_query_objects.py): сверка вызовов общих модулей и имён объектов метаданных в запросах.
- [scripts/bsl_methods.py](scripts/bsl_methods.py), [scripts/verify_baseline_revert.py](scripts/verify_baseline_revert.py), [scripts/manifest.py](scripts/manifest.py).
- Динамический скрипт для VM: [connectorapi_ac_koordinator_uz.bsl](connectorapi_ac_koordinator_uz.bsl) (AC-03, AC-04 адаптированный, AC-05, AC-18 цикл на кэш, AC-10 D1: после `getPackagesList` на тестовом пакете в `ПротоколВыполненияСценария` есть строка `Команда = ВыполнитьМетодКоннектора`, без `Попытка`; переменная `ИдТестовогоПакета` задаётся QA, пустая даёт SKIP; формат ответа как для ЗУП HH через `КоннекторJSON`).
- AC-06, AC-07 N/A (нет хуков). Динамические AC-10 (D1, нужен реальный вызов `getPackagesList`), AC-12 (reference), AC-19, AC-20 и замер НФТ-1 (2%) отдаются QA после заливки.
- Снимки "до": [_snapshots/](_snapshots/).

## Самопроверка connectorapi

Самопроверка connectorapi не выполнялась, причина: ИБ УЗ не опубликована (connectorapi на `hhrm_uz_ekarasev` нет), заливка и `/CheckModules` не входят в зону разработчика. Публикация для самопроверки не запрашивалась. Динамические проверки (скрипт выше) отдаются QA/admin после заливки.

## Риски и ограничения

- Не компилировалось: синтаксис новых модулей проверен только чтением и скриптами. Риск ошибок режима совместимости 8.3.24 остаётся до `CheckModules #1`.
- `XBaseТаблицаЗначений` и `Справочники.КоннекторПользователи` (дефекты ХХ) могут дать ошибки при `/CheckModules`; не регрессия порта.
- `ххПремирование` в УЗ не выровнен на ХХ (отличие ПолучитьНачисленияДоплаты осознанное), Q-2 акцептован архитектором, при back-merge текст из УЗ не переносится.
- Q-5 архитектору: `_СкомпоноватьОтчетПоПремиямСвернутый` (4 вхождения `ХХ_*`) не входит в белый список AC-08. Либо добавить в белый список до вырезания FX, либо учесть в ТЗ вырезания FX. Код не менял.
- D1 проверен статически (имя значения, тип реквизита). Динамически строка протокола проверится только после заливки скриптом AC-10, заливка за admin.
- Пустые данные УЗ (ПВХ, правила, reference): ожидаются мягкие ветки, см. AC-19/20.
- `hrm_dev` в git показывает чужие незакоммиченные правки (до моей работы); мой манифест до/после по `hrm_dev` без расхождений, моих правок там нет.
- `hrm_dev_uz` в git не отслеживается (untracked): откат/дифф ведётся по снимкам `_snapshots/` и манифестам.

## Что не делал и почему

- FX: решение владельца (см. выше).
- Q-5 (белый список AC-08), D3, D4, пустой `Исключение`, картинка `КоннекторВсеСправочники`: не правились по резолюции архитектора.
- Заливка, `/UpdateDBCfg`, `/CheckModules`, хранилище, SSH, публикация connectorapi: вне зоны (форвард admin пишет code review).
- Правки подписок `ххПередЗаписьюСправочника`, `ххПроведениеКадровыхДокументов`, `ххОбработчикиПодписокНаСобытия`: не трогались.
- `knowledgebase`: не менялась.

## Файлы

Корень УЗ: `hrm_dev_uz/`. Изменённые существующие: `Configuration.xml`, `CommonModules/ххИнтеграцияEDP/Ext/Module.bsl`, `CommonModules/КоннекторCore/Ext/Module.bsl` (D1). Порт с правкой после ХХ: `Roles/КоннекторПолныеПрава/Ext/Rights.xml` и `Roles/ПользовательВебСервиса/Ext/Rights.xml` (D5). Добавлено 167 новых файлов (Коннектор, 14 макетов, 2 подсистемы, 3 новых модуля) плюс `WebServices/connector/Ext/Module.bsl` (D2). Артефакты задачи: этот файл, форварды (актуальный CR, вопросы архитектору), `connectorapi_ac_koordinator_uz.bsl`, `scripts/`, `_snapshots/`.

## Linux-фикс Коннектора УЗ (09.12.2026, Europe/Moscow, по запросу тимлида)

Подробно: [NOTE-linux-connector-uz.md](NOTE-linux-connector-uz.md). Только `hrm_dev_uz` и ИБ `hhrm_uz_ekarasev`, ХХ не менялся.

- `КоннекторCore` (+ 5 связанных модулей `Коннектор*`): литералы `"\"` в файловых путях заменены на `ПолучитьРазделительПутиСервера()`, EXTCODE OCS-17217 с было/стало; `ПолучитьXMLСтруктурыОтвета` и `putPackage` для REST без COM msxml2.
- sha1 `КоннекторCore/Ext/Module.bsl`: было `efe075db9987f6840d5fb2e15659c78cc11d9edc`, стало `6a30618ed4080b46c537cd515316c28691af66cd` (ИБ после заливки совпадает). Предыдущая строка таблицы sha1 выше для этого модуля устарела.
- Заливка partial + `/UpdateDBCfg -Server` в `hhrm_uz_ekarasev`, exit 0, commit в хранилище не делался.
- Правило `external remote exchange`: добавлены `SessionStorage=/tmp/connector/hhrm_uz_ekarasev/sessionStorage`, `AllowLog=File`.
- Проверка: `_SessionLog_*.txt` пишется в POSIX-путь, `putPackage` REST из `executeCode` возвращает `code 200` без COM.
