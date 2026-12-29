# Block Tracker

Static time tracking web app for internal project controlling.
Single-user, single-device (workplace PC), no backend, no account.

## Features

- **Live timer:** always visible on top of the week view; start per project
  with an optional task label; on stop the elapsed time is rounded to 0.5 h
  blocks (minimum 0.5 h) and booked as an entry.
- **Week view:** the primary workflow - a Monday-Friday grid with one column
  per day. Entries render as colored project bars (note as tooltip); clicking
  a column selects the day for the quick-entry panel below the grid (project
  and duration chips, optional note). Week navigation via arrows and a
  "Heute" button.
- **Day target & week totals:** days below the day target (default 8 h,
  `DAY_TARGET_H` constant) show an amber "noch X h offen" hint; below the
  entry panel, one badge per project shows its week total.
- **Project colors:** each project has a distinct color from a default
  palette (existing localStorage records are migrated automatically, new
  projects get the first unused color), used for bars, chips and totals.
- **Cost centers (CO-Nummern):** master data with number, name and active flag;
  every project has exactly one default cost center (1:1, no percentage splits).
- **Monthly report:** actual sums grouped by cost center with per-project
  breakdown; CSV export in SAP-friendly format `Datum;Kostenstelle;Projekt;Stunden;Notiz`.
- **Month lock:** once a month is finalized it is locked; no changes in locked months.
- **Analytics:** hours per day and distribution per project.
- **Storage:** localStorage in the browser only. Monthly CSV export is the
  mandatory backup routine.

## Hosting

Plain static site - one `index.html`, no build step.

GitHub Pages:

1. Create a repository and push this folder.
2. Settings → Pages → Source: `main` branch, root.
3. The app is served at `https://<user>.github.io/<repo>/`.

## Conventions

- Code, comments and commit messages in English.
- UI labels in German.
- Cost center numbers must match the CO system 1:1.

## License

Private tool, not published.
