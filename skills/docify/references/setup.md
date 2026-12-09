# Docify — Setup & Build Instructions

## Phase 1: Detect project type

```bash
ls package.json composer.json requirements.txt Cargo.toml go.mod pyproject.toml 2>/dev/null
cat package.json 2>/dev/null | grep -E '"main"|"scripts"|"dependencies"'
```

### Stack identification table

| Signal | Stack | Domain scan target | New Feature pattern |
|---|---|---|---|
| `@nestjs/core` in deps | **NestJS** | `ls src/` (each dir = module = domain) | dto → entity → service → controller → module → AppModule |
| `next` in deps, `src/app/` exists | **Next.js App Router** | `ls src/app/` (route groups) | page.tsx → layout.tsx → server action or API route |
| `next` in deps, `pages/` exists | **Next.js Pages Router** | `ls pages/` | page → api route → component |
| `@trpc/server` in deps | **tRPC** | `ls src/server/routers/` (each file = domain) | schema → router → procedure → client hook |
| `@remix-run` in deps | **Remix** | `ls app/routes/` | route file → loader → action → component |
| `@sveltejs/kit` in deps | **SvelteKit** | `ls src/routes/` | +page.svelte → +page.server.ts → +layout.svelte |
| `fastify` in deps | **Fastify** | `ls plugins/ routes/ src/plugins/` | plugin → route handler → schema |
| `hono` in deps | **Hono** | `ls src/routes/ app/` | route file → middleware → handler |
| `express` in deps | **Express** | `ls routes/ controllers/` | model → controller → route → mount |
| `django` in requirements | **Django** | `ls <project>/` (each app dir) | models.py → serializers.py → views.py → urls.py |
| `fastapi` in requirements | **FastAPI** | `ls routers/ app/routers/` | schemas → models → router → mount in main.py |
| `composer.json` + `artisan` | **Laravel** | `ls app/Http/Controllers/ app/Models/` | Model → Controller → Route (api.php) |
| `go.mod` | **Go** | `ls internal/ cmd/` | entity → repo → service → handler → route |
| `Cargo.toml` | **Rust/Axum** | `ls src/routes/ src/handlers/` | model → handler → router |
| React SPA (no framework) | **React** | `ls src/pages/ src/components/pages/ src/views/` | component → slice/store → page → route |
| `langchain`/`openai`/`anthropic`/`@ai-sdk`/`@google/generative-ai`/`groq-sdk`/`mistral`/`cohere` in deps | **AI/LLM layer** | `ls src/ai/ lib/ai/ app/ai/ prompts/ chains/` | prompt template → chain/agent → tool → API route |

### NestJS-specific domain rules
- Each `src/<name>/` directory = one module = one domain
- Sub-domains: split `src/auth/` into `auth` (login/JWT) and `users` (CRUD) if both are large
- Architecture files for NestJS: `guards.md` · `pipes.md` · `interceptors.md` · `modules.md`
- Ref entries use `.module.ts`, `.controller.ts`, `.service.ts`, `dto/`, `entities/` per domain

### tRPC-specific domain rules
- Each router file = one domain: `src/server/routers/auth.ts` → domain `auth`
- `trpc.ts` / `trpc/init.ts` always belongs to `globals` domain
- Architecture files: `trpc_context.md` · `trpc_middleware.md`

### SvelteKit-specific domain rules
- Route groups `(auth)/`, `(app)/` map to domains
- `+page.server.ts` files = server actions, document in ref for that domain
- Architecture files: `routing_auth.md` · `hooks.md` · `form_actions.md`

### AI/LLM-specific domain rules
- `ai` is always its own domain — never merge with `globals` or any feature domain
- Sub-domains when large: `ai/chains`, `ai/tools`, `ai/retrieval`, `ai/prompts`
- **Never document generated embeddings, vector indices, or cached completions in ref** — document the pipeline that produces them
- Architecture files: `llm_pipeline.md` · `prompt_management.md` · `rag_flow.md` (if RAG present)
- Ref entries: prompt template files, chain definitions, tool registrations, vector store config — NOT the generated outputs

## Phase 2: Discover and define domains

Domains = the major functional areas of the codebase. Find them by scanning based on stack (see table above):

```bash
# Node/Express
ls routes/ controllers/ 2>/dev/null
# Next.js App Router
ls src/app/ 2>/dev/null
# NestJS
ls src/ 2>/dev/null
# Python
ls app/routers/ routers/ 2>/dev/null
# Go
ls internal/ 2>/dev/null
```

### Domain boundary rules

**A domain is right-sized when:**
- It maps to 3–15 source files
- A single developer "owns" it mentally
- Tasks rarely need to open files from 2+ domains simultaneously
- It has a clear noun: `patients`, `payments`, `auth` — not `stuff` or `misc`

**Split a domain when:**
- Its ref file would exceed 20 lines
- It contains 2+ unrelated data models (e.g. `products` + `orders` — split them)
- Tasks in it never touch the same files

**Merge domains when:**
- Either would have fewer than 3 files
- They share 80%+ of their files
- You always open both when working on either (use `# touches:` instead if they're distinct)

**Hard rules:**
- `globals` or `shared` is always a valid domain for cross-cutting concerns (base config, shared hooks, utils)
- `auth` is always its own domain — never merge with `admin` or `users`
- `uploads` / `storage` is always its own domain — file handling is always cross-domain
- Aim for 8–15 domains total; fewer than 6 means domains are too broad; more than 18 means too granular

### Sub-domain pattern (large domain scaling)

When a domain grows beyond 20 ref lines, promote it to a **parent domain with sub-domains**:

```
docs/ref/
  payments.md          ← parent: 5-line index pointing to sub-domains only
  payments_subscriptions.md
  payments_invoices.md
  payments_vouchers.md
```

**Parent ref format** — index only, no file paths:
```
# payments ref
# sub-domains: ref/payments_subscriptions.md · ref/payments_invoices.md · ref/payments_vouchers.md
# deep context: docs/memory/payments.md
```

**CLAUDE.md domain table** — list sub-domains explicitly with their keywords:
```
| subscriptions · billing · recurring | ref/payments_subscriptions.md |
| invoices · receipts · line items    | ref/payments_invoices.md      |
| vouchers · discounts · redemption   | ref/payments_vouchers.md      |
```

**When to use sub-domains vs split:**
- Sub-domain: same team owns all of it, shared memory file makes sense, keywords are distinct
- Full split (separate domains): different teams own them, no shared invariants, tasks never cross between them

### Universal domains (always create if files exist)

These are valid in any project regardless of stack:

| Domain | What goes in it | Create when |
|---|---|---|
| `infra` | Terraform, Docker, k8s, `docker-compose.yml`, CI/CD workflows | Any IaC files exist |
| `ai` | Prompt templates, chains, agents, tools, vector store config | Any LLM/AI library imported |
| `jobs` | Background jobs, queues, workers, cron schedules | Any job/queue library imported |
| `notifications` | Email, SMS, push, webhooks outbound | Any notification service integrated |
| `migrations` | DB migration files, seed scripts | Any ORM with migrations |
| `globals` | Base config, shared utils, env, logging setup | Always |

### Domain naming
Use the noun that a developer would naturally say: `patients` not `patient-management`, `payments` not `billing-and-payments`, `admin` not `administration`. Short, unambiguous, lowercase.

## Phase 3: Build the file structure

```bash
mkdir -p docs/ref docs/memory docs/flows docs/architecture
```

For frontend projects also: `mkdir -p docs/design`

## Phase 4: Write CLAUDE.md

Use the template in `references/templates.md`. Fill in:
1. Stack line (detected in Phase 1)
2. Commands line (from package.json scripts or equivalent)
3. Domain table (one row per domain, keywords from the codebase)
4. Rules (ES Modules vs CJS, response shape, code style, key constraints) — **project-wide rules only**; anything true of a single domain goes in that domain's memory file instead
5. New Feature pattern (the scaffold chain for this specific project)

Also write `docs/ref/_format.md` from the template — the CLAUDE.md `## Doc Maintenance` section points at it rather than inlining the format law, since the law is needed only when writing docs but the entry point is loaded on every request. The template ships condensed; keep it that way.

## Phase 5: Create ref files

For each domain, read the actual source files and create `docs/ref/<domain>.md`:

```
# <domain> ref
`path/to/file.js` — what it exports/does
`path/to/other.js` — what it exports/does
`path/to/model.js` — what it exports/does

# touches: ref/<related-domain>.md (reason)    ← only if cross-domain
# flows: flows/<flow>.md · flows/<flow>.md     ← filled in by Phase 6.5
# deep context: docs/memory/<domain>.md
```

**Rules:**
- Every line is a file path entry, `# touches:`, `# flows:`, or `# deep context:`
- Nothing else — no prose, no invariants
- Max 20 lines — if exceeded, use sub-domain pattern (see Phase 2)
- Read actual files to get accurate descriptions — never guess
- Leave `# flows:` out for now — Phase 6.5 writes it back once flows are traced

### Generated code policy (CRITICAL)

Never document generated files in ref. Document the source/config that generates them instead.

| Generated by | Never document | Document instead |
|---|---|---|
| Prisma | `node_modules/.prisma/client/*`, `@prisma/client` | `prisma/schema.prisma` |
| tRPC | `src/utils/api.ts` (generated router types) | `src/server/api/root.ts` (router registry) |
| GraphQL codegen | `src/generated/graphql.ts` | `codegen.ts` / `.graphqlrc` |
| OpenAPI generator | `src/api/generated/*` | `openapi.yaml` / `swagger.json` |
| Prisma migrations | `prisma/migrations/*/migration.sql` | `prisma/schema.prisma` (add to `migrations` domain) |
| i18n extract | `public/locales/*/translation.json` | Source files with `t()` calls |

**Rule:** if the file changes on every `npm run generate` / `prisma generate` / `codegen`, it is generated — exclude from ref.

## Phase 6: Create memory files

### Step 0: Discovery scan (evidence-based extraction — never guess)

Before writing memory files, run this discovery sweep across the domain's source files. Memory entries must be backed by evidence found in code — not invented.

```bash
# Per-domain scan — replace <files> with the file list from docs/ref/<domain>.md
DOMAIN_FILES="<files>"

# 1. Comments flagged with hazard markers — these almost always become memory entries
grep -nE "TODO|FIXME|HACK|WARNING|XXX|NOTE:|CAUTION|DANGER|GOTCHA" $DOMAIN_FILES

# 2. Magic numbers and string literals in business logic (excluding tests, types, configs)
grep -nE "[^a-zA-Z_'\"\`]([0-9]{3,}|[1-9][0-9]{1,2}\.[0-9]+)" $DOMAIN_FILES | grep -vE "test|spec|\.d\.ts|config"

# 3. Non-obvious enum values (string enums where the value differs from the key, or has hidden meaning)
grep -nE "enum |as const|^[A-Z_]+:" $DOMAIN_FILES | head -30

# 4. Async ordering / race-condition comments
grep -niE "race|concurrent|atomic|order matters|must run before|must run after|sequence|deadlock|lock" $DOMAIN_FILES

# 5. Env var defaults and fallbacks
grep -nE "process\.env\.|os\.environ|getenv|env\(" $DOMAIN_FILES | grep -E "\?\?|\|\||default|fallback|??="

# 6. Conditional code paths with explanatory comments (the "why" of an if-branch)
grep -nB1 -A1 "^[[:space:]]*if " $DOMAIN_FILES | grep -B2 -A2 "//\|#" | head -40

# 7. Type-level surprises — branded types, type assertions, `as unknown as`
grep -nE "as unknown|as never|@ts-expect-error|@ts-ignore|// eslint-disable" $DOMAIN_FILES

# 8. Side-effect markers — events, hooks, signals fired on mutation
grep -nE "emit\(|dispatch\(|signal|hook|subscribe|listener|trigger" $DOMAIN_FILES | head -20
```

**Extraction rules:**
- Each grep hit is a **memory candidate** — review it and decide: is this surprising to a developer reading the code cold?
- If yes → write a one-liner under the appropriate `## Section` header
- If the comment says "TODO: <text>" — only convert to memory if the TODO captures an invariant ("TODO: this assumes X holds — fix when X changes"). Pure work-items go to scope/, not memory.
- Magic numbers → memory only if their meaning isn't obvious from variable name (`MAX_RETRIES = 3` is obvious; `THRESHOLD = 0.87` is not)
- Enum surprises → memory if the string value encodes meaning (`status: "pending_2fa"` vs `status: 1`)
- If the discovery scan returns **zero hits** for a domain, the memory file may legitimately be empty — write a stub with a single section header and `<!-- no non-obvious invariants found -->` placeholder, then move on. Never invent content.

### Step 1: Write the memory file

For each domain, capture non-obvious invariants in `docs/memory/<domain>.md`:

```markdown
## Section Name
Non-obvious fact that would surprise a developer
Another invariant, constraint, or gotcha

## Another Section
More invariants
```

**Rules:**
- One-liners only under `## Section` headers
- No file paths (those are in ref)
- No obvious facts (things the code makes clear)
- Only things that would surprise a developer reading the code cold

## Phase 6.5: Trace flows (the verb axis)

Read `references/flows.md` in full before this phase — it holds the format law, the closed effect vocabulary, and the discovery greps.

Domains cover *where code lives*. Flows cover *what the app does end to end*. Run this after refs exist (flows reference domains) and before architecture files (flows determine which subsystems actually need a deep dive).

### Step 1: Enumerate entry points
Run the discovery greps from `references/flows.md` — HTTP routes, server actions, procedures, webhook receivers, queue consumers, cron, socket handlers, auth callbacks. Non-HTTP entry points are the commonly missed ones; do not skip them.

### Step 2: Select — P0/P1 only
| Priority | Entry point kind | Flow required |
|---|---|---|
| P0 | money movement · authn/authz · external system of record · data deletion | Always |
| P1 | multi-domain write · enqueues a job · webhook receiver · cron | Always |
| P2 | single-domain CRUD, no job, no external call | No — ref file suffices |

Target 8–15 flows. Fewer than 5 → entry points were missed. More than 20 → P2 paths were written up as flows.

### Step 3: Trace each selected flow
Read the handler and follow the call chain. Record a step for each closed-set effect (`read` · `db write` · `db tx` · `cache` · `event` · `job: <name>` · `external: <service>` · `state: A → B` · `auth` · `file` · `render`). Read actual source — never infer a step from a filename. Same evidence law as Phase 6: an untraceable flow is not written.

Write each to `docs/flows/<actor>-<verb>-<object>.md` using the template in `references/templates.md`. Max 40 lines, max 12 steps; split at a real boundary via `# calls:` if exceeded.

### Step 4: Failure edges (mandatory section)
Harvest from `catch` blocks, early returns, and compensating jobs (`void`, `refund`, `release`, `rollback`, `retry`). If the code has no failure handling for a step that needs it, write `none found in code` — that absence is real information and is often the bug.

### Step 5: Write `docs/flows/_index.md`
One line per flow grouped by actor: `` `<file>.md` — <trigger> → <terminal> ``. This is the lookup entrypoint Claude reads first.

### Step 6: Backlink into refs (bidirectional wiring — not optional)
For every domain that appears in a flow, add to `docs/ref/<domain>.md`, between `# touches:` and `# deep context:`:
```
# flows: flows/<flow-a>.md · flows/<flow-b>.md
```
This reverse index is what makes "I'm editing this file — what breaks?" answerable in one hop. A flow layer without backlinks scores C9 = 0.

### Step 7: Wire flows into CLAUDE.md
Add Lookup Protocol step 4 (flow) per the template, and renumber architecture → 5, new feature → 6.

### Skip conditions
Skip flows only for: a pure library/SDK with no runtime entry points, a config-only repo, or a CLI with a single command. Every app with routes, jobs, or events gets flows.

## Phase 7: Create architecture files

Create one architecture file per major subsystem — not per domain. **Boundary:** flows are verb-first and describe an end-to-end path; architecture files are noun-first and describe a subsystem's internals. If Phase 6.5 already documents the path, the architecture file covers only the machinery — never restate the sequence. Typical architecture files:

- **Backend:** `auth_middleware.md` · `routes.md` · `models.md` · `payments_flow.md` · `email_service.md` · `socket.md`
- **Frontend:** `routing_auth.md` · `redux_state.md` · `components.md` · `library_hooks.md` · `patterns.md`
- **Frontend (UI projects):** also `docs/design/` files
- **NestJS:** `guards.md` · `pipes.md` · `interceptors.md` · `modules.md`
- **AI/LLM:** `llm_pipeline.md` · `prompt_management.md` · `rag_flow.md`
- **Infra:** `deployment.md` · `ci_cd.md` · `infrastructure.md`

**Infra architecture files** — create `docs/architecture/deployment.md` when any of these exist:
```bash
ls terraform/ k8s/ .github/workflows/ docker-compose.yml Dockerfile 2>/dev/null
```
Cover: environment topology, deployment pipeline, env vars per environment, how services connect, secrets management.

Each architecture file: use `##` section headers, comprehensive detail on data flow, key decisions, sequence of operations, env vars. These can be long — they're for deep dives.

## Phase 8: Create TREE.md

```bash
# Count files in key directories
ls routes/ | wc -l
ls controllers/ | wc -l
ls models/ | wc -l
ls docs/ref/ | wc -l
ls docs/flows/ | wc -l
```

Use the template in `references/templates.md`.

## Phase 9: Install the Doc Maintenance hook

Read `references/hooks.md` — it holds the complete script source and the wiring.

**Docify installs the hook; it does not merely recommend one.** Without it, drift is caught only on the next `/docify` run. The hook emits three signals after every Write/Edit:

| Signal | Answers |
|---|---|
| `[ref hint]` | which ref file lists this file |
| `[flow hint]` | **which end-to-end flows this file participates in** — resolved through the `# flows:` backlink, no guessing |
| `[flow gap]` | this edit added an entry point that no flow's `trigger:` covers |

Editing a file under `docs/flows/` instead triggers `[flow cap]` / `[flow law]` / `[flow wiring]` — the C9 integrity rules enforced at write time rather than only at audit time.

### Steps
```bash
cat .claude/settings.json 2>/dev/null   # inspect before touching
mkdir -p .claude/scripts
```

1. Write `.claude/scripts/docify_hooks.py` from the source in `references/hooks.md` (verbatim; adapt only the `# ── [ADAPT] Entry-point signals` block for frameworks the project uses)
2. `chmod +x .claude/scripts/docify_hooks.py`
3. Add the `PostToolUse` entry from `references/hooks.md` to `.claude/settings.json` — **merge, never overwrite**: if a `PostToolUse` array already exists, append to it and leave every existing hook intact
4. Verify: `python3 .claude/scripts/docify_hooks.py auto "$(pwd)/<a-documented-source-file>"` — expect a `[ref hint]` line, plus `[flow hint]` if that domain participates in a flow

### Rules
- The script is self-locating (`ROOT` from `__file__`) — never hardcode a project path
- The hook is silent when `docs/ref/` doesn't exist and when a file's directory has no ref coverage — no output is the correct output most of the time
- Hook output is injected into context on every Write/Edit, so it is capped at 4 lines. Do not extend it with prose
- If the user declines the hook, say so in the report and note that the CLAUDE.md `## Doc Maintenance` section still carries the manual rule

## Phase 10: Create Design System docs (MANDATORY for all frontend projects)

Every project with a UI must have a `docs/design/` layer. This is not optional — it lets a design skill, or Claude alone, produce on-brand output without a manual briefing each time.

`[design skill]` below is the UI-design skill installed where docify runs (one whose description covers designing screens or components). Where none is installed, write the same sections with "read `docs/design/tokens.md` and `docs/design/patterns.md` first" in place of invoking it.

### Detect styling system FIRST (don't assume Tailwind)

The token extraction logic differs by styling system. Run this detection before reading any tokens:

```bash
# Tailwind
ls tailwind.config.{ts,js,mjs,cjs} 2>/dev/null
grep -l "@tailwind\|@import \"tailwindcss\"" app/globals.css src/styles/*.css styles/*.css 2>/dev/null | head -1

# CSS Modules
find . -name "*.module.css" -not -path "*/node_modules/*" 2>/dev/null | head -3

# styled-components / emotion (CSS-in-JS)
grep -lE '"styled-components"|"@emotion/(styled|react)"' package.json 2>/dev/null

# Vanilla Extract
grep -lE '"@vanilla-extract/' package.json 2>/dev/null

# MUI theme
grep -lE '"@mui/material"|"@mui/system"' package.json 2>/dev/null

# Chakra UI
grep -lE '"@chakra-ui/' package.json 2>/dev/null

# Mantine
grep -lE '"@mantine/' package.json 2>/dev/null

# Plain CSS (fallback)
find . -name "*.css" -not -path "*/node_modules/*" -not -path "*/.next/*" 2>/dev/null | head -5
```

**Branch token extraction by detected system** (write this value to `_stack.json.styleSystem`):

| Detected | Token source | What to extract |
|---|---|---|
| `tailwind` | `app/globals.css` + `tailwind.config.*` | CSS custom props, Tailwind theme extensions, utility class conventions |
| `css-modules` | All `*.module.css` files + design-token CSS file (find via `find . -name "tokens*.css" -o -name "theme*.css"`) | Custom prop names, modular class conventions, scoped patterns |
| `styled-components` / `emotion` | Theme provider file (search: `grep -rE "ThemeProvider\|createTheme" src/`) | Theme object structure, breakpoints, color/space scales |
| `vanilla-extract` | `*.css.ts` theme files | `createTheme()` exports, contract definitions |
| `mui-theme` | `theme.{ts,js}` or `createTheme()` calls | Palette, typography, breakpoints, component overrides |
| `chakra-theme` | `theme/index.ts` or extendTheme call | Tokens, semantic tokens, component recipes |
| `mantine` | `MantineProvider` config + `theme.ts` | Mantine theme overrides, primary color, fontFamily |
| `plain-css` | All loose `.css` files | CSS variables, top-level class conventions |
| `null` (no styling found) | — | Skip Phase 10 entirely; project has no UI surface |

### Detect design context (after styling system identified)

```bash
# Existing design files (any system)
find . -path '*/design*' -name '*.md' | grep -v node_modules
find . -path '*/tokens*' | grep -v node_modules | head -5

# Component library config
cat components.json 2>/dev/null    # shadcn

# Font setup (works across all systems)
grep -rE "font-family|fontFamily|fontFace" app/layout.* src/app/layout.* src/styles/ 2>/dev/null | head -10
```

### Create `docs/design/` directory

```bash
mkdir -p docs/design
```

### Create `docs/design/tokens.md`

Read `app/globals.css` (or equivalent) and extract:
- **Color tokens** — every CSS custom property with its role, approximate hex, and semantic description
- **Typography** — font families, their CSS vars, and Tailwind classes. Include the type scale (text-sm through text-7xl) with px values and usage
- **Radius scale** — base value + all derived steps with px values and intended use (inputs, cards, containers)
- **Shadows** — any custom box-shadow values used in components
- **Gradients** — brand gradients with exact CSS, where they're used
- **Motion** — default transition duration/easing patterns

Format: use markdown tables for tokens. Include source CSS var name + Tailwind class + hex/value + use case.

### Create `docs/design/patterns.md`

Read 2-3 representative component files and extract:
- **Brand identity** — product name, logo description, palette mood, anti-patterns
- **Component patterns** — exact CSS/Tailwind for: primary button, ghost button, card, input, badge, gradient text
- **Layout patterns** — auth layout, dashboard layout, marketing layout — max-width, padding, flex/grid rules
- **Skeleton/loading patterns** — pulse classes, dimensions, color tokens used
- **Dark mode behavior** — how tokens invert, what needs special dark-mode attention
- **Design Activation** section — copy this block verbatim and fill in project-specific values:

```markdown
## Design Activation

Before building any new screen or significant UI component, invoke the **[design skill]** skill.

Required context to provide:
1. `docs/design/tokens.md`
2. `docs/design/patterns.md`
3. State: "[app name]. [Palette mood]. [Font names]. [Target user type]."
4. Specify screen type: [list the main screen types for this project]

Design principles for this product:
- [3-5 product-specific design principles derived from the existing UI]
```

### Create `docs/ref/design.md`

```
# design ref
`app/globals.css` — CSS custom properties: color tokens, radius scale, font mappings, dark mode
`docs/design/tokens.md` — extracted token reference: hex approximations, type scale, gradients
`docs/design/patterns.md` — component patterns, brand identity, layout patterns, design activation
`components.json` — shadcn/ui config (if present)

# touches: ref/components.md (UI components consume these tokens)
# deep context: docs/memory/design.md
```

Adjust file paths to match what actually exists in the project.

### Create `docs/memory/design.md`

One-liner invariants under `## Section` headers. Always include:
- Brand name / display name discrepancy (if any)
- Color token inversion in dark mode (if surprising)
- Font usage rules (heading vs body)
- Radius gotchas
- Component library version and style
- Design-skill reminder (last line of memory file)

### Wire `design` into CLAUDE.md

Add to the domain table:
```
| design · color · token · theme · typography · font · radius · gradient · UI · screen · mockup | `ref/design.md` → `docs/design/tokens.md` · `docs/design/patterns.md` |
```

Add a `## Design (UI/UX)` section immediately after the domain table:
```markdown
## Design (UI/UX)
**Before any new screen, page, or significant UI component:** invoke the `[design skill]` skill.

Provide as context:
1. `docs/design/tokens.md`
2. `docs/design/patterns.md`
3. State: "[project summary, palette, fonts, user type]"

**When to invoke [design skill]:**
- Building a new page or route
- Designing a non-trivial component
- Exploring UI direction before implementation
- Reviewing existing UI quality

**Design context already available — skip asset search:**
- Brand spec: `docs/design/tokens.md` + `docs/design/patterns.md`
- [Logo location if found]
- [Reference UI file]
```

### Skip conditions

Only skip Phase 10 if:
- Project has no UI (pure API, CLI, background service, library)
- No CSS/styling files found at all
- Score is 10+ and `docs/design/` already exists with valid content

## Phase 10.5: Condense CLAUDE.md (always — runs in every setup, replace, and upgrade)

Read `references/condense.md` in full before this phase.

CLAUDE.md is the only always-loaded file — its tokens are paid on every request of every session, while ref/memory/flow tokens are paid once on demand. This phase minimises always-loaded cost with **zero functionality lost**.

Runs **here** — after all content exists, before Phase 11 — because condensing can merge lookup-table rows, and `_stack.json` must be emitted from the final table.

### Procedure (summary — condense.md has the detail)
1. **Snapshot + inventory** — copy CLAUDE.md to the scratchpad; extract all six functional-unit classes (keywords · rules · protocol steps · commands · file targets · structural) into a working manifest with a destination for each
2. **Condense** — apply T1–T9; for every relocation, write the destination first and verify it landed before removing the line from CLAUDE.md
3. **Gate 1 — unit diff** — every inventoried unit must be kept, verifiably relocated, provably merged, or a verified default. Anything else is a loss → restore and retry with that unit pinned
4. **Gate 2 — probe routing** — every domain's keywords must resolve to the same ref file in the same hop count as before
5. **Clean up** — delete the snapshot and manifest only after both gates pass

### Budget
≤120 lines / ~1,200 est. tokens is the target; >200 lines scores C10 = 0.

```bash
wc -l CLAUDE.md && wc -c CLAUDE.md | awk '{print int($1/4) " est. tokens"}'
```

### The one judgment call
T6 (deleting a restated default) is the only transform that isn't mechanical. Verify the default is genuinely stated elsewhere — quote the source — or keep the line. When unsure, keep it: an extra line costs tokens, a missing rule costs correctness.

### Never condense
Keyword atoms · rules that contradict a default · project-specific commands/paths/env vars · the numbered Lookup Protocol · the spec stamp · the domain table itself. See condense.md "sacred list".

### On a re-run
If CLAUDE.md was already condensed (≤120 lines, no movable content), report "already at budget" and skip — do not re-compress a file at its floor. Repeated passes on an already-minimal file are where losses happen.

## Phase 11: Emit stack profile (always — runs in every setup, replace, and upgrade)

After all other phases finish, write `docs/_stack.json` — a machine-readable summary of everything detected. This is the **shared profile** that other skills (planning, verification, automation) read instead of re-detecting from scratch. Without this file, every consumer redoes Phase 1–10's detection work.

### Schema (v2)

```jsonc
{
  "specVersion": "3.1",                  // docify spec version — used for future migration detection
  "generatedBy": "docify",
  "generatedAt": "<ISO 8601 timestamp>",

  "stack": "next-app-router",            // one of: next-app-router · next-pages · nestjs · trpc-t3 ·
                                         //   remix · sveltekit · fastify · hono · express · django ·
                                         //   fastapi · laravel · go-stdlib · go-chi · go-gin · rust-axum ·
                                         //   react-spa · ai-only · monorepo · unknown
  "runtimeVersion": "Node 22",           // Node X · Python 3.X · Go 1.X · Rust 1.X · etc.
  "packageManager": "yarn",              // yarn · pnpm · npm · bun · pip · poetry · cargo · go · gem · composer · mvn · gradle

  "commands": {
    "dev": "yarn dev",                   // local dev server — null if no server
    "build": "yarn build",               // production build — null if interpreted
    "test": "yarn test",                 // test runner — null if no tests configured
    "verify": "yarn tsc --noEmit",       // fastest correctness check (typecheck > lint > test)
    "migrate": "yarn db:migrate",        // null if no DB migrations
    "authGenerate": "yarn auth:generate" // null if no auth lib with codegen
  },

  "libs": {
    "orm": "prisma",                     // prisma · drizzle · typeorm · mongoose · sqlalchemy · sqlx · gorm · null
    "auth": "better-auth",               // better-auth · next-auth · clerk · auth0 · supabase · custom · null
    "ai": null,                          // openai · anthropic · langchain · ai-sdk · vertex · bedrock · null
    "validation": "zod",                 // zod · yup · joi · class-validator · pydantic · null
    "ui": "shadcn"                       // shadcn · mui · chakra · mantine · radix · headlessui · null
  },

  "styleSystem": "tailwind",             // tailwind · css-modules · styled-components · emotion ·
                                         //   vanilla-extract · mui-theme · chakra-theme · plain-css · null

  "ignorePatterns": [                    // shared with other tools — never document or scan these
    "node_modules/**",
    ".next/**",
    "dist/**",
    "build/**",
    "coverage/**",
    "lib/generated/**",
    "**/generated/**",
    "prisma/migrations/**/migration.sql",
    "**/*.test.ts",
    "**/*.spec.ts"
  ],

  "domains": [                           // machine-readable lookup table — other tools read this
    {
      "name": "auth",
      "keywords": ["sign-in", "sign-up", "session", "oauth"],
      "ref": "docs/ref/auth.md",
      "memory": "docs/memory/auth.md",
      "architecture": ["docs/architecture/auth_flow.md"],
      "flows": ["docs/flows/user-signs-in.md"]    // flows this domain participates in
    }
  ],

  "flows": [                             // verb axis — a task can be scoped to a flow and verified end to end
    {
      "name": "patient-books-appointment",
      "file": "docs/flows/patient-books-appointment.md",
      "trigger": "POST /api/appointments",
      "actor": "patient",
      "terminal": "appointment.status = confirmed · confirmation email queued",
      "domains": ["appointments", "payments", "notifications"],
      "priority": "P0",                  // P0 · P1 (P2 paths never get a flow)
      "effects": ["db tx", "external: Tyro", "job: sendBookingEmail"],
      "calls": ["docs/flows/payment-authorize.md"]
    }
  ]
}
```

### Field rules

- **`specVersion`** — bump on any breaking change to this schema. Future docify runs detect older versions and offer a migration step.
- **`stack`** — one of the enum values; if no clean match, write `unknown` and add a `stackNotes` field with details
- **`commands.*`** — every command must be runnable as-is from the project root. Use `null` when not applicable; never write a placeholder.
- **`libs.*`** — null is a real value, meaning "no lib of this kind". Don't omit the field.
- **`ignorePatterns`** — always include `node_modules/**`. Add stack-specific generated dirs (`.next/**`, `dist/**`, `build/**`, codegen outputs). Add project-specific generated paths discovered in Phase 5.
- **`domains`** — must mirror the CLAUDE.md lookup table 1:1. If the table changes, this file changes; if this file changes, the table changes. Treat as a single source.
- **`domains[].flows`** — must equal the `# flows:` line in that domain's ref file. Empty array is valid (domain participates in no flow); never omit the field.
- **`flows`** — must mirror `docs/flows/` 1:1: one entry per flow file, same names, same `# domains:` membership. `effects[]` is the deduped set of effects across the flow's steps, in step order. Empty array only when Phase 6.5 skip conditions applied.

### Emission steps

1. Collect detected values from Phases 1, 2, 5, 6.5, 10:
   - Phase 1 → `stack`, `runtimeVersion`, `packageManager`, `commands.*`
   - Phase 2 → `domains[]`
   - Phase 5 → `ignorePatterns` (from generated-code policy)
   - Phase 6.5 → `flows[]`, `domains[].flows`
   - Phase 10 → `styleSystem`
   - Lib detection (any phase) → `libs.*`
2. Write `docs/_stack.json` with `specVersion: "3.1"`, current ISO timestamp, and all collected values.
3. Add `docs/_stack.json` to `.gitignore` only if the user has explicitly asked for it — by default this file is committed (it's part of the documentation system).

### Re-run behavior

- **Existing `docs/_stack.json` found, `specVersion` matches:** read it, use as starting context, update only fields that have drifted.
- **Existing `_stack.json`, `specVersion` is older:** run a migration — read old fields, map to new schema, bump version. Report what changed.
- **No `_stack.json`:** emit a fresh one as above.

### Validation gate

After writing `_stack.json`, verify:
- File parses as valid JSON
- All required fields present (`specVersion`, `stack`, `packageManager`, `commands`, `libs`, `styleSystem`, `ignorePatterns`, `domains`, `flows`)
- `commands.verify` is non-null and the command resolves (binary exists or is a valid package script)
- Every `domains[].ref` path matches an actually-created file
- `domains[]` length equals the number of **distinct ref targets** in the CLAUDE.md lookup table (Phase 10.5 T3 may merge rows that share a target — count targets, not rows)
- `flows[]` length equals the file count in `docs/flows/` (excluding `_index.md`)
- Every `flows[].file` and every `flows[].calls[]` target resolves to an existing file
- Every domain named in `flows[].domains` exists in `domains[]`, and that domain's `flows` array names this flow back

If any check fails, fix the file before reporting completion.

## Phase 12: Self-score gate (always — runs after Phase 11)

Re-run the scoring rubric (`references/scoring.md`) on the freshly written output — never claim a score without verifying it against the files actually written.

### Procedure

1. Pick 1 representative task domain (e.g., the first row in the lookup table — call it the **probe domain**), and 1 **probe flow** (the highest-priority P0 flow).
2. Mentally simulate the lookup for a real task in that domain. Walk through all 10 criteria using the actual files just written:
   - **C1 — Hop count:** count files Claude would open. Must be ≤2 (CLAUDE.md + ref + memory = 2 since CLAUDE.md is always loaded).
   - **C2 — Search stops:** name a specific source file in that domain. Confirm it's reachable from `docs/ref/<probe>.md` without grep.
   - **C3 — Lookup determinism:** check CLAUDE.md has the numbered Lookup Protocol AND a keyword→file table. Both required.
   - **C4 — Token efficiency:** `wc -l docs/ref/<probe>.md` — must be ≤20. Open it — every line must be a path, `# touches:`, `# deep context:`, or blank. No prose.
   - **C5 — Format discipline:** open `docs/memory/<probe>.md` — no line may contain a backtick path. Open `docs/ref/<probe>.md` — no line may contain prose sentences.
   - **C6 — Memory coverage:** every domain in the CLAUDE.md table has a `docs/memory/<domain>.md` file with ≥1 non-obvious fact under a `## Section` header.
   - **C7 — Cross-domain wiring:** every ref file ends with `# deep context:` and includes `# touches:` if the domain shares data with another.
   - **C8 — Flow coverage:** re-run the P0/P1 entry-point discovery from Phase 6.5. Every hit maps to exactly one flow file. Open the probe flow — `wc -l` ≤40, ≤12 steps, every effect from the closed set, `## Failure edges` non-empty.
   - **C9 — Flow↔ref integrity:** for the probe flow, every domain in `# domains:` exists in the CLAUDE.md table AND names this flow in its ref `# flows:` line. Every flow file appears in `docs/flows/_index.md`. Every `# calls:` target exists.
   - **C10 — Entry-point economy:** `wc -l CLAUDE.md` ≤120. Then read it line by line and apply the condense.md test — any line only *some* requests need must already have been relocated in Phase 10.5.
3. Each criterion: 0/1/2. Sum (max 20).

### Pass/fail

- **20/20** — proceed to output.md report.
- **<20** — identify which criteria failed. For each, run the criterion-to-action fix from `scoring.md` "Criterion-to-action mapping". Re-score. Maximum 2 retry passes.
- **Still <20 after 2 retries** — emit a "partial completion" report listing the failing criteria + what was attempted. Never report 20/20 if the score didn't reach 20.

### Hard gate

The skill cannot emit a "Docify Complete" report unless the final self-score is 20/20 OR an explicit partial-completion report is shown. No exceptions.

If Phase 6.5 skip conditions applied (library/config-only/single-command CLI), C8 and C9 are scored **N/A** and the maximum becomes 16 — state this explicitly in the report rather than silently rescaling.

**C10 never justifies breaking another criterion.** If hitting the line budget would mean dropping a keyword atom (C3), a memory pointer (C7), or the flow step (C8), keep the line and score C10 = 1 with the reason stated. Economy is the last criterion for a reason.

## Replacing an existing system (score 0–9)

1. Back up: `cp CLAUDE.md CLAUDE.md.bak && cp -r docs/ docs.bak/` (or equivalent dirs)
2. Extract any genuine memory content from old files before deleting
3. Follow Phases 4–12 above (6.5 included — flows are not optional on a replace)
4. Migrate extracted invariants into new `docs/memory/<domain>.md` files
5. Delete `.bak` files after verifying

## Upgrading a partial system (score 10–14)

Only fix failing criteria — don't rewrite what passes. Use the criterion-to-action table:

| Failing criterion | What to do |
|---|---|
| **C1** hop count >2 | Add domain keyword table to CLAUDE.md; verify ref files don't require opening architecture just to find files |
| **C2** searching required | Create ref files for all undocumented domains; every source file must be reachable from CLAUDE.md table without grep |
| **C3** no determinism | Add numbered `## Lookup Protocol` to CLAUDE.md entry point; add keyword→file table if missing |
| **C4** bloated files | Strip every prose sentence from ref → move to memory; apply sub-domain pattern if any ref exceeds 20 lines; remove generated file entries |
| **C5** no format law | Add `## Doc Maintenance` with explicit ref/memory rules to CLAUDE.md; audit all files and fix violations |
| **C6** memory gaps | Create `docs/memory/<domain>.md` for every domain that lacks one; read source files to populate — never guess |
| **C7** no wiring | Add `# touches:` to every ref file that shares data with another domain; add `# deep context:` as last line of every ref file |
| **C8** no/thin flows | Run Phase 6.5 in full — enumerate entry points, write a flow for every P0/P1 hit, add `docs/flows/_index.md`; split any flow over 40 lines / 12 steps |
| **C9** flows not wired | Add `# flows:` to every participating ref file; add missing `_index.md` rows; fix `# domains:` names that don't match the CLAUDE.md table; resolve dangling `# calls:` |
| **C10** CLAUDE.md over budget | Run Phase 10.5 — inventory units, apply T1–T9, relocate domain-specific rules to memory and write-time law to `ref/_format.md`, pass both losslessness gates |

**What to preserve:** any ref files that are already path-only and under 20 lines; any memory files with genuine non-obvious content; existing architecture files that accurately describe subsystem internals; any existing flow-like docs (`docs/flows/`, sequence docs) — reformat them to the flow law rather than rewriting from scratch. Never rewrite a passing file.

**Existing architecture files that are really flows:** if an architecture file is a step-by-step end-to-end path (its `## Flow / Sequence` section is the bulk of it), convert it to `docs/flows/<actor>-<verb>-<object>.md` and leave behind only the subsystem internals. Do not keep both — duplicated sequences drift.

## Migrating alternative naming (Pattern C from audit.md)

If the system uses different directory names but equivalent concepts:

```bash
# Example: context/ → docs/ref/, notes/ → docs/memory/
mkdir -p docs/ref docs/memory docs/architecture
cp context/*.md docs/ref/
cp notes/*.md docs/memory/
# Then clean up format violations in each file
```

Update CLAUDE.md entry point to point to new paths.
If user prefers old naming — skip the rename, just fix content and add Lookup Protocol.

## Migrating from a single large file (Pattern A from audit.md)

Read the large file carefully and split every line into the right layer:

| Content type | Destination |
|---|---|
| File paths with descriptions | `docs/ref/<domain>.md` |
| Invariants, gotchas, constraints | `docs/memory/<domain>.md` |
| End-to-end paths (trigger → steps → outcome) | `docs/flows/<actor>-<verb>-<object>.md` |
| Subsystem internals, mechanism explanations | `docs/architecture/<name>.md` |
| Rules, code style, constraints | `CLAUDE.md ## Rules` |
| Domain→file mappings | `CLAUDE.md` lookup table |

Then build the Lookup Protocol fresh using the domain table, and run Phase 6.5 to verify the extracted flows against real entry points — a sequence written in prose is a lead, not evidence.

## Migrating from memory-bank pattern (Pattern B from audit.md)

Memory bank has good invariant content but no ref layer:

1. Read all existing memory files — keep content, just reformat to one-liners under `## Section` headers
2. Create `docs/ref/<domain>.md` for each memory file — read actual source files to populate
3. Strip any file paths from memory files (move to ref)
4. Add `# deep context: docs/memory/<domain>.md` to each ref file
5. Build CLAUDE.md with Lookup Protocol and domain table pointing to new ref files

## Monorepo handling

Detect monorepo structure and tooling first:
```bash
ls apps/ packages/ services/ libs/ 2>/dev/null
cat package.json 2>/dev/null | grep -E '"workspaces"|"turbo"'
ls turbo.json nx.json pnpm-workspace.yaml lerna.json 2>/dev/null
```

| Signal | Tooling | Notes |
|---|---|---|
| `turbo.json` | **Turborepo** | `apps/` + `packages/` standard layout |
| `nx.json` | **Nx** | `apps/` + `libs/` — libs may be shared cross-app |
| `pnpm-workspace.yaml` | **pnpm workspaces** | No prescribed layout — check `packages:` in yaml |
| `lerna.json` | **Lerna** | Legacy; `packages/` directory |
| `"workspaces"` in package.json | **Yarn/npm workspaces** | Layout varies |

### Rule: one CLAUDE.md per app, one shared root CLAUDE.md

**Root `CLAUDE.md`** — covers: monorepo tooling, shared packages, how apps relate to each other, cross-app conventions.

**Per-app `CLAUDE.md`** — covers: that app's stack, its own domain table, its own Lookup Protocol pointing to `apps/<name>/docs/`.

```
monorepo/
├── CLAUDE.md                    ← root: tooling + shared packages + cross-app map
├── apps/
│   ├── web/
│   │   ├── CLAUDE.md            ← web app: Next.js, its domains, its Lookup Protocol
│   │   └── docs/
│   │       ├── ref/
│   │       ├── memory/
│   │       ├── flows/
│   │       └── architecture/
│   └── api/
│       ├── CLAUDE.md            ← api app: Express, its domains, its Lookup Protocol
│       └── docs/
│           ├── ref/
│           ├── memory/
│           ├── flows/
│           └── architecture/
└── packages/
    └── ui/
        └── CLAUDE.md            ← shared UI: component library, design tokens
```

### Shared domain handling
If `auth` exists in both `apps/web` and `apps/api`:
- Each app documents its own auth files in its own `ref/auth.md`
- Root CLAUDE.md documents the shared auth package (if any) in its own table
- Use `# touches:` with absolute-ish paths: `# touches: apps/api/docs/ref/auth.md (token issued here)`

### Cross-app flows
A flow that starts in one app and terminates in another (web submits → api processes → worker settles) lives in the **app that owns the trigger**, and names the other apps' domains with an app prefix: `# domains: web/checkout · api/payments`. Add a `## Flows` section to the root CLAUDE.md listing only cross-app flows with their owning app — per-app flows stay in their app's `_index.md`.

### Root CLAUDE.md structure for monorepos
```markdown
# <Project> — Monorepo
<tooling stack> · Turborepo/Nx/Lerna · Node <version>
<install> · <build all> · <dev all>

## Apps
| App | Stack | CLAUDE.md |
|---|---|---|
| apps/web | Next.js 14 · TypeScript | apps/web/CLAUDE.md |
| apps/api | Express · MySQL | apps/api/CLAUDE.md |

## Shared Packages
| Package | Purpose | Ref |
|---|---|---|
| packages/ui | Component library | packages/ui/CLAUDE.md |
| packages/utils | Shared utilities | — |

## Cross-app conventions
- <shared env var naming>
- <shared type packages>
- <deployment notes>
```
