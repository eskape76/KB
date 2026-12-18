# EDP individual: `documents` vs `additional_info`

**Источник:** ЗУПХХ / OCS-17217 (15.12.2026), уточнение владельца после регресса десериализации документов УЗ→РФ.

## Канон

В суффиксных моделях `ххModel_edp_incoming_individual_Россия` / `_Узбекистан`:

| Ветка | Назначение |
|-------|------------|
| `documents` (+ `documents.type`, series, number, …) | **Только для EDP** (сериализация исходящего контракта в Kafka). |
| `additional_info` → модель `edp_incoming_employee_additional_info` | **Десериализация** документов ФЛ в ИБ: массив `ДокументыФизическихЛиц` с заполненными Params (`Объект.Серия`, `Объект.Номер`, …). |

## Params

- У родителя `documents` и у `documents.type` / `documents.series` / … колонка **Params должна быть пустой**.
- Не ставить на `documents` Params `_ДесериализоватьЗаписиРС(...)`.
- Не ставить на `documents.type` Params Resolve/`_СсылкаВидаДокументаПоПсевдониму` ради «полноты» deserialize-пути individual.

Expression у `documents.type` для **сериализации** в EDP (псевдоним) допустим: `_ПсевдонимВидаДокумента(Объект.ВидДокумента)`.

## Почему нельзя wiring deserialize на `documents`

При непустом Params родителя `documents` движок при десериализации individual заходит в массив и через `_ДесериализоватьЗаписиРС` **перезаписывает** набор `ДокументыФизическихЛиц`, который уже мог корректно записать `additional_info`. Если у полей series/number Params пустые, в регистре остаётся вид без серии/номера.

Урок OCS-17217 ADR-A2: добавление Params на `documents` / `documents.type` дало псевдоним вида на РФ, но стёрло серию/номер из AI.

## Связанное

- Макеты: `hrm_dev` / `hrm_dev_uz` → `CommonTemplates/ххModel_edp_incoming_individual_*`, `ххModel_edp_incoming_employee_additional_info_*`
- Заявка: https://jira.hh.ru/browse/OCS-17217
