# Docify — Doc Maintenance Hooks

Docify **ships** the hook, it doesn't just recommend one. Without it, ref/memory/flow drift is caught only on the next `/docify` run — days or weeks of stale docs.

The hook answers three questions at write time, all mechanically:

| Signal | Question | Resolved by |
|---|---|---|
| `[ref hint]` | Which ref file lists this file? | scanning `docs/ref/*.md` for the backticked path |
| `[flow hint]` | **Which end-to-end flows does this file participate in?** | the `# flows:` backlink on those refs |
| `[flow gap]` | Did this edit add an entry point no flow covers? | entry-point signals in the file vs. `trigger:` lines across `docs/flows/` |

`[flow hint]` is the payoff of the bidirectional wiring: editing `cartController.js` tells you it participates in checkout, voucher-redemption, and abandoned-cart-email — without reading a single flow file.

**Hook output is context too.** It is injected on every Write/Edit, so it obeys the same economy law as CLAUDE.md: never more than 4 lines, no prose, silent when there is nothing to say.

---

## Install (Phase 9)

```bash
mkdir -p .claude/scripts
# write .claude/scripts/docify_hooks.py from the source below
chmod +x .claude/scripts/docify_hooks.py
```

Wire it in `.claude/settings.json` — merge into existing hooks rather than overwriting:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "python3 \"$CLAUDE_PROJECT_DIR/.claude/scripts/docify_hooks.py\" post-tool"
          }
        ]
      }
    ]
  }
}
```

If `.claude/settings.json` already has a `PostToolUse` array, append this entry — never replace the array. If the project has no `.claude/` directory, create it.

Verify:
```bash
python3 .claude/scripts/docify_hooks.py auto "$(pwd)/<some-source-file>"
```
Expect either JSON with `additionalContext`, or no output when the file is in no ref file.

---

## Source — `.claude/scripts/docify_hooks.py`

```python
#!/usr/bin/env python3
"""
docify hook script.
Emits ref / flow / gap hints after Write and Edit so docs never drift silently.

Usage (called by .claude/settings.json):
  docify_hooks.py post-tool     ← after Write|Edit (reads file_path from stdin)

Manual invocation (for testing):
  docify_hooks.py auto <absolute_file_path>
"""

import sys
import os
import re
import json

# Self-locating: script lives at <project>/.claude/scripts/docify_hooks.py
# Three dirname() calls walk up: scripts/ → .claude/ → project root
ROOT  = os.path.dirname(os.path.dirname(os.path.dirname(os.path.abspath(__file__))))
DOCS  = os.path.join(ROOT, "docs")
REF   = os.path.join(DOCS, "ref")
FLOWS = os.path.join(DOCS, "flows")

MAX_FLOW_LINES = 40
MAX_FLOW_STEPS = 12


# ── Output ────────────────────────────────────────────────────────────────────

def emit(lines):
    """Send additionalContext back to Claude. Silent when there's nothing to say."""
    lines = [l for l in lines if l]
    if not lines:
        return
    print(json.dumps({
        "hookSpecificOutput": {
            "hookEventName": "PostToolUse",
            "additionalContext": "\n".join(lines[:4])
        }
    }))


# ── File helpers ──────────────────────────────────────────────────────────────

def read(path: str) -> str:
    if not os.path.exists(path):
        return ""
    try:
        with open(path) as f:
            return f.read()
    except OSError:
        return ""

def md_files(directory: str):
    if not os.path.isdir(directory):
        return []
    return sorted(f for f in os.listdir(directory)
                  if f.endswith(".md") and not f.startswith("_"))


# ── Ref resolution ────────────────────────────────────────────────────────────

def refs_for(rel: str):
    """Ref files listing this path. Exact backticked match, basename fallback."""
    exact, loose = [], []
    base = os.path.basename(rel)
    for name in md_files(REF):
        content = read(os.path.join(REF, name))
        if f"`{rel}`" in content:
            exact.append(name)
        elif f"`{base}`" in content or f"/{base}`" in content:
            loose.append(name)
    return exact or loose

def dir_is_documented(rel: str) -> bool:
    """True if any ref already lists a sibling in this file's directory.

    Gates [ref gap] so the hook stays quiet about config files, one-off
    scripts, and other paths that were never meant to live in a ref.
    """
    directory = os.path.dirname(rel)
    if not directory:
        return False
    needle = f"`{directory}/"
    return any(needle in read(os.path.join(REF, n)) for n in md_files(REF))


# ── Flow resolution ───────────────────────────────────────────────────────────

def flows_for(ref_names):
    """Flows these refs back-link to, via their '# flows:' line."""
    found = []
    for name in ref_names:
        for line in read(os.path.join(REF, name)).splitlines():
            if line.startswith("# flows:"):
                found += re.findall(r"([\w.-]+\.md)", line.split(":", 1)[1])
    return list(dict.fromkeys(found))

def flow_triggers():
    """Every 'trigger:' line across docs/flows/, lowercased."""
    out = []
    for name in md_files(FLOWS):
        for line in read(os.path.join(FLOWS, name)).splitlines():
            if line.lower().startswith("trigger:"):
                out.append(line.split(":", 1)[1].strip().lower())
    return out


# ── [ADAPT] Entry-point signals ───────────────────────────────────────────────
# Mirrors the P0/P1 discovery greps in docify references/flows.md.
# Add framework-specific patterns here; keep the label short — it lands in context.

ENTRY_SIGNALS = [
    (r"\b(?:app|router|r)\.(?:get|post|put|patch|delete)\s*\(",       "HTTP route"),
    (r"@(?:Get|Post|Put|Patch|Delete)\s*\(",                          "HTTP route"),
    (r"export\s+(?:async\s+)?function\s+(?:GET|POST|PUT|PATCH|DELETE)\b", "route handler"),
    (r"^\s*['\"]use server['\"]",                                     "server action"),
    (r"(?:public|protected)Procedure",                                "tRPC procedure"),
    (r"constructEvent|verifySignature|/webhooks?/|/callback",         "webhook receiver"),
    (r"cron\.schedule|@Cron\(|node-cron|celery|schedule\.every",      "cron job"),
    (r"\.process\(|@Processor|worker\.on\(|new Queue\(",              "queue consumer"),
    (r"socket\.on\(|io\.on\(",                                        "socket handler"),
]

def entry_kinds(content: str):
    kinds = []
    for pattern, label in ENTRY_SIGNALS:
        if re.search(pattern, content, re.M):
            kinds.append(label)
    return list(dict.fromkeys(kinds))

def routes_in(content: str):
    """Route strings declared in this file — approximate, used only to prompt a check."""
    return re.findall(r"""\.(?:get|post|put|patch|delete)\s*\(\s*['"]([^'"]+)['"]""",
                      content, re.I)


# ── Source file handler ───────────────────────────────────────────────────────

def handle_source(rel: str, content: str):
    refs  = refs_for(rel)
    flows = flows_for(refs)
    out   = []

    if refs:
        out.append("[ref hint] " + " · ".join(f"ref/{r}" for r in refs)
                   + " — update ref + memory now")
    elif dir_is_documented(rel):
        out.append(f"[ref gap] `{rel}` is in no ref file — add it to the right domain")

    if flows:
        out.append("[flow hint] participates in: "
                   + " · ".join(f"flows/{f}" for f in flows)
                   + " — re-check steps, effects, terminal")

    kinds = entry_kinds(content)
    if kinds:
        triggers = flow_triggers()
        declared = routes_in(content)
        unmatched = [r for r in declared
                     if not any(r.lower() in t for t in triggers)]
        if not flows and not triggers:
            out.append(f"[flow gap] {', '.join(kinds)} here, no flows exist yet — "
                       "trace one if this is P0/P1 (money · auth · external · job · multi-domain)")
        elif unmatched:
            out.append(f"[flow gap] {', '.join(unmatched[:3])} matches no flow `trigger:` — "
                       "trace a flow if P0/P1")
        elif not flows:
            out.append(f"[flow gap] {', '.join(kinds)} here but no `# flows:` backlink on its ref — "
                       "wire it or trace the flow")

    emit(out)


# ── Flow file handler ─────────────────────────────────────────────────────────

def handle_flow(rel: str, content: str):
    name  = os.path.basename(rel)
    lines = content.splitlines()
    out   = []

    steps = sum(1 for l in lines
                if re.match(r"^\|\s*\d+\s*\|", l))
    if len(lines) > MAX_FLOW_LINES or steps > MAX_FLOW_STEPS:
        out.append(f"[flow cap] {name} is {len(lines)} lines / {steps} steps "
                   f"(max {MAX_FLOW_LINES} / {MAX_FLOW_STEPS}) — split at a real boundary via `# calls:`")

    if "## Failure edges" not in content:
        out.append(f"[flow law] {name} has no `## Failure edges` section — "
                   "mandatory; write `none — read-only path` if it truly cannot fail")

    index = read(os.path.join(FLOWS, "_index.md"))
    if index and name not in index:
        out.append(f"[flow wiring] {name} is missing from docs/flows/_index.md — add its row")

    domains = []
    for line in lines:
        if line.startswith("# domains:"):
            domains = [d.strip() for d in line.split(":", 1)[1].split("·") if d.strip()]
    missing = [d for d in domains
               if name not in read(os.path.join(REF, f"{d}.md"))]
    if missing:
        out.append("[flow wiring] no `# flows:` backlink in: "
                   + " · ".join(f"ref/{d}.md" for d in missing))

    emit(out)


# ── Router ────────────────────────────────────────────────────────────────────

SKIP = ("node_modules/", ".next/", "dist/", "build/", "coverage/",
        ".git/", ".claude/", "docs/ref/", "docs/memory/", "docs/architecture/")

def auto(file_path: str):
    if not file_path or not file_path.startswith(ROOT):
        return
    if not os.path.isdir(REF):
        return  # not a docified project — say nothing
    rel = file_path.replace(ROOT + "/", "")

    if rel.startswith("docs/flows/") and rel.endswith(".md"):
        if not rel.endswith("_index.md"):
            handle_flow(rel, read(file_path))
        return

    if any(rel.startswith(s) for s in SKIP) or rel.endswith(".md"):
        return
    if re.search(r"\.(test|spec)\.[jt]sx?$|/generated/", rel):
        return

    handle_source(rel, read(file_path))


# ── Stdin parsing ─────────────────────────────────────────────────────────────

def stdin_file_path() -> str:
    """
    Claude Code sends JSON with literal unescaped newlines in `content`,
    which breaks json.loads. Regex on the raw buffer bypasses it.
    """
    raw = sys.stdin.buffer.read(65536).decode("utf-8", "replace")
    m = re.search(r'"file_path"\s*:\s*"([^"]+)"', raw)
    return m.group(1) if m else ""


# ── Entry ─────────────────────────────────────────────────────────────────────

if __name__ == "__main__":
    if len(sys.argv) < 2:
        sys.exit(0)
    mode = sys.argv[1]
    try:
        if mode == "auto":
            auto(sys.argv[2] if len(sys.argv) > 2 else "")
        elif mode == "post-tool":
            path = stdin_file_path()
            if path:
                auto(path)
    except Exception:
        # Never block Claude on a hook error
        sys.exit(0)
```

---

## What the hook enforces

The C9 integrity rules become **write-time** checks instead of run-time-only ones:

| Rule | Caught by |
|---|---|
| Every flow has failure edges | `[flow law]` on flow edit |
| Every flow ≤40 lines / ≤12 steps | `[flow cap]` on flow edit |
| Every flow appears in `_index.md` | `[flow wiring]` on flow edit |
| Every `# domains:` entry has a `# flows:` backlink | `[flow wiring]` on flow edit |
| Every source file lives in a ref file | `[ref gap]` on source edit |
| Every P0/P1 entry point has a flow | `[flow gap]` on source edit |

## Honest limits

- `[flow gap]` route extraction is regex over declaration strings — it prompts a check, it does not prove absence. Worded as a question, never as a finding.
- Basename fallback in `refs_for` can match the wrong domain when two domains hold same-named files. Exact backticked paths in refs (the format law already requires them) avoid this.
- The hook reads the file from disk after the tool ran, so it sees post-write content — correct for Write, correct for Edit.
- Frameworks outside `ENTRY_SIGNALS` produce no `[flow gap]`. Add patterns under the `[ADAPT]` marker rather than loosening existing ones.

## Skip conditions

Don't install when the project has no `docs/ref/` (nothing to resolve against), or when Phase 6.5 skip conditions applied — with no flows, the flow branches are dead weight and only `[ref hint]` fires. In that case still install: the ref hints alone carry it.
