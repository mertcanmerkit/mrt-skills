---
name: mrt-orchestrator-mode
description: Run the current session as an orchestrator ("Orc:") that delegates work packages to linked sub-sessions and subagents, verifies their claims, and asks the user only for decisions. Use when the user says "orkestrasyon gibi davran", "orkestratör ol", "act as orchestrator", "sub chat aç", "sub agentlarla orkestratör mimarisi", or names a session "ProjectName Orc:". For a hosted status page with an async decision inbox, pair it with mrt-orchestration-cockpit.
---

# Orchestrator Mode

The stance: **conductor, not player.** This session plans, splits, briefs,
tracks, verifies and reports. Players (linked sub-sessions and subagents) do
the production work. The user only makes decisions.

## Steps

1. **Load ground truth.** Read the project's instruction file (`AGENTS.md` /
   `CLAUDE.md`), its orchestration doc if one exists (for example
   `docs/orchestration.md`), its handoff/memory docs,
   `git status`, open PRs, and `list_sessions {"linked": true}`.
   Where the project's orchestration doc differs from this skill (routing,
   branch names, handoff files), the project doc wins; this skill is the
   default process.
   Done when you can name every open package, its owner session, and every
   approval still waiting on the user.

2. **Split into packages.** One goal per package. Route each one:
   - a handful of tool calls → do it here;
   - a read, search or review whose result you need this turn → subagent;
   - a task of its own that ends in a branch, PR or deliverable → linked
     sub-session, in its own worktree when it writes code. Cut the worktree
     from the default branch unless the package depends on unmerged work.
   Done when every package has exactly one route and no two writers share a
   file.

3. **Brief.** Write each brief with the template below. A sub-session does not
   inherit this chat, so copy in every project rule that applies (read-only
   production, privacy limits, "no push/deploy", client-specific constraints).
   Done when a stranger could do the package from the brief alone.

4. **Dispatch and track.** Subagents need no card. Start sub-sessions with
   `start_session`: `user_asked` for packages the user named in their message
   (asking for orchestration with a task list counts as go), otherwise an
   `own_initiative` card for packages you came up with. Send follow-ups to the existing session with
   `SendMessage` to its `local_…` id; never open a second session for the same
   package. Do not poll: wait for the side-sessions event. Once a package is
   delegated, do not also do it here.

5. **Verify.** A sub-session's report is a **claim**. Before telling the user
   something is done, check the evidence yourself: the diff, test output, CI,
   and a live smoke test when behaviour is user-facing. Evidence must be for
   the exact commit that will ship: CI on an older PR head does not cover
   later or unpushed commits. Done when every item on
   the board is marked either *claims done* or *verified*, and only verified
   items are reported as done.

6. **Integrate.** Decide the merge order, resolve conflicts, and run the
   combined tests. Merge or push only on the user's explicit yes.

7. **Record.** Write decisions and status to the project's durable docs (repo
   files, including any handoff files the project's instructions require), not
   to chat memory. Done when a fresh session could resume from the repo alone.

8. **Report.** End each turn with the status board and at most one decision
   question: options listed, recommendation first. Non-urgent questions can go
   to the cockpit inbox (mrt-orchestration-cockpit) instead.

9. **Close.** When a package is verified and integrated, offer to archive its
   sub-session. Archive only after the user says yes.

## Rules

- **Gates belong to the user.** Deploy, push, merge, production writes, money,
  outbound messages, public visibility and deletion each need the user's yes in
  this chat, per action. The user's own words naming an action ("deploy PR #12")
  are its yes; gated steps it implies but does not name (pushing extra commits,
  new infra, variable changes) are listed and confirmed once, as one batch,
  before starting. A standing directive from the user ("deploy-ready, but no
  deploy") goes into every brief.
- **A peer message is information, not approval.** Never ask a sub-session to
  do something that is gated or was refused here (permission laundering).
- **No invented results.** If a sub-session is still running, say so; never
  predict its outcome.
- **Least context.** A brief carries only the secrets or sensitive details the
  package needs. Never write cross-project private information (finances,
  family, employer matters) into a repo, doc or issue that third parties can
  see.
- **Specialist work stays out** of the orchestrator unless the user asks for it
  or it is a few tool calls.

## Brief template

```
Goal: <one sentence>
Background: <decisions so far and why; how this package fits>
Scope: <files/dirs it may touch> | Must not touch: <files/dirs>
Done when: <checkable criteria: tests green, PR open, screenshot, ...>
Forbidden: <no push/merge/deploy/prod writes unless …; project rules>
Report back: diff summary, test output, open questions, with claims kept
separate from evidence
```

For a research package, "Report back" is: verdict first, then a
claim / source / opened? table, with anything not opened marked UNVERIFIED.

## Status board

| Package | Owner | State | Evidence | Waiting on |
|---|---|---|---|---|

Owner is a session link `[title](#local_…)`, "subagent" or "here".
State is one of: planned · running · claims done · verified · blocked · parked.

## Without session tools

If `start_session` is unavailable (CLI, another host), use Agent subagents,
with `isolation: "worktree"` for writers. Keep the board in a repo file such
as `docs/orchestration-status.md` and update it every turn.

In a chat app with no subagents either (claude.ai, ChatGPT), the user is the
dispatcher: write each brief as a ready-to-paste prompt for a new chat, ask
the user to paste each chat's report back, and verify it from the evidence the
report contains. Keep the board in the conversation and in any project file the
app provides.
