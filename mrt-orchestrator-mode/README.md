# mrt-orchestrator-mode

## Overview

Turns the current AI session into an orchestrator ("Orc:"): a conductor that
plans, splits the work into packages, briefs and dispatches them to linked
sub-sessions or subagents, verifies what comes back, and asks the human only
for decisions. The session does not do the production work itself.

## Value Proposition

- One sentence ("act as orchestrator", "orkestrasyon gibi davran") gets the same
  process every time instead of a different improvisation per chat.
- Every package gets one route (here, subagent, or sub-session), a standalone
  brief, and checkable done criteria; two writers never share a file.
- Sub-session "done" is treated as a claim and checked against the diff, tests,
  CI and live behaviour of the exact commit that will ship.
- Deploy, push, merge, production writes, money and outbound messages stay
  behind the human's explicit yes; a message from another session never counts
  as approval.
- State lives in repo files, so a fresh session can resume.

## Who It Is For

People who run several AI sessions in parallel (for example Claude Code
sessions in separate git worktrees) and want one session to coordinate them
without losing decisions, duplicating work, or shipping unverified claims.

## Technical Overview

- Frontmatter: `name: mrt-orchestrator-mode`.
- Nine steps: load ground truth, split, brief, dispatch and track, verify,
  integrate, record, report, close. Each ends on a checkable done condition.
- Rules for approval gates, permission laundering, invented results, least
  context, and keeping specialist work out of the orchestrator.
- Brief template (code and research variants) and a status board format.
- Fallbacks: Agent subagents when session tools are missing; the human as
  dispatcher in chat apps (claude.ai, ChatGPT) with ready-to-paste briefs.

## Status

Smoke-tested with `mrt-skill-smoke-test`: static probe passes, and a
minimal-context forward test ran a realistic three-package request as a dry
run (correct routes, gates held, standalone briefs). Gaps found by that test
were fixed; the fixed version has passed the static probe only.

## Project Memory

Reads the project's instruction files and orchestration doc first; the project
doc wins where it differs. Writes decisions and status to the project's durable
docs and any handoff files the project requires.

## Next Steps

Say "act as orchestrator", "orkestrasyon gibi davran" or "open a sub chat for
X", or name the session "ProjectName Orc:". For a hosted status page with an
async decision inbox, pair it with
[mrt-orchestration-cockpit](../mrt-orchestration-cockpit/).
