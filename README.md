# StudySprint — Smart Study & Revision Tracker

**Live App:** [https://sam26garg-design.github.io/studysprint/](https://sam26garg-design.github.io/studysprint/)  
**Repository:** [https://github.com/sam26garg-design/studysprint](https://github.com/sam26garg-design/studysprint)  
**Track:** IAIB 2026 — StudySprint (Smart Study Planner)

---

## Overview

Students often struggle to see where their study time actually goes, which subjects are being neglected, and which topics have the lowest confidence before exams. **StudySprint** is a fast, distraction-free, browser-based study planner that converts daily study logs into clear visual analytics, rolling 7-day target tracking, and automated revision alerts—with zero sign-up or server setup required.

---

## Key Features

### Core Mandatory Features (F1–F6)
* **F1 — Log Study Sessions & Input Validation:** Log date, subject (preset or custom saved subjects), topic/chapter, duration in minutes (with `25m`, `45m`, `60m`, `90m` quick-fill chips), and a `1–5` confidence rating. Rejects blank fields, zero/negative/excessive durations, and future or invalid calendar dates with clear error feedback.
* **F2 — Persistent Saved History:** Displays all logged sessions newest-first with Gmail-style pagination (10 records per page). All sessions, goals, custom subjects, and exams persist locally in the browser (`localStorage`) across refreshes and restarts without requiring an account.
* **F3 — Instant Edit & Delete:** Edit any logged session via an inline modal or delete records in one click. Dashboard totals, progress bars, charts, weakest-subject analysis, and smart alerts recalculate immediately.
* **F4 — Multi-Criteria Filter & Search:** Filter study history by subject, custom start/end date range, or live keyword search across subjects and topics.
* **F5 — Weekly Goal & Interactive Dashboard:** Configurable overall weekly study target (in hours) with a live progress ring, progress bar, rolling 7-day total duration (`Xh Ym` format), weakest-subject detection (lowest average confidence), and an interactive **Study Time per Subject** bar chart (toggleable between *Last 7 Days* and *All Time*).
* **F6 — Dynamic Smart Alerts:** Real-time alerts that update automatically as underlying logs change:
  * **Inactivity Detection:** Flags any subject not studied for `3+` days (e.g., *"You haven't studied Science for 4 days. Time to revise it!"*) and clears immediately once a recent session is logged.
  * **Weekly Goal Pacing:** Calculates exact remaining time needed in the rolling 7-day window to hit the weekly target.
  * **Low-Confidence & Exam-Urgency Alerts:** Highlights subjects with low average confidence (`≤ 2.5/5`) or upcoming exams within 7 days that haven't been revised recently.

### Additional Enhancements
* **Subject-Linked Exam Countdown:** Add upcoming exam dates linked to specific subjects, view live days-remaining badges, and receive automated pre-exam revision alerts.
* **Individual Subject Weekly Targets:** Set per-subject weekly hour goals with dedicated progress bars and shortfall reminders.
* **Persistent Custom Subject Manager:** Add new custom subjects on the fly or remove unused subjects anytime.
* **One-Click Demo Data & Safe Reset:** Pre-loads realistic relative sample data on first visit (anchored to the current date) plus controls to reload demo data or safely clear all records.

---

## Screenshots

### Desktop View
| Alerts & Dashboard KPIs | Log Form & Chart |
| :---: | :---: |
| ![Desktop 1](screenshots/Dashboard_Desktop1.png.png) | ![Desktop 2](screenshots/Dashboard_Desktop2.png.png) |
| **Exams & Subject Targets** | **Paginated History & Filters** |
| ![Desktop 3](screenshots/Dashboard_Desktop3.png.png) | ![Desktop 4](screenshots/Dashboard_Desktop4.png.png) |

### Mobile View
| Screen 1 | Screen 2 | Screen 3 | Screen 4 |
| :---: | :---: | :---: | :---: |
| ![Mobile 1](screenshots/Mobile_Dashboard1.png.png) | ![Mobile 2](screenshots/Mobile_Dashboard2.png.png) | ![Mobile 3](screenshots/Mobile_Dashboard3.png.png) | ![Mobile 4](screenshots/Mobile_Dashboard4.png.png) |
| **Screen 5** | **Screen 6** | **Screen 7** | **Screen 8** |
| ![Mobile 5](screenshots/Mobile_Dashboard5.png.png) | ![Mobile 6](screenshots/Mobile_Dashboard6.png.png) | ![Mobile 7](screenshots/Mobile_Dashboard7.png.png) | ![Mobile 8](screenshots/Mobile_Dashboard8.png.png) |


## Tools, Libraries & AI Disclosure

In accordance with the IAIB 2026 submission guidelines, all tools and libraries used to build this project are listed below:

* **Google Gemini (AI Assistant):** Used for architecture planning, QA edge-case testing simulations, UI/UX refinement, code generation, and documentation drafting.
* **HTML5 & Vanilla JavaScript (ES6+):** Core application logic, date/window calculations, form validation, pagination, and `localStorage` state persistence.
* **Tailwind CSS (via CDN):** Responsive utility-first styling for both desktop and small mobile screens.
* **Chart.js (via CDN):** Interactive bar chart visualization for subject-wise study time.
* **Google Fonts (`Plus Jakarta Sans`):** Clean, legible typography with tabular numerals.
* **GitHub & GitHub Pages:** Public source code hosting and static live deployment.

---

## How to Run Locally

No build tools, package managers, or backend servers are required:

1. Clone or download this repository:
   ```bash
   git clone [https://github.com/sam26garg-design/studysprint.git](https://github.com/sam26garg-design/studysprint.git)
