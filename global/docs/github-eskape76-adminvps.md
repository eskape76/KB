# GitHub eskape76 + AdminVPS (ekarasev.ru)

Канон доступа и эксплуатации VPS `45.128.204.34` (AdminVPS). Используется для web-releases DevOps и как площадка nginx-приёмника (в т.ч. план СКУД SpeedFace PUSH → накопление → другая система).

Снимок инфраструктуры: тег `v2026-12-11` в трёх ops-repo.

---

## 1. SSH на VPS

| | |
|---|---|
| IP / DNS | `45.128.204.34` / `ekarasev.ru` / `www.ekarasev.ru` |
| Hostname OS | `ekarasev.ru` |
| User | `root` |
| Ключ Mac | `~/.ssh/id_ed25519_adminvps` |
| Alias в `~/.ssh/config` | `Host ekarasev-vps` → `HostName 45.128.204.34`, `IdentityFile ~/.ssh/id_ed25519_adminvps`, `IdentitiesOnly yes` |
| OS | Ubuntu 22.04.2 LTS (Jammy), kernel 5.15 |
| Диск (ориентир) | ~15 ГБ root, занято ~53% |
| UFW | inactive (порты открыты провайдером) |

```bash
ssh ekarasev-vps
# или
ssh -i ~/.ssh/id_ed25519_adminvps -o IdentitiesOnly=yes root@45.128.204.34
```

Публичный ключ Mac (для сверки authorized_keys):  
`ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIC0eqr99pS00XK4xtodErtq3VeVj5i84BhQtXtRWvy6m eskape@Evgeniys-MacBook-Pro.local`

---

## 2. GitHub `eskape76`

| | |
|---|---|
| Login | `eskape76` |
| Email (комментарий SSH) | `eskape76@gmail.com` |
| Mac SSH key → github.com | `~/.ssh/id_ed25519_github` (`Host github.com` в `~/.ssh/config`) |
| Fine-grained PAT | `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` |

Права PAT (минимум для агента): **All repositories**; Contents **Read and write**; Administration **Read and write**; Metadata Read.

Переменная: `GH_TOKEN` / `GITHUB_TOKEN`. Не светить токен в чат повторно; при компрометации — revoke и новый PAT **в этом файле**.

```bash
ssh -T git@github.com
```

### Ops-репозитории (private) на VPS

| Repo | Working tree на VPS | Содержимое |
|---|---|---|
| [eskape76/adminvps-nginx](https://github.com/eskape76/adminvps-nginx) | `/etc/nginx/sites-available` | сайт `ekarasev.ru` (+ `.gitignore` на чужое) |
| [eskape76/adminvps-ekarasev-publish](https://github.com/eskape76/adminvps-ekarasev-publish) | `/usr/local/lib/ekarasev-publish` | `server.py`, unit `ekarasev-publish.service` |
| [eskape76/adminvps-ssl](https://github.com/eskape76/adminvps-ssl) | `/opt/adminvps-ssl` | cron `le-ip-renew` → `/etc/cron.d/le-ip-renew` |

Deploy keys (write) на VPS: `/root/.ssh/github-deploy/{adminvps-nginx,adminvps-ekarasev-publish,adminvps-ssl}`.

Push с VPS:

```bash
cd /usr/local/lib/ekarasev-publish   # или /etc/nginx/sites-available / /opt/adminvps-ssl
GIT_SSH_COMMAND="ssh -i /root/.ssh/github-deploy/adminvps-ekarasev-publish -o IdentitiesOnly=yes" \
  git push origin main
```

Для nginx/ssl подставить соответствующий deploy-key в `GIT_SSH_COMMAND`.

### Не в git

- `/etc/ekarasev/publish_basic` — HTTP Basic для PUT publish
- `/etc/letsencrypt/**` — ключи LE
- `/var/www/ekarasev/releases/**` — HTML от DevOps (переиздаётся publish)
- nginx proxy-cache `/var/cache/nginx/releases-news`

---

## 3. Nginx

| | |
|---|---|
| Версия | nginx/1.18.0 (Ubuntu) |
| Unit | `nginx` (`systemctl status/reload nginx`) |
| Главный сайт | `/etc/nginx/sites-available/ekarasev.ru` |
| Enabled | `sites-enabled/ekarasev.ru` → symlink; **default выключен** |
| Cache zone | `/etc/nginx/conf.d/releases-news-cache.conf` → `/var/cache/nginx/releases-news` |
| Слушает | `0.0.0.0:80`, `0.0.0.0:443` (+ IPv6) |

### Что делает сайт сейчас

- **:80** — ACME `/.well-known/acme-challenge/`, остальное → `301` на HTTPS  
- **:443** — LE shortlived cert на IP `45.128.204.34`  
- `server_name`: `ekarasev.ru` `www.ekarasev.ru` `45.128.204.34` `_`  
- `root`: `/var/www/ekarasev`  
- `/` → `302 /releases/`  
- `/releases/` — статика HTML релизов  
- `/publish/health|releases|news` → proxy `http://127.0.0.1:8099/...` (Basic с клиента)  
- `/devops/hs/connectorapi/` → proxy на `office.profaliance.ru` (news с `proxy_cache releases_news`)

### Правка и выкат nginx

Править на VPS файл `ekarasev.ru` (источник правды в working tree repo), затем:

```bash
nginx -t && systemctl reload nginx
cd /etc/nginx/sites-available
git add ekarasev.ru && git commit -m "…"
GIT_SSH_COMMAND="ssh -i /root/.ssh/github-deploy/adminvps-nginx -o IdentitiesOnly=yes" \
  git push origin main
```

Restore с нуля (из README repo):

```bash
# ekarasev.ru уже в sites-available
ln -sfn /etc/nginx/sites-available/ekarasev.ru /etc/nginx/sites-enabled/ekarasev.ru
rm -f /etc/nginx/sites-enabled/default
nginx -t && systemctl reload nginx
```

`.gitignore` в `sites-available`: игнорирует всё, кроме `ekarasev.ru`, `.gitignore`, `README.md`.

---

## 4. SSL (Let’s Encrypt shortlived на IP)

| | |
|---|---|
| Live | `/etc/letsencrypt/live/45.128.204.34/{fullchain,privkey}.pem` |
| Cron | `/etc/cron.d/le-ip-renew` → `certbot renew …` ежедневно 04:17 |
| Log | `/var/log/le-ip-renew.log` |
| Срок | ~6.5 суток (shortlived); renew срабатывает, когда пора |
| Repo | [adminvps-ssl](https://github.com/eskape76/adminvps-ssl) → `/opt/adminvps-ssl` |

HTTP должен оставаться доступен для ACME challenge (location `^~ /.well-known/acme-challenge/`).

---

## 5. ekarasev-publish (PUT web-releases)

| | |
|---|---|
| Код | `/usr/local/lib/ekarasev-publish/server.py` |
| Listen | только `127.0.0.1:8099` |
| Unit | `ekarasev-publish.service` (User/Group `www-data`) |
| Auth file | `/etc/ekarasev/publish_basic` — две строки: **login**, затем **password** |
| Login | `wrpub` |
| Password | `9c25f25f49770eda7d679f57f7bb9c8e` |
| Режим файла | `640` `root:www-data` |

Проверка:

```bash
curl -sS https://ekarasev.ru/publish/health
curl -sS -u 'wrpub:9c25f25f49770eda7d679f57f7bb9c8e' \
  -X PUT https://ekarasev.ru/publish/releases --data-binary @index.html
```

### News folders

Путь на диске/URL: `/releases/news/{folder}/{version_with_underscores}.html`

- `HRM.38` — только релизы `3.1.38.*`
- `HRM.39` — `3.1.39` и выше
- остальные программы — имя `program` (`Trade`, `Accounting`, …)

При PUT `/publish/news` cleanup удаляет другие `.html` **только в той же папке**.

Исходники виджета/правил DevOps: [web-releases](file:///Users/eskape/Documents/Cursor/v8_ControlCenter/web-releases/).

---

## 6. СКУД / SpeedFace-V5L (план на этом nginx)

Контекст проекта: [JuntoYa APS skud-aec / speedface-v5l](file:///Users/eskape/Documents/Cursor/JuntoYa/APS/skud-aec/speedface-v5l/).  
Протокол: Attendance PUSH (`/iclock/cdata`, `/iclock/getrequest`, …) — HTTP, клиент = терминал.

На VPS **фаза ATTLOG+ATTPHOTO поднята** (2026-12-12): nginx `location ^~ /iclock/` → `127.0.0.1:8101` (`zkteco-adms.service`), код `/usr/local/lib/zkteco-adms/`, логи `/var/log/zkteco-adms/requests.jsonl`, `/var/lib/zkteco-adms/attlog.jsonl`, фото `/var/lib/zkteco-adms/photos/` + `attphoto.jsonl`; Outbox/Confirmed `/var/lib/zkteco-adms/{Outbox,Confirmed}`; `TransFlag` включает `AttPhoto`. Pull API `/adms/outbox/{fetch,ack}` + GET `/adms/outbox/<id>` (Bearer `/etc/zkteco-adms/api_token`). HTTP :80 без redirect для `/iclock/` и `/adms/`. После смены TransFlag терминал лучше перезагрузить, чтобы подтянул новый handshake.

Целевая схема:

1. Терминал (ADMS / Cloud Server) шлёт PUSH на публичный URL этого VPS (IP или `ekarasev.ru`).
2. **Nginx** принимает HTTP(S) и отдаёт в backend-приёмник (накопление отметок).
3. Отдельный процесс/джоб передаёт накопленное во внешнюю систему (Odoo / …).

Замечания для реализации:

- Многие терминалы комфортнее с **HTTP :80** (или отдельный порт), не только HTTPS; сейчас :80 почти весь уходит в redirect на HTTPS — для `/iclock/` понадобится **исключение** (как у ACME), либо отдельный `server`/`listen`.
- Не ломать существующие `/releases/`, `/publish/`, `/devops/`.
- Конфиг nginx после правок коммитить в `adminvps-nginx`.
- Секреты приёмника — не в git (по аналогии с `publish_basic`).

Локальные материалы протокола/мануалов:  
`…/speedface-v5l/protocol/` (PDF/TXT PUSH Protocol, QSG, datasheet).

---

## 7. Быстрый чеклист агента

```bash
# доступ
ssh ekarasev-vps

# здоровье
systemctl is-active nginx ekarasev-publish
nginx -t
ss -tlnp | grep -E ':80|:443|:8099'

# логи
journalctl -u nginx -u ekarasev-publish -n 100 --no-pager
tail -n 50 /var/log/le-ip-renew.log
```

После правок сайта: `nginx -t && systemctl reload nginx` и push в `adminvps-nginx`.
