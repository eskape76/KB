# juntoya-odoo

Private backup of custom Odoo 19 addons from TEST `erp.juntoya.com`  
path: `/opt/odoo/custom-addons/juntoya-odoo`.

Owned by [eskape76/juntoya-odoo](https://github.com/eskape76/juntoya-odoo).  
Not the contractor GitHub (`code-luis/juntoya-odoo`); we do not need write access there.

## Branches

| Branch | Meaning |
|--------|---------|
| `main` | Snapshot / work aligned with TEST |
| `prod` | What is (or will be) deployed to production |

Tag releases: `erp-test-YYYY-MM-DD`, `erp-prod-YYYY-MM-DD`.

## Modules

Payroll DR, DGII/e-CF, portal/API, jornaleros, CRM stage restriction, Softhealer `sh_message` (OPL-1 — keep private).

## Sync from TEST VM

```bash
./sync-from-vm.sh
```

## Deploy after `git pull`

Restart Odoo, then `-u` changed modules against the production database. Pulling files does not upgrade the registry.

## Snapshot canon

This repo is our private backup of Codeando files from TEST, not a development tree.
When Codeando changes TEST, snapshot the live files into this repo. Do not edit the mirror and do not deploy a stale Mac copy back to TEST.
Canon: [`projects/JuntoYa/reglament-razrabotki-odoo-mac.md`](../reglament-razrabotki-odoo-mac.md).
