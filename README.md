# 📊 Congiuntura Live

**Aggregator and LLM processor of RSS feeds from European official statistics agencies.**

Monitors press releases from **Eurostat**, **Istat**, **INE** (Spain), **INSEE** (France),
**Destatis** (Germany), **CSO** (Ireland), and **DG EcoFin** (European Commission), deduplicates them,
stores them in MongoDB, processes them
with structured LLM extraction via [outlines-cascade](https://pypi.org/project/outlines-cascade/),
and serves a searchable web interface with live updates via HTMX.

---

## Features

### Phase 1 — Feed aggregation (complete)

- **7 statistical agencies** monitored (15 feeds, ~300+ releases)
- **Automatic deduplication** via SHA-256 URL hashing
- **Configurable polling** — default 5 minutes
- **Flexible feed configuration** — edit `config/feeds.toml` without touching code
- **Dockerized** — app + MongoDB as separate containers

### Phase 2 — LLM processing (complete)

- **Structured extraction** via outlines-cascade (topics, sentiment, EN title/summary, key
  figures; geo area attributed deterministically from the agency's `country` in `feeds.toml`)
- **Anti-hallucination design** — the LLM never sees URLs, dates, or publishers; those are
  copied verbatim from the raw feed after generation
- **Content scraping** — trafilatura extracts the full press release text for richer LLM input
- **Configurable extraction model** — edit `config/extraction_model.py` to change what the
  LLM extracts; the web UI auto-generates filter controls from the model
- **Cloud LLM backends** — Groq + LLM7 (both OpenAI-compatible), with cascade failover
- **Incremental processing** — only processes raw items not yet in the processed collection
- **Auto-generated filter UI** — selectors for Literal fields, calendar input for date fields
- **English titles** — every processed release carries `title_en` (original title preserved
  and shown with the translation below it); existing records are backfilled at startup with
  lightweight title-only LLM calls

### Release calendar (new in 0.5.0)

- **`/calendar` page** — scheduled data releases from 6 NSOs + ForexFactory (EUR events)
  in a dedicated calendar view, distinct from the press-release list
- **7 collectors**: Eurostat/Istat/INE (ICS feeds), Destatis (annual calendar via topic
  facets), INSEE (embargo calendar), CSO (PxStat API), ForexFactory (monthly HTML scrape
  with optional `FF_PROXY_URL` proxy)
- **Daily updates** — APScheduler cron at 07:00 UTC; ForexFactory window covers
  (current month − 1) → (current month + 3), history is never deleted
- **Two MongoDB collections** (`nso_releases`, `ff_releases`) with idempotent
  `source_uid` upserts; FF records store actual/forecast/previous and are updated
  as values are published
- **Pure scraping** — calendar records are never touched by any LLM

### Live update indicators (new in 0.5.1)

- **"Last update" badge** on every page (home, raw feeds, calendar), upper-left
  above the filters — server-rendered on load, then kept live via WebSocket
- **`update_status` helper collection** in MongoDB records each pipeline's last
  run (timestamp, ok/partial status, details); updated by the feed poller
  (every 5 min) and the calendar cron (daily 07:00 UTC)
- **`/ws` WebSocket endpoint** pushes status changes to all connected clients
  the moment a run completes — no polling; auto-reconnects on drop

---

## Quick Start

### Prerequisites

- Docker and Docker Compose
- API keys for **Groq** ([console.groq.com](https://console.groq.com)) and/or **LLM7** and/or the LLM API provider of your choice

### 1. Clone

```bash
git clone https://github.com/paluigi/congiuntura-live.git
cd congiuntura-live
```

### 2. Set your API keys

The app reads secrets from **environment variables**. For local Docker Compose
runs, put them in a `.env` file in the project root — Compose reads it
automatically and substitutes the values into the container:

```env
LLM7_API_KEY=your-llm7-key-here
GROQ_API_KEY=your-groq-key-here
```

`MONGODB_URL` and `MONGODB_DATABASE` already default to the compose `mongo`
service, so you only need to set the LLM keys to enable processing. See
[Configuration](#configuration) for the full variable list.

### 3. Run with Docker Compose

Docker Compose pulls the prebuilt multi-arch image
(`paluigi/congiuntura-live:0.8.0`, `linux/amd64` + `linux/arm64`) from Docker Hub —
no local build required:

```bash
docker compose up -d
```

- **Web interface:** http://localhost:8000
- **MongoDB:** reachable as `mongo:27017` inside the compose network (not published to the host; data persisted to named volume)
- **Congiuntura Agent** (optional; the `congiuntura-agent` service): the static agent bundle runs in this stack behind
  the `agent` profile — see [Serving the agent bundle](#serving-the-agent-bundle-optional)

### 4. Verify

```bash
curl http://localhost:8000/health
# → {"status":"ok"}
```

---

## Configuration

### File separation principle

| File | Purpose | Committed? | Secrets? |
|------|---------|------------|----------|
| `config/app.toml` | App settings (polling, processing, server) | ✅ | ❌ |
| `config/feeds.toml` | RSS feed URLs per agency | ✅ | ❌ |
| `config/extraction_model.py` | Pydantic model for LLM extraction | ✅ | ❌ |
| `config/llm.toml` | outlines-cascade providers + cascades | ✅ | ❌ |
| `.env` (local only) | Secrets for Docker Compose `${VAR}` substitution | ❌ | ✅ |

**Secrets are read from environment variables** — the app reads `os.environ`
directly, never a `.env` file. For local Docker Compose runs, create a `.env`
(gitignored) and Compose substitutes its values into the container's
`environment:` block. **API keys are NEVER in TOML files** — `config/llm.toml`
stores only the variable name (`api_key_env`); the actual key lives in the
environment.

### `config/app.toml`

```toml
[polling]
interval_minutes = 5

[server]
host = "0.0.0.0"
port = 8000

[logging]
level = "INFO"

[processing]
enabled = true
llm_config = "config/llm.toml"
cascade_name = "congiuntura"
interval_minutes = 2
max_content_chars = 4000
model_path = "config/extraction_model.py"
```

### `config/feeds.toml`

Add feeds per agency — the file is re-read on every poll cycle. The `country`
key (required) is the geo area attributed to every release of the agency and
drives the country filter; several agencies may share one area (Eurostat and
DG EcoFin both → "Euro area"):

```toml
[istat]
name = "Istat"
language = "it"
country = "Italy"

[[istat.feeds]]
label = "National accounts"
url = "https://www.istat.it/tema/conti-nazionali/feed"
```

### `config/extraction_model.py`

Define what the LLM extracts. The web UI auto-generates filters from this model.
Country is **not** an LLM field — it is attributed deterministically from the
agency's `country` in `feeds.toml`:

```python
class LLMExtraction(BaseModel):
    topics: list[Literal["Consumer prices", "Producer prices", ...]] = Field(...)
    sentiment: Literal["positive", "negative", "neutral"] = Field(...)
    title_en: str = Field(description="English translation of the title")
    summary_en: str = Field(description="Concise English summary")
    key_figures: str = Field(description="Key numerical figures")
```

### `config/llm.toml`

```toml
[providers.llm7]
type = "openai"
base_url = "https://api.llm7.io/v1"
api_key_env = "LLM7_API_KEY"   # ← variable name only; key lives in the environment

[providers.groq]
type = "openai"
base_url = "https://api.groq.com/openai/v1"
api_key_env = "GROQ_API_KEY"

# Tried in order: if the first fails, the next is attempted.
[cascades.congiuntura]
entries = [
    { provider = "groq", model = "openai/gpt-oss-120b" },
    { provider = "llm7", model = "gpt-5.4-mini" },
    # …more fallback entries — see config/llm.toml
]
```

### Environment variables

| Variable | Purpose | Default |
|----------|---------|---------|
| `MONGODB_URL` | MongoDB connection string | `mongodb://localhost:27017` |
| `MONGODB_DATABASE` | Database name | `congiuntura` |
| `AGENT_MONGODB_URL` | Optional read-only connection string for the MCP endpoint (`/mcp`). When set, agent tools use this credential (recommended: the `agent_ro` user — see `scripts/create_agent_ro_user.js`); when unset, `/mcp` falls back to `MONGODB_URL` | — |
| `LLM7_API_KEY` | LLM7 API key (outlines-cascade) | — |
| `GROQ_API_KEY` | Groq API key (outlines-cascade) | — |

For local Docker Compose, put them in a gitignored `.env`:

```env
LLM7_API_KEY=your-llm7-key-here
GROQ_API_KEY=your-groq-key-here
```

### MCP agent endpoint (new in 0.8.0)

The app exposes a **read-only MCP (Model Context Protocol) server** at `/mcp`
(JSON-RPC 2.0, Streamable HTTP) so browser-run agent networks — e.g. the
agentic sibling site [Congiuntura Agent](https://github.com/paluigi-moltis/congiuntura-agent) —
can ground answers in live data. Six tools:

| Tool | Purpose |
|------|---------|
| `search_releases` | Filter processed releases by topic/country/sentiment/publisher/date |
| `get_latest_releases` | Most recent processed releases |
| `sentiment_summary` | Aggregate counts by sentiment/topic/country/publisher |
| `get_upcoming_releases` | NSO statistical releases due within N days (≤14) |
| `get_ff_events` | ForexFactory EUR events with actual/forecast/previous |
| `get_pipeline_status` | Data freshness (last pipeline runs) |

Safety properties: tool args are schema-validated server-side; limits and
look-ahead windows are capped regardless of caller arguments; validation
failures return MCP `isError` results (never throw); CORS is restricted to the
agent subdomain + localhost dev origins. **Set `AGENT_MONGODB_URL` in
production** with a read-only Mongo user so a bug in the MCP layer can never
write to the database:

```bash
# create the read-only user — the compose `mongo` service runs without
# authorization, so no admin login is needed. The script drops and recreates
# the user, so re-running it rotates the password.
AGENT_RO_PASSWORD=$(openssl rand -hex 16) docker exec -i -e AGENT_RO_PASSWORD mongo \
  mongosh --quiet < scripts/create_agent_ro_user.js
# then add to .env and recreate the app (create the user FIRST: the app
# authenticates as agent_ro and fails until the user exists):
# AGENT_MONGODB_URL=mongodb://agent_ro:<pass>@mongo:27017/congiuntura?authSource=congiuntura
```

If your MongoDB enforces authorization, add
`-u <admin> -p <adminpass> --authenticationDatabase admin` to the `mongosh` call.
The other way round matters too: as long as mongod runs **without** `--auth` (the
compose default), the `read` role is recorded but not enforced — any connection
that skips authentication can still write. It only becomes a real guard once
authorization is enabled.

### Serving the agent bundle (optional)

The `agent` Compose profile adds the
[Congiuntura Agent](https://github.com/paluigi-moltis/congiuntura-agent) static
bundle (`paluigi/congiuntura-agent:0.1.3`, multi-arch) as an nginx container to
this stack. It publishes no port: it joins the Docker network your reverse proxy
(Nginx Proxy Manager) already uses to reach the app, and the proxy forwards to
`congiuntura-agent:80`. In `.env`:

```env
COMPOSE_PROFILES=agent
NPM_NETWORK=<name of that existing network>
```

Then `docker compose up -d` starts `mongo`, `app` and `congiuntura-agent`
together. Without the profile the stack is unchanged. Step-by-step runbook
(NPM proxy host, DNS, verification, rollback):
[`deploy/DEPLOY.md`](https://github.com/paluigi-moltis/congiuntura-agent/blob/main/deploy/DEPLOY.md)
in the agent repo.

---

## Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                        congiuntura-live app                          │
│                                                                     │
│  RSS Poll (5 min)              Processing Poll (2 min)              │
│       │                              │                              │
│       ▼                              ▼                              │
│  ┌──────────┐   ┌──────┐   ┌──────────────┐   ┌───────────────┐    │
│  │FeedReader│──▶│Dedup │   │   Scraper    │──▶│   Processor   │    │
│  │(RSS/Atom)│   │(hash)│   │(trafilatura) │   │(outlines-     │    │
│  └──────────┘   └──┬───┘   └──────────────┘   │ cascade)      │    │
│                     │                          └───────┬───────┘    │
│                     ▼                                  ▼            │
│              ┌──────────────┐                  ┌──────────────┐     │
│              │press_releases│                  │processed_    │     │
│              │  (raw)       │                  │releases      │     │
│              └──────────────┘                  └──────────────┘     │
│                     │                                  │            │
│                     ▼                                  ▼            │
│              /raw page                           / (main page)     │
│              (secondary)                         (auto-generated    │
│                                                 filters + cards)   │
└─────────────────────────────────────────────────────────────────────┘
```

### Anti-hallucination design

The LLM generates **only** the fields it can reason about. Link, date, and publisher
metadata are copied verbatim from the raw feed **after** generation.

```
LLMExtraction (what the LLM sees)      ProcessedRelease (stored in MongoDB)
┌──────────────────────────┐           ┌──────────────────────────────────┐
│ topic: Literal[...]      │           │ url_hash, url, title  ← from raw │
│ country: Literal[...]    │    +      │ publisher, published  ← from raw │
│ sentiment: Literal[...]  │           │ processing_model      ← from LLM │
│ summary_en: str          │           │ processed_at          ← timestamp│
│ key_figures: str         │           │ topic, country, ...   ← from LLM │
└──────────────────────────┘           └──────────────────────────────────┘
```

### Auto-generated filter UI

The main page introspects the `LLMExtraction` model fields to build filters:

| Pydantic type | Filter control |
|---------------|----------------|
| `Literal[...]` | `<select>` dropdown |
| `str` | Text search |
| `datetime` | Date range |

Change the model → restart → filters update automatically.

---

## Web Interface

- **`/`** (main) — Processed releases with auto-generated filters and enriched cards
- **`/raw`** (secondary) — Raw feeds with publisher + date range search

The ♻ **Reprocess** button on the main page processes all raw items not yet present
in the processed collection (incremental, never re-processes existing items).

---

## Processing Pipeline

1. **RSS poll** (every 5 min) — fetches feeds, deduplicates, stores in `press_releases`
2. **Scrape** — trafilatura extracts main text from the press release page (fallback: feed summary)
3. **LLM extraction** — outlines-cascade generates structured JSON matching `LLMExtraction`
4. **Assembly** — raw fields (url, date, publisher) are copied to the processed document
5. **Storage** — result stored in `processed_releases` with `processing_model` metadata

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Language | Python 3.12+ |
| Web framework | FastAPI |
| Frontend | HTMX + Pico CSS |
| RSS parsing | feedparser |
| Content scraping | trafilatura |
| LLM extraction | outlines-cascade (Pydantic structured generation) |
| LLM backend | Groq + LLM7 (cloud, OpenAI-compatible) |
| Database | MongoDB (motor async driver) |
| Scheduler | APScheduler |
| Models | Pydantic v2 |
| Dependency management | uv |

---

## Development

### Setup

```bash
uv sync --all-extras
# Export secrets into your shell (or a local .env) — the app reads os.environ
export MONGODB_URL="mongodb://localhost:27017"
export LLM7_API_KEY="your-llm7-key-here"
export GROQ_API_KEY="your-groq-key-here"
```

### Run locally

```bash
uv run uvicorn congiuntura_live.app:app --reload
```

### Run tests

```bash
uv run pytest
```

### Lint and format

```bash
uv run ruff check src/ tests/
uv run black --check src/ tests/
```

---

## Project Structure

```
congiuntura-live/
├── config/
│   ├── app.toml                 # Application settings (polling, processing)
│   ├── feeds.toml               # RSS feed URLs (user-editable)
│   ├── extraction_model.py      # LLMExtraction Pydantic model (user-editable)
│   └── llm.toml                 # outlines-cascade providers + cascades
├── src/congiuntura_live/
│   ├── __init__.py
│   ├── settings.py              # Config loading (TOML + env vars + model loader)
│   ├── models.py                # PressRelease model
│   ├── feed_reader.py           # Async RSS/Atom reader
│   ├── scraper.py               # trafilatura content extraction
│   ├── processor.py             # outlines-cascade pipeline orchestrator
│   ├── repository.py            # Async MongoDB repository (raw + processed)
│   ├── scheduler.py             # FeedPoller + ProcessingPoller (APScheduler)
│   └── app.py                   # FastAPI app + HTMX routes
├── templates/
│   ├── base.html                # Layout with nav (Processed / Raw feeds)
│   ├── index.html               # Main: processed cards + auto-generated filters
│   └── raw.html                 # Secondary: raw feed search
├── tests/
│   ├── conftest.py              # Test fixtures (RSS/Atom samples)
│   ├── test_feed_reader.py      # Feed parsing tests
│   ├── test_dedup.py            # Deduplication tests
│   ├── test_config.py           # Config loading tests
│   ├── test_extraction_model.py # Model loading + introspection tests
│   └── test_scraper.py          # Scraper fallback + live extraction tests
├── .dockerignore                # Excludes .env/.git/.venv from the build context
├── Dockerfile                   # Multi-stage build
├── docker-compose.yml           # Pulls paluigi/congiuntura-live + MongoDB (+ congiuntura-agent, `agent` profile)
├── pyproject.toml
├── PLAN.md
└── README.md
```

---

## License

MIT © Luigi Palumbo

---

## Change Log

- **0.8.0**: Read-only **MCP server** at `/mcp` (JSON-RPC 2.0, Streamable HTTP)
  with six tools (`search_releases`, `get_latest_releases`, `sentiment_summary`,
  `get_upcoming_releases`, `get_ff_events`, `get_pipeline_status`) for
  browser-run agent networks, backed by a dedicated read-only Mongo user via
  `AGENT_MONGODB_URL`. Compose now pins `0.8.0` and gains an optional
  `congiuntura-agent` service behind the `agent` profile (static bundle,
  attached to the existing `NPM_NETWORK`). The bundle image was pinned to
  `0.1.0` at first, then to `0.1.1` (fixes the dashboard's MCP handshake) and
  `0.1.2` (serves the runtime's `.mjs` modules as JavaScript, without which the
  assistant cannot load) and `0.1.3` (renames the product to Congiuntura Agent;
  assistant-first page with a new model settings panel).
- **0.7.0**: Added **DG EcoFin** (European Commission — BCS press releases and
  Flash consumer surveys) as 7th monitored source, attributed to the
  **Euro area**. Geo-area attribution moved from the hardcoded
  `PUBLISHER_COUNTRY` dict to per-agency `country` keys in `config/feeds.toml`
  (required — a new agency cannot be added without declaring its area); the
  home-page country filter is now derived from the config, deduplicated so
  that Eurostat and DG EcoFin share the single "Euro area" choice. Added
  `.badge.dgecofin` (violet). **Deploy note**: `config/` is bind-mounted, so
  update the checkout together with the image (`git pull && docker compose up -d`) —
  a config without `country` keys now fails fast. Existing DG EcoFin records
  need a one-off backfill:
  `db.processed_releases.updateMany({publisher: "dgecofin"}, {$set: {country: "Euro area"}})`.
- **0.6.5**: Eurostat release calendar via working ICS subscription URL.
- **0.6.4**: Fixed processing crash on every successful extraction (NameError on
  the country log line) and on schema-validation failures — outlines-cascade
  returns the raw response text when the LLM output fails validation, which is
  now detected, logged with a diagnostic excerpt, and treated as a per-item
  failure (retried on a later cycle). Upgraded outlines-cascade to 0.1.1 and
  llm-pycascade to 0.2.0 (provider keys still resolved via `api_key_env`;
  the new literal-key setting is not used). Added unit tests for
  `process_one` (happy path, unknown publisher, invalid output, cascade
  error).
- **0.6.3**: Fixed duplicate Country filter when a stale extraction-model
  config (still defining the country field) is mounted over the image —
  model-derived country fields are now always ignored in filter generation.
- **0.6.2**: Country is now fully deterministic — derived from the issuing NSO
  (Istat→Italy, INE→Spain, INSEE→France, Destatis→Germany, CSO→Ireland,
  Eurostat→Euro area) instead of LLM-extracted; the "Other" option is gone and
  the country field was removed from the LLM output schema (fewer tokens, no
  misassignments possible). The home-page country filter is generated from the
  mapping.
- **0.6.1**: New LLM cascade — Meta `muse-spark-1.2-contributor` leads, previous
  groq/llm7 fallbacks retained behind it. Pressing Enter in the home/raw search
  forms now runs the htmx search instead of reloading the page and clearing
  all filters.
- **0.6.0**: Topics are now tags, not mutually exclusive categories — the LLM
  extraction selects all applicable topics (typically 1–3) per release, stored
  as the `topics` array. Home-page topic filter keeps OR semantics (a release
  matches if it has any of the selected tags); cards show one chip per topic.
  Breaking data-model change: reprocess existing releases after upgrading
  (clear `processed_releases` and re-run extraction).
- **0.5.2**: Free-text search on the home page — a search box in the filter bar
  matches case-insensitive text fragments against the English title, English
  summary and key figures of processed releases, combined with the existing
  publisher/topic/country/sentiment/date filters. Calendar UI: right-aligned
  ForexFactory values with full Actual/Forecast/Previous labels, responsive
  wrapping on narrow screens, dropped the impact badge and the machine-readable
  CSO links; raw-feed rows stack as cards on mobile.
- **0.5.1**: Live "last update" indicators on all three pages (home, raw feeds,
  calendar) — `update_status` helper MongoDB collection tracks each pipeline's
  last run (feed poller ~5 min, calendar cron daily 07:00 UTC); `/ws` WebSocket
  endpoint broadcasts status changes to connected clients instantly, with a
  vanilla-JS auto-reconnecting client in the base template. Fixed WebSocket
  handshake 403 by handling `WebSocketDisconnect` explicitly.
- **0.5.0**: English title translations (`title_en`) on processed press releases —
  extracted alongside the other LLM fields for new items, backfilled at startup for
  existing ones (title-only calls, no re-scraping); card UI shows the original title
  with the translation below. New `/calendar` page integrating the nso-calendar
  project: 7 collectors (Eurostat, Istat, INE, Destatis, INSEE, CSO, ForexFactory
  EUR-only), MongoDB collections `nso_releases`/`ff_releases`, daily APScheduler cron
  at 07:00 UTC (was weekly in the standalone project), first-run backfill, optional
  `FF_PROXY_URL`. Migrated from Motor to native PyMongo async (`AsyncMongoClient`).
- **0.4.0**: Added CSO (Ireland) as 6th monitored agency; added `Ireland` to the
  extraction-model `country` choices; added `.badge.cso` (teal `#008080`); fixed footer,
  README clone URL, and user-agent strings (`paluigi-moltis` → `paluigi`).
- **0.3.0**: Secrets now read from environment variables (was `.env` via Pydantic
  `env_file`); Docker Compose injects them via an explicit `environment:` block. Removed
  `.env.example`. Frontend migrated from Datastar/SSE to HTMX. LLM backends switched from
  OpenRouter to Groq + LLM7 (outlines-cascade cascade `congiuntura`). Multi-arch Docker
  image (`paluigi/congiuntura-live`, `linux/amd64` + `linux/arm64`) published to Docker Hub;
  Compose now pulls the image instead of building. Added `.dockerignore` to keep secrets
  and dev artifacts out of the build context.
- **0.2.0** (2025-07-21): LLM processing via outlines-cascade. Structured extraction
  (topic, country, sentiment, EN summary, key figures). Anti-hallucination two-model
  architecture. trafilatura scraping. Auto-generated filter UI. OpenRouter backend.
- **0.1.0** (2025-07-21): Initial release. RSS aggregation from 5 agencies, dedup,
  MongoDB storage, Datastar search UI, Docker Compose deployment.
