# ReachOut

**One search across the small shops near you, so they can compete with the big ones.**

Local retail, logistics · Founder and developer · June to September 2026 · Closed

## The idea

Small shops are closing everywhere. Big stores are more efficient, but a city loses its heart when the small ones go.

I spoke to shop owners in India who were losing trade to fast-delivery apps like Blinkit. With an app like that, you search once, see what's in stock and order it. The shop down the road may have the same thing, but you can't see that from your phone, so you don't go.

ReachOut is my attempt to give small shops the same advantages:

- **If you're shopping**, you type what you need, even something as vague as "something for a headache". You see which shops near you have it, how far away they are and what it costs.
- **If you run a shop**, you see what people in your city are searching for, so you know what to stock.

Later, ReachOut would also have supplied the shops, so that together they could buy and move goods as well as a big chain does. I closed the project before building that part.

## What I did

- Spoke to shop owners in India, then designed a way for small shops to compete: one search across every shop in a city, and data on what people want to buy
- Built a prototype in Python, SQL and React that searches 3,300 real Madrid shops with simulated stock
- Built a dashboard that shows shopkeepers what Madrid is searching for; it ran on real Google Trends data in August 2026

## How far it got

What's here is a working prototype for Madrid that runs on your own computer. It isn't live.

| Step | What it means | Status |
|---|---|---|
| **1. Be found** | You type what you need on your phone, like "algo para el dolor de cabeza" or "cargador usb c", and see which shops near you have it, how far they are and what it costs. | **Prototype built.** About 3,300 real Madrid shops, from OpenStreetMap. Their stock is simulated. |
| **2. Know what the city wants** | Shopkeepers see what people in Madrid are searching for, and which of their products match. | **Prototype built.** It ran on real Google Trends searches in August 2026. |
| **3. Stock it together** | ReachOut supplies all the small shops, so together they buy and move goods as well as a big chain does. | **Not built.** This was the next step. |

## What I learned

Shoppers only come if the shops are there, and shops only join if the shoppers are there. That's why I built step 2 on public search data. It gives a shopkeeper something useful on day one, with nothing to install and nobody else on the app yet.

## What isn't true yet

- No shop has connected its real stock. A simulator makes up every stock number, and each one is marked `synthetic: true`.
- The search trends cover the whole Madrid region, not single neighbourhoods.
- You can't order anything, and nothing gets delivered.

## How it works

The search runs in five stages. Plain Python handles everything that has to be exact: shops, distances, stock, matching and ranking. AI only touches language, and its output is checked before anything uses it.

The app has two faces, both served by the same frontend:

| | URL | What it is |
|---|---|---|
| Consumer | `http://localhost:5173/` | Search box, ranked shop results, live map |
| Retail | `http://localhost:5173/?mode=retail` | Demand dashboard for shopkeepers — search-demand trends, picks, recommendations |

## Layout

```
reachout/     shopper backend: FastAPI API + the 5-stage search pipeline + SQLite
demand/       demand backend: separate FastAPI service for the retail dashboard
frontend/     React 19 + Vite SPA (both faces)
docs/         plans, decisions, codebase overview
```

Deeper reading: `PROJECT_OVERVIEW.md` (orientation + debugging guide),
`docs/CODEBASE_OVERVIEW.md` (how the shipped code actually works).

## Running it locally

Prerequisites: Python 3.10+ (3.12 used here), Node 20+.

**One-time setup**

```bash
python3 -m venv .venv
./.venv/bin/pip install -r reachout/requirements.txt -r demand/requirements.txt
cd frontend && npm install && cd ..
```

No credentials are needed for local use. Supabase and Gemini keys only matter
for the v2 Supabase search path and live demand ingest; copy
`reachout/.env.example` to `reachout/.env` if you want those.

**Three processes, three fixed ports.** Run each in its own terminal, from the
repo root:

```bash
# 1. demand API — :8001 (fixture mode, no Supabase needed)
DEMAND_ANALYTICS_SOURCE=fixture ./.venv/bin/uvicorn demand.api.app:app --port 8001

# 2. shopper API — :8000
cd reachout && PYTHONPATH=.. REACHOUT_OFFLINE=1 REACHOUT_SIM=1 \
  ../.venv/bin/uvicorn api.server:app --port 8000

# 3. frontend — :5173
cd frontend && npm run dev
```

Then open **http://localhost:5173/** — that hostname exactly. Both APIs restrict
CORS to `http://localhost:5173`; `127.0.0.1` is blocked, and so is the
production `vite preview` on :4173.

The first search bootstraps `reachout/data/reachout.db` from the committed OSM
cache (~3,300 shops, ~60k synthetic inventory rows, 24 barrios). It takes a
minute and only happens once — the DB file is per-environment and never
committed.

What the environment variables do:

- `REACHOUT_OFFLINE=1` — use the committed OSM cache instead of calling Overpass/Nominatim.
- `REACHOUT_SIM=1` — run the inventory simulator, so stock moves and the SSE stream has something to push. **Requires the repo root on `PYTHONPATH`** as shown above; without it every HTTP endpoint still returns 200 while the 2-second simulator tick raises `ModuleNotFoundError: No module named 'reachout'` forever, visible only in the log.
- `DEMAND_ANALYTICS_SOURCE=fixture` — serve canned analytics. The dashboard shows a "practice data" banner when it does. Any value other than `live` (including a typo) falls back to fixtures silently.

**Other ways to run it**

```bash
# one-shot pipeline, no servers
cd reachout && REACHOUT_OFFLINE=1 ../.venv/bin/python run_pipeline.py \
  "algo para el dolor de cabeza" --near "Malasaña"

# live demo with moving stock
cd reachout && REACHOUT_OFFLINE=1 ../.venv/bin/python demo.py
```

## Tests

```bash
./.venv/bin/python -m pytest reachout/tests demand/tests   # from the repo root
cd frontend && npm run build && npm test                   # typecheck + build + vitest
```

Run the Python suites from the repo root — they import `reachout.*` and
`demand.*`, which only resolve with the root on `sys.path`.

## Deploys

`render.yaml` (backend, Render) and `netlify.toml` (frontend, Netlify) are
committed. The frontend reads `VITE_API_BASE` and `VITE_DEMAND_API_BASE`,
defaulting to the two localhost ports above.
