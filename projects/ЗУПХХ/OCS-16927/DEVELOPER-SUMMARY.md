# OCS-16927 — DEVELOPER-SUMMARY (этап 1 + ФТ10 autocreate ПВХ)

**Jira:** https://jira.hh.ru/browse/OCS-16927  
**Дата:** 24.07.2026 (Europe/Moscow)  
**Форвард CR (ФТ10):** `OCS-16927/20260724_015917_OCS-16927_DEVELOPER-FORWARD-CODEREVIEW-pvh-autocreate.md`

---

## Итерация ФТ10 / ADR-5

`_ВладелецСвойстваГородПребывания`: find → иначе create ПВХ «Город пребывания» (`ГородПребывания`) + строка в наборе `Справочник_ФизическиеЛица`. Без набора ФЛ — запись в ЖР и пустая ссылка.

Выгрузки: `hrm_dev`, `hrm_dubai`, `hrm_coz` (только Module).

---

## Ключевой фрагмент

```bsl
Функция _ВладелецСвойстваГородПребывания()
	ИдентификаторДляФормул = "ГородПребывания";
	ВладелецПВХ = ...НайтиПоРеквизиту("ИдентификаторДляФормул", ИдентификаторДляФормул);
	Если ЗначениеЗаполнено(ВладелецПВХ) Тогда
		Возврат ВладелецПВХ;
	КонецЕсли;
	// набор Справочник_ФизическиеЛица → создать ПВХ → ТЧ ДополнительныеРеквизиты
	...
	Возврат ВладелецПВХ;
КонецФункции
```

Остальная логика vibe (global, Expression `Новый Массив`, country игнор) без изменений.

---

## Самопроверка connectorapi

**Профиль:** `hhhrm_vm`  
**Заливка:** partial Module → UpdateDBCfg OK  

```bash
env -u OFFICE_EKARASEV_PASSWORD -u CONNECTOR_HTTP_PASSWORD -u CONNECTOR_HTTP_USER \
  python3 ~/Documents/Cursor/v8_SelfStorage_Acc/scripts/connectorapi_1c.py \
    --profile hhhrm_vm --timeout 180 \
    code-file OCS-16927/connectorapi_edp_vibe_city_selfcheck.bsl
```

**Результат:** `code: 200`, `успех = true`

| Метрика | Значение |
|---------|----------|
| `кп9_пвх_отсутствует_до_create` | true |
| `кп9_пвх_создан_хелпером` | true |
| `пвх_в_наборе_фл` | true |
| `кп9_количество_пвх` | 1 |
| `кп9_идемпотентность` | true |
| CREATE/UPDATE/delete | 200 / OK / пометка |

---

## Вне scope

Individual, UI, CSV, создание набора ФЛ с нуля, правки `КэшОбъектаДесериализации` / `Process_Entity`.
