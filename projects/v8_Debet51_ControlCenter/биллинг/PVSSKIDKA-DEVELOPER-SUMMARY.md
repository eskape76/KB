# PVSSKIDKA — DEVELOPER-SUMMARY

**Дата:** 2026-12-05 17:53 (Europe/Moscow)  
**Роль:** developer  
**Вход (fix):** [20261205_175135_PVSSKIDKA_CODEREVIEW-FORWARD-DEVELOPER-restore-skidki-posle-fill.md](file:///Users/eskape/Documents/Cursor/v8_Debet51_ControlCenter/биллинг/20261205_175135_PVSSKIDKA_CODEREVIEW-FORWARD-DEVELOPER-restore-skidki-posle-fill.md)  
**Форвард CR (повтор):** [20261205_175359_PVSSKIDKA_DEVELOPER-FORWARD-CODEREVIEW-restore-skidki-iz-procenta.md](file:///Users/eskape/Documents/Cursor/v8_Debet51_ControlCenter/биллинг/20261205_175359_PVSSKIDKA_DEVELOPER-FORWARD-CODEREVIEW-restore-skidki-iz-procenta.md)  
**listfile:** [listfile_pvsskidka.txt](file:///Users/eskape/Documents/Cursor/v8_Debet51_ControlCenter/биллинг/listfile_pvsskidka.txt) — без ObjectModule / ФормаСписка

---

## Изменения (fix major)

1. **`ОбновитьПроектСчетаСВосстановлениемНаСервере`:** после fill восстанавливает только `Цена` и `ПроцентСкидки`; `Сумма` / `СуммаСкидки` / `Всего` — через `ПересчитатьСтрокуПроектаСчета(..., "Цена")` (из `%`, не абсолют снимка).
2. **`ПересчитатьСтрокуПроектаСчета`:** директива `&НаКлиентеНаСервереБезКонтекста` — общий путь UI и restore/sync.

Ранее (без изменений в этом прогоне): ТЧ `ПроектСчета`, контракт `discount*`, ADR-027 НДС, EPF/% шапки, MD5 `3ee5355acb619fdc851c0df85b30862a`.

Commit хранилища — **нет**.

Внескоупный dirty worktree (`ObjectModule.bsl`, `ФормаСписка`, шум `ConfigDumpInfo.xml`) в listfile PVSSKIDKA **не** входит.

## Самопроверка connectorapi

**Не выполнялась**, причина: правки (новая ТЧ + restore) ещё не загружены в ИБ КЦ — нужен admin partial + UpdateDBCfg после одобрения CR.

Локально:

- `rg '[ёЁ]'` по затронутому `Module.bsl` — «ё» только в UI-литералах
