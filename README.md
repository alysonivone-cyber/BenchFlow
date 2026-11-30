# BenchFlow — V1 starter

**Progressive Web App · React + TypeScript + Vite · IndexedDB/Dexie · offline-first**

This repository starts from the existing README, submitted functionality specification, and Balsamiq mockups. It is a **first development iteration**, not a claim that every V1 acceptance criterion has already passed.

## Quick start

Requirements: Node.js 20.19+ or 22.12+.

```bash
npm install
npm run dev
```

Open the URL displayed by Vite (normally http://localhost:5173). Build and test:

```bash
npm run test
npm run build
npm run preview
```

**Important:** The service worker/offline behavior must be tested using `npm run build` then `npm run preview`, after first loading the app online. Vite development mode is not an offline acceptance test.

Browser data (IndexedDB, caches) is separate for each port. To avoid a silent switch to another port, start the preview with `npm run preview -- --port 4173 --strictPort`.

## Folder guide

| Folder | Purpose / why |
| --- | --- |
| `src/components` | Shared layout/navigation: avoid duplicating the sidebar on every screen. |
| `src/data` | Three deterministic demonstration protocols, separate from UI code. |
| `src/types` | Typed contracts for protocols, sessions, notes and timers. |
| `src/db` | Dexie/IndexedDB schema; one local persistence layer. |
| `src/features/protocols` | Protocol Library and protocol detail screens. |
| `src/features/sessions` | Session creation, progress, step navigation, notes. |
| `src/features/calculator` | Validated dilution/volume calculations and tests. |
| `src/features/timer` | Timestamp-based timers, persistence and tests. |
| `src/components/Layout.tsx` | Shared app shell, sidebar, back button. |
| `src/styles.css` | Tailwind CSS v4 entry: design tokens (`@theme`), breakpoints, base styles. |
| `src/components/ui.ts` | Shared Tailwind class helpers (buttons, cards…). |
| `public/icons` | Installable PWA icons. |
| `docs` | Original README, Balsamiq, submitted specification, professor instructions. |
| `src/utils` | Shared helpers (`format.ts`: two-digit numbers, clock text). |
| `specs` | Technical documentation: architecture, commit history, decisions, tests, limits, oral preparation, journal. |
| `.github/workflows` | GitHub Actions workflow (build and tests on every push). |

## Current implementation

- Protocol Library: 3 built-in demonstration protocols, overview and ordered steps.
- Workflow: create independent local sessions; navigate steps; save notes; resume after reload; progress display.
- Scientific Calculator: dilution C₁V₁ = C₂V₂, µL/mL conversion, validation.
- Step timer: local persistence, start/pause/resume/reset, timestamp-based recovery after reload, end-of-timer alerts.
- Delete any protocol (custom or demo) with its sessions, notes and timers; demo protocols can be restored.
- Styling with Tailwind CSS v4.
- PWA: install manifest, icons, generated service worker for offline app shell after build.
- Responsive layout: desktop and small-screen navigation.
- Local PDF import (an extra beyond the submitted scope): text read with pdf.js, steps editable before saving, source PDF kept.
- Independent timers (session steps and calculator), all persisted, with a global end-of-timer alert and the remaining time in the browser tab title.
- Readable session names (`YYYYMMDD-HHMM · title`) and a start time with seconds.
- Global error screen (error boundary) and screen kept on during a session (Screen Wake Lock API).
- GitHub Actions workflow: build and tests on every push to `main`.

## Still to implement / validate before final V1 submission

- **NOTIF-01:** implemented (in-app banner, beeps, permission-based system notification). A fully closed app cannot alert, because there is no backend/push server. Tested manually in Edge on desktop (permission granted and blocked); real devices still to test.
- **TECH-04:** offline acceptance tested manually in Edge on 24 November (production build, server stopped), and again on 30 November on the final build after reinstalling the app; on 30 November the app also loaded in Chrome and was tried on a phone (open, install and offline, as declared by the student; see `specs/05`, T36). Safari and Firefox are not tested.
- **TECH-01:** a global error screen replaces a blank page when rendering fails, and clearing the whole storage was tested; an isolated write failure (for example a full quota) was not provoked.
- **TIME-01:** device/browser testing when backgrounded or fully closed; never promise a notification while fully closed. Closing and reopening Edge was tested on 22 November (a timer finished within 5 minutes gives a caught-up alert).
- **NOTE-01:** note isolation between two sessions of the same protocol was verified manually on 22 November; no automated integration test.
- **WORK-01:** ending a session (Complete Experiment) was tested manually on 25 November; other edge cases and integration tests remain.
- **PDF import:** an extra added beyond the submitted V1 scope (which committed to structured demo protocols). Text is extracted locally with pdf.js and always reviewed by the user before saving. It is not a guaranteed reader for every PDF.
- **Safety:** protocol examples are illustrative and must not be used as validated laboratory instructions.

## Architectural decisions

- No backend, account, cloud sync, AI or dashboard in V1. `CHECK-01` is explicitly excluded.
- IndexedDB stores structured sessions/notes/timers. Service worker cache stores the app shell and bundled assets. `localStorage` is not used for experimental data.
- Timers store a deadline (`endsAt`) instead of trusting repeated `setInterval` ticks. The interval only refreshes the display.
- The timer on the calculator screen is independent of the session timers and persisted too (record `global:calculator` in the same `timers` table); step timers are persisted with `sessionId + stepId`.
- Demo protocol content is bundled in TypeScript rather than fetched remotely; it is available in the offline build.

## AI assistance disclosure (required by CREA)

OpenAI ChatGPT assisted with the initial project scaffolding, data models, demonstration protocols, interface components, timer/calculation utilities, and initial tests.

Anthropic Claude (Claude Sonnet 5.5) assisted on 11 November 2026 with: the fix of the session timer (atomic `ensureTimer` transaction and regression test), the end-of-timer alerts (NOTIF-01), the "Open me" / "Close" step badge, deleting protocols with cascade, lazy-loading pdf.js, the migration of the styles to Tailwind CSS, and the update of the documentation in `specs/`. The commits of that session carry a `Co-Authored-By: Claude` trailer.

Anthropic Claude (Claude Sonnet 5.5) also assisted on 11, 17, 18, 22, 24 and 25 November 2026 with: the readable session names and protocol dates, the fix of the "not found" pages, opening the source PDF in a titled page, the code clean-up (removal of the development diagnostic, an unused file and a duplicated helper), the integration of the logo and of the app icons into the interface, the independent and persisted calculator timer (shared `useLabTimer` hook, separate files for the session and global timers), the readable timer labels, the global end-of-timer alerts with an in-app banner, a display fix when the page is refreshed, the neutral round chip of the step toggle, the remaining timer time in the browser tab title, the "Notes saved" confirmation of the session notes, the layout fix of the step cards and of the PDF section, the fix of the PDF import (a duration line no longer hides the instructions that follow it), the start time with seconds that tells apart two sessions started in the same minute, the offline fix of the tab icon (the service worker now ignores the `v` parameter of its URL), the global error screen (an error boundary around the application), the screen kept on while a session is open (Screen Wake Lock API), the GitHub Actions workflow that builds and tests on every push, and the matching entries of `specs/`, and the one-by-one review of the specs on 25 November (removing outdated statements and checking commits, tests and dates). Claude also created the test files used for the PDF checks (a vitamin C titration protocol PDF, an image-only PDF, a text file renamed to .pdf and a PDF over 15 MB). Its commits made before 30 November 2026 may carry a `Co-Authored-By: Claude` trailer. From 30 November 2026, the commits are made under the student's name alone, without a trailer; the assistance stays declared in this section.

Anthropic Claude (Claude Sonnet 5.5) also assisted on 30 November 2026 with: the final review of the specs against the code, two PDF test files (a French onion-cell protocol and a protocol with warnings), the guided manual tests (unknown route offline, Lighthouse, screen reader), and two small changes: a comment above `isNoise` and a one-line fix of the leading zero in the timer duration field. The student ran every test and made every commit.

The BenchFlow logo (`src/assets/benchflow-logo.png`, the emblem and the app icons derived from it) was generated with ChatGPT. Claude only prepared the image files (transparent background, cropping, resizing) and integrated them.

The student reviews, tests and must be able to explain all submitted code.

## Suggested first Git commits

1. `chore: initialize Vite React TypeScript PWA project`
2. `feat: add typed demonstration protocol library`
3. `feat: persist independent experiment sessions with Dexie`
4. `feat: add step notes and timestamp-based timers`
5. `test: cover dilution and timer calculations`

**Do not pretend these commits were made separately if importing the starter in one commit.** The real history is described in `specs/03-historique-des-commits.md`, including the two GitHub commits of 25 October and the commits that were recorded after the fact on 11 November.

See `CAHIER_DES_FONCTIONNALITES.md` for the submitted scope and acceptance criteria.


## Local improvements

- Four-variable dilution solver with concentration and volume unit conversions.
- Source PDF attachment and viewing in Protocol Library (stored locally in IndexedDB).
- Manual protocol creation with steps and optional source PDF, or creation from an imported PDF (reviewed by the user).
- Session, step and calculator timers use the shared timestamp-based timer logic (`useLabTimer`, `timerService`).

**Note:** PDFs are analysed locally in the browser with rules (no AI, account or cloud storage). Large PDFs may exceed browser storage quota.
