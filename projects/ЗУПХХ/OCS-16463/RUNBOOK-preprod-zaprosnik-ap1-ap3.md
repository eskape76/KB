// OCS-16463 — препрод preprod_hhhrm.31: сверка serializer vs отчёт через Запросник
// База: srvr="1c-dev-app-03"; ref="preprod_hhhrm.31"
// Отчёт UI: ххОтчетПоПремированиюСвернутый, ОтображатьФактическиеОклады=Истина, НаДату=сегодня
// Сохранить xlsx в D:\e.karasev\ на RDP, скопировать на Mac в OCS-16463/

// === АП1 (начать здесь) ===
// 1. Запросник, вкладка запроса: zaprosnik_ap1_hh_employees_query.txt
//    Параметр &НаДату = КонецДня(ТекущаяДата()) — 29.06.2026 или актуальная дата прогона
// 2. Выполнить запрос — убедиться, что строк > 0 (работающие в ООО Хэдхантер + ХЭДХАНТЕР ТЕХНОЛОГИИ)
// 3. Консоль кода: zaprosnik_ap1_hh_serialize_vs_report.bsl — выполнить
// 4. Скопировать TSV между === TSV BEGIN === / === TSV END === в serializer_ap1_hh_preprod.tsv
// 5. Pass: e2e_plan_fail=0 и report_fail=0 (допуск 1 RUB)
// 6. Отчёт: сверить oklad_json/comp_json с колонками «Оклад»/«Компенсации» по коду сотрудника
// 7. Fail 66 (6400 vs 800): zaprosnik_ap1_hh_fail66_diagnostic_query.txt + zaprosnik_ap1_hh_fail66_diagnostic.bsl

// === АП2 (после АП1) ===
// Тот же запрос сотрудников + zaprosnik_ap2_hh_history_vs_inline.bsl (TODO)

// === АП3 (после АП1) ===
// zaprosnik_ap3_hh_positions_query.txt + zaprosnik_ap3_hh_bonuses_e2e.bsl (TODO)

// Эталон VM (для сравнения метрик): connectorapi_hh_serialize_vs_report.bsl на hhhrm_vm
// QA 29.06: report_ok=1805, report_fail=0, e2e_plan_fail=0
