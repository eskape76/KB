# OCS-17053 — runbook перевыгрузки `management_units` после миграции ПВХ

**Jira:** https://jira.hh.ru/browse/OCS-17053  
**Цель:** у затронутых миграцией управленческих подразделений в исходящем `edp_incoming_structure` ушёл актуальный `is_closed`.

Новый Initiative-ключ / команду Коннектора не вводить. Использовать штатный serialize / существующую initiative produce as-is.

---

## 0. Предусловия

1. ПВХ создан постобработчиком: импорт макета `КоннекторНастройкиEDP_PostProcessor_OCS17053` (правило `EDP.PostProcessor.OCS-17053`) либо one-shot `connectorapi_create_struktura_zakryto_pvh.bsl` / `connectorapi_create_postprocessor_ocs17053_rule.bsl`. См. [publikaciya-post-shagi.md](file:///Users/eskape/Documents/Cursor/ЗУПХХ/OCS-17053/publikaciya-post-shagi.md).
2. Конфиг с Model (inline `_ДРеквизит` / `_ДРеквизитУстановить`) + JSON загружен в целевую ИБ (partial load, listfile `listfile_partial_load_ocs17053.txt`).
3. Миграция выполнена: `zaprosnik_migrate_struktura_zakryto.q1c` + `.bsl` или `connectorapi_migrate_struktura_zakryto.bsl`.
4. Список затронутых UUID: строки `установлено` / `уже_истина` из CSV миграции (колонка UUID).

---

## 1. Получить список затронутых ссылок

Запросник / connectorapi:

```
выбрать

	Ссылка как Ссылка
	, Наименование

из Справочник.СтруктураПредприятия

где
	ДатаРасформирования <> датавремя(1, 1, 1)
```

После миграции все эти элементы должны иметь ПВХ = Истина. Сохранить UUID для контроля.

---

## 2. Перевыгрузка на целевой базе

Вариант A (предпочтительно на VM/dev): штатная initiative / регламент пакета `edp_incoming_structure` as-is контура (как обычно гоняют structure). Отдельный ключ не нужен.

Вариант B (точечная проверка одного UUID):

```bash
python3 ~/Documents/Cursor/v8_SelfStorage_Acc/scripts/connectorapi_1c.py \
  --profile hhhrm_vm code-file OCS-17053/connectorapi_selfcheck_is_closed.bsl
```

Selfcheck rev.3: `is_closed` через `_СтруктураПредприятияЗакрыто` / `ПринадлежитЭлементу` папки `_Закрытые` (тихая опция `closedFolderName` в Кэш), регрессия `is_delete` / `start_date` / `end_date`. ПВХ в Model не используется.

Вариант C (ручной serialize в executeCode): `ххИнтеграцияEDP.СериализоватьОбъектПоМоделиДанных("edp_incoming_structure", Объект, Кэш, "management_units")` по ссылке из списка.

---

## 3. Критерий готовности шага

У каждого UUID из миграции в JSON `management_units` есть `"is_closed": true`.  
У элементов без даты (StimulIT-класс) миграция не трогала; `is_closed` остаётся `false`, если ПВХ не выставлен вручную.
