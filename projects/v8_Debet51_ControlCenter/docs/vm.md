# v8_Debet51_ControlCenter на локальной VM (Ubuntu)

## Информационная база

| Параметр | Значение |
|----------|----------|
| Имя в кластере | `v8_Debet51_ControlCenter` |
| Строка ИБ (на VM) | `Srvr="localhost";Ref="v8_Debet51_ControlCenter"` |
| Кластер (с Mac) | `ubuntu:1541` / `Srvr="ubuntu:1541";Ref="v8_Debet51_ControlCenter"` |
| СУБД | PostgreSQL, БД `v8_Debet51_ControlCenter` |
| VM | `ssh ubuntu` → `10.211.55.4` |
| Платформа | 8.3.27.2074 arm64 |

## Хранилище основной конфигурации

ИБ на Ubuntu **снова подключена** к хранилищу основной конфигурации (Дебет51 / ControlCenter). Сервер хранилища доступен **только при включённом VPN** к инфраструктуре Дебет51 (`VPN dt51`).

| Параметр | Значение |
|----------|----------|
| Адрес | `tcp://dt51-1c01.dt51.lan:1543/v82_ControlCenter` |
| Пользователь хранилища | `icpm-vm-esk02@v8_Debet51_ControlCenter` |
| Пароль | пустой (не указывать `/ConfigurationRepositoryP`) |
| Платформа клиента/кластера VM | **8.5.1** — порт **1543** обязателен; URL **без** порта может попасть на инстанс 8.3 (прод), к VM не относится |

KB: [hranilishche-zahvat-i-chastichnaya-zagruzka-cli.md](file:///Users/eskape/Documents/Cursor/knowledgebase/docs/hranilishche-zahvat-i-chastichnaya-zagruzka-cli.md).

## Хранилище конфигурации (расширение Коннектор)

Отдельное HTTP-хранилище расширения. Доступ только при **включённом VPN dt51**.

| Параметр | Значение |
|----------|----------|
| Адрес | `http://repository.profaliance.ru/8.3.27.2074/conf.1ccr/v8_CORP_Connector_Extension` |
| Пользователь хранилища | `icpm-vm-esk02@v8_Debet51_ControlCenter` |
| Пароль | пустой (не указывать `/ConfigurationRepositoryP`) |

### Регламент для агентов и разработчиков

Правило общее для **обоих** хранилищ (основная конфигурация и расширение):

| Операция | Разрешено? |
|----------|------------|
| Захват объектов в хранилище (`ConfigurationRepositoryLock`) | **да** |
| Помещение / публикация в хранилище (`ConfigurationRepositoryCommit` и аналоги) | **нет**, без явного разрешения владельца |
| Текст комментария к публикации | **обязательно согласовать** с владельцем до помещения |

**Стоп:** не публиковать в хранилище и не подбирать комментарий к commit самостоятельно. Сначала разрешение и согласованный текст комментария.

## Пользователь 1С (конфигуратор и публикация)

| Поле | Значение |
|------|----------|
| Пользователь | `Карасев Евгений Сергеевич` |
| Пароль | `express76` |

Пароль задан в конфигураторе после восстановления из `.dt` (июнь 2026). Те же учётные данные прописаны в `default.vrd` для Apache.

## Публикация Apache

| Параметр | Значение |
|----------|----------|
| URL | http://10.211.55.4/v8_Debet51_ControlCenter/ |
| Каталог на VM | `/var/www/v8_Debet51_ControlCenter/` |
| Шаблон vrd | `default.vrd` (как у SelfStorage: ws, httpServices, standardOdata, analytics) |

Публикация с Mac:

```bash
bash scripts/ubuntu_publish.sh
```

Без интерактивного `sudo` (через Parallels как root):

```bash
prlctl exec "Ubuntu 22" bash /home/parallels/install_v8_Debet51_root.sh
```

(предварительно скопировать `default.vrd` и скрипт на VM, как в `scripts/ubuntu_publish.sh`.)

## Выгрузка конфигурации в `conf_main/`

На VM:

```bash
ibcmd config export \
  --dbms=PostgreSQL --db-server=localhost --db-name=v8_Debet51_ControlCenter \
  --db-user=postgres --db-pwd=<пароль postgres> \
  --user="Карасев Евгений Сергеевич" --password=express76 \
  /tmp/conf_main_debet51
```

Копирование в проект — через общую папку `/media/psf/Documents/Cursor/v8_Debet51_ControlCenter/conf_main`.

## VPN dt51 из командной строки macOS

Для связи с хранилищем основной конфигурации КЦ Дебет51 нужен системный VPN `dt51` на macOS. Shared secret берётся из переменной окружения `DEBET51_VPN_SECRET` в `~/.zshenv`. Значение секрета в БЗ и в вывод не записывать.

```bash
scutil --nc start dt51 --secret "$DEBET51_VPN_SECRET"
scutil --nc status dt51
ping -c 3 dt51-1c01.dt51.lan
nc -z -G 5 dt51-1c01.dt51.lan 1543
scutil --nc stop dt51
```

Подключение занимает несколько секунд; дождаться статуса `Connected`. Проверено 29.12.2026: ping и TCP 1543 проходят. После работы VPN выключать.
