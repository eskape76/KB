# Синхронизация edp_id глобальных справочников: БазаИсточник ← ХХ (препрод)

Обратный поток: сначала состав базы-источника, потом доклейка edp_id из ХХ. Одна и та же пачка скриптов для МКПАО и следующих баз.

## Порядок

1. **БазаИсточник** — запрос [01_zaprosnik_baza_istochnik_global_entities_query.txt](01_zaprosnik_baza_istochnik_global_entities_query.txt)
2. **БазаИсточник** — консоль кода [02_zaprosnik_baza_istochnik_gen_vt.bsl](02_zaprosnik_baza_istochnik_gen_vt.bsl) → скопировать `втБазаИсточник`
3. **ХХ** — вставить/выполнить `втБазаИсточник`, затем [03_zaprosnik_xx_join_edp_id_query.txt](03_zaprosnik_xx_join_edp_id_query.txt)
4. **ХХ** — консоль [04_zaprosnik_xx_gen_vtmap.bsl](04_zaprosnik_xx_gen_vtmap.bsl) → скопировать `втМеппинг`
5. **БазаИсточник** — вставить/выполнить `втМеппинг`, затем [05_zaprosnik_baza_istochnik_apply_map_query.txt](05_zaprosnik_baza_istochnik_apply_map_query.txt)
6. **БазаИсточник** — консоль [06_zaprosnik_baza_istochnik_remap_automat.bsl](06_zaprosnik_baza_istochnik_remap_automat.bsl): сначала `ТолькоОтчет = Истина`, потом `Ложь`

Ключ сопоставления: `Тип + Наименование`. В `втБазаИсточник` есть `id_1c` (UUID объекта базы-источника) для записи регистра без повторного поиска по имени.

В UNION входит `ФизическиеЛица` (`edp_outgoing_individual`). Однофамильцы уйдут в статус «дубль» и не попадут в авторемап.
