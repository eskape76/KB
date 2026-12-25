# IPsec site-to-site: Офис ↔ Доминикана

Секретный файл (PSK). Права желательно `600`.

Общая KB (архитектура, firewall/NAT, проверки без PSK):  
`~/Documents/Cursor/knowledgebase/docs/ipsec-office-dominicana-mikrotik.md`

## Цель

1. **LAN↔LAN:** `172.20.0.0/24` (офис) ↔ `172.20.6.0/24` (**Доминикана**)
2. **Готово:** egress всего интернета HA `172.20.0.190` через Starlink (Telegram и пр.)

## Endpoint

**`37.228.88.232`** (офис ether1). Не использовать peer vpn2 / PIR.

| Роль | Устройство | Адрес |
|------|------------|-------|
| Responder | RB2011iL офис | local-address `37.228.88.232` |
| Initiator | hEX `do-hex01` | `172.20.6.50` → peer `37.228.88.232` |

## PSK

```
0hfapfXtsL3YomblSSEQs0ofSpIjXpOp
```

## IDs

- office: `fqdn:office.ipsec.local`
- dominicana: `fqdn:do-hex01.ipsec.local`

## Keenetic (Доминикана)

Маршрут: `172.20.0.0/24` → шлюз `172.20.6.50`

---

## A. Офис (RB2011)

```text
/ip ipsec profile add name=dominicana hash-algorithm=sha256 enc-algorithm=aes-256 dh-group=modp2048 lifetime=1d
/ip ipsec proposal add name=dominicana auth-algorithms=sha256 enc-algorithms=aes-256-cbc pfs-group=modp2048 lifetime=1h

/ip ipsec peer add name=dominicana address=0.0.0.0/0 local-address=37.228.88.232 passive=yes send-initial-contact=no exchange-mode=ike2 profile=dominicana

/ip ipsec identity add peer=dominicana auth-method=pre-shared-key secret="0hfapfXtsL3YomblSSEQs0ofSpIjXpOp" my-id=fqdn:office.ipsec.local remote-id=fqdn:do-hex01.ipsec.local

/ip ipsec policy add peer=dominicana tunnel=yes src-address=172.20.0.0/24 dst-address=172.20.6.0/24 proposal=dominicana comment="office <-> Dominicana"

/ip firewall nat add chain=srcnat action=accept place-before=0 src-address=172.20.0.0/24 dst-address=172.20.6.0/24 comment="IPsec bypass NAT office->Dominicana"

/ip firewall filter add chain=input action=accept protocol=udp dst-port=500,4500 dst-address=37.228.88.232 comment="IPsec Dominicana IKE/NAT-T" place-before=0
/ip firewall filter add chain=input action=accept protocol=ipsec-esp dst-address=37.228.88.232 comment="IPsec Dominicana ESP" place-before=0
/ip firewall filter add chain=forward action=accept src-address=172.20.6.0/24 dst-address=172.20.0.0/24 comment="from Dominicana"
/ip firewall filter add chain=forward action=accept src-address=172.20.0.0/24 dst-address=172.20.6.0/24 comment="to Dominicana"
```

---

## B. Доминикана (do-hex01)

```text
/ip ipsec profile add name=office hash-algorithm=sha256 enc-algorithm=aes-256 dh-group=modp2048 lifetime=1d
/ip ipsec proposal add name=office auth-algorithms=sha256 enc-algorithms=aes-256-cbc pfs-group=modp2048 lifetime=1h

/ip ipsec peer add name=office address=37.228.88.232 exchange-mode=ike2 profile=office

/ip ipsec identity add peer=office auth-method=pre-shared-key secret="0hfapfXtsL3YomblSSEQs0ofSpIjXpOp" my-id=fqdn:do-hex01.ipsec.local remote-id=fqdn:office.ipsec.local

/ip ipsec policy add peer=office tunnel=yes src-address=172.20.6.0/24 dst-address=172.20.0.0/24 proposal=office comment="Dominicana <-> office"

/ip firewall nat add chain=srcnat action=accept place-before=0 src-address=172.20.6.0/24 dst-address=172.20.0.0/24 comment="IPsec bypass NAT Dominicana->office"

/ip firewall filter add chain=forward action=accept src-address=172.20.0.0/24 dst-address=172.20.6.0/24 comment="from office"
/ip firewall filter add chain=forward action=accept src-address=172.20.6.0/24 dst-address=172.20.0.0/24 comment="to office"
```

---

## Проверка

Доминикана:
```text
/ip ipsec installed-sa print
/ping 172.20.0.1 count=3
/ping 172.20.0.254 count=3
```

Офис:
```text
/ip ipsec installed-sa print
/ping 172.20.6.50 count=3
```

## C. Telegram API egress для HA `172.20.0.190` через Доминикану

Официальные IPv4 (https://core.telegram.org/resources/cidr.txt):

```
91.108.4.0/22
91.108.8.0/22
91.108.12.0/22
91.108.16.0/22
91.108.20.0/22
91.108.56.0/22
91.105.192.0/23
149.154.160.0/20
185.76.151.0/24
```

### C1. Офис — address-list + policies + accept IPsec in

```text
/ip firewall address-list
add list=TELEGRAM_API address=91.108.4.0/22 comment="Telegram"
add list=TELEGRAM_API address=91.108.8.0/22
add list=TELEGRAM_API address=91.108.12.0/22
add list=TELEGRAM_API address=91.108.16.0/22
add list=TELEGRAM_API address=91.108.20.0/22
add list=TELEGRAM_API address=91.108.56.0/22
add list=TELEGRAM_API address=91.105.192.0/23
add list=TELEGRAM_API address=149.154.160.0/20
add list=TELEGRAM_API address=185.76.151.0/24

/ip firewall filter add chain=forward action=accept place-before=0 ipsec-policy=in,ipsec comment="accept decrypted IPsec (LAN+Telegram)"

/ip ipsec policy
add peer=dominicana tunnel=yes src-address=172.20.0.190/32 dst-address=91.108.4.0/22 proposal=dominicana comment="HA->Telegram"
add peer=dominicana tunnel=yes src-address=172.20.0.190/32 dst-address=91.108.8.0/22 proposal=dominicana comment="HA->Telegram"
add peer=dominicana tunnel=yes src-address=172.20.0.190/32 dst-address=91.108.12.0/22 proposal=dominicana comment="HA->Telegram"
add peer=dominicana tunnel=yes src-address=172.20.0.190/32 dst-address=91.108.16.0/22 proposal=dominicana comment="HA->Telegram"
add peer=dominicana tunnel=yes src-address=172.20.0.190/32 dst-address=91.108.20.0/22 proposal=dominicana comment="HA->Telegram"
add peer=dominicana tunnel=yes src-address=172.20.0.190/32 dst-address=91.108.56.0/22 proposal=dominicana comment="HA->Telegram"
add peer=dominicana tunnel=yes src-address=172.20.0.190/32 dst-address=91.105.192.0/23 proposal=dominicana comment="HA->Telegram"
add peer=dominicana tunnel=yes src-address=172.20.0.190/32 dst-address=149.154.160.0/20 proposal=dominicana comment="HA->Telegram"
add peer=dominicana tunnel=yes src-address=172.20.0.190/32 dst-address=185.76.151.0/24 proposal=dominicana comment="HA->Telegram"
```

### C2. Доминикана — reverse policies + NAT

```text
/ip ipsec policy
add peer=office tunnel=yes src-address=91.108.4.0/22 dst-address=172.20.0.190/32 proposal=office comment="Telegram->HA"
add peer=office tunnel=yes src-address=91.108.8.0/22 dst-address=172.20.0.190/32 proposal=office comment="Telegram->HA"
add peer=office tunnel=yes src-address=91.108.12.0/22 dst-address=172.20.0.190/32 proposal=office comment="Telegram->HA"
add peer=office tunnel=yes src-address=91.108.16.0/22 dst-address=172.20.0.190/32 proposal=office comment="Telegram->HA"
add peer=office tunnel=yes src-address=91.108.20.0/22 dst-address=172.20.0.190/32 proposal=office comment="Telegram->HA"
add peer=office tunnel=yes src-address=91.108.56.0/22 dst-address=172.20.0.190/32 proposal=office comment="Telegram->HA"
add peer=office tunnel=yes src-address=91.105.192.0/23 dst-address=172.20.0.190/32 proposal=office comment="Telegram->HA"
add peer=office tunnel=yes src-address=149.154.160.0/20 dst-address=172.20.0.190/32 proposal=office comment="Telegram->HA"
add peer=office tunnel=yes src-address=185.76.151.0/24 dst-address=172.20.0.190/32 proposal=office comment="Telegram->HA"

/ip firewall nat add chain=srcnat place-before=0 src-address=172.20.0.190 dst-address=!172.20.0.0/16 action=masquerade out-interface=ether1 comment="HA egress via Dominicana/Starlink"

/ip firewall filter add chain=forward place-before=0 src-address=172.20.0.190 action=accept comment="HA via tunnel to inet"
/ip firewall filter add chain=forward place-before=0 dst-address=172.20.0.190 connection-state=established,related action=accept comment="HA return"
```

### Проверка

С офиса / HA:
```text
/ping 149.154.167.51 count=3 src-address=172.20.0.190
```
(или с самой VM HA: `curl -I https://api.telegram.org`)

На Доминикане счётчики SA/policy должны расти.

## D. vpn2 (road-warrior) → Доминикана `172.20.6.0/24`

Телефон на vpn2 получает IP из пула `VPN-pool` (часто `172.20.1.0/24`, **сверить** `/ip pool print`).  
LAN↔LAN покрывает только `172.20.0.0/24` — без доп. policy Доминикана с vpn2 недоступна.

Подставь фактический пул вместо `172.20.1.0/24` во всех командах ниже.

### D1. Офис (RB2011)

```text
/ip pool print
/ip ipsec policy add peer=dominicana tunnel=yes src-address=172.20.1.0/24 dst-address=172.20.6.0/24 proposal=dominicana comment="vpn2 <-> Dominicana"
/ip firewall nat add chain=srcnat action=accept place-before=0 src-address=172.20.1.0/24 dst-address=172.20.6.0/24 comment="IPsec bypass NAT vpn2->Dominicana"
/ip firewall filter add chain=forward action=accept place-before=0 src-address=172.20.1.0/24 dst-address=172.20.6.0/24 comment="vpn2 to Dominicana"
/ip firewall filter add chain=forward action=accept place-before=0 src-address=172.20.6.0/24 dst-address=172.20.1.0/24 comment="Dominicana to vpn2"
```

Accept’ы держать **выше** WAN-drop (как для LAN↔LAN).

### D2. Доминикана (do-hex01)

```text
/ip ipsec policy add peer=office tunnel=yes src-address=172.20.6.0/24 dst-address=172.20.1.0/24 proposal=office comment="Dominicana <-> vpn2"
/ip firewall nat add chain=srcnat action=accept place-before=0 src-address=172.20.6.0/24 dst-address=172.20.1.0/24 comment="IPsec bypass NAT Dominicana->vpn2"
/ip firewall filter add chain=forward action=accept place-before=0 src-address=172.20.1.0/24 dst-address=172.20.6.0/24 comment="from vpn2"
/ip firewall filter add chain=forward action=accept place-before=0 src-address=172.20.6.0/24 dst-address=172.20.1.0/24 comment="to vpn2"
```

### D3. Keenetic (Доминикана)

Статический маршрут возврата (иначе ответ Keenetic/`172.20.6.x` не уйдёт в vpn2-пул):

- `172.20.1.0/24` → gateway **`172.20.6.50`**

Либо расширить существующий `172.20.0.0/24` до `172.20.0.0/16` → `172.20.6.50` (если все площадки в `172.20.x`).

### Проверка

С телефона на vpn2 (LTE/чужой Wi‑Fi, не из офисной LAN):

```text
ping 172.20.0.1
ping 172.20.6.50
ping 172.20.6.1
```

На офисе счётчик policy `vpn2 <-> Dominicana` должен расти.

## Аварии / runbook

Если HA: массовый `unavailable` Aqara + Telegram timeout, а с Mac в Dominicana облака OK —  
**`runbook-ipsec-ha-egress-dominicana.md`** (диагностика PH1/PH2, bounce peer, чеклист).

## E. Mac full inet из Доминиканы через офис

Обратное направление к egress HA: Mac `172.20.6.200` → интернет через офисный WAN.

Policy/NAT/forward, TCP/IP Mac, проверка и откат: `runbook-mac-inet-via-office.md`.

На Mac нельзя ставить шлюз `172.20.0.1`. Для офисного выхода — маршрутизатор `172.20.6.50` **после** policy на RB2011 и do-hex01.

---

## Обновлено

2026-11-30 — endpoint **`37.228.88.232`**; LAN↔LAN ок; добавлен этап Telegram egress для HA.  
2026-11-30 — раздел D: vpn2 → Доминикана (policy + NAT + Keenetic route).  
2026-12-01 — ссылка на runbook egress HA / залипший IPsec.  
2026-12-24 — раздел E: ссылка на Mac full inet через офис.
