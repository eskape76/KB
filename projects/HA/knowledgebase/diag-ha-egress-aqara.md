# Диагностика: HA unavailable / Aqara / egress через Доминикану

Симптом: все устройства `aqara_cloud` → `unavailable`, в логах  
`сетевая ошибка` / `Timeout while contacting DNS servers`; Telegram с HA тоже timeout.  
С Mac (Starlink) Aqara/Telegram отвечают.

Основной runbook (симптомы, норма, bounce, чеклист, watchdog do-hex01): **`runbook-ipsec-ha-egress-dominicana.md`**.

Скрипты: `HA/scripts/` (опционально; в runbook те же команды копипастом).

---

## Порядок

| Шаг | Где | Команда |
|-----|-----|---------|
| 1 | Mac | `bash scripts/diag_mac_baseline.sh` |
| 2 | Mac | `source ~/.zshrc && python3 scripts/diag_ha_api.py --telegram` |
| 3 | HA Terminal/SSH | содержимое `scripts/diag_ha_host.sh` |
| 4 | Офис RB2011 | `scripts/diag_mikrotik_office.rsc` |
| 5 | do-hex01 | `scripts/diag_mikrotik_dominicana.rsc` |

---

## Что считать нормой

| Проверка | OK | Плохо |
|----------|----|-------|
| Mac ipify | `74.244.x.x` | — |
| HA ipify (`diag_ha_host`) | `74.244.x.x` | `37.228.88.x` = egress не в туннель |
| HA → telegram/aqara | HTTP 200/302 | timeout / DNS timeout |
| `diag_ha_api` aqara entries | `loaded` | `setup_retry` + «сетевая ошибка» |
| IPsec SA | есть на обеих сторонах | пусто / peer down |
| Policy HA | `172.20.0.190/32` ↔ `0.0.0.0/0` | только Telegram CIDR / нет policy |

Канон архитектуры: `~/Documents/Cursor/knowledgebase/docs/ipsec-office-dominicana-mikrotik.md`  
(PSK/секреты: `ipsec-office-dominicana.md`).

---

## Типичные поломки

1. **HA ipify = офисный IP** — нет `srcnat accept` для `172.20.0.190` на офисе или нет policy full inet.
2. **DNS timeout с HA** при живом Mac — резолвер/маршрут на пути HA (туннель/DNS).
3. **Telegram OK, Aqara нет** — когда-то были только Telegram CIDR в policy; нужен full inet `0.0.0.0/0`.
4. После правок NAT/policy: сбросить conntrack  
   `/ip firewall connection remove [find src-address~"172.20.0.190"]`  
   затем reload `aqara_cloud` / `python3 scripts/diag_ha_api.py`.

---

## Обновлено

2026-12-01 — скрипты diag после массового unavailable Aqara + Telegram timeout с HA.
