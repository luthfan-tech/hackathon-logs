# 01 — Neural Storm: AdaptLearn

## Event Details

- **Event:** Neural Storm
- **Organizer:** Jawaharlal Nehru Technological University (JNTUH), Hyderabad (via Unstop)
- **Participant:** Lutfan Mohammed Asif — Dr. T. Thimmaiah Institute of Technology (DTTIT), Karnataka
- **Team:** BeyondBarriers
- **Project Repository:** [https://github.com/luthfan-tech/Adaptlearn](https://github.com/luthfan-tech/Adaptlearn)
- **Live Link (from project README):** [https://adaptlearn-1mcc.onrender.com](https://adaptlearn-1mcc.onrender.com)

---

## What Was Built

**AdaptLearn** is an adaptive reading and learning prototype built for Track `HI-03` (*Adaptive Learning for Students with Disabilities*), designed to adjust content format rather than forcing every learner into one interface.

- **Adaptive Presentation Modes (`DISPLAY_MODES`):** `plain_text`, `open_dyslexic`, `audio`, and `simplified_text`.
- **Contextual Bandit Format Selector (`_pick_display_mode`):** Uses an epsilon-greedy multi-armed bandit per disability profile (`dyslexia`, `adhd`) driven by learner helpfulness feedback (`/api/format/choose`, `/api/format/feedback`).
- **Bayesian Knowledge Tracing (`_recalc_mastery`):** Tracks skill mastery across `short_vowels`, `sight_words`, and `comprehension` over 5 built-in curriculum modules (`Phonics`, `Daily Life`, `Money Math`, `Shopping`, `Travel`).
- **Accessibility Features:** Read-aloud text-to-speech and spoken-answer dictation via the browser Web Speech API, pop-up word definitions, simplified passage view, and `localStorage` completion tracking.

---

## Tech Stack

- **Backend:** Python, FastAPI, Uvicorn, Pydantic
- **Frontend:** HTML5, CSS3, Vanilla JavaScript (`static/js/*.js`), Web Speech API, browser `localStorage`

---

## Notes & Limitations

- Backend learner state (`mastery`, `bandit`, `history`) is held in process memory in `main.py` alongside `localStorage` on the frontend rather than a persistent database.
- Curriculum passages and comprehension questions are built into `CURRICULUM` inside `main.py`.

---

## Certificate

- **Type:** Certificate of Participation (Unstop / JNTUH Hyderabad — Team BeyondBarriers)
- `TODO: Add certificate image or PDF link if storing certificates in this repo.`
