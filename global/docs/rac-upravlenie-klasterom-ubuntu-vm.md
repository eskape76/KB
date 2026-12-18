# Управление кластером 1С из командной строки (Ubuntu VM)

**RAC** (Remote Administrative Client) — CLI к **RAS** (сервер администрирования, порт **1545**). Кластер рабочих процессов — порт **1541**.

Связано: [lokalnaya-virtualka.md](./lokalnaya-virtualka.md), [vosstanovlenie-ib-iz-dt-ubuntu-vm.md](./vosstanovlenie-ib-iz-dt-ubuntu-vm.md), [1c-vosstanovlenie-parolya-polzovatelya-ib.md](./1c-vosstanovlenie-parolya-polzovatelya-ib.md).

Скрипт «запретить РЗ во всех ИБ»: `v8_SelfStorage_Acc/scripts/vm_rac_deny_scheduled_jobs_all.sh`.

---

## Пути и адреса на VM

| Параметр | Значение |
|----------|----------|
| Платформа | `/opt/1cv8/arm64/8.3.27.2074/` |
| RAC | `/opt/1cv8/arm64/8.3.27.2074/rac` |
| RAS | `localhost:1545` (на VM; с Mac в SSH — то же через `ssh ubuntu '…'`) |
| Кластер | `ubuntu:1541` |
| UUID кластера (типично) | `c0a3fce6-d92c-4004-8a87-0243b9afc0ea` — **брать актуальный** из `rac cluster list` |
| Учётная запись ОС службы 1С | `usr1cv8` |

Переменные для сессии:

```bash
RAC=/opt/1cv8/arm64/8.3.27.2074/rac
RAS=localhost:1545
CLUSTER=$($RAC $RAS cluster list | awk '/^cluster[[:space:]]*:/ { print $3; exit }')
```

---

## Права: от какого пользователя вызывать rac

| Операция | Без `--infobase-user` | С `--infobase-user` / `--infobase-pwd` |
|----------|----------------------|----------------------------------------|
| `cluster list` | да (`parallels`) | — |
| `infobase summary list` | да | — |
| `infobase info` | **нет** | да (админ **этой** ИБ) |
| `infobase update` | **нет** | да (админ **этой** ИБ) |
| `session list` / `terminate` | часто да | при необходимости |
| `process list` / `turn-off` | часто да | при необходимости |

**Правило:** `infobase info` и `infobase update` (в т.ч. `scheduled-jobs-deny`) требуют **`--infobase-user` и `--infobase-pwd`** — учётную запись администратора **внутри 1С**, с правами администрирования ИБ. Учётная запись ОС `usr1cv8` **не заменяет** эти параметры.

На dev-VM часто подходят два варианта имени одного пользователя (проверять по базам):

- `Карасев Евгений Сергеевич` — SelfStorage, ControlCenter и др.
- `Карасев Евгений` — ЗУП (`hhhrm_*`, `hhhrm_dubai_karasev`)

Пароль — из `default*.vrd` публикации на Mac (не коммитить в runbook).

На VM копии публикаций лежат как `/home/parallels/default.<Ref>.vrd` — логин и пароль можно подставлять прямо оттуда, тогда секрет не попадает ни в историю команд, ни в переписку:

```bash
V=/home/parallels/default.$IB_NAME.vrd
IBU=$(sed -n 's/.*Usr=&quot;\([^&]*\)&quot;.*/\1/p' $V | head -1)
IBP=$(sed -n 's/.*Pwd=&quot;\([^&]*\)&quot;.*/\1/p' $V | head -1)
$RAC $RAS infobase info --cluster=$CLUSTER --infobase=$IB --infobase-user="$IBU" --infobase-pwd="$IBP"
```

В `.vrd` строка соединения хранится с экранированием, кавычки — как `&quot;`.

---

## Список ИБ кластера

```bash
sudo -u usr1cv8 $RAC $RAS infobase summary list --cluster=$CLUSTER
```

Вывод: пары `infobase` (UUID) + `name` (имя Ref).

---

## Регламентные задания: запрет и разрешение на уровне кластера

Свойство ИБ в RAC: **`scheduled-jobs-deny`**

| Значение | Смысл |
|----------|--------|
| `on` | регламентные задания **запрещены** (аналог снятой галочки «Регламентные задания разрешены» в консоли) |
| `off` | регламентные задания **разрешены** |

При создании ИБ: `rac … infobase create … --scheduled-jobs-deny=off`.

### Одна ИБ

```bash
IB=30bf5667-634e-49a4-859b-55c07cb5908b   # UUID из summary list
IB_USER='Карасев Евгений'                    # админ этой ИБ в 1С
IB_PWD='…'                                   # не в git

$RAC $RAS infobase update \
	--cluster=$CLUSTER \
	--infobase=$IB \
	--infobase-user="$IB_USER" \
	--infobase-pwd="$IB_PWD" \
	--scheduled-jobs-deny=on

$RAC $RAS infobase info \
	--cluster=$CLUSTER \
	--infobase=$IB \
	--infobase-user="$IB_USER" \
	--infobase-pwd="$IB_PWD" \
	| grep scheduled-jobs-deny
```

Ожидаемо: `scheduled-jobs-deny : on`.

### Все ИБ кластера (скрипт)

На VM:

```bash
export IB_PWD='…'   # пароль администратора ИБ (из default*.vrd на Mac)
bash /home/parallels/vm_rac_deny_scheduled_jobs_all.sh
```

Скрипт перебирает кандидатов `IB_USERS` (по умолчанию: `Карасев Евгений Сергеевич` и `Карасев Евгений`). Свой список — через `|`: `export IB_USERS='Логин1|Логин2'`.

Вернуть разрешение:

```bash
export IB_PWD='…'
bash /home/parallels/vm_rac_deny_scheduled_jobs_all.sh --allow
```

С Mac (копия + запуск на VM):

```bash
cd ~/Documents/Cursor/v8_SelfStorage_Acc
scp scripts/vm_rac_deny_scheduled_jobs_all.sh ubuntu:/home/parallels/
ssh ubuntu 'export IB_PWD="…"; bash /home/parallels/vm_rac_deny_scheduled_jobs_all.sh'
```

Опционально — файл с паролем на VM (`chmod 600`):

```bash
echo '…' > ~/.config/vm_rac_ib_pwd && chmod 600 ~/.config/vm_rac_ib_pwd
export IB_PWD_FILE=~/.config/vm_rac_ib_pwd
bash /home/parallels/vm_rac_deny_scheduled_jobs_all.sh
```

### Проверка из базы (connectorapi, только чтение)

Для ИБ с опубликованным connectorapi — блокировка на уровне кластера видна в платформе:

```bsl
РегламентныеЗадания.БлокировкаРегламентныхЗаданийИнформационнойБазыУстановлена()
```

`Да` после `--scheduled-jobs-deny=on`. Это **не** замена `rac update` — только контроль.

---

## Сеансы и рабочие процессы

Завершить сеансы в ИБ (перед restore, тяжёлыми операциями):

```bash
IB=<uuid_инфобазы>
sudo -u usr1cv8 $RAC $RAS session list --cluster=$CLUSTER --infobase=$IB
sudo -u usr1cv8 $RAC $RAS session terminate --cluster=$CLUSTER --session=<session_uuid>
```

Сброс кэша `rphost` после restore / SQL в PostgreSQL:

```bash
sudo -u usr1cv8 $RAC $RAS process list --cluster=$CLUSTER
sudo -u usr1cv8 $RAC $RAS process turn-off --cluster=$CLUSTER --process=<process_uuid>
```

**Не** вызывать `process turn-off`, пока пользователь в конфигураторе (сброс пароля ИБ, этапы 2–3) — см. [1c-vosstanovlenie-parolya-polzovatelya-ib.md](./1c-vosstanovlenie-parolya-polzovatelya-ib.md).

---

## Типичные ошибки

| Сообщение | Причина | Действие |
|-----------|---------|----------|
| `Server connection error` | не указан RAS | добавить `localhost:1545`: `$RAC localhost:1545 cluster list` |
| `Insufficient user rights for infobase …` | нет `--infobase-user` / `--infobase-pwd` или не админ ИБ | передать логин/пароль администратора **этой** базы в 1С |
| `sudo: a password is required` | с Mac без TTY | `ssh -t ubuntu 'sudo -u usr1cv8 …'` или выполнить на консоли VM |
| RAC не отвечает | остановлены `ras` / `srv1cv83` | `systemctl status ras srv1cv83` на VM |

---

## Кейс: диск системного раздела и регламентные задания (2026-06)

ИБ **`hhhrm_dubai_karasev`**: каталог ПТП `1Cv8FTxt` ~29 ГБ на `/` при активных заданиях `ИзвлечениеТекста`, `ОбновлениеИндексаППД`, `СлияниеИндексаППД`. На dev-VM разумно держать **`scheduled-jobs-deny=on`** для всех ИБ, пока не нужен осознанный прогон фона.

## Кейс: журнал регистрации растёт при запрещённых РЗ (2026-09)

ИБ **`v8_NTT_Trade`**: `1Cv8Log` ~23 ГБ за неделю (3–4 ГБ в сутки) при уже выставленном `scheduled-jobs-deny=on`. **Запрет регламентных заданий не ограничивает журнал регистрации** — его пишут интерактивные сеансы и обмены; уменьшать надо настройку ЖР в конфигураторе. Разбор и команды чистки — [proverka-svobodnogo-mesta.md](./proverka-svobodnogo-mesta.md) § «Кейс 2026-09».

См. также: [proverka-svobodnogo-mesta.md](./proverka-svobodnogo-mesta.md).
