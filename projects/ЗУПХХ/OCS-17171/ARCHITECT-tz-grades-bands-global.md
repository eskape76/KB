# OCS-17171 — ТЗ и архитектура: grade / band global + Params Model + data-align

**Jira:** https://jira.hh.ru/browse/OCS-17171  
**Вход:** [ANALYST-data-grades-bands-global.md](./ANALYST-data-grades-bands-global.md), форвард [20261105_010240_OCS-17171_TEAMLEAD-FORWARD-ARCHITECT-grades-bands-global.md](./20261105_010240_OCS-17171_TEAMLEAD-FORWARD-ARCHITECT-grades-bands-global.md)  
**Паспорт стиля:** `knowledgebase/team/experiences/connector/STYLE-PASSPORT.md`  
**Эталон:** `positions` / `functional_area` (OCS-16900); ТЗ [OCS-16900/ARCHITECT-tz-reference-global.md](../OCS-16900/ARCHITECT-tz-reference-global.md)  
**Дата:** 05.11.2026 (Europe/Moscow)

**ADR:** короткий блок ниже (ADR-001).  
**Addendum (круг bypass grade, 05.11.2026):** [ARCHITECT-tz-addendum-grade-bypass-obmen-zagruzka.md](./ARCHITECT-tz-addendum-grade-bypass-obmen-zagruzka.md) — **ADR-002**, ФТ-B*, критерии обхода `ОбменДанными.Загрузка` на не-рабочих ИБ. ADR-001 не пересматривается.

---

# ТЗ — grade / band global

## Назначение

Включить сквозной приём справочников `grade` (`ххГрейды`) и `band` (`ххБэнды`) на периферии как global (мастер 1С, как FA/positions), дозаполнить Params Model для записи полей при deserialize, и выровнять `edp_id` ХХ→Дубай расширением существующего пайплайна `zaprosnik_reference_edp_id_*`. Контракт Kafka / wiki / `ххJSON` / тип РС не расширять.

## Термины

| Термин | Определение |
|--------|-------------|
| `edp_incoming_reference` | ЗУП→EDP (для EDP — incoming). Serialize + макеты JSON/Model. |
| `edp_outgoing_reference` | EDP→ЗУП. Deserialize: `Process_edp_outgoing_reference`. |
| Expression | Сериализация ЗУП→JSON (колонка Model). |
| Params | Запись JSON→ЗУП при deserialize (колонка Model). |
| Global | `ОбрабатыватьТолькоЛокальныеОбъекты = Ложь` для сущности. |
| Local | Только объекты с известным локальным `id_1c`; внешние IGNORED as External. |
| Data-align | Выравнивание `ххИдентификаторыEDP` на периферии по эталону ХХ (ключ Тип + Наименование). |

## Scope

### В scope

- `Process_edp_outgoing_reference`: добавить `grade` и `band` в список исключений local (global), без смены менеджеров.
- Макет `ххModel_edp_incoming_reference`: Params веток `grade` / `band` (массив + поля) по эталону FA/positions; Expression as-is.
- Data-align: UNION стадий 1 и 3 пайплайна `OCS-17171/zaprosnik_reference_edp_id_*` на `ххГрейды` / `ххБэнды`.
- Регресс уже-global FA / PG / RC / level / office / positions (не переписывать их код).

### Вне scope

- Новые поля контракта reference (вилки, даты, ссылка band↔grade, коэффициент и т.п.).
- Правки wiki / `ххJSON_edp_incoming_reference`.
- Расширение типа измерения `ххИдентификаторыEDP.Объект` (типы `ххГрейды` / `ххБэнды` уже есть).
- Правки `КэшОбъектаДесериализации` / `СоздатьОбъектМенеджера`.
- Сущностный хардкод внутри `Process_Entity` кроме вызова helper bypass (см. addendum ADR-002 / ФТ-B3).
- Переделка FA / PG / RC / level / office / positions из OCS-16900.
- Унификация кодов справочников (ключ меппинга — Наименование).
- Основной путь через `zaprosnik_force_podsistema_greydy.*` / `zaprosnik_bands_edp_id.*` (только optional/diag).
- Коммуникация Мураду по дублям EDP (владелец/тимлид, не код).

## Аналоги в системе (обязательно для developer)

| Сущность | Эталон копирования |
|----------|-------------------|
| `grade`, `band` (обычный справочник + global + Params) | `functional_area` / `positions`: Params массива `СериализоватьРекурсивно`; Params `is_delete` / `name`; Params `code` **пусто**; Expression уже as-is |
| Global-флаг | тот же блок `СтрНайти("…", Сущность) = 0` в `Process_edp_outgoing_reference` (OCS-16900) |
| Data-align UNION | существующие ветки FA/PG/RC/level/office в `zaprosnik_reference_edp_id_dev_query.txt` и `…_peripheral_mapping_query.txt` |

Смотреть:

- `hrm_dev/CommonModules/ххИнтеграцияEDP/Ext/Module.bsl` — `Process_edp_outgoing_reference` (менеджеры ~8107–8108; global-список ~8142–8150).
- `hrm_dev/CommonTemplates/ххModel_edp_incoming_reference` — ветки `grade*` / `band*` (Expression заполнены, Params пустые) и зеркало `functional_area*` / `positions*`.
- `hrm_dev/InformationRegisters/ххИдентификаторыEDP.xml` — типы `CatalogRef.ххГрейды` / `ххБэнды` уже в измерении `Объект`.
- Пайплайн: `OCS-17171/zaprosnik_reference_edp_id_dev_query.txt`, `…_peripheral_mapping_query.txt`, `…_gen_vtetalon.bsl`, `…_remap_automat.bsl`.

## Функциональные требования

### Маршрутизация / global

- **ФТ1.** Менеджеры `grade` → `Справочники.ххГрейды`, `band` → `Справочники.ххБэнды` **не менять** (уже есть).
- **ФТ2.** В условие global (`ОбрабатыватьТолькоЛокальныеОбъекты`) добавить:
  - `И СтрНайти("grade", Сущность) = 0`
  - `И СтрНайти("band", Сущность) = 0`  
  Каждая сущность — отдельный `СтрНайти` по полному имени (не подстрока). EXTCODE OCS-17171 с `// было:` / `// стало:` на замене блока.
- **ФТ3.** Остальные reference-сущности без изменений. Регресс: уже-global `positions` / `position_role` / `edp_vibe_city` / `functional_area` / `position_group` / `regional_coefficient` / `office_affiliation` / `position_level` остаются global.

### Model Params (grade / band)

- **ФТ4.** Expression веток `grade` / `band` **не менять** (as-is совпадает с паттерном FA/positions по общим полям).
- **ФТ5.** Params массива `grade` и `band` (сейчас пусто) заполнить строкой как у `functional_area`:

```
, СериализоватьРекурсивно(Итератор.Значение[0], ТаблицаЗначенийПравил, Объект, Родитель + ?(Родитель = "", "", ".") + Ключ, Ключ,, Кэш)
```

- **ФТ6.** Params полей элемента (зеркало grade ↔ band):

| JSON | Expression (as-is, не трогать) | Params цель |
|------|--------------------------------|-------------|
| `id_1c` | `_УИД(Объект)` | пусто |
| `edp_id` | `_EDP_ID(Объект, Кэш, Ложь)` | пусто |
| `is_delete` | `Объект.ПометкаУдаления` | `Объект.ПометкаУдаления` |
| `event_type` | `_event_type(Кэш)` | пусто |
| `code` | `Объект.Код` | **пусто** |
| `name` | `Объект.Наименование` | `Объект.Наименование` |

- **ФТ7.** Params `code` **оставить пустым** (факт Model у FA/positions; CREATE/UPDATE на периферии после OCS-16900 работает). **Не** копировать устаревшую строку ФТ6 OCS-16900 (`Объект.Код` в Params).
- **ФТ8.** Поля вне контракта (`start_date`, вилки, ссылка band на grade и т.п.) в Model reference **не добавлять**.
- **ФТ9.** `ххJSON` / wiki / контракт Kafka со стороны 1С **не менять**.
- **ФТ10.** Запрещено ветвление под `grade` / `band` в `Process_Entity`, `КэшОбъектаДесериализации`, `СоздатьОбъектМенеджера`. РС не расширять.

### Data-align

- **ФТ11.** В `zaprosnik_reference_edp_id_dev_query.txt` (стадия 1) добавить два блока `объединить все` по образцу FA:
  - `Справочник.ххГрейды` → Тип `"ххГрейды"`
  - `Справочник.ххБэнды` → Тип `"ххБэнды"`  
  Поля: `Ссылка`, `Тип`, `Наименование`, `edp_id` (inner join РС), `ПометкаУдаления`. Стиль запроса 1.7.
- **ФТ12.** В `zaprosnik_reference_edp_id_peripheral_mapping_query.txt` (стадия 3, часть `втЛокальныеСырые`) добавить те же два типа с left join РС и `edp_idСырой` — зеркало существующих веток FA/PG/….
- **ФТ13.** Эталон стадии 1 выполнять на **ХХ** (не DEV). Периферия стадий 2–3 (+ remap) — **Дубай** (при необходимости ЦОЗ).
- **ФТ14.** Ключ сопоставления: Тип + Наименование; код не участвует.
- **ФТ15.** `zaprosnik_reference_edp_id_gen_vtetalon.bsl` и `zaprosnik_reference_edp_id_remap_automat.bsl` — **без смены алгоритма** (достаточно расширенных UNION).
- **ФТ16.** `zaprosnik_force_podsistema_greydy.*` / `zaprosnik_bands_edp_id.*` — **не** основной путь; опционально для диагностики / снятия дефисов в сырых UUID бэндов до/после пайплайна.
- **ФТ17.** При прогоне пайплайна FA/PG/RC/level/office уже в UNION — попутный регресс меппинга, не отдельная разработка.

## Нефункциональные требования

- **НФТ1.** Платформа 8.3.27; запросы 1.7; EXTCODE OCS-17171 по `knowledgebase/docs/extcode-1c-hh.md` (закрывающий `}EXTCODE`, без `}` после email; при замене блока global — `// было:` / `// стало:`).
- **НФТ2.** Эталон выгрузки `hrm_dev`. Логика пригодна для ЦОЗ/Дубай (тот же модуль/макет).
- **НФТ3.** Без нового `Выполнить()` / COM. Универсальные методы сущностно-независимы.
- **НФТ4.** Контракт Kafka не менять со стороны 1С.
- **НФТ5.** Запись из outgoing — с `skipEventSubscription` (как у прочих Process_*).
- **НФТ6.** Паспорт connector: точка расширения = Model Params + явное условие global; data-align — скрипты Запросника в папке задачи.

## Ограничения и допущения

1. Мастер `grade` / `band` — 1С (ЦОЗ/основная); периферия принимает outgoing, как FA/positions.
2. Params `code` пустой достаточен для CREATE/UPDATE (доказано as-is FA/positions).
3. Расширения РС и менеджеров Process под grade/band не нужны.
4. Дубли в EDP чистит Мурад по сигналу после выравнивания; не блокер старта кода global/Params.
5. Уже-global сущности OCS-16900 не переделывать.

## Критерии приёмки

1. Дано элемент `ххГрейды` / `ххБэнды` с `edp_id` на мастере. Когда serialize `edp_incoming_reference`, тогда в `body.grade[]` / `body.band[]` объект с `id_1c`, `edp_id`, `code`, `name`, `is_delete`, `event_type` (без новых полей).
2. Дано на периферии (не-рабочая ИБ) пакет outgoing CREATE/UPDATE `grade`/`band` с `edp_id` без локального соответствия. Когда `Process_edp_outgoing_reference`, тогда создаётся/обновляется элемент справочника, пишется `edp_id`, **нет** IGNORED as External; для `grade` запись без 500 за счёт bypass (ADR-002).
3. Дано уже-global FA/PG/RC/level/office/positions. Когда регресс Process/serialize после правок, тогда поведение без регресса относительно OCS-16900.
4. Дано эталон ХХ и локальные грейды/бэнды Дубай. Когда прогнан расширенный пайплайн стадий 1–3 + remap и повтор стадии 3, тогда нет строк «к ремапу» по `ххГрейды`/`ххБэнды` (`ОбработатьВручную` закрыты или эскалированы владельцу/EDP). АП4 — после зелёного АП2 grade; не блокер круга bypass-кода.
5. Дано Model после правки. Когда deserialize элемента grade/band, тогда заполняются как минимум `ПометкаУдаления` и `Наименование` из Params; рекурсия массива через `СериализоватьРекурсивно`.
6. Дано diff итерации global/Params/UNION. Когда code review того круга, тогда нет правок `КэшОбъектаДесериализации`; нет новых полей контракта/wiki/`ххJSON`; нет расширения РС; Params `code` у grade/band пуст.
7. Дано круг bypass (ADR-002). Когда code review / QA, тогда критерии addendum (helper только для `ххГрейды`, гейт не-рабочей ИБ по константам, вызовы в `Process_Entity` и `_ДесериализоватьПодчиненные`).

## Открытые вопросы

Нет блокирующих. Params `code`, data-align и bypass grade (dev/preprod) закрыты решением владельца 05.11.2026.

---

# ADR (коротко, без отдельного файла)

## ADR-001: Params `code` пуст; data-align через UNION 1/3; контракт не расширять

**Контекст:** в тексте ФТ6 OCS-16900 для Params `code` указано `Объект.Код`, а в выкладке Model у FA/positions Params `code` пуст и CREATE работает. Для grade/band нужен однозначный эталон. Отдельно: data-align можно делать отдельными greydy/bands-скриптами или расширением общего пайплайна.

**Варианты:**

1. Params `code` = `Объект.Код` (как текст ФТ6 OCS-16900) — плюс: явная запись кода; минус: расхождение с рабочим эталоном FA/positions.
2. Params `code` пуст (факт Model FA/positions) — плюс: единообразие и доказанный CREATE; минус: код на периферии не перезаписывается из JSON (приемлемо: ключ меппинга — Наименование).
3. Data-align отдельными скриптами greydy/bands — плюс: изоляция; минус: два пайплайна, дубль методики.
4. Data-align расширением UNION стадий 1/3 — плюс: один путь с FA/PG/RC/level; минус: общий прогон затрагивает уже-global типы (желательный попутный регресс).

**Решение:** варианты **2** и **4**. Контракт / wiki / `ххJSON` / РС не расширять (решение владельца).

**Последствия:** разработчик копирует Params с FA, не с устаревшей строки ФТ6; optional greydy/bands остаются diag.

## ADR-002: bypass `ОбменДанными.Загрузка` для grade на не-рабочих ИБ

Полный текст и ФТ-B*: [ARCHITECT-tz-addendum-grade-bypass-obmen-zagruzka.md](./ARCHITECT-tz-addendum-grade-bypass-obmen-zagruzka.md).

**Решение (кратко):** отдельный helper в `ххИнтеграцияEDP`; scope только `СправочникОбъект.ххГрейды`; гейт «не рабочая ИБ» по константам Srvr/Ref **без** `ЭтоРабочаяБаза()` as-is; вызов из `Process_Entity` и `_ДесериализоватьПодчиненные`; контракт не расширять; prod OFF. ADR-001 не трогать.

---

# Архитектура — grade / band global

## Контур

```mermaid
sequenceDiagram
    participant Master as ЗУП мастер
    participant K1 as Kafka edp_incoming_reference
    participant EDP as EDP
    participant K2 as Kafka edp_outgoing_reference
    participant Periph as ЗУП периферия
    participant Reg as ххИдентификаторыEDP
    participant Zapr as Запросник data-align

    Master->>Master: Изменение ххГрейды / ххБэнды
    Master->>K1: serialize Model reference (Expression as-is)
    K1->>EDP: incoming для EDP
    EDP->>K2: outgoing + edp_id
    K2->>Periph: Process_edp_outgoing_reference
    Note over Periph: grade/band теперь global + Params
    Periph->>Periph: СериализоватьРекурсивно + is_delete/name
    Periph->>Reg: Записать_EDP_ID (тип уже в измерении)

    Zapr->>Master: ст.1 эталон ХХ (UNION + грейды/бэнды)
    Zapr->>Periph: ст.2–3 + remap Дубай
    Periph->>Reg: выровнять edp_id по Типу+Наименованию
```

## Метаданные

| Объект | Действие | Назначение |
|--------|----------|------------|
| `ОбщийМакет.ххModel_edp_incoming_reference` | Изменить Params | Массив + `is_delete` + `name` для `grade`/`band` |
| `ОбщийМакет.ххJSON_edp_incoming_reference` | Не трогать | Контракт as-is |
| `ОбщийМодуль.ххИнтеграцияEDP` | Изменить | Global в `Process_edp_outgoing_reference`; + helper bypass grade (ADR-002) |
| `РС.ххИдентификаторыEDP` | Не трогать | Типы уже есть |
| `Справочник.ххГрейды` / `ххБэнды` | Без схемы | Менеджеры уже привязаны |
| Скрипты `OCS-17171/zaprosnik_reference_edp_id_*` | Изменить ст.1 и ст.3 | UNION + грейды/бэнды |
| gen/remap BSL | Не менять алгоритм | Достаточно расширенных запросов |

## Слои

| Модуль / артефакт | Ответственность |
|-------------------|-----------------|
| `Process_edp_outgoing_reference` | Классификация global/local (+ grade/band) |
| `Process_Entity` / кэш десериализации | Кэш без сущностных правок; в `Process_Entity` — только вызов helper bypass (ADR-002) |
| Helper bypass записи | `ОбменДанными.Загрузка` для `ххГрейды` на не-рабочих ИБ |
| `ххModel_edp_incoming_reference` | Params массива и полей grade/band |
| `_ИзвлечьСсылки` | Serialize as-is (уже в Expression) |
| `СериализоватьРекурсивно` | Deserialize элементов массива (через Params) |
| `ххИдентификаторыEDP` | Хранение `edp_id` (без смены МД) |
| Запросник ст.1/3 + gen/remap | Data-align ХХ→периферия |

## Точки расширения

1. Явное условие global в `Process_edp_outgoing_reference`.
2. Строки Model Params (массив + поля записи).
3. UNION в скриптах data-align (Тип строкой `"ххГрейды"` / `"ххБэнды"`).
4. Helper `УстановитьОбходБизнесЛогикиПриЗаписиИзEDP` (ADR-002): тип + гейт ИБ.

### Целевая матрица менеджеров / global (фрагмент)

| Сущность | Менеджер | Global |
|----------|----------|--------|
| `grade` | `ххГрейды` (as-is) | **да (новое)** |
| `band` | `ххБэнды` (as-is) | **да (новое)** |
| `functional_area` … `position_level`, `positions`, … | as-is OCS-16900 | без изменений |
| прочие reference | as-is | local |

## Контракты

- Kafka / wiki / `ххJSON`: без изменений схемы.
- Идентификация: `id_1c` + `edp_id` (+ `is_delete`, `event_type`).
- Поля grade/band: `code`, `name` as-is.
- `skipEventSubscription` при записи из outgoing.

## Риски и техдолг

| Риск | Влияние | Митигирование |
|------|---------|---------------|
| Params массива забыли заполнить | Global снимет IGNORED, но поля/рекурсия не отработают | ФТ5 + критерий 5; сверка с FA |
| Копирование Params `code` из устаревшего ФТ6 OCS-16900 | Лишняя запись кода / расхождение с эталоном | ФТ7 / ADR-001: Params `code` пуст |
| Расхождение Наименований ХХ vs Дубай | Строки `ОбработатьВручную` | Эскалация владельцу/EDP; не «чинить» код пайплайна |
| Дефисы в сырых UUID бэндов | Ложное несовпадение до нормализации | Optional `zaprosnik_bands_edp_id` / логика ст.3 уже нормализует `edp_idСырой` |
| Dual-write мастер vs периферия | Конфликты правок | Как у positions: мастер 1С, периферия принимает outgoing |
| `СтрНайти` по подстроке | Ложное global | Полные имена `grade` / `band` отдельными условиями |
| CREATE grade без обязательных реквизитов | 500 на `Записать` | ADR-002: bypass на не-рабочих ИБ; контракт — следующий круг |
| `ЭтоРабочаяБаза()` as-is для гейта bypass | Bypass OFF на VM из-за роли | ФТ-B4 addendum: только константы Srvr/Ref |

## Ожидания от разработчика

**Круг 1 (уже сдан CR/QA частично):** global, Params, UNION — см. исходные пункты 1–3 ниже.  
**Круг 2 (текущий):** только ADR-002 / addendum bypass.

**Делать (круг 1, historical):**

1. Global для `grade`/`band` в `Process_edp_outgoing_reference` (EXTCODE + было/стало).
2. Params Model: массив `СериализоватьРекурсивно`, `is_delete`, `name`; `code` и прочие — пусто; Expression не трогать.
3. Расширить UNION ст.1 и ст.3 пайплайна на `ххГрейды`/`ххБэнды` (стиль 1.7).

**Делать (круг 2, сейчас):**

4. Helper bypass + вызовы по [ARCHITECT-tz-addendum-grade-bypass-obmen-zagruzka.md](./ARCHITECT-tz-addendum-grade-bypass-obmen-zagruzka.md).
5. Самопроверка CREATE grade на `hhhrm_vm`; форвард code review.

**Не делать:**

- Менять менеджеры, Expression, `ххJSON`, wiki, РС, кэш десериализации.
- Размазывать `ОбменДанными.Загрузка` вне helper; bypass для band/прочих; prod ON; `ЭтоРабочаяБаза()` as-is; `ЗаписьИзАктуализации`.
- Добавлять поля контракта / даты / вилки в reference Model (завтра отдельный круг).
- Писать Params `code` = `Объект.Код`.
- Менять алгоритм gen/remap BSL; основной путь через greydy/bands.
- Новый `Выполнить()` / COM.

---

Передаю разработчику с фокусом на ADR-002: helper bypass только для `ххГрейды` на не-рабочих ИБ.
