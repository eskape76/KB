# Модель `edp_incoming_compensation`

Источник:

- макет модели: `hrm_dev/CommonTemplates/ххModel_edp_incoming_compensation`
- JSON-скелет: `hrm_dev/CommonTemplates/ххJSON_edp_incoming_compensation`

Пакет: `edp_incoming_compensation` (с точки зрения EDP входящий; для ЗУП — исходящая сериализация компенсаций).

---

## JSON-скелет (`ххJSON_edp_incoming_compensation`)

```json
{
  "event_id": "fd5d43c7-0556-47b5-a9e5-bcbc581ecd90",
  "event_timestamp": "2025-06-19T14:30:00Z",
  "source": "1c/dubai",
  "event_type": "UPDATE",
  "source_offset_1c": 55,
  "body": {
    "employee": {
      "id_1c": "string",
      "compensation_plan": [
        {
          "compensation_type_id": "string",
          "start_date": "string",
          "end_date": "string",
          "amount": "string",
          "doc_number": "string"
        }
      ],
      "compensation_history": [
        {
          "id_1c": "string",
          "compensation_type_id": "string",
          "old_amount": "string",
          "new_amount": "string",
          "changed_at": "string"
        }
      ],
      "job_price_history": [
        {
          "id_1c": "string",
          "compensation_type_id": "string",
          "amount": "string",
          "changed_at": "string"
        }
      ]
    },
    "staff_unit": {
      "id_1c": "string",
      "bonus": [
        {
          "id_1c": "string",
          "bonus_type_1c_id": "string",
          "calculation_base": "string",
          "period": "string",
          "percent": "10",
          "amount": "20"
        }
      ],
      "compensation_plan": [
        {
          "compensation_type_id": "string",
          "start_date": "string",
          "end_date": "string",
          "amount": "string",
          "doc_number": "string"
        }
      ]
    }
  }
}
```

---



## Полная таблица модели (`ххModel_edp_incoming_compensation`)


| #   | Entity_EDP                                           | Expression                                                                                                                     |
| --- | ---------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| 1   | `employee`                                           | `_УдалитьВетку(Объект, "ТипЗнч(Объект) <> Тип(""СправочникОбъект.Сотрудники"") ")`                                             |
| 2   | `employee.id_1c`                                     | `_УИД(Объект)`                                                                                                                 |
| 35  | `employee.id`                                        | `_УИД(Объект)`                                                                                                                 |
| 3   | `employee.compensation_plan`                         | `_ИзвлечьПлановыеНачисления(Объект, Кэш)`                                                                                      |
| 4   | `employee.compensation_plan.compensation_type_id`    | `_УИД(Объект.Начисление)`                                                                                                      |
| 5   | `employee.compensation_plan.start_date`              | `_Дата(Объект.Период)`                                                                                                         |
| 6   | `employee.compensation_plan.end_date`                | `_Дата(Объект.ДействуетДо)`                                                                                                    |
| 7   | `employee.compensation_plan.amount`                  | `_ЗашифроватьСуммуВалютныйEDP(Объект.Размер, _ПараметрыFXВалютныйEDP(Объект, Кэш, "compensation_plan"), Кэш)`                  |
| 8   | `employee.compensation_plan.doc_number`              | `Объект.Ссылка.Номер`                                                                                                          |
| 9   | `employee.compensation_history`                      | `_ИзвлечьИсториюПлановыхНачислений(Объект, Кэш)`                                                                               |
| 10  | `employee.compensation_history.id_1c`                | `_УИД(Объект.Ссылка)`                                                                                                          |
| 11  | `employee.compensation_history.compensation_type_id` | `_УИД(Объект.Начисление)`                                                                                                      |
| 12  | `employee.compensation_history.old_amount`           | `_ЗашифроватьСуммуВалютныйEDP(Объект.ПредыдущийРазмер, _ПараметрыFXВалютныйEDP(Объект, Кэш, "compensation_history_old"), Кэш)` |
| 13  | `employee.compensation_history.new_amount`           | `_ЗашифроватьСуммуВалютныйEDP(Объект.Размер, _ПараметрыFXВалютныйEDP(Объект, Кэш, "compensation_history_new"), Кэш)`           |
| 14  | `employee.compensation_history.changed_at`           | `_Дата(Объект.Период)`                                                                                                         |
| 15  | `employee.job_price_history`                         | `_ИзвлечьСдельнуюЗП(Объект, Кэш)`                                                                                              |
| 16  | `employee.job_price_history.id_1c`                   | `_УИД(Объект.Регистратор)`                                                                                                     |
| 17  | `employee.job_price_history.compensation_type_id`    | `_УИД(Объект.Начисление)`                                                                                                      |
| 18  | `employee.job_price_history.amount`                  | `_ЗашифроватьСуммуВалютныйEDP(Объект.Сумма, _ПараметрыFXВалютныйEDP(Объект, Кэш, "job_price"), Кэш)`                           |
| 19  | `employee.job_price_history.changed_at`              | `_Дата(Объект.Период)`                                                                                                         |
| 20  | `staff_unit`                                         | `_УдалитьВетку(Объект, "ТипЗнч(Объект) <> Тип(""СправочникОбъект.ШтатноеРасписание"") ")`                                      |
| 21  | `staff_unit.id_1c`                                   | `_УИД(Объект)`                                                                                                                 |
| 36  | `staff_unit.id`                                      | `_УИД(Объект)`                                                                                                                 |
| 22  | `staff_unit.bonus`                                   | `_ИзвлечьПремированияШР(Объект, Кэш)`                                                                                          |
| 23  | `staff_unit.bonus.id_1c`                             | *(пусто)*                                                                                                                      |
| 24  | `staff_unit.bonus.bonus_type_1c_id`                  | `_УИД(Объект.Премия)`                                                                                                          |
| 25  | `staff_unit.bonus.calculation_base`                  | `_eNum_bonuses_calculation_base(Объект.ВидБазы)`                                                                               |
| 26  | `staff_unit.bonus.period`                            | `_eNum_bonuses_period(Объект.ПериодПремирования)`                                                                              |
| 27  | `staff_unit.bonus.percent`                           | `_ЗашифроватьAES256(Объект.Процент, Кэш, 100)`                                                                                 |
| 28  | `staff_unit.bonus.amount`                            | `_ЗашифроватьСуммуВалютныйEDP(Объект.ИтоговаяСумма, _ПараметрыFXВалютныйEDP(Объект, Кэш, "bonus_amount"), Кэш)`                |
| 29  | `staff_unit.compensation_plan`                       | `_ИзвлечьНачисленияШР(Объект, Кэш)`                                                                                            |
| 30  | `staff_unit.compensation_plan.compensation_type_id`  | `_УИД(Объект.Начисление)`                                                                                                      |
| 31  | `staff_unit.compensation_plan.start_date`            | `_Дата(Объект.Дата)`                                                                                                           |
| 32  | `staff_unit.compensation_plan.end_date`              | *(пусто)*                                                                                                                      |
| 33  | `staff_unit.compensation_plan.amount`                | `_ЗашифроватьСуммуВалютныйEDP(Объект.Размер, _ПараметрыFXВалютныйEDP(Объект, Кэш, "staff_compensation_plan"), Кэш)`            |
| 34  | `staff_unit.compensation_plan.doc_number`            | `Объект.Код`                                                                                                                   |


Номера `#` — индекс строки в макете модели (как в XML `rowsItem/index`).

---



## Блок `employee` (кратко)


| Ветка                  | Источник строк                      | Поля строки                                                               |
| ---------------------- | ----------------------------------- | ------------------------------------------------------------------------- |
| `compensation_plan`    | `_ИзвлечьПлановыеНачисления`        | `compensation_type_id`, `start_date`, `end_date`, `amount`, `doc_number`  |
| `compensation_history` | `_ИзвлечьИсториюПлановыхНачислений` | `id_1c`, `compensation_type_id`, `old_amount`, `new_amount`, `changed_at` |
| `job_price_history`    | `_ИзвлечьСдельнуюЗП`                | `id_1c`, `compensation_type_id`, `amount`, `changed_at`                   |


`compensation_type_id` везде = `_УИД(Объект.Начисление)` (ссылка на ПВР.Начисления).  
Справочник видов (`compensation_component_type` с `type` / `purpose`) — в пакете `edp_incoming_reference`, не здесь.