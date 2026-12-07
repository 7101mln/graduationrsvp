# Ansel Din-Mbuh Graduation R.S.V.P — Setup Guide

Files in this folder:

| File | Purpose |
|---|---|
| `index.html` | The whole website (HTML + CSS + JS in one file) |
| `save-the-date.png` | Original image (optional — it is already embedded in `index.html`) |
| `Code.gs` | Google Apps Script backend that reads/writes the Google Sheet |

---

## Part 1 — Google Sheet + Apps Script (about 5 minutes)

1. Go to <https://sheets.google.com> and create a **blank spreadsheet**. Name it e.g. `Ansel Graduation RSVPs`.
2. In the sheet menu choose **Extensions → Apps Script**.
3. Delete the starter code, paste the entire contents of **`Code.gs`**, and click **Save** (💾).
4. In the function dropdown at the top pick **`setup`** and click **Run**.
   Google asks for permission: **Review permissions → choose your account → Advanced → Go to project (unsafe) → Allow**. (It's your own script; the warning appears for every unverified script.)
   Switch back to the spreadsheet: a tab called **RSVPs** now exists with the headers and the live totals.
5. Click **Deploy → New deployment**.
   - Gear icon → **Web app**
   - Description: `RSVP v1`
   - **Execute as: Me**
   - **Who has access: Anyone**
   - Click **Deploy** and **copy the Web app URL** (it ends in `/exec`).
6. Paste the URL in a browser tab — you should see `{"ok":true,"message":"RSVP endpoint is running."}`.

> **Changing `Code.gs` later?** Use **Deploy → Manage deployments → ✏️ edit → Version: New version → Deploy**. The URL stays the same. Saving alone does not update the live web app.

## Part 2 — Connect the website

1. Open `index.html` in a text editor and find the top of the `<script>` block.
2. Replace the placeholder:
   ```js
   const GOOGLE_SCRIPT_URL = 'https://script.google.com/macros/s/XXXXXXXX/exec';
   ```
3. While there, check the `EVENT` block: ceremony **start 4:00 p.m. CST**, venue and address are pre-filled from your Save the Date. The **end time is a placeholder (6:00 p.m.)** used for the calendar file — edit it if you like.
4. Open `index.html` by double-clicking it. Until the URL is set, the page runs in **Demo mode** (a small note at the bottom; answers are stored only in your browser) so you can try the whole flow first.

## Part 3 — Put it online

Any static host works; you need to upload `index.html` (the Save the Date image is embedded, so that single file is enough).

- **Netlify Drop** (easiest): go to <https://app.netlify.com/drop> and drag in the folder. You get a link instantly.
- **GitHub Pages**: commit both files to a repo → Settings → Pages → deploy from the main branch.
- **Your own domain/hosting**: upload both files to the same folder.

Share the link by text, email or QR code.

## What the Sheet tracks

| Col | Header | Notes |
|---|---|---|
| A | Timestamp | First submission time |
| B | Respondent Name | Matched case-insensitively for updates |
| C | Status | `Yes` / `No` |
| D | Guest Count | `1–6` for Yes, `0` for No |
| E | Last Updated | Changes on every edit |
| F | Contact | Optional email/phone (extra column to the right so `D` stays pure numbers) |

**Live totals** (cells `H1:I4`, created automatically): **Total Headcount `=SUM(D2:D)`**, Attending (Yes), Declined (No), Total Responses.

## How updating works

- Guests click **"Already submitted? Update your R.S.V.P"**, enter their name → the form pre-fills with their previous answer → submitting **overwrites that row** (no duplicates). The confirmation screen's **Edit My R.S.V.P** button does the same.
- A **No** answer collects no personal details, so it is saved as `Anonymous` with guest count `0` (each gets its own row). Only **Yes** answers ask for name, email/phone and guest count. "Edit My R.S.V.P" right after submitting still updates that same row.
- If two guests share a name, ask one to add an email/phone: when both rows have a contact and they differ, they're treated as different people.
- The 6-guest cap and 0-for-No rule are enforced both in the page and again in the script.

## Troubleshooting

| Symptom | Fix |
|---|---|
| "Could not reach the R.S.V.P server" | Deployment must be **Execute as: Me** and **Who has access: Anyone**. Re-check the URL ends in `/exec`. |
| Edits to `Code.gs` have no effect | Deploy a **New version** (see note above). |
| Nothing lands in the sheet | Make sure the script was created **from the sheet** (Extensions → Apps Script), not at script.google.com standalone. |
| Image missing (shows text instead) | The image is embedded in `index.html`; if you replaced `SAVE_THE_DATE_SRC` with a file name, keep that file next to the page. |
| Want to clear test rows | Delete rows 2+ in the RSVPs tab (leave row 1 and the H:I summary). |
