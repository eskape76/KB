# juntonia-odoo-config

Templates and checklists for Juntonia Odoo TEST (`erp.juntoya.com`) and future PROD.

**Do not commit live secrets.** Runtime: `/etc/odoo/odoo.conf`. Inventory of conf keys + where module secrets live (UI/DB): [`odoo.conf.prod`](./odoo.conf.prod). No separate `secrets.env`.

## Related private repos (`eskape76`)

| Repo | Server path |
|------|-------------|
| [juntoya-odoo](https://github.com/eskape76/juntoya-odoo) | `/opt/odoo/custom-addons/juntoya-odoo` |
| [juntonia-odoo-addons](https://github.com/eskape76/juntonia-odoo-addons) | `/opt/odoo/custom-addons/juntonia-odoo-addons` (TEST pulls `main`; develop on Mac) |
| [profalianza-odoo](https://github.com/eskape76/profalianza-odoo) | `/opt/odoo/custom-addons/profalianza` |
| [juntonia-odoo-studio](https://github.com/eskape76/juntonia-odoo-studio) | export only, not on `addons_path` |

`partner_affiliate` is **not** in git: install from OCA `partner-contact` 19.0, pin **19.0.1.0.1**.

## TEST `addons_path` (reference)

```
/usr/lib/python3/dist-packages/odoo/addons
/opt/odoo/custom-addons
/opt/odoo/custom-addons/juntonia-odoo-addons
/opt/odoo/custom-addons/juntoya-odoo
/opt/odoo/custom-addons/profalianza
```

## juntonia-odoo-addons git (TEST)

- Working copy on TEST: `/opt/odoo/custom-addons/juntonia-odoo-addons`
- Remote host alias: `github.com-juntonia-addons` → key `~/.ssh/id_ed25519_github_juntonia_addons`
- Develop on Mac, `git push` to `eskape76/juntonia-odoo-addons`, then `git pull --ff-only` on TEST
- Branches: `main` (TEST), `prod` (PROD pull, owner command only)
- Canon: [`projects/JuntoYa/reglament-razrabotki-odoo-mac.md`](../reglament-razrabotki-odoo-mac.md)

## After git pull on a server

1. Checkout branch `prod` (or a tag) in the matching addons clone.
2. Restart `odoo.service`.
3. Upgrade / install modules (`-u` / `-i`) — files alone do not change the DB.
4. Apply `ir.config_parameter` and `odoo.conf` from the secrets vault, not from this repo.
5. Studio: run export/import from `juntonia-odoo-studio` if needed.

See `SECRETS.md` (names only) and `odoo.conf.example`.
