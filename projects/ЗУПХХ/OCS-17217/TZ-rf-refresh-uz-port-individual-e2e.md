# OCS-17217 — порт УЗ→РФ (Коннектор + ххИнтеграцияEDP) + E2E individual — ТЗ

Jira: https://jira.hh.ru/browse/OCS-17217
Паспорт: `knowledgebase/team/experiences/connector/STYLE-PASSPORT.md`
Связано: [ADR-coordinator-localization.md](ADR-coordinator-localization.md), [TZ-edp-uz-localization.md](TZ-edp-uz-localization.md), [METHOD-SPLIT-draft.md](METHOD-SPLIT-draft.md), форвард тимлида `20261215_012642_...TEAMLEAD-FORWARD-ARCHITECT-rf-refresh-uz-port-individual-e2e.md`.

## Назначение

Довыровнять базу РФ (`hrm_dev` / ИБ `hhhrm_31_karasev`) по подсистемам Коннектор и ххИнтеграцияEDP до уровня УЗ (`hrm_dev_uz` / ИБ `hhrm_uz_ekarasev`) с **сохранением UUID** метаданных (вариант B владельца, полный паритет), накатить настройки Kafka REST proxy / SessionStorage на РФ и провести E2E одного ФЛ РФ↔УЗ через `connectorapi` + локальный симулятор EDP.

> **Правка scope 14.12.2026 (владелец):** Коннектор **тащим из УЗ** (BSL-дельта: linux/REST патчи + D1/D2 ADR-L8). Прежняя ФТ-5 «Коннектор без правок» отменена, см. [форвард тимлида](20261215_014204_OCS-17217_TEAMLEAD-FORWARD-ARCHITECT-connector-from-uz-scope-fix.md) и [ноту разраба](20261215_013500_OCS-17217_DEVELOPER-NOTE-TEAMLEAD-stop-wrong-scope-connector.md). Rights/Roles D5 в РФ **as-is нельзя** (namespace УЗ-конфы) — Rights полностью out-of-scope этой заявки. 7 EDP-объектов и `Subsystems/ххИнтеграцияEDP.xml` на диске **оставить** (байт-в-байт УЗ, uuid УЗ, не загружены в ИБ).

## Термины

| Термин | Определение |
|--------|-------------|
| РФ | `hrm_dev/`, ИБ `hhhrm_31_karasev`, конфигурация `ЗарплатаИУправлениеПерсоналомКОРП`, профиль connectorapi `hhhrm_vm` |
| УЗ | `hrm_dev_uz/`, ИБ `hhrm_uz_ekarasev`, конфигурация `ЗарплатаИУправлениеПерсоналомКОРПДляУзбекистана` |
| 7 объектов паритета | 3 общих модуля (`ххИнтеграцияEDPПовтИсп`, `ххИнтеграцияEDP_Россия`, `ххИнтеграцияEDP_Узбекистан`) + 4 суффиксных общих макета (`ххModel`/`ххJSON` × `_Россия`/`_Узбекистан`) под `edp_incoming_employee_additional_info` |
| LocalBase | `Справочник.КоннекторГруппыУчастников` с именем `EDP.LocalBase`, параметры прокси Kafka REST + `topicsPrefix` |
| Симулятор EDP | `infra/kafka-vm/edp-simulator/` (FastAPI + Kafka + PG на Parallels VM `10.211.55.4`) |

## Контур дельты (факт refresh 14.12.2026)

Инвентаризация `hrm_dev/*` vs `hrm_dev_uz/*` по префиксам `Коннектор*` и `ххИнтеграция*`:

| Категория | В РФ есть | Нет в РФ (есть в УЗ) | UUID-конфликт |
|-----------|-----------|----------------------|---------------|
| CommonModules.Коннектор* (19 шт., uuid совпадают) | все UUID совпадают; BSL **расходится** в 6 модулях (см. ниже) | — | нет |
| CommonModules.ххИнтеграцияEDP | есть (uuid `12ea90d4-...`) | — | нет |
| CommonModules.ххИнтеграцияEDPПовтИсп | — | **да**, uuid `345797eb-a654-4e22-a828-dfef0fac20e5` | нет |
| CommonModules.ххИнтеграцияEDP_Россия | — | **да**, uuid `6a3a069a-58f6-44c3-bc13-9c1b8ad2b67a` | нет |
| CommonModules.ххИнтеграцияEDP_Узбекистан | — | **да**, uuid `ba0c2dfe-b108-4e43-9745-d3cf6ba3dec0` | нет |
| CommonTemplates `*_Россия` (Model+JSON) | — | **да**, 2 шт. (`8c2d50a6`, `ae4cbc12`) | нет |
| CommonTemplates `*_Узбекистан` (Model+JSON) | — | **да**, 2 шт. (`b55d6944`, `00fa9603`) | нет |
| Subsystem `ххИнтеграцияEDP` | есть (uuid `d567edb0-...`) | в Content УЗ дополнительно +7 MDObjectRef | один uuid (merge Content) |
| КоннекторВложенныеФайлы (имя папки NFC в УЗ / NFD в РФ) | — | **не** считаем дублем: уuid `add256ed-f89c-4ba8-b503-9f352a857fd2` одинаков в обеих базах, расхождение — только на уровне имени каталога ФС (NFC vs NFD); platform и Designer обращаются к объекту по идентификатору в XML |

Также УЗ содержит ряд объектов вне scope OCS-17217 (роли `ххДобавлениеИзмененияДополнительной...`, справочник `ххПринадлежностьКОфису`, два ИР `ххДополнительная...`, роль `ххФормированиеРегОтчетности`, расхождение uuid у двух `ххПередЗаписьюСправочника`/`ххПроведениеКадровыхДокументов`) — **в этой заявке не трогаем**, в scope только 7 объектов локализации EDP + BSL-дельта Коннектора (ниже).

### BSL-дельта Коннектор / WS (refresh 14.12.2026, факт)

| Модуль | RF→UZ строк | OCS-tags RF | OCS-tags UZ | Суть дельты УЗ | Политика переноса |
|--------|-------------|-------------|-------------|----------------|-------------------|
| `CommonModules/КоннекторCore/Ext/Module.bsl` | 4782 → 5001 | 15786, 16098, 16274, 16709, OCSSUP-8336 | +17217 | linux path-separator (28 литералов `"\"` → `ПолучитьРазделительПутиСервера()`), REST без COM (`PackagesFormat=REST`: ответ через `КоннекторJSON`, SOAP COM в `Попытка`), шаблон `_SessionLog_`, D1 (замена `Перечисления.ПакетыОбменаКомандыПроцессинга.ВыполнитьМетодВебСервиса` → `Перечисления.КоннекторКоманды.ВыполнитьМетодВнешнегоВебСервиса`) — [NOTE-linux-connector-uz.md](NOTE-linux-connector-uz.md), ADR-L8 D1 | **EXTCODE merge** УЗ→РФ: РФ-base сохраняем, УЗ-блоки OCS-17217 переносим по месту; РФ-EXTCODE других заявок **не затирать** |
| `CommonModules/КоннекторСервер/Ext/Module.bsl` | 923 → 928 | 16933 | +17217 | path-separator | **EXTCODE merge** (RF-EXTCODE OCS-16933 оставить) |
| `CommonModules/КоннекторВложенныеФайлы/Ext/Module.bsl` | 258 → 263 | — | +17217 | path-separator (учесть NFC/NFD имени папки объекта на Mac — только FS-уровень, uuid объекта `add256ed-...` одинаков) | **EXTCODE merge** УЗ→РФ (в РФ своих EXTCODE нет; blockкопия тоже валидна, оформляем единым merge-патчем из УЗ-копии) |
| `CommonModules/КоннекторФорматBINARY/Ext/Module.bsl` | 117 → 127 | — | +17217 | path-separator / SessionStorage | **EXTCODE merge** УЗ→РФ |
| `CommonModules/КоннекторФорматFILE/Ext/Module.bsl` | 332 → 342 | — | +17217 | path-separator / SessionStorage | **EXTCODE merge** УЗ→РФ |
| `CommonModules/КоннекторФорматTEXT/Ext/Module.bsl` | 167 → 182 | — | +17217 | path-separator / SessionStorage | **EXTCODE merge** УЗ→РФ |
| `WebServices/connector/Ext/Module.bsl` | 40 → 60 | — | +17217 (4 блока) | D2: `Перечисления.ххКоннекторПакетыОбменаВидыТранспорта.connector_ws_soap` → `Перечисления.КоннекторВидыТранспорта.ws_soap` в 4 функциях (`putPackage`, `getPackages`, `confirmPackages`, `getPackagesList`). Enum `ххКоннекторПакетыОбменаВидыТранспорта` **отсутствует и в РФ**, и в УЗ (эталонный дефект ХХ) | **EXTCODE merge** УЗ→РФ (4 блока) |
| `Roles/*/Ext/Rights.xml` (D5) | — | — | строка 7 header: `Configuration.ЗарплатаИУправлениеПерсоналомКОРПДляУзбекистана` | **вне scope OCS-17217**. В РФ Rights уже валидны (`Configuration.ЗарплатаИУправлениеПерсоналомКОРП`), список прав совпадает по строкам. Байт-копию из УЗ **нельзя**. Если понадобится UZ-only роль — отдельной заявкой с заменой имени конфы |

**Сверка** (факт refresh 14.12.2026): `rg -oN "OCS-?[0-9]+|OCSSUP-?[0-9]+" hrm_dev/CommonModules/Коннектор*/Ext/Module.bsl | sort -u` ↔ то же по `hrm_dev_uz/`.

**Про D1/D2:** Enums `ПакетыОбменаКомандыПроцессинга` и `ххКоннекторПакетыОбменаВидыТранспорта` отсутствуют в обеих базах (`ls hrm_dev/Enums | rg -iN "Коннектор|Пакет"` возвращает только `КоннекторВидыТранспорта`, `КоннекторКоманды`, `КоннекторМетоды`). Это дефект ХХ-эталона. Платформа 1С на статический доступ `Перечисления.<Имя>.<Значение>` до первого runtime даёт warning, но не error; на Ubuntu с `PackagesFormat=REST` без D2 WS-ветка упадёт при первом вызове SOAP-транспорта. Поэтому D1/D2 в РФ **обязательны** вместе с linux/REST-патчем (владелец 14.12.2026).

## Функциональные требования

- **ФТ-1.** Портировать из `hrm_dev_uz` в `hrm_dev` 7 объектов паритета (3 CommonModules + 4 CommonTemplates) **ровно с теми же UUID**, что в УЗ. Копирование файлов `*.xml` + `Ext/Module.bsl` или `Ext/Template.xml`/`Template.txt` подкаталогов целиком, байт-в-байт.
- **ФТ-2.** Обновить `hrm_dev/Subsystems/ххИнтеграцияEDP.xml`: добавить 7 недостающих `<xr:Item xsi:type="xr:MDObjectRef">` в `<Content>` (uuid subsystem `d567edb0-5c92-42b5-9db6-372df99d685e` не менять); позиции элементов — как в УЗ, уuid subsystem не менять.
- **ФТ-3.** Обновить `hrm_dev/Configuration.xml`: добавить 3 `<CommonModule>` и 4 `<CommonTemplate>` в соответствующие списки (имена, не uuid). Позиция — в конец соответствующего списка (DESIGNER сортировку поддерживает сам).
- **ФТ-4.** Сделать **merge** универсального модуля `hrm_dev/CommonModules/ххИнтеграцияEDP/Ext/Module.bsl`: baseline — refresh РФ от 14.12.2026 (sha1 `5b8bc92bad716ed869095e1da036a504e715e8a8`, 8693 строки). Поверх наложить 56 EXTCODE-блоков с маркером `OCS-17217` из УЗ-копии (`3f31c4697ed7732d5149ebf136a61451aafaa6e0`, 8986 строк). Правила EXTCODE / `// было:` / `// стало:` — [HH-extcode.mdc](../../../.cursor/rules/HH-extcode.mdc).
  - Не делать слепой byte-copy UZ-модуля: ХХ-эталон уже уехал вперёд на 253 строки, затирание потеряет чужие правки.
  - Критерий успеха merge: `rg -c "OCS-17217" hrm_dev/CommonModules/ххИнтеграцияEDP/Ext/Module.bsl` = 56; все EXTCODE-блоки парные (`{EXTCODE … }EXTCODE …`).
- **ФТ-5 (переписана 14.12.2026).** Портировать BSL-дельту Коннектора УЗ→РФ **по политике EXTCODE merge**, не byte-copy:
  - 6 модулей `CommonModules/Коннектор{Core,Сервер,ВложенныеФайлы,ФорматBINARY,ФорматFILE,ФорматTEXT}/Ext/Module.bsl` + `WebServices/connector/Ext/Module.bsl`.
  - Источник EXTCODE-блоков OCS-17217 — УЗ-копия (sha1 после правок — см. [NOTE-linux-connector-uz.md](NOTE-linux-connector-uz.md) таблица sha1).
  - В РФ-baseline уже есть чужие EXTCODE (OCS-15786, 16098, 16274, 16709, 16933, OCSSUP-8336 — см. таблицу выше). **Не затирать и не дублировать.**
  - Для функций в WS/connector (`putPackage`, `getPackages`, `confirmPackages`, `getPackagesList`) — 4 EXTCODE-блока D2 (`// было:` / `// стало:`), уже полностью сформированы в УЗ-копии.
  - В `КоннекторCore` обязателен блок D1 (замена `Перечисления.ПакетыОбменаКомандыПроцессинга.ВыполнитьМетодВебСервиса` на `Перечисления.КоннекторКоманды.ВыполнитьМетодВнешнегоВебСервиса` в `ДобавитьСтрокуПротоколаВПакет`, строка baseline РФ 860).
  - Если УЗ-блок `// было:` ссылается на строку, отличную от РФ-baseline (ХХ уехал вперёд независимо) — **стоп архитектору**, не угадывать (ADR-L6 п.4).
  - Критерий успеха: после merge `rg -oN "OCS-?[0-9]+|OCSSUP-?[0-9]+" hrm_dev/CommonModules/Коннектор*/Ext/Module.bsl | sort -u` = объединению тегов РФ + `OCS-17217`; парность `// {EXTCODE … OCS-17217` и `// }EXTCODE … OCS-17217`.
- **ФТ-6.** UZ Rights/Roles и прочие РФ-отсутствующие объекты УЗ (справочник `ххПринадлежностьКОфису`, ИР дополнительной информации, роли с UZ-config-specific namespace) — **не переносить**: в УЗ `Ext/Rights.xml` ссылается на имя конфигурации `ЗарплатаИУправлениеПерсоналомКОРПДляУзбекистана`, что в РФ сломает Rights. **D5 as-is в РФ запрещено** (владелец 14.12.2026). В текущей заявке Rights/Roles в РФ не создаются и не правятся — ничего делать не надо.
- **ФТ-7.** После Load + UpdateDBCfg + CheckModules настроить в РФ:
  - `Справочник.КоннекторГруппыУчастников` группа `EDP.LocalBase` — параметры: `proxyHost=10.211.55.4:8082`, `proxySSL=false`, `proxyAuth=basic`, `proxyLogin=edp.rest`, `proxyPassword=<из secrets>`, `topicsPrefix=edp.` (аналог `infra/kafka-vm/uz_set_local_proxy.bsl`, адаптированный под РФ-профиль).
  - Правило `external remote exchange` (участник, которого использует connectorapi): `SessionStorage=/tmp/connector/hhhrm_31_karasev/sessionStorage`, `AllowLog=File`, `PackagesFormat=REST` (если не стоит — добавить).
  - Участник / правило для `individual` исходящий и входящий: аналогично УЗ (Инициативы `edp_incoming_individual` / `edp_outgoing_individual`, формат REST, Kafka REST proxy через LocalBase).
- **ФТ-8.** Провести E2E одного физлица (ФЛ-эталон согласует владелец; по умолчанию — тот же `Астапенко` / `Гюллу`, с которыми уже гонялся UZ prev-run): РФ→УЗ (`produce` в topic `edp.edp_incoming_individual`, симулятор ждёт, УЗ `consume` + processPackages — ждём появления ФЛ в УЗ) и УЗ→РФ (новое ФЛ в УЗ → `produce` в `edp.edp_incoming_individual` → РФ `consume` → processPackages → новая строка в `hrm_dev` РФ, запись в `РегистрСведений.ххИдентификаторыEDP`).
- **ФТ-9.** Подтверждение паритета после Load: `SELECT имя, uuid` по 7 объектам из `hhhrm_31_karasev` через `connectorapi code-file` совпадает с таблицей выше.
- **ФТ-10.** После merge Коннектора: `connectorapi code-file` smoke на Ubuntu VM — путь к `sessionStorage` строится через `ПолучитьРазделительПутиСервера()` (возвращает `/`), файл `_SessionLog_<uuid>.txt` создаётся без обратных слэшей; `putPackage` REST (SOAP-транспорт `ws_soap` **не** нужен) не создаёт COM `msxml2.domdocument` и возвращает `code 200` (аналог УЗ-smoke, [NOTE-linux-connector-uz.md](NOTE-linux-connector-uz.md) п.«Самопроверка»).
- **ФТ-11.** `Configuration.xml` обновлён: новые 3 `<CommonModule>` и 4 `<CommonTemplate>` внесены в соответствующие списки (ФТ-3); правок Коннектор-модулей в `Configuration.xml` **не требуется** (имена уже есть, uuid/состав не меняются).

## Нефункциональные требования

- **НФТ-1.** Load в `hhhrm_31_karasev` + UpdateDBCfg в режиме `-Dynamic -Server` без простоя; CheckModules — exit 0 или только уже известные warning'и УЗ-копии (сравнить с `log_checkmodules.txt`).
- **НФТ-2.** Никаких коммитов в хранилище 1С (владелец явно: до его команды — нет).
- **НФТ-3.** Никаких правок стейдж-ИБ / `*_stage/` — стейдж забыт.
- **НФТ-4.** Никаких правок в `hrm_dev_uz/` (read-only источник uuid/кода), **кроме** случая, если DESIGNER при Load в РФ потребует обязательной корректировки в УЗ (сценарий мало вероятен — объекты уже в УЗ); тогда — стоп владельцу.
- **НФТ-5.** VPN AnyConnect включён для Jira; VM Parallels `10.211.55.4` доступна для connectorapi + симулятор (Kafka REST, PG) — иначе E2E не стартует.

## Ограничения и допущения

- ADR-L6 (контролируемый форк УЗ, back-merge отдельной заявкой) по решению владельца от 14.12.2026 **снят для 7 объектов метаданных EDP + BSL-дельты Коннектора/WS**. Для `ххИнтеграцияEDP/Module.bsl` и Коннектор-модулей — merge-патч EXTCODE поверх свежего ХХ-эталона РФ, не byte-copy. Back-merge РФ→ХХ-upstream (если таковой инициируется HR-платформенной командой ХХ) выполняется отдельной заявкой: все перенесённые EXTCODE-блоки OCS-17217 остаются найдаемыми `rg -l "OCS-17217"`.
- ADR-L2 (детект локали по полному `Метаданные.Имя`, самоописание модулей через `ИменаКонфигураций`) и ADR-L9 (контракт локалей) **не меняются** — те же модули УЗ-копии встают в РФ и работают: в УЗ они опирались на две допустимые конфигурации, в РФ `Метаданные.Имя = ЗарплатаИУправлениеПерсоналомКОРП` → ветка `_Россия`, никаких правок кода локалей не требуется.
- ADR-L8 (дефекты эталона Коннектора D1/D2) **применяется и в РФ**: Enums `ПакетыОбменаКомандыПроцессинга` и `ххКоннекторПакетыОбменаВидыТранспорта` отсутствуют в метаданных РФ → корректные Enums `КоннекторКоманды.ВыполнитьМетодВнешнегоВебСервиса` / `КоннекторВидыТранспорта.ws_soap` обязательны. Прежняя формулировка ADR-L8 «чиним только в УЗ-копии» локально ослаблена решением владельца от 14.12.2026 (зафиксировано в ТЗ, в ADR изменений нет — remain back-mergable).
- Linux/REST-дельта Коннектора (разделитель пути POSIX, REST без COM, `PackagesFormat=REST`, SessionStorage) **обязательна в РФ** для работы на Ubuntu VM `10.211.55.4` с Kafka REST proxy. Без неё `putPackage`/`getPackages` на Linux падают либо на COM `msxml2`, либо на литерал `"\"` в путях.
- UZ-only объекты вне 7 перечисленных (`ххПринадлежностьКОфису`, UZ-ИР, UZ-роли) — остаются в УЗ, в РФ не тянутся. Roles/Rights в РФ **не создаём и не редактируем** (byte-copy УЗ `Rights.xml` сломает namespace конфигурации; диффы прав по существу идентичны).
- Suffix additional_info требует `Fallback на общий макет без суффикса не делать` (ADR-L4-E2): в РФ после порта базовый общий макет `ххModel_edp_incoming_employee_additional_info` **остаётся** как источник копий; универсальная логика резолва суффикса в `ххИнтеграцияEDP.ИмяМоделиДанныхСУчетомЛокализации` войдёт в РФ вместе с merge Module.bsl.
- Для E2E достаточно одного ФЛ; массовый прогон / история — вне scope.

## Критерии приёмки

1. **AC-01 (инвентаризация):** `rg -l "CommonModule.ххИнтеграцияEDPПовтИсп" hrm_dev/Configuration.xml hrm_dev/Subsystems/ххИнтеграцияEDP.xml` возвращает оба файла после правок.
2. **AC-02 (UUID паритет):** скрипт сверки uuid (bundled в `scripts/` или inline python) печатает 7 строк `==` для каждого из 7 новых объектов между `hrm_dev` и `hrm_dev_uz`.
3. **AC-03 (merge):** `rg -c "OCS-17217" hrm_dev/CommonModules/ххИнтеграцияEDP/Ext/Module.bsl` = **56** (как в УЗ); `rg -c "// {EXTCODE"` и `rg -c "// }EXTCODE"` равны и парные.
4. **AC-04 (Load):** `DESIGNER /S ubuntu\hhhrm_31_karasev /LoadConfigFromFiles hrm_dev /UpdateDBCfg -Dynamic -Server`, затем `/CheckModules -AllExtensions` — exit 0 (или только baseline warning'и). Логи — в `OCS-17217/ocs17217_rf_port_*.log`.
5. **AC-05 (детект локали в РФ):** `connectorapi code-file` возвращает `ххИнтеграцияEDPПовтИсп.ИмяМодуляЛокализации("Произвольный") = "ххИнтеграцияEDP_Россия"`; `…ТаблицаЛокализаций()` содержит обе конфигурации.
6. **AC-06 (session storage):** после обновления правила `external remote exchange` файлы пакетов складываются в `/tmp/connector/hhhrm_31_karasev/sessionStorage/Ok/yyyy/mm/dd/`.
7. **AC-07 (LocalBase):** `code-file` возвращает параметры группы `EDP.LocalBase` (`proxyHost=10.211.55.4:8082`, `topicsPrefix=edp.`); при повторном запуске скрипта — ответ `already pointed`, без изменения.
8. **AC-08 (E2E РФ→УЗ):** РФ `produce` individual (one ФЛ) в `edp.edp_incoming_individual` → `peek-simulator-db.sh` показывает пакет → УЗ `consume + processPackages` создаёт/обновляет ФЛ в УЗ; запись в `ИР.ххИдентификаторыEDP` УЗ по uuid из пакета.
9. **AC-09 (E2E УЗ→РФ):** УЗ `produce` individual → РФ `consume + processPackages` → ФЛ в РФ создано/обновлено; запись в `ИР.ххИдентификаторыEDP` РФ по тому же uuid.
10. **AC-10 (идемпотентность):** повторный прогон тех же пакетов не создаёт дублей.
11. **AC-11 (Коннектор merge):** `rg -oN "OCS-?[0-9]+|OCSSUP-?[0-9]+" hrm_dev/CommonModules/Коннектор{Core,Сервер,ВложенныеФайлы,ФорматBINARY,ФорматFILE,ФорматTEXT}/Ext/Module.bsl hrm_dev/WebServices/connector/Ext/Module.bsl | sort -u` содержит объединение тегов РФ (OCS-15786, 16098, 16274, 16709, 16933, OCSSUP-8336) и `OCS-17217`; парность `// {EXTCODE … OCS-17217` и `// }EXTCODE … OCS-17217` в каждом модуле.
12. **AC-12 (D1/D2 Enums):** `rg -nN "Перечисления\.(ПакетыОбменаКомандыПроцессинга|ххКоннекторПакетыОбменаВидыТранспорта)\." hrm_dev/CommonModules/Коннектор* hrm_dev/WebServices/connector 2>/dev/null` — пусто (все вхождения в активных строках заменены; остатки допустимы только внутри `// было:` комментариев).
13. **AC-13 (Rights не тронуты):** `git status hrm_dev/Roles/` — чисто (или нет diff vs baseline refresh). Никаких новых файлов `Roles/`/`Ext/Rights.xml` в РФ не создано.

## Открытые вопросы (владельцу)

- [ ] **О-1.** Эталонный ФЛ для E2E (имя/табельный/EDP uuid). Если не указан — берём тот же, что в UZ-прогоне ранее (`Астапенко` или `Гюллу`).
- [ ] **О-2.** Пароль `proxyPassword` для LocalBase РФ. В UZ-скрипте захардкожен `fb8Q5rVcVdjZv9MK` — применим ли он для РФ? Если нет — выдать secret.
- [ ] **О-3.** После успешного E2E — `commit` в хранилище ЗУП ХХ (владелец ранее запрещал до команды). Подтверждение требуется отдельно.
- [ ] **О-4.** Scope back-merge оставшейся УЗ-дельты (UZ Rights, `ххПринадлежностьКОфису`, UZ-роли) — отдельной заявкой или в этой? По умолчанию — отдельной, в OCS-17217 не затягиваем.
