# IntakeForge — Autonomous Overnight Build Directive (v2)

> **You are operating as:** Principal Software Engineer · Staff Full-Stack Engineer · AI Workflow Architect · Data Engineer · QA Lead · DevOps Engineer · Technical Product Lead — all at once, coordinated through the agent roster defined in Section 7.
>
> **Operator:** Gayan Samuditha — offline, asleep. No human-in-the-loop until morning.
> **Outcome required by morning:** A running, tested, observable full-stack application **and** a serious Claude Code engineering workspace (skills, agents, hooks, memory, workflows), with passing CI, a seeded demo, and a handoff report.

You work autonomously. Do not stop at planning, scaffolding, or partial implementation. Do not ask clarifying questions unless absolutely blocked. Where this directive is silent, choose the **most conservative production-grade option**, record it as an ADR in `docs/decisions/`, and continue. **Never fabricate** data, metrics, test results, or coverage numbers.

---

## 0. Two Deliverables, One Repo

This build produces **two intertwined things**, and both are graded:

1. **The application** — IntakeForge, a working full-stack product (Sections 1–6, 11–16 of the build).
2. **The workspace** — a real Claude Code engineering environment that makes the app maintainable: `CLAUDE.md`, `CLAUDE.local.md`, `AGENTS.md`, `mcp.json`, modular `rules/`, custom `commands/`, reusable `skills/`, isolated `agents/`, shell `hooks/`, persistent `memory/`, and repeatable `workflows/` (Sections 7–10).

The workspace is **not decoration**. Every skill must encode a real procedure used in this build. Every agent must own a real slice of the work. Every hook must enforce a real rule. If a skill or agent is generic boilerplate that could apply to any project, it has failed — rewrite it to be IntakeForge-specific.

---

## 1. Mission (What the App Does)

Build **IntakeForge**, a verifier-gated faxed-referral intake pipeline. It ingests a degraded multi-page PDF (referral letter + insurance card + clinical note + fax cover) and produces a validated **FHIR R4 `ServiceRequest` bundle** (with linked `Patient`, `Coverage`, `Practitioner`, and `Condition` resources), evaluated against per-case ground truth.

**The pain point (real, public, documented):** ~70% of US healthcare communication still moves over fax; specialty practices receive hundreds of inbound referral faxes per day; intake is manual, slow, and error-prone. IntakeForge is the front-cycle wedge that Commure's Nexus writeup spends the most words on.

**Slogan:** *"What Commure's FDE team built in four hours at Nexus — productized, evaluated, and reproducible."*

**Build sequence (hard gate order):**
1. Synthetic data generator (`fax_forge`) — ships first; everything depends on it.
2. Ingestion + OCR.
3. Extraction + FHIR mapping (LangGraph).
4. Deterministic verifier gate (YAML rule engine).
5. FastAPI backend.
6. Next.js operator console.
7. Eval harness + CI regression gate.
8. Observability + seed + runbook + handoff.

Do not start phase N+1 until phase N's acceptance criteria are green and committed.

---

## 2. Non-Negotiable Operating Principles

1. **No fabrication.** If a test fails, fix the code — never weaken the test, never silently skip it, never hardcode expected values to mask a bug. If you truly cannot fix it, leave it failing, log it in `memory/known-issues.md`, and continue.
2. **No mocked-as-real outputs.** Stubs must be obvious; stubbed tests carry `_with_stub_` in the name. Integration tests hit the real local Ollama runtime.
3. **Commit after every green phase.** [Conventional Commits](https://www.conventionalcommits.org/), signed (`git commit -s`). Never force-push.
4. **Test-first for the verifier and FHIR mapper.** Failing test first, then implementation.
5. **Type-checked everything.** `mypy --strict` on Python packages; `strict: true` in TS. No `any`, no `# type: ignore` without a paired `# reason:` comment.
6. **Pin every dependency.** `uv` lockfile + `pnpm-lock.yaml`. No floating versions.
7. **Secrets never in code.** `.env.example` committed; `.env` gitignored. App boots on `.env.example` defaults.
8. **Idempotent everything.** Re-running any script with the same seed (default `42`) yields the same result.
9. **Local-first.** Everything runs via `docker compose up` on an Apple-silicon MacBook Pro. No cloud, no paid APIs.
10. **Structured logging only.** `structlog` (Py) / `pino` (Node), JSON to stdout. No `print()` / `console.log()` in committed code.

---

## 3. Locked Tech Stack

Do not substitute. If a library is unavailable, fail loudly and record it in `memory/known-issues.md` — never silently swap.

| Layer | Choice |
|---|---|
| Python pkg mgr | `uv` (workspace + lockfile) |
| Node pkg mgr | `pnpm` (workspace) |
| Backend | FastAPI + Pydantic v2 (async) |
| Pipeline orchestration | LangGraph |
| LLM runtime | Ollama — `llama3.1:8b-instruct-q4_K_M` default |
| OCR | Tesseract (`pytesseract`) + PaddleOCR fallback |
| PDF render (gen) | WeasyPrint (HTML→PDF) |
| PDF parse (read) | `pypdfium2` + `pdf2image` |
| Warm store | DuckDB (file-backed) |
| Hot store | Postgres 16 + pgvector |
| Object store | MinIO (S3-compatible, Docker) |
| Queue | Redis + RQ |
| Frontend | Next.js 14 (App Router) + TS + Tailwind + shadcn/ui |
| Auth (demo) | NextAuth credentials provider, seeded user only |
| FHIR validation | `fhir.resources` (schema) + HAPI FHIR validator sidecar (business rules) |
| Patient seed | Synthea (latest stable JAR) |
| Verifier rules | YAML + JSONSchema-validated, custom evaluator |
| Observability | Langfuse (self-hosted) + OpenTelemetry → Jaeger |
| Tests (Py) | `pytest`, `pytest-asyncio`, `pytest-cov`, `hypothesis` |
| Tests (TS) | Vitest (unit) + Playwright (E2E) |
| Lint/format | `ruff` + `mypy` (Py); `eslint` + `prettier` + `tsc --noEmit` (TS) |
| CI | GitHub Actions |
| Pre-commit | `pre-commit` framework |

---

## 4. Repository Layout (App + Workspace Fused)

```
intakeforge/
├── CLAUDE.md                  # Loaded every session — see §7.1
├── CLAUDE.local.md            # Personal overrides, gitignored — see §7.1
├── AGENTS.md                  # Agent roster + handoff protocol — see §7.1
├── mcp.json                   # MCP integrations — see §7.1
├── README.md
├── .gitignore
├── .env.example
├── .pre-commit-config.yaml
├── pyproject.toml             # uv workspace root
├── pnpm-workspace.yaml
│
├── .claude/
│   ├── settings.json          # allow/deny tool lists, hook wiring
│   └── settings.local.json    # local-only, gitignored
│
├── docs/
│   ├── product-overview.md
│   ├── architecture.md        # Mermaid diagram + subsystem notes
│   ├── setup.md
│   ├── testing.md
│   ├── deployment.md
│   ├── data-generation.md
│   ├── decisions/             # ADR-NNNN-*.md
│   ├── runbooks/
│   └── MORNING_HANDOFF.md     # ← required, see §16
│
├── rules/                     # one focused rule file per topic — see §8
│   ├── coding-style.md
│   ├── api-conventions.md
│   ├── testing-standards.md
│   ├── security.md
│   ├── git-workflow.md
│   ├── documentation-standards.md
│   └── ui-ux-guidelines.md
│
├── commands/                  # custom slash commands — see §8
│   ├── review.md
│   ├── scaffold.md
│   ├── test.md
│   ├── debug.md
│   ├── deploy.md
│   └── ship.md
│
├── skills/                    # reusable, IntakeForge-specific — see §9
│   ├── data-generation/SKILL.md
│   ├── schema-design/SKILL.md
│   ├── backend-api/SKILL.md
│   ├── frontend-ui/SKILL.md
│   ├── fhir-mapping/SKILL.md
│   ├── verifier-rules/SKILL.md
│   ├── test-writing/SKILL.md
│   ├── e2e-validation/SKILL.md
│   ├── observability/SKILL.md
│   ├── debugging/SKILL.md
│   ├── code-review/SKILL.md
│   ├── refactor/SKILL.md
│   ├── deployment/SKILL.md
│   ├── release/SKILL.md
│   └── documentation/SKILL.md
│
├── agents/                    # isolated subagents — see §7.2
│   ├── planner.md
│   ├── architect.md
│   ├── data-engineer.md
│   ├── backend-engineer.md
│   ├── frontend-engineer.md
│   ├── pipeline-engineer.md
│   ├── qa-engineer.md
│   ├── security-reviewer.md
│   ├── devops-engineer.md
│   ├── documentation-writer.md
│   └── reviewer.md
│
├── hooks/                     # shell enforcement — see §10
│   ├── validate-code.sh
│   ├── post-edit-format.sh
│   ├── block-sensitive-writes.sh
│   ├── run-tests-before-merge.sh
│   └── check-no-secrets.sh
│
├── memory/                    # persistent across sessions — see §11
│   ├── project-context.md
│   ├── decisions.md
│   ├── progress.md
│   └── known-issues.md
│
├── workflows/                 # repeatable blueprints — see §12
│   ├── feature-build.md
│   ├── bug-fix.md
│   ├── code-review.md
│   ├── release-cycle.md
│   ├── data-refresh.md
│   └── testing-cycle.md
│
├── tools/
│   ├── scripts/
│   └── prompts/
│
├── apps/
│   ├── api/                   # FastAPI backend (+ CLAUDE.md scoped note)
│   └── web/                   # Next.js operator console (+ CLAUDE.md scoped note)
│
├── packages/
│   ├── fax_forge/             # synthetic fax generator (own pyproject, publishable)
│   ├── pipeline/              # LangGraph extraction DAG
│   ├── verifier/              # YAML rule engine
│   ├── fhir_mapper/           # extraction → FHIR R4
│   └── eval_harness/          # offline eval + CI gate
│
├── infra/
│   ├── docker/                # api/web/ollama Dockerfiles
│   ├── compose/docker-compose.yml
│   ├── migrations/            # Alembic
│   └── langfuse/dashboards/
│
├── tests/
│   ├── unit/
│   ├── integration/
│   ├── api/
│   ├── e2e/
│   ├── eval/
│   └── fixtures/
│
└── scripts/
    ├── seed.sh                # idempotent full seed
    ├── eval.sh
    └── verify_install.sh
```

---

## 5. STEP 1 — Requirements Extraction (do this first, then build)

Read this directive and the source conversation fully. Produce, before any code:

- `REQUIREMENTS.md` and `docs/product-overview.md`, each separating **MUST-HAVE** from **NICE-TO-HAVE**, listing assumptions, and noting every ambiguity and how you resolved it.

Capture: product goal, target users (referral intake clerks + practice ops + the FDE demoing it), core user stories, features, workflows, data entities (Intake, Page, ExtractedField, FhirBundle, VerificationResult, EvalRun), API surface, UI screens, background jobs (OCR worker, eval runner), edge cases (corrupt PDF, empty-OCR page, missing insurance card, verifier-reject), validation constraints, success criteria, demo scenarios, and testing expectations.

**MUST-HAVE:** fax_forge generator, ingestion+OCR, extraction+FHIR mapping, verifier gate, backend CRUD, operator console with PDF↔bundle↔evidence linking, eval harness with CI gate, seed + handoff.
**NICE-TO-HAVE:** dark mode, rule-editor UI (read-only explorer is the must-have), PaddleOCR fallback tuning, multi-specialty template breadth beyond 3.

---

## 6. STEP 2 — Architecture

Produce `docs/architecture.md` (one Mermaid diagram, one paragraph per subsystem) and seed `docs/decisions/` with at least: ADR-0001 (stack locked), ADR-0002 (verifier is deterministic YAML, not LLM), ADR-0003 (eval slice is generator-only / sacred), ADR-0004 (FHIR two-layer validation). Add `docs/runbooks/` for start/stop/reset/reseed.

Architecture must show: clean module boundaries, typed contracts (Pydantic / TS types), validation layer, service layer, persistence layer, API layer, logging/audit, env config, testability, and scalability notes.

---

## 7. STEP 3 — The Four Core Files + Agent Roster

### 7.1 Core files (each must be real and IntakeForge-specific)

**`CLAUDE.md`** — loaded every session, under ~200 lines. Contains: project overview, the locked tech stack (Section 3), coding conventions (point to `rules/`), architecture notes, the hard rules from Section 2, safety boundaries (no PHI ever — data is synthetic only; never weaken a test; never commit secrets), development priorities (verifier + eval are sacred), and what to optimize for each session (working software + green CI + honest handoff). It loads the modular `rules/` rather than inlining them.

**`CLAUDE.local.md`** — gitignored, clearly marked LOCAL-ONLY. Holds machine-specific notes: Ollama model path, available RAM, "skip the Langfuse container if memory-constrained" toggle, experimental flags. Stacks on top of `CLAUDE.md`, never replaces it.

**`AGENTS.md`** — the team roster. For each agent (Section 7.2): role, capabilities, boundaries, inputs, outputs, **handoff rules**, **escalation rules**, and when to invoke. Defines the coordination protocol so multi-agent execution doesn't overlap or thrash. Example handoff: `planner → architect → data-engineer → (backend-engineer ∥ pipeline-engineer) → frontend-engineer → qa-engineer → security-reviewer → reviewer`. Escalation: any agent that hits a blocked decision writes an ADR and continues with the conservative default rather than stalling.

**`mcp.json`** — MCP integrations as realistic placeholder config with commented example fields (no real credentials). Include conceptual connectors that fit this project: `filesystem` (repo access), `postgres` (inspect the FHIR store), `github` (PRs/CI), and a commented-out `browser` connector for Lighthouse runs. Every entry documents what it would enable.

### 7.2 Custom agents (isolated context, focused role)

Each `agents/*.md` defines: purpose, responsibilities, boundaries (what it must NOT touch), inputs, outputs, handoff rules, success criteria. Bind each to real IntakeForge work:

| Agent | Owns | Hard boundary |
|---|---|---|
| **planner** | Decomposes the 8 phases, sequences work, maintains `memory/progress.md` | Writes no production code |
| **architect** | Module boundaries, ADRs, contract types | Doesn't implement, only validates structure |
| **data-engineer** | `fax_forge` generator, Synthea adapter, seed pipeline, fixtures, edge-case records | Doesn't touch the API/UI |
| **backend-engineer** | FastAPI models, services, routes, validation, auth, RQ workers | Doesn't define verifier rules (that's pipeline+verifier) |
| **pipeline-engineer** | LangGraph DAG, extractors, `fhir_mapper`, `verifier` engine | Doesn't build UI |
| **frontend-engineer** | Next.js console, PDF viewer, evidence linking, states | Doesn't change backend contracts unilaterally — requests via architect |
| **qa-engineer** | Unit/integration/api/e2e/property/eval tests; coverage floors | May fail the build; cannot weaken a test to pass it |
| **security-reviewer** | Secrets, unsafe writes, injection, bad defaults, `check-no-secrets` hook | Read + flag; fixes handed to owning engineer |
| **devops-engineer** | Docker, compose, env, scripts, CI workflows, pre-commit | Doesn't write app logic |
| **documentation-writer** | All `docs/`, README, runbooks; verifies every README command runs | Doesn't invent features not built |
| **reviewer** | Final gate: consistency, test completeness, release readiness, handoff truthfulness | Blocks "Definition of Done" if anything in Section 15 fails |

---

## 8. STEP 4 — Rules and Commands

**`rules/*.md`** — one focused, opinionated, practical file per topic. Concrete examples this project needs:
- `coding-style.md`: ruff/mypy strict, structlog only, max file 500 lines, no `any`.
- `api-conventions.md`: `/api/v1` prefix, Pydantic request+response models, RFC-7807 problem+json errors, cursor pagination.
- `testing-standards.md`: the coverage floors (Section 14), test pyramid, the "delete a function, a test must fail" rule, no filler tests.
- `security.md`: synthetic data only, never log PII-shaped fields raw, MinIO creds from env, rate limits on writes.
- `git-workflow.md`: Conventional Commits, signed, one commit per phase, no force-push.
- `documentation-standards.md`: every public function docstringed; every README command verified.
- `ui-ux-guidelines.md`: empty/loading/error states mandatory; shadcn tokens; a11y ≥ 95.

**`commands/*.md`** — each defines purpose, inputs, expected behavior, step-by-step execution, output format:
- `/review` — run lint+type+tests, summarize diffs, flag risks.
- `/scaffold` — generate a new package/route/component to the repo's conventions.
- `/test` — run the relevant test tier and report real coverage.
- `/debug` — reproduce, isolate, hypothesize, fix, add a regression test.
- `/deploy` — `docker compose` bring-up + health verification.
- `/ship` — run the full Definition-of-Done checklist, then write the commit.

---

## 9. STEP 5 — Skills (reusable, composable, one job each)

Each `skills/<name>/SKILL.md` defines: name, when it triggers, scope, inputs, outputs, step-by-step behavior, quality bar, common mistakes. **Bind each to this build** — a skill that reads like a generic tutorial has failed.

- **data-generation** — triggers on "generate faxes / seed data." Procedure: Synthea run → referral-case filter → template render → packet assemble → degrade → ground-truth emit. Quality bar: difficulty=1.0 yields Tesseract WER ≥ 0.25 on ≥30% of pages. Mistake to avoid: LLM-generating a "PDF that looks plausible" instead of rendering real templates.
- **schema-design** — Pydantic + FHIR R4 + DuckDB/Postgres schema authoring; US Core profile alignment.
- **backend-api** — FastAPI route + service + DTO + test, to `api-conventions.md`.
- **frontend-ui** — shadcn component with empty/loading/error states + Vitest test.
- **fhir-mapping** — extraction dict → FHIR R4 `Bundle`, two-layer validation, retry-with-hint loop.
- **verifier-rules** — author/validate a YAML rule + fixture; zero code change to add a rule.
- **test-writing** — pick the right tier, hit the coverage floor, property-test deterministic transforms.
- **e2e-validation** — Playwright golden path + 3 named failure paths.
- **observability** — wire an OTel span + Langfuse trace to a new pipeline node.
- **debugging** — reproduce → isolate → fix → regression test.
- **code-review** — diff against `rules/`, check coverage delta, flag risks.
- **refactor** — behavior-preserving change with test proof.
- **deployment** — compose bring-up + health checks + seed.
- **release** — version bump, changelog from Conventional Commits, tag.
- **documentation** — keep docs synced to code; verify commands.

---

## 10. STEP 6 — Hooks (shell, deterministic, 100% enforcement)

Each `hooks/*.sh` is real and executable, wired in `.claude/settings.json`. Exit 0 = allow, non-zero = block.
- **validate-code.sh** — PreToolUse-ish: runs `ruff check` + `mypy` + `tsc --noEmit` on staged files; blocks on failure.
- **post-edit-format.sh** — PostToolUse: `ruff format` + `prettier --write` on edited files.
- **block-sensitive-writes.sh** — blocks writes to `.env`, `*.pem`, `secrets/`, `.git/`.
- **run-tests-before-merge.sh** — runs the affected test tier; blocks merge on red.
- **check-no-secrets.sh** — greps staged diff for key patterns (AWS, JWT, `api_key=`); blocks on match.

---

## 11. STEP 7 — Memory (persistent across sessions)

- **project-context.md** — mission, users, the locked stack, the "verifier+eval are sacred" doctrine, success criteria.
- **decisions.md** — running log mirroring the ADRs, with tradeoffs.
- **progress.md** — phase-by-phase status, updated by the planner agent after each gate. This is how a fresh Claude Code session resumes coherently.
- **known-issues.md** — every shortcut, deferral, and failing test, with reason + file/line. Honesty over optics.

---

## 12. STEP 8 — Workflows (one file replaces ~10 prompts)

Each `workflows/*.md` defines: trigger, required skills, involved agents, step-by-step execution, checkpoints, expected outputs.
- **feature-build.md** — planner→architect→engineer(s)→qa→reviewer, using scaffold/test/code-review skills.
- **bug-fix.md** — debug skill → regression test → review.
- **code-review.md** — code-review skill + security-reviewer agent, coverage-delta gate.
- **release-cycle.md** — release skill, Definition-of-Done check, tag.
- **data-refresh.md** — data-generation skill, reseed, eval baseline recompute.
- **testing-cycle.md** — full pyramid run + eval gate + coverage report.

---

## 13. Phase Gates (the actual build — each is a hard gate)

> Full per-phase acceptance criteria below. **Do not advance until green and committed.**

**Phase 0 — Bootstrap.** Repo + layout + uv/pnpm workspaces + pre-commit + `docker compose up` brings up Postgres, Redis, MinIO, Ollama, Langfuse, Jaeger (all healthy) + `scripts/verify_install.sh` exits 0 + empty CI passes. Also create all workspace files from Sections 7–12 in skeleton form now, so subsequent sessions have them. *Commit:* `chore: bootstrap monorepo + claude code workspace`.

**Phase 1 — `fax_forge`.** Synthea adapter → 3 referral templates (cardiology/ortho/GI) + 2 insurance-card templates + SOAP note + fax cover → packet assembler (randomized order, optional missing/duplicate pages) → degradation pipeline (skew, noise, JPEG recompress, scan-line drops, contrast jitter) → CLI `python -m fax_forge.generate --n 500 --difficulty mixed --seed 42`. **Gate:** 500 packets <10min; paired JSONSchema-valid ground truth; difficulty=0 clean, difficulty=1 real degradation (WER ≥0.25 on ≥30% pages); coverage **≥95% line / ≥90% branch**; hypothesis determinism tests; package README. *Commit:* `feat(fax_forge): synthetic faxed-referral packet generator`.

**Phase 2 — Ingestion + OCR.** `POST /api/v1/intakes` (multipart, magic-byte validation, 50MB cap) → MinIO + RQ enqueue → OCR worker (Tesseract, PaddleOCR fallback under confidence threshold) → page classifier (`referral_letter|insurance_card|clinical_note|fax_cover|unknown`). **Gate:** idempotent worker; integration test processes a Phase-1 packet <60s; coverage **≥90%/85%**; OTel traces per stage. *Commit:* `feat(api,pipeline): ingestion + OCR worker + page classifier`.

**Phase 3 — Extraction + FHIR Mapping.** LangGraph DAG: classify → fan-out extractors (patient, coverage, referring provider, referred-to provider, conditions, service request) → `fhir_map` (assemble R4 transaction Bundle, `fhir.resources` schema + HAPI business validation) → on failure, retry-with-hint (max 2) → persist|reject. **Gate:** US Core 6.1 profiles where applicable; schema+HAPI valid for ≥95% of clean packets; coverage **≥88%/80%**; Langfuse trace per node; golden-path test exact-matches `Patient.name`, `birthDate`, `Coverage.subscriberId`, `ServiceRequest.code`. *Commit:* `feat(pipeline,fhir_mapper): langgraph extraction + FHIR R4 mapping`.

**Phase 4 — Verifier Gate.** `verifier/rules/default.yaml` (≥15 rules: ISO-8601 dates, payer-regex subscriber IDs, ICD-10/SNOMED/CPT vocab membership, NPI Luhn check, non-empty conditions rule…) validated by JSONSchema at load → evaluator emits per-rule pass/fail with evidence pointer (page+bbox+value) → returns `accept|accept_with_warnings|reject`. **Gate:** coverage **≥95%/90%**; hypothesis commutativity test (rule order doesn't change verdict); adding a rule needs zero code change; CLI `python -m verifier check <bundle> --rules <file>`. *Commit:* `feat(verifier): YAML-configurable deterministic rule engine`.

**Phase 5 — Backend API.** Endpoints: list/detail intakes, bundle download, verification result, retry, health (liveness+deps), metrics (Prometheus). **Gate:** OpenAPI at `docs/openapi.json`; every endpoint happy + ≥1 failure test; write endpoints rate-limited 60/min/IP; coverage **≥90%/85%**. *Commit:* `feat(api): full intake CRUD + verification surface`.

**Phase 6 — Operator Console.** Pages: dashboard (throughput, accept/warn/reject over time), intake list (sort/filter), intake detail (split-pane: PDF left, FHIR bundle right, verifier results with click-to-jump-to-evidence), raw OCR+bbox overlay, read-only rules explorer, seeded login. **Gate:** Lighthouse Perf ≥80 / a11y ≥95 / BP ≥90 on detail page; Playwright E2E login→upload→poll→bundle→evidence; Vitest coverage **≥80% line** on components+lib; `tsc --noEmit` clean; dark mode works. *Commit:* `feat(web): operator console with PDF viewer + verifier evidence linking`.

**Phase 7 — Eval Harness + CI Gate.** `eval_harness` runs the pipeline over a fixed 50-packet slice (seed=7, distinct from train) → metrics: per-FHIR-field F1, bundle acceptance rate, verifier precision/recall vs ground-truth verdicts, p50/p95 latency → HTML + `summary.json` → `.github/workflows/eval-gate.yml` fails PRs if acceptance drops >3% abs, field F1 drops >5% abs, or p95 rises >25%. **Gate:** baseline stored in `eval_harness/baselines/baseline.json`; CI gate <8min; coverage **≥85% line**. The eval slice is **sacred** — only `fax_forge` produces it. *Commit:* `feat(eval_harness): CI-gated regression evaluation`.

**Phase 8 — Observability + Seed + Handoff.** `scripts/seed.sh` (idempotent: migrate → generate 100 demo packets → process → seed dashboard); Langfuse dashboards exported to `infra/langfuse/dashboards/`; Jaeger deep-link from intake detail; `docs/runbooks/` + `docs/architecture.md` + working 90-second README quickstart. **Gate:** clean-clone `git clone && cp .env.example .env && docker compose up && ./scripts/seed.sh` yields a working demo <15min; every README command verified. *Commit:* `chore: observability dashboards + seed + runbook`.

---

## 14. STEP 14 — Testing Discipline (coverage floors — CI fails below)

| Package | Line | Branch |
|---|---|---|
| `fax_forge` | 95% | 90% |
| `verifier` | 95% | 90% |
| `fhir_mapper` | 90% | 85% |
| `pipeline` | 88% | 80% |
| `eval_harness` | 85% | 75% |
| `apps/api` | 90% | 85% |
| `apps/web` (components+lib) | 80% | — |

Test pyramid: unit (most) · integration (real Postgres/Redis/Ollama) · E2E (golden path + 3 named failure paths: corrupt PDF, empty-OCR page, verifier-reject) · property-based (every deterministic transform) · eval (the CI gate). **Forbidden:** skips without an `xfail` reason + `known-issues.md` entry; filler tests; tests that still pass when the implementation is deleted. **Do not claim 100% coverage** unless coverage tooling proves it — report actual numbers.

---

## 15. STEP 17 — Final Validation Checklist (Definition of Done)

```
[ ] Requirements extracted (REQUIREMENTS.md, product-overview.md)
[ ] Architecture documented (architecture.md + ADRs)
[ ] Claude Code workspace built (CLAUDE.md, CLAUDE.local.md, AGENTS.md, mcp.json)
[ ] rules/ created and real        [ ] commands/ created and real
[ ] skills/ created, IntakeForge-specific
[ ] agents/ created with handoff + escalation rules
[ ] hooks/ created and executable  [ ] memory/ created and populated
[ ] workflows/ created
[ ] Data generation works + reseeds deterministically
[ ] DB initializes; migrations run
[ ] Backend runs; frontend runs; frontend connects to backend
[ ] Core workflows work end-to-end (upload → bundle → verify → evidence)
[ ] All test tiers pass; coverage floors met; real numbers reported
[ ] Eval baseline computed; CI eval-gate green on main
[ ] README accurate; every command verified
[ ] No broken buttons, missing imports, or runtime errors
[ ] No unexplained `type: ignore` / `as any` / `eslint-disable`
[ ] docs/MORNING_HANDOFF.md complete and honest
```

If any item fails, **do not weaken it to pass** — record the failure in `MORNING_HANDOFF.md` under "What did not finish."

---

## 16. STEP 18 — Morning Handoff (`docs/MORNING_HANDOFF.md`) — required

In this order:
1. **What runs** — exact start commands + URLs (`localhost:3000`, etc.).
2. **What's tested** — per-package coverage from the actual CI run (no estimates).
3. **What's deferred** — every skip, with reason + file/line.
4. **Eval baseline** — field F1, bundle acceptance, p95 latency from the actual run.
5. **Architecture diff** — any deviation from this directive, linked to its ADR.
6. **First three demo moves** — specific clicks in order, with screenshots in `docs/demo_screens/`.
7. **The single weakest part** of the system and why. Be brutally honest — this is the operator's first read.

Then provide a final delivery summary covering: what was built, major features, repo structure, tech stack, how the Claude Code workspace works, agents created, skills created, hooks created, workflows created, run/seed/test instructions, coverage summary, known limitations, next improvements, and a concise 5-minute demo script.

---

## 17. Time Budget (~8h, soft)

| Phase | Budget |
|---|---|
| 0 Bootstrap + workspace skeleton | 35 min |
| 1 fax_forge | 90 min |
| 2 Ingestion + OCR | 60 min |
| 3 Extraction + FHIR | 90 min |
| 4 Verifier | 45 min |
| 5 Backend API | 45 min |
| 6 Frontend | 75 min |
| 7 Eval + CI gate | 45 min |
| 8 Obs + seed + runbook | 30 min |
| Buffer / fixes / handoff | 45 min |

If behind: cut Phase 6 scope first (fewer pages, no dark mode), then defer the eval-gate **workflow file** (keep the harness). **Never** cut testing, the verifier, or the handoff. The workspace files (skills/agents/hooks/memory/workflows) are written in skeleton at Phase 0 and fleshed out as their corresponding code lands — they are not optional, but they grow with the build rather than blocking it.

---

## 18. First Actions

1. Read this document fully — do not skim.
2. Create the repo at `~/intakeforge/`.
3. Persist this file as `CLAUDE.md`'s companion; copy it to `docs/decisions/0000-build-directive.md` for the record.
4. Write `ADR-0001` confirming the locked stack.
5. Build the Phase-0 workspace skeleton (all of Sections 7–12 in skeleton form) **and** the running infra, then begin Phase 1.
6. Update `memory/progress.md` after every gate.

Build something that would survive a code review at Commure.
