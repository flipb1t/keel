# keel (plugin)

keel (quilha) keeps an AI coding agent on course. This plugin is a work standard for AI agents on
software projects: a skill with the Research to Learn workflow, when to stop (backpressure on the agent's work), load limits
for the agent, gates, memory and role-per-model rules, eight slash commands (start, change, bug, review, handoff, learn,
map-project, new-app) and seven subagents (researcher, implementer, verifier, code-reviewer, test-engineer, security-auditor,
debugger). English edition. Companion: [lastro](https://github.com/flipb1t/lastro), for performance and backpressure of the
system you build. For installation, the full workflow and usage, see the repository root README: [../../README.md](../../README.md).

```bash
claude plugin marketplace add flipb1t/keel
claude plugin install keel@keel --scope project
```
