# IR ICPM-TS01 — этап 1 (улики + containment) — итог

**Хост:** ICPM-TS01 (`172.20.0.207`)  
**Архив:** `IR_from_ICPM-TS01_20261215_2248.zip`  
**Распаковано:** `extracted/IR_from_ICPM-TS01_20261215_2248/`  
**Дата сбора:** 15.12.2026 ~22:40–22:48

## Containment (уже сделано)

- MikroTik: NAT `443` и `3391/udp` → 207 **disabled**; filter drop tcp/80,443 → 207
- На хосте: W3SVC / WAS / TSGateway Stopped+Disabled; FW `IR-BLOCK-IIS-80/443`
- SSL cert `0.0.0.0:443` удалён; локальный админ `ekarasev-local-admin`
- DA-пароль сменён (после входа DA с 207 на IIS01)

## Состав улик

| Артефакт | Назначение |
|----------|------------|
| `MpThreat*.csv`, `MpComputerStatus.csv` | история Defender |
| `iis_logs/W3SVC1/u_ex261207…215.log` | IIS access logs |
| `ioc_files/` | `o`, `e`, `nempriv_*.txt`, чанки `cve.exe_*.b64`, `GodPotato.exe_*.b64` |
| `IR_sources_manifest.txt` | откуда что снято |
| `reconstructed_cve.exe.bin`, `reconstructed_GodPotato.exe.bin` | собраны из b64 **только для хеша**, не запускать |

## Что в «исполняемых»

Это **не готовые exe в архиве**, а base64-чанки payload’ов. Собраны в `.bin`:

| Файл | SHA256 | Примечание |
|------|--------|------------|
| `reconstructed_cve.exe.bin` | `5d2819c57446704caf5db66671de4b63e97fb908dd1254a5d8316085d02ab738` | MZ/PE; качали с `http://45.248.9.172:8518/.../cve.exe` (Defender 10.12) |
| `reconstructed_GodPotato.exe.bin` | `9a8e9d587b570d4074f1c8317b163aa8d0c566efd88f294d9d85bc7776352a28` | MZ/PE; priv-esc |

**Не запускать.** Для идентификации:

1. [VirusTotal](https://www.virustotal.com/) → Search по SHA256 (предпочтительно) или Upload `.bin`
2. Локально: Defender/`clamscan` по файлу — ок; **не** двойной клик / не wine

`o` — вывод разведки (reg CLSID/password UX и т.п.)  
`e` — пустой  
`nempriv_*.txt` — `whoami`/privileges под `iis apppool\defaultapppool` (есть `SeImpersonatePrivilege` → путь к GodPotato)

## Defender — кто «внутри»

Контекст заражения (не доменный юзер):

| DomainUser | Детектов | Процесс |
|------------|----------|---------|
| `IIS APPPOOL\DefaultAppPool` | 88 | `w3wp.exe` |
| `IIS APPPOOL\RDWebAccess` | 10 | `w3wp.exe` |
| `NT AUTHORITY\SYSTEM` | 7 | post-exploit / cleanup |

Угрозы: IISNemes (ещё был Active на момент дампа), GodPotato (Executed), Webshell, SuspVbBreakOut, Ceprolad.  
Первый детект: **10.12.2026 03:26:50** (webshell / SYSTEM).  
Последний в дампе: **15.12.2026 21:45**.

## IIS — кто бил с WAN (NemesIIS-подобные запросы)

В логах payload ломает разбор полей; `c-ip` извлечён по шаблону `443 - <ip>`.

**Первый exploit-подобный запрос в логах:** 09.12.2026 **19:17:50** с **`107.189.10.95`** (раньше первого детекта Defender).

Топ источников exploit-запросов:

| Запросов | IP | Первый раз | ASN / org (whois) |
|----------|-----|------------|-------------------|
| 1204 | 185.191.119.172 | 11.12 12:51 | Cherry Servers (LT) |
| 240 | 64.118.154.79 | 13.12 09:24 | RIPE |
| 189 | 107.175.172.60 | 10.12 22:09 | HostPapa (US) |
| 128 | 43.240.73.128 | 10.12 04:03 | Zhejiang Zhiyun (CN) |
| 90 | 174.138.67.193 | 10.12 18:52 | DigitalOcean (US) |
| 71 | 187.142.197.141 | 15.12 09:36 | MX |
| 63 | 154.83.199.37 | 15.12 18:44 | UCloud |
| 61 | 194.87.80.211 | 10.12 17:07 | RUVDS / MT FINANCE (RU) |

Всего ~**3048** exploit-like строк, **~74** уникальных IP — массовый интернет-скан/эксплуатация, не один «хакер изнутри».

C2 скачивания `cve.exe` (**45.248.9.172**, CN/APNIC Bangrun) в **входящих** IIS-логах нет (это исходящий с 207).

Отдельно (не exploit URI): много шумового скана RD Web / ботов (GCP `35.x`, и т.д.).

Сессия WAN на 443 до containment: `93.190.230.95` — Smart Telecom, СПб (RU) — возможно свой/провайдерский клиент, не обязательно атакующий.

## Что ещё по п.1 (опционально, не блокер)

- [ ] Прогнать два SHA256 на VirusTotal, сохранить отчёт PDF/скрин в эту папку
- [ ] HTTPERR / RD Gateway audit (если ещё не сняты) с 207
- [ ] Security log 4688 (process create) с 09–15.12 — тяжёлый, по желанию
- [ ] Не удалять `C:\IR*` на HOST01 и эту папку в проекте
- [ ] OOB **KB5143582** на IIS01 (если ещё не стоял) — hardening, не «улика»

П.1 по сути **закрыт** для перехода к п.2.

## П.2

См. отдельный файл: [P2_LATERAL_BRIEF.md](./P2_LATERAL_BRIEF.md)
