#  Marigold

*A little notebook that grows with you.*

Marigold is a single-page, offline-friendly productivity app that combines **notes**, a **checklist**, and a **real-time Pomodoro focus timer** — wrapped in a soft, whimsical, eyes-soothing design. Every task you finish and every focus session you complete plants something new in your little garden at the bottom of the page.

No build tools, no backend, no dependencies to install — it's a single HTML file you can open directly in a browser.

---

##  Features

###  Notes
- Quickly jot down anything — title + body
- Edit or delete any note with one click
- Search notes instantly by title or content
- Cards sit at gentle, hand-placed angles for a personal, paper-like feel

###  Checklist
- Add tasks you need to do right away
- Mark them done / undone with an animated checkbox
- Filter by **All**, **To do**, or **Done**
- Live count of how many tasks are complete

###  Focus Timer (Pomodoro)
- Real-time countdown ring — accurate even if you switch tabs or minimize the window
- Start, Pause, Resume, Reset, and Skip controls
- Customizable focus / short break / long break durations
- Automatically cycles into a long break every 4 focus sessions
- Gentle two-tone chime when a session ends
- Live countdown shown in the browser tab title

###  The Garden
The signature touch that ties everything together — a little garden strip that grows over time:
- Every completed checklist item plants a **flower**
- Every completed focus session grows a **leaf**
- Garden layout is stable across reloads (no random reshuffling)

###  Persistence
All data — notes, tasks, timer settings, and garden progress — is saved automatically to your browser's `localStorage`. Close the tab, come back later, and everything is exactly as you left it.

---

##  Getting started

No installation required.

1. Download `index.html` from this repository.
2. Open it in any modern browser (Chrome, Firefox, Safari, Edge).
3. Start taking notes, checking things off, and focusing.

To host it online (e.g. GitHub Pages, Netlify, Vercel), just deploy the single `index.html` file — no build step needed.

### Run locally with GitHub Pages
1. Push this repo to GitHub.
2. Go to **Settings → Pages**.
3. Set the source branch to `main` (root folder).
4. Your app will be live at `https://<your-username>.github.io/<repo-name>/`.

---

##  Design

Marigold uses a warm, cream-and-sage palette meant to be easy on the eyes for long focus sessions, with a touch of whimsy in the hand-drawn garden doodles and gently tilted note cards.

| Role | Color |
|---|---|
| Background | `#FBF6EC` (cream) |
| Sage (Notes) | `#8CAF8A` |
| Rose (Checklist) | `#E7A6A1` |
| Lavender (Focus Timer) | `#B79FCB` |
| Butter (accents) | `#F3CE7E` |

Typography pairs **Fraunces** (a warm, characterful serif for headings) with **Quicksand** (a soft, rounded sans-serif for body text) and **JetBrains Mono** for the timer digits.

---

##  Tech stack

- Plain **HTML, CSS, and vanilla JavaScript** — no frameworks, no build tools
- Browser `localStorage` for persistence
- Web Audio API for the timer's completion chime
- Google Fonts (Fraunces, Quicksand, JetBrains Mono)

---

##  Known limitations

- Data is stored per-browser and does **not** sync across devices — it's local to whichever browser/device you use it on.
- Clearing your browser's site data will erase your notes, tasks, and garden progress.
- No accounts or cloud backup (by design — everything stays on your device).

---

##  License

Feel free to use, modify, and share this project. Add your preferred license here (e.g. MIT) if you plan to publish it publicly.

---

*Made for anyone who wants their to-do list and their focus timer to feel a little more like a garden and a little less like a spreadsheet.*
