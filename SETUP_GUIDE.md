# M3PM 2026 Setup Guide (Google Drive Sheet + Apps Script + GitHub Pages)

Follow these steps once to make the search web app live and continuously updatable from Google Sheets.

## Step 1: Upload Master Database to Google Drive

1. Sign in to your Google Drive account (`<your Google account>`).
2. Upload `master_sheet/M3PM_2026_Master_Database.xlsx`.
3. Open the uploaded file in Google Sheets and click **File -> Save as Google Sheets** so it becomes a native Google Sheet (you can delete the raw `.xlsx` copy afterward).

## Step 2: Activate Live Sync with the Volunteer Sheet

1. Open the `Volunteer_Live_Mirror` tab in your Master Google Sheet.
2. Click cell `A2` (which contains `=IMPORTRANGE(...)`).
3. A blue **Allow access** prompt will appear. Click **Allow access**.
4. Confirm that all rows from the official Volunteer Google Sheet immediately populate starting at row 2. From now on, whenever task heads fill in co-volunteer names or phone numbers in the original volunteer sheet, `Volunteer_Live_Mirror` updates automatically.

## Step 3: Deploy the Google Apps Script Backend

1. Inside the Master Google Sheet, click **Extensions -> Apps Script**.
2. Delete any placeholder code in `Code.gs` and paste the full contents of `apps_script/Code.gs`.
3. Click **Project Settings** (gear icon on the left) -> **Script Properties -> Add script property**:
   - **Property:** `VOLUNTEER_OPS_PIN`
   - **Value:** Choose a strong team PIN (for example, `M3PM-OPS-2026`).
4. Click **Deploy -> New deployment**:
   - **Select type:** Web app
   - **Description:** `M3PM 2026 Directory API`
   - **Execute as:** `Me`
   - **Who has access:** `Anyone`
5. Click **Deploy**, authorize permissions when prompted, and copy the **Web app URL** (`https://script.google.com/macros/s/.../exec`).

## Step 4: Connect the Web App URL to the Frontend

1. Open `docs/config.js` and paste your Web app URL into `appsScriptUrl`:
   ```js
   appsScriptUrl: "https://script.google.com/macros/s/YOUR_DEPLOYMENT_ID/exec",
   ```
2. (Optional quick test before editing `config.js`): Open the app, click **Ops PIN**, expand **Backend Endpoint (Optional Override)**, paste the Web app URL, and enter your PIN.

## Step 5: Publish to GitHub Pages

1. Create a GitHub repository under `Gangadhar-Ramana` (for example `m3pm-2026-directory`).
2. Verify `git status` shows `master_sheet/` is ignored and never staged.
3. Commit and push `docs/`, `scripts/`, `apps_script/`, `.gitignore`, `README.md`, and `SETUP_GUIDE.md`.
4. In GitHub repository **Settings -> Pages**:
   - **Source:** Deploy from a branch
   - **Branch:** `main` | **Folder:** `/docs`
5. GitHub Pages gives you one permanent link (`https://gangadhar-ramana.github.io/m3pm-2026-directory/`).

## Step 6: Pin to Mobile Home Screen

- **Android (Chrome):** Open the permanent link -> tap the three-dot menu -> **Add to Home screen** / **Install app**.
- **iPhone / iPad (Safari):** Open the permanent link -> tap **Share** -> **Add to Home Screen**.

## Updating Data During the Conference

- **Volunteers / Phone numbers / Roles:** Edit the original Volunteer Google Sheet (or the `People` tab in the Master Google Sheet). Users get the update the next time they open the app or tap **Sync**.
- **Schedule / Speakers / Venues:** Edit the `Schedule`, `People`, or `Venues_Info` tabs directly in the Master Google Sheet.
- **Updating the Apps Script code:** If you ever modify `Code.gs`, go to **Deploy -> Manage deployments -> Edit (pencil) -> Version: New version -> Deploy** so the same permanent Web app URL stays active.
