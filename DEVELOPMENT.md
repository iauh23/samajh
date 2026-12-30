# DEVELOPMENT.md — how Samajh was built

> Companion to [README.md](README.md). The README shows *what* Samajh is; this
> document records *how it was built* — the stack, the decisions, what broke,
> how it was tested, and what it achieved. Written for engineers and interviewers.

## Provenance

- Built for the **Bano Qabil × Alibaba Cloud AI Hackathon 2026** — the nationwide
  AI competition launched by Alkhidmat Foundation's Bano Qabil initiative in
  partnership with Alibaba Cloud.
- Two-person team: **Ibrahim Asad** and **Mohammed Yasin** ([@Yaascine](https://github.com/Yaascine)).
- The team **passed the district round, then the provincial round, and qualified
  for the national level.**
- Build constraints (self-imposed, and they shaped everything): **zero paid APIs,
  zero paid cloud, no additional model downloads, one 16 GB laptop.**

## A note on this repository's history

The codebase was published as a single commit (2026-12-21): the repo was
initialized at the moment the work was complete, so the development history is
not in the graph. That is a fact, not an excuse — the reconstruction lives in
the append-only [docs/DECISIONS.md](docs/DECISIONS.md) (every decision, the
alternatives, and why the alternative lost) and
[docs/TESTING.md](docs/TESTING.md), summarized below.

**Going forward, every change lands as branch → PR → merge**, so the graph tells
the story from v1.0.0 onward.

## The problem, in one paragraph

A Pakistani public-school teacher manages 40+ students. After teaching
unlike-denominator fractions, every child writes an anonymous exit ticket — and
the teacher has no time to hand-review 40 pages of handwriting. So the class
moves on before the topic is mastered, and the gap compounds. Existing EdTech
tools *grade* the work or *replace* the teacher. Neither answers:

> *What did this class misunderstand, what photographic evidence proves it, and
> what should I reteach tomorrow?*

## Architecture

pnpm monorepo, four packages, one boundary rule: **only the API talks to the
model.**

| Package | Stack | Role |
| --- | --- | --- |
| `apps/web` | Next.js 16, React 19, TypeScript 5.9 | Teacher UI — Urdu RTL, capture queue, radar, reteach view |
| `apps/api` | FastAPI, SQLModel, SQLite | Upload, queue, orchestration, persistence; the only process that talks to Ollama |
| `packages/scanner-core` | Pure TypeScript | Marker-based ticket detection, offline queue, deterministic rule engine — no browser-native deps |
| `packages/ticket-templates` | Versioned JSON | Print/crop geometry for the A5 2-up exit tickets |

```text
PRINT (2-up A5 tickets, anonymous QR, no name field)
  → CAPTURE (phone camera, offline queue, ≤150 KB WebP, 3G-sized)
  → TRANSCRIBE (local Ollama qwen3-vl:8b — one pass over notation + layout)
  → DIAGNOSE (deterministic Python rules with stable rule_id — auditable, not a model's opinion)
  → RADAR (class-level; counts *confirmed* evidence only; <0.85 → teacher review)
  → RETEACH (bilingual English/Urdu five-minute lesson + report + CSV export)
```

## The decisions that shaped it

Full record in [docs/DECISIONS.md](docs/DECISIONS.md); the five that matter most:

**D-001 — the PRD's cloud stack was replaced by a local-first stack.** The PRD
specified Supabase/PostgreSQL, Redis + Celery, TrOCR on a GPU endpoint, and
GPT-4o-mini. All are paid or hosted; the build constraints forbid both. Product
requirements stayed authoritative, the stack section was superseded: SQLite +
SQLModel, FastAPI `BackgroundTasks` + DB-backed queue (a broker adds ops burden
with no throughput gain at 40 tickets), local `qwen3-vl:8b`, and classification
moved out of the model entirely into auditable Python. Consequence: throughput
bounded at ~3.4 s per crop — and nothing leaves the machine, which strengthens
the PRD's own privacy requirement.

**D-003 — `message.thinking` is a legitimate JSON transport.** The installed
`qwen3-vl:8b` returns schema-valid JSON in `message.thinking` while leaving
`message.content` empty, *even with `think: false`*. Reproduced on every run
(`content_len=0 thinking_len=161`). The parser reads `content` first and falls
back to `thinking`; only the *validated object* ever escapes the parser — the
surrounding reasoning is discarded at the boundary and never stored or shown.

**D-004 — JSON is located by a string-aware scanner, never by regex.** A regex
cannot track brace nesting inside string literals: `{"a": "}"}` truncates every
naive `\{.*\}` variant, and a student writing a stray brace is exactly the input
this system must survive. The scanner tracks string and escape state, yields
balanced candidates outermost-first, bounded at 64. When several validate, the
**last** wins — reasoning traces characteristically draft an object, notice an
error, and restate a corrected one (covered by a named test).

**D-005 — `readability` has no schema default.** Every field initially had a
default; a test asserting that `[{"a": 1}]` must *not* parse revealed the
consequence: any JSON object validated as a successful extraction. Defaults were
masking parse failures.

**Abstention as a product feature.** Combined confidence below **0.85** routes a
question to teacher review; the radar only counts confirmed evidence. The PRD
sets a 10–15% abstention *target* — a calibration goal, not an observed value.

## What broke, and what it taught

- **The model's JSON hid in the wrong field** (D-003). Fixing it meant trusting a
  transport quirk only after reproducing it on hardware every run — not patching
  one sample.
- **Regex JSON extraction** (D-004). The string-aware scanner replaced it; the
  last-valid-wins rule came from watching real traces draft-then-correct.
- **Schema defaults masking failures** (D-005). One negative test exposed a
  class of silent wrong answers.
- **Throughput reality.** 3.4 s per crop means a 40-ticket class batch takes
  minutes, not instants — hence the durable offline queue and background
  processing instead of a synchronous request path.

## How it was tested

- **Backend:** pytest — `test_phase7_processing.py` runs a scripted provider
  over the *real* upload pipeline: success path, rule matches, confidence
  abstention, unreadable work, missing crops, timeout, Ollama unavailable, model
  missing, malformed-output refusal, rule/transcription disagreement, idempotent
  reprocessing, event order and latency persistence.
- **Transport boundary:** `test_ollama_provider.py` — content JSON, thinking
  fallback, malformed-first-then-valid repair, exactly one repair attempt,
  refusal after two malformed responses.
- **Scanner + queue:** vitest in `packages/scanner-core`.
- **Real-model integration is opt-in** (`SAMAJH_RUN_OLLAMA_INTEGRATION=1`) and
  never silently substitutes fixtures.
- **E2E:** Playwright `judge-flow.spec.ts` drives the judge's path;
  `scripts/poc_ollama.py` exits non-zero on extraction failure, doubling as a
  pre-demo check.

## Results

- **District → provincial → national qualifier**, Bano Qabil × Alibaba Cloud AI
  Hackathon 2026.
- ~3.4 s per crop on a 16 GB laptop, **zero paid APIs**, zero cloud.
- 0.85 abstention gate, ≤150 KB WebP captures, 30-day image retention, CSV
  export for EMIS integration, Urdu RTL UI throughout.

## What's next

- **v1.0.0** — tagged release with notes (this document is the case study).
- Iteration path: rule coverage beyond unlike-denominator fractions;
  calibration of the abstention threshold on real class data; demo video from
  the Playwright judge-flow.
- Cadence: one shipped unit every 2–3 weeks, branch → PR → merge.