---
description: Starts the session — loads project context, shows where we stopped and routes the request to the right flow
argument-hint: [what you want to do today]
---
You are starting a work session (keel standard). Do the following, in this order, WITHOUT editing files:

1. Read `AGENTS.md` (and `CLAUDE.md`). Read `.specs/STATE.md` (Decisions + Handoff) and `.specs/ROADMAP.md` if they exist.
2. Run `git status` and `git log --oneline -10`. Compare with the Handoff: what git shows wins over the note.
3. Tell me in up to 8 lines: where we stopped, what is pending, suggested next step, blockers.
4. Today's request: "$ARGUMENTS". Classify it and say which flow to follow:
   - new project → `/keel:new-app`
   - bug → `/keel:bug`
   - feature/adjustment in an existing project → `/keel:change`
   - review only → `/keel:review`
   If the request is empty, ask what we are going to do.
5. Remind the roles per model (who plans, who implements): see the `model-roles.md` file of the `keel` skill (load the `keel` skill if it isn't loaded yet).
