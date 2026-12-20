# CLAUDE.md — iat-orders (IAT Orders web app)

> **Read first:** the private repo `derghamz88-blip/iat-hub` (CLAUDE.md there) is the entry point and full map of all IAT apps; then come back here.

Single file `index.html` (no build), GitHub Pages: derghamz88-blip.github.io/iat-orders. Goes live the moment a PR is merged into `main`. Rollback = GitHub Revert (git tags cannot be pushed from cloud sessions; note the main SHA before a PR).

## What it does
Daily production orders for the chicken plant: reads WhatsApp order messages, lets staff assign drivers, prints order sheets and stickers, writes the Loading sheet in Excel, and keeps the T.Report (tender report: balances, returns, loss). Families: Fresh, Next Day, Tender, Frozen, Home delivery. Order qty is always kg + size (g); pieces = kg*1000/size; 1 ctn = 10 pcs.

## Where data lives (NOT in this repo)
OneDrive root unless noted: `incoming_orders.json` (written by the Orders Listener from C:\IAT-Orders-Listener), `incoming_orders_ack.json` (app replies, `pr` = already printed), `iat_learn.json` / `iat_learn_drop.json` (hand name fixes, synced across devices), `parse_rules.json` (customerAliases, first match wins, reloaded every 5 min), `iat_station.json` (who is the runner), `IAT_archive/` (snapshot per Save), `IAT_tender_days/` (per production date: `YYYY-MM-DD.json` + `_report.json`), `IAT_excel_jobs/` (Excel jobs applied by print_orders.py to `production.xlsm`, Loading AI5:AQ), `iat_odoo_orders/` (compare files with Odoo), `iat_order_fixes.json`. Firebase "Live" (account orders@iat.com) keeps all devices equal.
Names: `odoo_scripts\names_book.json` and `products_book.json` are the single spellings source shared with the Odoo quotations app (wa_app in iat-laptop). Drivers: Excel `DAta!O4:O14`, read every 5 min.

## Key behaviours (do not break)
- Runner: exactly one open device with WA auto ON imports WhatsApp orders and auto-prints (15 min after first new order). Chosen by `iat_station.json` (eTag compare-and-swap, renewed every 20 s, taken over after 75 s). Laptop (`?station=1`, Desktop\IAT-Station-Start.bat) beats phones; needs Live connected.
- Daily 10:00 Dubai rollover: archive, Excel copy, next day clean (PR #49). Orders for a later delivery date wait until the header date matches; moving the header later asks "start clean?" (PR #45/#48: rows keep `day`; Clear/Reset keep WA rows of the header date).
- Archive mode is read-only per tab (sessionStorage `iat_archive`); its guard script must stay first in `<head>`.
- Live pitfall (12-11 wipe): never write local data inside Live apply without the `applying` guard; ignore fromCache snapshots.
- Order numbers never change; a cancelled order stays in the list struck through with Restore (Fresh and T.Orders). Cancel in the quotations app must NOT remove it here.
- Customer line: brackets kept (branch); "Order 2" lines skipped; "🆕 Name" = brand new customer, name as written, never guessed; "Add" message goes to sender's last fresh order. Chicken packing in the line's ( ) note.
- Late orders after the drivers plan get a LATE mark + usual driver (iat-orders #56). Check alerts (#K) come from the laptop app.
- 📤 Report goes to accounting and must stay without loss %.
- Test offline with Playwright (gstatic/Firebase blocked here): fake firebase module, run texts from `incoming_orders.json` through `parseOrdersFromText`.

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

## Keep this file current
Any PR that changes how this app works, a rule, a file location or a definition must update this file in the same PR, and add a one-line dated entry to "Recent changes" below. Keep it short: no keys, passwords, PINs or tokens, and no details that are already clear from the code.

## Recent changes
- 2026-12-20: Cleaned the text (stray escape marks, spacing); added "Keep this file current" and this log.
- 2026-12-20: Added the "Read first" pointer to the private iat-hub repo (map of all apps).
