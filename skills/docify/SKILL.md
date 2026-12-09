---
disable-model-invocation: true
name: docify
description: Audits any codebase for a doc/architecture/memory/flow system, scores it against the canonical 20-point standard, and either upgrades the existing system or builds one from scratch. Documents every end-to-end flow (what the app does) alongside domains (where code lives). Stack-agnostic — emits a machine-readable profile (`docs/_stack.json`) for downstream skills and tools. Handles new projects, existing systems, alternative naming conventions, monorepos, and maintenance/drift detection. Triggers on "/docify" command.
license: MIT
metadata:
  author: builtbynauroz
  version: "3.1.1"
---

# Docify

Installs or upgrades a project's Claude documentation system — CLAUDE.md lookup protocol, ref files, memory files, flow files, architecture files, and TREE.md — to maximise efficiency, minimise hops, and eliminate all searching.

Two axes: **domains are nouns** (where code lives) · **flows are verbs** (what the app does end to end). Flows are the entry point for feature work and bug triage.

One economy law: **CLAUDE.md is the only always-loaded file** — its tokens are paid every request, so anything only *some* requests need is relocated to a layer the protocol retrieves, never left in the entry point and never deleted.

## Subcommands

| Invocation | Does |
|---|---|
| `/docify` | Audit → score → build/upgrade/maintain (condense included as Phase 10.5) |
| `/docify condense` | Condense pass only — inventory, compress, prove losslessness, re-score C10. Touches no other layer. |

## Reference Files

| File | When to read |
|---|---|
| `references/audit.md` | Always first — detect what exists, classify the pattern |
| `references/scoring.md` | Score the existing system on 10 criteria (20 points) |
| `references/setup.md` | Build from scratch, replace, upgrade, migrate, or handle monorepos. Includes Phase 6.5 (flows), Phase 10.5 (condense), Phase 11 (emit `_stack.json`) and Phase 12 (self-score gate) which run on **every** setup/replace/upgrade. |
| `references/flows.md` | Flow format law, closed effect vocabulary, entry-point discovery greps, integrity rules — read before Phase 6.5 and before scoring C8/C9 |
| `references/condense.md` | Token budget, the every-request test, T1–T9 transformation catalog, sacred list, two losslessness gates — read before Phase 10.5, `/docify condense`, and before scoring C10 |
| `references/hooks.md` | Complete `docify_hooks.py` source + `settings.json` wiring — emits `[ref hint]` · `[flow hint]` · `[flow gap]` on source edits and `[flow cap]`/`[flow law]`/`[flow wiring]` on flow edits. Read in Phase 9. |
| `references/templates.md` | Exact CLAUDE.md, ref, memory, flow, `_index.md`, `_format.md`, TREE.md, architecture templates (CLAUDE.md template includes the `<!-- docify-spec: 3.1 -->` stamp) |
| `references/maintenance.md` | Already-docified project — detect and patch drift, including flow drift, entry-point growth, `_stack.json` currency, and spec-version migration |
| `references/output.md` | Always last — format the completion report |

## Quick Decision Guide

```
/docify invoked
  → ALWAYS read: audit.md + output.md

  → No system found (Pattern E)?
      → setup.md + flows.md + templates.md → full build (Phases 1–12)

  → System found, score 0–9?
      → scoring.md + setup.md + flows.md + templates.md → full replace (Phases 4–12)

  → System found, score 10–14?
      → scoring.md + setup.md → targeted upgrade (failing criteria only)

  → System found, score 15–19?
      → scoring.md + setup.md → patch failing criteria, preserve rest

  → System found, spec <3.0 (no docs/flows/)?
      → flows.md + setup.md Phase 6.5 → build flow layer, wire # flows: backlinks, stamp 3.1

  → `/docify condense`, OR only C10 failing, OR CLAUDE.md >120 lines?
      → condense.md + setup.md Phase 10.5 → inventory, compress, prove losslessness (2 gates)

  → System found, score 20/20, no drift?
      → output.md → report "already optimal"

  → Already-docified project (prior /docify run)?
      → maintenance.md → drift detection + surgical patch (Check 7 = flow drift)

  → Monorepo detected?
      → setup.md "Monorepo handling" section

  → ANY project with routes, jobs, or events (any score)?
      → setup.md Phase 6.5 → create/update docs/flows/ (ALWAYS)

  → ANY frontend project (any score)?
      → setup.md Phase 10 → create/update docs/design/ (ALWAYS)

  → ANY project, end of every run?
      → setup.md Phase 10.5 → condense CLAUDE.md to budget (ALWAYS)
```

## Non-Negotiable Outcomes

After docify completes, the project must have:
- CLAUDE.md with Lookup Protocol (numbered decision tree, flow step included)
- **CLAUDE.md ≤120 lines / ~1,200 est. tokens** — condensed in Phase 10.5, with both losslessness gates passed (unit diff = zero loss · probe routing unchanged)
- **`docs/ref/_format.md`** — the write-time format law, relocated out of the entry point and pointed at from it
- **`.claude/scripts/docify_hooks.py` + `PostToolUse` wiring** — installed, not merely recommended; resolves every edited file to its ref *and its flows*, and flags entry points no flow covers
- Domain keyword→file table (8–15 domains)
- `docs/ref/<domain>.md` — file paths only, strict format, max 20 lines
- `docs/memory/<domain>.md` — invariants only, one-liners under `## Section` headers
- **`docs/flows/<actor>-<verb>-<object>.md`** — 8–15 flows, one per P0/P1 entry point, ≤40 lines / ≤12 steps, closed-set effects, mandatory `## Failure edges`
- **`docs/flows/_index.md`** — one line per flow: `` `<file>.md` — <trigger> → <terminal> ``
- **`# flows:` backlink in every participating ref file** — bidirectional wiring, not optional
- `docs/architecture/<name>.md` — deep reference for subsystem internals (never restates a flow's sequence)
- `docs/TREE.md` — accurate directory map with file counts
- **`docs/_stack.json`** — machine-readable stack profile (schema in setup.md Phase 11) — **always**, every project
- **`docs/design/tokens.md`** — color tokens, typography, radius, gradients (frontend projects)
- **`docs/design/patterns.md`** — component patterns, brand identity, design-skill activation guide (frontend projects)
- **`docs/ref/design.md`** — design domain in ref + memory (frontend projects)
- **`## Design (UI/UX)` section in CLAUDE.md** — design-skill trigger condition + context (frontend projects)
- Universal domains created where applicable: `infra` (if IaC exists) · `ai` (if LLM lib imported) · `jobs` · `globals`
- Generated files excluded from all ref files (Prisma client, codegen output, etc.)
- Sub-domain pattern applied for any domain that would exceed 20 ref lines
- Structured completion report (see output.md)
- Zero searching required for any task
- `_stack.json` validation gate passed (parseable JSON, all required fields, verify command resolves, domains match CLAUDE.md table, `flows[]` matches `docs/flows/`)
- `<!-- docify-spec: 3.1 -->` stamp present as first line of CLAUDE.md (used for future migration detection)
- Phase 12 self-score gate passed: 20/20 verified against the actual written files. If <20, an explicit partial-completion report is shown — never claim 20/20 without verification.
- Memory files contain only **evidence-based** entries (each backed by a discovery-scan hit), or an explicit empty-stub if the scan returned no hits. Never fabricated.
- Flows are traced from real entry points — every step read out of the handler, never inferred from a filename. A flow that can't be traced isn't written.
- Every P0 path (money · auth · external system of record · deletion) has a flow; no P2 path (single-domain CRUD) has one.
- Condensing **relocates, never deletes** — every functional unit removed from CLAUDE.md is verified present at its destination before removal. A unit that can be neither kept, relocated, provably merged, nor sourced as a default is restored. Zero functionality lost is a gate, not an aspiration.
