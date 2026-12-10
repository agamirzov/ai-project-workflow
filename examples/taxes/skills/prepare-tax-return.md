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
4. Fill in the return using the template in `notes/template.md` (if present).
5. Write a one-page summary of what changed from last year.
6. Save the result to `output/`.

## Rules
- Never guess a number. If something is unclear, ask.
- Show your math for every total.
- Flag anything that looks unusual instead of silently fixing it.
- Keep personal details out of the summary; reference them by file.
