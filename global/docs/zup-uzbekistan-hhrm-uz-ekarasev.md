# ЗУП Узбекистан — локальная ИБ `hhrm_uz_ekarasev`

Локальная копия ЗУП Узбекистан на Ubuntu VM (Parallels): восстановление из `.dt`, привязка к stage-хранилищу, XML-выгрузка в проект ЗУПХХ. Зафиксировано: **2026-12-02**.

Связано: [lokalnaya-virtualka.md](./lokalnaya-virtualka.md), [vosstanovlenie-ib-iz-dt-ubuntu-vm.md](./vosstanovlenie-ib-iz-dt-ubuntu-vm.md), [vygruzka-konfiguracii-v-fayly-ubuntu-vm.md](./vygruzka-konfiguracii-v-fayly-ubuntu-vm.md), [hranilishche-zahvat-i-chastichnaya-zagruzka-cli.md](./hranilishche-zahvat-i-chastichnaya-zagruzka-cli.md), [macos-zagruzki.md](./macos-zagruzki.md).

---

## ИБ и кластер

| Параметр | Значение |
|----------|----------|
| Имя ИБ (`Ref`) | `hhrm_uz_ekarasev` |
| PostgreSQL `db-name` | `hhrm_uz_ekarasev` |
| Подключение с Mac | `Srvr=ubuntu:1541;Ref=hhrm_uz_ekarasev` |
| Подключение на VM | `Srvr=localhost;Ref=hhrm_uz_ekarasev` |
| UUID ИБ (на момент 2026-12-02) | `3306acec-6508-4f7e-af7a-041cf80963f5` |
| UUID кластера | `ba6ad05a-a1cb-4930-8ac4-4118553508d7` (`ubuntu:1541`) |
| Платформа кластера на VM | **8.5.1.1302** (`/opt/1cv8/arm64/8.5.1.1302/`) |
| Рядом на диске | также `8.3.27.2074` — кластер её **не** использует |
| Регламентные задания | `scheduled-jobs-deny=on` (копия, обмены/рассылки не должны стартовать) |
| HTTP / connectorapi | **не** публиковалось |

Актуальные UUID кластера/ИБ при сомнении брать через `rac localhost:1545 cluster list` / `infobase summary list`.

---

## Пользователи ИБ

| Параметр | Значение |
|----------|----------|
| Администратор для DESIGNER / CLI | `Субботин Павел` |
| Пароль | пустой (ключ `/P` **не** указывать) |

После restore из `.dt` в `v8users` было 28 пользователей. Пароли PostgreSQL и 1С в git **не** хранить.

---

## Источник данных (`.dt`)

| Параметр | Значение |
|----------|----------|
| Файл на Mac | `~/Yandex.Disk.localized/Загрузки/zup_uz_20261202.dt` (~613 МБ) |
| Путь на VM | `/media/psf/Yandex.Disk.Downloads/zup_uz_20261202.dt` |
| Инструмент | `ibcmd infobase create … --create-database --restore=…` затем `rac infobase create` на существующую PG-базу |
| Размер PG после restore | ~1083 МБ |
| Размер PG после BindCfg | ~1552 МБ |

Дамп при восстановлении уже был связан с **другим** хранилищем: перед привязкой к stage выполнен `/ConfigurationRepositoryUnbindCfg -force` (локальное отключение).

---

## Хранилище конфигурации (stage)

| Параметр | Значение |
|----------|----------|
| URL | `http://repository.profaliance.ru/8.5.1.1302/conf.1ccr/hhhrm_uz_karasev_stage` |
| Пользователь | `icpm-vm-esk02@hhhrm_uz_karasev_stage` |
| Пароль хранилища | пустой (`/ConfigurationRepositoryP` **не** указывать) |
| Подключение | `/ConfigurationRepositoryBindCfg -forceBindAlreadyBindedUser -forceReplaceCfg` |
| Проверка | `/ConfigurationRepositoryReport` → «Отчет успешно построен»; версия хранилища **1**, конфигурация **3.1.37.1** |

### Платформа в URL

Владелец передал URL с сегментом **`8.3.27.2342`**. На Ubuntu VM кластер работает на **`8.5.1.1302`**, поэтому в URL и в DESIGNER используется **`8.5.1.1302`**, не `8.3.27.2342` и не `8.3.27.2074`.

Паттерн как у stage ЗУП ХХ / НТТ: сегмент версии в `repository.profaliance.ru/<platform>/conf.1ccr/…` должен совпадать с платформой клиента/кластера на VM.

---

## XML в проекте ЗУПХХ

| Параметр | Значение |
|----------|----------|
| Каталог на Mac | `~/Documents/Cursor/ЗУПХХ/hrm_dev_uz` |
| Путь на VM | `/media/psf/Documents/Cursor/ЗУПХХ/hrm_dev_uz` |
| Объём | ~2.1–2.3 ГБ |
| Выгрузка | `DESIGNER /DumpConfigToFiles` → staging `/tmp/…` → очистка цели → `cp -a` |

Без `/ConfigurationRepositoryF` + `/ConfigurationRepositoryN` в логе выгрузки бывает «Соединение с хранилищем конфигурации не установлено» при успешном dump (exit 0). Для операций хранилища F/N обязательны — см. [hranilishche-zahvat-i-chastichnaya-zagruzka-cli.md](./hranilishche-zahvat-i-chastichnaya-zagruzka-cli.md).

---

## CLI шпаргалка

Платформа: `/opt/1cv8/arm64/8.5.1.1302/1cv8`.

```text
/S"ubuntu:1541/hhrm_uz_ekarasev"
/N"Субботин Павел"
/ConfigurationRepositoryF http://repository.profaliance.ru/8.5.1.1302/conf.1ccr/hhhrm_uz_karasev_stage
/ConfigurationRepositoryN icpm-vm-esk02@hhhrm_uz_karasev_stage
```

Без `/P` и без `/ConfigurationRepositoryP`.

---

## Публикация connectorapi (2026-12-09)

| Параметр | Значение |
|----------|----------|
| URL | `http://10.211.55.4/hhrm_uz_ekarasev/hs/connectorapi/execquery` |
| Токен | `3aa65bfa-0fc8-42f8-9b7a-9300ce38f0bb` |
| Профиль CLI | `hhrm_uz_vm` в [connectorapi-endpoints.md](./connectorapi-endpoints.md) |
| `default.vrd` | `/var/www/hhrm_uz_ekarasev/default.vrd` (`Usr=Субботин Павел`, пустой `Pwd`) |
| SessionStorage | `/tmp/connector/hhrm_uz_ekarasev/sessionStorage` (пишет rphost/`usr1cv8`) |

Проверка без токена: `code 500`, нет параметра `token`. С токеном до заливки правила: `API rules not found`. После заливки правила: `code 200`.

## Что ещё открыто

- Синхронизация с git (только файлы в `hrm_dev_uz`)
- Linux-фикс ядра Коннектора в УЗ (пути + COM на REST `putPackage`) — **сделан** 2026-12-09, см. `ЗУПХХ/OCS-17217/NOTE-linux-connector-uz.md`; SOAP/разбор XML и пути в `ххИнтеграцияEDP` на Linux ещё не закрыты; ХХ пока не трогать

*Документ: `knowledgebase/docs/`. UUID и размеры могут меняться — сверять через `rac` / `pg_database_size`.*
