# M3PM 2026 Conference Directory & Volunteer Operations PWA

Search-first mobile web app (PWA) and Google Sheets backend for the Platinum Jubilee International Conference on Multiphysics, Multifunctional and Multiscale Phenomena in Mechanics (**M3PM 2026**, IIT Kharagpur, 17 to 20 December 2026).

## Architecture Overview

1. **Master Google Sheet (Backend Database):**
   - Stores normalized tabs: `People`, `Schedule`, `Volunteer_Groups`, `Venues_Info`, `Volunteer_Live_Mirror`, and `Config`.
   - `Volunteer_Live_Mirror` connects directly to the live team spreadsheet (`1VFywA_8bWWhjopQOidiI3M7KxG96Ms_IigQet8K9I-M`) via `=IMPORTRANGE(...)` so new volunteer additions reflect automatically.
2. **Google Apps Script (`apps_script/Code.gs`):**
   - `doGet`: Serves strictly sanitized **Public Mode** JSON (zero personal phone numbers, zero personal emails, zero roll IDs).
   - `doPost`: Validates the team `VOLUNTEER_OPS_PIN` stored in Script Properties and serves **Ops Mode** JSON with phone, WhatsApp, email, roll ID, and open-slot alerts.
3. **Static PWA (`docs/`):**
   - Hosted cleanly on GitHub Pages with offline Service Worker caching and one-tap home-screen pinning.
   - Opens to a centered search bar with quick-browse pills (`Day 1` to `Day 4`, `Volunteers`, `Speakers`, `Committees`, `Venues & Info`).
   - Supports cross-linked search across person names, roles, `CONF-2026-xxxxx` paper IDs, venues (`G`, `Gargi`, `M`, `Maitreyi`, `V3`, `V4`, `Kalidas`), and volunteer tasks.

## Folder Structure

- `scripts/build_conference_data.py`: Scrapes `mmmpm2026.in` (schedule, speakers, committees, PDFs) and merges the live volunteer CSV into `master_sheet/M3PM_2026_Master_Database.xlsx` + `docs/data/public_snapshot.json`.
- `apps_script/Code.gs`: Two-tier Google Apps Script API.
- `docs/`: GitHub Pages PWA (`index.html`, `styles.css`, `app.js`, `config.js`, `manifest.webmanifest`, `sw.js`, `data/public_snapshot.json`, `icons/`).
- `master_sheet/`: Generated Excel workbook (gitignored so personal contacts are never committed).
- `SETUP_GUIDE.md`: Step-by-step instructions to connect Google Sheets, Apps Script, GitHub Pages, and mobile Home Screen pinning.

## Refreshing the Local Snapshot

Run with the configured Python environment:

```powershell
F:\workspace_oi\ai_env\Scripts\python.exe scripts\build_conference_data.py
```

The script automatically verifies that zero personal phone numbers or personal emails appear anywhere in `docs/data/public_snapshot.json`.
