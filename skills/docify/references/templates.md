# Docify — Templates

## CLAUDE.md template

```markdown
<!-- docify-spec: 3.1 -->
# <Project Name>
<Stack> · <Key libs> · <Entry point>
<dev command> · <prod command> · <other commands>

## Lookup Protocol
1. **Match keywords → table** — read all matching `ref` files
2. **Read memory** — open `docs/memory/<domain>.md` for every ref opened; always
3. **Check `# touches:`** — pull in any cross-domain ref + memory the task touches
4. **Flow** — task names a user action · "the whole X feature" · a bug reported as a symptom → read `docs/flows/_index.md` → the one matching flow → then only the refs it names
5. **Architecture** — only for: subsystem internals · "how does X work" — files in `docs/architecture/`: <list filenames without extension>
6. **New feature** — read `docs/TREE.md` before writing to confirm placement

| Task involves | Read |
|---|---|
| <keywords> | `ref/<domain>.md` |
| <keywords> | `ref/<domain>.md` · `architecture/<file>.md` |

## Rules
- <critical constraint 1>
- <critical constraint 2>
- <code style rules>

## New Feature
`<file1>` → `<file2>` → `<file3>` → <mount/register step>

## Doc Maintenance (MANDATORY)
Hook emits `[ref hint]` · `[flow hint]` · `[flow gap]` after every Write/Edit — act on each immediately.
Format law: `docs/ref/_format.md` — read before writing any ref/memory/flow file.
```

**Condensed by construction (T2).** The full format law lives in `docs/ref/_format.md`, not here — it is needed only when *writing* docs, but the entry point is loaded on every request. Two lines replace fifteen with no loss: the pointer names the destination and the protocol reaches it.

---

## ref/_format.md template

The write-time format law, relocated out of CLAUDE.md by Phase 10.5 / T2. Read when writing docs, never on every request.

```markdown
# Doc format law

## ref/<domain>.md
Every line must be one of: `` `path` — what it exports/does `` · `# touches: ref/<domain>.md (reason)` · `# flows: flows/<flow>.md` · `# deep context: docs/memory/<domain>.md` (last line)
**Nothing else.** No prose, no invariants — those go in memory.
Order: paths → `# touches:` → `# flows:` → `# deep context:`. Max 20 lines; over that, use the sub-domain pattern.

## memory/<domain>.md
Every line must be one of: a terse one-liner under a `## Section` header · a `## Section` header itself
**Nothing else.** No file paths — those go in ref. Only things that would surprise a developer.
Create `docs/memory/<domain>.md` if it doesn't exist yet.

## flows/<actor>-<verb>-<object>.md
Changed a step, effect, or failure edge of an existing path → update the flow.
Added an entry point that moves money, touches auth, calls an external service, or enqueues a job → create a flow, add it to `docs/flows/_index.md`, and add a `# flows:` backlink to every participating ref.
Required lines in order: `# Title` · `trigger:` · `actor:` · `terminal:` · step table · `## Failure edges` · `# domains:` · optional `# calls:` · `# deep context:`
**Max 40 lines, max 12 steps.** One effect per step from the closed set. No internals — flows name steps and point at refs.

## architecture/<name>.md
Subsystem internals only. Never restate a flow's sequence — link to the flow instead.

## CLAUDE.md
≤120 lines. Anything only *some* requests need belongs in memory, a flow, this file, or TREE.md — not in the entry point.
```

---

## ref/<domain>.md template

```markdown
# <domain> ref
`path/to/router.js` — exports: <list key exports>
`path/to/controller.js` — <what it does>
`path/to/model.js` — <table name, key fields>
`path/to/helper.js` — exports: <list key functions>

# touches: ref/<related>.md (<reason>)
# flows: flows/<flow-a>.md · flows/<flow-b>.md
# deep context: docs/memory/<domain>.md
```

**Rules:**
- Every line is a file path, `# touches:`, `# flows:`, or `# deep context:`
- `# deep context:` is always the last line
- Order: `# touches:` → `# flows:` → `# deep context:`
- `# flows:` lists every flow this domain participates in — omit only if the domain is in no flow
- Blank line between file list and the `#` lines is allowed
- Max 20 lines total
- No invariants, no prose, no section headers

---

## memory/<domain>.md template

```markdown
## Auth / Access
Non-obvious permission constraint
Gotcha about token handling

## Data Model
Surprising field type or constraint
Enum values that aren't obvious from the name

## API Quirks
Endpoint that behaves differently than expected
Side effect that fires on mutation

## Integration
How this domain interacts with <other domain>
Event that triggers cross-domain behavior
```

**Rules:**
- Every line is a one-liner fact or a `## Section` header
- No file paths (those are in ref)
- No obvious facts
- No prose — fragments are fine
- No size limit, but keep it scannable

---

## flows/<actor>-<verb>-<object>.md template

```markdown
# <Actor> <verbs> <object>
trigger: <METHOD /path | event name | cron schedule | handler>
actor: <who starts it — include auth state>
terminal: <observable end condition>

| # | Step | Domain | Effect |
|---|---|---|---|
| 1 | <what happens> | <domain> | read |
| 2 | <what happens> | <domain> | db tx |
| 3 | <what happens> | <domain> | external: <service> |
| 4 | <what happens> | <domain> | job: <jobName> |

## Failure edges
<step #> <condition> → <compensating action>
<step #> <condition> → <compensating action>

# domains: <domain> · <domain> · <domain>
# calls: flows/<sub-flow>.md
# deep context: docs/memory/<primary-domain>.md
```

**Rules:** verb-first kebab-case filename · ≤40 lines · ≤12 steps · one effect per step from the closed set (`references/flows.md`) · `## Failure edges` mandatory · no code, no internals · `# deep context:` last.

---

## flows/_index.md template

```markdown
# Flows
> Verb axis. Domains say where code lives; flows say what the app does.

## <Actor>
`<flow-file>.md` — <trigger> → <terminal>
`<flow-file>.md` — <trigger> → <terminal>

## System
`<flow-file>.md` — <trigger> → <terminal>
```

**Rules:** grouped by actor · one line per flow, format `` `<file>.md` — <trigger> → <terminal> `` · nothing else.

---

## TREE.md template

```markdown
# <project>/ — Directory Map
> Auto-generated. Use CLAUDE.md domain table → docs/ref/<domain>.md to find files by task.
> Working on a whole feature or a symptom-shaped bug? Start at docs/flows/_index.md.

<main-dir>/  [N files] file1.js, file2.js, ...
<sub-dir>/   [N files] — description of what lives here

docs/  [N dirs] — ref/, memory/, flows/, architecture/
docs/ref/  [N files] — domain reference files — read per task
docs/memory/  [N files] — non-obvious invariants per domain
docs/flows/  [N files] — end-to-end paths — <flow1> · <flow2> · <flow3>
docs/architecture/  [N files] — <name1> · <name2> · <name3>
```

---

## architecture/<name>.md template

```markdown
# <Subsystem Name>

## Overview
One-paragraph description of what this subsystem does and why it exists.

## Key Files
List the 3-5 most important files with their role (not a full inventory — that's in ref).

## Flow / Sequence
Step-by-step description of the main operation:
1. Step one
2. Step two
3. Step three

## Configuration
Env vars, config files, feature flags that affect this subsystem.

## Gotchas
Non-obvious constraints, race conditions, ordering requirements.

## Integration Points
How this subsystem connects to other parts of the codebase.
```

---

## Stack-specific CLAUDE.md variants

### NestJS

```markdown
# <Project>
NestJS · TypeScript · <ORM: TypeORM/Prisma> · <DB> · Port <N> · Entry: src/main.ts
`npm run start:dev` · `npm run build` · `npm run test`

## Lookup Protocol
1. Match keywords → table — read matching ref files
2. Read memory — open docs/memory/<domain>.md for every ref opened; always
3. Check # touches: — pull cross-domain ref + memory
4. Flow — user action · whole feature · symptom bug → docs/flows/_index.md → the one flow → only the refs it names
5. Architecture — for: guard/pipe chain internals · "how does X work" — files: guards · interceptors · pipes · modules
6. New feature — read docs/TREE.md before writing

| Task involves | Read |
|---|---|
| login · JWT · guards · roles | ref/auth.md · architecture/guards.md |
| <domain> | ref/<domain>.md |

## Rules
- Every module is self-contained — no cross-module imports except shared/
- DTOs use class-validator decorators — never plain objects for body
- Services only — no business logic in controllers
- Guards for auth, Pipes for validation, Interceptors for transform/logging
- Inject via constructor — never new() a service

## New Feature
`dto/<name>.dto.ts` → `entities/<name>.entity.ts` → `<name>.service.ts` → `<name>.controller.ts` → `<name>.module.ts` → register in `app.module.ts`
```

### tRPC (T3 Stack)

```markdown
# <Project>
Next.js App Router · tRPC · Prisma · TypeScript · <DB>
`npm run dev` · `npm run db:push` · `npm run db:studio`

## Lookup Protocol
1. Match keywords → table — read matching ref files
2. Read memory — open docs/memory/<domain>.md for every ref opened; always
3. Check # touches: — pull cross-domain ref + memory
4. Flow — user action · whole feature · symptom bug → docs/flows/_index.md → the one flow → only the refs it names
5. Architecture — for: context building · middleware chain — files: trpc_context · trpc_middleware
6. New feature — read docs/TREE.md before writing

| Task involves | Read |
|---|---|
| auth · session · context | ref/auth.md · architecture/trpc_context.md |
| <domain> | ref/<domain>.md |

## Rules
- All mutations use `protectedProcedure` — never `publicProcedure` for auth-required ops
- Input validation: Zod schema on every procedure — never skip
- Server-only: routers are never imported client-side directly — use `api.<router>.<procedure>`
- Context built once per request in `src/server/api/trpc.ts`

## New Feature
`src/server/api/routers/<name>.ts` (schema + procedures) → register in `src/server/api/root.ts` → client: `api.<name>.<procedure>`
```

### SvelteKit

```markdown
# <Project>
SvelteKit · TypeScript · <ORM> · <DB>
`npm run dev` · `npm run build` · `npm run preview`

## Lookup Protocol
1. Match keywords → table — read matching ref files
2. Read memory — open docs/memory/<domain>.md for every ref opened; always
3. Check # touches: — pull cross-domain ref + memory
4. Flow — user action · whole feature · symptom bug → docs/flows/_index.md → the one flow → only the refs it names
5. Architecture — for: hook chain · SSR/SSG decision — files: hooks · routing_auth · form_actions
6. New feature — read docs/TREE.md before writing

| Task involves | Read |
|---|---|
| auth · session · redirects | ref/auth.md · architecture/routing_auth.md |
| <domain> | ref/<domain>.md |

## Rules
- `+page.server.ts` for all data loading and form actions — never fetch in `+page.svelte`
- `locals.user` set in `hooks.server.ts` — all auth checks read from locals
- No `$app/stores` in server files — server = no reactive context

## New Feature
`+page.server.ts` (load + actions) → `+page.svelte` (UI) → register route via directory
```

### Remix

```markdown
# <Project>
Remix · TypeScript · <ORM> · <DB>
`npm run dev` · `npm run build` · `npm run start`

## Lookup Protocol
1. Match keywords → table — read matching ref files
2. Read memory — open docs/memory/<domain>.md for every ref opened; always
3. Check # touches: — pull cross-domain ref + memory
4. Flow — user action · whole feature · symptom bug → docs/flows/_index.md → the one flow → only the refs it names
5. Architecture — for: error boundary chain · nested layout — files: routing_auth · loaders · error_boundaries
6. New feature — read docs/TREE.md before writing

| Task involves | Read |
|---|---|
| auth · session · redirects | ref/auth.md · architecture/routing_auth.md |
| <domain> | ref/<domain>.md |

## Rules
- `loader` for GET data, `action` for mutations — never fetch in component body
- `json()` / `redirect()` from `@remix-run/node` — not browser fetch
- Error boundaries colocated with each route file

## New Feature
`app/routes/<name>.tsx` (loader + action + component) → nested under layout route if needed
```

### Go (standard layout)

```markdown
# <Project>
Go <version> · <framework: Chi/Gin/Echo> · <DB> · Entry: cmd/server/main.go
`go run ./cmd/server` · `go build ./...` · `go test ./...`

## Lookup Protocol
1. Match keywords → table — read matching ref files
2. Read memory — open docs/memory/<domain>.md for every ref opened; always
3. Check # touches: — pull cross-domain ref + memory
4. Flow — user action · whole feature · symptom bug → docs/flows/_index.md → the one flow → only the refs it names
5. Architecture — for: middleware chain · "how does X work" — files: middleware · handlers · repositories
6. New feature — read docs/TREE.md before writing

| Task involves | Read |
|---|---|
| auth · JWT · middleware | ref/auth.md · architecture/middleware.md |
| <domain> | ref/<domain>.md |

## Rules
- Interfaces in the consuming package — never in the defining package
- Errors wrapped with context: `fmt.Errorf("op: %w", err)`
- No global state — inject dependencies via struct fields
- Repository pattern: handler → service → repository (never handler → DB directly)

## New Feature
`internal/<domain>/entity.go` → `internal/<domain>/repository.go` → `internal/<domain>/service.go` → `internal/<domain>/handler.go` → register route in `cmd/server/routes.go`
```

### Django

```markdown
# <Project>
Django <version> · Python <version> · DRF · <DB>
`python manage.py runserver` · `python manage.py migrate` · `python manage.py test`

## Lookup Protocol
1. Match keywords → table — read matching ref files
2. Read memory — open docs/memory/<domain>.md for every ref opened; always
3. Check # touches: — pull cross-domain ref + memory
4. Flow — user action · whole feature · symptom bug → docs/flows/_index.md → the one flow → only the refs it names
5. Architecture — for: signal chain · permission classes — files: permissions · signals · serializers
6. New feature — read docs/TREE.md before writing

| Task involves | Read |
|---|---|
| auth · permissions · JWT | ref/auth.md · architecture/permissions.md |
| <domain> | ref/<domain>.md |

## Rules
- ViewSets for CRUD — never raw function views for DRF endpoints
- Signals only for decoupled side-effects — never for primary business logic
- `select_related` / `prefetch_related` on any query that traverses FK

## New Feature
`<app>/models.py` → `<app>/serializers.py` → `<app>/views.py` → `<app>/urls.py` → include in `config/urls.py`
```

### AI/LLM layer (add-on to any stack)

Add this domain to any project's CLAUDE.md when an LLM library is imported:

```markdown
| prompt · chain · agent · embedding · RAG · completion · tool | ref/ai.md · architecture/llm_pipeline.md |
```

`docs/ref/ai.md` format:
```
# ai ref
`src/ai/client.ts` — LLM client init, model config, retry wrapper
`src/ai/prompts/summarise.ts` — system + user prompt template for X
`src/ai/tools/search.ts` — tool definition: name, description, schema, handler
`src/ai/chains/rag.ts` — retrieval chain: embed → search → prompt → complete

# touches: ref/globals.md (env vars: OPENAI_API_KEY, MODEL_NAME)
# deep context: docs/memory/ai.md
```

`docs/architecture/llm_pipeline.md` must cover:
- Which model(s), provider(s), and SDK version
- Context window budget — what gets truncated and how
- Prompt template locations and how they're versioned
- RAG flow if present: chunking strategy, embedding model, vector store, retrieval k
- Tool/function registration pattern
- Cost control: caching, batching, rate limit handling
- Env vars: which key, which model name, which base URL

---

### Infra-as-code (add-on to any stack)

Add this domain when `terraform/`, `k8s/`, `.github/workflows/`, or `docker-compose.yml` exist:

```markdown
| deploy · CI · CD · docker · terraform · k8s · pipeline · environment | ref/infra.md · architecture/deployment.md |
```

`docs/ref/infra.md` format:
```
# infra ref
`.github/workflows/deploy.yml` — CI/CD: test → build → deploy to <env>
`docker-compose.yml` — local dev: services, ports, volumes
`Dockerfile` — build: base image, build args, exposed port
`terraform/main.tf` — AWS infra: VPC, ECS/EC2, RDS, S3
`k8s/deployment.yaml` — k8s: replicas, resource limits, liveness probe
`.env.example` — all required env vars with descriptions

# deep context: docs/memory/infra.md
```

`docs/architecture/deployment.md` must cover:
- Environment topology: dev / staging / prod — what differs between them
- Deployment pipeline: trigger → steps → rollback procedure
- Secrets management: where secrets live, how they're injected
- Service dependencies: what connects to what, which ports
- Env vars: full list with values per environment (no actual secrets — just names + where to find them)

---

## Design file templates (frontend only — MANDATORY)

### `docs/design/tokens.md` template

```markdown
# <Project Name> — Design Tokens
> Source of truth: `app/globals.css`. Extracted as design-skill context.

## Color Palette

### Light Mode
| Role | Token | Hex | Notes |
|---|---|---|---|
| Background | `--background` | `#XXXXXX` | |
| Foreground | `--foreground` | `#XXXXXX` | |
| Primary | `--primary` | `#XXXXXX` | Main CTA color |
| Accent | `--accent` | `#XXXXXX` | Hover, highlights |
| Muted | `--muted` | `#XXXXXX` | Subdued surfaces |
| Muted fg | `--muted-foreground` | `#XXXXXX` | |
| Border | `--border` | `#XXXXXX` | |
| Destructive | `--destructive` | `#XXXXXX` | |

### Dark Mode
| Role | Token | Hex |
|---|---|---|
| Background | `--background` | `#XXXXXX` |
| Primary | `--primary` | `#XXXXXX` |

## Gradients
```css
/* Brand gradient */
background: linear-gradient(<angle>, <color1>, <color2>);
/* Used on: <list> */
```

## Typography
| Role | Font | Tailwind | Notes |
|---|---|---|---|
| Headings | <FontName> | `font-heading` | |
| Body | <FontName> | `font-sans` | |
| Mono | <FontName> | `font-mono` | |

### Type Scale
```
text-7xl = 72px — Hero headline
text-5xl = 48px — Section title
text-xl  = 20px — Subheading
text-base = 16px — Body
text-sm   = 14px — Labels
text-xs   = 12px — Badges
```

## Border Radius Scale
| Token | Value | Use |
|---|---|---|
| `--radius-sm` | <Xpx> | Small elements |
| `--radius-md` | <Xpx> | Inputs, buttons |
| `--radius-lg` | <Xpx> | Cards |
| `--radius-xl` | <Xpx> | Containers |

## Motion
- Default transition: `transition-all duration-<N>`
- Hover scale: `hover:scale-[1.0X]`
```

---

### `docs/design/patterns.md` template

```markdown
# <Project Name> — Visual Patterns

## Brand Identity
| Property | Value |
|---|---|
| Brand name | <name> |
| Brand mark | <description — icon shape, colors, size> |
| Palette mood | <3-5 words: e.g. "calm, clinical, trustworthy"> |
| Anti-patterns | <what NOT to do: e.g. "no purple gradients, no neon"> |

## Component Patterns

### Primary CTA Button
```css
background: <gradient or color>;
border-radius: <value>;
height: <Npx>;
font-size: <Npx>;
font-weight: 600;
transition: all <N>ms;
hover: <effect>;
```

### Card
```css
background: <value>;
border: <value>;
border-radius: <value>;
padding: <value>;
```

### Input
```css
border-radius: <value>;
background: var(--input);
```

### Badge / Eyebrow
```css
background: <value>;
border-radius: 9999px;
font-size: 12px;
font-weight: 500;
```

## Layout Patterns

### <Layout Name> (auth / dashboard / marketing)
- Max width: `max-w-<N> mx-auto px-<N>`
- Heading: `text-<N>xl font-<weight> tracking-tight font-heading`
- Grid: `grid-cols-<N> gap-<N>`

## Skeleton / Loading
```css
animate-pulse rounded-xl bg-input   /* shape */
animate-pulse rounded-lg bg-muted   /* text */
```

## Dark Mode
- [surprising token inversions]
- [components that need special dark treatment]

## Design Activation

Before building any new screen or significant UI component, invoke the **[design skill]** skill.

Required context:
1. `docs/design/tokens.md`
2. `docs/design/patterns.md`
3. State: "[app name]. [Palette description]. [Font names]. [Target user type]."
4. Screen type: [list main screen types]

Design principles:
- [principle 1 — derived from existing UI]
- [principle 2]
- [principle 3]

Design context available (skip asset search):
- Brand spec: `docs/design/tokens.md` + `docs/design/patterns.md`
- Logo: [location in codebase]
- Reference UI: [key component files]

## Component Library
- Library: <shadcn / MUI / Radix / etc.>
- Style: <variant>
- Install: `npx shadcn add <component>` (never copy-paste manually)
- Location: `components/ui/` — never modify directly; extend via composition
```

---

### CLAUDE.md `## Design (UI/UX)` section template

```markdown
## Design (UI/UX)
**Before any new screen, page, or significant UI component:** invoke the `[design skill]` skill.

Provide as context:
1. `docs/design/tokens.md`
2. `docs/design/patterns.md`
3. State: "[app summary · palette · fonts · user type]"

**When to invoke [design skill]:**
- Building a new page or route
- Designing a non-trivial component
- Exploring UI direction before implementation
- Reviewing existing UI quality ("is this good?", "how can this look better?")

**Design context already available — skip asset search:**
- Brand spec: `docs/design/tokens.md` + `docs/design/patterns.md`
- Logo: [location]
- Reference UI: [key component file]
```
