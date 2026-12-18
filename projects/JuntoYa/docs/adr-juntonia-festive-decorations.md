# ADR: Juntonia Festive Decorations

**Status:** Accepted  
**Date:** 2026-12-16  
**Context:** Protocol «Festive Decorations / Decoraciones festivas» — replace hardcoded Christmas PNGs with a Settings-driven subsystem.

## Decision

1. New module `juntonia_festive` (depends `web`, `juntonia_brand`).
2. Models: `festive.decoration`, `festive.festival`, `festive.festival.decoration`.
3. PNG storage: `fields.Image` → Odoo filestore via `ir.attachment`, `public=True`; URL `/juntonia_festive/decoration/<id>.png`.
4. Server date (`fields.Date.context_today`) drives activation; overlapping festivals union; same target → higher `sequence`, then higher `id`.
5. Injection: QWeb login + `session_info` / OWL home menu; CSS slots `.o_festive_login_top_right`, `.o_festive_apps_search_right`.

## Consequences

- Admins upload décor without deploy; décor vanishes outside festival dates.
- Login works without auth via public controller.
- Hardcoded brand Christmas `<img>` removed after seed migration.
