---
name: grill-with-docs
description: Stress-test a plan against the project's domain model, sharpen terminology, and update CONTEXT.md and docs/adr/ as decisions settle. Use when the user wants to grill a plan with docs.
---

Call the Skill tool twice, for "grilling" and "domain-modeling". Run the grilling interview, and use domain-modeling to record terms and decisions as they settle. Challenge the plan against the existing `CONTEXT.md` and `docs/adr/`.

If the plan was already grilled earlier in this conversation and the user confirmed it, do not run the interview again. Skip grilling, and use domain-modeling to record the terms and decisions that were already settled. Only ask a question for something that is still unresolved.

When the plan is settled, summarize what was added and what is still open, then stop. Do not write the spec, issues, or code.
