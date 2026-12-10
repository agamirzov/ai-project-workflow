# 3. Organize a project

[Back to the map](../README.md)

A project is just a **folder** with a few well-named files. The structure is what lets the assistant (and future you) understand what's going on.

## Open a folder as a project

In Zed, a "project" is simply a folder you've opened.

1. Create a new folder somewhere sensible (e.g., `Documents/taxes-2026`).
2. In Zed, choose **File → Open Folder** (or the equivalent) and select it.
3. The folder's files appear in the left sidebar. This is your project.

Everything the assistant does happens inside this folder.

## The structure

Use this layout for almost any project:

```
my-project/
  README.md        <- what this project is and how it's organized
  context.md       <- facts the assistant should always know
  data/            <- raw inputs: statements, documents, exports
  notes/           <- your working notes and decisions
  output/          <- finished results
  skills/          <- reusable recipes (Part 5)
```

You don't need every folder on day one. Start with `README.md` and `context.md`, add the rest as you need them.

### Why each file exists

- **`README.md`** — a short description of the project. What is it? What's the goal? How are the folders organized? Write it for a stranger (or future you) who opens the folder in a year.
- **`context.md`** — the background the assistant should know *every time*: who you are in this project, your constraints, your preferences, key facts. This is the file that saves you from re-explaining yourself.
- **`data/`** — the raw material. Never edit these; treat them as source documents.
- **`notes/`** — your thinking. Decisions, questions, things to remember.
- **`output/`** — generated results. Keeping them separate from `data/` means you never confuse an input with a result.
- **`skills/`** — recipes for repeated tasks. We'll fill this in [Part 5](05-skills.md).

## What's worth writing down

The rule of thumb: **write down anything you'd otherwise have to explain twice.**

Good things to put in `context.md`:

- Who you are in this project ("I'm a freelance designer filing taxes in Germany").
- Constraints ("I file jointly with my spouse"; "the deadline is July 31").
- Preferences ("explain things in plain language"; "always show your math").
- Key facts that don't change ("my tax ID is in `data/id.txt`").
- What "done" looks like ("a filled-in form plus a one-page summary").

Don't dump everything. `context.md` should be short enough to read in a minute. If it grows, split it into more files.

> **Privacy note:** anything in these files may be sent to your AI provider when you use the assistant. Don't put passwords, full account numbers, or other secrets in `context.md`. Keep sensitive documents in `data/` and only share them when a task actually needs them. See [Part 4](04-working-with-the-agent.md).

## Your first real run

Let's make the assistant do something useful with the structure.

1. Create `README.md` and `context.md` in your project folder (you can ask the assistant to draft them — see below).
2. Open the agent panel.
3. Type something like:

   > Read README.md and context.md. Then list the files in data/ and tell me what you think this project needs next.

4. Approve the reads when asked.
5. Read its answer. Correct anything it got wrong by editing the files.

That's the loop: **the assistant reads your files, proposes something, you approve or correct, and the files get better.** Over time the project becomes a clear, self-describing workspace.

## A tip: let the assistant draft the boring parts

You don't have to write `README.md` from scratch. Try:

> I'm starting a project folder for my 2026 taxes. Ask me three questions, then write a README.md and a context.md based on my answers.

Then edit what it produces. This is often faster than staring at a blank file.

## The taxes example

See the finished example in [`examples/taxes/`](../examples/taxes/README.md). It shows a complete, small project you can copy and adapt.

Next: [work with the agent →](04-working-with-the-agent.md)
