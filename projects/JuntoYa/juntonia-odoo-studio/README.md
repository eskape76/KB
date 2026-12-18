# juntonia-odoo-studio

Dump of Odoo Studio customizations from TEST and a script to refresh it.

Studio on PROD: keep `web_studio` if Enterprise needs it; do not use Studio as day-to-day development. After `git pull` this repo does **not** auto-apply — import or `-i studio_customization` only when you choose.

## Export

Needs XML-RPC access (same as other JuntoYa scripts):

```bash
export ODOO_URL=https://erp.juntoya.com
export ODOO_DB=odoo19db
export ODOO_LOGIN=admin
export ODOO_PASSWORD='…'   # not in git

python3 scripts/export_studio.py --out export
```

Writes JSON under `export/` (views, `x_studio_*` fields, `ir.model.data` of module `studio_customization`). No `ir.config_parameter` values.
