# OCS-17075 — storage: Поступление / Списание / СчетНаОплату

Источник: ЦОЗ, `ПолучитьСтруктуруХраненияБазыДанных`, вывод `bsl_storage_pp_spisanie_raschifrovka.bsl`.

## Шапки

| 1С | SQL |
|---|---|
| ПоступлениеНаРасчетныйСчет | `_Document184` |
| СписаниеСРасчетногоСчета | `_Document211` |
| СчетНаОплатуПокупателю | `_Document215` |
| СчетНаОплатуПоставщика | `_Document13695` |

Общие поля шапки: `_IDRRef`, `_Date_Time`, `_Number`, `_Posted`, `_Marked`.

## Поступление `_Document184`

| ТЧ | SQL | Ссылка на шапку | СчетНаОплату | Тип счёта |
|---|---|---|---|---|
| РасшифровкаПлатежа | `_Document184_VT4465` | `_Document184_IDRRef` | `_Fld4482RRef` | покупателю |
| ххРасчетыСКонтрагентами | `_Document184_VT11893` | `_Document184_IDRRef` | `_Fld11895RRef` | покупателю |

## Списание `_Document211`

| ТЧ | SQL | Ссылка на шапку | СчетНаОплату | Тип счёта |
|---|---|---|---|---|
| РасшифровкаПлатежа | `_Document211_VT5518` | `_Document211_IDRRef` | `_Fld26609RRef` | поставщика |
| ххРасчетыСКонтрагентами | `_Document211_VT11897` | `_Document211_IDRRef` | `_Fld11899RRef` | покупателю |

Готовый SQL: [sql_multi_schet_pokupatelyu_by_year.sql](sql_multi_schet_pokupatelyu_by_year.sql).
