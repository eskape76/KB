# IR ICPM-TS01 — этап 2 (lateral / «не ушли ли дальше»)

Продолжение инцидента NemesIIS на терминалке. **П.1 (улики + containment) завершён** — см. [README_P1.md](./README_P1.md) в этой же папке.

## Контекст для соседнего чата

| | |
|--|--|
| Хост | **ICPM-TS01** `172.20.0.207` |
| Суть | Pre-auth RCE NemesIIS (CVE-2026-142748) через IIS/RD Web на 443 |
| Старт в логах | **09.12.2026 19:17** (`107.189.10.95`) |
| Старт Defender | **10.12.2026 03:26** |
| Контекст | `DefaultAppPool` / `RDWebAccess` → **GodPotato** → **SYSTEM** |
| C2 download | `45.248.9.172:8518` → `cve.exe` |
| Containment | WAN NAT 443/3391 off; FW block 80/443; W3SVC/WAS/TSGateway disabled |
| Улики | `Accounting/IR_ICPM-TS01_20261215/extracted/...` |
| Доступ к 207 | WinRM: `ICPM-TS01\ekarasev-local-admin` (не DA). TrustedHosts: `172.20.0.207` |
| Чистый хост | ICPM-HOST01 `172.20.0.254` |
| MikroTik офис | `172.20.0.1` (Winbox) |

**Не делать:** логин DA на 207; включать IIS/RD Web наружу; запускать `reconstructed_*.bin`.

## Цель п.2

Проверить, использовали ли 207 как плацдарм в домен / другие серверы.

## Чеклист п.2

### A. Исходящий RDP с 207 → PIR

На MikroTik: `172.20.0.207 → 172.18.59.107:3389` (долгая сессия).  
`172.18.0.0/16` = IPsec **PIR**. Владелец подтвердил: **это его рабочий RDP в PIR с TS01** — не считать автоматическим lateral malware.

- [ ] На всякий случай: процесс = `mstsc` / сессия вашего пользователя (не SYSTEM/w3wp)
- [ ] Других исходящих RDP с 207 на не-PIR / незнакомые хосты с 09.12 — нет?
- [ ] На `.107` не появлялось странного после сессий с TS01 (низкий приоритет, если только вы ходили)

### B. Домен / DC

- [ ] Security log DC: logon **4624/4625** с `ICPM-TS01` / `172.20.0.207` с **09.12**
- [ ] Входы учётки DA (пароль уже сменён) с TS01 и на другие серверы
- [ ] Новые локальные админы / GPO / scheduled tasks на DC — только если есть сигнал

### C. Соседние серверы

- [ ] `ICPM-IIS01` — уже чистый по IOC + KB5137290; при п.2 — только проверить логины с TS01
- [ ] `172.20.0.203` (много исходящих HTTPS с TS01 в netstat — возможно Exchange/внутренний HTTPS) — что за хост
- [ ] Другие IIS с классическим ASP.NET: патч KB5137290 / KB5137289 + KB5143582

### D. Индикаторы сети (блок-лист / охота)

Имеет смысл поискать в firewall/прокси/других IIS:

**C2:** `45.248.9.172`  
**Активные exploit-источники (топ):**  
`185.191.119.172`, `64.118.154.79`, `107.175.172.60`, `43.240.73.128`, `174.138.67.193`, `107.189.10.95`, `194.87.80.211`, …

Полный разбор топа — в README_P1.

**Хеши (VirusTotal):**

```
cve.exe     SHA256 5d2819c57446704caf5db66671de4b63e97fb908dd1254a5d8316085d02ab738
GodPotato   SHA256 9a8e9d587b570d4074f1c8317b163aa8d0c566efd88f294d9d85bc7776352a28
```

### E. После п.2

- Решение: restore pre-08.12 **или** rebuild TS01  
- Не публиковать 443 TS01 в интернет без патча + hardening  
- DA только break-glass  

## Стартовые команды (черновик)

```powershell
# с HOST01, локальный админ TS01
$local = Get-Credential   # ICPM-TS01\ekarasev-local-admin

# кто сейчас на .107 с 207
Invoke-Command -ComputerName 172.20.0.207 -Credential $local -Authentication Negotiate -ScriptBlock {
  Get-NetTCPConnection -RemoteAddress 172.18.59.107 -EA SilentlyContinue |
    Select-Object LocalAddress, LocalPort, RemoteAddress, RemotePort, State, OwningProcess
  Get-Process -Id (Get-NetTCPConnection -RemoteAddress 172.18.59.107 -EA SilentlyContinue).OwningProcess -EA SilentlyContinue |
    Select-Object Id, ProcessName, Path
}

# имя .107 из DNS/AD
Resolve-DnsName 172.18.59.107 -EA SilentlyContinue
ping -a 172.18.59.107
```

На DC (отдельная сессия, не с TS01):

```powershell
# пример: события входа с машины TS01 за период (уточнить LogName/фильтр под вашу инфраструктуру)
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4624; StartTime=(Get-Date '2026-12-09')} -MaxEvents 5000 -EA SilentlyContinue |
  Where-Object { $_.Message -match 'ICPM-TS01|172\.20\.0\.207' } |
  Select-Object TimeCreated, Id -First 50
```

---

**Статус для нового чата:** начать с п.2A (`172.18.59.107`) и п.2B (логи DC).
