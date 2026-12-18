# APS 2026 payroll — Odoo vs Excel discrepancy pack

**What we are asking now:** written **answers** to **Q1–Q7 and Q9–Q10**. Q8 is not a module question (Excel net omitted PRE). **Do not** change code, salary rules, or production states. After the answers we will label each delta ourselves: intended behaviour / looks like a bug / source-file error.

| Field | Value |
|---|---|
| Audience | `l10n_do_hr_payroll` developer (Internos structure) |
| Purpose | Monthly Odoo vs Excel deltas plus questions, so we can tell intended module behaviour from possible bugs and from source-file arithmetic. |
| Company | ADVANCED PROFESSIONAL SOLUTIONS SRL (`res.company` id **11**) |
| Instance | `https://erp.juntoya.com` / db `odoo19db` |
| Period | **January–August 2026** (16 semi-monthly Pay Runs, ids **25–40**) |
| Structure | Nómina de Empleados Internos (id **4**) |
| Schedule | `semi-monthly`, `payment_division=2`, `tss_schedule_retention=distributed` |
| Excel source | workbook *Relación Salarios APS 2026* (employee gross/net columns) |
| Odoo source | computed payslip lines after loading Excel **accruals** as novedades |
| Currency | DOP |
| Δ convention | **Odoo − Excel**. Positive AFP/SFS = module withheld more |
| Match | \|Δ\| &lt; 0.02 treated as rounding |

**Out of this pack:** contractor Pablo/Chopite (not an employee); Francis Bido **settlement** 21,357.69 (not in the 16 regular runs).

**How the test was run:** Excel **earnings** (wage, otros, commissions, bonus, vacation bonus, loans, private ARS) were posted as novedades. **AFP / SFS / ISR** were left to Internos (`compute_sheet`). First quincena of each month was written `state=paid` so the second quincena ISR rule can see `previous_payslip` (Odoo 19 `validated` is **not** in the rule’s `done`/`paid` list — see Q5).

Numeric dump: [`ene-ago-2026-excel-vs-odoo.json`](./ene-ago-2026-excel-vs-odoo.json).

---

## 1. Input → payslip mapping used in the test

| Excel | Novedad `hr.payslip.input.type` | Typical payslip line | In `GROSS` | In `COTSS` (observed) |
|---|---|---|---|---|
| Quincena wage / incomplete-period wage | `REAL` + manual `DLAB` (see Q6) | `APAGAR` | yes | **yes** |
| Otros ingresos fijos | `INC` | `INC` (Otras Remuneraciones) | yes | **no** |
| Incentivo Cierre (commissions) | `COMV` | `COM` (Salario Ordinario) | yes | **yes** |
| Bonificación | `BONO` | `BONOS` | yes | **no** |
| Prima vacacional | `BVAC` | `BVAC` | yes | **no** |
| Préstamo / descuento | `PRE` | `PRE` | no | n/a |
| ARS Humano (private, Mercedes) | `SEC` | `SEC` | no | n/a |

Excel TSS (AFP 2.87% / SFS 3.04%) is computed on **monthly wage only**, except Kenia Pacheco June where Excel also includes prima vacacional in the TSS base.

Odoo TSS uses `COTSS`. Observed: `APAGAR` + `COM`; not `INC`, not `BONOS`, not `BVAC`.

---

## 2. Questions for the developer

Please **answer** each item — no patch in this round. The monthly tables below are the evidence.

| ID | Topic | What we see | What we need |
|---|---|---|---|
| **Q1** | `COTSS` composition | Commissions (`COM` / input `COMV`) enter TSS. `INC`, `BONOS`, `BVAC` do not. | Is that the **intended** Internos rule (`COTSS = SALARIO` / ordinary salary only)? How does the module treat `INC`: ordinary pay or reimbursement — and therefore should `INC` be in TSS and/or ISR? |
| **Q2** | Excel vs module TSS | Every month with commissions, Odoo AFP/SFS &gt; Excel by **2.87% / 3.04% × commission**. Largest: Kenia June (commissions 57,190). | Confirm module is correct so we treat Excel as the wrong TSS base, not a bug. |
| **Q3** | `INFE` (INFOTEP on bonus) | Excel has **no** employee INFOTEP line. Odoo net is ~**0.5% × `BONOS`** lower when bonus exists (Mercedes Apr −800 on 160,000; Kenia Apr −80 on 16,000; Kenia Jul −187.50 on 37,500). | Confirm rate, base (`BONOS` only?), and that this is expected. |
| **Q4** | ISR on last incomplete quincena | Francis Bido **March** (exit 16.03.2026): earnings match; Odoo ISR **+1,074.96** vs Excel. | How does Internos annualize ISR when P2 is 1 day + `INC` 251.78? Is +1,075 expected? |
| **Q5** | ISR `previous_payslip` states | Rule looks for previous slip in `done`/`paid`. Odoo 19 validate lands on **`validated`**, so P2 ISR ignored P1 until we **wrote `paid`**. | Which states does the rule **currently** treat as the previous payslip on Odoo 19? Is that intended? How should a payroll user close P1 so P2 ISR sees it? |
| **Q6** | `DLAB` vs `REAL` | Auto `DLAB` (“contrato cubre N de M días”) is injected in `get_inputs()`. Salary rule `APAGAR` **applies `DLAB` even if `REAL` is present**, so `REAL` never wins. | What precedence is **intended** in Internos: `REAL`, auto-`DLAB`, or both? In the test we posted a **manual `DLAB`** (Excel days × 23.83 / wage) to hit Excel wage — a workaround, not a change request. |
| **Q7** | Partial-period day factor | Excel: Manuel Apr P1 `(56000/30)×10 = 18,666.67`; Marvelis Jun P1 `(27000/30)×8 = 7,200`; Francis Mar P2 `42000/23.83 = 1,762.48`. Auto `DLAB` uses `payment_day/payment_division` (23.83 / 2). | Which factor does Internos **currently treat as correct** for a mid-period hire/exit: **30-day month**, **23.83**, or calendar days of the quincena? |
| **Q8** | Kenia January net | Earnings, AFP, SFS, ISR, PRE **match**. Excel net is **500.00 higher** (= her two PRE instalments). | Not a module issue: Excel `net_paid` omitted PRE. Listed so it is not investigated as TSS/ISR. |
| **Q9** | ISR base (`COTDGII`) vs TSS (`COTSS`) vs INFOTEP (`COTINF`) | Excel puts extras (`INC`) **in ISR and not in TSS**. Odoo matches that observation: `INC` is in `GROSS` and, given the tax, in ISR; not in `COTSS`. Commissions in Odoo shrink ISR (more TSS → smaller `COTDGII`); bonus is in ISR, not TSS. Kenia June `BVAC` is in Excel TSS, not in Odoo `COTSS`. | Please fill a **per-code matrix** (yes/no): `APAGAR`, `INC`, `COM`, `BONOS`, `BVAC` × `COTSS` / `COTDGII` / `COTINF`. Is the TSS≠ISR split **intended**? How should `INC` be classified? |
| **Q10** | How Internos annualizes ISR (month × 12 vs YTD, P1+P2, one-off bonus) | Excel each month: base × 12 → DGII scale → /12. On a flat month this tracks Odoo (control: Alicia/Mercedes, no commissions, ISR to 0.01). On a **one-off bonus** Excel treats 160,000 as if it repeats all year; Mercedes April ISR still **matched** Odoo (−0.01) — either the module also projects month×12, or it coincided. YTD ISR Excel 173,721 vs Odoo 172,986 (Δ −735) is almost all the extra TSS (Q2), except **Q4**. | Describe the algorithm: (1) what enters `COTDGII` in a quincena; (2) how P2 sees P1 (`previous_payslip`, Q5); (3) annual projection — rest of year / ÷12 / YTD from January; (4) one-off `BONOS` — 12× that month or smoothed; (5) mid-month termination is the Q4 case. |

---

## 3. Year-to-date (company, employees only)

| Concept | Excel | Odoo | Δ |
|---|---:|---:|---:|
| Wage (`APAGAR`) | 1,432,129.15 | 1,432,116.02 | −13.13 |
| Otros (`INC`) | 430,251.78 | 430,251.78 | 0.00 |
| Commissions (`COM`) | 144,959.30 | 144,959.30 | 0.00 |
| Bonus (`BONOS`) | 213,500.00 | 213,500.00 | 0.00 |
| Vacation bonus (`BVAC`) | 3,499.79 | 3,499.79 | 0.00 |
| **Gross** | **2,224,340.03** | **2,224,326.89** | **−13.14** |
| AFP (`SVDSE`) | 41,202.54 | 45,262.06 | **+4,059.52** |
| SFS (`SFSE`) | 43,643.12 | 47,943.10 | **+4,299.98** |
| ISR | 173,721.11 | 172,986.46 | **−734.65** |
| PRE | 112,750.00 | 112,750.00 | 0.00 |
| ARS Humano (`SEC`) | 7,501.92 | 7,501.92 | 0.00 |
| **Net** | **1,846,021.33** | **1,836,815.89** | **−9,205.44** |

Gross −13.14 is only Manuel April (−7.84) and Marvelis June (−5.29) from `DLAB` amount rounded to 2 decimals (Q6/Q7). Accrual codes otherwise match Excel to the cent.

### YTD by employee

| Employee | Gross Excel / Odoo | AFP Δ | SFS Δ | ISR Δ | Net Δ | Likely drivers |
|---|---:|---:|---:|---:|---:|---|
| Alicia Paulino | 297,600.00 / 297,600.00 | +160.72 | +170.24 | −49.72 | −281.24 | Q2: Apr commissions 5,600 in `COTSS` |
| Gabriela Reyes (Jan–Feb) | 69,205.00 / 69,205.00 | +264.18 | +279.83 | −69.82 | −474.19 | Q2: commissions 1,330 + 7,875 |
| Francis Bido (Jan–Mar) | 125,014.27 / 125,014.26 | 0.00 | 0.00 | **+1,074.94** | **−1,074.94** | Q4: March exit ISR |
| Mercedes Romero | 800,000.00 / 800,000.00 | 0.00 | 0.00 | −0.08 | **−799.92** | Q3: Apr `INFE` on bonus 160,000 (`INC` not in TSS — Q1) |
| Kenia Pacheco | 573,794.09 / 573,794.09 | **+3,251.56** | **+3,444.17** | −1,582.90 | **−5,880.29** | Q2 commissions all year; Q3 `INFE` on Apr/Jul bonus; Q8 Jan PRE in Excel net |
| Manuel Martinez (Apr–Aug) | 279,626.67 / 279,618.83 | +256.93 | +272.14 | −107.07 | −429.85 | Q2: Aug commissions 8,960; Q6 Apr wage −7.84 |
| Marvelis Disla (Jun–Aug) | 79,100.00 / 79,094.71 | +126.13 | +133.60 | 0.00 | −265.01 | Q2: Aug commissions 4,400; Q6 Jun wage −5.29 |

---

## 4. Recurring patterns (read this before the months)

1. **Control employees** (Alicia Paulino most months, Mercedes except April, Manuel full months without commission): AFP/SFS/ISR match Excel to 0.01. Module and Excel agree when the month is **wage + `INC` only** (and `INC` is outside both TSS bases).
2. **Commission months** always raise Odoo AFP/SFS by 2.87%/3.04% of `COM` and usually **lower** ISR slightly (higher TSS shrinks ISR base).
3. **Bonus months** add Odoo `INFE` ≈ 0.5% × `BONOS` with **no** extra AFP/SFS (bonus not in `COTSS`).
4. Excel keeps **all TSS/ISR in P2**; Odoo **splits** them (`distributed`). Tables are **monthly sums**, not quincena-by-quincena.

---

## 5. January 2026

Pay Runs 25–26. Employees: Alicia Paulino, Gabriela Reyes, Francis Bido, Mercedes Romero, Kenia Pacheco.

| Concept | Excel | Odoo | Δ |
|---|---:|---:|---:|
| Wage | 187,000.00 | 187,000.00 | 0.00 |
| Otros | 51,500.00 | 51,500.00 | 0.00 |
| Commissions | 1,330.00 | 1,330.00 | 0.00 |
| **Gross** | **239,830.00** | **239,830.00** | **0.00** |
| AFP | 5,366.90 | 5,405.07 | +38.17 |
| SFS | 5,684.80 | 5,725.23 | +40.43 |
| ISR | 10,532.83 | 10,532.79 | −0.04 |
| PRE | 15,500.00 | 15,500.00 | 0.00 |
| ARS | 719.95 | 719.95 | 0.00 |
| **Net** | **202,525.52** | **201,946.96** | **−578.56** |

| Employee | Gross E / O | AFP E / O | SFS E / O | ISR E / O | PRE | Net E / O | Δ net | Note |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| Alicia Paulino | 36,500.00 / 36,500.00 | 574.00 / 574.00 | 608.00 / 608.00 | 94.95 / 94.94 | 0.00 | 35,223.05 / 35,223.06 | +0.01 | control |
| Gabriela Reyes | 31,330.00 / 31,330.00 | 861.00 / 899.17 | 912.00 / 952.43 | 0.00 / 0.00 | 0.00 | 29,557.00 / 29,478.40 | −78.60 | Q2: COM 1,330 × 2.87%/3.04% |
| Francis Bido | 42,000.00 / 42,000.00 | 1,205.40 / 1,205.40 | 1,276.80 / 1,276.80 | 724.92 / 724.91 | 2,000.00 | 36,792.88 / 36,792.89 | +0.01 | control |
| Mercedes Romero | 80,000.00 / 80,000.00 | 1,578.50 / 1,578.50 | 1,672.00 / 1,672.00 | 7,770.31 / 7,770.30 | 13,000.00 | 55,259.24 / 55,259.25 | +0.01 | `INC` 25,000 not in TSS either side |
| Kenia Pacheco | 50,000.00 / 50,000.00 | 1,148.00 / 1,148.00 | 1,216.00 / 1,216.00 | 1,942.65 / 1,942.64 | 500.00 | 45,693.35 / 45,193.36 | −499.99 | **Q8** Excel net omitted PRE 500 |

`38.17 + 40.43 + 499.99 = 578.59` ≈ company net Δ (Q2 + Q8).

---

## 6. February 2026

Pay Runs 27–28. Same five employees.

| Concept | Excel | Odoo | Δ |
|---|---:|---:|---:|
| Wage | 187,000.00 | 187,000.00 | 0.00 |
| Otros | 63,500.00 | 63,500.00 | 0.00 |
| Commissions | 17,990.00 | 17,990.00 | 0.00 |
| **Gross** | **268,490.00** | **268,490.00** | **0.00** |
| AFP | 5,366.90 | 5,883.21 | +516.31 |
| SFS | 5,684.80 | 6,231.70 | +546.90 |
| ISR | 14,348.78 | 14,159.36 | −189.42 |
| PRE | 17,250.00 | 17,250.00 | 0.00 |
| ARS | 719.95 | 719.95 | 0.00 |
| **Net** | **225,119.57** | **224,245.78** | **−873.79** |

| Employee | Gross E / O | Commissions | AFP Δ | SFS Δ | ISR Δ | Net E / O | Δ net | Note |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| Alicia Paulino | 36,500.00 / 36,500.00 | 0.00 | 0.00 | 0.00 | −0.01 | 35,223.05 / 35,223.06 | +0.01 | control |
| Gabriela Reyes | 37,875.00 / 37,875.00 | 7,875.00 | +226.01 | +239.40 | −69.82 | 35,889.45 / 35,493.86 | −395.59 | Q2; last month (exit after P2) |
| Francis Bido | 54,000.00 / 54,000.00 | 0.00 | 0.00 | 0.00 | −0.01 | 46,992.88 / 46,992.89 | +0.01 | `INC` 12,000 not in TSS |
| Mercedes Romero | 80,000.00 / 80,000.00 | 0.00 | 0.00 | 0.00 | −0.01 | 55,259.24 / 55,259.25 | +0.01 | control |
| Kenia Pacheco | 60,115.00 / 60,115.00 | 10,115.00 | +290.30 | +307.50 | −119.57 | 51,754.95 / 51,276.72 | −478.23 | Q2 |

Check: `7,875 × 0.0287 = 226.01`, `10,115 × 0.0287 = 290.30` — exact Q2.

---

## 7. March 2026

Pay Runs 29–30. Gabriela gone. Francis exit **16.03.2026** (P2 wage 1,762.48 + `INC` 251.78).

| Concept | Excel | Odoo | Δ |
|---|---:|---:|---:|
| Wage | 137,762.48 | 137,762.48 | 0.00 |
| Otros | 57,751.78 | 57,751.78 | 0.00 |
| Commissions | 6,720.00 | 6,720.00 | 0.00 |
| **Gross** | **202,234.27** | **202,234.26** | **−0.01** |
| AFP | 3,953.78 | 4,146.64 | +192.86 |
| SFS | 4,187.98 | 4,392.27 | +204.29 |
| ISR | 10,932.31 | 11,927.81 | **+995.50** |
| PRE | 15,000.00 | 15,000.00 | 0.00 |
| ARS | 719.95 | 719.95 | 0.00 |
| **Net** | **167,440.24** | **166,047.59** | **−1,392.65** |

| Employee | Gross E / O | Commissions | AFP Δ | SFS Δ | ISR Δ | Net E / O | Δ net | Note |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| Alicia Paulino | 36,500.00 / 36,500.00 | 0.00 | 0.00 | 0.00 | −0.01 | 35,223.05 / 35,223.06 | +0.01 | control |
| Francis Bido | 29,014.27 / 29,014.26 | 0.00 | 0.00 | 0.00 | **+1,074.96** | 25,669.00 / 24,594.04 | **−1,074.96** | **Q4** last day; TSS matches; ISR does not |
| Mercedes Romero | 80,000.00 / 80,000.00 | 0.00 | 0.00 | 0.00 | −0.01 | 55,259.24 / 55,259.25 | +0.01 | control |
| Kenia Pacheco | 56,720.00 / 56,720.00 | 6,720.00 | +192.86 | +204.29 | −79.44 | 51,288.95 / 50,971.24 | −317.71 | Q2: `6,720 × 0.0287 = 192.86` |

Please inspect payslip **139** (Francis P2): inputs `REAL` 1,762.48, `DLAB` 1.00, `INC` 251.78, `PRE` 1,000. Auto-`DLAB` without the manual override was 0.7447 days → `APAGAR` 1,312.52 (Q6).

---

## 8. April 2026

Pay Runs 31–32. Manuel hire **06.04.2026** (Excel P1 wage 18,666.67). Bonus: Mercedes 160,000 + Kenia 16,000.

| Concept | Excel | Odoo | Δ |
|---|---:|---:|---:|
| Wage | 161,666.67 | 161,658.83 | **−7.84** |
| Otros | 51,500.00 | 51,500.00 | 0.00 |
| Commissions | 28,350.00 | 28,350.00 | 0.00 |
| Bonus | 176,000.00 | 176,000.00 | 0.00 |
| **Gross** | **417,516.67** | **417,508.83** | **−7.84** |
| AFP | 4,639.83 | 5,453.26 | +813.43 |
| SFS | 4,914.67 | 5,776.27 | +861.60 |
| ISR | 60,268.25 | 59,881.32 | −386.93 |
| PRE | 13,000.00 | 13,000.00 | 0.00 |
| ARS | 719.95 | 719.95 | 0.00 |
| **Net** | **333,973.97** | **331,798.04** | **−2,175.93** |

| Employee | Gross E / O | Extra earnings | AFP Δ | SFS Δ | ISR Δ | Net E / O | Δ net | Note |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| Alicia Paulino | 42,100.00 / 42,100.00 | COM 5,600 | +160.72 | +170.24 | −49.65 | 39,983.05 / 39,701.74 | −281.31 | Q2 |
| Manuel Martinez | 46,666.67 / 46,658.83 | hire 06.04 | −0.22 | −0.24 | −1.12 | 42,525.12 / 42,518.86 | −6.26 | **Q6/Q7** `DLAB` 7.94 vs 7.9433 |
| Mercedes Romero | 240,000.00 / 240,000.00 | BONOS 160,000 | 0.00 | 0.00 | −0.01 | 175,259.24 / 174,459.25 | **−799.99** | **Q3** `INFE` ≈ 800; bonus **not** in TSS (SFS cap not hit on `COTSS`) |
| Kenia Pacheco | 88,750.00 / 88,750.00 | COM 22,750 + BONOS 16,000 | +652.93 | +691.60 | −336.15 | 76,206.56 / 75,118.19 | −1,088.37 | Q2 + Q3 `INFE` ≈ 80 |

Kenia net Δ check: `652.93 + 691.60 + 80 − 336.15 = 1,088.38`.

---

## 9. May 2026

Pay Runs 33–34. Mercedes ARS Humano changes **719.95 → 1,155.53** (both sides).

| Concept | Excel | Odoo | Δ |
|---|---:|---:|---:|
| Wage | 171,000.00 | 171,000.00 | 0.00 |
| Otros | 51,500.00 | 51,500.00 | 0.00 |
| Commissions | 4,200.00 | 4,200.00 | 0.00 |
| **Gross** | **226,700.00** | **226,700.00** | **0.00** |
| AFP | 4,907.70 | 5,028.24 | +120.54 |
| SFS | 5,198.40 | 5,326.08 | +127.68 |
| ISR | 13,171.84 | 13,134.57 | −37.27 |
| PRE | 13,000.00 | 13,000.00 | 0.00 |
| ARS | 1,155.53 | 1,155.53 | 0.00 |
| **Net** | **189,266.53** | **189,055.58** | **−210.95** |

| Employee | Gross E / O | Commissions | AFP Δ | SFS Δ | ISR Δ | Net E / O | Δ net | Note |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| Alicia Paulino | 36,500.00 / 36,500.00 | 0.00 | 0.00 | 0.00 | −0.01 | 35,223.05 / 35,223.06 | +0.01 | control |
| Manuel Martinez | 56,000.00 / 56,000.00 | 0.00 | 0.00 | 0.00 | −0.01 | 49,956.47 / 49,956.48 | +0.01 | control |
| Mercedes Romero | 80,000.00 / 80,000.00 | 0.00 | 0.00 | 0.00 | −0.01 | 54,823.66 / 54,823.67 | +0.01 | control |
| Kenia Pacheco | 54,200.00 / 54,200.00 | 4,200.00 | +120.54 | +127.68 | −37.24 | 49,263.35 / 49,052.37 | −210.98 | Q2: `4,200 × 0.0287 = 120.54` |

---

## 10. June 2026

Pay Runs 35–36. Marvelis hire **09.06.2026** (Excel P1 wage 7,200). Kenia commissions 57,190 + `BVAC` 3,499.79.

| Concept | Excel | Odoo | Δ |
|---|---:|---:|---:|
| Wage | 191,700.00 | 191,694.71 | **−5.29** |
| Otros | 51,500.00 | 51,500.00 | 0.00 |
| Commissions | 57,190.00 | 57,190.00 | 0.00 |
| BVAC | 3,499.79 | 3,499.79 | 0.00 |
| **Gross** | **303,889.79** | **303,884.50** | **−5.29** |
| AFP | 5,602.23 | 7,142.99 | **+1,540.76** |
| SFS | 5,934.07 | 7,566.10 | **+1,632.03** |
| ISR | 26,211.87 | 25,418.55 | −793.32 |
| PRE | 13,000.00 | 13,000.00 | 0.00 |
| ARS | 1,155.53 | 1,155.53 | 0.00 |
| **Net** | **251,986.09** | **249,601.34** | **−2,384.75** |

| Employee | Gross E / O | Extra earnings | AFP Δ | SFS Δ | ISR Δ | Net E / O | Δ net | Note |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| Alicia Paulino | 36,500.00 / 36,500.00 | 0.00 | 0.00 | 0.00 | −0.01 | 35,223.05 / 35,223.06 | +0.01 | control |
| Manuel Martinez | 56,000.00 / 56,000.00 | 0.00 | 0.00 | 0.00 | −0.01 | 49,956.47 / 49,956.48 | +0.01 | control |
| Mercedes Romero | 80,000.00 / 80,000.00 | 0.00 | 0.00 | 0.00 | −0.01 | 54,823.66 / 54,823.67 | +0.01 | control |
| Kenia Pacheco | 110,689.79 / 110,689.79 | COM 57,190 + BVAC 3,499.79 | **+1,540.91** | **+1,632.19** | −793.29 | 92,506.28 / 90,126.47 | **−2,379.81** | Q1/Q2: Excel TSS on wage+BVAC; Odoo TSS on wage+COM |
| Marvelis Disla | 20,700.00 / 20,694.71 | hire 09.06 | −0.15 | −0.16 | 0.00 | 19,476.63 / 19,471.66 | −4.97 | **Q6/Q7** `DLAB` 6.35 vs 6.3547 |

Kenia TSS bases this month:

- Excel: `(40,000 + 3,499.79) × 2.87%` AFP
- Odoo: `(40,000 + 57,190) × 2.87%` AFP  
- Δ AFP `1,540.91 = 57,190 × 0.0287 − 3,499.79 × 0.0287`

So `BVAC` is in Excel TSS and **not** in Odoo `COTSS`; commissions the opposite. This is the cleanest month to discuss Q1.

Payslip **162** (Marvelis P1): without manual `DLAB`, auto proration was 5.5603 days → `APAGAR` 6,299.96 vs Excel 7,200.

---

## 11. July 2026

Pay Runs 37–38. Kenia bonus 37,500 + commissions 10,220.

| Concept | Excel | Odoo | Δ |
|---|---:|---:|---:|
| Wage | 198,000.00 | 198,000.00 | 0.00 |
| Otros | 51,500.00 | 51,500.00 | 0.00 |
| Commissions | 10,220.00 | 10,220.00 | 0.00 |
| Bonus | 37,500.00 | 37,500.00 | 0.00 |
| **Gross** | **297,220.00** | **297,220.00** | **0.00** |
| AFP | 5,682.60 | 5,975.92 | +293.32 |
| SFS | 6,019.20 | 6,329.89 | +310.69 |
| ISR | 23,021.13 | 22,870.09 | −151.04 |
| PRE | 13,000.00 | 13,000.00 | 0.00 |
| ARS | 1,155.53 | 1,155.53 | 0.00 |
| **Net** | **248,341.54** | **247,701.09** | **−640.45** |

| Employee | Gross E / O | Extra earnings | AFP Δ | SFS Δ | ISR Δ | Net E / O | Δ net | Note |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| Alicia Paulino | 36,500.00 / 36,500.00 | 0.00 | 0.00 | 0.00 | −0.01 | 35,223.05 / 35,223.06 | +0.01 | control |
| Manuel Martinez | 56,000.00 / 56,000.00 | 0.00 | 0.00 | 0.00 | −0.01 | 49,956.47 / 49,956.48 | +0.01 | control |
| Mercedes Romero | 80,000.00 / 80,000.00 | 0.00 | 0.00 | 0.00 | −0.01 | 54,823.66 / 54,823.67 | +0.01 | control |
| Kenia Pacheco | 97,720.00 / 97,720.00 | COM 10,220 + BONOS 37,500 | +293.32 | +310.69 | −151.01 | 82,934.06 / 82,293.58 | −640.48 | Q2 + Q3 `INFE` ≈ 187.50 |
| Marvelis Disla | 27,000.00 / 27,000.00 | 0.00 | 0.00 | 0.00 | 0.00 | 25,404.30 / 25,404.30 | 0.00 | control (below ISR threshold) |

Kenia net Δ check: `293.32 + 310.69 + 187.50 − 151.01 = 640.50`.

---

## 12. August 2026

Pay Runs 39–40.

| Concept | Excel | Odoo | Δ |
|---|---:|---:|---:|
| Wage | 198,000.00 | 198,000.00 | 0.00 |
| Otros | 51,500.00 | 51,500.00 | 0.00 |
| Commissions | 18,959.30 | 18,959.30 | 0.00 |
| **Gross** | **268,459.30** | **268,459.30** | **0.00** |
| AFP | 5,682.60 | 6,226.73 | +544.13 |
| SFS | 6,019.20 | 6,595.56 | +576.36 |
| ISR | 15,234.10 | 15,061.97 | −172.13 |
| PRE | 13,000.00 | 13,000.00 | 0.00 |
| ARS | 1,155.53 | 1,155.53 | 0.00 |
| **Net** | **227,367.87** | **226,419.51** | **−948.36** |

| Employee | Gross E / O | Commissions | AFP Δ | SFS Δ | ISR Δ | Net E / O | Δ net | Note |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| Alicia Paulino | 36,500.00 / 36,500.00 | 0.00 | 0.00 | 0.00 | −0.01 | 35,223.05 / 35,223.06 | +0.01 | control |
| Manuel Martinez | 64,960.00 / 64,960.00 | 8,960.00 | +257.15 | +272.38 | −105.92 | 57,124.47 / 56,700.85 | −423.62 | Q2: `8,960 × 0.0287 = 257.15` |
| Mercedes Romero | 80,000.00 / 80,000.00 | 0.00 | 0.00 | 0.00 | −0.01 | 54,823.66 / 54,823.67 | +0.01 | control |
| Kenia Pacheco | 55,599.30 / 55,599.30 | 5,599.30 | +160.70 | +170.22 | −66.19 | 50,392.39 / 50,127.67 | −264.72 | Q2 |
| Marvelis Disla | 31,400.00 / 31,400.00 | 4,400.00 | +126.28 | +133.76 | 0.00 | 29,804.30 / 29,544.26 | −260.04 | Q2: `4,400 × 0.0287 = 126.28`; still no ISR |

---

## 13. Payslips to open in UI

| Case | Employee | Month | Slip ids (P1 / P2) | Why |
|---|---|---|---|---|
| Q2 small | Gabriela Reyes | January | 117 / 122 | COM 1,330 in `COTSS`, Excel TSS on 30,000 only |
| Q8 | Kenia Pacheco | January | 116 / 121 | PRE 500 on slip; Excel net 500 too high |
| Q4 + Q6 | Francis Bido | March | 135 / **139** | last-day ISR; `REAL`/`DLAB` |
| Q3 | Mercedes Romero | April | 144 / **148** | `BONOS` 160,000, look at `INFE` |
| Q2 + Q3 | Kenia Pacheco | April | 145 / 149 | COM + BONOS |
| Q6 | Manuel Martinez | April | **143** / 147 | hire 06.04, `APAGAR` vs 18,666.67 |
| Q1 | Kenia Pacheco | June | **161** / 166 | COM vs BVAC in `COTSS` |
| Q6 | Marvelis Disla | June | **162** / 167 | hire 09.06, Excel 7,200 |
| Q9 | Alicia Paulino | January | 114 / 119 | `INC` 16,500 in gross/ISR, not in `COTSS` — two-base control |
| Q9 + Q10 | Mercedes Romero | April | 144 / **148** | `COTDGII` with `BONOS` 160,000; why ISR matched Excel ×12 |

Company id 11 must be in the user’s allowed companies.
