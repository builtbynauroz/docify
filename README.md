# docify

A documentation standard for AI coding agents, as a Claude Code skill. `/docify` audits a repo's docs against a 10-criterion, 20-point standard, then builds the system from scratch or upgrades what's there, so Claude finds the right file for any task without searching.

## What it builds

- One always-loaded `CLAUDE.md`, at most 120 lines, with a lookup protocol: a numbered decision tree from the task to the file to read.
- `docs/ref/<domain>.md`: the files behind each domain (where code lives), 8 to 15 domains.
- `docs/flows/<flow>.md`: each end-to-end path (what the app does), traced step by step from a real entry point, with its failure edges.
- `docs/memory/<domain>.md`: the invariants, each backed by something found in the code.
- `docs/architecture/`, `docs/TREE.md`, and `docs/design/` for projects with a UI.
- `docs/_stack.json`: the stack as JSON, for other tools to read.
- `.claude/scripts/docify_hooks.py`, wired as a `PostToolUse` hook: on every edit it names the ref and flow files that cover the file, and flags entry points no flow covers.

It works in any stack and in monorepos. It checks its own result against the standard and reports anything it couldn't verify, rather than claiming a full score. Run it again later and it finds drift and patches it. `/docify condense` runs only the pass that trims `CLAUDE.md`, which moves content to the layer that needs it and checks it arrived before removing it.

## Install

In Claude Code, at the prompt:

```
/plugin install docify --marketplace builtbynauroz/docify
```

Answer `y` to add the marketplace, then pick a scope. From a shell, the same is `claude plugin install docify --marketplace builtbynauroz/docify`. In the desktop app: click + next to the prompt box, then Plugins, Add marketplace with `builtbynauroz/docify`, then Add plugin.

Then run `/docify` in a project.

Without the plugin, copy `skills/docify` into `~/.claude/skills/`.

## License

MIT
