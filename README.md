# little life — Life Command Center

A responsive, pastel-neutral personal dashboard built as a static website for GitHub Pages. Includes tasks, calendar, workouts, manual expenses and monthly budget, habits, research projects, notes, wishlist, meal planning, and goals.

## Run locally

Google OAuth requires an HTTP origin (not `file://`). From this folder, run:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Publish with GitHub Pages

1. Create a GitHub repository (for example, `life-command-center`).
2. Upload `index.html` to the repository root (and optionally this README).
3. In **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, and save.
4. Wait for GitHub Pages to publish the site.

## Enable Google Calendar and private cross-device data sync

The site uses Google Identity Services in the browser. It does not use or need a client secret.

1. Open [Google Cloud Console](https://console.cloud.google.com/).
2. Create/select a project and configure the OAuth consent screen / Google Auth Platform. Add your Google account as a test user if the app is in Testing mode.
3. Enable **Google Calendar API** and **Google Drive API** for the project.
4. Create an **OAuth client ID** with application type **Web application**.
5. Add both authorized JavaScript origins:
   - `http://localhost:8000`
   - `https://YOUR-USERNAME.github.io` (replace with your GitHub Pages origin; do not include a path)
6. Copy the OAuth **Client ID** (not a client secret) into **Settings → Google OAuth Web Client ID** in the app, save, and click **Connect Google**.
7. Approve the requested Calendar events and Drive app-data permissions.

Calendar events are read from the primary calendar. Tasks with due dates are represented as tagged all-day events; editing those tagged events in Google Calendar is imported back into the matching task on sync. Events created in the app are also mirrored to Google Calendar. App data is stored in the private Drive `appDataFolder`, not in a publicly visible Drive folder. The app requests access only to its own app data area, not all Drive files.

## Important notes

- All non-Google data is stored locally in the browser until Google is connected. Connect Google on each device using the same OAuth client to use Drive app-data sync.
- Google access tokens expire; reconnect in Settings when Google reports an expired session.
- Use **Export backup** periodically. Importing a backup replaces the currently loaded local app data.
- This is a personal single-user starter app. It has no server, account system, bank integration, or automatic bank transaction import. Expense tracking is manual by design.
- Google OAuth consent-screen publishing and verification requirements depend on the scopes and whether the app is in testing or production. Google may limit test-user access while the consent screen remains in Testing.

## Added in the expanded edition

- **Research & career:** project type, status, priority, next action, typed deadlines, standalone milestones, and a protected weekly work-block planner for writing, analysis, reading, grant work, meetings, and admin.
- **Outstanding checks:** record check number, payee, amount, date written, expected clearing date, and notes; mark checks as cashed to move them into the cleared list.
- **AKC dog sports:** track event/trial name, sport (Scent Work, Herding, Obedience, or Rally), trial date, entry closing date, club, location, entry status, and notes. Filter by sport or status.

These new records are included in local browser storage, JSON backups, and the private Google Drive app-data sync when connected. The AKC page is a personal tracker; it does not automatically retrieve trial listings or submit entries to AKC.

## Visual refresh and weekly research calendar

- Updated the interface to a restrained lilac, powder-blue, and pastel-pink palette with muted typography and subtle surfaces.
- Added a Monday–Sunday weekly research calendar with previous/next-week navigation, a Today shortcut, color-coded work types, and one-click creation/editing of dated work blocks. Calendar blocks are stored in `workBlocks` and included in the existing local and Google Drive data sync/backup.
