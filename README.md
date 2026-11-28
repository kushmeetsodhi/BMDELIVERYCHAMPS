# BM Delivery Champs

The DA app, served from GitHub Pages so it can use the phone's camera
inside the app (Apps Script blocks that) and install to the home screen.

App link: https://kushmeetsodhi.github.io/BMDELIVERYCHAMPS/

## The one setting

`config.js` holds the Delivery Champs Apps Script web app address. In
Apps Script: Deploy → Manage deployments → copy the Web app URL. It
ends in `/exec`. That deployment must have **Execute as: Me** and
**Who has access: Anyone**.

## What is in here

| File | What it is |
|---|---|
| `index.html` | The app. Built from `da-app.html` - never edit it here. |
| `config.js` | The backend address. |
| `sw.js` | Keeps the app on the phone so it opens instantly and offline. |
| `manifest.webmanifest`, `icon-*.png` | Home-screen install. |
| `.nojekyll` | Stops GitHub reprocessing the files. |

## Releasing a change

Change `da-app.html`, then:

    python3 build_pages.py --exec-url https://script.google.com/macros/s/…/exec --out site

and commit what it writes. The new `sw.js` version is what makes phones
pick the release up on their next open.

The backend (sheets, Control Room, accounts) is untouched by any of
this: it stays in Apps Script.

## BM Ageing (`ageing/`)

Inventory ageing & expiry dashboard: https://kushmeetsodhi.github.io/BMDELIVERYCHAMPS/ageing/

Backend: `inventory-ageing/` in the private `bm-apps-script` repo (bound to the
Inventory_Ageing_Dashboard sheet). No login: anyone with the link can view and upload.

## BM Warehouse (`warehouse/`)

Warehouse beta: rack locations, QR labels on A4 sticker sheets, scan-to-lookup.
https://kushmeetsodhi.github.io/BMDELIVERYCHAMPS/warehouse/

Backend: `warehouse/` in the private `bm-apps-script` repo. Its web app link goes in
`warehouse/config.js` (printed by the "Create Warehouse project" action there).
No login or PIN. The backend makes its database Sheet and loads the slotting
plan by itself on first use.

## BM Picking demo (`picking/`)

Demo of the picking staff app: https://kushmeetsodhi.github.io/BMDELIVERYCHAMPS/picking/

Runs on its own with 12 mock orders (`picking/demo-data.js`, made from the slotting
plan and Sep–Oct sales); nothing is sent anywhere. Flow: log in → order alert →
pick list in walking order → scan each spot's QR → picked / short → bag count →
scan a staging line. Beverages are flagged to go straight to staging.
Maps (`picking/map.js`, drawn to scale from the rack layout): the whole route when an
order starts, the path to each next spot, and a close-up of the bay and the mixed-pallet
section. Each can be switched off under ⚙ on the phone.
Chocolates are in the cold room (bottom right): 8 shelving units × 5 shelves × A/B halves,
codes like CR-03-2-A (demo layout, fastest chocolates on waist-height shelves near the
door). Chocolate lines are picked last, just before packing.
⚙ → Demo: Switch picker / Reset everything (back to the picker list).
QR labels to scan: https://kushmeetsodhi.github.io/BMDELIVERYCHAMPS/picking/#qr

## BM Action Tracker (`actions/`)

Team action list with day-wise updates: https://kushmeetsodhi.github.io/BMDELIVERYCHAMPS/actions/

`actions/index.html` is a copy of `action-tracker/Index.html` in the private
`bm-apps-script` repository (the backend). Change it there, then copy it here.
It talks to the BM Action Tracker Apps Script web app (address at the top of
its script). Admin PIN (actions and Settings) and each member's personal update PIN are set on its Settings page.
