# StudySprint — Smart Study Planner

**Problem Statement:** BUILD - Education (IAIB 2026)

Students often do not know where their study time goes, which subjects receive the least attention, or which subjects need more revision. **StudySprint** is a simple, responsive, browser-based personal study tracker that turns daily study logs into clear visual feedback, progress tracking, and smart reminders—with zero login or backend required.

---

## Live Demo & Video Walkthrough

* **Live App:** `[Paste your GitHub Pages / Netlify / Vercel live URL here]`
* **Explanation Video (2–3 min):** `[Paste your Unlisted YouTube or Google Drive link here]`

*(No login or sign-up is required. Anyone with the live link can open and use the app immediately.)*

---

## AI Tools, Libraries & Technologies Used

| Category | Tool / Library | How It Was Used |
| :--- | :--- | :--- |
| **AI Tool** | **Gemini (Google AI)** | Used to design the structure, generate the single-file `index.html` app code, verify requirements, and write this `README.md`. |
| **CSS Framework** | **Tailwind CSS (via CDN)** | Used for responsive, mobile-friendly styling on both laptop and phone screens. |
| **Charting Library** | **Chart.js (via CDN)** | Used to render the interactive Bar and Doughnut charts showing study time per subject. |
| **Core Web Tech** | **HTML5, CSS3, Vanilla JavaScript (ES6+)** | Used for forms, validation, calculations, filtering, smart alerts, and browser `localStorage` persistence. |
| **Hosting** | **GitHub / GitHub Pages** *(or update if using Netlify/Vercel)* | Hosts the public repository and live browser app link. |

---

## Key Features

### Six Mandatory Features (F1–F6)
* **F1 — Add an Entry (with Validation):** Log study sessions with **Date**, **Subject** (or custom subject), optional **Topic/Notes**, **Minutes studied**, and **Confidence rating (1–5)**. Validates required fields and rejects blank inputs, negative/zero minutes, values over 1440 minutes, and impossible or future dates.
* **F2 — Saved History (`localStorage`):** Displays all saved records sorted newest first. Data persists in the browser across refreshes and restarts—no account or server required.
* **F3 — Edit & Delete:** Edit any existing record in place or delete it via a confirmation modal. Dashboard totals, charts, progress bars, and smart alerts update immediately.
* **F4 — Filter & Search:** Search records live by subject or topic, filter by subject category, or filter by date range (`All Time`, `Last 7 Days`, `Last 30 Days`, or custom From/To dates).
* **F5 — Goal & Dashboard:** Set an editable weekly study-hours goal (default: 10 hrs). Shows:
  * Total hours studied in the **last 7 days** (today + the 6 preceding days)
  * **Study time per subject** interactive chart (Bar / Doughnut toggle)
  * **Weakest subject** based on the lowest recorded confidence rating
  * **Progress bar** toward the weekly study-hours target
* **F6 — Smart Alerts:** Dynamic alerts that update immediately whenever data changes, including:
  * **Inactivity Reminder (Date-based):** e.g., *"You haven’t studied Science for 3 days. Time to revise it!"* (clears automatically once a recent Science session is logged)
  * **Weekly Goal Shortfall:** e.g., *"You’re 7 hours short of this week’s target."* (switches to a completion message once met)
  * **Low-Confidence Warning:** Highlights subjects needing extra revision

### Bonus Features
* **Focus Timer (Pomodoro):** Collapsible 25/5 focus timer with a one-click **Log Session** button that pre-fills the study entry form.
* **Exam Countdown:** Persistent countdown tracker for upcoming exams.
* **Mobile-First Responsive Design:** Renders as a clean data table on laptops/desktops and stacked cards on phones.

---

## Screenshots

| Desktop Dashboard | Mobile View |
| :---: | :---: |
| `![Desktop Screenshot](./screenshots/desktop.png)` | `![Mobile Screenshot](./screenshots/mobile.png)` |

*(Replace these paths with your actual screenshot files, or delete this section if you do not add screenshots.)*

---

## How to Run Locally

1. Download or clone this repository.
2. Open the project folder and double-click `index.html` to launch it in any modern web browser (Chrome, Edge, Safari, Firefox).
3. No installation, build step, server, or API keys are required.

---

## Data Privacy & Security

* Uses **fictional sample data only**—no real personal information is stored or required.
* All data is stored locally in the user's browser via `localStorage`.
* Contains **no passwords, API keys, or secrets**.
