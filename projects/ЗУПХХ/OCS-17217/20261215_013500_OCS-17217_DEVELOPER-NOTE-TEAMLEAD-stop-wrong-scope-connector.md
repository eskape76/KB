# OCS-17217 — DEVELOPER → TEAMLEAD NOTE (STOP)

**От:** разработчик
**Кому:** тимлид
**Тема:** стоп по форварду архитектора `20261215_013000` — scope не учёл дельту Коннектора (BSL DIFF при совпадающих UUID) и UZ Roles/Rights D5. Жду расширенного форварда архитектора.
**Jira:** https://jira.hh.ru/browse/OCS-17217
**Чат:** `OCS-17217 developer`

## Триггер

Тимлид/владелец: архитектор проверил только состав и uuid объектов подсистем Коннектор + ххИнтеграцияEDP, **не делал diff Module.bsl**. По факту в РФ vs УЗ дельта по BSL есть минимум в:

- `CommonModules/КоннекторCore/Ext/Module.bsl` (RF 4782 / UZ 5001 строк)
- `CommonModules/КоннекторВложенныеФайлы/Ext/Module.bsl`
- `CommonModules/КоннекторСервер/Ext/Module.bsl`
- `CommonModules/КоннекторФорматBINARY|FILE|TEXT/Ext/Module.bsl`
- `WebServices/connector/Ext/Module.bsl`
- `Roles/*/Ext/Rights.xml` DIFF (D5 — имя конфы `ЗарплатаИУправлениеПерсоналомКОРПДляУзбекистана` в УЗ; в РФ as-is **нельзя**)

Значит ФТ-5 «Коннектор без правок» в ТЗ некорректен. Scope merge/порта по форварду — неполный.

## Что уже сделано на диске (`hrm_dev/`, не загружено в ИБ)

Порт 7 объектов паритета EDP (байт-в-байт из `hrm_dev_uz/`, UUID УЗ, проверено скриптом из `METADATA-PORT-TABLE-rf-from-uz.md` — 7×OK):

| # | Путь | sha1 |
|---|------|------|
| 1 | `hrm_dev/CommonModules/ххИнтеграцияEDPПовтИсп.xml` | `e99d894e2a484428fbf2ebaae3bbdbe13147b858` |
| 1 | `hrm_dev/CommonModules/ххИнтеграцияEDPПовтИсп/Ext/Module.bsl` | `f1db5cd6384fed4209812ec3562ea78379bc88cb` |
| 2 | `hrm_dev/CommonModules/ххИнтеграцияEDP_Россия.xml` | `8a41f6bdc3fad90ec3044b7fac714fc336961a05` |
| 2 | `hrm_dev/CommonModules/ххИнтеграцияEDP_Россия/Ext/Module.bsl` | `660345b84de515215477bd386b8d1c62dd3d0f40` |
| 3 | `hrm_dev/CommonModules/ххИнтеграцияEDP_Узбекистан.xml` | `9b21506d7cfdec8988a063d0aa870fe6f3f387b2` |
| 3 | `hrm_dev/CommonModules/ххИнтеграцияEDP_Узбекистан/Ext/Module.bsl` | `14dc8420184e13537b5fa595b4100b16454e15d3` |
| 4 | `hrm_dev/CommonTemplates/ххModel_edp_incoming_employee_additional_info_Россия.xml` | `49a1f99e58e30f03ece92446788d3524f9633291` |
| 4 | `hrm_dev/CommonTemplates/ххModel_edp_incoming_employee_additional_info_Россия/Ext/Template.xml` | `1867da44b37ff22cbfa20230fbced62f56f8338f` |
| 5 | `hrm_dev/CommonTemplates/ххModel_edp_incoming_employee_additional_info_Узбекистан.xml` | `8ca11b5ee6151e226818e8f172a7fba2951ebb76` |
| 5 | `hrm_dev/CommonTemplates/ххModel_edp_incoming_employee_additional_info_Узбекистан/Ext/Template.xml` | `1f2144351a2bab7473d4383af84e251dc638e615` |
| 6 | `hrm_dev/CommonTemplates/ххJSON_edp_incoming_employee_additional_info_Россия.xml` | `3642c722647b4be725d7f510f849029e85919968` |
| 6 | `hrm_dev/CommonTemplates/ххJSON_edp_incoming_employee_additional_info_Россия/Ext/Template.txt` | `0db6da048c39d418af273f623cc77a34d54565d2` |
| 7 | `hrm_dev/CommonTemplates/ххJSON_edp_incoming_employee_additional_info_Узбекистан.xml` | `acbceb755d4e3b9ae3f2de5edcd01388f41b4176` |
| 7 | `hrm_dev/CommonTemplates/ххJSON_edp_incoming_employee_additional_info_Узбекистан/Ext/Template.txt` | `12da941c31328c82d612cc2444cf98286fd5c115` |

Плюс:
- `hrm_dev/Subsystems/ххИнтеграцияEDP.xml` **заменён байт-в-байт копией УЗ** (sha1 `107a7e97c8e253f0f62a8aff3dafcfd74882912d`). UUID subsystem тот же `d567edb0-5c92-42b5-9db6-372df99d685e`, обёртка идентична, разница — только 7 строк Content (2 Model_additional_info-суффикса, 2 JSON_additional_info-суффикса, 3 CommonModule) в тех же позициях, что в УЗ. diff `MDObjectRef` после замены — пусто.

Файлы инертны: `Configuration.xml` ещё не знает про эти 7 объектов, Load в ИБ **не выполнялся**.

## Что НЕ сделано

- `hrm_dev/Configuration.xml` — **не правился**. sha1 остался baseline refresh `790788a8cee4794c0dc1e66949e6c3a120b73751`. 3 `<CommonModule>` + 4 `<CommonTemplate>` **не добавлены**.
- `hrm_dev/CommonModules/ххИнтеграцияEDP/Ext/Module.bsl` — **не правился**. sha1 baseline refresh `5b8bc92bad716ed869095e1da036a504e715e8a8` (8693 строки, 0 OCS-17217). Merge 56 EXTCODE из УЗ не начинался.
- Диффы по `КоннекторCore/КоннекторСервер/КоннекторВложенныеФайлы/КоннекторФорматBINARY|FILE|TEXT/WebServices connector/Roles Rights` — **не трогал**.
- Захват объектов в хранилище — **не делал**.
- `/LoadConfigFromFiles` + `/UpdateDBCfg` + `/CheckModules` в `hhhrm_31_karasev` — **не запускал** (owner разрешил, но сначала стоп по scope).
- Listfile для admin — **не собирал**.
- `DEVELOPER-SUMMARY.md` — **не обновлял** (ждём корректный scope).
- Форвард code review — **не пишу** (по указанию тимлида).
- LocalBase РФ / sessionStorage / правило `external remote exchange` / участники Initiative individual — **не настраивал**.
- E2E smoke РФ↔УЗ — **не запускал**.

`hrm_dev_uz/` не тронут вообще. Стейдж не тронут.

## Риск отката при расширении scope

Если архитектор решит делать Коннектор-merge в этой же волне, 7 скопированных EDP-файлов и `Subsystems/ххИнтеграцияEDP.xml` **можно оставить** — они корректны (uuid УЗ, байт-в-байт), не зависят от Коннектор-дельты. Если scope разделится на два этапа (сначала Коннектор-паритет, потом EDP-паритет) — файлы можно откатить одной командой:

```bash
cd ~/Documents/Cursor/ЗУПХХ
rm -rf hrm_dev/CommonModules/ххИнтеграцияEDPПовтИсп hrm_dev/CommonModules/ххИнтеграцияEDPПовтИсп.xml
rm -rf hrm_dev/CommonModules/ххИнтеграцияEDP_Россия hrm_dev/CommonModules/ххИнтеграцияEDP_Россия.xml
rm -rf hrm_dev/CommonModules/ххИнтеграцияEDP_Узбекистан hrm_dev/CommonModules/ххИнтеграцияEDP_Узбекистан.xml
rm -rf hrm_dev/CommonTemplates/ххModel_edp_incoming_employee_additional_info_Россия hrm_dev/CommonTemplates/ххModel_edp_incoming_employee_additional_info_Россия.xml
rm -rf hrm_dev/CommonTemplates/ххModel_edp_incoming_employee_additional_info_Узбекистан hrm_dev/CommonTemplates/ххModel_edp_incoming_employee_additional_info_Узбекистан.xml
rm -rf hrm_dev/CommonTemplates/ххJSON_edp_incoming_employee_additional_info_Россия hrm_dev/CommonTemplates/ххJSON_edp_incoming_employee_additional_info_Россия.xml
rm -rf hrm_dev/CommonTemplates/ххJSON_edp_incoming_employee_additional_info_Узбекистан hrm_dev/CommonTemplates/ххJSON_edp_incoming_employee_additional_info_Узбекистан.xml
git checkout -- hrm_dev/Subsystems/ххИнтеграцияEDP.xml   # вернуть baseline refresh (если git отслеживает)
```

Жду решения.

## Что нужно от архитектора в новом форварде

1. Расширить scope: Коннектор-модули с BSL DIFF (`КоннекторCore`, `КоннекторСервер`, `КоннекторВложенныеФайлы`, `КоннекторФормат*`) + `WebServices/connector` — merge-политика (byte-copy УЗ поверх РФ или EXTCODE-блок merge, как решим для универсального `ххИнтеграцияEDP/Module.bsl`).
2. Политика для `Roles/*/Ext/Rights.xml` D5 (имя конфы УЗ `ЗарплатаИУправлениеПерсоналомКОРПДляУзбекистана` в namespace Rights). Как чиним в РФ без потери уже данных прав.
3. Подтверждение, оставляем или откатываем 7 уже скопированных EDP-объектов и `Subsystems/ххИнтеграцияEDP.xml` (см. команду отката выше).
4. Пересобранный listfile под расширенный scope для admin-партиала.
5. При любой неоднозначности `// было:` в УЗ-копии против РФ-baseline (ХХ уехал вперёд) — merge блок разруливает архитектор, не разработчик.

## Чат разработчика

Жду форварда `OCS-17217 developer`. Больше ничего в `hrm_dev/` не меняю.
