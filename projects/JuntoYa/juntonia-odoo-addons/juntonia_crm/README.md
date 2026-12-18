# Juntonia CRM

Odoo 19 phase 1 CRM addon for the Juntonia employer sales funnel.

## Install notes

1. Copy or keep this directory in an Odoo addons path, for example `Juntonia/addons`.
2. Restart Odoo and update the apps list.
3. Install with `-i juntonia_crm` or update with `-u juntonia_crm` on the target database.
4. Assign users to `Juntonia CRM User`; assign admins who can close/lost/paid-stub records to `Juntonia CRM Closer`.

The module seeds the Nov-05 pipeline including `Launch`, Juntonia dictionaries, the full municipality appendix from the TZ source, listed parks/resort zones, lost reasons, three quotation products, and a USD pricelist. The license product (`JN-PAY-LIC`, annual named workplace line) is seeded at a list price of US$160/year (owner decision). The data file is `noupdate`, so on an existing database the live product price must be set manually.

## Deployment handoff

Do not deploy from this branch directly to the VM unless explicitly assigned. Next role should sync this addon to the VM custom addons path, add the addons path if needed, restart Odoo, then run module install/update on the dev database.
