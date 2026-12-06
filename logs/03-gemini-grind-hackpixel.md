# 03 — { HACKDAY } Gemini Grind — Chennai: HACKPIXEL

## Event Details

- **Event:** `{ HACKDAY }` — Gemini Grind — Chennai (24-Hour Online Hackathon)
- **Dates:** November 14–15, 2026
- **Organizer / Partners:** TrishulX Community (Pranshu Chourasia) • MLH / Google / Gemini
- **Certificate ID:** `TX-GG26-026`
- **Project Shipped:** `HACKPIXEL`
- **Project Repository:** [https://github.com/luthfan-tech/hackpixel](https://github.com/luthfan-tech/hackpixel)

---

## What Was Built

**HACKPIXEL** is a hackathon idea-scoping, scoring, and ranking assistant built inside a 24-hour build window to help teams scope realistic projects based on time limit, team size, skill level, and stack.

- **Idea Generation & Scoring Backend (`app/` & `api/`):** Exposes `POST /api/ideas`, `GET /api/status`, and `GET /health` via FastAPI (plus Vercel serverless entrypoints under `api/`), evaluating 10 generated project ideas across a 5-dimension rubric (`scoring.py`), checking for repository duplicates (`duplicates.py`), and supporting mock mode via `USE_MOCK_LLM` (`llm_client.py`, `mock_data.py`).
- **3D Web Frontend (`frontend/`):** React 19 + Vite + Tailwind CSS v4 interface featuring a Three.js interactive laptop hero, architecture presets, ranked idea cards, and Markdown export.
- **Pitch Deck:** Includes `Hackpixel_Pitch_Deck.pptx`.

---

## Tech Stack

- **Backend:** Python, FastAPI, Uvicorn, Pydantic, `httpx`, `python-dotenv`, `pytest`
- **Frontend:** React 19, Vite, TypeScript, Tailwind CSS v4, Three.js, Framer Motion, Lucide React
- **AI / Deployment:** Gemini API (configurable via `GEMINI_API_KEY` / `LLM_MODEL`), Vercel (`vercel.json`)

---

## Notes & Limitations

- Relies on `GEMINI_API_KEY` for live generation (falls back to mock responses when `USE_MOCK_LLM` is enabled).

---

## Certificate

- **Type:** Certificate of Participation ({ HACKDAY } / Gemini Grind — Chennai, ID: `TX-GG26-026`, 15 Nov 2026)
- `TODO: Add certificate image or PDF link if storing certificates in this repo.`
