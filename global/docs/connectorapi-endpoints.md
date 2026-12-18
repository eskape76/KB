# connectorapi — известные endpoints

Базовый путь HTTP-сервиса расширения **Коннектор** (`RootURL` = `connectorapi`):

`/hs/connectorapi/execquery`

Метод: **POST**, тело JSON (`query` и/или `executeCode`), токен в query: `?token=…` (первый параметр — `?`, не `&`).

Клиент: `v8_SelfStorage_Acc/scripts/connectorapi_1c.py` (`--profile` или `CONNECTOR_BASE` / `CONNECTOR_TOKEN`).

---

## Office (production)

| Профиль | База | URL |
|--------|------|-----|
| `ekarasev` (по умолчанию в скрипте) | ИП Карасева Н.Н. | `http://office.profaliance.ru/v8_EKarasev_Acc/hs/connectorapi/execquery` |
| `profaliance` | ООО Центр Внедрения Профальянс | `http://office.profaliance.ru/v8_Profaliance_Acc/hs/connectorapi/execquery` |
| `profaliance_hrm25` | ЗУП 25 Профальянс (`v8_Profaliance_HRM25`) | `http://office.profaliance.ru/v8_Profaliance_HRM25/hs/connectorapi/execquery` — **проверено** 2026-07 |
| `uff` | УФФ (`v8_ICPUFF`), связана с бухгалтерией | `http://office.profaliance.ru/v8_ICPUFF/hs/connectorapi/execquery` — **проверено** 2026-08 |
| `devops` | DevOps (центр управления) | `http://office.profaliance.ru/devops/hs/connectorapi/execquery` — **проверено** 2026-10 |

HTTP Basic: логин `jobDataTransfer`, пароль — `OFFICE_EKARASEV_PASSWORD` (или `CONNECTOR_HTTP_*`).
У профиля `uff` свой Basic в скрипте (общий office-пароль на этой базе не подходит).

**DevOps:** Basic **не использовать**. Токена профиля достаточно. Если в shell задан `OFFICE_EKARASEV_PASSWORD`, скрипт шлёт Basic → возможна блокировка `jobDataTransfer`. Снимать: `env -u OFFICE_EKARASEV_PASSWORD -u CONNECTOR_HTTP_PASSWORD -u CONNECTOR_HTTP_USER`. Актуальные релизы типовых — [devops-aktualnye-relizy-tipovyh-konfiguracij-1c.md](./devops-aktualnye-relizy-tipovyh-konfiguracij-1c.md).

Токены заданы в профилях скрипта (не коммитить новые секреты в git).

Проверка DevOps:

```bash
cd ~/Documents/Cursor/v8_SelfStorage_Acc
env -u OFFICE_EKARASEV_PASSWORD -u CONNECTOR_HTTP_PASSWORD -u CONNECTOR_HTTP_USER \
  python3 scripts/connectorapi_1c.py --profile devops query 'выбрать первые 1
|
|	1 Поле'
```

Проверка ЗУП 25 HRM25 (токен `cursor`):

```bash
python3 scripts/connectorapi_1c.py --profile profaliance_hrm25 query 'выбрать первые 1 1 Поле'
```

Проверка УФФ:

```bash
python3 scripts/connectorapi_1c.py --profile uff query 'выбрать первые 1 1 Поле'
```

---

## SelfStorage PROD (scloud / darkwing)

Боевая публикация SelfStorage на `wap01.scloud.ru` (не office, не Parallels VM).

| Поле | Значение |
|------|----------|
| Профиль скрипта | `darkwing_prod` |
| Публикация (ws) | `https://wap01.scloud.ru/28/darkwing_7d112a6f-db8c-463a-b630-0c14d1515da7/` |
| connectorapi | `https://wap01.scloud.ru/28/darkwing_7d112a6f-db8c-463a-b630-0c14d1515da7/hs/connectorapi/execquery` |
| HTTP Basic | логин `darkwing`, пароль в профиле скрипта (`http_user` / `http_password`) |
| Токен коннектора | в профиле `darkwing_prod` (не `cursor`) |
| Realm | `1C Login` (Angie → Apache `prod-general-web-apache-60`) |

**Проверено** 2026-08: публикация 200, execquery + Client Bridge (открытие `Справочник.Организации.Форма.ФормаОрганизации`).

Логин 1С вида «Карасев Евгений Сергеевич» для этой публикации **не** подходит — только `darkwing` (+ токен для API).

Проверка:

```bash
cd ~/Documents/Cursor/v8_SelfStorage_Acc
# не подмешивать office Basic из shell
env -u OFFICE_EKARASEV_PASSWORD -u CONNECTOR_HTTP_PASSWORD -u CONNECTOR_HTTP_USER \
  python3 scripts/connectorapi_1c.py --profile darkwing_prod query 'выбрать первые 1 1 Поле'
```

Client Bridge (EPF открыта в этом клиенте):

```bash
python3 scripts/prepare_clientbridge_json.py team/projects/client-bridge/examples/ping_server.json \
  | env -u OFFICE_EKARASEV_PASSWORD -u CONNECTOR_HTTP_PASSWORD -u CONNECTOR_HTTP_USER \
    python3 scripts/connectorapi_1c.py --profile darkwing_prod json /dev/stdin
```

Форма организации в этой базе: `Справочник.Организации.Форма.ФормаОрганизации` (не `ФормаЭлемента`).

---

## Parallels VM (`10.211.55.4`)

| Профиль | База | URL | Токен (типично) |
|--------|------|-----|-----------------|
| `selfstorage_vm` | v8_SelfStorage_Attached | `http://10.211.55.4/v8_SelfStorage_Attached/hs/connectorapi/execquery` | `cursor` |
| `hhhrm_vm` | hhhrm_31_karasev (ЗУП) | `http://10.211.55.4/hhhrm_31_karasev/hs/connectorapi/execquery` | `cursor` — **опубликовано** на VM (2026-05) |
| `hhhrm_dubai_vm` | hhhrm_dubai_karasev (ЗУП Dubai preprod) | `http://10.211.55.4/hhhrm_dubai_karasev/hs/connectorapi/execquery` | `cursor` — **опубликовано** на VM (2026-06) |
| `pir_controlcenter_vm` | v8_Pir_ControlCenter (контрольный центр пир инвест) | `http://10.211.55.4/v8_Pir_ControlCenter/hs/connectorapi/execquery` | `cursor` — **опубликовано** на VM (2026-05) |
| `ntt_trade_vm` | v8_NTT_Trade (УТ НТТ / ОптиТрейд, адаптер СДГУТ) | `http://10.211.55.4/v8_NTT_Trade/hs/connectorapi/execquery` | `cursor` — **проверено** 2026-08 |
| `hhrm_uz_vm` | hhrm_uz_ekarasev (ЗУП Узбекистан, OCS-17217) | `http://10.211.55.4/hhrm_uz_ekarasev/hs/connectorapi/execquery` | `3aa65bfa-0fc8-42f8-9b7a-9300ce38f0bb` — **опубликовано** на VM (2026-12-09) |

Публикация Apache: `http://10.211.55.4/v8_NTT_Trade/`, `default.vrd` → `/var/www/v8_NTT_Trade/default.vrd` (Usr/Pwd 1С зашиты). Расширения на ИБ: **Коннектор**, **АдаптерСДГУТ** (исходники в репо `NTT`: `conf_ext_Коннектор/`, `conf_ext_АдаптерСДГУТ/`).

ЗУП УЗ: `http://10.211.55.4/hhrm_uz_ekarasev/`, `default.vrd` → `/var/www/hhrm_uz_ekarasev/default.vrd` (Usr `Субботин Павел`, пустой Pwd). Коннектор в **основной** конфигурации (не расширение). SessionStorage на VM: `/tmp/connector/hhrm_uz_ekarasev/sessionStorage` (создаёт/пишет `usr1cv8` / rphost; каталог под `/tmp/connector` принадлежит `usr1cv8`).

Проверка:

```bash
cd ~/Documents/Cursor/v8_SelfStorage_Acc
env -u OFFICE_EKARASEV_PASSWORD -u CONNECTOR_HTTP_PASSWORD -u CONNECTOR_HTTP_USER \
  python3 scripts/connectorapi_1c.py --profile selfstorage_vm query 'выбрать первые 1 Ссылка из Справочник.Организации'
env -u OFFICE_EKARASEV_PASSWORD -u CONNECTOR_HTTP_PASSWORD -u CONNECTOR_HTTP_USER \
  python3 scripts/connectorapi_1c.py --profile hhhrm_vm query 'выбрать первые 1 1 Поле'
env -u OFFICE_EKARASEV_PASSWORD -u CONNECTOR_HTTP_PASSWORD -u CONNECTOR_HTTP_USER \
  python3 scripts/connectorapi_1c.py --profile pir_controlcenter_vm query 'выбрать первые 1 1 Поле'
env -u OFFICE_EKARASEV_PASSWORD -u CONNECTOR_HTTP_PASSWORD -u CONNECTOR_HTTP_USER \
  python3 scripts/connectorapi_1c.py --profile ntt_trade_vm query 'выбрать первые 1 1 Поле'
env -u OFFICE_EKARASEV_PASSWORD -u CONNECTOR_HTTP_PASSWORD -u CONNECTOR_HTTP_USER \
  python3 scripts/connectorapi_1c.py --profile hhrm_uz_vm query 'выбрать первые 1 1 Поле'
```

Профили VM **не** используют HTTP Basic office. Если в shell задан `OFFICE_EKARASEV_PASSWORD`, скрипт шлёт Basic на VM → **401**.

Переопределение:

```bash
export CONNECTOR_BASE='http://10.211.55.4/hhhrm_31_karasev/hs/connectorapi/execquery'
export CONNECTOR_TOKEN=cursor

export CONNECTOR_BASE='http://10.211.55.4/v8_Pir_ControlCenter/hs/connectorapi/execquery'
export CONNECTOR_TOKEN=cursor

export CONNECTOR_BASE='http://10.211.55.4/v8_NTT_Trade/hs/connectorapi/execquery'
export CONNECTOR_TOKEN=cursor
```

---

## ЗУП HH vs расширение Коннектор (важно для агентов)

| База | Ядро коннектора | HTTP-сервис | Откуда в конфигурации |
|------|-----------------|-------------|------------------------|
| `v8_SelfStorage_Attached`, office | **`Коннектор`** | `КоннекторAPI` | расширение `connector_extension` |
| **`hhhrm_31_karasev`**, **`hhhrm_dubai_karasev`** | **`КоннекторCore`** | `КоннекторAPI` | **встроено в конфигурацию ЗУП**, не расширение |

В ЗУП HH вызовы идут через **`КоннекторCore.ВыполнитьМетод`**, **`КоннекторCore.ПолучитьСтруктуруСессии`**, **`КоннекторJSON`**. Не путать с общим модулем **`Коннектор`** из расширения.

CSV в HTTP-ответе на ЗУП HH: встроенный **`КоннекторAPI.ВыполнитьМетод`** не подмешивает `S.СтруктураОтвета` в JSON (в расширении это есть). Для CSV — явная запись в `S.HTTPСервисОтвет` или доработка `КоннекторAPI` — см. [connectorapi-execquery.md](./connectorapi-execquery.md#зуп-hh-konnektorcore-csv-в-ответе).

---

## Предусловия на VM

1. Apache + модуль 1С (`wsap24`), публикация ИБ — см. [publikaciya-ib-ubuntu-apache.md](./publikaciya-ib-ubuntu-apache.md).
2. В `default.vrd`: `<httpServices publishByDefault="true" publishExtensionsByDefault="true"/>` и **`Usr` / `Pwd` в атрибуте `ib`** (учётная запись 1С для сеанса публикации; при новой публикации connectorapi на VM — **предлагать** зашить логин/пароль в vrd).
3. В справочниках коннектора — правило API с `RelativeURL` = `/execquery`, метод POST, токен участника (`external`, `procExecQuery` и т.д.).
   - **SelfStorage / office:** расширение **Коннектор** (`connector_extension`).
   - **ЗУП HH (`hhhrm_*`):** коннектор **в конфигурации** (`КоннекторCore` + `КоннекторAPI`), отдельное расширение не нужно.

---

*Обновлять таблицу при появлении новых публикаций.*
