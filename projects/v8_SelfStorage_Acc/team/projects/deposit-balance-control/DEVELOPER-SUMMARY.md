# SS-DEPOSIT — DEVELOPER-SUMMARY

**Дата:** 2026-10-06 (Europe/Moscow)  
**Форвард code review (hotfix M=0):** [20261006_142832_SS-DEPOSIT_DEVELOPER-FORWARD-CODEREVIEW-deposit-balance-control.md](./20261006_142832_SS-DEPOSIT_DEVELOPER-FORWARD-CODEREVIEW-deposit-balance-control.md)

## Изменённые объекты

| Объект | Файл | Суть |
|--------|------|------|
| `ОбщийМодуль.укб` | `conf_boxes/CommonModules/укб/Ext/Module.bsl` | `ОстатокДепозитногоДоговора`, кап, формат, три текста |
| `Документ.укбСобытиеБокса` | `…/ObjectModule.bsl` | Жёсткий стоп: R=`Сумма`+`СуммаЗачет`, урезание строк КД, сообщение |
| `боксы_РекомендуемыеОперации` | форма Module.bsl | Акты: КД = мин(нехватка аванса, D); D без кэша |
| `боксы_ФормаЭлемента` | форма Module.bsl | Кнопка: отказ при C > D до `СоздатьДокумент` |

## Не делали

- Дефект B (документ расчётов), 76.06, ручная КД вне боксов, прод
- Новый общий модуль / `Выполнить` / COM
- Смена платёжного приоритета, bump `Configuration.xml`
- Комментарии «агент Cursor»

## Hotfix M=0 (после QA)

`Документ.укбСобытиеБокса` ObjectModule:

1. `ОбработкаПроведения`: не читать `.Проведен` у пустого `СвязанныйДокумент`; штраф без КД всё равно начисляет оперативную задолженность; компенсация без КД — выход без падения.
2. M=0 в `ПриЗаписи`: сброс `укбПропуститьСобытиеПриЗаписи` перед `Возврат`.
3. Исключение в `ПриЗаписи`: сброс того же флага.
4. `ПометкаУдаления` в ветке штраф/компенсация: не создавать КД; отменить проведение связанной КД.

Partial: `-Objects` только `Документ.укбСобытиеБокса`, listfile xml+ObjectModule. Commit: `SS-DEPOSIT M=0 не создавать КД при пометке удаления`.

### Самопроверка hotfix

Профиль `selfstorage_vm`, `unset OFFICE_EKARASEV_PASSWORD`.

| Скрипт | Результат |
|--------|-----------|
| `qa_isolate_m0_ap6.bsl` | `ok: true` — M0_штраф, M0_компенсация, АП6 |
| `qa_acceptance_ap1_7.bsl` | `ok: true` — все АП1–7 и N1–N3; B9348=7000, B9218=7220, B9407=7000 |

## Поставка VM

Lock → partial LoadConfigFromFiles → UpdateDBCfg (без `-Server`) → Commit  
Комментарий хранилища: `SS-DEPOSIT контроль остатка депозита 62.02`  
Логи: `/tmp/ss_deposit_partial/` на ubuntu  
Скрипт: [ss_deposit_vm_partial_load.py](./ss_deposit_vm_partial_load.py)

## Самопроверка connectorapi

- **Профиль:** `selfstorage_vm`
- **Дата:** 2026-10-06
- **Команда:**

```bash
unset OFFICE_EKARASEV_PASSWORD
python3 ~/Documents/Cursor/v8_SelfStorage_Acc/scripts/connectorapi_1c.py \
  --profile selfstorage_vm code-file \
  ~/Documents/Cursor/v8_SelfStorage_Acc/team/projects/deposit-balance-control/connectorapi_ostatok_deposita_probe.bsl
```

- **Результат:** `code: 200`, `ok: true`
- **Метрики:** договор `7522-4030`, B=ЭталонB=0, D=0; до перехода контроль=false; кап 100/50→50, 100/0→0; тексты отказа/штрафа/расторжения сформированы.
- **Замечание:** HTTP Basic из `OFFICE_EKARASEV_PASSWORD` ломает профиль VM (401) — для прогона переменную снимать.
