# DevOps: цепочка правил update-api.1c.ru — от инициации версии до скачивания бинарника

Разбор на 2026-11-20. Источник: живая база DevOps (`КоннекторПравила`, `КоннекторУчастники`, `КоннекторГруппыУчастников`, `КоннекторПакеты`, файлы хранилища сессий), чтение через `connectorapi_1c.py --profile devops`. Ничего в базе не менялось.

Связанные документы: [devops-aktualnye-relizy-tipovyh-konfiguracij-1c.md](file:///Users/eskape/Documents/Cursor/knowledgebase/docs/devops-aktualnye-relizy-tipovyh-konfiguracij-1c.md), [connectorapi-endpoints.md](file:///Users/eskape/Documents/Cursor/knowledgebase/docs/connectorapi-endpoints.md).

Соседние документы папки: [README.md](./README.md), [02_additionalReleaseUpdate.md](./02_additionalReleaseUpdate.md), [03_dubli_i_zacikliwanie.md](./03_dubli_i_zacikliwanie.md), [04_postanovka_chernovik.md](./04_postanovka_chernovik.md).

Логин и пароль update-api.1c.ru из параметров участника в документ не включены.

---

## 1. Контекст задачи

С ЗУП две ветки релизов: 3.1.38.x (платформа 8.3.27) и 3.1.39.x+ (платформа 8.5). 1С в основном ответе `/info` рекомендует только релиз ветки 39. Релиз ветки 38 (3.1.38.151) приходит в поле `additionalReleaseUpdate`, которое правила сейчас не используют. Цель — разобрать, где в цепочке можно развернуть массив «основной релиз + дополнительные релизы» в отдельные пакеты и скачать каждый.

---

## 2. Общая схема

Правила запускаются регламентным заданием `КоннекторЗапускИнициативы` (метод `КоннекторРегламентноеЗадание.ВыполнитьКоманду`). Каждое правило идёт как «инициатива» для каждого участника группы `1C.Configurations`. Параметры участника подставляются в правило как параметры (регистр имени не важен).

```
[задание] /programVersion initiation  ──►  пакет 1C.programVersion  (лист: «версия X проверить»)
                                             │
[задание] /info                        ◄─────┘   POST update-api /programs/update/info
                                             │
                                             ▼
                                       пакет 1C.programUpdateInfo      (весь ответ JSON + versionNumber)
                                             │
[задание] /update                      ◄─────┘   POST update-api /programs/update/
                                             │
                                             ▼
                                       пакет 1C.programUpdateRequest   (ссылка на cfu, templatePath, actualVersion)
                                             │
[задание] /download BINARY             ◄─────┘   GET dl0x.1c.ru файл
                                             │
                                             ▼
                                       пакет 1C.programUpdateBinary    (ZIP + параметры из UpdInfo.txt)
                                             │
                                             └─► startInitiative /programVersion initiation (initialVersion = actualVersion)
```

Выдача клиентам (`1C.ControlCenters`) — отдельные правила `api /updates/info` и `api /updates`, см. раздел 8.

### Участники группы `1C.Configurations`

| Участник | ProgramName | ConfigName | initialVersion (затравка) |
|---|---|---|---|
| 1C.Accounting | Accounting | БухгалтерияПредприятия | 3.0.184.26 |
| 1C.AccountingCorp | AccountingCorp | БухгалтерияПредприятияКОРП | 3.0.184.26 |
| 1C.HRM | HRM | ЗарплатаИУправлениеПерсоналом | 3.1.35.48 |
| 1C.ARAutomation | ARAutomation | КомплекснаяАвтоматизация | 2.5.24.62 |
| 1C.Trade | Trade | УправлениеТорговлей | 11.5.24.62 |

У каждого участника есть свой `IBID` (GUID, подставляется в `additionalParameters` запросов).

### Параметры участника `ЭтаБаза.1C.UpdatesSessionStorage`

Эти параметры видны всем правилам цепочки (имена в BSL-коде и шаблонах резолвятся без учёта регистра).

| Параметр | Значение |
|---|---|
| `sessionStorage` | `\\icpm-fs01.profaliance.ru\Connector\v8_DevOps\1СUpdatesSessionStorage` |
| `host` / `ssl` | `update-api.1c.ru` / `true` |
| `headers` | `Content-Type: application/json` |
| `rsInfo` | `/update-platform/programs/update/info` |
| `rsUpdate` | `/update-platform/programs/update/` |
| `rsGetInfo`, `rsGetFiles` | патчи (в этом разборе не рассматриваются) |
| `PlatformVersion` | `8.3.23.1997` (константа) |
| `OS` | `Microsoft Windows 10 version 10.0  (Build 17763)` |
| `User` | `Администратор` |
| `login`, `password` | учётные данные 1С (скрыты) |
| типы пакетов | `typeProgramVersion` = `1C.programVersion`, `typeUpdateInfo` = `1C.programUpdateInfo`, `typeUpdateRequest` = `1C.programUpdateRequest`, `typeUpdateBinary` = `1C.programUpdateBinary` |

### Пакеты и их параметры (по наблюдениям)

| Тип | Параметры пакета | Файл |
|---|---|---|
| `1C.programVersion` | programName, versionNumber, confirmedBySession | JSON `{"programName":…, "versionNumber":…}` |
| `1C.programUpdateInfo` | programName, versionNumber, platformVersion (всегда `8.3.23.1997`), upgradeSequence (по строке на элемент массива), programVersionUin, confirmedBySession | весь ответ update-api + поле `versionNumber` в конце |
| `1C.programUpdateRequest` | programName, versionNumber, platformVersion, templatePath, updateFileUrl, updateFileName, updateFileFormat, actualVersion, confirmedBySession | JSON ответа `/update` с одним элементом `configurationUpdateDataList` |
| `1C.programUpdateBinary` | programName, platformVersion, Version, VersionMask, FromVersions (несколько), UpdateDate | ZIP (внутри `1cv8.cfu`, `UpdInfo.txt`) |

---

## 3. Правило `update-api.1c.ru /programVersion initiation`

Инициатива `50ecdb6a-6962-4316-86fd-3e5e4b7f8c68`, источник `ЭтаБаза.1C.UpdatesSessionStorage` → приёмник `1C.Configurations`, транспорт `initiative -> WS_REST`. Повторы при аварии: 0.

Свои параметры правила: `_programName = ARAutomation`, `_initialVersion = 2.5.24.57` (с подчёркиванием, не используются: рабочие значения берутся из участников).

### Сценарий

| № | Команда | Параметры |
|---|---|---|
| 1 | Найти пакеты (прервать при ошибке: **Да**) | `Type="&typeProgramVersion"; SenderReceiver=""; parametersJSON="&parametersJSON"; InterruptSession="No"; Code="200"` |
| 2 | Выполнить метод коннектора | `Method="setReasonPrefix"; reasonPrefix="[&programName, &initialVersion]"` |
| 3 | Выполнить метод коннектора | `SessionCriteria="&sessionCriteria"; InterruptSession="Save"; Method="putPackage"; Type="&typeProgramVersion"; f="&f_.initiationProgramVersion"; FileName="&typeProgramVersion_&programName_&initialVersion_&session.sessionId"; InclAttributes="programName, versionNumber"` |

### Параметры правила

`parametersJSON` (условия поиска существующего листа):

```json
[
{"Имя":"programName", "Значение":"&programName"},
{"Имя":"versionNumber", "Значение":"&initialVersion"}
]
```

`sessionCriteria`:

```bsl
СтруктураСессии.ПакетыКПодтверждению.Количество()=0
```

`initiationProgramVersion` (одинаковый текст есть и в правиле, и в участнике):

```bsl
i="initialVersion"; 
p="programName";
В=ПолучитьПараметрПравила(i, СтруктураСессии, Истина)[0];
П=ПолучитьПараметрПравила(p, СтруктураСессии, Истина)[0];
О=Ложь;
try а=Число(СтрЗаменить(В,".","")) except О=Истина endtry;
if СтрРазделить(В,".",Ложь).count()<>4 or О then raise СтрШаблон("%1 format error",i) endif;

СтруктураСессии.Вставить("jsonDocument",
	КоннекторJSON.ПолучитьЗначениеИзJSON(СтрШаблон("{""%2"": ""%3"", ""versionNumber"": ""%1""}", В,p,П))
)
```

### Что делает

1. Ищет в базе пакет `1C.programVersion` с той же парой `programName` + `versionNumber = initialVersion` (код 200). Подтверждённость в условии поиска не задана.
2. Если такого пакета нет (`ПакетыКПодтверждению.Количество()=0`), создаёт новый пакет «лист» с версией `initialVersion` (проверяя, что это четыре числовых группы).
3. Если пакет уже есть, ничего не создаёт.

Поэтому ежечасовой запуск с затравкой (для ЗУП `3.1.35.48`) безвреден: лист уже существует.

Второй вход: правило `/download BINARY` в конце запускает эту же инициативу с `initialVersion = actualVersion` скачанного релиза (раздел 6). Так после скачивания появляется новый лист.

Третий вход: правило `api /updates/info` (раздел 8) создаёт лист по запросу клиента, если для его версии нет бинарника.

---

## 4. Правило `update-api.1c.ru /info`

Инициатива `6bbc6308-4f80-47f7-b9a9-69f83640a8bc`, источник `ЭтаБаза.1C.UpdatesSessionStorage` → приёмник `1C.Configurations`, транспорт `initiative -> WS_REST`. Повторы при аварии: 0.

### Сценарий

| № | Команда | Использ. | Параметры |
|---|---|---|---|
| 1 | Найти пакеты (прервать: **Да**) | да | `Turn="0"; Type="&typeProgramVersion"; Code="200"; Confirmed="False"; SenderReceiver=""; parametersJSON="&jsonParametersProgramName"; SetSessionFiles="True"; LoadFiles="True"; InterruptSession="True"` |
| 2 | Выполнить для всех файлов | да | `SetPackagesToConfirm="True"; InclAttributes="versionNumber"` |
| 3 | Выполнить метод коннектора | да | `Method="setReasonPrefix"; reasonPrefix="[&programName, &versionNumber]"` |
| 4 | Выполнить метод коннектора | да | `Method="ruleCheckPostpone"; parametersJSON="&jsonParametersPostponeInfo"; InterruptSession="True"` |
| 5 | Выполнить метод внешнего веб сервиса (прервать: **Да**) | да | `Method="POST"; Host="&host"; ResourceAddress="&rsInfo"; SSL="&ssl"; Auth="Anonymous"; HideOrigin="True"; Body="&tmplInfoBody"; Headers="&headers"; SuccessStates="200"` |
| 6 | Поместить запрос в хранилище | **выкл** | — |
| 7 | Поместить ответ в хранилище | **выкл** | — |
| 8 | Выполнить метод коннектора | да | `CommandCriteria="НЕ &criteriaInfo"; Method="rulePostpone"; Delay="24h"; parametersJSON="&jsonParametersPostponeInfo"; InterruptSession="True"` |
| 9 | Выполнить метод коннектора | да | `SessionCriteria="&criteriaInfo"; InterruptSession="Save"; Method="jsonDocumentFetchAttributes"; InclAttributes="configurationVersion, platformVersion"; f="&f_.procAddVerisonNumberToJSON"` |
| 10 | Выполнить метод коннектора | да | `Method="setReasonPrefix"; reasonPrefix="[&programName, &versionNumber > &configurationVersion]"` |
| 11 | Выполнить метод коннектора | да | `Method="putPackage"; Type="&typeUpdateInfo"; FileName="&typeUpdateInfo_&ProgramName_&versionNumber_&session.sessionId"; parametersJSON="&jsonParametersInfo"; InclAttributes="configurationUpdateResponse.programVersionUin, configurationUpdateResponse.upgradeSequence"` |
| 12 | Выполнить метод коннектора | да | `Method="confirmPackages"; Party="Any"` |

Собственных параметров у правила нет, все берутся из участника.

### Используемые параметры участника

`tmplInfoBody` (тело POST):

```json
{
	"programName": "&ProgramName",
	"versionNumber": "&VersionNumber",
	"platformVersion": "&PlatformVersion",
	"programNewName": "",
	"redactionNumber": "",
	"updateType": "NewConfigurationAndOrPlatform",
	&AdditionalParameters 
}
```

`AdditionalParameters` (подставляется в оба POST):

```json
	"additionalParameters": [
		{"key": "DomainZone", "value": "ru"},
		{"key": "IBUserName", "value": "&User"},
		{"key": "IBIsSeparated", "value": "false"},
		{"key": "countryId", "value": ""},
		{"key": "ConfigMainLanguage", "value": "ru"},
		{"key": "ConfigLanguage", "value": "ru"},
		{"key": "IBID", "value": "&IBID"},
		{"key": "ConfigVersion", "value": "&VersionNumber"},
		{"key": "ConfigName", "value": "&ConfigName"},
		{"key": "CurLocalizationCode", "value": "ru_RU"},
		{"key": "PlatformVersion", "value": "&PlatformVersion"},
		{"key": "ServerOSVersion", "value": "&OS"},
		{"key": "ServerPlatformType", "value": "Windows_x86_64"},
		{"key": "Vendor", "value": "Фирма \"1С\""},
		{"key": "SystemLanguage", "value": "ru"},
		{"key": "LibraryVersion", "value": "2.8.1.32"},
		{"key": "ClientOSVersion", "value": "&OS"},
		{"key": "ClientPlatformType", "value": "Windows_x86_64"},
		{"key": "ClientTimeOffsetGMT", "value": "10800"}
	]
```

`jsonParametersProgramName`:

```json
[{"Имя": "programName", "Значение": "&ProgramName"}]
```

`jsonParametersPostponeInfo`:

```json
[
	{"Имя": "programName", "Значение": "&ProgramName"},
	{"Имя": "versionNumber", "Значение": "&VersionNumber"}
]
```

`jsonParametersInfo`:

```json
[
	{"Имя": "programName", "Значение": "&ProgramName"},
	{"Имя": "versionNumber", "Значение": "&VersionNumber"},
	{"Имя": "platformVersion", "Значение": "&platformVersion"}
]
```

`criteriaInfo`:

```bsl
ЗначениеЗаполнено(СтруктураСессии.jsonDocument.configurationUpdateResponse.configurationVersion)
```

`procAddVerisonNumberToJSON`:

```bsl
В="versionNumber";
СтруктураСессии.Вставить(В
	, ПолучитьПараметрПравила(В, СтруктураСессии, Истина)[0])
```

### Что делает

1. Шаг 1 берёт все неподтверждённые пакеты `1C.programVersion` этого `ProgramName`. Если их нет, сессия прерывается.
2. Шаг 2 помечает найденные пакеты «к подтверждению» и записывает их `versionNumber` в параметры правила.
3. Шаг 4 проверяет отсрочку по ключу `programName + versionNumber`. Если версия отложена, сессия прерывается.
4. Шаг 5 отправляет POST в update-api. Тело ответа становится `СтруктураСессии.jsonDocument`.
5. Шаг 8: если `configurationVersion` пустой (обновлений нет), ставит отсрочку 24 часа и прерывает сессию. Лист остаётся неподтверждённым и проверяется заново. Так сейчас устроено ежедневное ожидание нового релиза.
6. Шаг 9 при непустом `configurationVersion` читает из `jsonDocument` атрибуты `configurationVersion` и `platformVersion` в параметры правила и вставляет в `jsonDocument` поле `versionNumber`.
7. Шаг 11 создаёт один пакет `1C.programUpdateInfo`. Файл — весь `jsonDocument`, то есть **полный ответ вместе с `additionalReleaseUpdate`**. В параметры пакета кладутся только значения из `jsonParametersInfo` и два атрибута `configurationUpdateResponse` (`programVersionUin`, `upgradeSequence`).
8. Шаг 12 подтверждает пакеты, помеченные шагом 2, то есть лист.

### Поведение, видное по данным

- Параметр `platformVersion` в пакете `programUpdateInfo` всегда `8.3.23.1997` (из участника), хотя ответ содержит реальную `platformVersion` (`8.5.1.1150`).
- Лист подтверждается как только в ответе есть `configurationVersion`, любой. Лист 3.1.38.123 был подтверждён 21.10 в 10:42:09 сессией, получившей основным релизом 3.1.39.53.
- Подсказка «не опрашивать» — `rulePostpone` 24 часа, только если релиза нет.

### Пример ответа `/info` (запрос по 3.1.38.123, 2026-11-20)

Поле `additionalReleaseUpdate` присутствует в ответе и не используется правилом:

```json
{
  "errorName": null,
  "errorMessage": null,
  "configurationUpdateResponse": {
    "configurationVersion": "3.1.39.87",
    "size": 80831253,
    "platformVersion": "8.5.1.1150",
    "updateInfoUrl": "https://dl04.1c.ru/content//AutoUpdatesFiles/HRM/3_1_39_87/82/News1cv8.htm",
    "howToUpdateInfoUrl": null,
    "upgradeSequence": ["0f82a1f3-75a8-4742-9bc0-dd0ace4a4e0a"],
    "programVersionUin": "042b9dac-b1ff-42f5-9344-f40876e17f00",
    "supportEndDate": null
  },
  "platformUpdateResponse": {
    "platformVersion": "8.5.1.1529",
    "transitionInfoUrl": "https://dl04.1c.ru/content//AutoUpdatesFiles/Platform/8_5_1_1529/V8Update.htm",
    "releaseUrl": "https://releases.1c.ru/version_files?nick=Platform85&ver=8.5.1.1529&needAccessToken=true",
    "distributionUin": "3df9bec4-9f2a-4f0f-bef1-f5f3f8b5be37",
    "size": 1165288421,
    "recommended": true
  },
  "additionalParameters": null,
  "currentReleaseSupportEndDate": "2027-08-31",
  "additionalReleaseUpdate": [
    {
      "configurationUpdate": {
        "configurationVersion": "3.1.38.151",
        "size": 96262315,
        "platformVersion": "8.3.27.1688",
        "updateInfoUrl": "https://dl05.1c.ru/content//AutoUpdatesFiles/HRM/3_1_38_151/82/News1cv8.htm",
        "howToUpdateInfoUrl": null,
        "upgradeSequence": ["373fd896-f9fa-448a-a1f4-1c65e8e05b7e"],
        "programVersionUin": "042b9dac-b1ff-42f5-9344-f40876e17f00",
        "supportEndDate": "2027-08-31"
      },
      "platformUpdate": null
    }
  ],
  "currentReleasePlatformUpdate": null
}
```

Отличия структуры: в `configurationUpdateResponse` платформа лежит в `platformUpdateResponse`, а в элементе `additionalReleaseUpdate[]` — в `platformUpdate`; в основном ответе ключ `configurationUpdateResponse`, в элементе — `configurationUpdate`.

Из сохранённых пакетов: поле `additionalReleaseUpdate` с элементами было в 23 ответах (HRM, ARAutomation, Trade) с мая по сентябрь 2025. Для ЗУП 3.1.38.123 на 21.10.2026 (запрос от 38.123) оно было пустым (`null`), потому что 3.1.38.151 тогда ещё не вышел.

Проверка запроса: `updateType = NewConfigurationOnly` возвращает HTTP 400 (`UpdateType` не принимает это значение). Менять `updateType` нельзя. Подстановка другой `platformVersion` (8.3.23, 8.3.27, 8.5) ответ не меняет.

---

## 5. Правило `update-api.1c.ru /update`

Инициатива `77aca21d-2d99-4bb8-9ff2-445574a4d3a5`, источник `ЭтаБаза.1C.UpdatesSessionStorage` → приёмник `1C.Configurations`, транспорт `initiative -> WS_REST`. Повторы при аварии: 0.

### Сценарий

| № | Команда | Параметры |
|---|---|---|
| 1 | Найти пакеты | `Count="1"; Turn="0"; Type="&typeUpdateInfo"; Code="200"; SenderReceiver=""; parametersJSON="&jsonParametersProgramName"; Confirmed="False"; SetSessionFiles="True"; LoadFiles="True"; InterruptSession="True"; LoadParameters="True"` |
| 2 | Выполнить для всех файлов | `SetPackagesToConfirm="True"; InclAttributes="configurationUpdateResponse.programVersionUin, configurationUpdateResponse.upgradeSequence, configurationUpdateResponse.platformVersion, versionNumber"` |
| 3 | Выполнить метод коннектора | `Method="setReasonPrefix"; reasonPrefix="[&programName, &VersionNumber]"` |
| 4 | Выполнить метод внешнего веб сервиса (прервать: **Да**) | `Method="POST"; Host="&host"; ResourceAddress="&rsUpdate"; SSL="&ssl"; Auth="Anonymous"; HideOrigin="True"; Body="&tmplUpdateBody"; Headers="&headers"; SuccessStates="200"` |
| 5 | Поместить запрос в хранилище | включено |
| 6 | Поместить ответ в хранилище | включено |
| 7 | Выполнить метод коннектора | `Method="putPackage"; f="&f_.procDeleteAllVersionsExceptFirst"; Type="&typeUpdateRequest"; FileName="&typeUpdateRequest_&ProgramName_&versionNumber_&session.sessionId"; parametersJSON="&jsonParametersInfo"; InclAttributes="actualVersion, templatePath, updateFileFormat, updateFileName, updateFileUrl"` |
| 8 | Выполнить метод коннектора | `Method="setReasonPrefix"; reasonPrefix="[&programName, &VersionNumber > &actualVersion]"` |
| 9 | Выполнить метод коннектора | `Method="confirmPackages"; Party="Receiver"` |

### Параметры участника, используемые правилом

`tmplUpdateBody`:

```json
{
	"programVersionUin": "&programVersionUin",
	"upgradeSequence": &f_.funcEvalUpgradeSequence,
	"platformDistributionUin": "",
	"login": "&login",
	"password": "&password",
	&AdditionalParameters 
}
```

`funcEvalUpgradeSequence`:

```bsl
м = Новый Массив;
Для Каждого с из ПолучитьПараметрПравила("upgradeSequence", СтруктураСессии, Истина) Цикл
	м.Добавить(с);
КонецЦикла;
Результат = КоннекторJSON.ПолучитьJSONИзЗначения(м);
```

`procDeleteAllVersionsExceptFirst`:

```bsl
М=СтруктураСессии.jsonDocument.configurationUpdateDataList;
Пока М.Количество() > 1 Цикл
	М.Удалить(М.Количество()-1);
КонецЦикла;

UpdateData = СтруктураСессии.jsonDocument.configurationUpdateDataList[0];
UpdateData.Вставить("actualVersion", СтрЗаменить(СтрРазделить(UpdateData.templatePath, "\\", Ложь)[2], "_", "."));

ЗаполнитьЗначенияСвойств(СтруктураСессии.ПараметрыПравила.Добавить()
	, Новый Структура("Имя, Значение", вРег("actualVersion"), UpdateData.actualVersion));

platformVersion = ПолучитьПараметрПравила("platformVersion", СтруктураСессии, Истина)[0];
UpdateData.Вставить("platformVersion", platformVersion);
```

### Что делает

1. Берёт **один** неподтверждённый пакет `programUpdateInfo` этого `ProgramName` (`Count=1`).
2. Шаг 2 читает из файла (ответ `/info`) значения `configurationUpdateResponse.programVersionUin`, `.upgradeSequence`, `.platformVersion`, а также `versionNumber`. Они становятся параметрами правила.
3. Шаг 4 отправляет POST с `programVersionUin` и **массивом `upgradeSequence`** (все значения параметра `upgradeSequence`). Целевой релиз определяется парой `programVersionUin` + `upgradeSequence`. Номер целевого релиза в запросе не передаётся.
4. Шаги 5 и 6 пишут запрос и ответ в хранилище файлами `*_initiative_request_005_*.json` и `*_initiative_response_006_*.json`.
5. `procDeleteAllVersionsExceptFirst` работает **только внутри одного ответа** `/update`: оставляет первый элемент `configurationUpdateDataList` (больше одного 1С не возвращала), вычисляет `actualVersion` из `templatePath` (`1c\hrm\3_1_39_87` → `3.1.39.87`) и дописывает в этот элемент `platformVersion` — значение параметра правила, то есть `8.3.23.1997`. Пакеты других запросов она не удаляет.
6. Шаг 7 создаёт один пакет `programUpdateRequest`. Шаг 9 подтверждает пакет `programUpdateInfo`.

Пример ответа `/update` для 3.1.39.87:

```json
{"errorName":null,"errorMessage":null,"configurationUpdateDataList":[{"templatePath":"1c\\hrm\\3_1_39_87","executeUpdateProcess":true,"updateFileUrl":"https://dl04.1c.ru/public/file/tmplts/get/d2147999-7a56-456d-a269-25d85d329459","updateFileName":"1cv8.cfu","updateFileFormat":"ZIP","size":80831253,"hashSum":"a/+sPvW7G2O3luKoZvI8iA=="}],"platformDistributionUrl":null,"additionalParameters":null}
```

---

## 6. Правило `update-api.1c.ru /download BINARY`

Инициатива `fb52ec0b-8efa-4da1-8f12-cb6e3ebc4e5f`, источник `ЭтаБаза.1C.UpdatesSessionStorage` → приёмник `1C.Configurations`, транспорт `initiative -> WS_REST`. Повторы при аварии: 0.

### Сценарий

| № | Команда | Параметры |
|---|---|---|
| 1 | Найти пакеты | `Count="1"; Turn="0"; Type="&typeUpdateRequest"; Code="200"; parametersJSON="&jsonParametersProgramName"; SenderReceiver=""; Confirmed="False"; SetSessionFiles="True"; LoadFiles="True"; InterruptSession="True"; LoadParameters="True"` |
| 2 | Выполнить для всех файлов | `SetPackagesToConfirm="True"; InclAttributes="updateFileUrl, versionNumber, programName, updateFileName, updateFileFormat, actualVersion, platformVersion"` |
| 3 | Выполнить метод коннектора | `Method="setReasonPrefix"; reasonPrefix="[&programName, &f_.funcVersionNumberFromPackage > &actualVersion]"; f="&f_.procPackagesFormatToBINARY"` |
| 4 | Выполнить метод внешнего веб сервиса (прервать: **Да**) | `Method="GET"; Host="&f_.getHost"; ResourceAddress="&f_.getResource"; SSL="&f_.getSSL"; Login="&login"; Password="&password"; HideOrigin="Yes"` |
| 5 | Выполнить метод коннектора | `Method="putPackage"; Type="&typeUpdateBinary"; FileName="&ProgramName_&actualVersion_&session.sessionId"; FileExt=".&updateFileFormat"; parametersJSON="&jsonParametersBINARY"; SwapParties="True"` |
| 6 | Выполнить метод коннектора | `Method="confirmPackages"; Party="Receiver"` |
| 7 | Выполнить метод коннектора | `Method="startInitiative"; UID="50ecdb6a-6962-4316-86fd-3e5e4b7f8c68"; description="update-api.1c.ru /programVersion initiation"; wait="true"; parameters="initialVersion"; SenderReceiver="Receiver"` |

### Параметры участника, используемые правилом

`jsonParametersBINARY`:

```json
[
	{"Имя": "programName", "Значение": "&ProgramName"},
	{"Имя": "platformVersion", "Значение": "&platformVersion"}
	, &f_.funcGetUpdateDetails
]
```

`funcVersionNumberFromPackage`:

```bsl
Структура = СтруктураСессии.ОбщиеПараметрыСессий.Получить("СоответствиеИДПакетам").Получить(СтруктураСессии.ПакетыКПодтверждению[0].ИД);

Для Каждого С из Структура.Параметры Цикл
    Значение = С.Получить("versionNumber");
    Если Значение <> Неопределено Тогда
        ЗаполнитьЗначенияСвойств(СтруктураСессии.ПараметрыПравила.Добавить(), Новый Структура("Имя, Значение", вРег("versionNumber"), Значение));
        Результат = Значение;
        Прервать;
    КонецЕсли;
КонецЦикла;
```

`procPackagesFormatToBINARY`:

```bsl
Сессия = СтруктураСессии;

Сессия.PackagesFormat = "BINARY";
ПолучитьМодульФормата(Сессия);

Параметр = вРег("initialVersion");
    
СтрокаПараметровПравила = Сессия.ПараметрыПравила.Найти(вРег("actualVersion"), "Имя");

Если СтрокаПараметровПравила <> Неопределено Тогда
	ЗаполнитьЗначенияСвойств(
		Сессия.ПараметрыПравила.Найти(Параметр, "Имя")
		, Новый Структура("Значение", ПолучитьПараметрПравила("actualVersion", Сессия, Истина)[0])
	); 
КонецЕсли;
```

`funcGetUpdateDetails`:

```bsl
СС = СтруктураСессии;
К = Новый Файл(КаталогВременныхФайлов() + "\" + СС.sessionId);
СоздатьКаталог(К.ПолноеИмя);

Ч = Новый ЧтениеZipФайла(СС.ДвоичныеДанные.ОткрытьПотокДляЧтения());
Ф = "UpdInfo.txt";
Ч.Извлечь(Ч.Элементы.Найти(Ф), К.ПолноеИмя, РежимВосстановленияПутейФайловZIP.НеВосстанавливать);

Т = Новый ТекстовыйДокумент;
Т.Прочитать(К.ПолноеИмя + "\" + Ф);
УдалитьФайлы(К.ПолноеИмя);

М = Новый Массив;
Для С = 1 по Т.КоличествоСтрок() Цикл
	Части = СтрРазделить(Т.ПолучитьСтроку(С), "=", Ложь);
	Если Части.Количество() <> 2 Тогда
		Продолжить;
	КонецЕсли;
	Значение = Части[1];
	Для Каждого Значение из СтрРазделить(Значение, ";", Ложь) Цикл
		М.Добавить(Новый Структура("Имя, Значение", Части[0], СокрЛП(Значение)));
	КонецЦикла;
	Если Части[0]="Version" Тогда
		М.Добавить(Новый Структура("Имя, Значение", "VersionMask", КоннекторИнфраструктура.ФорматироватьВерсию(Значение, 4)));
	КонецЕсли;
КонецЦикла;

Р = КоннекторJSON.ПолучитьJSONИзЗначения(М);
Результат = Лев(Сред(Р,2),СтрДлина(Р)-2);
```

`getHost`, `getResource`, `getSSL`:

```bsl
// getSSL
updateFileUrl = ПолучитьПараметрПравила("updateFileUrl", СтруктураСессии, Истина)[0];
Результат = СтрНайти(вРег(updateFileUrl), вРег("https")) > 0;

// getHost
updateFileUrl = СтрРазделить(ПолучитьПараметрПравила("updateFileUrl", СтруктураСессии, Истина)[0], "//", Ложь)[1];
Результат = СтрРазделить(updateFileUrl, "/", Ложь)[0];

// getResource
updateFileUrl = ПолучитьПараметрПравила("updateFileUrl", СтруктураСессии, Истина)[0];
updateFileUrl = СтрПолучитьСтроку(СтрЗаменить(updateFileUrl, "//", Символы.ПС), 2);
Результат = СтрЗаменить(updateFileUrl, СтрРазделить(updateFileUrl, "/", Ложь)[0], "");
```

### Что делает

1. Берёт **один** неподтверждённый пакет `programUpdateRequest` этого `ProgramName`.
2. Шаг 3 переключает формат сессии на BINARY, записывает в параметр правила `initialVersion` значение `actualVersion` скачиваемого релиза. Это запоминает «следующий лист».
3. Шаг 4 скачивает файл по `updateFileUrl` (с логином и паролем 1С).
4. Шаг 5 создаёт пакет `programUpdateBinary` с параметрами `programName`, `platformVersion` (снова `8.3.23.1997`) и всеми строками `UpdInfo.txt` из архива: `Version`, `VersionMask`, `FromVersions` (по строке на значение, разделитель `;`), `UpdateDate` и прочие.
5. Шаг 7 запускает инициативу `/programVersion initiation` с `initialVersion = actualVersion`. После этого в `/programVersion initiation` создаётся новый лист (если для этой версии его ещё нет), и цикл замыкается.

---

## 7. Состояние на 2026-11-20 (по данным DevOps)

### Листья `1C.programVersion` (неподтверждённые)

| ProgramName | Лист | Создан |
|---|---|---|
| HRM | 3.1.39.87 | 12.11.2026 19:43 |
| Trade | 11.5.27.113 | 18.11.2026 19:45 |
| ARAutomation | 2.5.27.113 | 18.11.2026 19:45 |
| Accounting | 3.0.212.9 | 20.11.2026 15:43 |
| AccountingCorp | 3.0.212.9 | 20.11.2026 15:43 |

У каждого `ProgramName` ровно один лист — цепочка линейная.

### Цепочка ЗУП

| Лист (версия X) | Подтверждён | Целевой релиз из `/info` | Платформа релиза | Платформа в пакете DevOps |
|---|---|---|---|---|
| 3.1.38.18 | 31.07.2026 | 3.1.38.40 | 8.3.27.1688 | 8.3.23.1997 |
| 3.1.38.40 | 04.08.2026 | 3.1.38.41 | 8.3.27.1688 | 8.3.23.1997 |
| 3.1.38.41 | 20.08.2026 | 3.1.38.69 | 8.3.27.1688 | 8.3.23.1997 |
| 3.1.38.69 | 02.09.2026 | 3.1.38.92 | 8.3.27.1688 | 8.3.23.1997 |
| 3.1.38.92 | 07.10.2026 | 3.1.38.123 | 8.3.27.1688 | 8.3.23.1997 |
| 3.1.38.123 | 21.10.2026 | 3.1.39.53 | 8.5.1.1150 | 8.3.23.1997 |
| 3.1.39.53 | 12.11.2026 | 3.1.39.87 | 8.5.1.1150 | 8.3.23.1997 |
| **3.1.39.87** | — (лист) | — | — | — |

3.1.38.151 в цепочке нет.

---

## 8. Выдача клиентам (`1C.ControlCenters`)

Эти правила не качают, а отдают уже скачанное. Они важны для постановки, потому что определяют, какой бинарник получит клиент.

### `update-api.1c.ru api /updates/info`

Транспорт `api -> WS_REST`, метод GET, `RelativeURL=/updates/info`, запись лога в файл (`AllowLog=File`).

| № | Команда | Условие | Параметры |
|---|---|---|---|
| 1 | setReasonPrefix | всегда | `[&programName, &fromVersions]` |
| 2 | Найти пакеты | всегда | `Turn="0"; Count="1"; Order="desc"; Type="1C.programUpdateBinary"; Code="200"; SenderReceiver=""; parametersJSON="&parametersFindBinary"; FetchParameters="Version"; InterruptSession="False"` |
| 3 | executeCode | всегда | `procSetInitialVersion` |
| 4 | putPackage (лист) | `НЕ &funcPackageFound` | `Type="&typeProgramVersion"; f="&f_.initiationProgramVersion"; FileName="&typeProgramVersion_&programName_&fromVersions_&session.sessionId"; InclAttributes="programName, versionNumber"` |
| 5 | setReasonPrefix | `&funcPackageFound` | `[&programName, &fromVersions > &Version]` |
| 6 | executeCode | `&funcPackageFound` | `procSetUpdateArchive` |
| 7 | Найти пакеты | `&funcPackageFound` | `Turn="0"; Count="1"; Order="desc"; Type="1C.programUpdateRequest"; Code="200"; SenderReceiver=""; parametersJSON="&parametersFindRequest"; FetchParameters="templatePath, updateFileName"; InterruptSession="False"` |
| 8 | executeCode | всегда | `procSetResponse` |

Параметры правила:

```json
// parametersFindBinary
[
	{"Имя": "programName", "Значение": "&ProgramName"},
	{"Имя": "&strictly", "Значение": "&fromVersions"}
]
// strictly = fromVersions (параметр участника)

// parametersFindRequest
[
	{"Имя": "programName", "Значение": "&ProgramName"},
	{"Имя": "actualVersion", "Значение": "&Version"}
]
```

```bsl
// funcPackageFound
СтруктураСессии.ПакетыКПодтверждению.Количество() > 0

// procSetInitialVersion
ЗаполнитьЗначенияСвойств(
	СтруктураСессии.ПараметрыПравила.Добавить()
	, Новый Структура("Имя, Значение"
		, вРег("InitialVersion")
		, ПолучитьПараметрПравила("fromVersions", СтруктураСессии, Истина)[0]
	)
);        
Version = ПолучитьПараметрПравила("Version", СтруктураСессии, Ложь);
Если Version.Количество() > 0 Тогда
	ЗаполнитьЗначенияСвойств(
		СтруктураСессии.ПараметрыПравила.Добавить()
		, Новый Структура("Имя, Значение"
			, вРег("VersionNumber")
			, Version[0]
		)
	);
КонецЕсли;

// procSetUpdateArchive
Файл = Новый Файл(СтруктураСессии.ПакетыКПодтверждению[0].Файл);
ЗаполнитьЗначенияСвойств(СтруктураСессии.ПараметрыПравила.Добавить()
	, Новый Структура("Имя, Значение", вРег("updateArchive"), Файл.Имя));

// procSetResponse
СтруктураОтвета = Новый Структура("programName, versionNumber, templatePath, updateFileName, updateArchive");
Для Каждого КлючИЗначение из СтруктураОтвета Цикл
	Значение = ПолучитьПараметрПравила(КлючИЗначение.Ключ, СтруктураСессии, Ложь);
	Значение = ?(Значение.Количество()=0, Неопределено, Значение[0]);
	СтруктураОтвета.Вставить(КлючИЗначение.Ключ, Значение);
КонецЦикла;
СтруктураСессии.Вставить("СтруктураОтвета", СтруктураОтвета);
СтруктураСессии.reason = 
	?(ЗначениеЗаполнено(СтруктураОтвета.versionNumber)
		, "Version exists"
		, "Version not exists but it may be later"
	);
```

Что происходит:

1. Клиент передаёт `programName` и `fromVersions` (свою версию).
2. Правило ищет **один** бинарник с `programName` и значением `FromVersions` равным версии клиента, порядок `desc` (по умолчанию — по дате получения, самый свежий скачанный первым).
3. Если бинарник найден — клиенту уходит `programName`, `versionNumber` (= `Version` бинарника), `templatePath`, `updateFileName`, `updateArchive` (имя файла).
4. Если не найден — создаётся лист для версии клиента (`initialVersion` = версия клиента), и цепочка `/info → /update → /download` потом сама скачает релиз для неё. Клиент получает «Version not exists but it may be later».
5. Параметров платформы или ветки правило от клиента не принимает.

### `update-api.1c.ru api /updates`

Транспорт `api -> WS_REST`, формат BINARY, метод GET, `RelativeURL=/updates`.

| № | Команда | Параметры |
|---|---|---|
| 1 | setReasonPrefix | `[&programName, &versionNumber]` |
| 2 | Найти пакеты | `Turn="0"; Count="1"; Order="desc"; Type="1C.programUpdateBinary"; Code="200"; SenderReceiver=""; parametersJSON="&parametersFindBinary"` |
| 3 | executeCode | `procSetResponse` |

`parametersFindBinary`: `programName = &programName`, `version = &versionNumber`. Находит бинарник по `Version` и отдаёт файл ZIP из хранилища.

---

## 9. Наблюдения для постановки

Что подтверждено кодом и данными:

1. **Развёртывание массива возможно в `/info` на шагах 9–11.** К этому моменту `jsonDocument` содержит весь ответ, включая `additionalReleaseUpdate`. Пакет `programUpdateInfo` создаётся одним `putPackage`.
2. **Целевой релиз определяет пара `programVersionUin` + `upgradeSequence`.** У 3.1.38.151 это `042b9dac…` + `373fd896…`, у 3.1.39.87 — `042b9dac…` + `0f82a1f3…`. `programVersionUin` у них совпал: это идентификатор исходной версии (3.1.38.123), а не релиза-цели.
3. **Каждый шаг после `/info` обрабатывает один пакет** (`Count=1`) и работает с параметрами правила через `ПолучитьПараметрПравила(…)[0]`. `/update` собирает массив `upgradeSequence` из **всех** значений параметра, поэтому в один info-пакет нельзя класть `upgradeSequence` двух релизов.
4. **Ветка 38 после 21.10 не опрашивается.** Лист 3.1.38.123 подтверждён ответом, у которого основной релиз 39.53. Новых листов ветки 38 нет.
5. **Лист подтверждается любым непустым `configurationVersion`.** Условие 24-часовой отсрочки срабатывает только когда обновлений нет (`НЕ criteriaInfo`).
6. **После скачивания лист создаётся от `actualVersion`.** Если скачать 3.1.38.151 как есть, появится лист 3.1.38.151. Его `/info` вернёт основной релиз 3.1.39.87, а раз бинарник 39.87 уже скачан, правила скачают его повторно: проверки «бинарник уже есть» нет ни в `/update`, ни в `/download BINARY`. Затем лист 3.1.39.87 уже существует (если он неподтверждён), цикл остановится. Подтверждено на данных: см. [03_dubli_i_zacikliwanie.md](./03_dubli_i_zacikliwanie.md).
   - Частичная защита от дублей есть только в `/programVersion initiation`: он не создаёт лист, если уже есть **неподтверждённый** лист той же версии. Подтверждённые листы он не учитывает.
7. **Клиент получает самый свежий по дате получения бинарник с его версией в `FromVersions`.** У бинарника 3.1.38.151 в `FromVersions` будут версии ветки 38 (в частности 3.1.38.123), у 3.1.39.87 — тоже 3.1.38.123 и 3.1.38.151. Какой из них клиент получит, зависит от того, какой скачан позже.
8. **Платформа в `programUpdateInfo`, `programUpdateRequest`, `programUpdateBinary` — константа `8.3.23.1997`.** Реальная платформа релиза (`8.3.27.1688` или `8.5.1.1150`) доступна только в `configurationUpdateResponse.platformVersion` / `additionalReleaseUpdate[].configurationUpdate.platformVersion`.

Что нужно проверить перед реализацией (в коде правил этого не видно):

1. **Семантика `Turn` и `Count` в «Найти пакеты».** Нужно понять, в каком порядке и по сколько пакетов правило обрабатывает, если у одного `ProgramName` одновременно несколько неподтверждённых пакетов одного типа. Сейчас в данных одновременных листов/инфо-пакетов одного `ProgramName` не бывает.
2. **Шаги 2 и 12 в `/info`.** Помечают «к подтверждению» **все** найденные неподтверждённые листы `ProgramName` и подтверждают их, а запрос идёт по `[0]`. Если в базе окажется два листа одного `ProgramName` (например HRM 39.87 и HRM 38.151), второй может быть подтверждён без собственного запроса.
3. **`jsonDocumentFetchAttributes` с `InclAttributes="configurationVersion, platformVersion"`.** Нужно проверить, ищет ли метод атрибуты по имени на любой глубине. Если да, при появлении `additionalReleaseUpdate` он мог бы взять значение не из `configurationUpdateResponse`. Сегодня для `configurationVersion` совпадение единственное в основном блоке, но в `additionalReleaseUpdate[].configurationUpdate` то же имя.
4. **Шаги подтверждения и отсрочки** (`rulePostpone`, `ruleCheckPostpone`, `confirmPackages`) — реализованы во внутренних модулях Коннектора; их код через метаданные недоступен, поведение описано по наблюдаемым данным.
5. **Как `ПолучитьПараметрПравила("platformVersion")` выбирает значение** при нескольких источниках (параметр пакета и реальная платформа из файла). По данным, берётся константа участника `8.3.23.1997`.

Побочное наблюдение, к задаче не относится: 12.11.2026 в 19:42 сессии `/getFiles (download patches)` завершились семью ошибками 500 (`Parameter 'updateFileUrl' is not specified in rules ...`). Правило патчей берёт `updateFileUrl` из параметров, которых у пакета `patchInfo` нет.
