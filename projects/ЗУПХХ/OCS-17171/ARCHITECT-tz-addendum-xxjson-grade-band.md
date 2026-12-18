# OCS-17171 — addendum ТЗ: скелет `ххJSON_edp_incoming_reference` для grade/band

**Jira:** https://jira.hh.ru/browse/OCS-17171  
**Дата:** 10.11.2026 (Europe/Moscow)  
**Вход:** [20261110_012909_OCS-17171_TEAMLEAD-FORWARD-ARCHITECT-xxjson-grade-band-skeleton.md](./20261110_012909_OCS-17171_TEAMLEAD-FORWARD-ARCHITECT-xxjson-grade-band-skeleton.md)  
**База (не отменять Model/helper):** [ARCHITECT-tz-addendum-grade-band-contract-expand.md](./ARCHITECT-tz-addendum-grade-band-contract-expand.md)  
**Паспорт:** `knowledgebase/team/experiences/connector/STYLE-PASSPORT.md`  
**ADR:** не требуется (коррекция scope + дописывание скелета; развилки нет)

---

## Назначение

Дописать макет 1С `ОбщийМакет.ххJSON_edp_incoming_reference` (`Ext/Template.txt`): в элементы массивов `grade[]` / `band[]` добавить ключи, уже описанные в Model (ФТ3/ФТ4), чтобы serialize `edp_incoming_reference` отдавал новые поля. Model + `_УстановитьЗаписьИзАктуализации` **не** переделывать.

## Коррекция scope (supersede)

Владелец: «не трогать `ххJSON`» относилось к **внешнему** wiki / Kafka standard EDP / письму Мураду. Макет 1С `ххJSON_*` в конфигурации — **в scope**.

| Было (ФТ8 / «вне scope» базового addendum) | Стало (этот addendum) |
|--------------------------------------------|------------------------|
| `ххJSON` / wiki / Kafka — не менять | Макет `ххJSON_edp_incoming_reference` — **менять** (grade/band) |
| | Внешний wiki / Kafka standard EDP / Мурад — **по-прежнему вне** |

ФТ8 базового файла считать **заменённым** этим addendum в части `ххJSON`. Остальные ФТ Model/helper без изменений. Критерий приёмки базового п.6: запрет «нет `ххJSON`» снять; вместо него — проверка наличия ключей по целевому фрагменту ниже.

## Почему без скелета ломается AP4

`СериализоватьРекурсивно` обходит ключи скелета `ххJSON`. Expression Model без ключа в скелете на serialize не влияет. Deserialize (Params Model) уже работает без правки `ххJSON`.

## Scope

### В scope

- `hrm_dev/CommonTemplates/ххJSON_edp_incoming_reference/Ext/Template.txt` — хвост ключей у `grade` / `band`.
- Partial load + selfcheck serialize AP4 после правки.
- Повторный / дополненный handoff в CR (предыдущий CR-форвард приостановлен тимлидом).

### Вне scope

- Внешний wiki / Kafka standard EDP / письмо Мураду.
- Model / helper / ObjectModule / шифр вилок / `Process_Entity` / снятие `_ЗаполнитьРеквизит`.
- Перестановка уже существующих ключей `id_1c`…`name`.

## Аналоги

| Эталон | Где |
|--------|-----|
| Даты `"string"` | тот же макет, `functional_area.start_date` / `end_date` |
| Число `0.00` | `regional_coefficient.coefficient` |
| Строки edp / type | `"string"` в reference as-is |
| Целое (номер) | structure `grade_number`: числовой литерал (`12`); в скелете reference — `0` |

## Функциональные требования

- **ФТ-J1.** Существующие ключи `grade` / `band` (`id_1c`, `edp_id`, `is_delete`, `event_type`, `code`, `name`) **не** переставлять и не удалять.
- **ФТ-J2.** После `name` добавить новые ключи **в том же порядке**, что ФТ3/ФТ4 Model.
- **ФТ-J3.** Целевой фрагмент элемента `grade` (заглушки типов скелета):

```json
{
  "id_1c": "string",
  "edp_id": "string",
  "is_delete": true,
  "event_type": "UPDATE",
  "code": "string",
  "name": "string",
  "start_date": "string",
  "end_date": "string",
  "functional_area_edp_id": "string",
  "position_group_edp_id": "string",
  "position_level_edp_id": "string",
  "band_edp_id": "string",
  "minimum_value": 0.00,
  "average_value": 0.00,
  "maximum_value": 0.00,
  "number": 0,
  "range_type": "string"
}
```

- **ФТ-J4.** Целевой фрагмент элемента `band`:

```json
{
  "id_1c": "string",
  "edp_id": "string",
  "is_delete": true,
  "event_type": "UPDATE",
  "code": "string",
  "name": "string",
  "start_date": "string",
  "end_date": "string"
}
```

- **ФТ-J5.** Остальные сущности макета не трогать.
- **ФТ-J6.** Вилки — числовые заглушки (`0.00`), **не** `"encrypted"` (reference без FX; шифр вне scope).
- **ФТ-J7.** Expression/Params Model не менять в этом круге; пустая дата на serialize → `""` уже через `_Дата`.

## Нефункциональные требования

- **НФТ-J1.** EXTCODE OCS-17171 по `knowledgebase/docs/extcode-1c-hh.md` при правках BSL (если будут); правка текстового макета JSON — без BSL-маркеров внутри JSON, факт изменения зафиксировать в DEVELOPER-SUMMARY / listfile partial load.
- **НФТ-J2.** Не смешивать с ObjectModule / шифром / `Process_Entity`.
- **НФТ-J3.** CR: отсутствие новых ключей в `ххJSON` при наличии строк Model — **blocker** (после этого addendum).

## Критерии приёмки

1. Дано diff `ххJSON_edp_incoming_reference`. Когда code review, тогда ключи `grade`/`band` совпадают с ФТ-J3/J4 (порядок хвоста = ФТ3/ФТ4); старые ключи не переставлены; прочие сущности без изменений.
2. Дано элемент `ххГрейды` / `ххБэнды` с заполненными реквизитами на ИБ после partial load. Когда serialize `edp_incoming_reference`, тогда в `body.grade[]` / `body.band[]` присутствуют новые поля (`start_date`/`end_date`; у grade — `*_edp_id`, вилки, `number`, `range_type`); пустая дата → `""`; вилки — сырые числа.
3. Дано уже сделанные Model + helper. Когда этот круг, тогда их код **не** переписывается без необходимости; регресс CREATE/UPDATE grade/band сохраняется.

## Открытые вопросы

Нет.

---

## Архитектура (кратко)

| Объект | Действие |
|--------|----------|
| `ОбщийМакет.ххJSON_edp_incoming_reference` | изменить скелет `grade` / `band` |
| Model / `ххИнтеграцияEDP` helper | без изменений этого круга |

Контур serialize: `ххJSON` (ключи) → Expression Model (значения). Без ключа в `ххJSON` Expression не вызывается.

Риск: расхождение имён ключей с Model — митигирование сверкой 1:1 с ФТ3/ФТ4 / ФТ-J3/J4 на CR.
