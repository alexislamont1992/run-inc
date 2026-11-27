# Run Inc 🏃

Shared half-marathon training log for Alexis, Ryan, Justin and Christo (race: **2 May 2027**).
It's one static page on GitHub Pages, with Supabase as the shared database and live sync between phones.

Files: `index.html`, `styles.css`, `app.js`, `config.js` (Supabase URL/key, race date, names) and `schema.sql`.

## Setup

### 1. Supabase (database)
1. Sign up at <https://supabase.com> (GitHub login works) → **New project**.
   Name it `run-inc`, set a database password (keep it somewhere; the app doesn't need it), pick the region closest to you, and use the Free plan.
2. When the project is ready, go to **SQL Editor → New query**, paste all of `schema.sql`, and click **Run**.
   This creates the `runs` table, the RLS policies (anon may read and write `runs` only) and enables Realtime on it.
3. Go to **Project Settings → API** (or the **Connect** button), copy the **Project URL** and the **anon / publishable** key, and paste them into `config.js`.
   ⚠️ Never use the `service_role` / secret key: it bypasses RLS.

### 2. GitHub Pages (hosting)
1. Sign up at <https://github.com> and create a **public** repository named `run-inc` (leave it empty).
2. Push this folder:
   ```bash
   git remote add origin https://github.com/<your-username>/run-inc.git
   git push -u origin main
   ```
   (Or upload the files with **Add file → Upload files** on the repo page.)
3. Repo **Settings → Pages → Build and deployment**: Source = *Deploy from a branch*, Branch = `main`, folder `/ (root)` → **Save**.
4. After about a minute the site is live at `https://<your-username>.github.io/run-inc/`. Send that link to the others.

## Using it
- Tap **+** in a runner's column to add a run, and tap a card to edit it (status, actuals, interval splits, notes).
- Use **‹ / ›**, **Today**, the date label (opens a date picker) or a horizontal swipe to change week.
- **⧉ Copy last wk** replaces that runner's current week with their previous week, as *planned* (this week's runs are deleted first, after a confirmation).
- Fill in any two of **distance, time and pace/speed** and the app calculates the third (shown in orange). Durations accept `45` (minutes), `45:30` or `1:05:00`. When you reopen a run that has a distance and time, the pace is kept fixed: changing the distance updates the time.
- **Intervals** get rep blocks with a split time per rep. Each block shows its distance (4 × 900 m = 3.6 km), target pace, km/h and mph,. **Long** and **Tempo** runs get simple blocks (e.g. warm-up / tempo / cool-down), each with distance, target pace or time, and an actual time. For these three types there are no separate distance/time boxes: the blocks *are* the plan, and their totals become the planned distance and time shown on the dashboard. *Use as actual total* copies the blocks' actual times into what you did.
- Select: while a card is selected, tap other cards to select more, and tap **🗑** to delete everything selected.
- Quick copy: **long-press a card** (or tap **⧉** at the top and then a card, or right-click on a computer), then tap **⧉ Paste** on any day or runner, in any week. Tap **Done** when finished.
- After changing `app.js`, `styles.css` or `config.js`, bump the `?v=` number in `index.html` so phones load the new files right away.
- If `config.js` is empty, the app runs in **Demo mode** and stores data only in that browser.

## Notes
- No login: anyone with the link can edit everything, so share the link only with the four of you.
- Free Supabase projects pause after about a week with no activity. The **Keep Supabase awake** GitHub Action reads the database every 3 days to prevent that. If the project pauses anyway, open the Supabase dashboard and click **Restore**.
- To change names, update `RUNNERS` in `config.js` **and** the `check (runner in (...))` constraint in `schema.sql`.
