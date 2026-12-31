# Skyr

**Seamless handoffs between AI coding agents.**

Skyr is an open-source Agent Skill that passes a project from one AI coding agent to another. The first agent writes a `HANDOFF.md` file. The next agent reads it, checks it against the project, and carries on.

Use it when you switch agents, get close to a usage limit, or start a new session.

## Install

With [Node.js](https://nodejs.org) installed, run this in your project folder:

```
npx skills add HassanNasir-Code/Skyr
```

The installer supports Claude Code, Codex, Cursor and other agents. To install by hand, copy this repository into your agent's skills folder as `skyr`, such as `.claude/skills/skyr` for Claude Code.

## Use

**Before you switch**, tell your current agent:

> Use Skyr to write a handoff.

**In the next agent**, open the same project and say:

> Read HANDOFF.md, check it against the project, then continue from the first next step.

The next agent does not need Skyr installed. If it uses a different copy of the project, bring over `HANDOFF.md` and any uncommitted changes too.

## What the handoff contains

- The project's goal and current stage.
- The branch, latest commit and uncommitted changes.
- Completed, current and pending tasks.
- Technical decisions and the reasons behind them.
- What was tried and did not work.
- Known issues, relevant files and test results.
- Specific next steps.

Results are marked as verified or assumed, so the next agent knows what to check. Passwords, keys and tokens are referred to by name only. Read the file yourself before you share it.

See the [template](assets/HANDOFF-TEMPLATE.md) and a [fictional example](example/example-handoff.md).

## Why use it?

- Avoid explaining the same project again.
- Keep the reasons behind decisions, not just the code.
- Avoid repeating work or retrying what already failed.
- Depend less on a single model, provider or session.
