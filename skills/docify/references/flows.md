# Docify — Flows

Domains are **nouns** (where code lives). Flows are **verbs** (what the app does). Flows are the entry point for feature work and bug triage — the layer that answers "what actually happens, end to end, when a user does X".

---

## What a flow is

One triggerable path with:
- an **actor** (who or what starts it)
- a **trigger** (the concrete entry point — route, event, cron, handler)
- **ordered steps** across domains, each with exactly one effect
- **failure edges** (where it breaks and what compensates)
- a **terminal state** (the observable end condition)

## Flow vs architecture file — the boundary

Without this rule the two layers collapse into each other. Enforce it.

| | Named | Answers | Size |
|---|---|---|---|
| `architecture/socket.md` | noun-first, subsystem | "how does this machine work" | long, deep-dive |
| `flows/patient-books-appointment.md` | verb-first, actor + action | "what happens when someone does this" | ≤40 lines, ≤12 steps |

A flow **never explains internals** — it names steps and points at refs. If you are writing how something works, it belongs in `docs/architecture/`. If you are writing where code lives, it belongs in `docs/ref/`. If you are writing a surprise, it belongs in `docs/memory/`.

## What is NOT a flow

- Single-domain CRUD with no external call, no job, no state transition — the ref file already covers it
- A subsystem, a module, or a library wrapper
- A UI screen (unless the screen submits something — then the flow is the submission, not the screen)
- A test plan or a checklist

**Anti-bloat rule:** a flow must cross ≥2 domains, OR have an external side effect, OR enqueue a job, OR move a state machine. If none apply, do not write one.

---

## File format law — `docs/flows/<actor>-<verb>-<object>.md`

Names are verb-first and kebab-case: `patient-books-appointment`, `admin-refunds-order`, `webhook-settles-payment`. Never noun-first (`appointments.md` is a domain, not a flow).

```markdown
# Patient books appointment
trigger: POST /api/appointments (web · mobile)
actor: patient (authenticated)
terminal: appointment.status = confirmed · confirmation email queued

| # | Step | Domain | Effect |
|---|---|---|---|
| 1 | validate slot availability | appointments | read |
| 2 | hold slot (5 min TTL) | appointments | cache |
| 3 | authorize payment | payments | external: Tyro |
| 4 | persist appointment | appointments | db tx |
| 5 | enqueue confirmation | notifications | job: sendBookingEmail |

## Failure edges
3 declines → slot released, no record written
4 throws after 3 → payment voided by `voidStale` cron (15 min window)

# domains: appointments · payments · notifications
# calls: flows/payment-authorize.md
# deep context: docs/memory/appointments.md
```

**Required lines, in this order:** `# <Title>` · `trigger:` · `actor:` · `terminal:` · step table · `## Failure edges` · `# domains:` · optional `# calls:` · `# deep context:`.

**Rules:**
- Max 40 lines, max 12 steps. Over either → split via `# calls:`
- Every step names a domain that exists in the CLAUDE.md table
- Every step has exactly **one** effect — two effects means two steps
- No code snippets, no function bodies, no internals
- `## Failure edges` is mandatory. If a flow genuinely cannot fail, write `none — read-only path`
- `# deep context:` is always the last line

## Effect vocabulary (closed set)

Determinism matters more than expressiveness. Use only these:

| Effect | Meaning |
|---|---|
| `read` | query only, no mutation |
| `db write` | single insert/update/delete |
| `db tx` | multi-statement transaction — a rollback boundary |
| `cache` | Redis/in-memory write, hold, or invalidation |
| `event` | emits an event/socket message others subscribe to |
| `job: <name>` | enqueues background work — always name the job |
| `external: <service>` | third-party API call — always name the service |
| `state: A → B` | explicit status/state-machine transition |
| `auth` | authorization decision or session mutation |
| `file` | upload / storage write |
| `render` | returns UI or a redirect (terminal steps only) |

## Composition

`# calls:` links a flow to a sub-flow instead of inlining it. Use when a step sequence is reused by 2+ flows (payment authorization, notification fan-out, file ingestion) or when a flow exceeds 12 steps.

The called flow is a **complete flow in its own right** — it has its own trigger, terminal, and failure edges. Never split a flow into arbitrary halves just to fit the cap; split at a real boundary.

---

## `docs/flows/_index.md` — the lookup entrypoint

One line per flow, grouped by actor. This is what Claude reads first — keep it scannable.

```markdown
# Flows
> Verb axis. Domains say where code lives; flows say what the app does.

## Patient
`patient-books-appointment.md` — POST /api/appointments → appointment confirmed + email queued
`patient-cancels-appointment.md` — DELETE /api/appointments/:id → slot released + refund issued

## Admin
`admin-refunds-order.md` — POST /api/orders/:id/refund → order.status = refunded + Tyro refund

## System
`webhook-settles-payment.md` — POST /webhooks/tyro → payment.status = settled + receipt sent
`cron-voids-stale-holds.md` — every 5 min → expired holds released + payments voided
```

Format: `` `<file>.md` — <trigger> → <terminal> ``. Nothing else.

---

## Discovery procedure (evidence-based — never invent a flow)

Same law as the memory discovery scan: every flow must trace to a real entry point in code.

### Step 1 — enumerate entry points

```bash
# HTTP — adapt to detected stack
grep -rnE "app\.(get|post|put|patch|delete)\(|router\.(get|post|put|patch|delete)\(" routes/ src/ 2>/dev/null
find src/app -name "route.ts" -o -name "route.js" 2>/dev/null          # Next.js App Router
grep -rln "^['\"]use server['\"]" src/ 2>/dev/null                      # Next.js server actions
grep -rnE "@(Get|Post|Put|Patch|Delete)\(" src/ 2>/dev/null             # NestJS
grep -rnE "(public|protected)Procedure" src/server/api/ 2>/dev/null     # tRPC
grep -rn "path\(|re_path\(" --include=urls.py . 2>/dev/null             # Django
grep -rnE "HandleFunc\(|r\.(Get|Post|Put|Delete)\(" . 2>/dev/null       # Go

# Non-HTTP — the commonly missed ones
grep -rnE "/webhook|/callback|constructEvent|verifySignature" src/ routes/ 2>/dev/null   # webhook receivers
grep -rnE "\.process\(|@Processor|worker\.on\(|Queue\(" src/ jobs/ workers/ 2>/dev/null  # queue consumers
grep -rnE "cron\.schedule|@Cron|node-cron|celery|schedule\.every" src/ 2>/dev/null       # cron
grep -rnE "socket\.on\(|io\.on\(" src/ 2>/dev/null                                       # socket handlers
grep -rnE "onSuccess|callbacks:|signIn\(|afterAuth" src/ lib/ 2>/dev/null                # auth callbacks
```

### Step 2 — rank and cap

| Priority | Entry point kind | Flow required |
|---|---|---|
| P0 | money movement · authn/authz · external system of record · data deletion | Always |
| P1 | multi-domain write · enqueues a job · webhook receiver · cron | Always |
| P2 | single-domain CRUD, no job, no external call | No — ref file suffices |

Target **8–15 flows**. Fewer than 5 means entry points were missed; more than 20 means P2 paths were written up as flows.

### Step 3 — trace each flow

For each selected entry point, read the handler and follow the call chain. Record a step whenever the code produces one of the closed-set effects. Read the actual source — never infer a step from a filename.

- Stop tracing at a call into another documented flow → record it as `# calls:` instead of inlining
- Record failure edges from `catch` blocks, early returns, and compensating jobs (`void`, `refund`, `release`, `rollback`, `retry`)
- If a flow's failure handling doesn't exist in code, write `none found in code` under `## Failure edges` — that absence is itself useful, and is often the bug

---

## Bidirectional wiring (the reverse index)

Flows are only half the value without the backlink. Both directions are mandatory.

**Flow → domain:** the `# domains:` line, plus a domain per step.

**Domain → flow:** every ref file for a domain that participates in a flow gains a `# flows:` line, placed after `# touches:` and before `# deep context:`:

```
# touches: ref/payments.md (charges on booking)
# flows: flows/patient-books-appointment.md · flows/patient-cancels-appointment.md
# deep context: docs/memory/appointments.md
```

This is what makes "I'm editing `cartController.js` — what breaks?" answerable in one hop.

## Integrity rules (checked by C9 and by maintenance Check 7)

1. Every domain named in a flow's `# domains:` line exists in the CLAUDE.md table
2. Every domain named in a flow has a `# flows:` backlink to that flow in its ref file
3. Every flow listed in a ref's `# flows:` line exists as a file in `docs/flows/`
4. Every flow in `docs/flows/` has a row in `docs/flows/_index.md`
5. Every `# calls:` target exists
6. Every P0/P1 entry point found by discovery maps to exactly one flow
