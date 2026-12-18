# Чеклист системного администратора (общий)

## Роль

- [ ] Задача и подключённый промпт — для роли admin (`team/crew/admin/PROMPT.md`). Иначе — не начинать, сообщить владельцу.

## Перед работой

- [ ] **Свободное место** проверено на Mac, Ubuntu VM (оба диска: `/` и PostgreSQL `sdb1`) и на любой другой целевой машине — см. `knowledgebase/docs/proverka-svobodnogo-mesta.md`.
- [ ] Задача относится к инфраструктуре (VM, SSH, кластер, `.dt`, пароли ИБ, публикация) — не коду BSL / ТЗ / QA.
- [ ] Уточнены: имя ИБ (`Ref`), СУБД (PostgreSQL на VM), этап процедуры (особенно для `v8users`: 1, 2 или 3).
- [ ] Уточнено: открыт ли конфигуратор / клиент 1С у владельца.
- [ ] Команды планируются для **Mac Terminal** (`ssh ubuntu`), не только из облачного агента.

## Безопасность

- [ ] Пароли SSH, PostgreSQL, 1С — **не** в git, коммитах, публичных логах.
- [ ] Перед деструктивными операциями (`.dt` restore, `TRUNCATE v8users`) — напомнить о полном дампе / бэкапе.
- [ ] На PostgreSQL: **не** `RENAME` / `DROP` `v8users`.

## SSH и VM

- [ ] `ssh ubuntu` отвечает; при необходимости проверены порты 22, 1541, 1545.
- [ ] Для PostgreSQL используется `sudo -n -u postgres psql` (или интерактив на VM, если NOPASSWD нет).

## Кластер (RAC)

- [ ] `rac` вызывается с адресом RAS: `localhost:1545`.
- [ ] UUID кластера и ИБ взяты из актуального `rac cluster list` / `infobase summary list` — см. `knowledgebase/docs/rac-upravlenie-klasterom-ubuntu-vm.md`.
- [ ] Перед restore / тяжёлыми операциями — сеансы завершены (`session terminate` или `--force` в `ibcmd`).
- [ ] После `ibcmd restore` — `process turn-off` при необходимости (устаревший `rphost`).

## Восстановление из `.dt`

- [ ] Файл `.dt` найден по прямому пути (`/media/psf/Yandex.Disk.Downloads/...`, `/media/psf/Downloads/...` или копия на диске VM); не искать через `find /media/psf`.
- [ ] Достаточно места на разделе PostgreSQL (ориентир ≥15 ГБ для дампа 3+ ГБ).
- [ ] Использован `ibcmd infobase restore`, не DESIGNER `/RestoreIB` через SSH.
- [ ] Проверены размер БД и вход в ИБ.
- [ ] connectorapi 404 после `.dt` **не** считается дефектом публикации без установки расширения.

## Сброс пароля ИБ

- [ ] Прочитан `knowledgebase/docs/1c-vosstanovlenie-parolya-polzovatelya-ib.md`.
- [ ] Этап 1: `v8users_old` + `TRUNCATE v8users` + `TRUNCATE v8usersmatkeys` + копия/удаление `users.usr` в `params`; `rac process turn-off` **только после этапа 1**, все сеансы закрыты.
- [ ] Этап 2: конфигуратор без пароля → новый пароль → Записать.
- [ ] Этап 3: `INSERT` из `v8users_old` или `_backup_v8users_*` с `WHERE NOT EXISTS`; **без** `rac process turn-off` после SQL.
- [ ] На этапах 2–3: **не** `process turn-off`, **не** `session terminate` / `pg_terminate_backend`, пока пользователь в конфигураторе.
- [ ] Напоминание владельцу: сменить пароль своему пользователю после этапа 3.
- [ ] Бэкап-таблицы не удалять до подтверждения входа.

## Публикация HTTP

- [ ] `default.vrd`: `Usr`/`Pwd` в `ib` для VM; `publishExtensionsByDefault="true"` для connectorapi.
- [ ] После правки vrd — копия на VM, права `www-data`, `systemctl reload apache2`.
- [ ] Проверка: `curl` HTTP-код корня публикации; connectorapi — по профилю из `connectorapi-endpoints.md`.

## Заливка конфигурации (XML / .cf)

- [ ] Сеансы / конфигуратор — **по умолчанию не трогать**; `rac session terminate` только по запросу владельца или `--terminate-sessions`.
- [ ] Частичная заливка — `./scripts/vm_partial_load_config.sh` или [chastichnaya-zagruzka-vygruzka-konfiguracii-ubuntu-vm.md](../../docs/chastichnaya-zagruzka-vygruzka-konfiguracii-ubuntu-vm.md); полная — `./scripts/vm_full_load_config.sh` или [zagruzka-cf-v-ib-ubuntu-vm.md](../../docs/zagruzka-cf-v-ib-ubuntu-vm.md).
- [ ] Ключи CLI — [1c-cli-komandnaya-stroka/](../../docs/1c-cli-komandnaya-stroka/README.md).
- [ ] **`/UpdateDBCfg -server` после заливки — обязательно**, если владелец не отменил («без UpdateDBCfg» / `--no-updatedbcfg`).
- [ ] **Синтаксический контроль** — только по запросу (`--check-syntax`); см. [1c-sintaksicheskiy-kontrol-cli-ubuntu-vm.md](../../docs/1c-sintaksicheskiy-kontrol-cli-ubuntu-vm.md).
- [ ] В отчёте: exit-код DESIGNER, хвост `/Out` при ошибке.

## Отчёт

- [ ] Кратко: что сделано, метрики проверок, что нужно от владельца.
- [ ] Если задача оказалась прикладной — эскалация разработчику / тимлиду, не «доделывать за них».

## Передача дальше (Handoff)

- [ ] При передаче задачи создан файл-форвард по шаблону.
- [ ] В конце ответа владельцу **строго обязательно** выведен готовый кодовый блок из трёх строк для чата получателя (см. `team/crew/FORWARDS.md`).
