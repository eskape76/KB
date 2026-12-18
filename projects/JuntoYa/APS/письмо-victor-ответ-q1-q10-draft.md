# Черновик ответа Victor (Codeando) — EN

---

## 2026-10-15 — thank-you after fixes (готово к отправке)

| Поле | Значение |
|---|---|
| Статус | черновик |
| Кому | Victor Pérez `<vperez@codeando.com.do>` |
| Тема | `Re: APS 2026 — Odoo vs Excel payroll questions (answers only)` |

```text
Hi Victor,

Thank you for applying the fixes and for the recalculation diff.

I checked the figures on our side — they match my data. I have no further questions for now.

Best regards,
Evgeniy
```

---

## 2026-10-01 — approve fixes (уже отправлено 01.10)

| Поле | Значение |
|---|---|
| Статус | отправлено 2026-10-01 |
| Дата подготовки | 2026-10-01 |
| Кому | Victor Pérez `<vperez@codeando.com.do>` |
| Тема | `Re: APS 2026 — Odoo vs Excel payroll questions (answers only)` |
| Суть | Approve фиксы **Q4, Q6 (REAL > DLAB), B, C** + config **D**; Finding A — сами с клиентом; **E** — ждём 2027 |

---

## English (ready to paste)

```text
Subject: Re: APS 2026 — Odoo vs Excel payroll questions (answers only)

Hi Victor,

Thank you for the Q1–Q10 analysis. We compared it with our Excel reconciliation.

Please proceed with the following items and apply them directly on our database (erp.juntoya.com):

- Q4 — ISR on the incomplete final quincena
- Q6 — when both inputs are present, REAL takes precedence over DLAB (confirmed)
- Finding B — first-quincena ISR base / loaded inputs
- Finding C — SRLC base
- Finding D — update SVDS / SFS / SRL ceilings to Res. 01-2025

Finding A (INC / fixed “otros ingresos fijos”): we will discuss this with the Client ourselves and will try to reconfigure Odoo on our side. No change from your side on INC for now.

Finding E (2027 ISR scale): noted — we will come back to this ahead of the first 2027 payroll.

After the fixes, please recompute January–August, share the diff against the current values, and write back when everything is done.

Best regards,
Evgeniy
```

---

## Кратко по-русски (для себя)

- Спасибо, сверку прочитали.
- Фиксы **Q4, Q6 (REAL > DLAB), B, C** + актуализация потолков **D** — сразу в нашу БД (`erp.juntoya.com`), затем recompute янв–авг, diff и отписка, когда всё готово.
- **Finding A (INC):** обсудим с клиентом и попробуем донастроить Odoo сами.
- **Finding E:** ждём 2027, сейчас не трогаем.
- Module-correct / Excel-side (Q1–Q3, Q5, Q7–Q10) отдельно не перечисляем — в работу не берём.
