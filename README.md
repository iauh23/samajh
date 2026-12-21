<p align="center">
  <img src="apps/web/public/samajh-teacher-classroom.png" alt="Samajh — a Pakistani public-school classroom" width="100%">
</p>

<h1 align="center">Samajh <span dir="rtl">سمجھ</span></h1>

<p align="center">
  <strong>A local-first misconception radar for Pakistani Grade 5 math classrooms.</strong><br>
  A teacher photographs anonymous handwritten exit tickets. A local vision model transcribes them.
  Deterministic rules diagnose the misconception. The class radar updates from confirmed evidence only.
  A bilingual (English/Urdu) five-minute reteach lesson is generated.<br>
  <em>One laptop. No cloud. No GPU server. No student names.</em>
</p>

<p align="center">
  <a href="#-quick-start">Quick start</a> ·
  <a href="#-the-pipeline">Pipeline</a> ·
  <a href="#-architecture">Architecture</a> ·
  <a href="#-design-decisions">Design decisions</a> ·
  <a href="#-documentation">Documentation</a> ·
  <a href="JUDGE_GUIDE.md">Judge guide</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-v1.0.0--rc1-blue" alt="Version">
  <img src="https://img.shields.io/github/actions/workflow/status/iauh23/samajh/ci.yml?label=CI" alt="CI">
  <img src="https://img.shields.io/badge/tests-pytest%20%C2%B7%20vitest%20%C2%B7%20playwright-3fb68b" alt="Tests">
  <img src="https://img.shields.io/badge/next.js-16-000?logo=next.js" alt="Next.js 16">
  <img src="https://img.shields.io/badge/react-19-61DAFB?logo=react&logoColor=black" alt="React 19">
  <img src="https://img.shields.io/badge/fastapi-0.141-009688?logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/python-3.11%E2%80%933.13-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/typescript-5.9-3178C6?logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/AI-ollama%20qwen3--vl%3A8b%20(local)-000?logo=ollama&logoColor=white" alt="Ollama qwen3-vl:8b">
  <img src="https://img.shields.io/badge/db-sqlite%20%2B%20sqlmodel-FFC107?logo=sqlite&logoColor=black" alt="SQLite">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Bano%20Qabil%20%C3%97%20Alibaba%20Cloud%20AI%20Hackathon%202026-national%20qualifier-f97316" alt="Hackathon national qualifier">
</p>

---

## The problem

A Pakistani public-school teacher manages 40+ students with limited resources. After teaching
unlike-denominator fractions, every child writes an anonymous exit ticket — and the teacher has
no time to hand-review 40 pages of handwriting. So the class moves on before the current topic is
mastered, and the gap compounds.

Existing EdTech tools **grade** the work or **replace** the teacher. Neither answers the question
the teacher actually has:

> *What did this class misunderstand, what photographic evidence proves it, and what should I
> reteach tomorrow?*

## What Samajh does

- **Reads the work, not just the answer** — it detects *conceptual* errors (a student who added
  numerators and denominators, `1/2 + 1/4 = 2/6`) distinct from method-plus-slip errors.
- **Abstains instead of guessing** — combined confidence below **0.85** routes a question to
  teacher review; the radar only counts *confirmed* evidence.
- **Diagnoses auditable conclusions** — every classification comes from a deterministic Python
  rule with a stable `rule_id` a teacher-trainer can read and check, not a model's opinion.
- **Works where the teacher works** — local Ollama on the school laptop, durable offline capture
  queue, Urdu RTL UI, ≤150 KB WebP uploads sized for 3G.
- **Produces the next five minutes** — a bilingual reteach lesson targeted at the confirmed
  class-level misconceptions, plus a report and CSV export.

## 🏆 Hackathon

Samajh was built for the **Bano Qabil × Alibaba Cloud AI Hackathon 2026** — the nationwide AI
competition launched by Alkhidmat Foundation's Bano Qabil initiative in partnership with Alibaba
Cloud. The team competed with Samajh, **passed the district round, then the provincial round, and
qualified for the national level.**

## The pipeline

```text
PRINT        A5 exit tickets (2-up on A4 landscape) rendered from ONE JSON template:
             corner markers, anonymous QR, three fraction questions, no name field.
   │         The same template defines the crop rectangles — print and crops cannot drift.
   ▼
CAPTURE      Browser PWA scanner (pure TypeScript, no WASM): finds the four corner markers,
   │         solves the homography, runs blur/glare/brightness/QR quality gates, auto-captures,
   │         deduplicates by hashing the QR region only, compresses to WebP.
   │         Everything lands in a durable IndexedDB queue first — survives refresh, retries,
   │         and keeps scanning while earlier tickets upload.
   ▼
CORRECT      FastAPI (loopback-only) + OpenCV: authoritative perspective correction,
   ▼         QR → template lookup, six region crops stored as immutable evidence.
TRANSCRIBE   Per question, only that question's crops are composed into one PNG and sent to
   ▼         local Ollama qwen3-vl:8b. The prompt forbids solving or correcting —
             a "helpful" model would silently repair the mistake being hunted.
CLASSIFY     Deterministic Python rules turn the transcription into a category.
   ▼         Abstain by default: anything unrecognised → NEEDS_TEACHER_REVIEW.
REVIEW       Teacher sees the evidence crop next to the transcription, overrides or confirms.
   ▼
RADAR        Class misconception radar updates from confirmed evidence only.
   ▼
LESSON       Five-minute reteach lesson in English or Urdu, and a report + CSV export.
```

### What the rules can conclude

| Category | Meaning |
| --- | --- |
| `CORRECT` | Right answer, visible sound work |
| `ADDED_NUMERATORS_AND_DENOMINATORS` | `1/2 + 1/4 = 2/6` — added across the bar |
| `CHANGED_DENOMINATOR_NOT_NUMERATOR` | Renamed the wrong component |
| `INCORRECT_COMMON_DENOMINATOR` | Tried to find a common denominator, got it wrong |
| `CORRECT_METHOD_ARITHMETIC_ERROR` | Right method, slipped on the final arithmetic |
| `CORRECT_ANSWER_NO_VISIBLE_WORK` | Right answer, nothing to inspect |
| `BLANK` / `UNREADABLE` / `NEEDS_TEACHER_REVIEW` | Abstained — a human decides |

## Architecture

```text
Phone / laptop browser
  → Next.js 16 production UI + durable IndexedDB queue
  → same-origin /api proxy
  → FastAPI on 127.0.0.1 (authorization + data boundary)
  → SQLite + private local image/evidence storage
  → Ollama qwen3-vl:8b on 127.0.0.1 (optional — Demo Mode covers its absence)
  → deterministic rules + confidence/abstention
  → review → radar → lesson → report
```

```text
samajh/
├── apps/
│   ├── web/                  Next.js 16 + React 19 PWA — teacher UI, scanner, review,
│   │                         radar, lessons, reports, admin, health (17 routes)
│   └── api/                  FastAPI + SQLModel + SQLite — routers, image pipeline,
│                             AI providers, rules engine, Alembic migrations
├── packages/
│   ├── scanner-core/         24 pure-TypeScript modules — marker detection, homography,
│   │                         quality gates, dedupe, durable queue (no DOM, no WASM → CI-testable)
│   └── ticket-templates/     Versioned print + crop geometry — the single source of truth
├── e2e/                      Playwright judge-flow test
├── scripts/                  Launcher, migrations, demo seed, smoke test, verify gate
├── docs/                     ARCHITECTURE · DECISIONS (16 ADRs) · TESTING · HANDOFF · …
├── Start-Samajh.bat / .command / start-samajh.sh
└── samajh_prd.pdf            The original product requirements document
```

## Design decisions

The full log lives in [docs/DECISIONS.md](docs/DECISIONS.md) (D-001…D-016, superseded entries
marked rather than deleted). The ones that shaped the system:

| # | Decision | Why |
| --- | --- | --- |
| D-001 | **Local-first stack** — SQLite, `BackgroundTasks`, local Ollama | The PRD's *product* requirements (3G, privacy, cost, no cloud) are authoritative; its *stack* section is superseded |
| D-006 | **The model only transcribes; rules classify** | A rule is unit-testable, reviewable, repeatable. A model's opinion is none of those — and a helpful model repairs the very mistake being hunted |
| D-012 | **Marker-based detection in TypeScript**, not OpenCV.js | The ticket *tells you where it is* (four printed corner squares). ~700 lines of testable TS beats a 9 MB WASM download on a classroom phone; detection is verified in CI through arbitrary homographies |
| D-013 | **QR scored on structure, not darkness** | A thumb over the QR once scored the *highest* confidence under an ink-coverage metric. Neighbouring-sample difference scores the alternating pattern instead (0.84 printed vs 0.007 covered) |
| D-014 | **Dedupe hashes the QR region only** | Forty tickets from one template are nearly identical; hashing the page would refuse 39 of 40. Area-averaged cells drop shift-sensitivity from 21 bits to 3 |
| D-005 | **`readability` has no schema default** | A test caught that *any* JSON object would validate as "successful-but-unreadable" — a silent-failure generator that would make "illegible" indistinguishable from "model saw nothing" |
| D-004 | **String-aware JSON scanner at the trust boundary** | Regex JSON parsing breaks on `}` inside strings, and `qwen3-vl` populates `message.thinking` while leaving `content` empty. The parser fails rather than fabricating |

## Measured performance

| Measurement | Value |
| --- | --- |
| Cold start, first question crop | ~21.3 s |
| Warm, per question crop | ~3.4 s |
| Full 3-question ticket (warm) | 14.881 s |
| Reproducibility | Byte-identical outputs at temperature 0 |

All measured on a single 16 GB laptop with local inference, serialized so the 8B model stays
usable. Full envelope and methodology: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Testing & CI

- **13 backend pytest modules** — rules engine, JSON extraction, radar & confidence, retention,
  auth & permissions, upload, image pipeline, templates & printing, launcher contract.
- **12 scanner-core vitest suites** — detection through real-template homographies, queue,
  dedupe, calibration, encode, sync.
- **Playwright E2E** (judge flow) + axe-core accessibility.
- **GitHub Actions CI** — pytest, pnpm test, typecheck, `compileall`, production build, and an
  empty-database migration check on every push.
- Model-free release gate: `./scripts/verify.sh`. Real-model integration is **opt-in** and never
  silently substitutes fixtures.

## Privacy

- No student names anywhere — not in the DB, QR payloads, logs, or UI. Tickets are anonymous.
- Argon2id password hashes, opaque HttpOnly/SameSite cookies, server-side role & ownership checks.
- Images, evidence, and SQLite live in private per-OS app-data folders; 30-day image retention.
- Ollama and FastAPI are loopback-only; a public tunnel with student work is explicitly forbidden.
- No cloud AI, analytics, trackers, or third-party scripts.

## Honest limitations

- One topic is implemented: Grade 5, unlike-denominator fraction addition.
- The real model passed a handwritten-photo smoke test and full production-fixture processing —
  **one sample is not an accuracy rate**; no classroom CER/precision claim is made.
- Physical paper validation (print-at-100%, real phones, classroom lighting, batch capture) is
  pending; the acceptance matrix is in [docs/TESTING.md](docs/TESTING.md).
- Phone camera access needs a trusted private HTTPS URL; file/photo upload is the supported
  fallback through the identical pipeline.
- Local inference is serialized; the laptop must stay awake. Source distribution, not a signed
  installer.

## 🚀 Quick start

**Prerequisites:** Python 3.11–3.13 (with `venv`), Node.js 20.9+ (22 LTS recommended), and
`corepack enable` once. Optional for real handwriting: [Ollama](https://ollama.com/download) and
~6 GB free for `qwen3-vl:8b`.

```bash
git clone https://github.com/iauh23/samajh.git
cd samajh
corepack enable

./Start-Samajh.command    # macOS   (Windows: Start-Samajh.bat · Linux: ./start-samajh.sh)
```

The first run creates the virtualenv, installs locked dependencies, migrates SQLite, builds the
production apps, checks Ollama, and opens `/setup` — create the first administrator in the
browser (there is no default password). Later launches reuse completed setup.

**No Ollama? No paper?** Use **Launch Demo Mode** from the admin panel: it seeds clearly labelled
synthetic data so the full review → radar → lesson → report workflow is exercisable end to end.
Demo results are never presented as real AI output.

## Documentation

| Document | What it is |
| --- | --- |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | System shape, pipeline stages, performance envelope |
| [docs/DECISIONS.md](docs/DECISIONS.md) | D-001…D-016 decision log |
| [docs/TESTING.md](docs/TESTING.md) | Test matrix, physical validation checklist |
| [docs/PRODUCT_WORKFLOW.md](docs/PRODUCT_WORKFLOW.md) | Teacher workflow, end to end |
| [JUDGE_GUIDE.md](JUDGE_GUIDE.md) | Four-minute demo script and honest claim wording |
| [docs/DEMO_SCRIPT.md](docs/DEMO_SCRIPT.md) | Full demo walkthrough |
| [INSTALL.md](INSTALL.md) · [TROUBLESHOOTING.md](TROUBLESHOOTING.md) | Setup and recovery |
| [docs/HANDOFF_README.md](docs/HANDOFF_README.md) | Original five-minute handoff document |
| [samajh_prd.pdf](samajh_prd.pdf) | The original product requirements document |

---

<p align="center">
  <sub>Built as a team project for the Bano Qabil × Alibaba Cloud AI Hackathon 2026.<br>
  Original development repository: <a href="https://github.com/Yaascine/samajh_final">Yaascine/samajh_final</a>.</sub>
</p>