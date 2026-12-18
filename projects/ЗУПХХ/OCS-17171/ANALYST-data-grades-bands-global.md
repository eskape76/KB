# OCS-17171 — данные для ТЗ (analyst): grade + band global, Params Model, data-align

**Jira:** https://jira.hh.ru/browse/OCS-17171  
**Дата пакета:** 05.11.2026 (Europe/Moscow)  
**Паспорт:** `knowledgebase/team/experiences/connector/STYLE-PASSPORT.md`  
**Форварды тимлида:**  
- [20261105_005500_OCS-17171_TEAMLEAD-FORWARD-ANALYST-grades-bands-global.md](./20261105_005500_OCS-17171_TEAMLEAD-FORWARD-ANALYST-grades-bands-global.md)  
- [20260929_161514_OCS-17171_TEAMLEAD-FORWARD-ANALYST-grades-skvoznye.md](./20260929_161514_OCS-17171_TEAMLEAD-FORWARD-ANALYST-grades-skvoznye.md)  
- [20260929_164314_OCS-17171_TEAMLEAD-FORWARD-ANALYST-mapping-xx-dubai.md](./20260929_164314_OCS-17171_TEAMLEAD-FORWARD-ANALYST-mapping-xx-dubai.md)

---

## Контекст

Заявка OCS-17171: сквозные справочники грейдинга + выравнивание `edp_id` ХХ→Дубай. Часть сущностей уже global в OCS-16900 (FA / PG / RC / `position_level` / `office_affiliation`). Решение владельца 05.11.2026: **`grade` и `band` тоже global**; контракт JSON / wiki / `ххJSON` **не расширять**.

Параллельно п.1 Jira: data-align `edp_id` по эталону ХХ + сигнал EDP (Мурад) про дубли.

**Сказано:**
- `grade` → `ххГрейды`, `band` → `ххБэнды`: цель global.
- Поля контракта as-is: `id_1c`, `edp_id`, `is_delete`, `event_type`, `code`, `name` (без вилок, дат, ссылки бэнд на грейд в reference).
- Менеджеры в `Process_edp_outgoing_reference` уже есть; в списке global **нет** (local → IGNORED as External, QA OCS-16900 АП11).
- РС `ххИдентификаторыEDP`: типы `ххГрейды` / `ххБэнды` в измерении `Объект` **уже есть**.
- Model: Expression у grade/band заполнены; **все Params пустые** (в т.ч. Params массива без `СериализоватьРекурсивно`).
- Эталон global + Params: `positions` / `functional_area` (OCS-16900).
- Data-align: пайплайн Запросника скопирован в `OCS-17171/`; as-is UNION без грейдов/бэндов.
- Уже-global FA/PG/RC/level/office **не переделывать** (только регресс при необходимости).

**Пропущено / закрыто допущением аналитика (без вопроса владельцу):**
- Params `code`: в as-is Model у `functional_area.code` и `positions.code` Params **пусты**, CREATE на периферии после OCS-16900 работает. Целевой Params `code` для grade/band — **пусто** (не строка `Объект.Код` из текста ФТ6 ARCHITECT-tz OCS-16900, где факт Model расходится с текстом ТЗ).
- Способ data-align grade/band: **расширить стадии 1 и 3** пайплайна `zaprosnik_reference_edp_id_*` UNION на `ххГрейды` / `ххБэнды` (ключ Тип + Наименование). Отдельные `zaprosnik_force_podsistema_greydy.*` / `zaprosnik_bands_edp_id.*` — диагностика / нормализация дефисов, не основной путь меппинга.

---

## Назначение (черновик)

1. Включить приём `grade` / `band` на периферии как global (мастер 1С, как FA/positions).
2. Дозаполнить Params Model, чтобы deserialize элементов ветки реально писал поля после снятия local.
3. Выровнять `edp_id` ХХ→Дубай по грейдам и бэндам тем же пайплайном меппинга, что для FA/PG/RC/level.

---

## Термины

| Термин | Определение |
|--------|-------------|
| `edp_incoming_reference` | ЗУП→EDP (для EDP — incoming). Serialize + макеты JSON/Model. |
| `edp_outgoing_reference` | EDP→ЗУП. Deserialize: `Process_edp_outgoing_reference`. |
| Expression | Сериализация ЗУП→JSON. |
| Params | Запись JSON→ЗУП при deserialize. |
| Global | `ОбрабатыватьТолькоЛокальныеОбъекты = Ложь` для сущности. |
| Local | Только объекты с известным локальным `id_1c`; внешние IGNORED. |
| Data-align | Выравнивание `ххИдентификаторыEDP` на периферии по эталону ХХ (Тип + Наименование). |

---

## Границы

**В scope:**
- Global для `grade` / `band` в `Process_edp_outgoing_reference`.
- Params Model `ххModel_edp_incoming_reference` для веток `grade` / `band` (массив + поля записи по эталону FA/positions).
- Expression as-is оставляем (расхождений с FA/positions по общим полям нет).
- Data-align: расширение UNION стадий 1/3 пайплайна на `ххГрейды` / `ххБэнды`; эталон `edp_id` = ХХ; стадии 2 gen / remap без смены логики.
- Регресс уже-global: FA / PG / RC / level / office / positions (не переписывать код).
- Коммуникация Мураду по дублям EDP — после/параллельно data-align (владелец/тимлид, не код).

**Вне scope:**
- Новые поля контракта reference (вилки, даты грейда/бэнда, `band` на элементе `grade`, коэффициент и т.п.) — остаются в ШЕ / structure / employee.
- Переделка FA / PG / RC / level / office из OCS-16900.
- Расширение типа измерения РС под grade/band (уже есть).
- Правки `Process_Entity` / `КэшОбъектаДесериализации` под grade/band.
- Унификация **кодов** справочников как бизнес-правило (ключ меппинга — Наименование; код в пайплайне не участвует).

---

## Транспорт / идентификация / контракт

| Элемент | Значение |
|---------|----------|
| Транспорт | Kafka event, существующий коннектор EDP |
| Serialize | `edp_incoming_reference` |
| Deserialize | `edp_outgoing_reference` → `Process_edp_outgoing_reference` |
| Идентификация | `id_1c`, `edp_id` (+ `is_delete`, `event_type`) |
| Контракт grade/band | **без изменений**: `id_1c`, `edp_id`, `is_delete`, `event_type`, `code`, `name` (wiki `edp.outgoing_reference` / `ххJSON`) |

---

## Исходные данные и источники

| Источник | Что взято |
|----------|-----------|
| Форварды тимлида OCS-17171 (три) | scope global, Params, data-align, границы |
| Jira OCS-17171 / OCS-16900 | п.1 data-align; п.2 приём справочников; эталон OCS-16900 |
| `hrm_dev` `Process_edp_outgoing_reference` | менеджеры grade/band есть; global-список без них |
| `ххModel_edp_incoming_reference` | as-is Expression/Params grade/band vs FA/positions |
| `ххИдентификаторыEDP.xml` | типы `ххГрейды` / `ххБэнды` уже в `Объект` |
| `OCS-16900/wiki_kafka_prod/edp.outgoing_reference.wiki.json` | контракт grade/band |
| `OCS-16900/ARCHITECT-tz-reference-global.md` | эталон ФТ Params; сверка с фактом Model |
| `OCS-17171/zaprosnik_reference_edp_id_*` | пайплайн меппинга без grade/band |
| `OCS-16900/zaprosnik_force_podsistema_greydy.query.txt` | инвентарь в т.ч. grade/band (не peripheral-меппинг) |
| `OCS-16900/zaprosnik_bands_edp_id.*` | нормализация дефисов в `edp_id` бэндов |

---

## Таблица сущностей

| Ветка EDP | МД ЗУП | Global сейчас | Цель | Нужен код Process | Нужен Model Params | Data-align | Мастер |
|-----------|--------|---------------|------|-------------------|--------------------|------------|--------|
| `grade` | `ххГрейды` | local | **global** | да (добавить в исключения local) | **да** (сейчас все пусто) | **да** (расширить UNION 1/3) | 1С (как FA/positions) |
| `band` | `ххБэнды` | local | **global** | да | **да** | **да** | 1С |
| `functional_area` | `ххНаправлениеДеятельности` | global | без изменений | нет | нет | уже в пайплайне; при прогоне регресс | 1С |
| `position_group` | `ххГруппаДолжностей` | global | без изменений | нет | нет | уже в пайплайне | 1С |
| `regional_coefficient` | `ххРегиональныеКоэффиценты` | global | без изменений | нет | нет | уже в пайплайне | 1С |
| `position_level` | `ххУровеньДолжности` | global | без изменений | нет | нет | уже в пайплайне | 1С |
| `office_affiliation` | ЗСО / Территория | global | без изменений | нет | нет | уже в пайплайне | 1С |
| `positions` | `Должности` | global | без изменений | нет | нет | вне этого пайплайна; регресс Process | 1С |

РС `ххИдентификаторыEDP` под grade/band **не расширять**.

---

## Целевые Params Model (grade / band)

Expression **as-is оставляем** (совпадают с паттерном FA/positions по общим полям). Меняем только Params.

### Массив

| Путь | Expression (as-is, не трогать) | Params as-is | Params цель |
|------|--------------------------------|--------------|-------------|
| `grade` | `_ИзвлечьСсылки(Объект, "Справочник.ххГрейды", Кэш)` | пусто | `, СериализоватьРекурсивно(Итератор.Значение[0], ТаблицаЗначенийПравил, Объект, Родитель + ?(Родитель = "", "", ".") + Ключ, Ключ,, Кэш)` |
| `band` | `_ИзвлечьСсылки(Объект, "Справочник.ххБэнды", Кэш)` | пусто | то же `СериализоватьРекурсивно(...)` |

Без Params массива deserialize элементов на периферии **не отработает** даже после global.

### Поля элемента (зеркало grade ↔ band)

| JSON | Expression (as-is) | Params as-is | Params цель | Обоснование |
|------|--------------------|--------------|-------------|-------------|
| `id_1c` | `_УИД(Объект)` | пусто | пусто | как FA/positions |
| `edp_id` | `_EDP_ID(Объект, Кэш, Ложь)` | пусто | пусто | как FA/positions |
| `is_delete` | `Объект.ПометкаУдаления` | пусто | `Объект.ПометкаУдаления` | как FA/positions |
| `event_type` | `_event_type(Кэш)` | пусто | пусто | как FA/positions |
| `code` | `Объект.Код` | пусто | **пусто** | факт Model FA/positions: Params `code` пуст; CREATE работает. Не копировать текст ФТ6 OCS-16900 (`Объект.Код` в Params), он не совпал с выкладкой Model |
| `name` | `Объект.Наименование` | пусто | `Объект.Наименование` | как FA/positions |

Поля вне контракта (`start_date`, вилки, `Бэнд` на грейде и т.п.) в Model reference **не добавлять**.

---

## Data-align (рекомендация пакета)

| Решение | Деталь |
|---------|--------|
| Основной путь | Расширить `zaprosnik_reference_edp_id_dev_query.txt` (ст.1) и `zaprosnik_reference_edp_id_peripheral_mapping_query.txt` (ст.3) UNION: `ххГрейды`, `ххБэнды` |
| Эталон | Стадия 1 на **ХХ** (не DEV) |
| Периферия | Стадии 2–3 (+ remap) на **Дубай** (и при необходимости ЦОЗ) |
| Ключ | Тип + Наименование; код не участвует |
| Gen / remap BSL | Без смены алгоритма (`zaprosnik_reference_edp_id_gen_vtetalon.bsl`, `zaprosnik_reference_edp_id_remap_automat.bsl`) |
| Не основной путь | `zaprosnik_force_podsistema_greydy.*` — свод/инвентарь; `zaprosnik_bands_edp_id.*` — снять дефисы в `edp_id` бэндов (опционально до/после, если сырые UUID с `-`) |
| FA/PG/RC/level/office | Уже в UNION; при прогоне пайплайна — попутный регресс меппинга, не отдельная разработка |

Приёмка data-align: после remap повтор стадии 3 — нет строк «к ремапу» по `ххГрейды` / `ххБэнды`; `ОбработатьВручную` разобраны или переданы владельцу/EDP.

---

## Допущения

1. Мастер grade/band — 1С (ЦОЗ/основная); периферия принимает outgoing, как FA/positions.
2. Params `code` пустой достаточен для CREATE/UPDATE (доказано FA/positions as-is).
3. Расширения РС и менеджеров Process под grade/band не нужны (уже есть).
4. Контракт/wiki/`ххJSON` не правятся в этой задаче.
5. Дубли в EDP чистит Мурад по сигналу после выравнивания; не блокер старта кода global/Params.

---

## Черновик критериев приёмки

1. Дано элемент `ххГрейды` / `ххБэнды` с `edp_id` на мастере. Когда serialize `edp_incoming_reference`, тогда в `body.grade[]` / `body.band[]` объект с `id_1c`, `edp_id`, `code`, `name`, `is_delete`, `event_type` (без новых полей).
2. Дано на периферии пакет outgoing CREATE/UPDATE `grade`/`band` с `edp_id` без локального соответствия. Когда `Process_edp_outgoing_reference`, тогда создаётся/обновляется элемент справочника, пишется `edp_id`, **нет** IGNORED as External.
3. Дано уже-global FA/PG/RC/level/office/positions. Когда регресс Process/serialize после правок, тогда поведение без регресса относительно OCS-16900.
4. Дано эталон ХХ и локальные грейды/бэнды Дубай. Когда прогнан расширенный пайплайн стадий 1–3 + remap и повтор стадии 3, тогда нет строк «к ремапу» по `ххГрейды`/`ххБэнды` (ручные статусы закрыты или эскалированы).
5. Дано Model после правки. Когда deserialize элемента grade/band, тогда заполняются как минимум `ПометкаУдаления` и `Наименование` из Params; рекурсия массива через `СериализоватьРекурсивно`.

---

## Открытые вопросы

Нет блокирующих. Params `code` и способ data-align закрыты допущениями выше по эталону FA/positions и решению владельца 05.11.2026.

---

## Передаю архитектору для ТЗ с фокусом на …

(через тимлида) ФТ: добавить `grade`/`band` в global-список `Process_edp_outgoing_reference`; целевая таблица Params Model; Expression as-is; data-align как расширение UNION пайплайна (без новых метаданных РС/контракта).
