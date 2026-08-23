# Getting Started

Everything below runs against the bundled **synthetic** corpus — five interview
transcripts, four policy excerpts, a gap assessment, and four loan files. No
real data required, and nothing real is exposed.

---

## Run it

```bash
git clone https://github.com/MarioLazo/aria-compliance.git
cd aria-compliance

cp .env.example .env          # add GEMINI_API_KEY (primary)
                              # ANTHROPIC_API_KEY is optional — fallback only

make up                       # Qdrant, Postgres, the app, the dashboard, Kestra

docker compose exec app python ingestion/download_model.py
docker compose exec app python -m ingestion.ingest
```

| What | Where |
|---|---|
| The app | http://localhost:8501 |
| Monitoring dashboard | http://localhost:8502 |
| Ingestion pipeline (Kestra) | http://localhost:8080 |

**Port conflicts** are the most common first failure — the stack binds 5432,
6333, 8080, 8501 and 8502. If something already holds one of those, add a
`docker-compose.override.yml` with different host ports rather than editing the
committed compose file.

---

## Try it

Paste these in, one per mode:

| Mode | Query |
|---|---|
| 💬 Chat | *What encryption do we use for data in transit to the website?* |
| 📌 Evidence | *evidence our incident response plan is tested annually* |
| 📋 Briefing | *SOC 2 readiness status for the audit committee* |
| 🏦 Underwriting | *Review the Riverside Construction loan file for documentation completeness* |

Watch for the line under each answer: **✅ Citations verified** means every
source named was genuinely retrieved. Expand **🔎 Retrieved sources** to see
exactly what the model was given, and how strongly each passage matched.

---

## Run the tests

No API key, no database, no model download — every collaborator is faked:

```bash
pip install pytest pandas streamlit "psycopg[binary]"
pytest tests/ -q          # 247 tests, about two seconds
```

---

## Point it at your own corpus

1. Drop markdown documents into `data/real/` — **git-ignored by design**, so
   they cannot be committed by accident.
2. Set `TRANSCRIPTS_DIR=/data/real` in `.env`.
3. Re-run the ingest command above.

Two things to know before you do:

- **Briefing mode's deadline check needs structured data.** Point
  `DEADLINE_ITEMS_PATH` at your own file, or leave it unset — with nothing to
  check against, the check passes rather than inventing a verdict.
- **There is no PII screening yet.** Your documents go to a model provider as
  written. See [What It Does Not Do](What-It-Does-Not-Do).

---

## Understand what it did

The dashboard is not decoration. **Chart 7, Assurance outcomes**, is the one to
watch: it splits answers into verified first try, verified only after an
escalation, and served unverified.

A rising share of escalations is a **retrieval or prompt problem showing up as a
model bill** — the system is paying twice to get answers it should get once.
