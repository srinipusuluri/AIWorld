# AI Virtual University: Learning Portal

A single-page learning portal for AI, LLMs, agents, robotics, quantum computing and responsible AI. Everything is in one HTML file: the logo, styles, scripts and course data are all embedded, and nothing is loaded from external libraries or CDNs. It runs on GitHub Pages or from any static host as it is.

> Independent virtual learning programs. **Not an accredited degree.** Certificates recognise completion of portal activities only.

---

## Quick start

**Run locally:** open `index.html` in any modern browser.

**Publish on GitHub Pages:**
1. Push `index.html` (and this README) to a repository.
2. Go to **Settings → Pages → Build and deployment**, and set the source to `Deploy from a branch`, branch `main`, folder `/ (root)`.
3. Open `https://<your-username>.github.io/<repo-name>/`.

## Access flow

1. **Register:** enter your full name and email, choose a program of interest, and tick the acknowledgement.
2. **Get your code:** the access code **`2027`** is shown on screen. No email is sent.
3. **Enter the code:** only `2027` unlocks the full portal.

The session is saved in the browser. **Sign out** returns you to the code-entry step.

To change the code, edit `const ACCESS_CODE="2027";` in `index.html`.

> ⚠️ The code check runs in the browser, and the code is visible in the page source. It keeps casual visitors out, but it is not real authentication.

## Features

| Area | What it includes |
|---|---|
| **Home** | Progress stats, a "Continue learning" card, the learning journey, featured tracks and a glossary |
| **Programs** | 12 multi-course programs with search and level filters, plus a career role map |
| **Classroom** | Each program's courses and lessons: summary, practice task, mark-complete checkbox, progress bar, reading list and capstone rubric |
| **Library** | Every book, paper, course and official doc used across the programs, filterable by program and type |
| **Exams** | A 5-question exam per program with explanations. 4/5 is a pass, and the best score is kept |
| **Certificates** | Enter **"Your exam answer code"** (any number) to download a landscape **PDF certificate** with name, program, code, certificate ID and date |
| **Faculty** | Senior Faculty profiles with links to LinkedIn |
| **Admissions & FAQ** | The planned January 2027 cohort timeline, how admission works, and an FAQ |
| **Themes** | Light, Dark, Ocean and Sunset, chosen from the dots in the top bar. Your choice is remembered |
| **Footer** | Link columns, a newsletter sign-up (stored locally) and a privacy note |

### Programs

| # | Program | Level |
|---|---|---|
| 1 | AI & Mathematics Foundations | Foundation |
| 2 | Machine Learning | Foundation |
| 3 | Neural Networks & Deep Learning | Intermediate |
| 4 | Generative AI & LLMs | Intermediate |
| 5 | AI Agents & Multi-Agent Systems | Advanced |
| 6 | LLM Building, Fine-Tuning & Serving | Advanced |
| 7 | Robotics & Intelligent Automation | Specialization |
| 8 | Quantum Computing & Quantum AI | Specialization |
| 9 | AI Governance, Ethics & Safety | Specialization |
| 10 | AI Cloud Platforms & MLOps | Intermediate |
| 11 | AI Product Owner & Solution Design | Specialization |
| 12 | AI Solution Architecture | Advanced |

In total there are 66 courses and 198 lessons.

## Faculty

| Name | Role | Profile |
|---|---|---|
| Srinivasa Pusuluri | Senior Faculty | [LinkedIn](https://www.linkedin.com/in/pusulurisrinivasa/) |
| Geeta Pusuluri | Senior Faculty | [LinkedIn](https://www.linkedin.com/in/geeta-pusuluri-80a84516/) |

## Editing content

All content is held in JavaScript arrays inside `index.html`:

- **`programs`** has one entry per program:
  - `courses: [{ n: "Course name", s: [["Lesson title", "Lesson summary"], …] }]`
  - `res: [[type, title, author, url, isFree]]`, where `type` is `book`, `paper`, `course` or `docs`
  - `quiz: [[question, [options…], correctIndex, explanation]]`
  - `project` is the capstone description
- **`faculty`** holds each person's name, title and LinkedIn URL.
- **`glossary`** holds `[term, definition]` pairs.

Theme colours are CSS variables in the `[data-theme="…"]` blocks at the top of the `<style>` section.

## Data & privacy

- There is no server or backend. Registration details, progress, exam scores, certificates and the theme choice are all stored in the browser's `localStorage` under keys that start with `aivu-`.
- Clearing site data resets everything. Progress does not move between devices.
- On GitHub Pages, every `<username>.github.io` project shares one origin, so other pages on that origin can read this site's `localStorage`. Use a custom domain if that matters to you.

## Certificate PDF notes

- The PDF is generated in the browser by a small built-in PDF writer. It uses the standard Helvetica and Times fonts and embeds the logo.
- It supports Latin characters, including accents (é, ñ, ü). Names in other scripts, such as Devanagari or CJK, can't be drawn with the standard PDF fonts. For those, use **Print / Save as PDF** on the on-screen certificate preview.

## Browser support

The portal works in current Chrome, Edge, Firefox and Safari, on desktop and mobile.

## License

Add your preferred license here, for example MIT for the code and CC BY 4.0 for the course content. Linked third-party resources remain the property of their authors.
