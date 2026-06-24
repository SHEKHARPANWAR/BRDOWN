# Syrma SGS – Machine Breakdown Monitoring System

A plain **HTML + CSS + JS** version of this app (no build step, no Node, no React) —
ready to drop straight into a GitHub repo and serve with **GitHub Pages**.

## Files

```
index.html             ← markup + script tags for libraries (Chart.js, jsQR, xlsx, qrcode, Supabase)
style.css               ← all styling (glassmorphism UI, themes, responsive layout)
script.js               ← all app logic (MTTR/MTBF engine, QR scanning, charts, Supabase sync)
supabase-schema.sql     ← run once in Supabase SQL Editor to create the database tables
```

Everything runs directly in the browser. There is nothing to `npm install` or build.

## Deploy on GitHub Pages

1. Create a new GitHub repo (or use an existing one) and push these 3 files
   (`index.html`, `style.css`, `script.js`) to the root — or to a `docs/` folder.
2. In the repo, go to **Settings → Pages**.
3. Under **Build and deployment → Source**, choose **Deploy from a branch**.
4. Pick the branch (e.g. `main`) and the folder (`/ (root)` or `/docs`), then **Save**.
5. GitHub will give you a live URL like:
   `https://<your-username>.github.io/<repo-name>/`
6. Open it — the dashboard, QR scanner (needs HTTPS, which GitHub Pages provides
   automatically), charts, and Supabase cloud sync will all work as-is.

## Cloud data (Supabase)

This app stores its data in **3 real relational tables** in Supabase — not a
single JSON blob — so you get a proper queryable database:

| Table                 | Purpose                                      |
|-----------------------|-----------------------------------------------|
| `machines`            | One row per machine (master data + status)    |
| `breakdown_events`    | One row per failure → repair cycle            |
| `master_list_items`   | Dropdown values for Area / Line / Customer    |

Connection details are already set inside `script.js`
(`SUPABASE_URL` / `SUPABASE_KEY` near the top of the Supabase section).

**One-time setup** — open your Supabase project's SQL Editor and run the
entire contents of **`supabase-schema.sql`** (included in this folder) once.
It creates the 3 tables, sets up Row Level Security policies, and enables
Realtime so every open tab/device stays in sync automatically.

After that, every Failure / Repair / Add Machine action in the UI writes
straight into these tables — open the Supabase **Table Editor** any time to
see/query your live data.

If Supabase is ever unreachable, the app falls back to local browser storage
automatically, so it never breaks.

## Notes

- No `.env`, no API keys to manage at build time — the Supabase **publishable**
  key is safe to ship in client-side code (that's what it's for), governed by
  the RLS policies above.
- QR camera scanning requires the page to be served over **HTTPS** — GitHub
  Pages does this by default, so no extra config needed.
