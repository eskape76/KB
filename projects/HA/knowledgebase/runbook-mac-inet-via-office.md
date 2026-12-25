---
title: 'Runbook: интернет Mac из Доминиканы через офис'
tags:
- система
visibility: private
---

# Runbook: интернет Mac из Доминиканы через офис

Полный выход в интернет с Mac `172.20.6.200` (Доминикана) через офисный шлюз `172.20.0.1` / WAN RB2011.

Это **обратное** направление к egress HA: HA `172.20.0.190` ходит в интернет через Starlink, Mac — через офис.

Связанное:
- LAN↔LAN и HA full inet: `ipsec-office-dominicana.md`
- сети: `seti-doma-172.20.md`
- авария HA/IPsec: `runbook-ipsec-ha-egress-dominicana.md`
- канон без секретов: `~/Documents/Cursor/knowledgebase/docs/ipsec-office-dominicana-mikrotik.md`

Проверено 2026-12-24: после настройки интернет Mac ушёл в офис. Затем владелец вернул на Mac шлюз `172.20.6.1` (DHCP). Policy/NAT на MikroTik можно оставлять: пока шлюз Mac = Keenetic, интернет Mac снова Starlink.

---

## 1. Что нельзя делать на Mac

Mac сидит в `172.20.6.0/24`. Шлюз по умолчанию должен быть **в той же** подсети.

| Адрес | Можно как маршрутизатор Mac? |
|-------|-------------------------------|
| `172.20.6.1` Keenetic | да, обычный режим, интернет Starlink |
| `172.20.6.50` do-hex01 | да, **только после** policy/NAT на обоих MikroTik |
| `172.20.0.1` | нет, чужая подсеть |
| `172.20.0.50` | нет, чужая подсеть; с Mac не отвечал |

Маршрут на Mac до `172.20.0.0/24` открывает только офисную LAN. Keenetic уже имеет `172.20.0.0/24 → 172.20.6.50`, поэтому для доступа в офис шлюз Mac менять не нужно.

Если поставить на Mac маршрутизатор `172.20.6.50` **до** policy full inet:
- локальные `172.20.6.0/24` пингуются (on-link);
- интернета нет: hEX не домашний шлюз, LAN↔LAN покрывает только `172.20.0.0/24`.

---

## 2. Схема

```text
Mac 172.20.6.200  GW 172.20.6.50
  → do-hex01 IPsec policy 172.20.6.200/32 → 0.0.0.0/0
  → офис RB2011 decrypt
  → masquerade src=172.20.6.200 out=ether1
  → интернет, публичный IP 37.228.88.x
```

Обратно: интернет → офис un-NAT → policy `0.0.0.0/0 → 172.20.6.200/32` → туннель → Mac.

Офисная LAN `172.20.0.0/24` должна остаться на policy LAN↔LAN, не уходить в catch-all `0.0.0.0/0`.

---

## 3. Порядок включения

1. Офис RB2011: policy + masquerade + forward
2. do-hex01: skip NAT + policy + forward
3. Проверить policy `A` / PH2 на обеих сторонах
4. **Последним** — TCP/IP Mac

Не менять шлюз Mac раньше роутеров.

---

## 4. Офис RB2011 (ROS 6.49.7)

Winbox/Terminal офиса. Порядок policy: LAN↔LAN и HA **выше** Mac catch-all.

```text
/ip ipsec policy add peer=dominicana tunnel=yes src-address=0.0.0.0/0 dst-address=172.20.6.200/32 proposal=dominicana comment="inet to Mac via office"

/ip firewall nat add chain=srcnat action=masquerade src-address=172.20.6.200/32 dst-address=!172.20.0.0/16 out-interface=ether1 comment="Mac egress via office WAN"

/ip firewall filter add chain=forward action=accept place-before=0 src-address=172.20.6.200 comment="Mac via tunnel to inet"
/ip firewall filter add chain=forward action=accept place-before=0 dst-address=172.20.6.200 connection-state=established,related comment="Mac return"
```

Masquerade Mac должен стоять **выше** общего `masquerade out-interface=ether1`. Иначе сработает общий masquerade — для выхода этого часто достаточно, но отдельное правило должно быть выше.

`srcnat accept` для LAN↔LAN и HA skip masquerade не трогать.

### Перенос NAT на RouterOS 6

Номера брать **только** из полного `/ip firewall nat print without-paging`.

`print where chain=srcnat` нумерует srcnat заново с 0. `move` смотрит полную таблицу srcnat+dstnat. 2026-12-24 `move 12→11` по фильтрованному print сдвинул dst-nat HA `:8123`, а не правило Mac.

```text
/ip firewall nat print without-paging
/ip firewall nat move numbers=<Mac> destination=<general masquerade ether1>
/ip firewall nat print without-paging
```

`[find comment="..."]` + `[find action=masquerade out-interface=ether1]` даёт `no such item`: под masquerade+ether1 попадают и vpn2, и общий masquerade.

После переноса 2026-12-24: `Mac egress via office WAN` выше общего masquerade. dst-nat HA `:8123` съехал на одну строку, публикация `:8123` осталась живой.

---

## 5. Доминикана do-hex01 (ROS 6.49.11)

Mac нельзя NAT-ить на hEX: иначе policy не увидит `172.20.6.200`.

```text
/ip firewall nat add chain=srcnat action=accept place-before=0 src-address=172.20.6.200 comment="Mac skip NAT into office tunnel"

/ip ipsec policy add peer=office tunnel=yes src-address=172.20.6.200/32 dst-address=0.0.0.0/0 proposal=office comment="Mac full inet via office"

/ip firewall filter add chain=forward action=accept place-before=0 src-address=172.20.6.200 comment="Mac to tunnel/inet"
/ip firewall filter add chain=forward action=accept place-before=0 dst-address=172.20.6.200 connection-state=established,related comment="Mac return"
```

Policy `Dominicana <-> office` (`172.20.6.0/24 → 172.20.0.0/24`) должна остаться **выше** `Mac full inet via office`.

На hEX 2026-12-24 после add: Mac policy сразу `A`, `PH2-COUNT=1`; LAN и HA policy тоже `A`.

---

## 6. TCP/IP Mac

Только после живых policy на обоих MikroTik. Вручную, не DHCP (иначе Keenetic снова выдаст GW `172.20.6.1`).

| Поле | Включить офис | Обычный режим |
|------|----------------|----------------|
| IP | `172.20.6.200` | `172.20.6.200` / DHCP |
| Маска | `255.255.255.0` | `255.255.255.0` |
| Маршрутизатор | `172.20.6.50` | `172.20.6.1` |
| DNS | `8.8.8.8` | `8.8.8.8` |

---

## 7. Проверка

Офис:

```text
/ip ipsec active-peers print
/ip ipsec policy print where peer=dominicana
/ip firewall nat print without-paging
/ip firewall filter print where chain=forward
/ping 172.20.6.50 count=5 src-address=172.20.0.1
/ping 172.20.6.200 count=5 src-address=172.20.0.1
```

До включения hEX policy Mac на офисе без флага `A`, `PH2-COUNT=0` — это норма. После hEX — ждать `A`.

do-hex01:

```text
/ip ipsec policy print
/ip firewall nat print where chain=srcnat
/ip firewall filter print where chain=forward
/ping 172.20.0.1 count=5
```

Mac после смены шлюза на `.50`:

```bash
curl -sS -m 10 https://api.ipify.org; echo
ping -c 3 172.20.0.1
ping -c 3 172.20.6.1
```

| Проверка | Офисный выход | Обычный режим |
|----------|----------------|----------------|
| Mac ipify | `37.228.88.x` | `74.244.x.x` Starlink |
| ping `172.20.0.1` | ок | ок |
| HA ipify | по-прежнему Starlink | Starlink |

---

## 8. Откат

Быстрый: на Mac маршрутизатор `172.20.6.1` или снова DHCP.

Полный: disable/remove policy/NAT/filter с комментариями `Mac` / `inet to Mac` / `Mac full inet` / `Mac skip NAT` / `Mac egress` на обоих MikroTik.

Policy HA и LAN↔LAN не трогать.

---

## 9. Диагностика с Mac

SSH на офисный `172.20.0.1:22` с Mac в Доминикане может быть закрыт; Winbox `8291` открыт. hEX: SSH/Winbox/`8291` на `172.20.6.50`.

---

## Обновлено

2026-12-24 — внедрено: Mac full inet через офис; затем шлюз Mac возвращён на `172.20.6.1`.
