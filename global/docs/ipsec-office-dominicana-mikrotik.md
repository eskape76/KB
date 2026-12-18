# IPsec site-to-site: Офис (РФ) ↔ Доминикана

Рабочий туннель между офисным MikroTik и hEX в Доминикане (2026-11-30).  
Именование: сеть **`172.20.6.0/24` всегда называть «Доминикана»** (один из домов, не «дом» без уточнения).

Секреты (PSK): также в проекте HA — `HA/knowledgebase/ipsec-office-dominicana.md` (права `600`).

---

## Назначение

1. **LAN↔LAN:** офис `172.20.0.0/24` ↔ Доминикана `172.20.6.0/24`  
   (RDP/SSH/ping хостов с обеих сторон, доступ с Mac в Доминикане к офисным VM).
2. **Egress Home Assistant:** весь интернет с HA `172.20.0.190` через Starlink в Доминикане  
   (обход блокировок Telegram API и пр.).

Не путать с уже существующими VPN на офисном роутере:
- **PIR** — IKEv1 site-to-site на `195.16.45.58`, local `37.228.88.231`
- **vpn2.profaliance.ru** — IKEv2 road-warrior (`ikev2-psk-peer`, mode-config, full tunnel)

Туннель Доминиканы — **отдельный** peer `dominicana` / identity.

---

## Топология

```text
[Офис LAN 172.20.0.0/24]
  bridge1 172.20.0.1
  HA 172.20.0.190 (Hyper-V)
  host MGM 172.20.0.254
        |
[RB2011iL]  ether1: 37.228.88.231, .232, .234 /26  GW 37.228.88.193
  IPsec responder  local-address=37.228.88.232  UDP 500/4500
        ||
   IKEv2 + PSK + NAT-T
        ||
[hEX do-hex01 RB750Gr3]  172.20.6.50/24  ether1 → LAN Keenetic
  IPsec initiator → 37.228.88.232
        |
[Keenetic Giga] 172.20.6.1
  static route: 172.20.0.0/24 → 172.20.6.50
        |
[Starlink]  (egress HA, публичный выход ~74.244.193.93)
```

RTT офис↔Доминикана: порядка **170–200 ms**.

---

## Железо и ОС

| Площадка | Устройство | ROS | Роль |
|----------|------------|-----|------|
| Офис | RB2011iL | **6.49.7**, 64 MB RAM | Responder, LAN `172.20.0.1/24` |
| Доминикана | hEX RB750Gr3 (`do-hex01`) | **6.49.11**, 256 MB | Initiator за NAT, `172.20.6.50` |

WireGuard на офисном RB2011 **недоступен** (нужен ROS7, на 64 MB нецелесообразно) — выбран **IKEv2 IPsec**.

hEX в Доминикане **не заменяет** Keenetic: только клиент LAN + туннель + NAT для HA.

---

## Адресация и endpoint

| Что | Значение |
|-----|----------|
| Офис LAN | `172.20.0.0/24`, GW/роутер `172.20.0.1` |
| Доминикана LAN | `172.20.6.0/24`, Keenetic `172.20.6.1` |
| hEX | `172.20.6.50` |
| HA | `172.20.0.190` (UI/API на порту **80**, снаружи NAT `:8123→80`) |
| IPsec endpoint офиса | **`37.228.88.232`** |
| Identity office | `fqdn:office.ipsec.local` |
| Identity Dominicana | `fqdn:do-hex01.ipsec.local` |

Белые IP офиса на `ether1`:
- `37.228.88.231` — cloud/public, PIR, часть dstnat
- `37.228.88.232` — почта/web/ftp, HA `:8123`, **IPsec Доминикана**
- `37.228.88.234` — свободен (запасной endpoint)

---

## Политики IPsec (факт)

| Направление | src | dst | peer |
|-------------|-----|-----|------|
| LAN↔LAN офис | `172.20.0.0/24` | `172.20.6.0/24` | `dominicana` |
| LAN↔LAN Доминикана | `172.20.6.0/24` | `172.20.0.0/24` | `office` |
| vpn2 → Доминикана (офис) | пул `VPN-pool` (часто `172.20.1.0/24`) | `172.20.6.0/24` | `dominicana` |
| Доминикана → vpn2 | `172.20.6.0/24` | пул `VPN-pool` | `office` |
| HA full inet офис | `172.20.0.190/32` | `0.0.0.0/0` | `dominicana` |
| HA full inet Доминикана | `0.0.0.0/0` | `172.20.0.190/32` | `office` |

Crypto (profile/proposal): SHA256, AES-256, DH modp2048, IKEv2, NAT-T.

PSK: см. секретный файл в проекте HA (`HA/knowledgebase/ipsec-office-dominicana.md`).

---

## Критичные firewall/NAT (уроки внедрения)

### Офис

1. **srcnat accept до masquerade** для трафика в туннель:
   - `172.20.0.0/24` → `172.20.6.0/24` (LAN↔LAN)
   - пул vpn2 (часто `172.20.1.0/24`) → `172.20.6.0/24`
   - **`172.20.0.190` целиком** — иначе masquerade на `.231` ломает match policy HA→inet (symptom: `api.ipify.org` = `37.228.88.231`)
2. **forward accept Доминикана выше WAN-drop**:
   - правило вида `drop new !dstnat in-interface-list=WAN` стоит **после** accept из туннеля  
   - иначе пинг до `172.20.0.1` есть (input), а до хостов `.206` нет (forward)  
   - дополнительно: `forward accept ipsec-policy=in,ipsec`
   - то же для vpn2-пул ↔ `172.20.6.0/24`
3. Input: UDP 500/4500 и ESP на `37.228.88.232`

### Доминикана (hEX)

1. srcnat accept: `172.20.6.0/24` → `172.20.0.0/24` и → vpn2-пул (без NAT в офис/vpn2)
2. masquerade: `src=172.20.0.190` `dst=!172.20.0.0/16` `out-interface=ether1` (HA в интернет через Starlink)
3. forward accept для HA и return; forward accept vpn2-пул ↔ `172.20.6.0/24`

### Keenetic (Доминикана)

Статический маршрут **обязателен**:
- тип: Route to network  
- `172.20.0.0/24` → gateway **`172.20.6.50`**  
- для vpn2: ещё `172.20.1.0/24` → `172.20.6.50` (или сразу `172.20.0.0/16` → `172.20.6.50`)  
Иначе ответы с устройств Доминиканы в офис/vpn2 не вернутся.

Полные команды vpn2→Доминикана: `HA/knowledgebase/ipsec-office-dominicana.md` раздел **D**.

---

## Проверки

```text
# Доминикана
/ip ipsec installed-sa print
/ping 172.20.0.1 count=5
/ping 172.20.0.206 count=5

# Офис
/ip ipsec installed-sa print
/ping 172.20.6.50 count=5
/ping 172.20.6.1 count=5
```

HA (SSH/Terminal add-on) — egress через Доминикану:
```bash
curl -sS -m 10 https://api.ipify.org; echo
# ожидается ~74.244.193.93 (Starlink), НЕ 37.228.88.x
curl -sS -m 15 -o /dev/null -w "%{http_code}\n" https://api.telegram.org/
# ожидается 302/200, не timeout
```

С Mac в Доминикане:
```bash
ping -c 3 172.20.0.190
curl -sS -m 8 -H "Authorization: Bearer $HA_TOKEN" http://172.20.0.190/api/
# порт 8123 на HA напрямую может быть закрыт — UI на :80
```

После смены NAT/policy сбрасывать conntrack HA:
```text
/ip firewall connection remove [find src-address~"172.20.0.190"]
```

---

## Команды воссоздания (кратко)

Актуальные полные блоки add — в `HA/knowledgebase/ipsec-office-dominicana.md` (разделы A/B + HA full inet).  
Ниже — суть HA egress (после уже поднятого LAN↔LAN):

**Офис:**
```text
/ip firewall nat add chain=srcnat place-before=0 action=accept src-address=172.20.0.190 comment="HA skip masquerade (IPsec via Dominicana)"
/ip firewall filter add chain=forward action=accept place-before=0 ipsec-policy=in,ipsec comment="accept decrypted IPsec (LAN+HA inet)"
/ip ipsec policy add peer=dominicana tunnel=yes src-address=172.20.0.190/32 dst-address=0.0.0.0/0 proposal=dominicana comment="HA full inet via Dominicana"
```

**Доминикана:**
```text
/ip ipsec policy add peer=office tunnel=yes src-address=0.0.0.0/0 dst-address=172.20.0.190/32 proposal=office comment="inet to HA via Dominicana"
/ip firewall nat add chain=srcnat place-before=0 src-address=172.20.0.190 dst-address=!172.20.0.0/16 action=masquerade out-interface=ether1 comment="HA full egress via Starlink"
```

Accept forward «from/to Dominicana» на офисе держать **выше** `DROP_FORWARD` WAN:
```text
/ip firewall filter move [find comment="from Dominicana"] destination=0
/ip firewall filter move [find comment="to Dominicana"] destination=1
```

---

## Связанные сервисы

| Сервис | Адрес / заметка |
|--------|-----------------|
| Home Assistant | `172.20.0.190`, снаружи `office.profaliance.ru:8123` → `.190:80` |
| Samba на HA | TCP 445/139 доступны по LAN через туннель (нужен логин add-on) |
| Telegram bot HA | egress через этот туннель; токен в `HA/knowledgebase/telegram-eskapetownhouse-bot.md` |

---

## Обновлено

2026-11-30 — туннель в проде: LAN↔LAN + полный интернет HA через Доминикану; документ в общей KB.  
2026-11-30 — vpn2 (road-warrior) → Доминикана: доп. policy/NAT/маршрут Keenetic на пул `VPN-pool`.
