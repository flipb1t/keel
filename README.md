# keel

[Português](README.pt-BR.md)

keel (quilha) keeps an AI coding agent on course. It is a work standard for AI agents on software projects, packaged as a Claude Code plugin: the Research to Learn workflow, when to stop (backpressure on the agent's work), load limits for the agent (subagents, PR size, context), gates and Definition of Done, tests, prohibitions, git, memory and model roles.

> Companion: [lastro](https://github.com/flipb1t/lastro) covers performance and backpressure of the system you build.

## Why

Left alone, coding agents tend to:

- start coding without an approved spec;
- keep retrying a failing approach instead of stopping;
- edit or delete tests to make them pass;
- spawn too many subagents, open huge PRs, and burn context until quality drops;
- lose everything when the session ends;
- ignore which model should do which job.

keel turns the fix for each of these into a short, checkable rule: when to stop, how much work is allowed at once, what "done" means, and where memory lives.

## What makes it different

### Backpressure: when the agent must stop

Work does not advance on a red signal. Examples:

| Signal | Action |
|--------|--------|
| No approved spec or plan | Do not code. Ask for approval |
| Red gate (lint, types, tests, build) | Stop and fix first |
| Test still failing after 3 different approaches | Stop and ask the human |
| Same failure twice with the same approach | Stop and report |
| A fix breaks another test | Stop the line. Never adjust the other test |
| Irreversible action (push, deploy, destructive migration) | Stop. Explicit order only |
| Context above ~40% | Hand off and start a fresh session |

### Load limits: hard ceilings

| Resource | Ceiling |
|----------|---------|
| Live subagents | 2 execution + 1 review |
| Subagent batch | 6 to 7 tasks |
| Batches per feature | Up to 3, in sequence |
| Subagent per task / subagent spawning subagents | Never |
| Pull request | About 300 lines |
| Context | Safe up to ~40%; quality drops above 60% |
| One task per session | Always |

## The workflow

1. **Research**: read-only. Map the current flow, files, tests and risks. Wait for confirmation.
2. **Spec**: the human approves. Testable criteria with concrete values; each one becomes a test.
3. **Protect**: for existing code, characterization tests, green, before any change.
4. **Plan**: vertical slices in phases. Each task has a criterion, a test and a gate. The human approves.
5. **Build**: fresh session, clean context. Failing test first, minimal code, green gate, one commit.
6. **Verify**: whoever wrote it does not verify. Clean context, executable evidence.
7. **Deliver**: small PR. The human reviews and merges.
8. **Learn**: update project memory (`.specs/STATE.md`) so the next session starts informed.

Process scales with size: small changes get an inline spec; high-risk work (money, auth, personal data, database migrations, multi-tenant isolation) gets the full flow plus a security audit.

## Commands

| Command | Purpose |
|---------|---------|
| `/keel:start` | Open a session, load context, route the request |
| `/keel:change` | Feature or adjustment in an existing project |
| `/keel:bug` | Fix with a reproducing test first |
| `/keel:review` | Independent review |
| `/keel:handoff` | Save state to `.specs/STATE.md` |
| `/keel:learn` | Turn a mistake into permanent context |
| `/keel:map-project` | Generate AGENTS.md and docs for an existing codebase |
| `/keel:new-app` | New project from scratch (PRD, foundation, roadmap, cycles) |

## Agents

| Agent | Role |
|-------|------|
| `researcher` | Read-only. Short code map with `file:line` before planning |
| `implementer` | Executes one approved batch, with a test and a commit per task |
| `verifier` | Independent. Proves each criterion with a command; APPROVED or REJECTED |
| `code-reviewer` | Five axes: correctness, readability, architecture, security, performance |
| `test-engineer` | Tests from the spec, characterization tests, coverage gaps |
| `security-auditor` | Input, authN/authZ, multi-tenant, secrets, sensitive data, dependencies |
| `debugger` | Reproduce, locate, reduce, fix, protect. Never fixes without a failing test |

keel also defines roles by model (Fable, Opus, Sonnet, Haiku): who orchestrates, who executes, who reviews.

The Portuguese edition (`keel-pt`) uses Portuguese names for commands and agents (e.g. `/keel-pt:iniciar`, `pesquisador`).

## Install

```bash
claude plugin marketplace add flipb1t/keel
claude plugin install keel@keel        # English
claude plugin install keel-pt@keel    # Portuguese (Brazil)
```

Install one edition, not both.

## Use per project

Install it only in the project where you want it:

```bash
claude plugin install keel@keel --scope project      # English
claude plugin install keel-pt@keel --scope project   # Portuguese (Brazil)
```

Without `--scope`, the plugin installs for the user and applies to all projects. With `--scope project`, it is recorded in the project's `.claude/settings.json`:

```json
{
  "enabledPlugins": {
    "keel@keel": true
  }
}
```

Use `"keel-pt@keel": true` for the Portuguese edition. The project's own AGENTS.md or CLAUDE.md adds stack, commands and domain, and wins on conflict.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). English and Portuguese editions must stay in parity: change both in the same PR.

## Credits

Inspired by [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) and by [Strix](https://github.com/usestrix/strix). The code-reviewer, test-engineer and security-auditor roles are adapted from the former. Attribution and MIT license in [NOTICE](NOTICE).
