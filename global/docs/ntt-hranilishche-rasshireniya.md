# НТТ — хранилища расширений

Источник: проект `NTT` (обновлено 2026-11-05). Пароль хранилища в git не хранить. Платформа на VM для этих хранилищ: **8.5.1.1302** (`/opt/1cv8/arm64/8.5.1.1302/`).

Общий пользователь хранилищ (без пароля): `icpm-vm-esk02@v8_NTT_Trade`. ИБ: `v8_NTT_Trade`.

## Расширение `НТТ`

| | |
|---|---|
| Имя расширения | `НТТ` |
| Каталог выгрузки в файлы | `NTT/conf_ext_НТТ` |
| URL хранилища | `http://repository.profaliance.ru/8.5.1.1302/conf.1ccr/v8_NTT_Trade_conf_ext_НТТ` |
| Пользователь хранилища | `icpm-vm-esk02@v8_NTT_Trade` |

Прежний URL на `8.3.27.2074/.../v8_NTT_Trade_conf_ext_НТТ` устарел. Перепривязка уже подключённой ИБ через `/ConfigurationRepositoryBindCfg` не работает («Конфигурация не пустая») — отключить от старого хранилища в конфигураторе и подключить к новому.

## Расширение `АдаптерСДГУТ`

| | |
|---|---|
| Имя расширения | `АдаптерСДГУТ` |
| Каталог выгрузки в файлы | `NTT/conf_ext_АдаптерСДГУТ` |
| URL хранилища | `http://repository.profaliance.ru/8.5.1.1302/conf.1ccr/v8_NTT_Trade_conf_ext_АдаптерСДГУТ` |
| Пользователь хранилища | `icpm-vm-esk02@v8_NTT_Trade` |

Партии из отклика логиста (`DOCUMENT_ORDER` / NoteOrder): одна строка `Line-Item` → одна строка РТУ (номенклатура, количество, `Batch` / даты производства и срока годности); склейка партий по номенклатуре/коду строки недопустима. Код: `сдгут_ВходящиеПакеты` (`ЗаполнитьТовары`, `ЗаполнитьСтроку`).

## CLI

DESIGNER: `/ConfigurationRepositoryF` + URL, `/ConfigurationRepositoryN` + пользователь, пароль — локально (не в репозитории). Для операций с расширением — `-Extension НТТ` или `-Extension АдаптерСДГУТ`. Бинарник: `/opt/1cv8/arm64/8.5.1.1302/1cv8`.

См. также: [hranilishche-zahvat-i-chastichnaya-zagruzka-cli.md](./hranilishche-zahvat-i-chastichnaya-zagruzka-cli.md), [connectorapi-endpoints.md](./connectorapi-endpoints.md) (`ntt_trade_vm`).
