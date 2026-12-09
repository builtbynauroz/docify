# Docify — Condense

CLAUDE.md is the only file loaded on **every** request. A ref file costs its tokens once, when a task needs it; a CLAUDE.md line costs its tokens on every turn of every session. 1,000 tokens trimmed from CLAUDE.md is ~50,000 tokens saved across a 50-turn session.

So the goal is not "shorter files". It is: **minimum always-loaded cost, zero functionality lost.** The cheapest lossless move is almost never deletion — it is relocation to a layer the Lookup Protocol already retrieves.

Run as `/docify condense`, and automatically as Phase 13 at the end of every setup, replace, and upgrade.

---

## Budget

| Target | Lines | Est. tokens |
|---|---|---|
| Ideal | ≤120 | ~1,200 |
| Ceiling (C10 = 0 above this) | 200 | ~2,000 |

Estimate tokens as `chars / 4` — close enough for a budget, and stated as an estimate in reports:
```bash
wc -l CLAUDE.md && wc -c CLAUDE.md | awk '{print int($1/4) " est. tokens"}'
```

---

## The test that decides every line

> **Does every request need this line, or only some requests?**

| Answer | Action |
|---|---|
| Every task needs it | **Keep** in CLAUDE.md |
| Only tasks in one domain need it | **Move** → `docs/memory/<domain>.md` (protocol step 2 always opens memory for an opened ref) |
| Only tasks touching one flow need it | **Move** → the flow file (protocol step 4) |
| Only doc-writing needs it | **Move** → `docs/ref/_format.md`, leave a one-line pointer |
| Only a new-file decision needs it | **Move** → `docs/TREE.md` (protocol step 6) |
| True on every project regardless | **Delete** — but only after verifying it's genuinely a default (see T6) |

Relocation is lossless *because the protocol retrieves the destination*. Never move content to a file no protocol step opens.

---

## Transformation catalog

Apply in order. Each is lossless by construction.

| # | Transform | Before → After |
|---|---|---|
| **T1** | Domain-specific rule → memory | `## Rules: "Payments must send an idempotency key"` → `memory/payments.md` under `## Constraints` |
| **T2** | Write-time format law → pointer | 12-line `## Doc Maintenance` block → 1 line: `` Format law: `docs/ref/_format.md` — read before writing any ref/memory/flow `` |
| **T3** | Merge table rows with identical targets | 3 rows all pointing at `ref/payments.md` → 1 row, keywords joined with `·` |
| **T4** | Drop keyword atoms covered by another | `payment · payments · paying` → `payment` (prefix covers extensions) |
| **T5** | Delete structural prose | "Given any task, follow in order — no judgment needed:" → deleted; a numbered list already says this |
| **T6** | Delete restated defaults | "Read files before editing" → deleted **only if** verified present in `~/.claude/CLAUDE.md` or an established model default |
| **T7** | Fold multi-line stack description into one `·`-joined line | 4 lines → 1 |
| **T8** | Collapse duplicated content across layers | A fact in both CLAUDE.md and `memory/<domain>.md` → keep the memory copy only |
| **T9** | Convert prose rules to fragments | "You should always make sure that the response shape is `{data, error}`" → `Response shape: {data, error}` |

### Counter-examples — do NOT compress these

| Looks compressible | Why it stays |
|---|---|
| The commands line (`yarn dev` · `yarn build` · `yarn test`) | Already atomic, high value on nearly every task |
| Architecture filenames listed in protocol step 5 | Naming them is what makes step 5 deterministic without an `ls` |
| Flow step pointer in protocol step 4 | One line that redirects entire classes of task away from guesswork |
| Any keyword atom | Keywords are the routing surface — losing one silently breaks lookup |

---

## Never condense (sacred list)

Touching any of these is a functionality loss, not a compression:

1. **Any keyword atom** — routing loss makes the whole system fail silently
2. **Any rule that contradicts a default** — contradicting the default is the entire reason it was written down
3. **Any project-specific command, path, port, env var, or constraint**
4. **The numbered Lookup Protocol** — steps may be reworded, never removed or reordered
5. **The `<!-- docify-spec: N.N -->` stamp**
6. **The domain table itself** — rows may merge, the table never goes away

---

## Procedure

### Step 1: Snapshot and inventory
```bash
cp CLAUDE.md "$SCRATCH/CLAUDE.md.pre-condense"
wc -l CLAUDE.md && wc -c CLAUDE.md | awk '{print int($1/4) " est. tokens"}'
```

Extract every **functional unit** into a working manifest (scratchpad, not the repo — delete when done). Six unit classes:

| Class | What counts as one unit | Extraction |
|---|---|---|
| **K** keyword atoms | each `·`-separated keyword in the table's left column | split every table row on `·` |
| **R** rules | each bullet under `## Rules` and any other imperative line | `grep -n "^- " CLAUDE.md` |
| **P** protocol steps | each numbered step | `grep -nE "^[0-9]+\." CLAUDE.md` |
| **C** commands | each runnable command | `grep -oE '\`[a-z]+ [a-z:-]+\`' CLAUDE.md` |
| **F** file targets | each path or filename named | `grep -oE '\`[^\`]*\.(md\|json\|ts\|js\|py)\`' CLAUDE.md` |
| **S** structural | spec stamp, table presence, section headers | `grep -nE "^#|docify-spec" CLAUDE.md` |

Record each unit with its destination: `kept` · `moved → <file>` · `merged → <surviving unit>` · `deleted (default: <where it's already stated>)`.

### Step 2: Condense
Apply T1–T9 in order. For every relocation, **write the destination first, verify it landed, then remove from CLAUDE.md** — never the reverse.

### Step 3: Prove losslessness (gate 1 — unit diff)
Re-extract all six classes from the condensed CLAUDE.md. Then, for every unit in the Step 1 manifest, confirm exactly one:
- present in the condensed CLAUDE.md, or
- present at its recorded destination file (verify by reading that file — not by trusting the manifest), or
- merged into a surviving unit that provably covers it (T3/T4 only), or
- deleted as a verified default, with the source of that default named

**Any unit that fits none of these = functionality lost. Restore from the snapshot and retry with that unit marked `keep`.**

### Step 4: Prove routing (gate 2 — probe lookups)
For each domain in the table, take one keyword and simulate the lookup against the condensed file. It must resolve to the same ref file as before, in the same number of hops. Also re-check C1, C2, C3 from `scoring.md`.

Any probe that routes differently than it did pre-condense = failure. Restore and retry.

### Step 5: Report and clean up
Report before/after lines, estimated tokens, estimated per-session savings, and the disposition counts by unit class. Delete the snapshot and manifest **only after both gates pass**.

---

## Second tier: condensing `docs/`

Ref/memory/flow files are pay-per-use, so they get a much lighter touch — compress only what is duplicated or dead, never what is merely long.

| Target | Action |
|---|---|
| Same fact in ref **and** memory **and** architecture | Keep one copy at the layer the format law assigns; delete the others |
| Memory entries stating the obvious | Delete — they fail the "would this surprise a developer" test anyway (C6) |
| Architecture file restating a flow's sequence | Delete the sequence, keep the mechanism (see setup.md Phase 7 boundary) |
| Ref file over 20 lines | Sub-domain pattern (Phase 2), not prose-trimming |
| TREE.md listing every file individually | Collapse to `[N files]` counts with representative names |

**Do not** trim flow step tables, failure edges, or ref file paths to save space — those are the payload.

---

## Interaction with a hand-grown CLAUDE.md

The biggest wins are on files docify didn't write — 300–600 line CLAUDE.md files carrying onboarding prose, changelogs, and tutorials. For these:

- Onboarding/setup instructions → `README.md` (a human artifact, not an always-loaded one)
- Changelog / decision history → `docs/architecture/<subsystem>.md` or a `CHANGELOG.md`
- Code examples and snippets → delete; the codebase is the example, and ref files point at it
- Long explanations of *why* → `docs/memory/<domain>.md` as one-liners

A 500-line hand-grown file typically lands at 90–120 lines with nothing lost.
