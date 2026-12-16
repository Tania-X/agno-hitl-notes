# agno-hitl-notes — v0 contract

Status: draft for owner confirmation, 2026-12-16.

## User

The owner, a solo developer, learning locally how an agent run pauses for a
human and resumes. One browser, one app user at a time.

## Single job

Chat about personal notes. When the agent proposes deleting a note, the run
stops and waits for the owner to approve, edit the arguments, or reject. Then
it resumes. A page refresh must not lose the run.

## v0 scope

- Notes: list, create, soft-delete; demo notes seeded.
- One conversation thread per user; each message starts one agent run.
- Agent tools: `list_notes` and `create_note` run immediately; `delete_note`
  requires confirmation.
- Approval card: tool name, JSON arguments, editable arguments, approve or
  reject, optional rejection note. Execution uses the arguments the user
  approved.
- Agent text streams over SSE; tool activity, approval pause and completion
  are SSE events; run status is visible in the UI.
- Server owns run state: a snapshot plus a sequenced event log. SSE is a
  read-only tail. The run id lives in the URL. Reconnect replays from the last
  seen sequence number.
- Every note, run and interaction is scoped to the current user. The v0
  current user is a development header (`X-Demo-User`, default `owner`); it is
  not authentication. Ownership lookups are still filtered and tested.
- Resolving one interaction twice executes once. A conflicting second decision
  is rejected.

Out of scope for v0: the v1 items below, login and multi-user, cancel/stop a
run, multiple threads, undo/restore UI, production deployment, and recovery of
runs across a server restart.

## Acceptance — manual, v0

1. **Happy path.** Seed notes; ask to delete note X. The run pauses; the card
   shows `delete_note` and its arguments; X is still listed. Approve. X is
   gone, the run completes, and the final message names X. Fails if deletion
   happens before approval.
2. **Edited arguments.** At the pause, change the arguments to target note Y;
   approve. Y is deleted, X remains, and the final message reflects Y. Fails
   if the server executes the agent's original arguments.
3. **Refresh.** Reload during the pause. The same run, pending card, transcript
   and status come back; approving from the reloaded page completes once.
   Fails if the run id lives only in memory or SSE replay is missing.
4. **Duplicate decision.** Send the same approval twice, then try approve and
   reject for one interaction. Execution happens once; the repeated decision
   returns the original result, the conflicting decision is rejected, and no
   duplicate events appear. Fails under double-click or two tabs.
5. **Ownership.** As another user, reading the run, opening its SSE stream,
   resolving its interaction and deleting its note all return 404; data is
   unchanged. Fails if ownership is checked only in the UI, or on the note but
   not on the run.

## Invariants

- A refresh never loses a pending run: the UI rebuilds from the snapshot and
  the event log.
- SSE bytes are parsed by a client-side frame buffer and deduplicated by
  sequence number; the run is not driven by the connection.
- A tool executes only after its interaction is resolved, with the confirmed
  arguments re-validated against the current user.
- One resolved interaction produces at most one continuation.
- State-machine and SSE-parser tests need no LLM.

## Environment facts

- macOS; Python 3.12.4 with uv 0.12.3; Node 22.23.2 with pnpm 11.22.0; SQLite
  3.54.0.
- Local only, bound to 127.0.0.1. No Docker, no external database.
- One FastAPI process; the database is the source of truth for run state.
- LLM provider and key come from the environment, never the repository.

## Ship and uninstall

- Ships as a local checkout: the README has the commands for the FastAPI
  process and the Vite dev server (which proxies `/api`). No packaging, no
  hosts.
- Data lives in `data/demo.sqlite3` (gitignored).
- Uninstall: stop the two processes, then delete `data/`, `.venv/`,
  `node_modules/`, or the project directory. Nothing is installed globally and
  no service or launch agent is registered.

## v1 — not in this contract

- A `choice` interaction. The agent presents N options and the user picks
  exactly one, using the same interaction lifecycle.
- A deterministic multi-prepare-and-delete pipeline as an Agno Workflow;
  progress comes from workflow steps and survives a refresh.
