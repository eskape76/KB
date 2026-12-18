# OCS-17217: NOTE linux-connector-uz

**Jira:** https://jira.hh.ru/browse/OCS-17217
**Дата:** 09.12.2026, Europe/Moscow. **Область:** только `hrm_dev_uz` и ИБ `hhrm_uz_ekarasev`. ХХ (`hrm_dev`) не менялся.

## Что сделано в коде (EXTCODE OCS-17217, было/стало)

Скрипт правки: [scripts/linux_connector_uz_patch.py](scripts/linux_connector_uz_patch.py). Откат: исходники до правки в `/tmp/*_UZ_before_linux.bsl` (sha1 ниже).

`КоннекторCore` (`CommonModules/КоннекторCore/Ext/Module.bsl`):

- 28 литералов `"\"` заменены на `ПолучитьРазделительПутиСервера()` (платформенная функция, как в расширении): `СтрПодготовитьПутьКФайлу`, `ПолучитьПутьКФайлуВХранилище`, `ПолучитьСоздатьПутьВХранилище`, `ПоместитьФайлВХранилище`, getPackages/getPackagesList/confirmPackages (хранилище пакетов), `putPackage` (save SOAP и REST), `ПоместитьОтветВХранилище`, ветка UNC (`ПолноеИмяФайла`), сохранение в хранилище (4031).
- `УстановитьФайлПротокола`: шаблон `%1\_SessionLog_%2.txt` заменён на `%1%3_SessionLog_%2.txt` + третий аргумент `ПолучитьРазделительПутиСервера()`.
- `ПолучитьXMLСтруктурыОтвета`: при `PackagesFormat = "REST"` ответ собирается через `КоннекторJSON` (`ОтветREST`, `ТелоОтвета`), `ХМЛДОМ` и `Ответ` остаются Неопределено, COM не создаётся. SOAP-ветка: создание `msxml2.domdocument` обёрнуто в Попытка с понятным reason (Linux).
- `putPackage`: для REST `packageId` это строка (`ПакетОбъект.ИД`), `domdocument` и `appendChild` не используются; хвост собирает `ОтветREST.response.packageId` (массив) и обновляет `ТелоОтвета`. SOAP-ветка с COM оставлена, создание COM в Попытка с reason.
- `ПоместитьОтветВХранилище`: тело REST-ответа берётся из актуального `ОтветREST`, если оно есть (иначе `ТелоОтвета` мог остаться устаревшим после дополнения `packages`/`packageId`).
- `СформироватьОтветМетода`: если `ХМЛДОМ = Неопределено` (REST-результат при транспорте ws_soap), строится XML через `СоздатьXML` вместо обращения к `.xml` у Неопределено.

Связанные модули (только пути, 9 литералов): `КоннекторФорматBINARY`, `КоннекторФорматFILE`, `КоннекторФорматTEXT`, `КоннекторВложенныеФайлы`, `КоннекторСервер`.

Частично: `ххИнтеграцияEDP` — 09.12.2026 два места на `ПолучитьРазделительПутиСервера()` (чтение `.mxl` рядом с внешней обработкой; `СтрШаблон` пути в sessionStorage). OpenSSL/`Wscript.Shell` / `C:\OpenSSL-Win64` **не трогали** (на Linux не прокатит, по решению владельца). Префиксы `"\.\"` у Entity_EDP — не файловые пути, без изменений.

Не менялись (осознанно): `КоннекторJSON` (`"\"` это экранирование регулярок), `ИнтеграцияСКоннектКлиент` (клиентский код), `ПолучитьСтруктуруИзXML` и прочие SOAP-ветки с COM.

## sha1 (UTF-8 BOM, CRLF)

| Модуль | до | после |
|--------|----|-------|
| `КоннекторCore` | `efe075db9987f6840d5fb2e15659c78cc11d9edc` | `6a30618ed4080b46c537cd515316c28691af66cd` |
| `КоннекторФорматBINARY` | `0342d9abe44c0c9d1cba6410164dfcdcaa15aac0` | `23beec910bfb616081bb08489627b383bec83205` |
| `КоннекторФорматFILE` | `dd99132c3b7c07a2f56afe7032c18b9e90b0d7f9` | `15108764724f4ff437eb998258fd599a2ebf557c` |
| `КоннекторФорматTEXT` | `b10b3680af56d878c7661c5a0fb8af18ade3af33` | `d146ce9edeba55ecbb06fa4270f77157c7a83d15` |
| `КоннекторВложенныеФайлы` | `6abbca8241dae03899bd3ac0ee5bb85cc73aa9a4` | `f98b30656ae1853a8b781982519d8dd623a607cc` |
| `КоннекторСервер` | `f6b163b3cdbd56908f8245cfe228b123efc47f38` | `58839d22465f9bc116653712e9e7cf3a475ce5ab` |

## Заливка в ИБ

DESIGNER 8.5.1.1302, `/S"ubuntu:1541/hhrm_uz_ekarasev" /N"Субботин Павел"` без `/P`, F/N хранилища stage (`icpm-vm-esk02@hhhrm_uz_karasev_stage`).
`/LoadConfigFromFiles -partial -listfile` (6 файлов `Module.bsl`) + `/UpdateDBCfg -Server`, exit 0, "Обновление конфигурации базы данных успешно завершено".
Захват: `Configuration` уже был захвачен (OCS-17217), объекты `Коннектор*` в хранилище отсутствуют, дополнительных захватов не делал. Commit, Unlock, Unbind не выполнялись.
Контроль: dump `ОбщийМодуль.КоннекторCore` из ИБ, sha1 = `6a30618ed4080b46c537cd515316c28691af66cd` (совпал с источником). Скрипт заливки: [scripts/linux/ocs17217_linux_load.sh](scripts/linux/ocs17217_linux_load.sh).

## VM, sessionStorage, правило

- Путь sessionStorage: `/tmp/connector/hhrm_uz_ekarasev/sessionStorage`.
- `mkdir -p` и `chmod 1777` из ssh (пользователь `parallels`) не вышли: `/tmp/connector` принадлежит `usr1cv8:grp1cv8`, sudo требует пароль. Каталоги создал из `executeCode` от rphost (`usr1cv8`), владелец `usr1cv8:grp1cv8`, права 755: писать rphost может, world-writable не нужен. Если нужен 1777 для других пользователей, `sudo chmod -R 1777 /tmp/connector/hhrm_uz_ekarasev` нужно выполнить вручную.
- Правило `external remote exchange` (токен `external` из `КоннекторУчастники.Токены`, токен не менялся): до правки были только `PackagesFormat=REST`, `HTTPMethod=POST`, `relativeURL=/execquery`. Добавлены `SessionStorage=/tmp/connector/hhrm_uz_ekarasev/sessionStorage` и `AllowLog=File`; `PackagesFormat=REST` уже стоял. Скрипты: [scripts/linux/04_set_rule_params.bsl](scripts/linux/04_set_rule_params.bsl), запуск [scripts/linux/run_code.py](scripts/linux/run_code.py).
- Старый путь из KB `/tmp/connector_hhrm_uz_ekarasev/sessionStorage` в правиле не использовался (параметра не было).

## Самопроверка (09.12.2026 ~09:56-09:57 по времени VM UTC-5)

1. `executeCode` ping: `code 200`, `ПолучитьРазделительПутиСервера() = "/"`, создан лог `/tmp/connector/hhrm_uz_ekarasev/sessionStorage/Ok/2026/12/09/_SessionLog_309c9983-08e8-4110-9492-29b2ea7e2403.txt` (чистый POSIX путь, без `\`).
2. `putPackage` REST из `executeCode` ([scripts/linux/07_putpackage_rest_smoke.bsl](scripts/linux/07_putpackage_rest_smoke.bsl)): `code 200`, без COM, `ХМЛДОМ` Неопределено, тело ответа `{"response": {"id": ..., "code": 200, "reason": "Package successfully registered 2026-12-09T09:57:27", "packageId": ["2033b98c-46f4-4494-8339-75f2ec77a5fc"]}}`, файл пакета записан: `.../Ok/2026/12/09/smoke17217_20261209095726_a52a844e-b343-48f2-ad13-dd4b23829141.json` (содержимое `{"test": "putPackage REST smoke", "ocs": "OCS-17217"}`). Запись в `КоннекторПакеты` не делалась (SaveImmediately не задан).
3. Файлы на диске читаются только rphost (`-rw-r-----` `usr1cv8`), для чтения с Mac/`parallels` использовать `ЧтениеТекста` через `executeCode` ([scripts/linux/06_read_log.bsl](scripts/linux/06_read_log.bsl)).

## Остаётся

- SOAP-ветки (`СоздатьXML`, `ПолучитьСтруктуруИзXML`, `ДобавитьВеткуXML`, getPackages SOAP и т.д.) по-прежнему на COM `msxml2`; на Linux дадут понятный reason только там, где добавлена обёртка. Полный отказ от COM для EDP/SOAP не делался.
- Полная проверка SOAP/EDP-путей на Linux не выполнялась. В `ххИнтеграцияEDP` остаются Windows-литералы.
- Тот же фикс для ХХ (`hrm_dev`) не переносился по условию.
