# adapted/ — personal caveman pack

A rewrite of this repo's skills for **anfan's** workstation. Upstream `skills/`
is left untouched so `git pull` from `JuliusBrussee/caveman` still merges
cleanly.

Installed by the sibling fork's installer, which also copies
`adapted-agents/` (the cavecrew subagents) and `src/hooks/` (unmodified):

```bash
node ../skills/adapted/install.mjs
```

## What changed from upstream

**Opt-in, not always-on.** Upstream ships `defaultMode: full` — every response
compressed, in every session, from install. The installer writes
`defaultMode: "off"` to the user config instead, so the machine speaks normal
prose until asked. Switch on with `/caveman [lite|full|ultra]` or "caveman
mode"; off with "stop caveman". The `caveman` skill's Activation section was
rewritten to say so.

The SessionStart and UserPromptSubmit hooks are still installed — they're the
mechanism that makes the toggle work. With the mode off, SessionStart exits
early and injects nothing.

**Outcome reporting is never compressed.** Added to the Auto-Clarity carve-outs,
alongside the existing security-warning and irreversible-action cases: test
failures, skipped steps, blocked work, and admin changes with their
apply/rollback commands. The harness requires these stated plainly and
faithfully — compression that softens a failure is a correctness bug, not a
style choice. Approval requests were added to the irreversible-action carve-out
for the same reason.

**cavecrew requires an explicit ask.** Upstream frames it as a decision guide
for *whether* to delegate. It now answers only "*which* agent, given that
delegation was requested" — spawning subagents unprompted is against house
rules, since each starts cold and re-derives held context.

Everything else — intensity levels, wenyan modes, the compression rules,
`caveman-commit` / `caveman-review` / `caveman-compress` / `caveman-help` /
`caveman-stats` — is upstream's, unchanged.

## Hooks

`src/hooks/` is used as-is. Worth knowing:

- The mode flag lives at `~/.claude/.caveman-active`. Absent means off.
- `caveman-activate.js` reads `skills/caveman/SKILL.md` at runtime, resolving
  `<hooks>/../skills/caveman/SKILL.md` — which lands on the *installed adapted*
  copy under `~/.claude/skills/`. Verified: the carve-outs above do reach the
  injected ruleset, rather than the hardcoded fallback.
- The statusline renders nothing when caveman is off, and
  `[CAVEMAN:<MODE>]` when on.
