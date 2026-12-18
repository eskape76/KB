# WAVE6 — DEVELOPER-SUMMARY (шаблоны содержаний счёта)

**Дата:** 2026-09-22 01:45 (Europe/Moscow)  
**Роль:** developer  
**Вход (hotfix):** `биллинг/20260922_014308_WAVE6_QA-FORWARD-DEVELOPER-blocker-strfind-konec-ampersanda.md`  
**Форвард CR (hotfix):** `биллинг/20260922_014540_WAVE6_DEVELOPER-FORWARD-CODEREVIEW-blocker-strfind-konec-ampersanda.md`  
**Первичная реализация:** `биллинг/20260922_010358_WAVE6_DEVELOPER-FORWARD-CODEREVIEW-shablony-soderzhaniy-scheta.md`

## Hotfix blocker StrFind (2026-09-22)

В `ПроверитьШаблонСодержания`: не вызывать `СтрНайти` с начальной позицией > `СтрДлина(Текст)` — иначе исключение, когда последняя `&Имя` в конце строки (все эталоны дорожки A).

Файл: `conf_main/CommonModules/БиллингСервер/Ext/Module.bsl`

### Самопроверка connectorapi (выполнена)

| Поле | Значение |
|------|----------|
| База | `http://10.211.55.4/v8_Debet51_ControlCenter/` |
| Load | partial `CommonModules/БиллингСервер/Ext/Module.bsl` + UpdateDBCfg, exit 0 |
| edge | `ok: true`, без исключений на хвосте `&Имя` |
| k1_10 | `ok: true`, `blocker_etalon_write: false` |

Nit регистра не закрыт (желательно, вне blocker).

## Первичная реализация (кратко)

1. **РС** `ШаблоныСодержанийСчета` + формы + вкладка БП.
2. **БиллингСервер:** каталог, проверка, ADR-018/019, обрезка 1000, хук в `ЗаполнитьДляСчетов`.

Listfile: `биллинг/wave6_shablony_load_list.txt`
