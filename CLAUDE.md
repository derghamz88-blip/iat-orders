# CLAUDE.md — iat-orders (IAT Orders web app)

> **Read first:** the private repo `derghamz88-blip/iat-hub` (CLAUDE.md there) is the entry point and full map of all IAT apps; then come back here.

Single file `index.html` (no build), GitHub Pages: derghamz88-blip.github.io/iat-orders. Goes live the moment a PR is merged into `main`. Rollback = GitHub Revert (git tags cannot be pushed from cloud sessions; note the main SHA before a PR).

## What it does
Daily production orders for the chicken plant: reads WhatsApp order messages, lets staff assign drivers, prints order sheets and stickers, writes the Loading sheet in Excel, and keeps the T.Report (tender report: balances, returns, loss). Families: Fresh, Next Day, Tender, Frozen, Home delivery. Order qty is always kg + size (g); pieces = kg*1000/size; 1 ctn = 10 pcs.

## Where data lives
Not in this repo: the data sits on OneDrive and in Firebase. File and folder list: private repo iat-hub, `docs/FILES.md` and `docs/apps/iat-orders.md`. Names and drivers have one shared source each (see the same pages).

## Key behaviours (do not break)
- Runner (owner 12-25): ONLY the main device picked in Settings → Cloud (the laptop, `?station=1`; its id = `main` in `iat_station.json`, eTag compare-and-swap, renewed every 20 s) imports WhatsApp orders, writes the feed and auto-prints (15 min after first new order). Phones and other pages never take over by themselves; their edits (orders, Loaded, Truck Sales) reach it through Live. Exception: the standby laptop (a computer opened with `?station=1`) after 10 min without the main one, which takes the job back when it returns. Needs Live connected.
- Live order lists (`iat_orders`, `iat_to`) are merged per WhatsApp message in a Firestore transaction (`mergeOrders`, last shared copy in `iat_live_base`), never replaced: an order added on one device is not lost when another writes. Two new orders with one number: the shared one keeps it, the other takes the next free number.
- Quotations feed (`iat_odoo_orders/<date>.json`): written right after an import, only after asking `iat_station.json` that this device still runs the orders; every call has a 20 s limit and a toast appears when it keeps failing.
- Daily 10:00 Dubai rollover: archive, Excel copy, next day clean (PR #49). Orders for a later delivery date wait until the header date matches; moving the header later asks "start clean?" (PR #45/#48: rows keep `day`; Clear/Reset keep WA rows of the header date).
- Archive mode is read-only per tab (sessionStorage `iat_archive`); its guard script must stay first in `<head>`.
- Live pitfall (12-11 wipe): never write local data inside Live apply without the `applying` guard; ignore fromCache snapshots.
- Order numbers never change; a cancelled order stays in the list struck through with Restore (Fresh and T.Orders). Cancel in the quotations app must NOT remove it here.
- Customer line: brackets kept (branch); "Order 2" lines skipped; "🆕 Name" = brand new customer, name as written, never guessed; "Add" message goes to sender's last fresh order. Chicken packing in the line's ( ) note.
- Late orders (PR #56): a WhatsApp order that comes after its day's drivers plan (time from OneDrive `iat_drivers_plan.json`, written by the quotations app) stays on the same day, gets ⏰ LATE (row `late`, `lateDrv`, `lateWhy`) and goes to his other order's driver today, else his usual driver; drivers already put never move. Switch `late_driver` in the laptop `wa_settings.json`: dry (default, 💡 only) / on / off. A WhatsApp reply comes back as fix kind `driver`. Check alerts (#K) come from the laptop app.
- Tender reading (WhatsApp import): a ( ) note without numbers is packing, not the product ("5 kg tender breast ( in trays)" = KG, note "in trays"; KG = Odoo TENDER CHICKEN BREAST). A KG line packed in trays ("( in trays)" / "in tray") stays KG with note `IN TRAYS` (orange 🟧 IN TRAYS tag in T.Orders, AQ in the Excel); T.Orders shows the unit "kg" for KG rows. A tender order is never dropped when no line reads: it comes in with "? check" rows (note ⚠ not read) to fix by hand. A message with no customer line (e.g. Khalid's "125 trays tender breast 400") comes in as "<sender's first name> extra" (never fuzzy-matched to his main load) with note ⚠ no customer name; only a message with no qty line, or no customer and no readable sender name, still fails.
- Order fixes from WhatsApp replies (`iat_order_fixes.json`, runner only): kind `add` = an order this app refused, corrected by a reply in the alerts group: it comes in once under its own `waId` with the right lines (note "✏ corrected on WhatsApp"), waits for its delivery date like every order, never when it is here, was here, was cancelled or was added by hand. The feed says `sync:3` so the quotations app knows this page takes it.
- Fresh same day (tab 🥬 Fresh): orders of group "I A T Fresh Orders" (category FRESHDAY) are imported at once by the runner (not held by the header date or the busy/typing wait), kept in `freshDay` (`iat_fd`, synced by Live to all devices), never in `orders`, Excel, Next Day totals or the 10:00 rollover (rows older than 3 days are dropped). Printed immediately as an HTML A4 sheet (one page, type shrinks only for long orders); waits max 60 s for the quotations app's F number, then prints without it. An edit on WhatsApp reprints; ❌ / deleted message on WhatsApp (seen by the quotations app, passed in `iat_fresh_tokens.json` `cancelled`) or ✕ in the tab cancels it; if it was printed a CANCELLED sheet with the same F number prints.
- Truck Sales (tab 🚚 Truck Sales, owner 12-23): a driver (picked at the top, default Khalid) and a day (delivery date, default the header date). Orders listed by the quotations app in OneDrive `iat_truck_orders.json` (Khalid's own orders for customers without own price list: no quotation) show one by one with Ordered / Loaded (old number struck through), ✕ line or whole order not loaded, ＋ product; then Extra typed here (the driver's usual products are listed ready with empty quantities: learned from his Extras on the page, first list from his truck-loads messages; empty = not sent, ✕ takes one off the list); then the total table (customers across, products down, Extra, TOTAL). Page edits change the load only, never the orders, printing or Excel. "Send to truck" writes `iat_truck_loads/<date>_<DRIVER>.json` from any device; the laptop app makes/rewrites the Draft Truck Sale and posts a summary in the truck-loads group. Locked once the Truck Sale left Draft. State `iat_ts` (Live, merged per day/driver, in backups and the rollover archive, kept 14 days).
- Loaded (tab 📦 Loaded, owner 12-24): Next Day + Tender orders of a day, one card per customer: Ordered left (large), Changes right (quiet until tapped; kg, or for chicken lines cartons = piece size g x pieces per carton (default 10) x cartons, or pieces x size g; kg is worked out; ✕ line, ✕ whole order). Fresh not included. Edits change nothing in orders/print/Excel. A send with no changes is allowed when an earlier send exists (writes `orders:[]` = undo: the laptop returns the quotations to the ordered quantities). "Review & send" shows the exact changes and writes only the changed orders to OneDrive `iat_loaded/<date>.json` (body: orders[{msg,customer,num,family,off,lines[{product,size,ordered,loaded,unit,x,note}]}]). Odoo gets kg only. Page state `iat_ld` syncs through Live (`ldInLive`: merged per line / order, newer edit wins; supervisor and reviewer on different devices). The laptop side that applies it to DRAFT quotations is a separate PR (iat-laptop); confirmed quotations must never be changed by it.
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

A GitHub check (`CLAUDE.md check`, `.github/workflows/docs-check.yml`) fails a PR that changes code without also changing this file; docs-only PRs pass, and the label `no-docs-needed` skips it for a tiny fix.

After a merge, a GitHub Action (`.github/workflows/log-merged-pr.yml`) adds one `(auto-logged)` line (date, PR number, title) to "Recent changes" by itself when the PR did not touch this file; label `no-auto-log` skips it. It never replaces updating this file by hand when behaviour, a rule or a file location changes. Keep the list at most 25 lines (the Action trims older ones).

## Recent changes
- 2026-12-25: Only the picked main device runs the orders; a phone or another open page never takes over by itself (before, any open page took over after 75 s of silence).
- 2026-12-25: Two devices running in turns no longer lose an order or reuse its number (MLS Silicon / Kanz 23): Live merges the order lists; the feed for the quotations app is written only by the real runner, at once, and never blocked by a call that hangs; a silent runner counts as off after 150 s (was 75). All open pages must be reloaded once.
- 2026-12-24: Runner restart safety: fix kind `renumber` only acts while the order still shares a number with another order of his (it moved Askim T8 to T19 on a restart); auto-print shares its printed ids (`ack.pr`) after each print and the runner keeps the ids stored in `iat_station.json` (T17 was missing from the list after a restart).
- 2026-12-24: Tender: T.Orders cards, the tender list, the Excel tender sheet (AK) and "merge tender into Next Day" now group by customer + number, so a second order of a customer (own number from PR 74, note `order N`) is its own card and own sheet, not part of his first one (Khalid's 125 trays joined his old order).
- 2026-12-24: 📦 Loaded: a send with no changes is allowed after an earlier send (writes an empty file = undo, quotations go back to the ordered quantities).
- 2026-12-24: Fix kind `renumber` (tender, runner only): the rows of that WhatsApp message get their own new number at the end (note `order 2`); used once for Askim 10 kg that was merged into his earlier #3.
- 2026-12-24: `fxRenumber` also uses the place in the list (not only arrival time) to find the orders that came after a cancelled one with the same number (Habib 450 stayed T4 after the 300 was cancelled).
- 2026-12-24: Tender: a later order of the same customer gets its own new number at the end (note `order N`), not the number of his earlier sheet (it was merged into it and the auto-print range re-printed the sheets in between). Same for fix kind `add`.
- 2026-12-24: Tender: a cancelled order keeps its number; a LATER order of the same customer that shares that number (it came in before the cancel arrived: Habib 300 then 450) gets a new number (`fxRenumber`, runs with the WhatsApp fixes on the runner device).
- 2026-12-24: 📦 Loaded redesign: column 1 = ordered kg (large) + product; column 2 = changes only (quiet "change" box; tap opens kg / ctn / pcs / not loaded; after a change shows only the new quantity, highlighted); unchanged = loaded as ordered.
- 2026-12-24: 📦 Loaded: bottom bar sums cartons / pieces loaded per piece size (lines typed as cartons or pieces) for production.
- 2026-12-24: 📦 Loaded: the Loaded column starts with the ordered kg already in it (editable), with Ordered / Loaded headings; nothing is sent for lines left as they are.
- 2026-12-24: New tab 📦 Loaded: supervisor types what was really loaded (kg / cartons / pieces) per customer, shows the changes, writes `iat_loaded/<date>.json` (nothing in Odoo yet); entries sync through Live between devices.
- 2026-12-24: T.Report: "📥 Get from the count" fills Balance at end from the inventory app count of the same date (product CHICKEN BREAST TENDERIZED BAL., kg; second Firebase app on iat-inventory-cbbd5, asks the inventory login once); typing by hand still works. Rule: start = end balance of the day before + returns + Samara used; end = count of that date.
- 2026-12-24: Fresh tab now syncs through Live (`iat_fd` was missing from the Live key list): phones show the Fresh orders and print state of the main device; merged by message id (`fdIn`).
- 2026-12-24: Tender import: a message with no customer line comes in as "<sender> extra" (Khalid's extra 125 trays was refused); KG "in trays" lines get note IN TRAYS + orange tag, T.Orders unit shows kg for KG.
- 2026-12-23: New tab 🚚 Truck Sales: a driver's orders without price list (from the quotations app) + Extra -> total load -> Send to truck (Draft Truck Sale in Odoo via the laptop app).
- 2026-12-23: New tab 🥬 Fresh = same-day Fresh orders (category FRESHDAY, store `iat_fd`, own F numbers from OneDrive `iat_fresh_tokens.json`), printed by itself as one big-type A4 page from the runner device (needs Chrome `--kiosk-printing`), separate from Next Day/Excel/rollover.
- 2026-12-22: Fix kind `add`: an order refused by the import comes in from a corrected WhatsApp reply (feed `sync:3`).
- 2026-12-22: Tender import: ( ) packing note no longer blocks the KG rule; an unreadable tender order comes in as "? check" rows instead of being refused (Rubue Halab 21-12 missed).
- 2026-12-20: Added the auto-log Action (`log-merged-pr.yml`): after each merged PR it adds a line to this list.
- 2026-12-20: PR #56 late orders after the drivers plan: ⏰ LATE mark, usual driver, WhatsApp reply sets driver (fix kind driver).
- 2026-12-20: Added the CLAUDE.md check (GitHub Action) that fails PRs changing code without CLAUDE.md.
- 2026-12-20: Cleaned the text (stray escape marks, spacing); added "Keep this file current" and this log.
- 2026-12-20: Added the "Read first" pointer to the private iat-hub repo (map of all apps).
