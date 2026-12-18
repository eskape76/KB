# OCSSUP-11539 — сводка разработчика: `_enum_gender`

**Jira:** https://jira.hh.ru/browse/OCSSUP-11539  
**Дата:** 25.09.2026 14:58 (Europe/Moscow), финал через Соответствие  
**Роль:** разработчик Экипажа  
**Вход:** [20260925_142854_OCSSUP-11539_ARCHITECT-FORWARD-DEVELOPER-enum-gender.md](file:///Users/eskape/Documents/Cursor/ЗУПХХ/OCSSUP-11539/20260925_142854_OCSSUP-11539_ARCHITECT-FORWARD-DEVELOPER-enum-gender.md)  
**Форвард code review:** [20260925_145843_OCSSUP-11539_DEVELOPER-FORWARD-CODEREVIEW-enum-gender.md](file:///Users/eskape/Documents/Cursor/ЗУПХХ/OCSSUP-11539/20260925_145843_OCSSUP-11539_DEVELOPER-FORWARD-CODEREVIEW-enum-gender.md)

---

## Изменённые файлы

| Файл | Что сделано |
|------|-------------|
| [Module.bsl](file:///Users/eskape/Documents/Cursor/ЗУПХХ/hrm_dev/CommonModules/ххИнтеграцияEDP/Ext/Module.bsl) | Новая экспортная `_enum_gender(Значение, Реверс = Ложь)` сразу после `_eNum_employee_sensitive_kinship_degree` |
| [Template.xml](file:///Users/eskape/Documents/Cursor/ЗУПХХ/hrm_dev/CommonTemplates/ххModel_edp_incoming_individual/Ext/Template.xml) | Строка `gender`: serialize `_enum_gender(Объект.Пол)`; deserialize `Объект.Пол, _enum_gender(ЗначениеСвойства, Истина)` |

Новых метаданных нет. `_enum`, `СоответствиеПеречисленийJava`, `_ЗначениеПеречисления`, другие макеты не тронуты.

Правка макета - XML табличного документа, EXTCODE в ячейках Expression неприменим (как в OCS-16485). В описании версии хранилища указать замену формул `gender` и задачу OCSSUP-11539.

## Созданные файлы задачи

| Файл | Назначение |
|------|------------|
| [connectorapi_enum_gender_selfcheck.bsl](file:///Users/eskape/Documents/Cursor/ЗУПХХ/OCSSUP-11539/connectorapi_enum_gender_selfcheck.bsl) | Unit S1–S3, D1–D3, R1, C1 |
| [partial_load_list.txt](file:///Users/eskape/Documents/Cursor/ЗУПХХ/OCSSUP-11539/partial_load_list.txt) | Listfile partial load |

---

## Код helper

```bsl
// {EXTCODE 25.09.2026 14:47:30, https://jira.hh.ru/browse/OCSSUP-11539, e.karasev@profaliance.ru
Функция _enum_gender(Значение, Реверс = Ложь) Экспорт
	
	Если НЕ Реверс Тогда
		
		СоответствиеПеречисления = Новый Соответствие;
		СоответствиеПеречисления.Вставить(Перечисления.ПолФизическогоЛица.Мужской, "MALE");
		СоответствиеПеречисления.Вставить(Перечисления.ПолФизическогоЛица.Женский, "FEMALE");
		
		Возврат СоответствиеПеречисления.Получить(Значение);
		
	ИначеЕсли ЗначениеЗаполнено(Значение) Тогда
		
		ЗначениеСтрока = ВРег(Строка(Значение));
		
		СоответствиеПеречисления = Новый Соответствие;
		СоответствиеПеречисления.Вставить(ВРег("Мужской"), Перечисления.ПолФизическогоЛица.Мужской);
		СоответствиеПеречисления.Вставить("MALE",          Перечисления.ПолФизическогоЛица.Мужской);
		СоответствиеПеречисления.Вставить(ВРег("Женский"), Перечисления.ПолФизическогоЛица.Женский);
		СоответствиеПеречисления.Вставить("FEMALE",        Перечисления.ПолФизическогоЛица.Женский);
		
		Возврат СоответствиеПеречисления.Получить(ЗначениеСтрока);
		
	КонецЕсли;
	
КонецФункции
// }EXTCODE 25.09.2026 14:47:31, https://jira.hh.ru/browse/OCSSUP-11539, e.karasev@profaliance.ru
```

---

## Самопроверка connectorapi

| Поле | Значение |
|------|----------|
| Выполнена | да (повтор после финала через Соответствие) |
| Профиль | `hhhrm_vm` (`hhhrm_31_karasev`) |
| Partial load | 25.09.2026, `vm_partial_load_config.sh --profile dev`, DESIGNER exit=0, UpdateDBCfg ok |
| Команда | `python3 …/connectorapi_1c.py --profile hhhrm_vm code-file OCSSUP-11539/connectorapi_enum_gender_selfcheck.bsl` |
| Результат | `code: 200`, `reason: ok` |
| Метрики | S1–S3 / D1–D3 / R1 / C1 = Yes; `errors_count=0`; `serialize_male=MALE`; `serialize_female=FEMALE` |

Полный serialize пакета `edp_incoming_individual` через Process_Entity в этой итерации не гонялся - unit helper + формулы макета по ТЗ. QA может дополнить пакетом.
