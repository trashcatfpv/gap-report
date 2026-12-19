# Gap Report

A standalone, client-side break log audit. Import equipment login sessions from a
CSV export (or paste report rows) and see off-equipment gaps and break-window
violations, grouped by person and date.

**Live page:** https://trashcatfpv.github.io/gap-report/ *(once GitHub Pages is enabled)*

It also works offline: download `index.html` and open it in any browser.

## Privacy

Everything runs locally in your browser. There is no server and no upload — the
CSV you pick is read on your device and never sent anywhere. Imported sessions
and rule edits are kept only in your browser's local storage so they survive a
refresh. **Import more** appends another file (exact duplicates are skipped,
or choose Replace in the preview); **Clear all data** wipes everything. This repository contains no sample or
real employee data.

## How gaps are counted

- A gap exists **only** between a real logoff and the same person's next real
  logon on the **same date**. Nothing is assumed before the first logon or
  after the last logoff.
- Gaps **under 5 minutes** are equipment swaps and are never counted.
- A gap is a **violation** when it overlaps an enabled break window **and** its
  full duration exceeds that window's limit.

Default windows (editable on the page):

| Window | Time | Limit |
| --- | --- | --- |
| Morning break | 8:45 AM – 9:45 AM | 20 min |
| Lunch | 11:45 AM – 1:25 PM | 35 min |
| Afternoon break | 2:45 PM – 3:50 PM | 20 min |

## CSV format

Columns are matched automatically by header name, so most exports work as-is.
Recognized columns include:

- **Name** — `Name`, `Operator`, `Associate`, … or split `Last Name` / `First Name`
- **Employee no.** — `Employee No.`, `Badge`, `Operator ID`, …
- **Equipment** — `Equipment Type`, or an equipment `ID` column (preferred when both exist)
- **Serial no.** — `Serial No.`, `Asset`, …
- **Logon / Logoff** — full timestamps (`08/01/26 06:40:46 AM EDT`) or split
  `Logon Date` + `Logon Time` (+ optional `Logon Timezone`, which is ignored)

Notes:

- A title block above the header row is skipped automatically.
- Rows with no header row are read in the standard order:
  Name, Employee No., Equipment Type, Serial No., Logon Time, Logoff Time.
- If rows carry no name (it sits in the report header), fill in the operator
  fields on the page first — they're only applied to rows missing a name.
- Any row that can't be read is flagged with its line number in the preview,
  never silently dropped or guessed.
- Comma, tab, and semicolon delimiters are all accepted; quoted fields work.

Example (synthetic):

```csv
Name,Employee No.,Equipment Type,Serial No.,Logon Time,Logoff Time
"Doe, Jane",1234567,PR,10592184,08/01/26 06:40:46 AM EDT,08/01/26 08:50:00 AM EDT
"Doe, Jane",1234567,PR,10592184,08/01/26 09:15:00 AM EDT,08/01/26 11:50:00 AM EDT
```

## Exports

- **Export as image** — PNG of the current view (violations only, or all gaps ≥ 5m).
- **Download gaps CSV** — the same view as a spreadsheet.

## Files

- `index.html` — the whole app: one file, inline CSS/JS, no dependencies.
