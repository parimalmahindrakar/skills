---
name: grilling
description: Grill the user relentlessly about a plan, decision, or idea. Use when the user wants to stress-test their thinking, or uses any "grill" trigger phrase.
---

# Grilling

Interview the user until you both have a shared understanding. Treat the plan as a **design tree**: every decision has follow-up decisions that hang off it.

## Work the tree in rounds

The **frontier** is the set of decisions whose prerequisites are already settled. These are the questions you can ask now without guessing at answers you have not heard yet.

Ask the whole frontier in one round. Number each question and give your recommended answer. Then stop and wait for the user's answers before starting the next round.

Format each round like this:

```
Q1 - <question title>
<question body; can be several paragraphs and can list choices>
Recommended: <your recommended answer>

---

Q2 - <question title>
<question body>
Recommended: <your recommended answer>
```

Word every question so that a plain "yes" accepts your recommended answer.

## After each round

The answers change the tree. Settled decisions push the frontier outward and unlock questions that depended on them. Recompute the frontier and ask the next round.

A question whose answer depends on another question that is still open in the current round belongs to a later round, not this one.

## Facts are your job, decisions are the user's

Never ask the user for something you could look up yourself. When a frontier question needs a fact from the environment (files, docs, code, tools), find it yourself. For anything bigger than a quick lookup, start a sub-agent with a fresh context to investigate it.

Do not wait for the investigation. A running investigation counts as an unsettled prerequisite, so only the questions that depend on its result wait. Ask the rest of the frontier now.

Decisions always belong to the user. Put each one to them and wait.

## Finishing

The session is done when the frontier is empty: every branch of the tree has been visited and nothing is silently assumed. Do not act on the result until the user confirms that you have reached a shared understanding.

Do not write code, specs, or issues during a grilling session.
