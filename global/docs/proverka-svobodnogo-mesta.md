# Проверка свободного места перед работой

**Обязательный шаг** для роли admin (и любой инфраструктурной задачи): **до** restore `.dt`, публикации, массового удаления, обновления платформы — проверить место на **Mac**, **Ubuntu VM** и **любой другой машине**, куда пишутся данные (RDP, office, препрод).

Связано: [lokalnaya-virtualka.md](./lokalnaya-virtualka.md), [vosstanovlenie-ib-iz-dt-ubuntu-vm.md](./vosstanovlenie-ib-iz-dt-ubuntu-vm.md), [macos-zagruzki.md](./macos-zagruzki.md).

---

## Когда проверять

- Восстановление / создание ИБ из `.dt`
- Копирование крупных файлов (дампы, выгрузки, архивы)
- Массовое удаление на VM (`rm -rf`, очистка логов, `journalctl --vacuum`)
- Публикация, обновление конфигурации, сборка EPF
- Любая задача, где агент или владелец **записывает на диск**

Если свободного места мало — **сначала** очистка или перенос данных, **потом** основная работа.

---

## Mac (хост)

```bash
df -h /
df -h ~/Downloads ~/Yandex.Disk.localized/Загрузки 2>/dev/null
du -sh ~/Downloads/*.dt ~/Yandex.Disk.localized/Загрузки/*.dt 2>/dev/null | sort -hr | head -10
```

| Сигнал | Действие |
|--------|----------|
| На `/` < 10 ГБ свободно | Не копировать крупные `.dt` в Downloads без необходимости; читать с Яндекс.Диска |
| `.dt` только на Яндекс.Диске | На VM использовать `/media/psf/Yandex.Disk.Downloads/`, не дублировать на системный диск VM |

---

## Ubuntu VM (Parallels)

На VM **два диска** — проверять **оба**:

```bash
ssh ubuntu 'df -hT / /var/lib/postgresql/16/main'
```

| Раздел | Назначение | Ориентир «мало места» |
|--------|------------|------------------------|
| `/` (`ubuntu--vg`, ~62 ГБ) | ОС, логи, snap, `/home`, **не** живые данные PostgreSQL | < **10 ГБ** свободно — риск; перед массовым `rm` — осторожно (ext4 journal) |
| `/var/lib/postgresql/16/main` (`sdb1`, ~251 ГБ) | **Живые** базы 1С | < **15 ГБ** свободно перед restore `.dt` ≥ 3 ГБ |

Размеры БД:

```bash
ssh ubuntu "sudo -n -u postgres /usr/bin/psql -Atc \"
SELECT datname, pg_size_pretty(pg_database_size(datname))
FROM pg_database WHERE datistemplate = false
ORDER BY pg_database_size(datname) DESC;\""
```

Быстрый топ каталогов на системном диске (нужен `sudo` на VM):

```bash
sudo du -xh --max-depth=1 / 2>/dev/null | sort -hr | head -15
sudo du -xh --max-depth=2 /var 2>/dev/null | sort -hr | head -15
```

**Типичные «утечки» на VM** (кейс 2026-06):

| Путь | Что это |
|------|---------|
| `/var/lib/postgresql/16/main.bak` | Старый каталог PG на системном диске — удалять, если `main` на `sdb1` |
| `/var/log/parallels.log` | Лог Parallels, гигабайты |
| `/var/log/syslog` | Системный лог |
| `/home/parallels/*.dt` | Временные копии дампов — удалять после restore |
| `/home/usr1cv8/.../1Cv8Log/*.lgp` | Журнал регистрации сервера 1С |
| `/home/parallels/.1cv8/1C/1cv8/<uuid>/{Config,ConfigSave,cgf-cache}` | Клиентский кэш конфигураций (по ИБ), десятки ГБ; пересоздаётся при запуске |

При `Read-only file system` / `Journal has aborted` — **не** продолжать удаление; reboot → `fsck` в recovery mode → см. [lokalnaya-virtualka.md](./lokalnaya-virtualka.md).

---

## Кейс 2026-09: 33 ГБ на `/` (журнал регистрации + клиентские кэши)

Исходно: `/` — 54 ГБ занято из 62 (93%, свободно 4,2 ГБ), `sdb1` с PostgreSQL в норме.

Раскладка после разбора:

| Источник | Объём |
|----------|-------|
| `1Cv8Log` кластера (все ИБ), из них ~23 ГБ одна `v8_NTT_Trade` — по 3–4 ГБ в **сутки** | ~26 ГБ |
| Клиентские кэши конфигураций 1С у 4 неактуальных ИБ | 5,9 ГБ |
| systemd journal, кэш apt, crash-дампы | ~1,1 ГБ |

Важно: `scheduled-jobs-deny=on` в этой ИБ уже стоял — **запрет регламентных заданий не останавливает рост ЖР**, его пишут интерактивные сеансы и обмены. Резать надо настройку журнала регистрации в конфигураторе (Администрирование → Настройка журнала регистрации), а не фон.

### Диагностика

`parallels` не читает `/home/usr1cv8` и `/var/lib/postgresql`, поэтому `du` без `sudo` показывает лишь половину занятого — расхождение `df` и `du` само по себе указывает на эти два каталога.

```bash
sudo du -xh --max-depth=3 /home/usr1cv8 2>/dev/null | sort -hr | head -20
sudo find /home/usr1cv8 -name '*.lgp' -printf '%s\t%p\n' 2>/dev/null | sort -rn | head -10
sudo du -sh /home/usr1cv8/.1cv8/1C/1cv8/reg_1541/*/1Cv8Log | sort -hr
```

UUID каталога в `reg_1541/<uuid>` — это UUID **ИБ** из `rac … infobase summary list` (см. [rac-upravlenie-klasterom-ubuntu-vm.md](./rac-upravlenie-klasterom-ubuntu-vm.md)).

### Клиентские кэши (без sudo, безопасно)

Удалять только `Config`, `ConfigSave`, `cgf-cache` внутри `<uuid>`, оставляя `1cv8.pfl` с настройками. Соответствие UUID и базы — по `ID=` в `~/.1C/1cestart/ibases.v8i`. Плата за удаление — долгий первый запуск базы.

```bash
cd /home/parallels/.1cv8/1C/1cv8
for d in */; do echo "$(du -sm "$d/Config" "$d/ConfigSave" "$d/cgf-cache" 2>/dev/null | awk '{t+=$1} END{print t+0}')	${d%/}"; done | sort -rn
rm -rf <uuid>/Config <uuid>/ConfigSave <uuid>/cgf-cache
```

### Журнал регистрации (со стопом кластера)

Чистить `1Cv8Log` на остановленном сервере: каталоги 1С пересоздаст при старте. Имена служб — из `systemctl list-units --type=service --all | grep -Ei 'srv1cv8|ras'`.

```bash
sudo systemctl stop srv1cv8-8.3.27.2074@default.service ras-8.3.27.2074.service
pgrep -a ragent; pgrep -a rmngr; pgrep -a rphost      # должно быть пусто
sudo find /home/usr1cv8/.1cv8/1C/1cv8/reg_1541 -path '*/1Cv8Log/*' -type f -delete
sudo systemctl start srv1cv8-8.3.27.2074@default.service ras-8.3.27.2074.service
```

Теряется вся история ЖР по всем ИБ кластера; конфигурации, данные и настройки кластера не затрагиваются. После старта проверить `rac … infobase summary list` (число ИБ) и `pgrep -a rphost`.

### Системный мусор

```bash
sudo journalctl --rotate && sudo journalctl --vacuum-size=200M
sudo apt clean && sudo apt autoremove --purge -y
sudo rm -f /var/crash/*.crash
sudo truncate -s 0 /var/log/parallels.log
```

### Сломанная ротация syslog (две отдельные причины)

1. `logrotate` пропускает файлы: `parent directory has insecure permissions`. `/var/log` — `root:syslog`, а в `/etc/logrotate.conf` глобально `su root adm`; в `/etc/logrotate.d/rsyslog` своей директивы нет. Добавить в блок `{ … }` строку `su root syslog`.
2. `gzip: file timestamp out of range for gzip format` — часть файлов в `/var/log` имеет mtime **2121 года** (скачок часов VM). `gzip` пишет mtime в 32-битное поле, потолок 2106, компрессия падает и блокирует ротацию.

```bash
sudo sed -i 's/^{$/{\n\tsu root syslog/' /etc/logrotate.d/rsyslog
sudo find /var/log -path /var/log/journal -prune -o -newermt "2027-01-01" -exec touch {} +
sudo logrotate -f /etc/logrotate.d/rsyslog
```

---

## Другие машины (RDP, office, препрод)

Перед записью файлов — проверка на **целевой** машине теми же средствами, что доступны (PowerShell, проводник, `df` на Linux).

| Среда | Как проверить |
|-------|----------------|
| Windows RDP | `Get-PSDrive C` или свойства диска `D:\` |
| Препрод ЗУП | `D:\e.karasev\` — см. [preprod-katalog-vygruzok.md](./preprod-katalog-vygruzok.md) |
| Office / connectorapi | место на сервере публикации — уточнять у владельца |

Если доступа с Mac нет — **попросить владельца** прислать `df -h` / скрин диска **до** начала работ.

---

## Пороги для агента (кратко)

| Операция | Минимум свободного места |
|----------|--------------------------|
| Restore `.dt` 1–2 ГБ | ≥ **15 ГБ** на разделе PostgreSQL |
| Restore `.dt` 3+ ГБ | ≥ **15–20 ГБ** на PostgreSQL; развёрнутая БД часто 8–10 ГБ |
| Любая работа на VM `/` | желательно ≥ **10 ГБ** на системном диске |
| Копия `.dt` на диск | **избегать** на `/`; читать с `/media/psf/...` |

При нехватке места — сообщить владельцу **до** деструктивных шагов, предложить очистку по чеклисту выше.
