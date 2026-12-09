# Docify — Audit & Detection

## Step 1: Broad detection sweep

Never assume the system uses our naming. Run a broad search first:

```bash
# Entry point files
ls -la | grep -iE "CLAUDE|AGENT|CONTEXT|AI_CONTEXT|SYSTEM_PROMPT|CURSOR|COPILOT|\.cursorrules|GEMINI"

# Documentation directories (any name)
ls -d */ 2>/dev/null | grep -iE "docs|context|ai|llm|memory|knowledge|prompts|ref|agent|cursor"

# Recursive: find any structured doc directories
find . -maxdepth 3 -type d | grep -iE "ref|memory|context|knowledge|architecture|design|flow" | grep -v node_modules | grep -v .git

# Flow-layer signals — existing docs that describe end-to-end paths under any name
ls docs/flows/ docs/sequences/ docs/journeys/ docs/workflows/ 2>/dev/null
grep -rln "sequenceDiagram\|## Flow / Sequence\|end-to-end\|user journey" docs/ 2>/dev/null | head -10

# Single large context files at root
find . -maxdepth 2 -name "*.md" | grep -iE "context|memory|knowledge|system|agent|ai" | grep -v node_modules

# Existing stack profile from prior docify run — read it first if present
ls docs/_stack.json 2>/dev/null && cat docs/_stack.json 2>/dev/null | head -40

# Spec version stamp — first line of CLAUDE.md indicates which docify spec generated it
head -1 CLAUDE.md 2>/dev/null | grep -oE "docify-spec: [0-9]+\.[0-9]+"

# Entry-point cost (C10) — this file is loaded on every request; measure before reading it
wc -l CLAUDE.md 2>/dev/null && wc -c CLAUDE.md 2>/dev/null | awk '{print int($1/4) " est. tokens per request"}'

# Doc Maintenance hook — installed and wired?
ls .claude/scripts/*hook*.py 2>/dev/null
grep -o "docify_hooks\|PostToolUse" .claude/settings.json 2>/dev/null | sort -u

# Infra signals — check for universal domain candidates
ls Dockerfile docker-compose.yml .github/workflows/ terraform/ k8s/ 2>/dev/null

# AI/LLM signals — check deps for LLM libraries
grep -E "langchain|openai|anthropic|@ai-sdk|@google/generative-ai|groq-sdk|mistral|cohere|replicate|huggingface" package.json requirements.txt pyproject.toml 2>/dev/null | head -5

# Generated code signals — check if any generated dirs exist
ls src/generated/ prisma/ codegen.ts .graphqlrc openapi.yaml swagger.json 2>/dev/null
```

## Step 2: Map what you find to our concepts

Whatever naming convention exists, map it to these concepts:

| Our concept | Could be named |
|---|---|
| `CLAUDE.md` | `CLAUDE.md` · `AGENTS.md` · `AI_CONTEXT.md` · `CONTEXT.md` · `SYSTEM_PROMPT.md` · `.cursorrules` · `COPILOT.md` · `GEMINI.md` · `llm.md` |
| `docs/ref/` | `docs/ref/` · `context/` · `ai-docs/` · `knowledge/` · `docs/api/` · `docs/context/` · `memory/` (if it contains file paths) · `llm-docs/` |
| `docs/memory/` | `docs/memory/` · `memory/` · `docs/context/` · `knowledge/` · `.memory/` · `ai-memory/` · `context/memory/` |
| `docs/flows/` | `docs/flows/` · `docs/sequences/` · `docs/journeys/` · `docs/workflows/` · `docs/use-cases/` · any `*_flow.md` / `*-journey.md` files · mermaid `sequenceDiagram` docs |
| `docs/architecture/` | `docs/architecture/` · `docs/deep/` · `docs/internals/` · `docs/design/` (non-UI) |

**Flow vs architecture when both could apply:** verb-first name and a trigger→outcome sequence = flow. Noun-first name and mechanism explanation = architecture. A file that is mostly a numbered sequence is a flow wearing an architecture filename — see setup.md "Existing architecture files that are really flows".

## Step 3: Classify the structure

### Pattern A — Single large file
One big `CLAUDE.md` / `CONTEXT.md` / `.cursorrules` with everything in it.
- File paths, invariants, rules all mixed together — no separation
- **Expected score: 0–4** — C2/C3/C4/C5/C7/C8/C9 all fail; C6 may pass if the file has genuine invariants buried in it
- **Preserve before replacing:** extract any lines that are genuine non-obvious facts → these become memory file content
→ **Action:** extract and restructure into ref + memory + architecture (setup.md Pattern A migration)

### Pattern B — Flat memory bank
A `memory/` directory at root with markdown files, but no ref/architecture separation.
- Common with the `memory-bank` skill pattern
- Invariants are captured but file paths mixed in; no lookup table or Lookup Protocol
- **Expected score: 4–7** — C6 passes; C4/C5 partial; C1/C2/C3/C7/C8/C9 fail
- **Preserve:** all memory file content — this is the valuable part; don't rewrite it, just reformat
→ **Action:** keep memory content, add ref layer + Lookup Protocol (setup.md Pattern B migration)

### Pattern C — Similar structure, different names
Has `context/` (not `docs/ref/`), `notes/` (not `docs/memory/`), etc.
- Concept is right, naming differs — score the concept, not the name
- **Expected score: 4–13** — highly variable; C3 often fails (no Lookup Protocol); C7/C8/C9 often fail
- **Key differentiator:** does the entry point have a numbered decision protocol? If yes, score is likely 11+
→ **Action:** score carefully — if 13+ keep naming as-is, fill gaps only; if <13 migrate naming + restructure

### Pattern D — Our exact structure
`docs/ref/` + `docs/memory/` + `docs/architecture/` + CLAUDE.md with Lookup Protocol
- **Expected score: 10–20** — split by spec version:
  - **No `docs/flows/`** (pre-3.0): caps at 16/20. C8 = 0, C9 = 0. This is the standard upgrade case — run Phase 6.5 and stamp `3.1`.
  - **Has `docs/flows/`, no condense pass** (spec 3.0): caps at 18/20 if CLAUDE.md is over budget — run Phase 10.5 and stamp `3.1`.
  - **Spec 3.1**: 16–20; most likely failure is C9 (`# flows:` backlinks skipped in refs) then C7
- If score is below 10 despite exact structure, it means content quality is poor (prose in ref, empty memory files)
- If `docs/_stack.json` is also present: this is a prior-docify-run project — read it first as starting context, then check `specVersion` against current spec (3.1). Older version → run schema migration in Phase 11.
→ **Action:** score it, upgrade failing criteria only — don't rewrite what passes

### Pattern E — No system
No entry point file, no doc directories, nothing structured
→ **Action:** full setup from scratch (see setup.md)

### Mixed pattern (common in real projects)
Has BOTH a large CLAUDE.md AND a separate `memory/` or `context/` directory.
- Treat entry point and doc layers independently — score each layer against its relevant criteria
- Merge content during upgrade: rules/table → CLAUDE.md, file paths → ref, invariants → memory, sequences → flows
- **Expected score: 6–10** — C3/C5/C7/C8/C9 typically fail; C6 depends on memory quality
→ **Action:** determine which layer to keep as primary; consolidate into standard structure

## Step 4: Read and score the existing system

Once you've mapped the structure, read the files and check each criterion directly:

1. **Entry point file** — check for: numbered Lookup Protocol (C3), keyword→file table (C3), format law documented (C5), a flow step in the protocol (C8)
2. **2–3 ref-equivalent files** — check for: prose sentences (C4/C5 fail), file paths only (C4/C5 pass), `# touches:` (C7), `# flows:` (C9), line count >20 (C4 partial)
3. **2–3 memory-equivalent files** — check for: file paths present (C5 fail), one-liners under headers (C4 pass), genuine non-obvious facts (C6)
4. **Flow layer** — run the P0/P1 entry-point greps from `references/flows.md`; compare hits against `docs/flows/` (C8); check `# domains:` ↔ `# flows:` both directions on one flow (C9)
5. **Entry-point cost** — `wc -l CLAUDE.md`; scan for domain-specific rules, multi-line format law, onboarding prose, code blocks, changelogs (C10)
6. **Mental task simulation** — pick a real task and count hops (C1), note if you'd need to search (C2)

Score using `references/scoring.md`. The criteria are **concept-based not name-based** — a `context/` dir that contains only file paths scores the same as `docs/ref/`.

## Step 5: Decision

| Existing score | Action |
|---|---|
| No system (Pattern E) | Full setup from scratch |
| 0–9 (poor) | Full replace — preserve any genuine memory content |
| 10–14 (partial) | Targeted upgrade — fix failing criteria, keep what works |
| 15–19 (good) | Upgrade failing criteria only — preserve naming convention if user prefers |
| 20 (perfect) | Leave it — document that it matches the canonical 20-point standard |

**Pre-3.0 shortcut:** a system scoring 14–16 whose only failures are C8 + C9 needs exactly one thing — run Phase 6.5, wire the backlinks, stamp `3.1`. Don't touch the passing layers.

**C10-only shortcut:** a system failing nothing but C10 needs only Phase 10.5 — condense the entry point, leave every other layer untouched. This is the cheapest possible upgrade and the highest per-session payoff.

## Step 6: Naming convention decision

If the existing system scores 10+ and uses different names, **ask the user before migrating names:**

> "Your project uses `context/` instead of `docs/ref/` and `notes/` instead of `docs/memory/`. The concepts are equivalent. I can either:
> A) Keep your naming and only improve the content/structure
> B) Migrate to the standard `docs/ref/` · `docs/memory/` naming for consistency
> Which do you prefer?"

If score is 0–9, migrate to standard naming without asking — the system needs a full rebuild anyway.

## Migration: extracting from a single large file (Pattern A)

If everything is in one big file, split it:

1. Lines with file paths → `docs/ref/<domain>.md`
2. Lines with invariants/gotchas → `docs/memory/<domain>.md`
3. Lines describing an end-to-end path (trigger → steps → outcome) → `docs/flows/<actor>-<verb>-<object>.md`, then verify against real entry points in Phase 6.5
4. Lines explaining subsystem mechanism → `docs/architecture/<name>.md`
5. Lines with rules/constraints → keep in CLAUDE.md `## Rules`
6. Build the Lookup Protocol and domain table fresh

## What a 20/20 system looks like

The benchmark to beat:
- Hop count: 2 ✅
- Search stops: 0 ✅
- Lookup determinism: table + Lookup Protocol ✅
- Token efficiency: ref <20 lines, memory one-liners ✅
- Format discipline: strict ref/memory/flow separation ✅
- Memory coverage: all domains covered ✅
- Cross-domain wiring: `# touches:` on all relevant files ✅
- Flow coverage: every P0/P1 entry point has a flow, ≤40 lines, failure edges present ✅
- Flow↔ref integrity: `# flows:` backlinks both directions, `_index.md` current, no dangling `# calls:` ✅
- Entry-point economy: CLAUDE.md ≤120 lines, every line needed on every request ✅
- **Total: 20/20**
