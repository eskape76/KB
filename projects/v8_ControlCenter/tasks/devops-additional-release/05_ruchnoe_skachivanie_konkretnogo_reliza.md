# Ручное скачивание конкретного релиза через DevOps

Проверено на ЗУП **3.1.38.151** (2026-11-22). Правила коннектора не менялись: создаётся один неподтверждённый пакет `1C.programUpdateInfo` с нужной парой `programVersionUin` + `upgradeSequence`, дальше отрабатывают штатные `/update` (раз в 60 с) и `/download BINARY` (раз в 60 с).

## Когда это нужно

Штатная цепочка берёт только **основной** релиз из `configurationUpdateResponse`. Дополнительный релиз из `additionalReleaseUpdate[]` (для ЗУП — ветка 3.1.38 на платформе 8.3.27, пока основной уже 3.1.39+ на 8.5) сам не скачивается. Разовый обход — ручной info-пакет.

## Что определяет целевой релиз

Не номер версии в request, а пара из ответа `/info`:

| Поле | Смысл |
|---|---|
| `programVersionUin` | идентификатор **исходной** версии клиента (точки проверки) |
| `upgradeSequence` | UUID шага(ов) обновления до **целевого** релиза |

У основного и дополнительного релизов `programVersionUin` часто совпадает, `upgradeSequence` — разный.

Пример для клиента `3.1.38.123` на 2026-11-20/22:

| Цель | Откуда в `/info` | `upgradeSequence` |
|---|---|---|
| 3.1.39.87 | `configurationUpdateResponse` | `0f82a1f3-75a8-4742-9bc0-dd0ace4a4e0a` |
| 3.1.38.151 | `additionalReleaseUpdate[].configurationUpdate` | `373fd896-f9fa-448a-a1f4-1c65e8e05b7e` |
| оба | | `programVersionUin` = `042b9dac-b1ff-42f5-9344-f40876e17f00` |

Актуальные UIN снимать живым запросом:

```bash
cd ~/Documents/Cursor/v8_SelfStorage_Acc
python3 ~/Documents/Cursor/v8_ControlCenter/tasks/devops-additional-release/scripts/probe_update_api_info.py \
  --program HRM --version 3.1.38.123 --platform 8.3.27.2342
```

## Предусловия

1. Binary нужной версии ещё нет (`1C.programUpdateBinary`, `programName` + `Version`, `Результат=200`).
2. Нет **других** неподтверждённых `1C.programUpdateInfo` по этой программе: `/update` берёт `Count=1` (по коду, старые раньше). Иначе очередь съест чужой пакет.
3. Basic-учётку DevOps в shell снимать:

```bash
env -u OFFICE_EKARASEV_PASSWORD -u CONNECTOR_HTTP_PASSWORD -u CONNECTOR_HTTP_USER \
  python3 scripts/connectorapi_1c.py --profile devops --timeout 180 \
  code-file ~/Documents/Cursor/v8_ControlCenter/tasks/devops-additional-release/scripts/<файл>.bsl
```

## Как сделать

### 1. Собрать JSON «как ответ `/info`», но с нужной целью

Правило `/update` читает из **файла** пакета:

- `configurationUpdateResponse.programVersionUin`
- `configurationUpdateResponse.upgradeSequence` (массив)
- `configurationUpdateResponse.platformVersion`
- `versionNumber` (исходная точка, не цель)

Для дополнительного релиза блок `additionalReleaseUpdate[].configurationUpdate` копируют **в** `configurationUpdateResponse` (имена полей основного блока).

Минимальный каркас:

```json
{
  "errorName": null,
  "errorMessage": null,
  "configurationUpdateResponse": {
    "configurationVersion": "3.1.38.151",
    "size": 96262315,
    "platformVersion": "8.3.27.1688",
    "upgradeSequence": ["373fd896-f9fa-448a-a1f4-1c65e8e05b7e"],
    "programVersionUin": "042b9dac-b1ff-42f5-9344-f40876e17f00",
    "supportEndDate": "2027-08-31"
  },
  "platformUpdateResponse": null,
  "additionalReleaseUpdate": [],
  "versionNumber": "3.1.38.123"
}
```

Голый `programUpdateRequest` с номером версии без ответа `/update` **не** создать: нужна `updateFileUrl` из API 1С.

### 2. Создать пакет в DevOps

Скрипт-эталон: [create_hrm_38_151_info_package.bsl](./scripts/create_hrm_38_151_info_package.bsl).

Пакет:

| Реквизит / параметр | Значение |
|---|---|
| Тип | `1C.programUpdateInfo` |
| `Результат` | `200` |
| `Подтвержден` | пустая дата |
| `PackagesFormat` | `REST` |
| Источник | `ЭтаБаза.1C.UpdatesSessionStorage` |
| Приёмник | `1C.HRM` (или участник нужной конфигурации) |
| Файл | JSON в `\\icpm-fs01.profaliance.ru\Connector\v8_DevOps\1СUpdatesSessionStorage\Ok\ГГГГ\ММ\ДД\` |
| Параметры | `programName`, `versionNumber` (исходная), `platformVersion`, `upgradeSequence`, `programVersionUin` |

Проверка: [verify_hrm_38_151_info_package.bsl](./scripts/verify_hrm_38_151_info_package.bsl).

### 3. Дождаться цепочки

| Правило | Расписание | Действие |
|---|---|---|
| `/update` | каждые **60 с** | info → POST `/programs/update/` → `programUpdateRequest`, confirm info |
| `/download BINARY` | каждые **60 с** | request → ZIP → `programUpdateBinary`, затем `startInitiative` с `initialVersion = actualVersion` |

У `/update` и `/download BINARY` **нет** `ruleCheckPostpone`. Отсрочка `rulePostpone` есть только у `/info` и на ручной info-пакет не влияет.

### 4. Контроль результата

Ожидаемая хронология (факт 22.11.2026 для 38.151):

1. info подтверждён;
2. request с `actualVersion` / `templatePath` на целевой релиз;
3. binary `HRM_<версия>_….ZIP`, `Результат=200`;
4. новый лист `1C.programVersion` с `versionNumber =` скачанной версии (неподтверждённый).

## Побочный эффект

После скачивания `/download BINARY` создаёт лист от `actualVersion`. Его `/info` снова предложит **основной** релиз (для 38.151 это 39.87). Без защиты «binary уже есть» возможен **один лишний** повторный download уже имеющегося binary. На прогоне 22.11.2026 дубля 39.87 сразу не появилось (лист 38.151 ещё ждал `/info`).

Проверка «уже скачано» в правила сознательно не добавлялась (достаточно терпимого разового дубля).

## Проверка ожидания актуальной ветки

После ручного скачивания 38.151 (снимок 22.11.2026 ~19:36):

| Объект | Состояние |
|---|---|
| Binary `3.1.39.87` | один, `res=200`, с 12.11.2026; в `FromVersions` есть `3.1.38.151` |
| Binary `3.1.38.151` | скачан 22.11.2026 19:31 |
| Лист `3.1.39.87` | неподтверждён → `/info` ждёт следующий релиз **от 39.87** |
| Лист `3.1.38.151` | тоже неподтверждён (побочный) |
| Активный `rulePostpone` | нет |
| Очередь info/request HRM | пуста |

Скрипты проверки: [probe_hrm_39_87_wait_state.bsl](./scripts/probe_hrm_39_87_wait_state.bsl), [probe_schedules_and_postpone.bsl](./scripts/probe_schedules_and_postpone.bsl).

## Чего не делать

- Не подставлять в info `upgradeSequence` основного релиза, если нужна ветка из `additionalReleaseUpdate`.
- Не создавать несколько неподтверждённых info по одной программе без контроля очереди.
- Не ждать, что смена `platformVersion` участника DevOps переключит ветку 1С — на ответ `/info` это не влияет.
- Не класть проверку «binary есть → не создавать лист» в `/programVersion initiation` по `initialVersion`: после первого скачивания binary уже есть, и лестница следующих релизов сломается. Если понадобится идемпотентность — в `/download BINARY` по `actualVersion` (см. [03_dubli_i_zacikliwanie.md](./03_dubli_i_zacikliwanie.md) §5.1).
