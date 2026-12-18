# OCS-17363 — DEVELOPER SUMMARY (rev.4)

**Jira:** https://jira.hh.ru/browse/OCS-17363
**Supersede:** OCS-17053 rev.3 (папка `_Закрытые` как источник `is_closed`)
**Дата:** 11.12.2026 16:20 (Europe/Moscow)
**Роль:** разработчик
**Вход:** `OCS-17363/20261211_161430_OCS-17363_ARCHITECT-FORWARD-DEVELOPER-is-closed-flag.md`, ТЗ/ARCH/ADR-3 рядом

---

## Что сделано

1. `hrm_dev/CommonTemplates/ххModel_edp_incoming_structure/Ext/Template.xml`, row index 40 (`management_units.is_closed`):
   - `<f>6` (Expression): `_СтруктураПредприятияЗакрыто(Объект, Кэш)` → `_ДРеквизит(Объект.Ссылка.ПолучитьОбъект(), "СтруктураПредприятия_Закрыто") = Истина`.
   - `<f>7` (Params/reverse): пусто → `, ?(ЗначениеСвойства = Истина, _ДРеквизитУстановить(Объект, "СтруктураПредприятия_Закрыто", Истина, Кэш), Неопределено)`.
   - Соседние строки (`is_delete` index 39, `event_type` index 41, `start_date`, `end_date`) не тронуты.
   - В XML-макете BSL-комментарии не работают; действие зафиксировано здесь и будет отражено в комментарии коммита хранилища.

2. `hrm_dev/CommonModules/ххИнтеграцияEDP/Ext/Module.bsl`:
   - Удалена функция `_СтруктураПредприятияЗакрыто` целиком (строки ~3971–3998) вместе с её внешним блоком EXTCODE OCS-17053 (28.10.2026) и вложенным EXTCODE OCS-17053 (12.11.2026).
   - Удаление обёрнуто новым EXTCODE OCS-17363 (11.12.2026 16:20:00 → 16:20:01): `// было:` — старое тело целиком закомментировано, `// стало:` — пусто.
   - Других вызовов `_СтруктураПредприятияЗакрыто` в `hrm_dev` нет (проверено `rg`); оставшееся единственное вхождение — в строках `// было:` нового EXTCODE.

## Нормализация boolean (ADR-3)

| Направление | Вход | Результат |
|-------------|------|-----------|
| serialize | ПВХ Истина | `true` |
| serialize | ПВХ Ложь / нет строки / `Неопределено` | `false` |
| reverse | `true` / Булево Истина | ПВХ = Истина (`_ДРеквизитУстановить`) |
| reverse | `false` | ПВХ не трогаем |
| reverse | `null` | ПВХ не трогаем |
| reverse | ключ отсутствует | ПВХ не трогаем |

Set-only reverse реализован тернарником: побочный эффект `_ДРеквизитУстановить` вычисляется только по ветке `ЗначениеСвойства = Истина`; в остальных ветках — `Неопределено`.

## Изменённые / созданные файлы

- `hrm_dev/CommonTemplates/ххModel_edp_incoming_structure/Ext/Template.xml` — правка row 40.
- `hrm_dev/CommonModules/ххИнтеграцияEDP/Ext/Module.bsl` — удаление `_СтруктураПредприятияЗакрыто` под EXTCODE OCS-17363.
- `OCS-17363/listfile_partial_load_ocs17363.txt` — listfile для `/LoadConfigFromFiles -partial -listfile`.
- `OCS-17363/connectorapi_selfcheck_is_closed.bsl` — selfcheck ADR-3 (артефакт для препрода владельца на Windows).
- `OCS-17363/DEVELOPER-SUMMARY.md` — этот файл.

## Партиал-апдейт (команды)

Эталон команд — `OCS-17053/RUNBOOK-перевыгрузка-management-units.md`. Для OCS-17363 listfile — `OCS-17363/listfile_partial_load_ocs17363.txt`:

```
CommonModules/ххИнтеграцияEDP.xml
CommonModules/ххИнтеграцияEDP/Ext/Module.bsl
CommonTemplates/ххModel_edp_incoming_structure.xml
CommonTemplates/ххModel_edp_incoming_structure/Ext/Template.xml
```

На препроде Windows после выгрузки:

```
1cv8 DESIGNER /S<srv>\<ib> /N<usr> /P<pwd> /LoadConfigFromFiles "<dump_dir>" -partial -listfile "OCS-17363/listfile_partial_load_ocs17363.txt" /UpdateDBCfg
```

Синтаксический контроль — опционально `/CheckModules` по тем же модулям.

## Самопроверка connectorapi

**Не выполнялась.** Причина: владелец явно снял требование прогона на ЗУПХХ Ubuntu в этом круге; приёмка на препроде Windows. Selfcheck `OCS-17363/connectorapi_selfcheck_is_closed.bsl` оставлен как артефакт — при желании прогоняется из `v8_SelfStorage_Acc/scripts/connectorapi_1c.py --profile hhhrm_vm code-file OCS-17363/connectorapi_selfcheck_is_closed.bsl` (нужен VPN и загруженная конфигурация).

Критерии приёмки, которые проверяет selfcheck:
- `pvh_found` — ПВХ `СтруктураПредприятия_Закрыто` существует;
- `helper_absent_in_expression` — Expression больше не зовёт `_СтруктураПредприятияЗакрыто`;
- `model_expression_inline` — Expression содержит inline `_ДРеквизит` и имя ПВХ;
- `model_params_set_only_true` — Params содержит `_ДРеквизитУстановить` + тернарник `ЗначениеСвойства = Истина` + `Неопределено`;
- `serialize_true` — ПВХ Истина → `is_closed = true`;
- `serialize_false_no_folder` — ПВХ Ложь или без строки ПВХ → `is_closed = false`;
- `regression_is_delete / start_date / end_date` — соседние поля неизменны.

Кейсы reverse (round-trip `_ДРеквизитУстановить` на приёмнике, `reverse_noop_false / null / missing_key`) в selfcheck не инкапсулированы (они требуют реального исполнения правила `edp_outgoing_structure` или ручного вызова `_ДРеквизитУстановить` по сценарию) — проверяются владельцем на препроде Windows по критериям приёмки 4–6 ТЗ.

## Чеклист разработчика

- [x] Задача и промпт для роли разработчик.
- [x] Запросы 1.7 (в selfcheck).
- [x] EXTCODE OCS-17363: `{EXTCODE … email` / `}EXTCODE … email`, без `}` после email; при удалении — `// было:` (старое тело целиком закомментировано) / `// стало:` (пусто).
- [x] Паттерн Params с ведущей запятой соблюдён (как у `СтруктураПредприятияРуководительФизическоеЛицо`).
- [x] Публичный API не расширялся; новых `Выполнить()`, COM, динамики нет; `Неопределено` вместо `null`.
- [x] Идентификаторы без «ё» (`rg '[ёЁ]'` по затронутым файлам — совпадения только в русском тексте комментариев `// было:` / `// стало:`, не в именах процедур, переменных, полей СКД, Expression).
- [x] Нет дубля существующих объектов / реквизитов. ПВХ `СтруктураПредприятия_Закрыто` уже есть (OCS-17053 rev.1), повторно не создаём.
- [x] Папка `_Закрытые` не удалена; Linux-коннектор не тронут.
- [x] Форвард code review создан (см. ниже).

## Что НЕ делал (по постановке)

- Не менял Linux-сборку коннектора.
- Не удалял папку `_Закрытые` и ПВХ `СтруктураПредприятия_Закрыто`.
- Не трогал `_ИзвлечьУправленческиеПодразделения` и контракты `edp_incoming_structure` / `edp_outgoing_structure`.
- Q2 (миграция), Q3 (Руководитель-ФЛ), Q4 (UI-скрытие) — вне scope круга.
- Прогон connectorapi на ЗУПХХ Ubuntu не делал (ограничение владельца).

## Маршрутизация дальше

developer → codereview → приёмка владельцем на препроде Windows → teamlead. QA ЗУПХХ Ubuntu и admin — по явному запросу.

## Форвард code review

`OCS-17363/20261211_162030_OCS-17363_DEVELOPER-FORWARD-CODEREVIEW-is-closed-flag.md`
