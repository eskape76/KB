# Runbook: IPsec Офис ↔ Доминикана и egress HA

Оперативный разбор, когда у Home Assistant (`172.20.0.190`) пропадает интернет через Dominicana / Starlink: Aqara `unavailable`, Telegram timeout, при этом с Mac в Dominicana облака отвечают.

Связанное:
- архитектура / PSK: `ipsec-office-dominicana.md`
- канон без секретов: `~/Documents/Cursor/knowledgebase/docs/ipsec-office-dominicana-mikrotik.md`
- сети: `seti-doma-172.20.md`
- копипаст-диагностика: ниже; файлы `scripts/diag_*` (опционально)

---

## 1. Симптомы

| Признак | Значение |
|---------|----------|
| Массово `unavailable` у розеток/температур Aqara | координатор `aqara_cloud` не достучался до Open API |
| В Core log: `сетевая ошибка` / `Timeout while contacting DNS servers` к `open-*.aqara.com` | сеть/DNS с HA, не «сломан датчик» |
| `telegram_bot.send_message` → timeout | тот же egress |
| С Mac (Starlink `74.244.x.x`) Aqara/Telegram OK | Starlink жив; ломается путь **HA → туннель** |
| Ping Mac → `172.20.0.1` / `.190` loss | часто мёртв и LAN↔LAN Phase 2 |

**Не начинать** с re-auth Aqara / смены токенов, пока не проверен IPsec.

---

## 2. Как должно быть (норма)

```text
HA 172.20.0.190
  → IPsec (office RB2011 ↔ do-hex01)
  → Dominicana LAN / masquerade на hEX
  → Keenetic → Starlink (~74.244.x.x)
```

| Policy | Офис | Dominicana |
|--------|------|------------|
| LAN↔LAN | `172.20.0.0/24 → 172.20.6.0/24` | `172.20.6.0/24 → 172.20.0.0/24` |
| HA full inet | `172.20.0.190/32 → 0.0.0.0/0` | `0.0.0.0/0 → 172.20.0.190/32` |

На обеих сторонах: peer **`established`**, policy флаг **`A`**, `PH2-COUNT ≥ 1` на нужных строках, в `installed-sa` есть ESP к `74.244…` ↔ `37.228.88.232:4500`.

С HA: `curl https://api.ipify.org` → **~74.244.x.x**, не `37.228.88.x`.

---

## 3. Быстрая диагностика (копипаст)

### 3.1 Mac (Dominicana)

```bash
curl -sS -m 10 https://api.ipify.org; echo
curl -sS -m 15 -o /dev/null -w "tg=%{http_code}\n" https://api.telegram.org/
curl -sS -m 15 -o /dev/null -w "aqara=%{http_code}\n" https://open-usa.aqara.com/
ping -c 3 -W 2000 172.20.0.1
ping -c 3 -W 2000 172.20.0.190
```

Ожидание: ipify Starlink, HTTPS 302/200, ping офиса с ответами.  
Если интернет Mac OK, а ping офиса loss — смотреть IPsec, не Aqara.

### 3.2 Офис RB2011

```text
/ip ipsec active-peers print
/ip ipsec policy print where peer=dominicana
/ip ipsec installed-sa print
/ping 172.20.6.50 count=5 src-address=172.20.0.1
```

Плохо:
- peer Dominicana отсутствует / не `established`;
- policy с флагом **`I` (invalid)**, `PH2-COUNT=0`, `sa-src/dst=::`;
- в SA только PIR (`195.16.45.58`), нет пар к `74.244…`.

Ping в Dominicana **всегда** с `src-address=172.20.0.1` (иначе роутер может взять неверный source).

### 3.3 Dominicana do-hex01 (`172.20.6.50`)

```text
/ip ipsec active-peers print
/ip ipsec policy print
/ip ipsec installed-sa print
/ping 172.20.0.1 count=5
/ping 1.1.1.1 count=3
```

Плохо:
- state долго **`message-1-sent`** / не `established` (IKE завис);
- LAN/HA policy без **`A`**, `ph2-state=no-phase2`;
- 1.1.1.1 OK, а `172.20.0.1` timeout → туннель, не Starlink.

### 3.4 HA (Terminal / API)

```bash
curl -sS -m 12 https://api.ipify.org; echo
curl -sS -m 20 -o /dev/null -w "%{http_code} dns=%{time_namelookup}\n" https://open-usa.aqara.com/
curl -sS -m 20 -o /dev/null -w "%{http_code}\n" https://api.telegram.org/
```

Или с Mac: `source ~/.zshrc && python3 scripts/diag_ha_api.py`  
(aqara `setup_retry` + «сетевая ошибка» = egress).

---

## 4. Типичная авария (инцидент 2026-12-01)

| Сторона | Наблюдение |
|---------|------------|
| Офис | peer «established», но policy Dominicana **`I`**, SA Dominicana нет |
| do-hex01 | peer **`message-1-sent` ~8+ ч**, HA policy `no-phase2` |
| HA | Aqara/Telegram/met timeout; устройства `unavailable` |
| Mac | интернет OK |

**Вывод:** Phase 1 залип / зомби, Phase 2 мёртв. NAT/firewall HA и proposal обычно ни при чём.

---

## 5. Лечение: bounce peer

Сначала офис, сразу затем Dominicana.

### Офис

```text
/ip ipsec peer disable dominicana
:delay 2s
/ip ipsec peer enable dominicana
/ip ipsec active-peers print
/ip ipsec policy print where peer=dominicana
/ping 172.20.6.50 count=5 src-address=172.20.0.1
```

### do-hex01

```text
/ip ipsec peer disable office
:delay 2s
/ip ipsec peer enable office
/ip ipsec active-peers print
/ip ipsec policy print
/ping 172.20.0.1 count=5
```

Критерий успеха (1–2 минуты):
- оба peer **`established`**, `PH2-TOTAL ≥ 2` (LAN + HA);
- policy LAN и HA с флагом **`A`**, `PH2-COUNT ≥ 1`;
- ping офис↔Dominicana ~150–200 ms;
- с HA снова ipify `74.244…`, Aqara уходит из `unavailable` (может понадобиться 1 цикл опроса ~5 мин или reload интеграции — **после** живого туннеля).

После правок NAT/policy (не после простого bounce) на офисе:

```text
/ip firewall connection remove [find src-address~"172.20.0.190"]
```

---

## 6. Если bounce не помог

1. **Лог IPsec** на обеих сторонах:  
   `/log print where topics~"ipsec"`  
   Искать `proposal`, `TS unacceptable`, `no proposal chosen`, зацикленный INIT.
2. **Сверить proposal/profile** (`sha256` / `aes-256` / `modp2048`) и зеркальность policy (см. §2).
3. **Офис NAT:** есть `HA skip masquerade (IPsec via Dominicana)` = `accept` для `172.20.0.190` **выше** общего masquerade.  
   Иначе ipify с HA = `37.228.88.x`.
4. **Dominicana NAT:** есть  
   `masquerade src=172.20.0.190 dst=!172.20.0.0/16 out=ether1`.
5. **Keenetic:** маршрут `172.20.0.0/24 → 172.20.6.50`.
6. UDP **500/4500** и ESP на `37.228.88.232` (input офиса).
7. Не путать peer Dominicana с **PIR** (`195.16.45.58` / `.231`) — в `installed-sa` PIR может быть жив при мёртвой Dominicana.

Reload `aqara_cloud` до починки туннеля бесполезен; после починки — по желанию.

---

## 7. Разведение «LAN мёртв / HA жив»

Разные policy:
- HA → 8.8.8.8 / Aqara идёт по **`172.20.0.190/32 → 0.0.0.0/0`**;
- ping RB2011 → `172.20.6.50` — по **LAN↔LAN**.

Может быть HA OK, а ping офиса без `src-address=172.20.0.1` — «красный». Сначала добавить src, потом смотреть флаги LAN-policy.

vpn2→Dominicana (`172.20.1.0/24`) может быть **`X` disabled** — к egress HA не относится.

---

## 8. Чеклист после восстановления

- [ ] peer established, PH2, policy `A` на офисе и do-hex01  
- [ ] ping LAN с `src-address=172.20.0.1`  
- [ ] HA ipify ≈ `74.244.x.x`  
- [ ] Aqara entries `loaded`, ключевые entity не `unavailable`  
- [ ] (опционально) пробное Telegram в **test**-бот, не в семью  

---

## 9. Watchdog на do-hex01 (автоbounce)

На **Dominicana** (`do-hex01`) стоит hybrid-сторож: раз в **2 мин** проверяет туннель и при залипе сам bounce’ит peer `office`.

Исходник / повторный импорт: `scripts/ipsec_watchdog_do_hex01.rsc`

```text
/import file-name=ipsec_watchdog_do_hex01.rsc
```

Логика:
1. Ping `1.1.1.1` — если нет, **не** bounce (это Starlink/WAN).
2. Иначе «плохо», если `ph2-count` LAN-policy = 0 **или** нет SA **или** ping `172.20.0.1` fail.  
   Состояние IKE (`message-1-sent` на rekey) **не** триггерит bounce, пока PH2/ping живы.
3. Два подряд «плохо» → disable/enable peer `office`, потом cooldown **~16 мин** (8 циклов).
4. Если офис лежит — будет пытаться снова после каждого cooldown, пока офис не ответит.

Управление:

```text
/system script print where name=ipsec-watchdog
/system scheduler print where name=ipsec-watchdog
/log print where message~"ipsec-watchdog"
/system script run ipsec-watchdog
/system scheduler disable ipsec-watchdog
/system scheduler enable ipsec-watchdog
```

Тест (туннель должен сам подняться за ~4–6 мин):

```text
/ip ipsec peer disable office
# enable НЕ делать — ждём scheduler; смотреть /log print where message~"ipsec-watchdog"
```

Офисный RB2011 сторож **не** трогает (MVP только initiator).

---

## Обновлено

2026-12-03 — watchdog `ipsec-watchdog` на do-hex01 (scheduler 2m, bounce peer office).  
2026-12-01 — runbook по инциденту: IKE/PH2 залип (`message-1-sent` / policy `I`), bounce peer восстановил HA egress и LAN↔LAN.  
2026-12-24 — обратный сценарий Mac → интернет через офис: `runbook-mac-inet-via-office.md`.
