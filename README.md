# Marketing Agent Roadmap 2026

Practice repo for a 2026 marketing-agent engineering roadmap. I am working through it with Grok as teacher, and applying the exercises to bilingual (English/Spanish) marketing for a research-use peptide store.

This is a learning repo, not a production marketing system. Several scripts are short phase exercises. Some still print a fixed campaign sketch after a web search, rather than running a full agent loop.

## What is in the repo

- `MY_ROADMAP.md` — the phase plan (0 through 5)
- `phase-0-my-notes.md` and `phase0-bilingual.md` — Phase 0 notes
- `marketing_brief_agent.py` and `marketing_brief_agent_v2.py` — Phase 1 trend search with Tavily, then printed campaign ideas
- `phase2_competitor_spy.py` and `phase2_spy_v2.py` — Phase 2 competitor web search
- `phase3_mini_harness.py` — Phase 3 starter that writes a plan file
- `phase4_eval.py` — Phase 4 starter that prints a scored example
- `paco_campaign_generator.py` and `paco_production_agent.py` — Phase 5 style sketches for bilingual campaigns

## Stack

Python 3, `python-dotenv`, and the Tavily search API.

## Status

Phases 0–5 have starter files in the repo. The later production-style scripts are still sketches. A committed `venv/` directory is on `main` and should be ignored; create your own virtualenv.

## How to run

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install python-dotenv tavily-python
# create a .env file with the variable name below
python marketing_brief_agent_v2.py
```

Environment variable names:

- `TAVILY_API_KEY` — required by the Phase 1 and Phase 2 search scripts

`test_agent.py`, `phase3_mini_harness.py`, `phase4_eval.py`, and `paco_production_agent.py` do not call the API.
