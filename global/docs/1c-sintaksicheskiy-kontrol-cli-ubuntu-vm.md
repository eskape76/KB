# Синтаксический контроль конфигурации (CLI, Ubuntu VM)

Платформа **8.3.27.2074**, пакетный запуск **DESIGNER** (`1cv8 DESIGNER`).

Официальное описание команд — **Приложение 7** к руководству администратора: [1c-cli-komandnaya-stroka/prilozhenie-7-parametry-komandnoy-stroki.html](./1c-cli-komandnaya-stroka/prilozhenie-7-parametry-komandnoy-stroki.html) (§7.4.5.3 `/CheckModules`, §7.4.5.2 `/CheckConfig`, параметр `/Out`).

Связано: [chastichnaya-zagruzka-vygruzka-konfiguracii-ubuntu-vm.md](./chastichnaya-zagruzka-vygruzka-konfiguracii-ubuntu-vm.md), [zagruzka-cf-v-ib-ubuntu-vm.md](./zagruzka-cf-v-ib-ubuntu-vm.md).

---

## Когда выполнять

**Не по умолчанию.** Синтаксический контроль — **только по явному запросу** владельца («синтаксический контроль», «CheckModules», флаг `--check-syntax` в скриптах заливки).

Рутина после заливки: `/LoadConfigFromFiles` (или `/LoadCfg`) + **`/UpdateDBCfg -server`** без ожидания `CheckModules` (быстрее на ~1–3 мин).

Если контроль запрошен и в логе есть **критические синтаксические ошибки** — сообщить владельцу / разработчику.

---

## Команда: `/CheckModules`

Из Приложения 7 (§7.4.5.3):

```text
/CheckModules [-ThinClient] [-WebClient] ... [-Server] ... [-ExtendedModulesCheck] ...
```

- Нужен **хотя бы один** параметр режима; без них проверка **не выполняется**.
- Для ЗУП на серверной ИБ типичная пара: **`-ThinClient -Server`** (тонкий клиент + сервер).
- `-ExtendedModulesCheck` — дополнительная проверка (опционально, дольше).

### Скрипт (после partial/full load)

```bash
cd ~/Documents/Cursor/v8_SelfStorage_Acc
./scripts/vm_partial_load_config.sh --profile dubai --check-syntax
```

### Пример вручную (Ubuntu VM, SSH с Mac)

```bash
ssh ubuntu 'set -euo pipefail
export DISPLAY=:0 LANG=ru_RU.UTF-8
CV8=/opt/1cv8/arm64/8.3.27.2074/1cv8
CONN="/S\"ubuntu:1541/hhhrm_dubai_karasev\""
LOG=/tmp/check_modules_hhhrm_dubai_karasev.log
USER1C="<администратор_ИБ>"
PASS1C="<пароль_1С>"

$CV8 DESIGNER $CONN /N"$USER1C" /P"$PASS1C" \
  /DisableStartupMessages /DisableStartupDialogs \
  /CheckModules -ThinClient -Server \
  /Out "$LOG"

RC=$?
echo CheckModules exit=$RC
tail -40 "$LOG"
exit $RC'
```

Учётка — из `default.<Ref>.vrd` в `v8_SelfStorage_Acc` (парсится автоматически в скриптах заливки).

---

## Параметр `/Out` (файл сообщений)

Из Приложения 7 (общие параметры DESIGNER):

```text
/Out <имя файла> [-NoTruncate]
```

| Свойство | Значение |
|----------|----------|
| Назначение | Файл служебных сообщений пакетной команды |
| Кодировка | **UTF-8** |
| Буферизация | В пакетном режиме **нет** — строки пишутся сразу, файл можно `tail -f` во время прогона |
| `-NoTruncate` | Не очищать файл перед записью (в тонком клиенте не используется) |

Типичные строки результата:

| В логе | Интерпретация |
|--------|----------------|
| `No syntax errors found!` | Синтаксических ошибок нет |
| `Double quote (") is missing`, `Expecting ';'`, `Unknown operator` | Ошибки в модуле — эскалация разработчику |
| Пустой лог (только BOM) | Подозрительно; перепроверить `-ThinClient` / `-Server` |

Exit-код `1cv8` при ошибках синтаксиса может оставаться `0` — ориентир на **текст в `/Out`**.

---

## `/CheckConfig` (опционально, шире)

§7.4.5.2 — централизованная проверка конфигурации. Дольше, чем `/CheckModules`; только по отдельному запросу.

---

## Антипаттерны

| Не делать | Почему |
|-----------|--------|
| Гонять `CheckModules` после каждой заливки без запроса | +1–3 мин ожидания; по умолчанию не нужно |
| `/CheckModules` без `-ThinClient` / `-Server` | Проверка не запустится или неполная |
| Считать успехом только exit=0 без чтения `/Out` | Ошибки могут быть только в файле сообщений |

---

*Документ в `~/Documents/Cursor/knowledgebase/docs/`. Источник: Приложение 7 ИТС 8.5.4, практика ЗУПХХ на Ubuntu VM, июнь 2026.*
