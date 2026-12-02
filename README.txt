LCD STOCK - HOST FREE AND INSTALL ON YOUR PHONE
================================================
FILES (upload ALL of them, keep the icons folder):
  index.html   manifest.webmanifest   sw.js   icons/ (5 png files)

STEP 0 - BACK UP FIRST (very important)
Your current data lives in the browser where you use the old file. A new web
address is a NEW storage area, so the data does not move by itself.
  1. Open the OLD app > Backup tab > Download backup. Save the .json file.
  2. After installing the new app, open Backup tab > Restore a backup.

HOST ON GITHUB PAGES (free, HTTPS)
  1. Make a free account at github.com.
  2. Click + (top right) > New repository. Name it lcd-stock. Choose Public. Create.
  3. Click "uploading an existing file". Drag in index.html, manifest.webmanifest,
     sw.js, and the whole icons folder. Click Commit changes.
  4. Settings > Pages > Source: "Deploy from a branch", Branch: main, folder: / (root). Save.
  5. Wait 1-2 minutes. Your address is https://YOURNAME.github.io/lcd-stock/
(Netlify alternative: app.netlify.com/drop, drag the lcd-stock folder in.)

INSTALL
  Android (Chrome): open the address, wait a few seconds, tap the 3-dot menu >
    "Install app" (or Add to Home screen). Or use the Install app button in the
    Backup tab.
  iPhone (Safari only): open the address > Share icon > Add to Home Screen.
  PC (Chrome/Edge): install icon at the right of the address bar.
Then open the app once, go to Backup > Restore a backup, and pick your old file.

PUSH AN UPDATE LATER WITHOUT LOSING DATA
  1. Edit sw.js: change  const VERSION='v1';  to  'v2'  (then v3, ...).
  2. On GitHub, open each changed file > pencil icon (or Add file > Upload files,
     same names to replace). Commit.
  3. Open the app on the phone. An "Update available - Tap to refresh" bar appears.
  Data stays on the phone because the address does not change. Never rename the
  repository, or the address (and storage area) changes.

HONEST LIMITS
  - Data is stored only on each device. Phones do not share stock.
  - Clearing browser/site data or uninstalling can erase it. Back up weekly.
  - iPhone can clear site data after ~7 days of non-use unless the app is
    installed to the Home Screen. Install it.
