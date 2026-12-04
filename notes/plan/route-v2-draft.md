# Route v2 (DRAFT, not in use yet)

Drafted 4 Dec 2026. The 13-week plan stays in use until I approve this one.
Public repo: never name my workplace here.

## Why change
1. **Hours.** 13 weeks × 30–60 min a weekday = about 30–65 hours. Full-stack needs about 300–600 hours.
2. **Direction.** My goal is AI engineer. The old route is a JavaScript web course with AI only in the last 3 weeks.
   AI work, and my workplace tools, are mostly **Python**, and Python only started after week 13.
3. **Real work.** My workplace file finder (search over company files, later reading PDFs) needs
   Python, files, SQL, APIs, embeddings and RAG. Learning them in that order means I learn and do my job at the same time.

## What stays the same
- The learning loop: learn → watch → practise → build → explain.
- The strict rule: no next module until the project is live and I can explain it.
- 30–60 min on weekday mornings (never longer), optional weekend project time. RM0.
- Mock interviews, bug hunts, revise, glossary, one GitHub repo per project.

## The new route: 4 stages, 14 modules, about 2 weeks each

**Stage A: Web basics (JavaScript)** keeps M00–M03 as they are.
| Module | Topics | Project | Done by |
|---|---|---|---|
| M00 Basics | HTML, CSS, first JS, Git | `m00-gym-dashboard` | 18 Dec |
| M01 Portfolio page | Structure, layout, Flexbox | `m01-portfolio-page` | 8 Jan |
| M02 JS data + DOM | Arrays, objects, loops, forms | `m02-collection-manager` | 22 Jan |
| M03 Debugging, APIs, Git | Errors, fetch, async/await, JSON | `m03-ledger-debug` | 5 Feb |

🎯 **5 Feb 2027: I can build a web page that talks to an API.**

**Stage B: Python + back-end** (new; replaces React and Node/Express)
| Module | Topics | Project | Done by |
|---|---|---|---|
| P1 Python basics | Variables, lists, dicts, functions, loops, reading folders and files | `p1-file-scanner`: list every file in a test folder (name, size, date) and save it as CSV | 19 Feb |
| P2 Data + SQL | SQLite, tables, SELECT/WHERE/JOIN, indexes | `p2-file-index`: save the scan in SQLite and search it | 5 Mar |
| P3 APIs + FastAPI | Build an API, call other APIs, `.env`, Postman | `p3-search-api`: a search API with a simple HTML search page (uses Stage A) | 19 Mar |
| P4 Tests + safety | pytest, password hashing, login, roles, input checks | Add tests and a login to P3 | 2 Apr |

🎯 **2 Apr 2027: I can read and change my workplace sourcing tool's code myself.** (+1 buffer week)

**Stage C: AI engineering** (was Phase 3, now part of the course)
| Module | Topics | Project | Done by |
|---|---|---|---|
| A1 LLM APIs | Prompts, JSON output, streaming, costs, a local model with Ollama | `a1-ask-to-search`: turn a question into search words for P3 | 23 Apr |
| A2 Embeddings + RAG | Embeddings, vector search, chunking, citing sources | `a2-tiny-rag`: answers from 20 public text files, with sources | 7 May |
| A3 PDFs + agents | PyMuPDF, OCR (Tesseract), tools and the agent loop | `a3-pdf-agent`: an agent with 2 tools (search files, read PDF) | 21 May |
| A4 Evals + safe AI | Eval sets, prompt injection, privacy, logging | An eval set that scores the A2 RAG | 4 Jun |

🎯 **4 Jun 2027: I can build a small RAG app and prove how good it is.**

**Stage D: Capstone + job-ready**
| Module | Topics | Project | Done by |
|---|---|---|---|
| C1 Capstone (4 weeks) | Planning, algorithms + Big O, deploy | `c1-file-finder`: an AI file finder over FAKE company data (public version of my work tool) | 2 Jul |
| C2 Job-ready | Clean code, README, resume, LinkedIn, interviews | Polish C1 | 16 Jul |

**Finish: about 23 Jul 2027** (after 1 buffer week). That's about 8 months and about 200–250 hours.

## Optional extras (only after C2, or if I'm ahead)
- React basics (many job ads want it for the front-end)
- Node/Express (the old M07–M08)

## How work and course connect
- Course projects: **I write every line** (the mentor gives hints only). Fake or public data only.
- Work tool: built with Claude Code as before. After each module I read the matching part of it
  and change one small thing myself (e.g. after P2: read its database code).

## If I approve, these files change
`CLAUDE.md` (timeline, syllabus, projects, module sessions M04–M11), `PROGRESS.md`, `README.md`,
`notes/plan/goals.md`, `notes/plan/13-week-plan.md` (moved to `notes/archive/`), and the roadmap page on my Desktop.
