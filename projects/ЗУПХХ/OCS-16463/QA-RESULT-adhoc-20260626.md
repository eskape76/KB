# OCS-16463 / HRT-532 — QA: ad-hoc прогоны connectorapi

**Jira:** https://jira.hh.ru/browse/OCS-16463  
**Дата:** 26.06.2026  
**QA:** Экипаж 1С  
**Вход:** `20260626_135900_OCS-16463_TEAMLEAD-FORWARD-QA-adhoc-tests.md`  
**Контекст:** merge-ready уже принят; прогоны по запросу владельца (добить «не в последнем прогоне»).

---

## Резолюция ad-hoc

**Информативный ok** — новых blocker/major нет. Известные ограничения без изменений.

---

## Прогоны (26.06.2026)

Перед каждым запуском:

```bash
env -u OFFICE_EKARASEV_PASSWORD -u CONNECTOR_HTTP_PASSWORD -u CONNECTOR_HTTP_USER
```

Шаблон:

```bash
cd ~/Documents/Cursor/ЗУПХХ
python3 ~/Documents/Cursor/v8_SelfStorage_Acc/scripts/connectorapi_1c.py \
  --profile <профиль> \
  code-file OCS-16463/<скрипт>.bsl
```

### 1. `connectorapi_dubai_org_valuta.bsl` — профиль `hhhrm_dubai_vm`

| Метрика | Ожидание | Факт | Статус |
|---------|----------|------|--------|
| code | 200 | 200 | ok |
| HH Tech FZ-LLC / валюта | AED | AED (String с хвостовыми пробелами) | ok |
| ИП HH Tech FZ-LLC | EUR | EUR | ok |
| org без валюты | пусто | пусто у ИП/управленческой | ok |

### 2. `connectorapi_dubai_kurs_ue.bsl` — `hhhrm_dubai_vm`

| Метрика | Ожидание | Факт | Статус |
|---------|----------|------|--------|
| code | 200 | 200 | ok |
| HH Tech / период / курс | срез на дату | 2023-03-01, 3,6700, AED | ok |
| ИП HH Tech | курс | пусто (нет среза) | info |

### 3. `connectorapi_dubai_kurs_stats.bsl` — `hhhrm_dubai_vm`

| Метрика | Ожидание | Факт | Статус |
|---------|----------|------|--------|
| code | 200 | 200 | ok |
| работающих всего | > 0 | 79 | ok |
| без актуального K | 0 | 0 | ok |
| без актуального оклада RUB | 0 | 0 | ok |
| распределение K | диапазон 65–103 | 65,00 … 103,43 | ok |

### 4. `connectorapi_pvh_hh_valuta_check.bsl`

**Dubai (`hhhrm_dubai_vm`):**

| Метрика | Ожидание | Факт | Статус |
|---------|----------|------|--------|
| code | 200 | 200 | ok |
| пвх_найден | да | да | ok |
| тип | String | String | ok |
| значения | AED, EUR | AED (сокрлп 3), EUR (сокрлп 3) | ok |
| равно_RUB / равно_руб | No | No | ok |

**АП3 — RU preprod (`hhhrm_vm`, hhhrm_31_karasev):**

| Метрика | Ожидание | Факт | Статус |
|---------|----------|------|--------|
| code | 200 | 200 | ok |
| пвх_найден | **нет** (as-is) | **нет** | ok (АП3) |

### 5. `connectorapi_edp_init_smoke.bsl` — `hhhrm_dubai_vm`

| Метрика | Ожидание | Факт | Статус |
|---------|----------|------|--------|
| code | 200 | 200 | ok |
| `ЭтоОбработка()` | Ложь вне контекста обработки | No (Ложь) | ok |
| падение модуля | нет | нет | ok |

---

## Меню скриптов (справочно)

| Скрипт | Назначение | Статус ad-hoc 26.06 |
|--------|------------|---------------------|
| `connectorapi_fx_helper_smoke.bsl` | FX helper, HH Tech vs пустая org | ok (ранее) |
| `connectorapi_dubai_serialize_vs_report.bsl` | E2E слой A+B (ADR-003) | ok (ранее) |
| `connectorapi_dubai_formula_sverka.bsl` | регресс формул K/U | ok (ранее) |
| `connectorapi_dubai_report_sverka.bsl` | сверка через СКД | code 500 (известно) |
| `connectorapi_dubai_org_valuta.bsl` | валюты org Dubai | **ok** |
| `connectorapi_dubai_kurs_ue.bsl` | срез КурсУЕ | **ok** |
| `connectorapi_dubai_kurs_stats.bsl` | статистика K | **ok** |
| `connectorapi_pvh_hh_valuta_check.bsl` | ПВХ / АП3 | **ok** (dubai + hhhrm_vm) |
| `connectorapi_edp_init_smoke.bsl` | smoke модуля EDP | **ok** |

---

## Покрытие АП (дополнение)

| АП | ad-hoc | Комментарий |
|----|--------|-------------|
| АП1 | без изменений | основной E2E — в `QA-RESULT-serialize-vs-report-vm.md` |
| АП3 | **подтверждён** | Dubai: ПВХ есть; hhhrm_vm: ПВХ нет |
| АП2, АП4–АП7 | без новых прогонов | по запросу владельца |

---

## Дефекты

Новых blocker / major / minor **не выявлено**.

### Известные ограничения (без изменений)

1. `report_sverka`: code 500 на блоке компенсаций.
2. Значения `ХХ_Валюта` на Dubai — String с хвостовыми пробелами; FX использует `СокрЛП`.
3. `edp_init_smoke`: `ЭтоОбработка() = Ложь` в connectorapi — ожидаемо.

---

## Маршрутизация

| Получатель | Действие |
|------------|----------|
| **Владелец** | информативный отчёт; доп. сценарии — по выбору из меню |
| **Тимлид** | эскалация **не требуется** |

---

## Связанные файлы

- `OCS-16463/QA-RESULT-serialize-vs-report-vm.md`
- `OCS-16463/20260626_135900_OCS-16463_TEAMLEAD-FORWARD-QA-adhoc-tests.md`
