# Docify — Scoring Rubric

Score the existing system on 10 criteria. Max score = 20. Each criterion: 0 (fail), 1 (partial), 2 (pass).

C8 and C9 score the **flow layer** (`references/flows.md`). If Phase 6.5 skip conditions apply — a pure library/SDK with no runtime entry points, a config-only repo, or a single-command CLI — score both **N/A** and use a max of 16. Say so explicitly; never silently rescale.

C10 scores **always-loaded cost** (`references/condense.md`). C1–C9 measure whether Claude can find things; C10 measures what finding them costs on every request. A 400-line CLAUDE.md can satisfy C1–C9 perfectly and still burn 4,000 tokens per turn.

---

## Criterion 1 — Hop count (target: ≤2 per task)
How many files does Claude open to get everything needed for a typical task?

- **2** — CLAUDE.md (always loaded) + ref + memory = 2 intentional reads
- **1** — 3 reads but all deterministic (no searching)
- **0** — requires grep, directory browsing, or >4 reads to orient

---

## Criterion 2 — Search stops (target: 0)
Does Claude need to search/grep/browse to find relevant files?

- **2** — zero searching; every file path comes from a doc
- **1** — occasional grep needed for edge cases
- **0** — regular searching required to find files

---

## Criterion 3 — Lookup determinism (target: keyword table + decision tree)
Can Claude mechanically match a user prompt to the right files?

- **2** — keyword→file table in CLAUDE.md + explicit Lookup Protocol with numbered steps
- **1** — keyword table exists but no explicit decision tree (memory/architecture triggers unclear)
- **0** — no table; Claude must infer which file to read

---

## Criterion 4 — Token efficiency (target: ref <20 lines, memory = one-liners)
Are the doc files themselves lean?

- **2** — ref files are file paths only (<20 lines, or sub-domain pattern applied for large domains); memory files are terse one-liners under headers; generated files excluded from ref
- **1** — some prose/bloat in ref or memory but mostly terse; or ref >20 lines but no sub-domain pattern applied
- **0** — ref files contain paragraphs; memory mixed with file paths; no size discipline

---

## Criterion 5 — Format discipline (target: strict ref/memory separation)
Is there a clear, enforced rule for what goes in ref vs memory vs architecture?

- **2** — format law documented in CLAUDE.md; ref = paths only; memory = invariants only; violation is visually obvious
- **1** — separation exists but not enforced; invariants leak into ref files
- **0** — no separation; one big doc file or everything mixed

---

## Criterion 6 — Memory coverage (target: all domains have memory files)
Are non-obvious invariants, gotchas, and constraints captured?

- **2** — every domain has a memory file with genuine non-obvious facts
- **1** — some domains have memory files; others missing
- **0** — no memory files; or memory files contain only obvious facts

---

## Criterion 7 — Cross-domain wiring (target: `# touches:` on all relevant files)
When a task touches multiple domains, does Claude know automatically?

- **2** — `# touches:` cross-references in ref files; `# deep context:` memory pointers
- **1** — some cross-references exist but incomplete
- **0** — no cross-references; Claude must guess related domains

---

## Criterion 8 — Flow coverage (target: every P0/P1 entry point has a flow)
Can Claude answer "what happens end to end when a user does X" without reading source?

- **2** — `docs/flows/` + `_index.md` exist; every money/auth/external/job/multi-domain entry point maps to exactly one flow; each flow ≤40 lines, ≤12 steps, closed-set effects, non-empty `## Failure edges`
- **1** — flows exist but P0/P1 entry points are missing (webhooks, cron, queue consumers commonly skipped), or flows are prose without a step table, or failure edges are absent
- **0** — no flow layer; end-to-end behaviour must be reconstructed by reading handlers

---

## Criterion 9 — Flow↔ref integrity (target: bidirectional, no dangling links)
Given a file being edited, does Claude know which end-to-end paths it participates in?

- **2** — every participating ref carries a `# flows:` line; every flow's `# domains:` names real table domains; every flow appears in `_index.md`; every `# calls:` resolves
- **1** — flows link down to domains but refs have no `# flows:` backlink (one-directional), or `_index.md` is stale
- **0** — no wiring; flows are orphan documents

---

## Criterion 10 — Entry-point economy (target: CLAUDE.md ≤120 lines, every line needed on every request)
What does the always-loaded file cost per turn, and is every line earning it?

- **2** — CLAUDE.md ≤120 lines (~1,200 est. tokens) **and** every line passes the condense.md test: no domain-specific rules, no write-time format law, no onboarding prose, no restated defaults
- **1** — 121–200 lines, **or** ≤120 lines but still carrying content that belongs in memory / `ref/_format.md` / TREE.md / README
- **0** — >200 lines, or the entry point contains tutorials, changelogs, code examples, or setup instructions

Score C10 = 1, never 0, when the file is over budget *because* keeping a line was required by C3/C7/C8 — note the reason.

---

## Score interpretation

| Score | Verdict | Action |
|---|---|---|
| 20 | Perfect | Leave it |
| 15–19 | Good | Targeted upgrade of failing criteria only |
| 10–14 | Partial | Major upgrade — rewrite CLAUDE.md, fix ref/memory format, build flow layer |
| 0–9 | Poor | Full replace |
| No system | — | Full setup from scratch |

A system built before spec 3.0 has no flow layer and therefore caps at 16/20 — that is an **upgrade**, not a failure. Report it as "16/20 — flow layer missing (pre-3.0 system)".

C10 is the one criterion a *hand-grown* system fails hardest and a docify-built one passes by default — a 500-line artisanal CLAUDE.md typically scores 0 here while scoring 1–2 on several others.

---

## How to score — what to actually check per criterion

Read CLAUDE.md + 2 ref files + 2 memory files + `docs/flows/_index.md` + 1 flow file. For each criterion, here's exactly what to look for:

**C1 — Hop count:** Mentally simulate a task. "Fix a bug in payments." Steps: open CLAUDE.md → find payments in table → open ref/payments.md → open memory/payments.md. Count = 2. If you'd also need to open an architecture file just to find which files exist = 3 hops = score 1. If there's no table and you'd grep = score 0.

**C2 — Search stops:** Pick a specific file you'd need (e.g., `authController.js`). Can you find it purely by reading doc files, with no shell commands? If yes = 2. If you'd need `find . -name "*auth*"` or `grep -r` to locate it = 0.

**C3 — Lookup determinism:** Does the entry point have a numbered protocol AND a keyword table? Check: is there a `## Lookup Protocol` or equivalent with numbered steps? Is there a markdown table mapping keywords → files? Both = 2. Table only (no numbered steps, memory/architecture triggers unclear) = 1. Neither = 0.

**C4 — Token efficiency:** Count lines in 2 ref files. Look for sentences (prose = fail). Open memory files — do any lines contain file paths? Check if generated files (Prisma client, codegen output) appear in ref. All clean = 2.

**C5 — Format discipline:** Is the ref/memory law documented in the entry point? Open 1 ref file — does any line say what the code does (prose) rather than just naming the file? Open 1 memory file — does any line contain a file path? Law undocumented + violations present = 0.

**C6 — Memory coverage:** List all domains from the entry point table. For each domain, check whether a memory-equivalent file exists. All present with genuine non-obvious facts = 2. Some missing or files contain only obvious facts = 1. Nothing = 0.

**C7 — Cross-domain wiring:** Open ref files for domains you know interact (e.g., payments + sales + stock). Do they have `# touches:` lines pointing to related domains? Do they end with `# deep context:`? All cross-domain refs wired = 2. Some present but incomplete = 1. None = 0.

**C8 — Flow coverage:** Run the P0/P1 entry-point greps from `references/flows.md` Step 1. Count the hits, count the files in `docs/flows/`. Every P0/P1 hit must map to one flow. Then open one flow: `wc -l` ≤40, step table present, ≤12 rows, every Effect from the closed set, `## Failure edges` non-empty. Full coverage + format clean = 2. Coverage gaps or prose-instead-of-table = 1. No `docs/flows/` = 0.

**C9 — Flow↔ref integrity:** Pick one flow. For each name on its `# domains:` line: does that domain exist in the CLAUDE.md table, and does `docs/ref/<domain>.md` carry a `# flows:` line naming this flow back? Then check the flow appears in `_index.md` and every `# calls:` target exists. All six integrity rules hold = 2. Down-links only, no `# flows:` backlinks = 1. Orphan flows = 0.

**C10 — Entry-point economy:** `wc -l CLAUDE.md`. Over 200 = 0 immediately. Under 120, keep reading: does any line name a single domain (belongs in that domain's memory)? Does the format law run more than one line (belongs in `ref/_format.md`)? Any install steps, code blocks, changelog entries, or "you should always…" restatements of model defaults? Clean at ≤120 = 2. Over budget, or under budget with movable content = 1.

---

## Functional equivalents — score the concept, not the name

Don't penalize for different syntax or naming. Map to the concept and score that:

| What they have | Equivalent concept | Score it as |
|---|---|---|
| Prose cross-ref: "see auth for token details" | Incomplete `# touches:` | C7 = 1 — exists but not machine-readable |
| README with "how to navigate" instructions | Lookup Protocol | C3 = 1 if no keyword table alongside it |
| `context/` files with file paths only | `docs/ref/` | Score content quality, not directory name |
| Inline comments linking to related files | `# touches:` | C7 = 1 — partial wiring |
| `.cursorrules` with domain sections | CLAUDE.md with table | C3 = 1 if no numbered decision steps |
| `notes/` files with one-liner facts | `docs/memory/` | Score for genuine non-obvious content |
| Single large file with everything | No separation | C4 = 0, C5 = 0, C3 = 0 unless it has a keyword section |
| `architecture/*_flow.md` with a real step sequence | `docs/flows/` | C8 = 1 — content exists but noun-first, unbounded, no `_index.md` |
| Mermaid sequence diagrams in docs | `docs/flows/` | C8 = 1 — readable but no domain/effect mapping, no failure edges |
| OpenAPI/Swagger spec | Entry point inventory, not flows | C8 = 0 — lists endpoints, says nothing about what happens across domains |
| E2E test suite (Playwright/Cypress) | Flow evidence, not flow docs | C8 = 1 only if a doc maps tests → paths; tests alone = 0 |

---

## Criterion-to-action mapping

When a criterion fails, here is the specific fix — not the score range, the criterion:

| Failing criterion | Specific action |
|---|---|
| **C1** hop count >2 | Add domain table to CLAUDE.md; verify ref files contain enough to orient without architecture |
| **C2** searching required | Create ref files for all domains; every file path must be reachable from CLAUDE.md table |
| **C3** no determinism | Add numbered `## Lookup Protocol` to CLAUDE.md; add keyword→file table if missing |
| **C4** bloated files | Strip prose from ref → move to memory; apply sub-domain pattern if ref >20 lines; remove generated file entries |
| **C5** no format law | Add `## Doc Maintenance` section to CLAUDE.md with explicit ref/memory rules; audit all files for violations |
| **C6** memory gaps | Create `docs/memory/<domain>.md` for every domain missing one; read source files to populate — never guess |
| **C7** no wiring | Add `# touches:` to every ref file that shares data with another domain; add `# deep context:` as last line of every ref file |
| **C8** flow gaps | Run setup.md Phase 6.5 — enumerate entry points (webhooks/cron/queues included), write a flow per P0/P1 hit, create `docs/flows/_index.md`, split any flow over 40 lines or 12 steps |
| **C9** flows unwired | Add `# flows:` to every participating ref; correct `# domains:` names to match the CLAUDE.md table; add missing `_index.md` rows; resolve dangling `# calls:`; sync `_stack.json` `flows[]` |
| **C10** over budget | Run setup.md Phase 10.5 — inventory functional units, apply T1–T9, relocate rather than delete, pass the unit-diff and probe-routing gates |

---

## Pattern-typical scores (quick calibration)

Use these to sanity-check your score before acting:

| Pattern | Expected score | Which criteria typically fail |
|---|---|---|
| A — Single large file | 0–4 | C2, C3, C4, C5, C7, C8, C9, C10 fail; C6 may pass if file has good invariants |
| B — Memory bank only | 4–7 | C1, C2, C3, C7, C8, C9 fail; C4 partial; C5 partial; C6 and C10 usually pass |
| C — Similar structure, different names | 4–14 | C3 fails if no Lookup Protocol; C7/C8/C9 often fail; C10 depends on how much prose crept in |
| D — Exact structure, pre-3.0 (no `docs/flows/`) | 10–16 | C8 = 0 and C9 = 0 by definition; C7 next most common failure |
| D — Exact structure, spec 3.1 | 16–20 | C9 most common failure (`# flows:` backlinks skipped); C8 if webhooks/cron missed |
| Mixed (CLAUDE.md + separate memory/) | 6–11 | C3, C5, C7, C8, C9 likely fail; evaluate each layer independently |
| Hand-grown 300–600 line CLAUDE.md | 4–12 | C10 = 0 always; C4 = 0; the rest varies — this is the biggest condense win |

If your score doesn't land in the expected range for the detected pattern, re-read the files — you likely missed something or scored a functional equivalent too harshly.
