---
name: setup-parimal-skills
description: One-time project setup: creates frontend/, backend/, issues/ and CLAUDE.md, with separate git repos for frontend and backend, a blank backend Dockerfile, and backend-only tests.
---

# Setup Parimal Skills

Set up a new project once so the other skills (grill-with-docs, implement, code-review, etc.) know the layout, stack, git workflow, and where issues and docs live. Run only when the user invokes it. Explore first, confirm with the user, then write. Never overwrite or delete existing files.

## Step 1: Explore

Check, without assuming:
- Which of these already exist: `frontend/`, `backend/`, `issues/`, `CLAUDE.md`, `CONTEXT.md`, `docs/adr/`.
- Whether `frontend/.git` and `backend/.git` already exist.
- Whether the project root itself is a git repo (it should not be).

## Step 2: Ask (only what is unknown)

One short question at a time, recommended answer first:
1. Default branch name for the two repos (recommend `master`).
2. Anything in the layout below the user wants changed.

## Step 3: Show a draft

Show the folder tree to be created and the "Agent skills" block for `CLAUDE.md`. Let the user edit before writing.

## Step 4: Create

Create only what is missing:

```
project-root/          # NOT a git repo
├── CLAUDE.md
├── CONTEXT.md
├── issues/            # .gitkeep
├── docs/adr/          # .gitkeep
├── frontend/          # own git repo, empty
└── backend/           # own git repo
    ├── Dockerfile     # blank file, no content
    └── tests/         # .gitkeep
```

Rules:
- Run `git init -b <default-branch>` inside `frontend/` and inside `backend/`. Do not run `git init` at the project root.
- `backend/Dockerfile` is an empty file. Do not write any Docker content.
- Tests exist for the backend only: create `backend/tests/`. Do not create any test folder, config, or tooling in `frontend/`.
- Do not scaffold application code (no `app/`, no `pyproject.toml`, no React app) unless the user asks.
- Write the block below into `CLAUDE.md`. If `CLAUDE.md` exists, add or update the "Agent skills" block in place and leave everything else untouched.

### Block to write in CLAUDE.md

```
## Agent skills

### Stack
- Frontend: React.js (no tests)
- Backend: FastAPI (Python), managed with `uv` only.
  - Install/sync: `uv sync`; add deps: `uv add <pkg>`; run: `uv run <cmd>`.
  - Never use pip or poetry.
  - Tests: backend only, in backend/tests/, run with `uv run pytest`.

### Repos
The project root is not a git repo. `frontend/` and `backend/` each have their
own git repo. Run all git commands inside the relevant folder.

### Backend structure
backend/
  app/
    main.py
    core/            # config, database, shared setup
    <entity>/        # e.g. user/
      model.py       # table definition
      schema.py      # request/response shapes
      repository.py  # DB access only
      service.py     # business logic only
      route.py       # routes only, call service
  tests/
  Dockerfile, .env, pyproject.toml live in backend/ root, outside app/.
Call direction: route -> service -> repository. Never skip a layer.
Every entity has exactly these five files.

### Git workflow
In the repo being changed (frontend/ or backend/): before any feature, task,
or bug fix, checkout the default branch, pull, then create a new branch from
it: feature/<name>, task/<name>, or bugfix/<name>. Never commit directly to the
default branch.

### Issue tracker
Local markdown files in `issues/` at the project root, one file per issue,
named `NNNN-short-title.md` (zero-padded, increasing). Each file starts with
frontmatter: `type: feature | task | bugfix`, `status: open | in-progress | done`,
and `repo: frontend | backend`, followed by a description. The branch uses the
same type and short title, e.g. `feature/short-title`. Create and update issue
files directly; do not use GitHub issues. `issues/` is outside both git repos.

### Domain docs
Glossary: CONTEXT.md at project root. Decisions: docs/adr/.
```

Replace the default branch name with the answer from Step 2.

## Step 5: Done

Tell the user what was created and that the other skills read these sections. They can edit `CLAUDE.md`, `issues/`, `CONTEXT.md`, and `docs/adr/` directly later; re-running is only needed to start over.
