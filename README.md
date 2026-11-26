# MicroGrow · Hyper-Local Garden Planner

MicroGrow turns a generic gardening calendar into one for *your* yard. It starts
from regional frost anchors and then shifts them by the things that actually
change a micro-climate: elevation dips, heat-sink walls, wind exposure, tree
canopy, soil type, and today's live weather. Every date in the planting tables
is recomputed from those modifiers, and wildlife pressure is cross-checked
against a curated global garden-pest list. Add crops it does not list, see
indoor seed-start dates next to each set-out date, and hand a neighbor a
`?loc=` link that opens your exact garden.

No build step, no framework, no bundler — it is a static page plus a handful of
plain scripts.

## Run it

```bash
python3 serve.py          # http://localhost:5173  (PORT env var overrides)
```

`serve.py` is a small subclass of Python's `http.server`. It reads `.env.local`
then `.env`, and injects the values into the empty credential `<meta>` tags in
`index.html` on every request. Opening `index.html` directly from disk works
too, but auth and the AI helper stay disabled because nothing injects keys.

Any other static host works as well — credentials are normally substituted by a
build/proxy step there.

## Configuration

All three are optional. The app degrades honestly when they are absent: weather
and wildlife still work, auth and AI lookups report that they are unconfigured.

| Variable | Powers | Where to get it |
| --- | --- | --- |
| `SUPABASE_URL` | Accounts, per-user yard/query sync | Supabase dashboard → Project Settings → API |
| `SUPABASE_ANON_KEY` | Same | Same page (publishable key) |
| `GEMINI_API_KEY` | AI Plant Lookup | <https://aistudio.google.com/apikey> |

The Supabase anon key is public by design — row-level security is the trust
boundary. Table definitions and RLS policies are in
[`SUPABASE_SETUP.md`](SUPABASE_SETUP.md).

## Files

| File | Role |
| --- | --- |
| `index.html` | Markup, design system CSS, modifier engine, rendering, tab shell |
| `wildlife.js` | iNaturalist fetch results → pest/beneficial classification (wraps `computeMods` / `render`) |
| `gemini.js` | Gemini REST client (`window.microgrowGemini.lookupPlant`) |
| `gemini-ui.js` | Wires the AI Helper card |
| `auth.js` | Supabase email/password wrapper (`window.microgrowAuth`) |
| `sync.js` | Hydrates + write-throughs the signed-in user's data (`window.microgrowSync`) |
| `legal.js` | Privacy and Terms modals |
| `serve.py` | Dev server with env-backed credential injection |

## Data sources

- **Open-Meteo** — geocoding, current conditions, forecast.
- **iNaturalist** — research-grade + needs-ID observations within 25 mi, last 90 days.
- **Google Gemini** — on-demand plant encyclopaedia lookups.
- **Supabase** — optional auth and per-user storage.

Frost anchors are regional heuristics (Apr 25 / Oct 15) that roll forward once
the season's first autumn frost has passed; tune them to your local 10-year
USDA/NWS average before trusting the tables. Wildlife severity is a curated
garden-pressure heuristic, not a scientific threat assessment. AI output should
be verified against an extension office or seed packet.
