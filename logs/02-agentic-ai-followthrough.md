# 02 — Agentic AI Hackathon '26: FollowThrough

## Event Details

- **Event:** Agentic AI Hackathon '26
- **Organizer:** Product Space
- **Participant:** Lutfan Mohammed Asif
- **Date of Issue:** November 24, 2026
- **Certificate ID:** `PSCERT-E100188G170233`
- **Project Repository:** [https://github.com/luthfan-tech/FollowThrough](https://github.com/luthfan-tech/FollowThrough)

---

## What Was Built

**FollowThrough** is a human-in-the-loop meeting-to-execution agent built around a multi-step agent pipeline (`src/lib/agent/`) in Next.js App Router:

- **Transcript Ingestion & Speaker Attribution (`speakerAttribution.ts`):** Parses multi-speaker meeting transcripts (or uploaded `.txt`/`.md` files) and assigns speaking turns.
- **Structured Extraction (`extractor.ts`):** Extracts decisions, action items, owners, and deadlines via `@google/generative-ai` (Gemini), falling back to deterministic extraction when no working API key is configured.
- **Organizational Memory & Conflict Radar (`memory.ts`, `conflictRadar.ts`):** Cross-checks new proposals against persisted decisions in `data/database.json` to flag policy contradictions, deadline slips, missing owners, `<24h` turnarounds, duplicate tasks, and assignee overload.
- **Execution Scoring & Confirmation Gate (`executionScorer.ts`, `orchestrator.ts`):** Computes a `0–100` execution score and holds actions in a manual review screen (`PROPOSED` → `APPROVED` / `REJECTED`) before dispatching to the task board (`/tasks`), reminders (`/api/reminders`), and weekly digests (`/digest`).

---

## Tech Stack

- **Framework:** Next.js 14 (App Router), React 18, TypeScript
- **Styling & UI:** Tailwind CSS, Lucide Icons, `clsx`, `tailwind-merge`
- **AI & Persistence:** `@google/generative-ai`, local JSON store (`data/database.json`)

---

## Notes & Limitations

- Processes pasted or uploaded text transcripts (no direct audio recording/Whisper transcription inside the app).
- External integrations output structured payloads rather than pushing directly to live Jira/Linear/Notion workspaces without configured webhooks.

---

## Certificate

- **Type:** Certificate of Participation (Product Space — Certificate ID: `PSCERT-E100188G170233`, issued Nov 24, 2026)
- `TODO: Add certificate image or PDF link if storing certificates in this repo.`
