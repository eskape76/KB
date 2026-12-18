# ИнтеграцияЗУП — обработка InjectionPort

Провайдер биллинга ходит в ЗУП через **InjectionPort** (`executeBody`), закидывая внешнюю обработку `ZupIntegrationProbe`.

## Артефакты

| Файл | Назначение |
|------|------------|
| [ZupIntegrationProbe.epf](./ZupIntegrationProbe.epf) | Готовый `.epf` для `requestStructure.body` |
| [ZupIntegrationProbe_ObjectModule.bsl](./ZupIntegrationProbe_ObjectModule.bsl) | Исходник модуля объекта |
| [ZupIntegrationProbe_FormModule.bsl](./ZupIntegrationProbe_FormModule.bsl) | Форма отладки (JSON in/out) |
| [connectorapi_zup_obshij1_probe_inject.json](./connectorapi_zup_obshij1_probe_inject.json) | POST body connectorapi (smoke через КЦ) |
| [query_zup_ib_org_tarif_prod.txt](./query_zup_ib_org_tarif_prod.txt) | Read-only выборка ЗУП+тариф ЗП |

Сборка EPF на VM: `scripts/vm_build_zup_integration_probe_epf.sh`.

## Контракт запроса (`ZupIntegrationProbe`)

```json
{
  "command": "executeBody",
  "body": "<base64 epf>",
  "ZupIntegrationProbe": {
    "organizationINN": "7743093713",
    "organizationName": "",
    "month": "2026-11",
    "includeTimesheetPdf": true
  }
}
```

| Поле | Обязательно | Смысл |
|------|-------------|--------|
| `organizationINN` / `organizationName` | один из | организация в ЗУП |
| `month` | да (если указана орг.) | `yyyy-MM` / `yyyyMM` / дата |
| `includeTimesheetPdf` | нет (default true) | класть PDF табеля в ответ |

Без организации — короткий smoke (метаданные + счётчики организаций/сотрудников/физлиц).

## Ответ (`responseStructure.ZupIntegrationProbe`)

- метаданные базы / `probeVersion` (`0.4.0`)
- `employees[]`: сотрудники за месяц
  - `employeeRef`, `employeeName`, `employeeCode`
  - `individualRef`, `individualName`, `individualINN`
  - `workedAtMonthStart` — работали на 1-е число месяца
  - `hiredInMonth` — приняты в течение месяца
- агрегаты:
  - `employeesCount` / `employeesWorkedAtMonthStart` / `employeesHiredInMonth`
  - `individualsCount` / `individualsWorkedAtMonthStart` / `individualsHiredInMonth`
- `timesheetPdfBase64` + `timesheetFileName` + `timesheetSource` (`document` \| `report`)
  - сначала ищет проведённый `ТабельУчетаРабочегоВремени` за месяц (Т-13)
  - иначе формирует отчёт `УнифицированнаяФормаТ13` (без записи в ИБ)

## Хост InjectionPort

На `ЗУП_Общий1` CNAME `v8_HRM.1C.dt51.lan` даёт IIS 401; рабочий хост для ОС-аутентификации с КЦ: **`dt51-1c01`** (ресурс `/v8_HRM/hs/injectionport/createtask`).

## Прод КЦ (read-only / инъекция)

Канон: [docs/connectorapi-prod-kc.md](../../docs/connectorapi-prod-kc.md). Нужен VPN **dt51**.
