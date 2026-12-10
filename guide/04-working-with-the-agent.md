# 4. Work with the agent

[Back to the map](../README.md)

The **agent** is the AI working inside your project. Unlike a chat, it can read and write files and take actions — which is powerful, and which is why you need to understand the approval model.

## The approval model

By default, the agent asks before it does something that changes your files. You'll see a prompt like "Allow this edit?" or "Allow this command?" Read it, then approve or reject.

- **Reads** are usually safe. Let it read.
- **Edits and new files** — check what it's changing before approving.
- **Commands** (running a program) — only approve if you understand what it will do. When in doubt, reject and ask the agent to explain first.

You can change how much the agent asks in Zed's settings, but **start with the default** (ask every time) until you're comfortable.

> **Golden rule:** if you don't understand an action, don't approve it. Ask "what will this do?" first. The agent will explain.

## Sessions: one job at a time

A **session** (sometimes called a thread) is one conversation with the agent. You can have many, and they all see the same project files.

Use separate sessions for separate jobs:

- One session for **drafting** a document.
- One for **reviewing** and checking numbers.
- One for **research** and gathering background.
- One for **cleanup** and reorganizing files.

Why? Because each session stays focused. A long, mixed session gets noisy and expensive. Short, focused sessions give better answers and cost less.

This is the "many conversations, one project" benefit from [Part 1](01-why.md) in practice.

## Backups: your responsibility

Your files are on your disk. That's the point — but it means **you must back them up.** A mistake by the agent, a disk failure, or an accidental delete can lose work.

Pick one and set it up now:

- **A cloud folder** (Dropbox, Google Drive, OneDrive, iCloud) — put your project folder inside it. Simple and automatic.
- **Version control with Git** — more powerful, but it's a developer tool. If you're curious, ask the agent to help you set it up; otherwise, the cloud folder is fine.
- **Manual copies** — at minimum, copy the folder to an external drive weekly.

> **Before any big agent task**, make a copy of the folder. It takes ten seconds and has saved many people.

## Privacy: what gets sent where

When you use the assistant, the files it reads are sent to your AI provider. That's how it works. So:

- **Don't put secrets in `context.md`** — passwords, full account numbers, private keys.
- **Keep sensitive documents in `data/`** and only let the agent read them when a task needs them.
- **Check your provider's data policy** — most offer a setting to opt out of training on your data. Turn it on.
- **For very sensitive work**, consider a local model (see [Advanced](06-advanced.md)) — nothing leaves your computer, though quality is lower.

## A healthy working rhythm

1. **Start a session with a clear goal.** "Review this month's receipts and flag anything missing."
2. **Point it at the right files.** "Look at `data/receipts-2026-03/`."
3. **Let it propose, you decide.** Approve carefully.
4. **Write down what you learned** in `notes/` so the next session (and next year) benefits.
5. **Close the session** when the job is done. Start a fresh one for the next job.

Next: [skills — reusable recipes →](05-skills.md)
