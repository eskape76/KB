# Поле `additionalReleaseUpdate` в ответе `/info` update-api.1c.ru

Данные на 2026-11-20. Запросы к `https://update-api.1c.ru/update-platform/programs/update/info` выполнены вручную (скрипт [probe_update_api_info.py](./scripts/probe_update_api_info.py)) тем же телом, что собирает правило `/info` в DevOps. Метод анонимный, логин и пароль не нужны.

## 1. Что это за поле

В ответе `/info` 1С отдаёт:

- `configurationUpdateResponse` — **основной** (рекомендуемый) релиз;
- `platformUpdateResponse` — рекомендуемая платформа для основного релиза;
- `additionalReleaseUpdate[]` — **дополнительные** релизы, которые 1С предлагает наряду с основным. У каждого элемента свои `configurationUpdate` и `platformUpdate`;
- `currentReleasePlatformUpdate` — обновление платформы в текущем релизе (в наших ответах всегда `null`);
- `currentReleaseSupportEndDate` — дата окончания поддержки текущего релиза клиента.

Отличия в названиях ключей:

| В основном блоке | В элементе `additionalReleaseUpdate[]` |
|---|---|
| `configurationUpdateResponse` | `configurationUpdate` |
| `platformUpdateResponse` | `platformUpdate` |

## 2. Ответ для ЗУП, версия клиента 3.1.38.123 (2026-11-20)

Запрос: `programName=HRM`, `versionNumber=3.1.38.123`, `platformVersion=8.3.27.2342`, `updateType=NewConfigurationAndOrPlatform`.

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

Главное:

- Основной релиз — 3.1.39.87 (платформа 8.5.1.1150).
- В `additionalReleaseUpdate` один элемент — 3.1.38.151 (платформа 8.3.27.1688, поддержка до 2027-08-31).
- `upgradeSequence` у релизов разные: основной `0f82a1f3-…`, дополнительный `373fd896-…`.
- `programVersionUin` у обоих `042b9dac-…`, то есть это идентификатор исходной версии (3.1.38.123), а не целевого релиза.

## 3. Серия проверочных запросов

| № | Версия клиента | `platformVersion` в запросе | `updateType` | Основной релиз | `additionalReleaseUpdate` |
|---|---|---|---|---|---|
| 1 | 3.1.38.123 | 8.3.23.1997 (как в DevOps) | NewConfigurationAndOrPlatform | 3.1.39.87 | **3.1.38.151** |
| 2 | 3.1.38.123 | 8.3.27.2342 | NewConfigurationAndOrPlatform | 3.1.39.87 | **3.1.38.151** |
| 3 | 3.1.38.123 | 8.3.27.2342 | NewConfigurationOnly | HTTP 400, значение не входит в enum `UpdateType` | — |
| 4 | 3.1.38.151 | 8.3.27.2342 | NewConfigurationAndOrPlatform | 3.1.39.87 | пусто (`[]`) |
| 5 | 3.1.38.123 | 8.5.1.1150 | NewConfigurationAndOrPlatform | 3.1.39.87 | **3.1.38.151** |

Выводы:

1. Платформа в запросе на ответ не влияет: результат одинаковый для 8.3.23, 8.3.27 и 8.5. Менять `PlatformVersion` участника бессмысленно.
2. `updateType` менять нельзя: единственное рабочее значение — `NewConfigurationAndOrPlatform`.
3. От 3.1.38.151 дополнительных релизов нет. Для старой ветки 1С предлагает дополнительный релиз только клиенту, который стоит ниже него.

## 4. Что показала история пакетов DevOps

Просмотрены все 339 успешных пакетов `1C.programUpdateInfo` ([данные](./data/scan_programUpdateInfo_files_2026-11-20.txt)).

- Поле с элементами встречалось в **23** ответах: ЗУП (в мае и сентябре 2025), ARAutomation (август 2025), Trade (август 2025).
- В 2026 году для ЗУП оно всегда было пустым. Последнее непустое для ЗУП — 02.09.2025 (версия клиента 3.1.34.58).
- На 21.10.2026 для запроса от 3.1.38.123 оно было пустым, потому что 3.1.38.151 тогда не существовал. Для 3.1.38.123 `/info` после этого не вызывался: лист был подтверждён ответом с 3.1.39.53.
- Правило `/info` сохраняет в файл пакета **весь ответ**, включая `additionalReleaseUpdate`, но в параметры пакета кладёт только данные основного блока.

Пример из 2025 года (ЗУП, клиент 3.1.23.20; основной релиз 3.1.33.19 на платформе 8.3.24.1548):

- в `additionalReleaseUpdate` пришёл релиз 3.1.30.197 (последний релиз старой ветки на платформе 8.3.24.1548, поддержка до 31.08.2025);
- у основного релиза и у дополнительного разные списки `upgradeSequence`.

То есть 1С использует это поле для «последнего релиза старой ветки», когда основной релиз уже требует новую платформу.

## 5. Как поле соотносится с нашей задачей

Для ЗУП ветки 3.1.38.x (платформа 8.3.27) и 3.1.39.x+ (платформа 8.5):

- основной релиз, который рекомендует 1С, — всегда из новой ветки (39);
- релиз старой ветки (38) приходит как `additionalReleaseUpdate`, пока клиент стоит ниже последнего релиза этой ветки;
- последний релиз 38 на сегодня — 3.1.38.151;
- чтобы скачать его, нужен второй вызов `/update` с парой `programVersionUin` + `upgradeSequence` именно из элемента `additionalReleaseUpdate`.

Сам вызов `/update` с этой парой я **не выполнял**: он требует логин и пароль 1С и создаёт пакеты в DevOps. Что вернёт `/update` для `373fd896-…`, проверить ещё предстоит (см. [04_postanovka_chernovik.md](./04_postanovka_chernovik.md)).
