# DueRadar

**An offline student planner for assignments, exams, attendance and study.**

DueRadar is a single-file web app (`DueRadar.html`) built for students at CHRIST (Deemed to be University), Pune Lavasa Campus. It keeps deadlines, exam dates, notes, quizzes and focus sessions in one place, works without an internet connection, and stores everything on your own device.

> No server, no build step, no dependencies. Download one file and open it in a browser.

---

## Features

### Planning
- **Overview**: your week at a glance, with a day-by-day view of what is due.
- **Deadlines**: add, edit and track assignments by subject and status.
- **Exam timetable**: keep exam dates, venues and revision links together.
- **Assignment checklist**: tick to complete, untick to reopen.
- **Calendar**: deadlines, recurring classes and study blocks by date.
- **Study plan**: reserve preparation time before work is due.

### Studying
- **Subject notes**: course guides, worked examples, personal notes and flashcards.
- **Quizzes**: authored practice questions for seven subjects (Web, Computer Systems, Maths for Computing, English, C, Data Science, Calculus) plus a Quick Mix.
- **Practice hub**: spaced-repetition flashcards, a mistake bank, notes and printable worksheets.
- **Practice lab**: interactive explorers you can change and watch react:
  search trace, sorting trace, 2D arrays, bit converter, logic gates, K-map, Flexbox, data cleaning and the mean value theorem.
- **Focus**: timed study blocks and short independent sessions.
- **Study assistant**: ask about your DueRadar records and built-in study notes, offline.

### Workspace
- **Sustainable Development Goals**: coursework can be tagged to SDG 4, 10 and 13.
- **Insights**: a summary of the work you have recorded across the semester.
- **Settings**: theme (light, dark or system), text size, density, colour palettes (seven presets plus a custom palette), subject management and JSON backup/restore.
- **Help**: a demo walkthrough and keyboard shortcuts.

### Extras
- Export deadlines to **CSV** or **ICS** (calendar apps), and print-friendly pages.
- Separate **Semester** and **Personal** workspaces, each with its own data.
- Accessible by design: keyboard navigation, skip link, visible focus, reduced-motion support.
- Global search with `Ctrl K` / `⌘ K`.

---

## Getting started

1. Download or clone this repository.
2. Open `DueRadar.html` in a modern browser (Chrome, Edge, Firefox or Safari).
3. On the login screen, **sign in**, **create an account**, or choose **Continue as guest**.
4. Open **Help → Show demo walkthrough** for a guided tour of the demo week.

```bash
git clone https://github.com/<your-username>/DueRadar.git
cd DueRadar
# then just open DueRadar.html in your browser
```

---

## Login options

| Option | What it does |
| --- | --- |
| **Sign in** | Use your registration number (5-20 letters, digits, `/` or `-`, with at least one digit) and password. |
| **Create account** | Register a new account (password of at least 6 characters). |
| **Continue as guest** | Skip the account and go straight to the app. Practice progress and notes are kept on this device under a shared guest profile. |

Use **Sign out** (or **Exit guest**) in the top bar to return to the login screen.

> **Note:** Accounts live only in your browser, and passwords are stored hashed (SHA-256 with a per-account salt). This is a convenience login to separate practice data on a shared device, **not secure authentication**. Do not reuse a real password.

---

## Your data and privacy

- Everything is stored in your browser's `localStorage`. Nothing is sent to a server.
- Clearing site data or switching browsers/devices means your data will not follow you.
- Use **Settings → Export backup** (JSON) to save your work, and import it to restore.
- Moving or renaming the HTML file can change where the browser looks for saved data, so export a backup first. The in-app **Help** page explains the safe way to migrate.

---

## Keyboard shortcuts

| Keys | Action |
| --- | --- |
| `Ctrl K` / `⌘ K` | Find anything |
| `↑` `↓` `Enter` | Move through and open search results |
| `Esc` | Close a dialog |
| `Space` | Reveal a focused flashcard |
| `1`-`4`, `←`, `→`, `F` | Answer, move between and flag questions in a quiz |

---

## Tech stack

- Plain HTML, CSS and vanilla JavaScript in a single file
- Web Storage (`localStorage`) for persistence
- Web Crypto API for password hashing
- No frameworks, no package manager, no network requests

---

## Project structure

```
DueRadar/
├── DueRadar.html   # the entire application
└── README.md
```

---

## Contributing

Issues and pull requests are welcome. Because the app is one file, please keep changes self-contained and test in at least one Chromium and one non-Chromium browser.

1. Fork the repo
2. Create a branch: `git checkout -b feature/my-change`
3. Commit and push your changes
4. Open a pull request

---

## License

Add a license of your choice (for example MIT) as a `LICENSE` file before publishing.
