# CLAUDE.md — iat-orders (IAT Orders web app)

Single-file web app (`index.html`, GitHub Pages: derghamz88-blip.github.io/iat-orders). Orders from WhatsApp groups, drivers, print, Excel, T.Report. Goes live the moment a PR is merged into `main`.

## What it is / where things live
- Data is NOT in this repo. It lives on OneDrive root and Firebase Live: `incoming_orders.json` (written by the Orders Listener, C:\IAT-Orders-Listener), `incoming_orders_ack.json`, `iat_learn.json`, `iat_learn_drop.json`, `parse_rules.json`, `iat_station.json`, `IAT_archive/`, `IAT_tender_days/`, `IAT_excel_jobs/`, `iat_odoo_orders/`.
- Excel writes go as job files to `IAT_excel_jobs`; `print_orders.py` (OneDrive Desktop, code in iat-laptop/printing) applies them to `production.xlsm` (Loading AI5:AQ).
- Exactly one device is "the runner" (imports WhatsApp orders, auto-prints) via `iat_station.json`; laptop (`?station=1`) wins over phones.
- Daily 10:00 Dubai rollover: archive, Excel copy, next day clean (PR #49).
- Archive mode is read-only and per tab (sessionStorage `iat_archive`); its guard script at the top of `<head>` must stay first.
- Customer/product names come from `names_book.json` / `products_book.json` (shared with the Odoo quotations app in iat-laptop). Order qty is kg + size (g); 1 ctn = 10 pcs.
- Pitfall: never write to LocalStorage inside Live apply without the `applying` guard (12-11 data wipe). Test offline with Playwright (gstatic blocked here).

## Rules (قواعد ثابتة)
- Before any change read `IAT_APPS_MAP.md` (OneDrive `IAT_backup\`) and open the latest real file; never rely on an old chat or memory. After a change, update its change log (سجل التعديلات) and tell Dergham where the new file goes.
- Never move or rename files in the map section 3 "الملفات اللي الشغل معتمد عليها" (production.xlsm, print stickers.xlsx, iat_learn.json, iat_learn_drop.json, names_book.json, products_book.json, signal files, IAT_archive/, IAT_tender_days/, Desktop date/print folders).
- Never commit, print or show `odoo_key.txt` or any key, password, PIN, token, `config.json`, WhatsApp link folder. Settings, state, books and logs stay out of git.
- Odoo: show Dergham any change before doing it. The Odoo MCP connector is read-only.
- Dubai time (UTC+4). Next Day orders/quotations arriving after ~10:00 Dubai belong to the NEXT production day; Tender goes to a later day too. Only Fresh can be same-day.
- Breast stays kg (never turn "kg breast" into trays/Breast 500).
- Cancelling in the quotations app (wa_app) removes it from quotations ONLY, never from IAT Orders. Cancels from WhatsApp X / reply / deleted message still sync.
- WhatsApp message formats (orders, date message, alerts, replies like "S05340 HABIB") must not change: bots and parsers depend on them.
- Driver names have one source: production.xlsm sheet DAta O4:O14.
- Reply to Dergham in Levantine Arabic; code and files in English.

## Workflow
Change = branch + pull request. Dergham approves the merge. Never push to main. PR body starts with the attribution lines required by the project.
