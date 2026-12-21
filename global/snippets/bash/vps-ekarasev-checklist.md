---
title: 'VPS ekarasev.ru: быстрый чеклист здоровья (nginx, публикация, логи)'
tags:
- система
- devops
visibility: private
---

# VPS ekarasev.ru: быстрый чеклист здоровья (nginx, публикация, логи)

## Описание

Проверка VPS AdminVPS (ekarasev.ru): SSH-доступ, статус `nginx` и `ekarasev-publish`, проверка конфига nginx, открытые порты 80/443/8099, логи journalctl и продления сертификата.

**Когда применять:** Сайт/публикация на ekarasev.ru не отвечает или нужен быстрый осмотр сервера.

**Ключевые слова:** VPS, AdminVPS, nginx, systemctl, journalctl, сертификат, ekarasev-publish

**Источник:** `global/docs/github-eskape76-adminvps.md` — «7. Быстрый чеклист агента»

## Код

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
