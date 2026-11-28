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
| **Home** | Progress stats, a "Continue learning" card, the learning journey, featured tracks, and a **125-term AI glossary** table. The glossary runs in learning order (AI → ML → neural networks → deep learning → LLMs → RAG → agents → protocols → MLOps → responsible AI → quantum) and has search and category filters |
| **Programs** | 16 multi-course programs with search and level filters, plus a career role map |
| **Classroom** | Each program's courses and lessons: summary, practice task, mark-complete checkbox and progress bar. Courses and matching lessons link to the **AI Field Guide 2027**, each program lists its faculty books, and capstones link to sample **agent playbooks** |
| **Library** | The faculty book series, the field guides and the agent playbooks, followed by every external book, paper, course and doc. Filterable by program and type |
| **Exams** | A 5-question exam per program with explanations. 4/5 is a pass, and the best score is kept |
| **Certificates** | Enter **"Your exam answer code"** (any number) to download a landscape **PDF certificate** with name, program, code, certificate ID and date |
| **Faculty** | Senior Faculty profiles with links to LinkedIn, a **📄 Resume** pop-up (rendered from [`Srinivasa_Pusuluri_Resume.md`](Srinivasa_Pusuluri_Resume.md), with Print and Download), a **Faculty posts & activity** section (top-performing posts plus a "More details" breakdown), and their publications |
| **AI Jobs We Teach** | Five roles: AI Engineer, AI Data Architect, AI Product Owner, Forward Deployed Engineer and AI Architect. Includes a "who can become what" flow diagram (background → role), a fit matrix, a role comparison, and for each role its duties, skills, full and fast-track learning paths with weeks, and LinkedIn/Indeed links to live openings. Weeks are summed from the program durations |
| **Admissions & FAQ** | The planned January 2027 cohort timeline, how admission works, and an FAQ |
| **Themes** | Light, Dark, Ocean and Sunset, chosen from the dots in the top bar. Your choice is remembered |
| **Footer** | Link columns, a **Join updates** button (opens the AI Course Registration form) and a privacy note |
| **Explore tabs** | A tab bar under the main menu: [AI For All Interactive Guide](https://srinipusuluri.github.io/ai-for-all/), [CLAUDE](https://srinipusuluri.github.io/claude-learning-portal/), [AI Job Search](https://srinipusuluri.github.io/ai-for-all/#AIJobsSearch), [Interview AID](https://srinipusuluri.github.io/ai-for-all-global-university/), [YouTube](https://www.youtube.com/@AIQuantumSimplified), [Udemy](https://www.udemy.com/user/ai-for-all2), [GitHub](https://github.com/srinipusuluri/srini-ai-repo) the [LinkedIn Group](https://www.linkedin.com/groups/21490021/) and [Faculty Posts](https://www.linkedin.com/in/pusulurisrinivasa/recent-activity/all/). Each opens in a new tab. The footer and the Library link to them too |
| **Reach me out** | A chat-style widget at the bottom right of every page. It opens a short welcome conversation with a button to the AI Course Registration form |
| **Bug reporting** | A red **🐞 Report a bug** button on every page, plus a footer link, opening the Portal Bug Report form |

### Programs

| # | Program | Level |
|---|---|---|
| 1 | AI & Mathematics Foundations | Foundation |
| 1a | Python Programming | Foundation |
| 1b | TypeScript Programming | Foundation |
| 2 | Machine Learning | Foundation |
| 3 | Neural Networks & Deep Learning | Intermediate |
| 4 | Generative AI & LLMs | Intermediate |
| 5 | AI Agents & Multi-Agent Systems | Advanced |
| 5a | AI Agents with LangChain & LangGraph | Advanced |
| 5b | Claude for Admins, Developers & Architects (Admin, Developer and Architect tracks) | Specialization |
| 6 | LLM Building, Fine-Tuning & Serving | Advanced |
| 7 | Robotics & Intelligent Automation | Specialization |
| 8 | Quantum Computing & Quantum AI | Specialization |
| 9 | AI Governance, Ethics & Safety | Specialization |
| 10 | AI Cloud Platforms & MLOps | Intermediate |
| 11 | AI Product Owner & Solution Design | Specialization |
| 12 | AI Solution Architecture | Advanced |

In total there are 88 courses and 264 lessons.

## Faculty

| Name | Role | Profile |
|---|---|---|
| Srinivasa Pusuluri | Senior Faculty | [LinkedIn](https://www.linkedin.com/in/pusulurisrinivasa/) |
| Geeta Pusuluri | Senior Faculty | [LinkedIn](https://www.linkedin.com/in/geeta-pusuluri-80a84516/) |

## Faculty resources linked in the portal

| Resource | Repository | Used in |
|---|---|---|
| AI Field Guide 2027 (Python, AI/ML, ML Algorithms, LLM, RAG, LangChain, MCP, LLM Gateway) | [ai-field-guide-2027](https://github.com/srinipusuluri/ai-field-guide-2027) | Course and lesson "field guide" links, Library |
| AI Simplified book series (16 free PDF books) | [ai_books](https://github.com/srinipusuluri/ai_books) | Classroom faculty books for each program, Library |
| Agents Simplified (10 agent playbooks) | [agents_simplified](https://github.com/srinipusuluri/agents_simplified) | Capstone sample agents, Library |

## Forms

| Form | Purpose |
|---|---|
| [AI Course Registration](https://docs.google.com/forms/d/e/1FAIpQLSfeFGtb4esJx3Nbv3U7JVzWtUf_lZ5Ud0WiJrCjT--W8aEQ0A/viewform) | Sign up for cohort and course updates (asks for email only) |
| [Portal Bug Report](https://docs.google.com/forms/d/e/1FAIpQLSflSKEsGiU8q5PspEzbJUZDIEfTdPLJxF7JTALF4K-ns-QdTw/viewform) | Report a bug: email, title, page/URL, description, steps to reproduce, and severity from 1 (Minor) to 5 (Critical) |

## Editing content

All content is held in JavaScript arrays inside `index.html`:

- **`programs`** has one entry per program:
  - `courses: [{ n: "Course name", s: [["Lesson title", "Lesson summary"], …] }]`
  - `res: [[type, title, author, url, isFree]]`, where `type` is `book`, `paper`, `course` or `docs`
  - `quiz: [[question, [options…], correctIndex, explanation]]`
  - `project` is the capstone description
- **`faculty`** holds each person's name, title and LinkedIn URL.
- **`glossaryCats`** and **`glossary`** hold the glossary as `[category, term, definition]` rows, kept in learning order. Each term appears once.
- **`guides`**, **`courseGuides`** and **`lessonGuideRules`** set which field guide is linked on each course and lesson.
- **`books`** holds the faculty book series. Each entry's `p` lists the program ids where the book appears.
- **`jobBackgrounds`** and **`jobRoles`** hold the AI Jobs We Teach content: duties, skills, fit map, learning paths and LinkedIn search queries.
- **`facultyPosts`** holds the LinkedIn activity snapshot shown under Faculty posts. Update `asOf` when you refresh it.
- The resume is `Srinivasa_Pusuluri_Resume.md`, which is embedded into `index.html` at build time. If you edit the `.md` file, rebuild the page.
- **`agentGuides`** holds the agent playbooks. Each entry's `p` lists the programs whose capstones show it.

Theme colours are CSS variables in the `[data-theme="…"]` blocks at the top of the `<style>` section.

## Data & privacy

- There is no server or backend. Registration details, progress, exam scores, certificates and the theme choice are all stored in the browser's `localStorage` under keys that start with `aivu-`. The only data that leaves the browser is what you type into the linked Google Forms.
- Clearing site data resets everything. Progress does not move between devices.
- On GitHub Pages, every `<username>.github.io` project shares one origin, so other pages on that origin can read this site's `localStorage`. Use a custom domain if that matters to you.

## Certificate PDF notes

- The PDF is generated in the browser by a small built-in PDF writer. It uses the standard Helvetica and Times fonts and embeds the logo.
- It supports Latin characters, including accents (é, ñ, ü). Names in other scripts, such as Devanagari or CJK, can't be drawn with the standard PDF fonts. For those, use **Print / Save as PDF** on the on-screen certificate preview.

## Browser support

The portal works in current Chrome, Edge, Firefox and Safari, on desktop and mobile.

## License

Add your preferred license here, for example MIT for the code and CC BY 4.0 for the course content. Linked third-party resources remain the property of their authors.
