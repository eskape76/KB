# Коннектор на Linux: `AllowLog=File` и пути `sessionStorage`

**Дата:** 2026-11-30  
**Контекст:** ИБ `v8_Debet51_ControlCenter` на Ubuntu VM (Parallels), платформа 8.3.27 / 8.5.1 arm64  
**Проявление (до фикса):** инициативы Billing.Providers пишут сессии в РС, но **файловый лог** (`AllowLog=File`) не появляется; штатный `putPackage` / построение XML-ответа также упираются в Windows-only API.

**Статус 2026-11-30 20:01:** фикс путей в ядре коннектора применён. На Debet51 VM `AllowLog=File` включён; после `Billing.Providers.Orchestrator` файлы `_SessionLog_*.txt` пишутся в  
`/tmp/connector/v8_Debet51_ControlCenter/sessionStorage/Ok/2026/11/30/` (POSIX). Проверка: [connectorapi_providers_allowlog_file_check.bsl](file:///Users/eskape/Documents/Cursor/v8_Debet51_ControlCenter/биллинг/connectorapi_providers_allowlog_file_check.bsl) → `ok=true`, `sessionCode=200`. Остаётся открытым эпик COM/`putPackage` (раздел 3).

---

## 1. Симптомы

| Что ожидали | Что получили на Ubuntu |
|-------------|-------------------------|
| `AllowLog=File` → файл `_SessionLog_<sessionId>.txt` под `sessionStorage` | Файла нет; каталог `sessionStorage` пуст или Permission denied |
| `putPackage` с REST/json | Падение: `COMОбъект("msxml2.domdocument")` — «COM-объекты поддерживаются только в ОС Windows» (модуль `Коннектор`, ~стр. 582 / ветки putPackage) |
| Пути вида `/var/...` или `/tmp/...` | Внутри ядра к путям дописывается `\`, получается невалидный/смешанный путь |

Обход на стороне биллинга (временно, не канон ядра):

- `AllowLog=EventLog` вместо `File`
- запись маркеров пакетов через свой метод `WriteProviderPackages` (POSIX-пути), без штатного `putPackage`

---

## 2. Корневая причина: разделитель пути захардкожен как `\`

Ядро коннектора собирает дерево хранилища и имя лог-файла **в Windows-стиле**.

### 2.1. Файловый лог сессии

Цепочка:

`AllowLog` содержит `File`  
→ `Коннектор.ЗаписьЛога`  
→ `ДобавитьСтрокуПротоколаВФайл`  
→ `УстановитьФайлПротокола`

Фрагмент (канон выгрузки расширения):

```bsl
// УстановитьФайлПротокола
sessionStorage = ПолучитьПараметрПравила("sessionStorage", СтруктураСессии, Истина)[0];
LogFile = Новый Файл(
	СтрШаблон("%1\_SessionLog_%2.txt"
		, ПолучитьСоздатьПутьВХранилище(sessionStorage, ...).ТекущийПуть
		, СтруктураСессии.sessionId
	)
);
```

Шаблон `%1\_SessionLog_%2.txt` всегда вставляет `\`.

### 2.2. Построение каталогов хранилища

`ПолучитьСоздатьПутьВХранилище` наращивает путь так:

```text
{sessionStorage}\Ok\{yyyy}\{MM}\{dd}\
```

через литералы `"\"`, а не `ПолучитьРазделительПути()`.

`СтрПодготовитьПутьКФайлу`:

```bsl
Функция СтрПодготовитьПутьКФайлу(Путь) Экспорт
	Файл = Новый Файл(Путь);
	Возврат Файл.ПолноеИмя + "\";
КонецФункции
```

На Linux `Файл.ПолноеИмя` нормализуется в `/...`, после чего снова дописывается `\`. Итог — смешанные пути, `СоздатьКаталог` / `ЗаписьТекста` не находят ожидаемый каталог.

### 2.3. Права процесса rphost (вторичный фактор)

Даже при «правильном» корне путь вида `/home/parallels/connector/...` дал:

`Permission denied` при `СоздатьКаталог` (rphost ≠ пользователь parallels).

Для тестов биллинга использовали world-writable:

`/tmp/connector/v8_Debet51_ControlCenter/sessionStorage`

Права нужно учитывать отдельно от бага с `\`, но на Ubuntu оба фактора часто встречаются вместе.

---

## 3. Связанная проблема Linux: COM / MSXML в ответе putPackage

`putPackage` в конце вызывает `ПолучитьXMLСтруктурыОтвета` → `Новый COMОбъект("msxml2.domdocument")`.

На Linux это **жёсткий стоп**, даже если тело пакета REST/JSON уже подготовлено.

`СформироватьОтветМетода` для SOAP/не-REST также идёт в `СоздатьXML` с COM.

Для initiative + `PackagesFormat=REST` штатный JSON-ответ в конце сессии обычно жив; но любой exception-path с `ПолучитьXMLСтруктурыОтвета` снова бьёт в COM и **маскирует** исходную ошибку текстом про COM.

---

## 4. Пути решения (для проекта коннектора)

### A. Канонический фикс путей (обязательный для Linux)

В ядре (`Коннектор` и связанные модули форматов):

1. Ввести локальную функцию/использование `ПолучитьРазделительПути()` (или один раз кэшировать в сессии).
2. Заменить все литералы `"\"` в:
   - `ПолучитьСоздатьПутьВХранилище`
   - `ПолучитьПутьКФайлуВХранилище`
   - `СтрПодготовитьПутьКФайлу`
   - шаблоне `_SessionLog_` в `УстановитьФайлПротокола`
   - любых `Путь + "\" + ИмяФайла` в `putPackage` / `ПоместитьФайлВХранилище` / FTP-аналогах (где не UNC-специфика)
3. Приёмочные тесты на Linux:
   - `AllowLog=File` + заполненный `sessionStorage` → файл лога существует, в нём есть строки сценария;
   - создание вложенных `Ok/yyyy/MM/dd` под POSIX-корнем;
   - регресс на Windows (UNC / `D:\Connector\...`) не ломается.

### B. Устойчивость `AllowLog=File` при ошибке записи

Сейчас `ДобавитьСтрокуПротоколаВФайл` делает 3 retry и глотает исключение. Желательно:

- при неудаче писать в ЖР явную ошибку с полным путём;
- опционально: не валить сессию, но поднимать `code/reason` предупреждения в протокол сессии.

### C. putPackage / XML без COM на Linux (отдельный эпик)

Варианты:

1. Для `PackagesFormat=REST` не вызывать `ПолучитьXMLСтруктурыОтвета` / не создавать `domdocument` для `packageId` — достаточно JSON/`ПакетОбъект`.
2. На non-Windows использовать платформенный DOM/`ЗаписьXML` вместо `msxml2.domdocument`.
3. В exception-handler не вызывать COM-метод повторно (иначе маскировка первопричины).

### D. Документация / runbook

В STYLE / README коннектора зафиксировать:

- на Linux `sessionStorage` должен быть доступен на запись пользователю кластера 1С (`usr1cv8` и т.п.);
- до фикса A — `AllowLog=File` на Linux не поддерживать официально (только `EventLog`);
- после фикса A — матрица ОС × AllowLog × PackagesFormat.

---

## 5. Минимальный критерий приёмки фикса A

1. Ubuntu + `sessionStorage=/tmp/connector_test` (или аналог с правами rphost).  
2. Правило initiative, `AllowLog=File`, `PackagesFormat=REST`.  
3. После `Коннектор.Initiative` существует файл  
   `{sessionStorage}/Ok/{yyyy}/{MM}/{dd}/_SessionLog_{sessionId}.txt`  
   (разделитель — нативный для ОС).  
4. В файле есть хотя бы одна строка стадии сценария.  
5. Тот же сценарий на Windows с `D:\...` или UNC — без регресса.

---

## 6. Ссылки на код (выгрузка расширения в workspace)

- [Module.bsl — УстановитьФайлПротокола / ЗаписьЛога](file:///Users/eskape/Documents/Cursor/connector_extension/conf_ext_Коннектор/CommonModules/Коннектор/Ext/Module.bsl) (около 4635–4705)
- [Module.bsl — СтрПодготовитьПутьКФайлу / ПолучитьСоздатьПутьВХранилище](file:///Users/eskape/Documents/Cursor/connector_extension/conf_ext_Коннектор/CommonModules/Коннектор/Ext/Module.bsl) (около 1182–1267)
- [Module.bsl — ПолучитьXMLСтруктурыОтвета / COM](file:///Users/eskape/Documents/Cursor/connector_extension/conf_ext_Коннектор/CommonModules/Коннектор/Ext/Module.bsl) (около 578–605, putPackage ~803–818)

Обход в биллинге Debet51 (не замена фикса ядра):

- seed: `биллинг/connectorapi_seed_providers.bsl` (`AllowLog=EventLog`, `WriteProviderPackages`)
- модуль: `conf_main/CommonModules/КоннекторМодульПровайдеры`

---

## 7. Рекомендуемый порядок работ в проекте коннектора

1. Фикс разделителей путей (A) + тест AllowLog=File на Linux.  
2. Не маскировать ошибки COM в exception-handler (C.3) — хотя бы писать исходный `ОписаниеОшибки` в ЖР до вызова XML.  
3. Убрать COM из happy-path REST putPackage (C.1).  
4. Обновить паспорт/STYLE (D).
