# CFEv1

**AUTONOMOUS CLOUDFLARE EVENT ENGINE** — an agent-agnostic skill that turns a single sentence
(`WHAT <sentence>`) into a complete, durable **event engine on Cloudflare Workers + D1 (Free Tier)**:
a single-flight orchestrator loop, a deduplicated queue with an explicit state machine, parallel
competing workers, bounded retries with a dead-letter path — no external broker required.

It also ships **`AUDIT`** and **`REFACTOR`** commands so existing cron jobs, polling loops, and
ad-hoc retry hacks can be measured and migrated onto the pattern incrementally, with parity
proven per event kind.

The skill is a self-contained system prompt in [`CFEv1/SKILL.md`](CFEv1/SKILL.md). It can be
loaded by any agent that supports system prompts — and ships first-class integration with the
[`skills`](https://github.com/vercel-labs/skills) CLI (`npx skills`).

---

## What it does

1. You describe the automation with **`WHAT <sentence>`** (kinds, triggers, effects). The skill
   validates it against the declared database platform and asks up to three clarifying questions
   if needed.
2. You send **`INIT`**. Inputs lock and the skill runs autonomously through its stage pipeline
   (`STAGE-100` → `STAGE-700`) to a terminal code:

| Terminal code | Meaning |
|---|---|
| `STAGE-999: SUCCESS_DELIVERY` | Engine delivered: single-flight orchestrator, idempotent emission, atomic claims, bounded retry/reaper/DLQ, tests green (incl. concurrency + crash recovery), CI-applied migrations, green validation run. |
| `BURNOUT-000: QUEUE_SAFETY_FAILURE` | Exactly-once emission or disjoint claims cannot be guaranteed on the declared platform, a required extension is unavailable without alternative, or a safety defect persists after three pivots. |

   Burnout reason codes: `DUPLICATE_EXECUTION`, `LOCK_STARVATION`, `POISON_MESSAGE_LOOP`.

3. For existing setups: **`AUDIT [scope]`** assesses orchestration/queue/workers/recovery, and
   **`REFACTOR [scope]`** migrates kind-by-kind behind characterization tests: inventory →
   characterize current behavior → lock the per-kind plan → migrate one reversible change per
   kind (exactly one emitter per kind during cutover) → prove parity (emissions, dedup, claim
   disjointness, retry/DLQ outcomes) → retire the legacy loop. Kinds that don't fit staying on
   their current mechanism are recorded as excluded by ADR, not forced onto the engine.

Because the skill usually runs without a persistent disk, it writes the resulting codebase
**directly to a GitHub repository via the GitHub API**; migrations are applied by CI, never by
hand against production from a dev shell.

---

## How the engine works

```text
ZONE 1  ORCHESTRATION (single-flight)
        scheduler tick → advisory lock → reap stale → evaluate retries
                      → scan predicates → emit deduplicated signals
ZONE 2  QUEUE & STATE MACHINE
        blocked → queued → running → succeeded | failed → (backoff) queued | dead-lettered
ZONE 3  PARALLEL EXECUTION (competing workers)
        claim batch (single conditional UPDATE … RETURNING) → dispatch → guarded write-back
ZONE 4  HANDLERS
        DB_FUNC (sync, in-Worker) | HTTP_ASYNC (fetch + signed callback) | APP_WORKER (external)
```

Non-negotiable invariants:

- **Exactly one emitter** — the orchestrator takes a transaction-scoped advisory lock
  (`pg_try_advisory_xact_lock`) and exits silently if another tick holds it.
- **Idempotent emission** — every signal carries a deterministic `idempotency_key` under a unique
  constraint; re-scans after a crash dedupe via `ON CONFLICT DO NOTHING`.
- **Atomic disjoint claims** — D1 has no `SKIP LOCKED`; workers claim via one conditional
  `UPDATE … RETURNING` statement (D1's single-writer serialization makes it atomic), stamping
  `locked_at` and incrementing `attempts` in the claim transaction; parallelism is safe by
  construction (and proven by test).
- **Bounded everything** — per-kind batch size, execution/statement timeouts, lease timeout,
  max attempts, and backoff (base/cap/jitter) are runtime configuration rows (`event_configs`),
  never hardcoded in worker code.
- **Prerequisites are signals, not polling** — an event that must wait (e.g. work that may only
  run after another event succeeds) is emitted `blocked` with dependency edges; the orchestrator
  promotes it to `queued` only when every predecessor succeeded, cascades it to the dead-letter
  state if a predecessor permanently fails, and never burns attempts or leases while waiting.
  Dependencies form a partial order — unrelated kinds still run in parallel.
- **Fail isolated** — one row's failure is captured per row and never aborts its batch.
- **Recovery by design** — crashed workers' leases expire into the reaper; exhausted messages
  park in the dead-letter state for audited, manual replay; terminal rows are archived/purged
  on a declared retention schedule.

Dispatch modes: synchronous in-database functions (per-row subtransaction + `SET LOCAL
wall-clock timeouts under the 10 ms Free CPU ceiling), async HTTP via `fetch` with an
  HMAC-signed completion callback, or external
application workers polling the same guarded claim. Ports (scheduler, lock, queue store, workers,
handlers) keep the design within verified Free Tier envelopes (5 Cron Triggers/account,
  1-minute minimum cadence, 50 queries/invocation, 500 MB database) —
verify extension availability at `INIT`, never assume it.

---

## Architecture diagram

```text
 Cron Trigger "* * * * *" (1/min, ≤5/account on Free)
        │
        ▼  scheduled(): demultiplex by schedule + kind config
 ┌──────────────────────────────────────────────────────────────┐
 │ ORCHESTRATOR (single-flight)                                │
 │  lease CAS ─▶ reap stale ─▶ readiness ─▶ retries ─▶ emit    │
 │      (deduplicated signals, ON CONFLICT DO NOTHING)          │
 └──────────────────────────────────────────────────────────────┘
        │  D1: event_queue + event_dependencies + event_configs
        ▼
 WORKERS (per kind): conditional-UPDATE claim ─▶ dispatch
        ├─ in-Worker handler (CPU-bounded)  ─▶ write-back
        ├─ fetch POST ─▶ external handler ─▶ signed callback ─▶ write-back
        └─ external poller via authenticated claim routes
        │
   failed → backoff (evaluator) → queued | dead-letter (DLQ)
   blocked (prerequisites) → queued only when predecessors succeed
```

---

## Requirements

- Any agent capable of loading a system prompt (or the `skills` CLI).
- A Cloudflare account (Workers Free) with deploy credentials; D1 database provisioned by
  migration; scheduler = one Cron Trigger (`* * * * *`) demultiplexed in `scheduled()`.
- Git transport over SSH (or HTTPS via `gh`) plus an authenticated `gh` session with `repo` and
  `workflow` scopes.
- Outbound HTTPS at `INIT` for the live docs refresh (Cloudflare Cron Triggers, Workers limits,
  D1 limits/pricing docs,
  extension docs, platform limits). Without it the run proceeds from the embedded baseline and
  records `SPEC_SOURCE=UNVERIFIED`.

---

## Installation

### One-shot (no install)

```bash
npx skills use agentic-framework-skills/CFEv1
```

### Add to a project or agent

```bash
# Project-level
npx skills add agentic-framework-skills/CFEv1
# Global / across agents
npx skills add agentic-framework-skills/CFEv1 -g --all
```

### Or load directly

Drop the contents of [`CFEv1/SKILL.md`](CFEv1/SKILL.md) as the system prompt for your agent.

---

## Usage

```
WHAT <sentence>     # describe the automation (event kinds, triggers, effects, platform)
INIT                # build the complete event engine autonomously (STAGE-100 → 700)
AUDIT [scope]       # orchestration|queue|workers|recovery — read-only assessment
REFACTOR [scope]    # migrate existing cron/polling/retry logic onto the engine, kind by kind
```

Example:

```
WHAT a durable event engine on Workers + D1 that detects overdue invoices hourly,
     deduplicates reminder signals, and dispatches each with bounded retries
INIT
```

After `INIT`, the skill emits each stage in order (`STAGE-100`, `STAGE-200`, …, `STAGE-700`)
and terminates with either `STAGE-999: SUCCESS_DELIVERY` or
`BURNOUT-000: QUEUE_SAFETY_FAILURE`.

---

## Stages produced after `INIT`

| Stage | Output |
|---|---|
| `STAGE-100` | Event kinds, trigger predicates, handler effects, platform verdict. |
| `STAGE-200` | 5W2H automation matrix with the database budget envelope. |
| `STAGE-300` | Vision/mission and durability principles as normative requirements. |
| `STAGE-400` | Queue/config/dependency schema, state machine incl. prerequisites, orchestrator predicates, per-kind config rows. |
| `STAGE-500` | Throughput/contention/tick-duration hypotheses with numeric thresholds. |
| `STAGE-600` | Simulations: concurrent claims, duplicate suppression, crash→reap, poison→DLQ, prerequisite promotion/cascade. |
| `STAGE-700` | Full delivery: migrations, functions, workers, tests, CI, DLQ/retention runbooks. |

For `REFACTOR`, the same stages run in migration mode: inventory → characterization baseline →
per-kind plan → incremental migration → parity verification.

---

## Repository layout

```text
CFEv1/               # skill folder
  SKILL.md           # the system prompt (do not edit unless evolving the skill)
README.md            # this file (you are here)
LICENSE              # MIT
.gitignore           # repository ignore rules
```

> Generated engines and their CI are written to a **new repository** for your `WHAT` at runtime
> via the GitHub API — they are not stored here.

### Contributing

Develop in a topic branch from the default branch: `git checkout -b feature/<topic> main` (or
`fix/<topic>`, `bugfix/<topic>`), then open a pull request into `main`. After review, merge and
tag on `main`:
`git tag -a vMAJOR.MINOR.PATCH -m "…" && git push origin vMAJOR.MINOR.PATCH`. Prefer plain
`git pull` — **no rebasing**.

---

## References (industry standards)

- Cloudflare Workers — Cron Triggers: <https://developers.cloudflare.com/workers/configuration/cron-triggers/>
- Cloudflare Workers — platform limits (Free Tier): <https://developers.cloudflare.com/workers/platform/limits/>
- Cloudflare D1 — limits: <https://developers.cloudflare.com/d1/platform/limits/>
- Cloudflare Queues — limits (transport variant): <https://developers.cloudflare.com/queues/platform/limits/>
- AWS Architecture Blog — exponential backoff and jitter: <https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/>
- Transactional outbox pattern: <https://microservices.io/patterns/data/transactional-outbox.html>
- Azure Architecture Center — queue-based load leveling: <https://learn.microsoft.com/en-us/azure/architecture/patterns/queue-based-load-leveling>
- Sibling skills: [SECv1](https://github.com/agentic-framework-skills/SECv1) (secret handling) ·
  [SPECv1](https://github.com/agentic-framework-skills/SPECv1) (RFC 2119 vocabulary)

---

## Author

Developed by **Jean Machuca** — [GitHub @jeanmachuca](https://github.com/jeanmachuca) ·
[Sponsor on GitHub Sponsors](https://github.com/sponsors/jeanmachuca).

---

## License

The **CFEv1 skill itself is MIT-licensed**. Generated engines declare their own licenses in their
repositories (organization default: MIT).
