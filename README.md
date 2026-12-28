# Block Tracker

Static time tracking web app for internal project controlling.
Single-user, single-device (workplace PC), no backend, no account.

## Features

- **Live timer:** start per project with an optional task label; on stop the
  elapsed time is rounded to 0.5 h blocks (minimum 0.5 h) and booked as an entry.
- **Retrospective block entry:** the primary workflow - book 0.5/1 h blocks for
  a chosen date at the end of the day (calendar as source).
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
