# OCS-17217 — таблица метаданных на порт УЗ→РФ

Источник (read-only): `hrm_dev_uz/`. Приёмник (writable): `hrm_dev/`. UUID — **из УЗ**, не менять.

## 1. Объекты метаданных (создать в РФ)

| # | Тип | Имя | UUID (УЗ) | Файлы для копирования |
|---|-----|-----|-----------|-----------------------|
| 1 | CommonModule | `ххИнтеграцияEDPПовтИсп` | `345797eb-a654-4e22-a828-dfef0fac20e5` | `CommonModules/ххИнтеграцияEDPПовтИсп.xml` + `CommonModules/ххИнтеграцияEDPПовтИсп/Ext/Module.bsl` |
| 2 | CommonModule | `ххИнтеграцияEDP_Россия` | `6a3a069a-58f6-44c3-bc13-9c1b8ad2b67a` | `CommonModules/ххИнтеграцияEDP_Россия.xml` + `…/Ext/Module.bsl` |
| 3 | CommonModule | `ххИнтеграцияEDP_Узбекистан` | `ba0c2dfe-b108-4e43-9745-d3cf6ba3dec0` | `CommonModules/ххИнтеграцияEDP_Узбекистан.xml` + `…/Ext/Module.bsl` |
| 4 | CommonTemplate | `ххModel_edp_incoming_employee_additional_info_Россия` | `8c2d50a6-b2eb-4a69-8162-472741715593` | `CommonTemplates/ххModel_edp_incoming_employee_additional_info_Россия.xml` + `…/Ext/Template.xml` |
| 5 | CommonTemplate | `ххModel_edp_incoming_employee_additional_info_Узбекистан` | `b55d6944-c9f9-4b66-bb61-5d530f2920b9` | аналогично (`.xml` + `Ext/Template.xml`) |
| 6 | CommonTemplate | `ххJSON_edp_incoming_employee_additional_info_Россия` | `ae4cbc12-3113-4bcb-9742-b3b0b8daba3a` | `.xml` + `Ext/Template.txt` |
| 7 | CommonTemplate | `ххJSON_edp_incoming_employee_additional_info_Узбекистан` | `00fa9603-51ce-443e-8f04-767385b0a564` | `.xml` + `Ext/Template.txt` |

**Копирование:** `cp -a` всего каталога объекта + одноимённого `.xml` рядом с ним. Байт-в-байт. Переносы строк, BOM UTF-8 и структуру каталогов сохранить.

## 2. Объекты метаданных (изменить в РФ)

| # | Файл РФ | Что менять | UUID объекта |
|---|---------|------------|--------------|
| A | `hrm_dev/Subsystems/ххИнтеграцияEDP.xml` | добавить в `<Content>` 7 `<xr:Item xsi:type="xr:MDObjectRef">`: `CommonTemplate.ххModel_edp_incoming_employee_additional_info_Россия`, `…_Узбекистан`, `CommonTemplate.ххJSON_edp_incoming_employee_additional_info_Россия`, `…_Узбекистан`, `CommonModule.ххИнтеграцияEDPПовтИсп`, `CommonModule.ххИнтеграцияEDP_Россия`, `CommonModule.ххИнтеграцияEDP_Узбекистан`. UUID subsystem **не трогать** (`d567edb0-5c92-42b5-9db6-372df99d685e`). Порядок — как в УЗ (конкретно: Model-суффиксы сразу за `ххModel_edp_incoming_employee_additional_info`, JSON-суффиксы — за `ххJSON_edp_incoming_employee_additional_info`, три модуля — в самый конец списка). | `d567edb0-5c92-42b5-9db6-372df99d685e` |
| B | `hrm_dev/Configuration.xml` | в блоке `<CommonModules>` добавить `<CommonModule>ххИнтеграцияEDPПовтИсп</CommonModule>`, `<CommonModule>ххИнтеграцияEDP_Россия</CommonModule>`, `<CommonModule>ххИнтеграцияEDP_Узбекистан</CommonModule>` (в алфавитной группе рядом с `ххИнтеграцияEDP`); в блоке `<CommonTemplates>` — 4 новых `<CommonTemplate>…</CommonTemplate>` рядом с `ххModel_edp_incoming_employee_additional_info` и `ххJSON_edp_incoming_employee_additional_info`. | — |
| C | `hrm_dev/CommonModules/ххИнтеграцияEDP/Ext/Module.bsl` | **merge** (не byte-copy): baseline = refresh РФ от 14.12.2026 (sha1 `5b8bc92bad716ed869095e1da036a504e715e8a8`, 8693 строки). Поверх наложить 56 EXTCODE-блоков OCS-17217 из УЗ-копии (sha1 `3f31c4697ed7732d5149ebf136a61451aafaa6e0`, 8986 строк). Формат EXTCODE / `// было:` / `// стало:` — [HH-extcode.mdc](../../../.cursor/rules/HH-extcode.mdc). | `12ea90d4-f911-4e8d-9314-5543a09c0913` |

## 2bis. BSL-дельта Коннектор / WS (EXTCODE merge УЗ → РФ)

Политика: **EXTCODE merge**, не byte-copy. UUID объектов совпадают (см. ADR-L8). Источник правок — УЗ-копия после [NOTE-linux-connector-uz.md](NOTE-linux-connector-uz.md) (все изменения уже оформлены там как `// {EXTCODE … OCS-17217` + `// было:` / `// стало:`). РФ-EXTCODE других заявок **не затирать и не дублировать**.

| # | Файл РФ | Что переносим из УЗ | РФ-EXTCODE other-task | Суть |
|---|---------|---------------------|-----------------------|------|
| K1 | `hrm_dev/CommonModules/КоннекторCore/Ext/Module.bsl` | все EXTCODE-блоки OCS-17217 из `hrm_dev_uz/.../КоннекторCore/Ext/Module.bsl` | OCS-15786, 16098, 16274, 16709, OCSSUP-8336 — **оставить как есть** | 28 замен `"\"` на `ПолучитьРазделительПутиСервера()` (getPackages / getPackagesList / confirmPackages / `ПоместитьФайлВХранилище` / `ПолучитьПутьКФайлуВХранилище` / `putPackage` / UNC-ветка / `УстановитьФайлПротокола` шаблон `_SessionLog_`); REST-ветка `ПолучитьXMLСтруктурыОтвета` (ответ через `КоннекторJSON`, COM `msxml2` в `Попытка`); `putPackage` REST без COM; `ПоместитьОтветВХранилище` из актуального `ОтветREST`; `СформироватьОтветМетода` — `СоздатьXML` вместо `.xml` у Неопределено; **D1** в `ДобавитьСтрокуПротоколаВПакет` (RF baseline строка 860, `Перечисления.ПакетыОбменаКомандыПроцессинга.ВыполнитьМетодВебСервиса` → `Перечисления.КоннекторКоманды.ВыполнитьМетодВнешнегоВебСервиса`) |
| K2 | `hrm_dev/CommonModules/КоннекторСервер/Ext/Module.bsl` | все EXTCODE-блоки OCS-17217 | OCS-16933 — **оставить** | path-separator |
| K3 | `hrm_dev/CommonModules/КоннекторВложенныеФайлы/Ext/Module.bsl` | все EXTCODE-блоки OCS-17217 | нет | path-separator; FS-имя папки РФ сейчас NFD, УЗ NFC — на уровне `Ext/Module.bsl` разницы нет (DESIGNER адресует объект по uuid в `.xml`); Finder-копирование оставит NFD, допустимо |
| K4 | `hrm_dev/CommonModules/КоннекторФорматBINARY/Ext/Module.bsl` | все EXTCODE-блоки OCS-17217 | нет | path-separator / SessionStorage |
| K5 | `hrm_dev/CommonModules/КоннекторФорматFILE/Ext/Module.bsl` | все EXTCODE-блоки OCS-17217 | нет | path-separator / SessionStorage |
| K6 | `hrm_dev/CommonModules/КоннекторФорматTEXT/Ext/Module.bsl` | все EXTCODE-блоки OCS-17217 | нет | path-separator / SessionStorage |
| W1 | `hrm_dev/WebServices/connector/Ext/Module.bsl` | 4 блока EXTCODE OCS-17217 (**D2**) | OCS-10211 (комментарии, без EXTCODE) — оставить | 4 функции (`putPackage`, `getPackages`, `confirmPackages`, `getPackagesList`): `Перечисления.ххКоннекторПакетыОбменаВидыТранспорта.connector_ws_soap` → `Перечисления.КоннекторВидыТранспорта.ws_soap` (Enum `ххКоннекторПакетыОбменаВидыТранспорта` отсутствует в РФ и в УЗ — дефект ХХ-эталона) |

**Процедура merge (пошагово, разработчику):**
1. Открыть файл РФ as-is (НЕ затирать).
2. Из УЗ-копии взять каждый блок `// {EXTCODE … OCS-17217 … // }EXTCODE … OCS-17217`; найти его якорь (имя процедуры/функции + сосед код до/после блока).
3. Вставить блок в соответствующее место файла РФ.
4. Таймштамп в EXTCODE обновить на момент merge (Europe/Moscow, формат `д.ММ.гггг ЧЧ:мм:сс`). Email автора менять **нельзя** — остаётся `e.karasev@profaliance.ru`.
5. Если `// было:` в блоке УЗ ссылается на строку, которой в РФ-baseline нет / она отличается (ХХ ушёл вперёд) — **стоп архитектору**, не угадывать (ADR-L6 п.4).

**Запрещено:**
- byte-copy УЗ-файла поверх РФ (затрёт РФ-EXTCODE других заявок);
- менять формат EXTCODE-маркера (строго `// {EXTCODE <дата MSK>, https://jira.hh.ru/browse/OCS-17217, e.karasev@profaliance.ru` без `}` на конце, [HH-extcode.mdc](../../../.cursor/rules/HH-extcode.mdc));
- вводить новые `Выполнить()` / `Вычислить(...)` или COM без ADR (паспорт Коннектора, п.4.3).

**Проверка после merge (5 команд):**

```bash
cd ~/Documents/Cursor/ЗУПХХ

# 1. парность и присутствие OCS-17217 в каждом модуле
for m in КоннекторCore КоннекторСервер КоннекторВложенныеФайлы КоннекторФорматBINARY КоннекторФорматFILE КоннекторФорматTEXT; do
  echo -n "$m "; rg -c "// \{EXTCODE.*OCS-17217" "hrm_dev/CommonModules/$m/Ext/Module.bsl"; \
  echo -n "$m closing "; rg -c "// \}EXTCODE.*OCS-17217" "hrm_dev/CommonModules/$m/Ext/Module.bsl"
done
rg -c "// \{EXTCODE.*OCS-17217" hrm_dev/WebServices/connector/Ext/Module.bsl   # ожидание: 4
rg -c "// \}EXTCODE.*OCS-17217" hrm_dev/WebServices/connector/Ext/Module.bsl   # ожидание: 4

# 2. РФ-EXTCODE других заявок не потеряны
rg -oN "OCS-?[0-9]+|OCSSUP-?[0-9]+" hrm_dev/CommonModules/Коннектор{Core,Сервер,ВложенныеФайлы,ФорматBINARY,ФорматFILE,ФорматTEXT}/Ext/Module.bsl hrm_dev/WebServices/connector/Ext/Module.bsl | sort -u

# 3. D1/D2 битые Enums удалены из активного кода
rg -nN 'Перечисления\.(ПакетыОбменаКомандыПроцессинга|ххКоннекторПакетыОбменаВидыТранспорта)\.' hrm_dev/CommonModules/Коннектор* hrm_dev/WebServices/connector 2>/dev/null | rg -vN "// (было|стало):|// (\{|\})EXTCODE"
# ожидание: пусто

# 4. path-separator — не осталось литералов "\" в активных строках Коннектор-модулей linux-scope
rg -nN '"\\\\"' hrm_dev/CommonModules/Коннектор{Core,Сервер,ВложенныеФайлы,ФорматBINARY,ФорматFILE,ФорматTEXT}/Ext/Module.bsl | rg -vN "// (было|стало)"
# ожидание: только фактические remnants в коде, не связанном с file-path (регулярки / COM / escape)

# 5. UUID Коннектор-модулей не тронуты
for m in КоннекторCore КоннекторСервер КоннекторВложенныеФайлы КоннекторФорматBINARY КоннекторФорматFILE КоннекторФорматTEXT; do
  rf=$(rg -oN 'uuid="[^"]+"' "hrm_dev/CommonModules/$m.xml" | head -1)
  uz=$(rg -oN 'uuid="[^"]+"' "hrm_dev_uz/CommonModules/$m.xml" | head -1)
  echo "$m rf:$rf uz:$uz $([ "$rf" = "$uz" ] && echo == || echo DIFF)"
done
```

## 3. Объекты метаданных вне scope (НЕ переносить)

| Тип | Имя УЗ | Причина |
|-----|--------|---------|
| Catalog | `ххПринадлежностьКОфису` | не используется в EDP (ADR-L7); back-merge отдельной заявкой |
| InformationRegister | `ххДополнительнаяИнформацияПозиций`, `ххДополнительнаяКадроваяИнформацияСотрудников` | UZ-local модель данных; back-merge отдельной заявкой |
| Role | `ххДобавлениеИзменениеДополнительнойИнформацииПозиций`, `ххДобавлениеИзменениеДополнительнойКадровойИнформацииСотрудников`, `ххЧтениеДополнительнойИнформацииПозиций`, `ххЧтениеДополнительнойКадровойИнформацииСотрудников`, `ххФормированиеРегОтчетности` | UZ `Ext/Rights.xml` ссылается на UZ-specific объекты и имя конфигурации `ЗарплатаИУправлениеПерсоналомКОРПДляУзбекистана`; в РФ сломает Rights |
| **Все** `Roles/*/Ext/Rights.xml` УЗ (в т.ч. `КоннекторПолныеПрава`) | **D5** строка 7: `<name>Configuration.ЗарплатаИУправлениеПерсоналомКОРПДляУзбекистана</name>` | **as-is в РФ запрещено** (владелец 14.12.2026). В РФ существующие роли уже содержат правильное `Configuration.ЗарплатаИУправлениеПерсоналомКОРП` и валидный список прав; byte-copy УЗ сломает namespace конфы. UZ-only роли переносятся **отдельной заявкой** с подменой строки 7 |
| EventSubscription | `ххПередЗаписьюСправочника`, `ххПроведениеКадровыхДокументов` | UUID различается (RF=`71beee27`/`6ce46338`, UZ=`8333f40f`/`bf23b665`) — это **разные ветки развития** одинаковых по имени объектов; снимать расхождение в этой заявке нельзя (UUID РФ приоритетен, UZ-подписки живут в УЗ-копии) |
| CommonModule | `ххИнтеграцияHCM`, `ххИнтеграцияHRLink`, `ххИнтеграцияIDM` | есть только в РФ, в УЗ не нужны — не трогаем |

> **Поправка 14.12.2026 (владелец):** строка «CommonModule Коннектор* — не тащим» из прежней редакции **убрана**. Linux/REST + D1/D2 Коннектор-патчи **обязательны** в РФ для работы на Ubuntu VM с Kafka REST proxy и переносятся как EXTCODE merge (см. раздел 2bis).

## 4. Проверка после Load

```bash
cd ~/Documents/Cursor/ЗУПХХ
python3 - <<'PY'
import os, re
pat = re.compile(r'(CommonModule|Template|Subsystem) uuid="([^"]+)"')
targets = [
  ('CommonModules/ххИнтеграцияEDPПовтИсп.xml', '345797eb-a654-4e22-a828-dfef0fac20e5'),
  ('CommonModules/ххИнтеграцияEDP_Россия.xml', '6a3a069a-58f6-44c3-bc13-9c1b8ad2b67a'),
  ('CommonModules/ххИнтеграцияEDP_Узбекистан.xml', 'ba0c2dfe-b108-4e43-9745-d3cf6ba3dec0'),
  ('CommonTemplates/ххModel_edp_incoming_employee_additional_info_Россия.xml', '8c2d50a6-b2eb-4a69-8162-472741715593'),
  ('CommonTemplates/ххModel_edp_incoming_employee_additional_info_Узбекистан.xml', 'b55d6944-c9f9-4b66-bb61-5d530f2920b9'),
  ('CommonTemplates/ххJSON_edp_incoming_employee_additional_info_Россия.xml', 'ae4cbc12-3113-4bcb-9742-b3b0b8daba3a'),
  ('CommonTemplates/ххJSON_edp_incoming_employee_additional_info_Узбекистан.xml', '00fa9603-51ce-443e-8f04-767385b0a564'),
]
for rel, want in targets:
    p = 'hrm_dev/' + rel
    txt = open(p, encoding='utf-8').read(3000) if os.path.exists(p) else ''
    m = pat.search(txt)
    got = m.group(2) if m else '-'
    print(('OK' if got.lower()==want.lower() else 'FAIL'), rel, got, want)
PY
```

Ожидание: 7 строк `OK`.
