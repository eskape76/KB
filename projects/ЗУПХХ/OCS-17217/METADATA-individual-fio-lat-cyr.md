# OCS-17217: METADATA — individual ФИО `_lat` / кириллица

**Дата:** 15.12.2026 03:21 Europe/Moscow  
**ТЗ:** [TZ-individual-fio-lat-cyr.md](TZ-individual-fio-lat-cyr.md)  
**ADR:** [ADR-L4-E4-individual-suffix-models.md](ADR-L4-E4-individual-suffix-models.md)

## 1. Инвентарь (as-is)

| Объект | РФ uuid | УЗ uuid | Содержимое |
|--------|---------|---------|------------|
| `ххModel_edp_incoming_individual` | `f06cb6cf-1151-4f6b-8263-9e5ee778398c` | тот же | ФИО: `first_name`/`last_name`/`middle_name` → `Объект.Имя`/`Фамилия`/`Отчество`; `_lat` нет |
| `ххJSON_edp_incoming_individual` | `1868ccce-833d-4126-a213-cb7b4276a142` | тот же | те же три ключа; `_lat` нет |
| Суффиксы `*_individual_Россия` / `*_Узбекистан` | — | — | **отсутствуют** |
| `_ФамилияИзФИОРус` / `_ИмяИзФИОРус` / `_ОтчествоИзФИОРус` | в `ххИнтеграцияEDP` обеих конф | есть | симметрии ФИОЛат нет |
| `ИмяМоделиДанныхСУчетомЛокализации` | суффикс только `additional_info` | то же | individual не роутится |

База Model/JSON РФ↔УЗ уже паритетна (sha1 content совпадает; CRLF-norm совпадает).

## 2. Целевые метаданные

| Объект | Действие | Назначение | uuid |
|--------|----------|------------|------|
| `CommonTemplate.ххJSON_edp_incoming_individual` | изменить | ключи `_lat` в `body` | **сохранить** `1868ccce-…` |
| `CommonTemplate.ххModel_edp_incoming_individual` | изменить | строки `_lat`, РФ Expression/Params | **сохранить** `f06cb6cf-…` |
| `CommonTemplate.ххJSON_edp_incoming_individual_Россия` | создать | runtime JSON РФ | **новый**, одинаковый в РФ и УЗ |
| `CommonTemplate.ххJSON_edp_incoming_individual_Узбекистан` | создать | runtime JSON УЗ (= Россия) | **новый**, одинаковый в РФ и УЗ |
| `CommonTemplate.ххModel_edp_incoming_individual_Россия` | создать | runtime Model РФ (= база) | **новый**, одинаковый в РФ и УЗ |
| `CommonTemplate.ххModel_edp_incoming_individual_Узбекистан` | создать | runtime Model УЗ | **новый**, одинаковый в РФ и УЗ |
| `CommonModule.ххИнтеграцияEDP` | изменить | L4-E4 + хелперы ФИОЛат / `_ЗаменитьЧастьФИО` | uuid модуля не менять |
| `Configuration` | изменить | 4× `<CommonTemplate>` | — |
| `Subsystem.ххИнтеграцияEDP` | изменить | 4× `MDObjectRef` | uuid subsystem не менять |

**Запрещено менять uuid** базовых individual и любых не из таблицы. Новые uuid генерирует разработчик один раз; копирует метаданные xml байт-в-байт в обе выгрузки.

## 3. Матрица строк Model (корень body)

Вставлять **после** `middle_name`, **до** `birth_date`. Family-строки не трогать.

### 3.1. База и `_Россия`

| Entity | Expression (serialize) | Params (deserialize) |
|--------|------------------------|----------------------|
| `first_name` | `Объект.Имя` | `Объект.Имя, _setIfNotNull(ЗначениеОперанда, ЗначениеСвойства, ЗначениеСвойства)` |
| `last_name` | `Объект.Фамилия` | `Объект.Фамилия, _setIfNotNull(...)` |
| `middle_name` | `Объект.Отчество` | `Объект.Отчество, _setIfNotNull(...)` |
| `first_name_lat` | `_ИмяИзФИОЛат(Объект.ФИОЛат)` | `Объект.ФИОЛат, _setIfNotNull(ЗначениеОперанда, ЗначениеСвойства, _ЗаменитьЧастьФИО(ЗначениеОперанда, 1, ЗначениеСвойства))` |
| `last_name_lat` | `_ФамилияИзФИОЛат(Объект.ФИОЛат)` | `Объект.ФИОЛат, _setIfNotNull(..., _ЗаменитьЧастьФИО(ЗначениеОперанда, 0, ЗначениеСвойства))` |
| `middle_name_lat` | `_ОтчествоИзФИОЛат(Объект.ФИОЛат)` | `Объект.ФИОЛат, _setIfNotNull(..., _ЗаменитьЧастьФИО(ЗначениеОперанда, 2, ЗначениеСвойства))` |

Для без `_lat` допустимо оставить Params как сейчас (`Объект.Имя` без `_setIfNotNull`), если baseline так; для **новых** `*_lat` — обязательно `_setIfNotNull` (L4-E3).

### 3.2. `_Узбекистан`

| Entity | Expression | Params |
|--------|------------|--------|
| `first_name` | `_ИмяИзФИОРус(Объект.ФИОРус)` | `Объект.ФИОРус, _setIfNotNull(ЗначениеОперанда, ЗначениеСвойства, _ЗаменитьЧастьФИО(ЗначениеОперанда, 1, ЗначениеСвойства))` |
| `last_name` | `_ФамилияИзФИОРус(Объект.ФИОРус)` | `Объект.ФИОРус, _setIfNotNull(..., _ЗаменитьЧастьФИО(..., 0, ...))` |
| `middle_name` | `_ОтчествоИзФИОРус(Объект.ФИОРус)` | `Объект.ФИОРус, _setIfNotNull(..., _ЗаменитьЧастьФИО(..., 2, ...))` |
| `first_name_lat` | `Объект.Имя` | `Объект.Имя, _setIfNotNull(ЗначениеОперанда, ЗначениеСвойства, ЗначениеСвойства)` |
| `last_name_lat` | `Объект.Фамилия` | `Объект.Фамилия, _setIfNotNull(...)` |
| `middle_name_lat` | `Объект.Отчество` | `Объект.Отчество, _setIfNotNull(...)` |

## 4. JSON `body` (база и оба суффикса — идентичны)

После `"middle_name": "string",` добавить:

```json
    "first_name_lat": "string",
    "last_name_lat": "string",
    "middle_name_lat": "string",
```

Порядок ключей без `_lat` не менять. Блок `family` без `*_lat`.

## 5. Правка `ИмяМоделиДанныхСУчетомЛокализации`

```bsl
Если ИмяМодели = "edp_incoming_employee_additional_info"
	Или ИмяМодели = "edp_incoming_individual" Тогда
	Возврат ИмяМодели + Суффикс;
КонецЕсли;
```

EXTCODE с `было:` / `стало:` вокруг существующей ветки.

## 6. Listfile (partial load / lock) — обе ИБ

Файлы: `partial_load_listfile_individual_fio_lat_cyr.txt` и `lock_objects_individual_fio_lat_cyr.xml`.

```
CommonModule.ххИнтеграцияEDP
CommonTemplate.ххJSON_edp_incoming_individual
CommonTemplate.ххModel_edp_incoming_individual
CommonTemplate.ххJSON_edp_incoming_individual_Россия
CommonTemplate.ххJSON_edp_incoming_individual_Узбекистан
CommonTemplate.ххModel_edp_incoming_individual_Россия
CommonTemplate.ххModel_edp_incoming_individual_Узбекистан
Subsystem.ххИнтеграцияEDP
Configuration
```

ИБ: `hhhrm_31_karasev` и `hhrm_uz_ekarasev`. Стейдж не включать.

## 7. Вне scope

- Family `_lat`
- FX, шифрование
- UI / OCS-17263 (кроме чтения уже существующих реквизитов)
- Commit в хранилище
- Стейдж-ИБ / `*_stage/`
- Новые хуки в `ххИнтеграцияEDP_Россия` / `_Узбекистан` под ФИО (не требуются)
