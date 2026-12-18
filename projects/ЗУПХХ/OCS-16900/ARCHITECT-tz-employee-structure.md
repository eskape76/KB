# OCS-16900 — ТЗ и архитектура: employee + structure (Expression)

**Jira:** https://jira.hh.ru/browse/OCS-16900  
**Вход:** `ANALYST-data-employee-structure-fields.md`, форвард `20260804_042928_OCS-16900_TEAMLEAD-FORWARD-ARCHITECT-employee-structure-tz.md`  
**Паспорт стиля:** `knowledgebase/team/experiences/connector/STYLE-PASSPORT.md`  
**Дата:** 04.08.2026 (Europe/Moscow)

**ADR:** `ADR-005-grade-helper-expression-cache.md`, `ADR-006-fx-vidpolya-staff-unit-grade.md`

---

# ТЗ — исходящие employee / structure (Expression)

## Назначение

Дозаполнить исходящие пакеты `edp_incoming_employee` и `edp_incoming_structure` (ЗУП → EDP) полями scope OCS-16900: `office_affiliation_edp_id`, FA/PG/RC / `is_universal_position` / `position_level_*` / вилка грейда и id грейда/бэнда. Только serialize (Expression). Params / reverse не делать.

## Термины

| Термин | Определение |
|--------|-------------|
| `edp_incoming_employee` / `edp_incoming_structure` | Исходящие из ЗУП пакеты (для EDP — incoming). |
| Expression | Сериализация объекта ЗУП → поле JSON через макет `ххModel_*`. |
| Params | Запись JSON → объект при deserialize; **вне scope**. |
| ШЕ | `Справочник.ШтатноеРасписание` (= `staff_units`). |
| `office_affiliation` | ЗСО владельца ПВХ `ИдентификаторДляФормул = "Территория"` (набор Сотрудники). **Не** `employee.territory_*` / `_СотрТерритория` / `ШЕ.ххТерритория`. |
| Контроль заполненности `_EDP_ID` | 3-й аргумент = `ЗначениеЗаполнено(<ссылка>)`; пустая ссылка → пустой `*_edp_id`, пакет не валится. |
| ВидПоля FX | Строковый ключ для `_ПараметрыFXВалютныйEDP` / `_FX*ПоОбъекту`; для грейда ШЕ — `staff_unit_grade` (ADR-006). |

## Scope

### В scope

- `ххJSON_edp_incoming_employee`: **добавить** `office_affiliation_edp_id`; существующие ключи **не удалять**.
- `ххModel_edp_incoming_employee`: Expression `office_affiliation_edp_id`; Params пусто.
- `ххJSON_edp_incoming_structure`: **добавить** gap-ключи вики на `staff_units` (см. маппинг); существующие ключи (в т.ч. `last_busy_day` и др.) **не удалять**. Не добавлять `is_maternity`.
- `ххModel_edp_incoming_structure`: Expression для FA/PG/RC/universal/level/grade_*/band_*/grade id; раскоммент `position_level_*`; Params у новых и раскомментированных строк **пусто**.
- Helper подбора грейда в `ххИнтеграцияEDP` (ADR-005).
- Новый FX `ВидПоля = "staff_unit_grade"` изолированно (ADR-006).

### Вне scope

- Params / `Process_edp_outgoing_employee|structure` для полей scope.
- Reference Model/BSL/триггеры (готово ранее).
- `is_vacant` / `vacant_*` / `staff_available`.
- `is_maternity`.
- `edp_vibe_city` / OCS-16927.
- UI доп. реквизита `УровеньДолжности` на старый каталог.
- Публикация ЦОЗ/Дубай без решения владельца.
- Межбазовый deserialize reference.
- Правки `ххФормы.РасчитатьГрейдЗавершениеНаСервере` (только эталон алгоритма).
- Правки универсальных `Process_Entity` / `КэшОбъектаДесериализации`.

## Аналоги в системе (обязательно для developer)

| Задача | Эталон |
|--------|--------|
| `_ДРеквизит` для доп. реквизита сотрудника | Model employee: HRBP / HRAdmin (`_ДРеквизит(Объект, "…")`) |
| `_EDP_ID` опциональной ссылки | соседние `staff_units.*_edp_id` + **3-й аргумент** `ЗначениеЗаполнено(...)` по правилу владельца |
| Не путать office и territory | `employee.territory_*` = `_СотрТерритория`; office = `_ДРеквизит(..., "Территория")` → ЗСО |
| Шифрование + FX | Model compensation: `_ЗашифроватьСуммуВалютныйEDP(Сумма, _ПараметрыFXВалютныйEDP(Объект, Кэш, "<вид>"), Кэш)` |
| Алгоритм вилки грейда | `ххФормы.РасчитатьГрейдЗавершениеНаСервере` (ветка формы элемента ШЕ): FA+PG+level+`ТекущаяДатаСеанса()`, `*_МСК` сырые, региональные × коэффициент / ×1 если универсальная |
| Кэш в helper Expression | паттерн `_СотрКадровыеДанные(Объект, Поле, Кэш)` / кэш по ключу в `Кэш` |

Смотреть: `ххModel_edp_incoming_employee|structure`, `ххИнтеграцияEDP` (`_EDP_ID`, `_ДРеквизит`, `_ЗашифроватьСуммуВалютныйEDP`, `_FX*ПоОбъекту`), `ххФормы.РасчитатьГрейдЗавершениеНаСервере`.

## Функциональные требования

### JSON-макеты

- **ФТ1.** В `ххJSON_edp_incoming_employee` добавить ключ `employee.office_affiliation_edp_id` (пример-строка в духе соседних `*_edp_id`). Прочие ключи макета не трогать.
- **ФТ2.** В `ххJSON_edp_incoming_structure` на элементе `staff_units[]` добавить ключи:
  - `functional_area_edp_id`, `position_group_edp_id`, `regional_coefficient_edp_id`
  - `is_universal_position`
  - `grade_number`
  - `grade_minimum_value`, `grade_average_value`, `grade_maximum_value`
  - `grade_minimum_value_msk`, `grade_average_value_msk`, `grade_maximum_value_msk`
  - `grade_range_type`, `grade_start_date`
  - Уже есть и остаются: `position_level_*`, `band_*`, `grade_1c_id`, `grade_edp_id`
  - **Не** добавлять `is_maternity`. **Не** удалять существующие ключи.

### Employee Expression

- **ФТ3.** `office_affiliation_edp_id`:
  - ЗСО = `_ДРеквизит(Объект, "Территория")` (не `_СотрТерритория`, не `ххТерритория` ШЕ).
  - Expression: `_EDP_ID(<ЗСО>, Кэш, ЗначениеЗаполнено(<ЗСО>))`.
  - Params: пусто.
  - Пустое доп. свойство / пустая ссылка → пустое поле, пакет ok.

### Structure Expression — ссылочные и флаги

| JSON | Expression (паттерн) | Params |
|------|----------------------|--------|
| `functional_area_edp_id` | `_EDP_ID(Объект.ххНаправлениеДеятельности, Кэш, ЗначениеЗаполнено(Объект.ххНаправлениеДеятельности))` | пусто |
| `position_group_edp_id` | `_EDP_ID(Объект.ххГруппаДолжностей, Кэш, ЗначениеЗаполнено(...))` | пусто |
| `regional_coefficient_edp_id` | `_EDP_ID(Объект.ххГрейдыРегиональныйКоэффицент, Кэш, ЗначениеЗаполнено(...))` | пусто |
| `is_universal_position` | `Объект.ххУниверсальнаяДолжность` | пусто |
| `position_level_1c_id` | раскоммент: `_УИД(Объект.ххУровеньДолжности)` (убрать `Неопределено //`) | пусто |
| `position_level_edp_id` | раскоммент: `_EDP_ID(Объект.ххУровеньДолжности, Кэш, ЗначениеЗаполнено(Объект.ххУровеньДолжности))` | пусто |

- **ФТ4.** Реализовать таблицу выше. Имя реквизита RC с опечаткой МД (`Коэффицент`) не «исправлять».
- **ФТ5.** Все ссылочные `*_edp_id` scope — только через `_EDP_ID`, не сырой UUID / строка.

### Structure Expression — грейд / бэнд

- **ФТ6.** Подбор грейда — **только серверный** helper `ххИнтеграцияEDP` (имя на усмотрение разработчика, кандидат `_ГрейдШтатнойЕдиницы`), см. ADR-005. Вход: ШЕ + `Кэш`. **Запрещено:** объект формы / заглушка формы / вызов `ххФормы.РасчитатьГрейдЗавершениеНаСервере` и любого API `ххФормы`, требующего форму. Эталон — только алгоритм первого запроса в коде `ххФормы` (читать, не вызывать).
- **ФТ7.** Ключи поиска (как форма элемента ШЕ):
  - `НаправлениеДеятельности` = `Объект.ххНаправлениеДеятельности`
  - `ГруппаДолжностей` = `Объект.ххГруппаДолжностей`
  - `УровеньДолжности` = `Объект.ххУровеньДолжности`
  - `&ТекДата` = `ТекущаяДатаСеанса()`
  - региональный коэффициент = `Объект.ххГрейдыРегиональныйКоэффицент`
  - флаг универсальной = `Объект.ххУниверсальнаяДолжность`
  - Условия периода грейда / RC — как в эталоне `ххФормы` (первый запрос процедуры, без блока заполнения списков выбора).
- **ФТ8.** Если грейд не найден: все `grade_*` / `band_*` / `grade_1c_id` / `grade_edp_id` пустые / 0 по типу поля; пакет ok.
- **ФТ9.** Маппинг полей из найденного грейда:

| JSON | Источник | Примечание |
|------|----------|------------|
| `grade_number` | `ххГрейды.НомерГрейда` | integer, без шифрования |
| `grade_1c_id` | `_УИД(<грейд>)` | |
| `grade_edp_id` | `_EDP_ID(<грейд>, Кэш, ЗначениеЗаполнено(<грейд>))` | |
| `band_1c_id` | `_УИД(<грейд>.Бэнд)` | пустой бэнд → пусто |
| `band_edp_id` | `_EDP_ID(<бэнд>, Кэш, ЗначениеЗаполнено(<бэнд>))` | |
| `grade_minimum_value_msk` | сырое `МинимальноеЗначение` | + FX-шифр |
| `grade_average_value_msk` | сырое `СреднееЗначение` | + FX-шифр |
| `grade_maximum_value_msk` | сырое `МаксимальноеЗначение` | + FX-шифр |
| `grade_minimum_value` | сырое × Коэффицент (×1 если универсальная; нет RC в периоде → ×1 как `ЕСТЬNULL(..., 1)` эталона) | + FX-шифр |
| `grade_average_value` | то же для среднего | + FX-шифр |
| `grade_maximum_value` | то же для максимума | + FX-шифр |
| `grade_range_type` | `ТипВилки` | строка, без шифрования |
| `grade_start_date` | `_Дата(ДатаНачала)` | без шифрования |

- **ФТ10.** Шесть денежных полей:  
  `_ЗашифроватьСуммуВалютныйEDP(<сумма>, _ПараметрыFXВалютныйEDP(Объект, Кэш, "staff_unit_grade"), Кэш)`.  
  Не plaintext. Не копировать эталон `compensation_min/max` ШЕ (там без шифра).
- **ФТ11.** FX: новый `ВидПоля = "staff_unit_grade"` только отдельными `ИначеЕсли` во всех `_FX*ПоОбъекту` (ADR-006). Регресс compensation / bonus / job_price / staff_compensation_plan — поведение как до правки.

### Params

- **ФТ12.** Для всех полей scope этой итерации колонка Params в Model **пуста** (не заполнять reverse).

### EXTCODE

- **ФТ13.** Правки BSL в `ххИнтеграцияEDP` (helper + FX) — маркеры EXTCODE по `knowledgebase/docs/extcode-1c-hh.md`: `{EXTCODE` / `}EXTCODE`, URL `https://jira.hh.ru/browse/OCS-16900`, email `e.karasev@profaliance.ru`, **без** `}` после email. При замене существующих веток FX — `// было:` / `// стало:`.

## Нефункциональные требования

- **НФТ1.** Подбор грейда на одну ШЕ — не более одного тяжёлого запроса на объект за сериализацию пакета (кэш в `Кэш`, ADR-005).
- **НФТ2.** Не менять контракт Kafka / вики со стороны имён полей: только догнать ххJSON до вики по gap scope.
- **НФТ3.** Совместимость платформы 8.3.27; запросы helper — стиль 1.7 (как в паспорте / правилах проекта).
- **НФТ4.** Не вводить новый `Выполнить()` / COM.
- **НФТ5.** Не ломать универсальные методы ядра коннектора прикладным хардкодом под grade/office.
- **НФТ6.** Serialize grade/office — только серверные вызовы общего модуля / запросов; объект формы недопустим (blocker).

## Ограничения и допущения

1. Params для scope не делаем, пока владелец явно не потребует reverse.
2. Дата подбора грейда и дата FX-периода для `staff_unit_grade` = `ТекущаяДатаСеанса()`.
3. При нескольких строках выборки грейда — поведение как на форме (последняя итерация цикла `Пока … Следующий` перезаписывает результат).
4. Регистратор FX для грейда ШЕ = `Неопределено` → K=1 (как в `_ПолучитьКурсUSDПоРегистратору` при пустом регистраторе); курс УЕ — по организации владельца ШЕ и дате сеанса.
5. `is_maternity` не включаем в JSON даже при наличии в вики.

## Критерии приёмки

1. Дано сотрудник с заполненным доп. реквизитом «Принадлежность к офису» (ЗСО с `edp_id` в РС). Когда serialize `edp_incoming_employee`, тогда непустой `employee.office_affiliation_edp_id` = `edp_id` того ЗСО (как reference `office_affiliation`).
2. Дано сотрудник без «Принадлежность к офису». Когда serialize employee, тогда `office_affiliation_edp_id` пустой, пакет без ошибки «нет edp_id».
3. Дано ШЕ с заполненными FA/PG/RC/level и записями РС. Когда serialize structure, тогда соответствующие `*_edp_id` через `_EDP_ID`, не сырой UUID.
4. Дано ШЕ с пустым FA (и аналог PG/RC/level). Когда serialize, тогда соответствующий `*_edp_id` пустой, пакет ok.
5. Дано ШЕ с `ххУниверсальнаяДолжность` Истина/Ложь. Когда serialize, тогда `is_universal_position` совпадает.
6. Дано ШЕ, для которой форма элемента находит грейд (FA+PG+level+дата сеанса). Когда serialize, тогда `grade_number` / `grade_range_type` / `grade_start_date` / `grade_*_value_msk` (сырые) / `grade_*_value` (× коэффициент или ×1) совпадают с логикой формы; шесть денежных — зашифрованы через `_ЗашифроватьСуммуВалютныйEDP` + `staff_unit_grade`.
7. Дано ШЕ с найденным грейдом и бэндом (с `edp_id`). Когда serialize, тогда заполнены `grade_1c_id` / `grade_edp_id` / `band_1c_id` / `band_edp_id`.
8. Дано ШЕ без подходящего грейда. Когда serialize, тогда grade/band-поля пустые/нулевые, пакет ok.
9. Дано макеты `ххJSON_edp_incoming_employee|structure`. Когда сверка с вики по путям scope, тогда gap-ключи есть; ранее существовавшие ключи макета не удалены; `is_maternity` не добавлен.
10. Дано новый FX `staff_unit_grade`. Когда serialize compensation / bonus / job_price / staff_compensation_plan (регресс), тогда FX-поведение как до изменения.
11. Дано Model по полям scope. Когда просмотр Params, тогда пусто.
12. Дано diff BSL helper/FX. Когда code review EXTCODE, тогда маркеры по `extcode-1c-hh.md` (без `}` после email; при замене — было/стало).

## Открытые вопросы

Нет блокеров. Вне scope без вопроса: Params reverse; `is_maternity`; `is_vacant` / `staff_available`; межбазовый deserialize reference.

---

# Архитектура

## Контур

```mermaid
flowchart LR
  subgraph serialize [Serialize ЗУП to EDP]
    EmpObj[Сотрудники] --> EmpModel[ххModel_edp_incoming_employee]
    SheObj[ШтатноеРасписание] --> StrModel[ххModel_edp_incoming_structure]
    EmpModel --> EmpJSON[ххJSON employee + office]
    StrModel --> StrJSON[ххJSON structure + gap]
    StrModel --> GradeHelper["_ГрейдШтатнойЕдиницы + Кэш"]
    GradeHelper --> GradeCat[ххГрейды / ххБэнды / RC]
    StrModel --> FX["_ПараметрыFXВалютныйEDP staff_unit_grade"]
    FX --> Enc["_ЗашифроватьСуммуВалютныйEDP"]
  end
  EmpJSON --> Kafka[Kafka edp_incoming_*]
  StrJSON --> Kafka
```

Только Expression. Params / `Process_edp_outgoing_*` не участвуют.

## Метаданные

| Объект | Действие | Назначение |
|--------|----------|------------|
| `CommonTemplate.ххJSON_edp_incoming_employee` | изменить | + `office_affiliation_edp_id` |
| `CommonTemplate.ххModel_edp_incoming_employee` | изменить | + строка Expression office; Params пусто |
| `CommonTemplate.ххJSON_edp_incoming_structure` | изменить | + gap-ключи `staff_units` |
| `CommonTemplate.ххModel_edp_incoming_structure` | изменить | + Expression gap; раскоммент level; заполнить band/grade id; Params пусто |
| `CommonModule.ххИнтеграцияEDP` | изменить | helper грейда; ветки FX `staff_unit_grade` |
| Новые справочники / РС / реквизиты ШЕ | **не создавать** | всё уже в МД |

## Слои

| Модуль / макет | Ответственность |
|----------------|-----------------|
| `ххJSON_*` | Контракт ключей JSON (добавление gap). |
| `ххModel_*` | Expression-маппинг; вызовы helper / `_EDP_ID` / FX-шифр; Params не трогать. |
| `ххИнтеграцияEDP` helper грейда | Запрос подбора + расчёт сумм + кэш по ШЕ; отдача поля по имени. |
| `ххИнтеграцияEDP` `_FX*ПоОбъекту` | Изолированный `staff_unit_grade`: орг = `Объект.Владелец`, регистратор = пусто, начисление = пусто, дата = `ТекущаяДатаСеанса()`. |
| `ххФормы` | Не менять и **не вызывать**; только эталон алгоритма (чтение кода). Без объекта формы. |

## Точки расширения

- Expression-строки Model (основная точка).
- Экспортный helper грейда + ключ кэша в `Кэш`.
- Новый строковый `ВидПоля` FX (не перечисление МД).
- **Не** расширять `Process_Entity` / кэш десериализации под эти поля.

## Контракты

- Kafka: `edp_incoming_employee`, `edp_incoming_structure` (имена с точки зрения EDP).
- Вики pageId `579704756` + gap из `TEAMLEAD-COMPARE-xxJSON-vs-wiki.md`.
- Идентификация ссылок: РС `ххИдентификаторыEDP` через `_EDP_ID`.

## Риски и техдолг

| Риск | Влияние | Митигирование |
|------|---------|---------------|
| Падение FX на ШЕ при попадании в `Иначе` (`Объект.Начисление` / `Объект.Период`) | Ошибка serialize structure | ADR-006: отдельные `ИначеЕсли`, не расширять чужие `Или` |
| N запросов грейда на поля одной ШЕ | Нагрузка на ИБ | ADR-005: кэш результата в `Кэш` |
| Путаница office vs territory | Неверный `edp_id` / регресс territory | Явный запрет `_СотрТерритория` в ТЗ; приёмка 1–2 |
| Несколько грейдов на ключи | Расхождение с формой | Тот же цикл «последний выигрывает», что в `ххФормы` |
| Params позже понадобится | Долг reverse | ФТ12 + вне scope; не блокирует |
| `is_maternity` в вики | Дрейф контракта | Не добавлять без владельца |

---

## Чего ждать от разработчика / чего не делать

**Ждать:**
1. JSON += gap; Model Expression по таблицам ТЗ; Params пустые.
2. Helper грейда + кэш (ADR-005); FX `staff_unit_grade` (ADR-006).
3. EXTCODE по `knowledgebase/docs/extcode-1c-hh.md`.
4. Самопроверка: serialize employee/structure на стенде с заполненным/пустым office и ШЕ с/без грейда.

**Не делать:**
1. Params / `Process_edp_outgoing_*` для scope.
2. Объект формы / заглушка формы / вызов `ххФормы.*` из Expression (только серверный helper).
3. Удаление ключей ххJSON; добавление `is_maternity` / vacant / staff_available.
4. Правки чужих веток FX «через Или» так, что ШЕ начнёт резолвиться как compensation.
5. Сырой UUID вместо `_EDP_ID`; `_СотрТерритория` для office.
6. Новый `Выполнить()` / COM; правки `Process_Entity`.

---

Передаю тимлиду для форварда разработчику с фокусом на Expression office + staff_units (FA/PG/RC/level/grade/band) + helper грейда + изолированный FX `staff_unit_grade`.
