# Mind the Gap 🧠

> An interactive web app for learning six cognitive biases in UX design — featuring guided lessons, practice scenarios, and a scored quiz.

**Course:** COMS 4170 — UI Design · Columbia University  
**Team:** Sirui Zhang (sz3403@columbia.edu) · Chenyiwei Fu (cf3074@columbia.edu)

---

## What It Does

Mind the Gap teaches users to recognize six cognitive biases that commonly appear in UX design. Each bias follows a three-step interactive lesson flow:

1. **See It** — Read a real-world UX scenario and spot what's wrong
2. **Name It** — Learn the definition, mechanism, and UX consequence
3. **Practice** — Apply the concept to a new scenario with immediate feedback

After completing all six lessons, users take a six-question quiz and receive a scored results page with a per-question review.

---

## The Six Biases Covered

| # | Bias | Core Idea |
|---|------|-----------|
| 1 | **Confirmation Bias** | We seek information that confirms what we already believe |
| 2 | **False Consensus Bias** | We assume others think and behave like us |
| 3 | **Primacy Bias** | First impressions disproportionately shape overall perception |
| 4 | **Recency Bias** | The last experience dominates memory and judgment |
| 5 | **Implicit Bias** | Unconscious assumptions get encoded into systems and designs |
| 6 | **Sunk Cost Fallacy** | Past investment drives future decisions, even irrationally |

---

## Tech Stack

- **Backend:** Python · Flask · Server-side sessions
- **Frontend:** HTML · CSS · Vanilla JS · Jinja2 templates
- **Data:** All content stored as structured Python dicts in `app.py` — no hard-coded HTML content

---

## Project Structure

```
mind-the-gap-ux/
├── app.py                  # Flask app — routes, data, session storage
├── requirements.txt
└── templates/
    ├── home.html           # Landing page with start button
    ├── learn.html          # Lesson page (See It → Name It → Practice)
    ├── quiz.html           # Quiz question page
    └── results.html        # Score + per-question review
```

---

## Routes

| Route | Method | Description |
|-------|--------|-------------|
| `/` | GET | Home page |
| `/start` | POST | Initializes session, redirects to first lesson |
| `/learn/<n>` | GET | Lesson page for bias #n (1–6) |
| `/learn/<n>/leave` | POST | Records timestamp when user leaves a lesson |
| `/quiz/<n>` | GET | Quiz question #n (1–6) |
| `/quiz/<n>/answer` | POST | Records answer, returns correctness + explanation |
| `/results` | GET | Final score and question review |
| `/api/session-data` | GET | Debug endpoint — view all stored session data |

---

## What Gets Stored (Backend Data)

Every user session tracks:

```json
{
  "started_at": "2024-11-01T14:32:00",
  "learn_log": {
    "1": { "bias": "Confirmation Bias", "entered_at": "...", "left_at": "..." },
    "2": { "bias": "False Consensus Bias", "entered_at": "..." }
  },
  "quiz_answers": {
    "1": { "selected": 1, "correct": true, "answered_at": "..." },
    "2": { "selected": 0, "correct": false, "answered_at": "..." }
  }
}
```

---

## How to Run

**1. Clone the repo**
```bash
git clone https://github.com/YOUR_USERNAME/mind-the-gap-ux.git
cd mind-the-gap-ux
```

**2. Install dependencies**
```bash
pip install -r requirements.txt
```

**3. Run the app**
```bash
python app.py
```

**4. Open in browser**
```
http://localhost:5000
```

---

## Screenshots

> *(Add screenshots of the home page, a lesson page, the quiz, and the results page here)*

---

## Acknowledgments

Built as part of the COMS 4170 UI Design course at Columbia University, Fall 2024.  
Prototype designed in Figma. Lesson content and scenarios written by the team.
