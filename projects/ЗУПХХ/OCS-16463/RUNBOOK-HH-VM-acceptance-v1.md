# OCS-16463 — runbook: HH VM приёмка v1

**ИБ:** `hhhrm_31_karasev`  
**Профиль CLI:** `hhhrm_vm`  
**Listfile:** `partial_load_hhhrm_vm_listfile.txt`  
**ТЗ:** `TZ-HH-CONTOUR-v1.md`

---

## 1. Partial load (admin + разработчик)

Каталог XML на шаре VM:

```text
/media/psf/Documents/Cursor/ЗУПХХ/hrm_dev
```

(или `hrm_dubai` — идентичны для listfile)

Listfile на VM (пути **относительно** каталога XML):

```text
CommonModules/ххИнтеграцияEDP.xml
...
```

Использовать файл из репозитория: `OCS-16463/partial_load_hhhrm_vm_listfile.txt`.

Быстрый путь с Mac (если настроен скрипт):

```bash
cd ~/Documents/Cursor/v8_SelfStorage_Acc
./scripts/vm_partial_load_config.sh --profile dev \
  --listfile ~/Documents/Cursor/ЗУПХХ/OCS-16463/partial_load_hhhrm_vm_listfile.txt
```

Ручной DESIGNER: см. `knowledgebase/docs/chastichnaya-zagruzka-vygruzka-konfiguracii-ubuntu-vm.md`.

**Обязательно после load:** `/UpdateDBCfg -server`.  
**CheckModules:** только по запросу владельца.

---

## 2. Smoke-цепочка (QA)

Профиль и token:

```bash
cd ~/Documents/Cursor/ЗУПХХ
python3 ../v8_SelfStorage_Acc/scripts/connectorapi_1c.py --profile hhhrm_vm execute-code \
  --file OCS-16463/connectorapi_edp_init_smoke.bsl
```

| # | Скрипт | Blocker | Ожидание |
|---|--------|---------|----------|
| 1 | `connectorapi_edp_init_smoke.bsl` | нет | code 200 |
| 2 | `connectorapi_pvh_hh_valuta_check.bsl` | нет | code 200; org без `ХХ_Валюта` |
| 3 | `connectorapi_hh_fx_helper_smoke.bsl` | нет | `нужен_fx = Нет` обе org |
| 4 | `connectorapi_hh_serialize_vs_report.bsl` | **да** | `e2e_plan_fail=0`, `report_fail=0` |
| 5 | `connectorapi_hh_history_vs_report_date_slice.bsl` | **да** | `history_event_fail=0` |
| 6 | `connectorapi_hh_serialize_vs_report.bsl` | **да** | регресс АП1 |

Сохранять CSV/stdout в `OCS-16463/QA-RESULT-hh-contour-*.md`.

---

## 3. Timeout АП2

Если шаг 5 падает по timeout:

1. Повторить **отдельно по org** (временно закомментировать вторую org в массиве или два прогона).
2. Если снова timeout — включить `ЛимитСотрудников = 50` (ADR-006), прогнать срезами, суммировать `history_event_fail`.

---

## 4. Не делать в v1

- Partial load `ххОтчетПоПремированиюСвернутый`
- Правки `ххИнтеграцияEDP` в git
- Прогон `connectorapi_dubai_*` на `hhhrm_vm`
- Публикация в Jira
