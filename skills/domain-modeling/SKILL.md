---
name: domain-modeling
description: Build and sharpen a project's domain model. Use when pinning down domain terms, writing or editing CONTEXT.md, or recording an architectural decision as an ADR.
---

# Domain Modeling

Actively build and sharpen the project's domain model while designing. Merely reading `CONTEXT.md` to learn the vocabulary is not this skill. This skill is for when you are changing the model.

## File structure

```
/
├── CONTEXT.md
└── docs/
    └── adr/
        ├── 0001-short-title.md
        └── 0002-short-title.md
```

Create files lazily, only when there is something to write. Create `CONTEXT.md` when the first term is resolved. Create `docs/adr/` when the first ADR is needed.

## CONTEXT.md (the glossary)

When a term settles, add it: the term in bold, then one plain sentence saying what it means in this project. Keep entries sorted. Never duplicate a term. If one word is doing two jobs, split it into two terms. Use the chosen word everywhere afterwards.

The bar for the glossary is low: any term the project needs to talk about clearly belongs here.

## ADRs (decisions)

The bar for an ADR is high. Write one only when all three are true:
1. The decision is hard to reverse.
2. It would surprise or confuse someone reading the code later without context.
3. It was a real trade-off: there were genuine alternatives and one was chosen for specific reasons.

If any of the three is missing, skip the ADR.

Name the file `NNNN-short-title.md` (zero-padded, increasing) and keep it short:

```
# NNNN. Title

Status: accepted

## Context
Why this decision was needed.

## Decision
What was decided.

## Consequences
What this makes easier or harder.
```

Tell the user in one line each time you add a term or an ADR.
