# Docify — Output Format

Always produce a structured report at the end of every docify run. Format depends on what was done.

---

## Report: Full setup (new project)

```
## Docify Complete — Full Setup

**Project:** <name> (<stack>)
**Domains discovered:** <N> · **Flows traced:** <N> · **CLAUDE.md:** <N> lines / ~<N> est. tokens per request

### Created
- CLAUDE.md — `<!-- docify-spec: 3.1 -->` stamp + Lookup Protocol + <N>-row domain table
- docs/_stack.json — stack profile (specVersion 3.1)
- docs/TREE.md — directory map
- docs/ref/_format.md — write-time format law (kept out of the entry point)
- docs/ref/<domain>.md × <N> — file path indexes
- docs/memory/<domain>.md × <N> — invariant stores (evidence-backed via discovery scan)
- docs/flows/<flow>.md × <N> — end-to-end paths (<N> P0 · <N> P1) + _index.md
- docs/architecture/<name>.md × <N> — deep reference docs
- .claude/scripts/docify_hooks.py + PostToolUse wiring — verified against `<file>`: emits <signals>

### Self-score gate (Phase 12)
- Final score: <N>/20 — <pass | partial>
- Probe domain: <domain> · Probe flow: <flow>
- Criteria verified: <list any that failed and what was fixed>
- Condense (Phase 10.5): <N> → <N> lines, 0 functional units lost, routing unchanged

### Domain table
| Domain | Keywords | Ref file | Flows |
|---|---|---|---|
| <domain> | <keywords> | ref/<domain>.md | <N> |
...

### Flows
| Flow | Trigger | Terminal | Domains |
|---|---|---|---|
| <flow> | <trigger> | <terminal> | <N> |
...

### Post-setup checklist
- [ ] Run a test: give Claude a task and verify it opens the right ref file without searching
- [ ] Edit one source file and confirm the hook emits `[ref hint]` (and `[flow hint]` if that domain is in a flow)
- [ ] Verify architecture files cover all complex subsystems
- [ ] Add any non-obvious invariants you already know to the memory files
- [ ] Review flows for missed entry points — webhooks, cron, and queue consumers are the usual gaps
- [ ] Check any flow whose `## Failure edges` says `none found in code` — that's a real gap in the app, not the docs
- [ ] Check universal domains: does the project have a Dockerfile/CI/IaC? → `infra` domain. LLM library? → `ai` domain. Job queues? → `jobs` domain.
- [ ] Confirm no generated files appear in any ref file (Prisma client, codegen output, etc.)
```

---

## Report: Upgrade/replace (existing system)

```
## Docify Complete — Upgrade

**Project:** <name>
**Score before:** <N>/20 <(pre-3.0 system — no flow layer) if applicable>
**Score after:** 20/20
**Spec:** <2.1 → 3.1 | 3.0 → 3.1 | 3.1>
**Entry point:** <N> → <N> lines (~<N> est. tokens saved per request)

### What changed
- <file> — <what was done> (e.g. "docs/ref/auth.md — stripped 3 prose lines to memory")
- <file> — <what was done>

### Flow layer
- Traced <N> flows from <N> P0/P1 entry points (<N> HTTP · <N> webhook · <N> cron · <N> queue)
- Converted <N> architecture files that were really flows: <list>
- Backlinked `# flows:` into <N> ref files

### Condense (Phase 10.5)
- <N> → <N> lines · 0 functional units lost · <N>/<N> probe routes unchanged
- Relocated: <N> rules → memory · format law → `docs/ref/_format.md` · <N> lines → README/architecture

### What was preserved
- <list anything kept intact and why>

### New files created
- <list>

### Criteria fixed
| Criterion | Before | After |
|---|---|---|
| Hop count | <score> | 2 ✅ |
| Search stops | <score> | 0 ✅ |
| Flow coverage | <score> | 2 ✅ |
| Flow↔ref integrity | <score> | 2 ✅ |
...
```

---

## Report: Condense pass (`/docify condense`, or Phase 10.5 within a larger run)

```
## Docify — Condense Complete

**CLAUDE.md:** <N> → <N> lines · ~<N> → ~<N> est. tokens
**Saved per request:** ~<N> tokens · **per 50-turn session:** ~<N> tokens

### Losslessness (both gates passed)
| Unit class | Before | Kept | Relocated | Merged | Deleted as default |
|---|---|---|---|---|---|
| Keyword atoms | <N> | <N> | 0 | <N> | 0 |
| Rules | <N> | <N> | <N> | 0 | <N> |
| Protocol steps | <N> | <N> | 0 | 0 | 0 |
| Commands | <N> | <N> | 0 | 0 | 0 |
| File targets | <N> | <N> | <N> | 0 | 0 |
| Structural | <N> | <N> | 0 | 0 | 0 |

- **Lost: 0** — gate 1 (unit diff) passed
- **Probe routing: <N>/<N> domains resolve identically** — gate 2 passed

### Relocations
- `<rule>` → `docs/memory/<domain>.md` (`## <Section>`)
- `## Doc Maintenance` format law (<N> lines) → `docs/ref/_format.md`, replaced by a 1-line pointer
- `<content>` → `README.md` / `docs/architecture/<file>.md`

### Deleted as verified defaults
- `<line>` — already stated in <source>

### C10
<score>/2 — <reason if not 2>
```

**If either gate fails:** restore from the snapshot and report what could not be relocated — never ship a condensed file with an unaccounted unit.

**Deltas only.** If a run condensed nothing because the file was already at budget, say `already at budget — <N> lines, no movable content` and nothing more.

---

## Report: Maintenance pass

```
## Docify Maintenance Complete

**Drift detected:** <Yes/No>

### Changes made
- <domain> ref — added <N> new files, removed <N> deleted files
- <domain> — new domain created (ref + memory + table row)
- <flow> — re-traced: <step | effect | terminal> drift
- <flow> — new flow for <entry point> (P0/P1)
- TREE.md — updated <N> counts

### Flow drift
| Flow | Drift | Action |
|---|---|---|
| <flow> | terminal no longer matches handler | re-traced |
| — | <N> P0/P1 entry points with no flow | <N> flows written |

### No action needed
- <domain> — clean
- <flow> — matches code

### Recommended next run
After: <next major feature or refactor milestone>
```

If a flow's failure edges are missing **in the code** (not just the doc), say so explicitly — it's the most valuable thing a maintenance pass finds:
> `webhook-settles-payment` step 3 has no failure handling in code — a Tyro timeout leaves `payment.status = pending` with no compensating job.

---

## Report: Already optimal (score 20/20, no drift)

```
## Docify — No Changes Needed

**Score:** 20/20
**Drift:** None detected
**Entry point:** <N> lines / ~<N> est. tokens per request — at budget

System is fully optimised. All ref files are current, memory files are clean,
domain table covers all detected domains, all <N> flows match their handlers,
and CLAUDE.md carries nothing that only some requests need.
```

---

## Tone rules for all reports

- Numbers over words: "3 files added" not "several files were added"
- Be specific about what changed and why
- Never say "looks good" without data
- Always end with an actionable next step or checklist
- Keep total report under 50 lines — if more changes were made, summarise by domain not by file
