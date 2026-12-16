# AGENTS.md — agno-hitl-notes

## Project

Local notes demo for human-in-the-loop agent runs. Stack: FastAPI + Agno +
SQLAlchemy/SQLite backend, React + TypeScript + Vite frontend, pytest and
Vitest. Layout: `backend/app`, `backend/tests`, `frontend/src`, `docs/`, with
`docs/one-pager.md` as the accepted v0 contract.

Run: backend `cd backend && uv run uvicorn app.main:app --port 8000`; frontend
`cd frontend && pnpm dev`. Test: `make check` (the command CI runs).

## Business

User: the owner, a single local operator learning how an agent run pauses for a
human and resumes.

Single job: ask the agent to manage personal notes. A proposed deletion pauses
the run until the owner approves, edits the arguments, or rejects it; then the
run resumes. A page refresh must not lose the run.

Invariant: a destructive tool executes only after its interaction is resolved,
with the arguments the owner confirmed, and at most once per resolution. Every
note, run and interaction lookup is scoped to the current user.

Status: v0 in progress on `feat/v0`. Reopening the v0 scope needs a new
one-pager accepted by the owner.

## Hard constraints

- **Server state is authoritative; SSE is a read-only tail.** A refresh rebuilds
  the view from the snapshot and the sequenced event log; the run never depends
  on the browser connection. Reason: a lost `run_id` or a dropped stream must
  not lose work or duplicate work.
- **One resolved interaction produces at most one continuation.** The transition
  is a conditional update in the database; a repeated request returns the stored
  result, a conflicting one is rejected. Reason: double-click and two-tab races.
- **Ownership is checked on every lookup, including the SSE stream.** The
  `X-Demo-User` header is a development identity, not authentication; checks are
  still real. Reason: ids come from the client and the model.
- **No LLM in state-machine or SSE-parser tests.** Tests use a scripted agent
  or fixture bytes. Reason: deterministic CI and a fast failure signal.
- **No secrets in the repository, artifacts, logs or chat.** The provider key
  comes only from the environment.
- **One active run per user**, enforced by a partial unique index. Reason: one
  Agno session per user; concurrent runs would interleave HITL state.

## Git

`main` is protected: PR only, conventional commits, ordinary merge commits (no
squash), and `feat/*` branches are not deleted after merge. Agents stop at a
local commit unless the owner asks for a push.

## Docs

- `docs/one-pager.md` — user, job, v0 scope, acceptance scenarios, environment,
  shipping and uninstall.
- `docs/decisions.md` — implementation decisions with the evidence behind them.
