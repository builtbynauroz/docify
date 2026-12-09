# Docify — Maintenance & Drift Detection

Run this when `/docify` is invoked on an already-docified project (score was 15+ previously).

If `head -1 CLAUDE.md` shows a spec older than 3.0, this is not a maintenance pass — the project has no flow layer. Run setup.md Phase 6.5 as an upgrade first, stamp `<!-- docify-spec: 3.1 -->`, then continue with drift detection.

If the spec is 3.0, the project has flows but was never condensed — run Phase 10.5 and stamp `3.1`.

## Step 1: Detect drift in 9 checks

### Check 1 — New files not in ref
```bash
# Adapt extensions to stack — cover all source types present
find routes/ controllers/ src/pages/ src/app/ src/redux/api/ \
  -name "*.js" -o -name "*.ts" -o -name "*.jsx" -o -name "*.tsx" \
  -o -name "*.py" -o -name "*.go" -o -name "*.php" -o -name "*.rb" \
  2>/dev/null | sort > /tmp/actual_files.txt
grep -h '`' docs/ref/*.md | grep -oE '`[^`]+`' | tr -d '`' | sort > /tmp/documented_files.txt
# Compare — files in actual but not documented = drift
```

Or more practically: read each `docs/ref/<domain>.md` and for each file path listed, verify it still exists. Flag missing files. Then scan route/controller/page/module directories for files not listed anywhere in ref.

### Check 2 — New domains not in CLAUDE.md table
```bash
# Source domains (adapt to stack)
ls routes/ controllers/ src/pages/ src/app/ src/ 2>/dev/null

# Universal domain signals — check if these appeared since last docify run
ls Dockerfile docker-compose.yml .github/workflows/ terraform/ k8s/ 2>/dev/null   # → infra domain?
grep -E "langchain|openai|anthropic|@ai-sdk|@google/generative-ai|groq-sdk" package.json requirements.txt 2>/dev/null  # → ai domain?
ls jobs/ workers/ queues/ bull/ src/jobs/ 2>/dev/null   # → jobs domain?
```
Compare against the domain table in CLAUDE.md. New route files, module directories, or universal domain signals not mapped to any existing domain = new domain needed.

### Check 3 — Ref format violations (new prose crept in)
Read each `docs/ref/<domain>.md`. Flag any line that is not:
- A file path entry `` `path` — description ``
- `# touches:`
- `# deep context:`
- A blank line

### Check 4 — Memory staleness
Read each `docs/memory/<domain>.md`. Flag:
- Any line containing a file path (should be in ref)
- Any `## Section` with no entries (empty sections)
- Any section that duplicates content from ref

### Check 5 — TREE.md accuracy
```bash
ls routes/ | wc -l
ls docs/ref/ | wc -l
ls docs/memory/ | wc -l
ls docs/flows/ | wc -l
ls docs/architecture/ | wc -l
```
Compare counts against TREE.md. Update if stale.

### Check 6 — `_stack.json` currency
```bash
cat docs/_stack.json 2>/dev/null
```
Verify against current state:
- `specVersion` matches the docify spec the skill currently emits — if older, schedule a migration via Phase 11 re-run
- `commands.*` still resolve (run `which <bin>` / check package.json scripts)
- `domains[]` length equals the lookup-table row count in CLAUDE.md
- `libs.*` reflect installed deps (re-grep `package.json` / `requirements.txt`)
- `styleSystem` matches detected styling (file existence check)
- `ignorePatterns` covers any new generated dirs found in Check 1
- `flows[]` length equals the file count in `docs/flows/` (excluding `_index.md`); every `flows[].file` resolves
- `domains[].flows` matches each ref's `# flows:` line

If any drift detected, regenerate `_stack.json` per Phase 11 — do not patch by hand.

### Check 7 — Flow drift

The flow layer goes stale faster than refs, because behaviour changes without files moving.

```bash
# 7a. New entry points with no flow — re-run the discovery greps from references/flows.md Step 1,
#     then diff the P0/P1 hits against the triggers listed in docs/flows/_index.md
grep -h "^trigger:" docs/flows/*.md | sed 's/^trigger: //' | sort

# 7b. Dead paths — every backticked path inside a flow must still exist
grep -ho '`[^`]*`' docs/flows/*.md | tr -d '`' | sort -u

# 7c. Broken wiring — every # calls: target and every _index.md entry must resolve
grep -h "^# calls:" docs/flows/*.md
ls docs/flows/

# 7d. Missing backlinks — every domain named in a flow must carry a # flows: line
grep -h "^# domains:" docs/flows/*.md
grep -l "^# flows:" docs/ref/*.md
```

Then read each flow against its handler and check the three things code changes silently break:
- **Step drift** — a step was added, removed, or reordered in the handler but not in the flow
- **Effect drift** — a step's effect changed kind (`db write` became `db tx`, a job was replaced by a direct external call)
- **Terminal drift** — the `terminal:` line no longer matches what the handler actually leaves behind

Flag a flow as stale if any of the three differ. Terminal drift is the highest-value catch — it means the documented outcome is now a lie.

### Check 8 — Entry-point growth

CLAUDE.md grows by accretion: every session that adds "one quick rule" adds tokens to every future request. This is the drift with the widest blast radius.

```bash
wc -l CLAUDE.md && wc -c CLAUDE.md | awk '{print int($1/4) " est. tokens per request"}'
```

Over 120 lines → run a condense pass. At or under 120, still scan for accreted content:
- A rule naming a single domain → belongs in `docs/memory/<domain>.md`
- A rule naming a single flow → belongs in the flow file
- Format-law text that outgrew the one-line pointer → belongs back in `docs/ref/_format.md`
- Code blocks, install steps, changelog entries → belong in README / architecture / CHANGELOG

Growth since the last run is the signal: if CLAUDE.md gained lines while `docs/` didn't, content was added at the most expensive layer.

### Check 9 — Hook installed and firing

```bash
ls .claude/scripts/docify_hooks.py 2>/dev/null
grep -c "docify_hooks" .claude/settings.json 2>/dev/null
python3 .claude/scripts/docify_hooks.py auto "$(pwd)/<a-documented-source-file>"
```

Three ways this silently breaks:
- **Script missing / not wired** — `PostToolUse` entry removed by a settings edit, or the project predates Phase 9
- **Wired but silent on a documented file** — usually ref paths drifted (Check 1) so `refs_for` no longer matches; fix the ref, not the hook
- **`ENTRY_SIGNALS` doesn't cover a framework the project has since adopted** — `[flow gap]` never fires for it. Add a pattern under the `[ADAPT]` marker

A hook that emits nothing on a file you know is in a ref is a **high** severity finding: every edit since it broke may have drifted undetected.

---

## Step 2: Classify drift severity

| Drift type | Severity | Action |
|---|---|---|
| File listed in ref no longer exists | High | Remove from ref |
| New file exists, not in any ref | High | Add to correct domain ref |
| New domain detected (5+ untracked files) | High | Create ref + memory, add to CLAUDE.md table |
| Prose crept into ref file | Medium | Strip to memory |
| Memory contains file paths | Medium | Move to ref |
| TREE.md counts stale | Low | Update counts |
| Empty memory sections | Low | Remove section or fill |
| `_stack.json` missing | High | Emit per Phase 11 — skills and tools that read it fail without it |
| `_stack.json` specVersion older than current | Medium | Run Phase 11 migration |
| `_stack.json` domains drift from CLAUDE.md table | High | Regenerate from current table |
| `_stack.json` commands no longer resolve | Medium | Re-detect and rewrite |
| New P0 entry point (money · auth · external · deletion) with no flow | High | Trace and write the flow per Phase 6.5 |
| New P1 entry point (webhook · cron · queue · multi-domain write) with no flow | High | Trace and write the flow |
| Flow terminal no longer matches the handler | High | Re-trace the flow — the documented outcome is wrong |
| Flow step or effect drifted from code | High | Re-trace the affected steps |
| Flow references a deleted path | High | Re-trace; remove the step if the behaviour is gone |
| Ref missing a `# flows:` backlink | Medium | Add the backlink; sync `domains[].flows` in `_stack.json` |
| Flow missing from `_index.md`, or dangling `# calls:` | Medium | Add the row / fix the target |
| Flow exceeds 40 lines or 12 steps | Medium | Split at a real boundary via `# calls:` |
| Failure edges section empty | Medium | Harvest from `catch`/early returns, or write `none found in code` |
| Flow exists for a P2 path (single-domain CRUD, no job, no external call) | Low | Delete it — the ref file covers it |
| CLAUDE.md >200 lines | High | Full condense pass (Phase 10.5) — costs tokens on every request of every session |
| CLAUDE.md 121–200 lines | Medium | Condense pass |
| Domain- or flow-specific rule accreted into CLAUDE.md | Medium | Relocate to that domain's memory / that flow file (T1) |
| Format law re-inlined into CLAUDE.md | Medium | Move back to `docs/ref/_format.md`, restore the one-line pointer (T2) |
| Code blocks / install steps / changelog in CLAUDE.md | Medium | Relocate to README / architecture / CHANGELOG |
| Hook script missing or unwired from `settings.json` | High | Reinstall per Phase 9 — every edit since it broke drifted undetected |
| Hook silent on a file that is in a ref | High | Ref paths drifted — fix Check 1, then re-verify the hook |
| `ENTRY_SIGNALS` missing a framework the project now uses | Medium | Add a pattern under the `[ADAPT]` marker |

---

## Step 3: Patch only what drifted

Do not rewrite the whole system. Surgical edits only:

**New file in existing domain:**
```
Add to docs/ref/<domain>.md:
`new/file/path.js` — what it exports/does
```

**New domain detected:**
1. Create `docs/ref/<newdomain>.md` with all relevant files
2. Create `docs/memory/<newdomain>.md` with any known invariants
3. Add row to CLAUDE.md domain table
4. Add `# touches:` in related existing ref files if applicable

**Deleted file:**
Remove the line from `docs/ref/<domain>.md`.

**Ref format violation:**
Move the offending line to `docs/memory/<domain>.md` under appropriate `## Section`.

**New P0/P1 entry point:**
1. Trace it per Phase 6.5 Step 3 — read the handler, follow the call chain, one effect per step
2. Write `docs/flows/<actor>-<verb>-<object>.md`
3. Add the row to `docs/flows/_index.md`
4. Add `# flows:` backlinks to every participating ref
5. Append to `flows[]` and `domains[].flows` in `_stack.json`

**Stale flow (step / effect / terminal drift):**
Re-trace the affected steps against the handler and rewrite only those rows plus the `terminal:` line. Do not rewrite a flow that only gained a step — edit in place so the diff stays reviewable.

**Entry-point growth:**
Run the full Phase 10.5 procedure — snapshot, inventory, relocate, then both losslessness gates. Never hand-trim CLAUDE.md during maintenance: an ungated trim is exactly how a keyword atom or a default-contradicting rule disappears unnoticed.

---

## Step 4: When to recommend a full re-docify

Trigger a full re-run (treat as new setup) when:
- >30% of ref file entries are stale/wrong
- >3 new undocumented domains discovered
- The CLAUDE.md domain table covers fewer than half the actual domains
- Architecture files describe sequences that no longer exist
- >30% of flows have terminal or effect drift, or >3 P0 entry points have no flow

Otherwise, patch only.

---

## Maintenance cadence recommendation

Tell the user after completing maintenance:
> "Recommend running `/docify` again after major feature additions or refactors. The Doc Maintenance hook in CLAUDE.md handles day-to-day drift automatically — this maintenance pass is for structural drift (new domains, deleted modules)."
