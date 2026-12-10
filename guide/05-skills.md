# 5. Skills: reusable recipes

[Back to the map](../README.md)

A **skill** is a written recipe that tells the assistant how to do a specific task, step by step. Think of it as a **standard operating procedure (SOP)** or a **checklist** — the kind you'd write for a new colleague.

The point: do a task once, write down how you did it, and next time the assistant follows the same recipe. Same steps, same order, same quality — without you re-explaining.

## When to write a skill

Write one when **all** of these are true:

- You do the task **more than once** (yearly, monthly, per client, per semester).
- The task has **steps** that matter (order, checks, formats).
- You'd otherwise **re-explain** the process each time.

Don't write a skill for a one-off task. Don't write one before you've done the task at least once by hand — you'll get the steps wrong.

## Where skills live

Put project skills in the `skills/` folder of your project. Each skill is its own file:

```
skills/
  prepare-tax-return.md
  summarize-monthly-expenses.md
```

Zed discovers skills automatically and can offer them to the agent. (Global skills, usable across all projects, live in a special folder — see [Advanced](06-advanced.md).)

## The anatomy of a skill

A skill file has two parts: a short header and the instructions.

```markdown
---
name: prepare-tax-return
description: Prepare a yearly tax return from documents in data/. Use when the user asks to do their taxes or prepare a return.
---

# Prepare tax return

## Inputs
- Documents in `data/` (statements, receipts, forms)
- `context.md` for personal details and constraints

## Steps
1. List every file in `data/` and confirm with the user that nothing is missing.
2. Extract income, expenses, and deductions into a table.
3. Check the totals against the source documents.
4. Fill in the return using the template in `notes/template.md`.
5. Write a one-page summary of what changed from last year.
6. Save the result to `output/`.

## Rules
- Never guess a number. If something is unclear, ask.
- Show your math for every total.
- Flag anything that looks unusual instead of silently fixing it.
```

The header (between the `---` lines) tells the assistant **when** to use the skill. The body tells it **how**.

## Writing your first skill

The easiest way: do the task once with the agent, then ask it to write the recipe.

1. Do the task in a session, step by step, correcting as you go.
2. When you're happy with the result, say:

   > Write a skill file in `skills/` that captures exactly the steps we just did, so we can repeat this next time. Include the checks and rules we used.

3. Read the result. Edit it until it matches how you actually want the task done.
4. Next time, start a session and say: "Use the `prepare-tax-return` skill on the new documents in `data/`."

## Using a skill

You don't need special syntax. Just name it:

> Follow the `prepare-tax-return` skill for the 2027 documents.

The agent reads the skill file and follows it. If the skill is vague, the result will be vague — so keep skills specific.

## Keeping skills good

- **Update them when reality changes.** New form? New rule? Edit the skill.
- **Keep them short.** A skill that takes five minutes to read won't be followed well.
- **Put the "rules" at the end.** The non-negotiables ("never guess a number") are the most important part.
- **One skill, one job.** Don't cram three tasks into one recipe.

## The taxes example

See [`examples/taxes/skills/prepare-tax-return.md`](../examples/taxes/skills/prepare-tax-return.md) for a complete, working skill you can copy.

Next: [advanced topics →](06-advanced.md)
