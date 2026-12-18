# billing_1c.manager_sale_bonus

#### Общее описание:
## Общее Описание
- В данном разделе необходимо описать бизнес смысл таблицы, а также для чего она используется. 
- Платежи из 1С. Суммы без НДС. 
- (Технически как собирается табличка лучше уточнить у коллег из 1С, я расскажу как мы работаем с этими данными.)
- На текущий момент есть 3 источника платежей: сайт billing.bill , CRM crm.invoice , 1С billing_1c.manager_sale_bonus.  Они по идеи должны биться между с собой, но это не так.
- В 1С самые итоговые и самые правильные платежи, на основе которых платятся бонусы и зарплаты.
- Есть платежи, которые не учитываются на сайте и crm, а идут напрямую через 1С. Но это ручная история. 
- Аналитики комм. депа считают метрику сумма платежей и выполнение плана по платежам именно по табличке из 1С, потому что на основе данных 1С платятся бонусы и зарплаты. 
- Если проблемы с данными по 1С, то лучше обращаться к коллегам из автоматизации 1С (проект OCSSUP). Если проблема с загрузками данных, то обращаться к DWH.
- Фильтр: (trim(b.object_code) IS NULL or trim(b.object_code) <> '80')   убирает соискательские платежи
- Есть вьюшка https://forgejo.pyn.ru/hhru/data-platform/src/branch/master/airflow/sql/commercial_mart/v_payments.sql  employer_id хранится почему-то как текст. У некоторых счетов может не быть employer_id.
- seller_id = 1  - это Хэдхантер,  9 - это ЦОЗ.
#### Методика сбора таблицы:
Union двух таблиц: платежи из 1С Хэдхантер и платежи из 1С  ЦОЗ

#### Скрипт сбора таблицы:
https://forgejo.pyn.ru/hhru/data-platform/src/branch/master/airflow/sql/billing_1c/manager_sale_bonus.sql
#### Частота обновления таблицы и дат:
Выгружается каждый день в СЛУЧАЙНОЕ ВРЕМЯ. (я серьезно, расписания нет, может в 9 утра, может в 16:00)
Если настраиваете зависимости, то есть сенсор, который не ждет обновления. (https://forgejo.pyn.ru/hhru/data-platform/src/branch/master/airflow/tasks/etl_commercial_mart/sensors/billing_1c/sensor_manager_sale_bonus_not_empty.yaml)

## Полезные ссылки
- есть проверки на данные https://forgejo.pyn.ru/hhru/data-platform/src/branch/master/airflow/sql/commercial_mart/dq_tests/manager_sale_bonus_check_dt.sql
- как связать платежи, сотрудников и план по платежам https://forgejo.pyn.ru/hhru/data-platform/src/branch/master/airflow/sql/commercial_mart/v_payments_office_plan_fact.sql



| Значимые поля | Тип | Описание |
|---|---|---|
| __timestamp | timestamp |  |
| period | timestamp |  |
| object_code | string |  |
| first_pay | int |  |
| is_renewal | int |  |
| barter | int |  |
| category | string |  |
| not_credited | int |  |
| priority_region | int |  |
| sum | decimal | Сумма платежей БЕЗ НДС |
| not_credited_cause | string |  |
| bill | string | Номер Счета |
| fullbill | string |  |
| employer_id | string |  |
| payment_type | string |  |
| object_type | string |  |
| object_uid | string |  |
| reg_ref | string |  |
| reg_type | string |  |
| ref_char | string |  |
| seller_id | int | 1 - Хэдхантер 9 - ЦОЗ |

#### Ключ таблицы:
[ТРЕБУЕТСЯ ЗАПОЛНЕНИЕ]

#### Методика сбора таблицы:
[ТРЕБУЕТСЯ ЗАПОЛНЕНИЕ - описать пошагово процесс сборки таблицы с бизнесовой точки зрения]

#### Скрипт сбора таблицы:
[ТРЕБУЕТСЯ ЗАПОЛНЕНИЕ - ссылка на скрипт в Git или SQL код запроса]

#### Частота обновления таблицы:
[ТРЕБУЕТСЯ ЗАПОЛНЕНИЕ - как часто происходит обновление и в какое время]

##### Данные Arenadata

- [Карточка таблицы](https://adc.dwh.hhnet.ru/table/Trino.hive.billing_1c.manager_sale_bonus). Оунер: n.gavrev (Гаврев Никита).
