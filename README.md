# agno-hitl-notes

Local demo of a human-in-the-loop agent run. A FastAPI + Agno backend manages
personal notes; deleting a note pauses the run for approval. A React UI shows
the approval card, lets the owner edit the arguments or reject, streams run
events over SSE, and restores an in-flight run after a page refresh.

The v0 contract is [docs/one-pager.md](docs/one-pager.md).

## Stack

- Backend: Python 3.12, FastAPI, Agno, SQLAlchemy, SQLite; packages with `uv`.
- Frontend: React, TypeScript, Vite; packages with `pnpm`.
- Tests: pytest and Vitest.

## Run

Prerequisites: Python 3.12 with uv, Node 22 with pnpm, and `make`.

Backend, terminal 1:

```sh
cd backend
uv sync --locked
export LLM_API_KEY=...   # provider key; never commit it
export LLM_MODEL=...     # e.g. deepseek-chat
export LLM_BASE_URL=...  # OpenAI-compatible base URL; optional for OpenAI
uv run uvicorn app.main:app --port 8000
```

Frontend, terminal 2:

```sh
cd frontend
pnpm install --frozen-lockfile
pnpm dev
```

Open <http://127.0.0.1:5173>. The Vite dev server proxies `/api` to
`127.0.0.1:8000`.

If `LLM_API_KEY` or `LLM_MODEL` is missing, starting a run fails with a visible
error while the rest of the app stays up.

## Test

```sh
make check
```

## Data and uninstall

- All data, including Agno's HITL state, is in `data/demo.sqlite3`, which is
  gitignored.
- Uninstall: stop both processes, delete `data/`, `backend/.venv/`,
  `frontend/node_modules/` and `frontend/dist/`, then the checkout if wanted.
  Nothing is installed globally, and no service or launch agent is registered.
