---
name: setup-parimal-skills
description: One-time project setup: creates frontend/, backend/, issues/ and a CLAUDE.md in the root, frontend/ and backend/, with separate git repos for frontend and backend, a blank backend Dockerfile, and backend-only tests. Safe on existing projects.
---

# Setup Parimal Skills

Set up a project once so the other skills (grill-with-docs, implement, code-review, etc.) know the layout, stack, git workflow, and where issues and docs live. Works on empty and existing projects. Run only when the user invokes it. Explore first, confirm with the user, then write. Never overwrite, move, or delete existing files or code.

## Step 1: Explore

Check, without assuming:
- Which of these already exist: `frontend/`, `backend/`, `issues/`, `CLAUDE.md`, `frontend/CLAUDE.md`, `backend/CLAUDE.md`, `CONTEXT.md`, `docs/adr/`.
- Whether `frontend/.git` and `backend/.git` already exist.
- Whether the project root itself is a git repo (it should not be).

## Step 1b: Compare with the rules (existing projects only)

If the project already has code, compare it with the rules in the CLAUDE.md blocks below and list any differences, for example an entity missing one of the five files, pip or poetry instead of uv, or tests inside frontend/. Show the list to the user. Do not change or move any existing code. Ask whether to write the rules as they are, or adjust the rules to match what exists.

## Step 2: Ask (only what is unknown)

One short question at a time, recommended answer first:
1. Default branch name for the two repos (recommend `master`). If the repos already exist, read it from them instead of asking.
2. Anything in the layout below the user wants changed.

## Step 3: Show a draft

Show the folder tree to be created (only the missing parts) and the three `CLAUDE.md` files. Let the user edit before writing.

## Step 4: Create

Create only what is missing:

```
project-root/          # NOT a git repo
├── CLAUDE.md          # shared rules
├── CONTEXT.md
├── issues/            # .gitkeep
├── docs/adr/          # .gitkeep
├── frontend/          # own git repo
│   └── CLAUDE.md
└── backend/           # own git repo
    ├── CLAUDE.md
    ├── Dockerfile     # blank file, no content
    └── tests/         # .gitkeep
```

Rules:
- Run `git init -b <default-branch>` inside `frontend/` and inside `backend/` only if they are not already git repos. Never run `git init` at the project root.
- `backend/Dockerfile` is an empty file. Do not write any Docker content. Leave an existing Dockerfile untouched.
- Tests exist for the backend only: create `backend/tests/`. Do not create any test folder, config, or tooling in `frontend/`.
- Do not scaffold application code (no `app/`, no `pyproject.toml`, no React app) unless the user asks.
- For each `CLAUDE.md` below: if the file exists, add or update the content in place and leave everything else untouched.

### Root CLAUDE.md

```
# CLAUDE.md

## Repos
The project root is not a git repo. `frontend/` and `backend/` each have their
own git repo. Run all git commands inside the relevant folder. Each folder has
its own CLAUDE.md with rules for that part.

## Git workflow
In the repo being changed (frontend/ or backend/): before any feature, task,
or bug fix, checkout the default branch, pull, then create a new branch from
it: feature/<name>, task/<name>, or bugfix/<name>. Never commit directly to the
default branch.

## Commit messages
Every commit message must start with a type tag, then a short description:
- [FEATURE] for new features
- [BUG] for bug fixes
- [TASK] for everything else
Example: [FEATURE] add user entity
The tag matches the branch type: feature/ -> [FEATURE], bugfix/ -> [BUG],
task/ -> [TASK].

## Issue tracker
Local markdown files in `issues/` at the project root, one file per issue,
named `NNNN-short-title.md` (zero-padded, increasing). Each file starts with
frontmatter: `type: feature | task | bugfix`, `status: open | in-progress | done`,
and `repo: frontend | backend`, followed by a description. The branch uses the
same type and short title, e.g. `feature/short-title`. Create and update issue
files directly; do not use GitHub issues. `issues/` is outside both git repos.

## Domain docs
Glossary: CONTEXT.md at project root. Decisions: docs/adr/.
```

### backend/CLAUDE.md

```
# CLAUDE.md (backend)

## Stack
FastAPI (Python), managed with `uv` only.
- Install/sync: `uv sync`; add deps: `uv add <pkg>`; run: `uv run <cmd>`.
- Never use pip or poetry.

## Tests
Backend only, in tests/, run with `uv run pytest`.

## Structure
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

## Rules
- Every entity has exactly these five files.
- Call direction: route -> service -> repository. Never skip a layer.
- repository.py: database access only. service.py: business logic only.
  route.py: routes only, no logic.
```

### frontend/CLAUDE.md

```
# CLAUDE.md (frontend)

## Stack
React.js.

## Tests
None. Do not add tests or test tooling to the frontend.
```

Replace the default branch name in the root file with the answer from Step 2.

## Step 5: Done

Tell the user what was created, what was skipped because it already existed, and any differences found in Step 1b. Say that the other skills read these files. They can edit any `CLAUDE.md`, `issues/`, `CONTEXT.md`, and `docs/adr/` directly later; re-running is only needed to start over.

Stop here. Do not create issues, specs, or application code, and do not continue into the next steps on your own. Tell the user the next steps, in this order, and wait for them to ask for each:
1. Write or review the project README.
2. Run grill-with-docs on the README.
3. Write the spec file.
4. Create issues in `issues/` from the spec.
5. Build one issue at a time.
