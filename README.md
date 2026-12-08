# Strength Plan

Personal training and nutrition logbook: a session-based gym routine with set logging, a weekly meal plan with macros, micronutrients and prices, daily weight, body measurements, progress photos, a weekly review and Excel export.

**[Open the app →](https://mariacivica.github.io/strength-plan/)** · [Leer en español](README.es.md)

The interface is in Spanish; the code, comments and documentation are in English.

## Features

- **Today**: daily weight and steps, today's session, meal checklist, extras (drinks, eating out) and a running total against the daily target.
- **Training**: one card per session with sets, rep ranges and rest notes. It shows what was lifted last time and flags when to increase the weight (double progression).
- **Food**: weekly menu for each phase, recipes with grams, macros, micronutrients and cost, a donut chart of the day's macro split, and a weekly shopping list with prices.
- **Progress**: weight chart (daily points and 7-day average), measurements with change since the start, and progress photos.
- **Weekly review**: weekly averages, adherence, best sets and how the week felt, with a one-click summary to copy.
- **Excel export**: a styled workbook with summary, daily log, workouts, measurements, reviews and menu sheets.
- **Phases by date**: cut, holiday maintenance and recomposition, each with its own calorie target and menu.
- **Installable**: can be added to the phone's home screen.

## Accounts and sync with Google Drive

Same approach as [Iterum](https://github.com/mariacivica/quiz-trainer):

- **Without signing in**, data is stored only in that browser (`localStorage`).
- **After signing in with Google**, data is also saved to a file (`strength-plan-sync.json`) in the **app's hidden folder in your own Google Drive** (`appDataFolder`). Only this app can see it and it does not appear among your files. Progress photos are stored there too.
- **Local-first sync**: each device works on its local copy and syncs with Drive 3 seconds after a change and when the tab becomes visible again. When two devices change the same record, the most recent change wins (`upd` timestamp per record).
- The access token only lives in memory and lasts about an hour; when it expires, the header button asks for a click to keep syncing.
- **Sign out** removes the data from that device; it stays in your Drive.

The app only requests `drive.appdata` and `userinfo.email`. It reuses Iterum's OAuth client ID, since both apps are served from `https://mariacivica.github.io`, which is already an authorised JavaScript origin.

## Project structure

```
index.html              the whole app: markup, styles and script, no build step
manifest.webmanifest    web app manifest (home screen install)
icon.svg, icon-*.png    app icons
.github/workflows/      GitHub Pages deployment on every push to main
```

Libraries are loaded from a CDN (content delivery network) only when needed: Google Identity Services when signing in and ExcelJS when exporting.

## Run locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

Google sign-in only works on authorised origins, so locally the app stores data in the browser only.

## License

[MIT](LICENSE)
