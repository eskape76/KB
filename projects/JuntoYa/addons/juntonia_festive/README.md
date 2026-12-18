# Juntonia Festive Decorations

Date-driven festive decorations for the login form and apps home-menu search.

See [docs/adr-juntonia-festive-decorations.md](../../docs/adr-juntonia-festive-decorations.md).

## Settings

**Settings → Festive Decorations**

- **Decorations** — target + method (`show_png`) + PNG
- **Festivals** — date range + linked decorations

PNG files are stored in the Odoo filestore (`fields.Image` → `ir.attachment`) and served publicly at `/juntonia_festive/decoration/<id>.png`.
