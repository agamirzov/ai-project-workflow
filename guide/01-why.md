# 1. Why bother?

[Back to the map](../README.md)

If you've used ChatGPT or Claude in a browser, you know the pattern: one long conversation that slowly fills up, forgets what you told it earlier, and becomes impossible to navigate. You scroll back to find "that thing it said last week." You start a new chat and have to re-explain everything.

For a quick question, that's fine. For a **project** — something with documents, history, and a process you repeat — it breaks down.

This guide is about a different way of working: **your project lives in a folder on your computer, and the AI works inside that folder with you.**

## The five things this changes

### 1. Many conversations, one project

Instead of one giant chat, you have **separate sessions for separate jobs** — one for drafting, one for reviewing, one for research — all looking at the same files. Like having different meetings about the same project instead of one endless meeting.

The AI doesn't "forget" between sessions, because the project's memory is the **files**, not the chat history. Open a new session, point it at the folder, and it's caught up.

### 2. Write the process down once, repeat it forever

This is the big one. When you do your taxes, you follow a process: gather statements, categorize expenses, fill in forms, check the numbers. Today that process lives in your head.

Here, you write it down as a **recipe** (we call it a *skill*). Next year, you hand the new documents to the assistant and say "follow the tax recipe." It does the same steps, in the same order, the same way — and you can read and edit the recipe at any time.

This works for anything you do repeatedly: a semester's coursework, a recurring client report, a yearly review, a research method.

### 3. Your data stays yours

Your files are on your disk, in folders you name, in formats you can open with any program. You can back them up, move them, search them, or open them in ten years. Nothing is trapped in a chat window or a vendor's database.

The trade-off: **you are responsible for backups.** We cover this in [Part 4](04-working-with-the-agent.md).

### 4. The assistant can actually *do* things

In a web chat, the AI can only talk. Here, the agent can read your files, create new ones, edit them, and organize them — with your approval. It's the difference between someone describing how to sort your receipts and someone actually sorting them.

### 5. Cheaper and sharper

Web chats send your entire conversation back to the model every time, so long threads get expensive and the model gets distracted by irrelevant history. Here, the assistant sees only the files relevant to the task. That means **lower cost** and **better answers**, because there's less noise.

(If you hear the word "token," it just means a chunk of text the model reads or writes. Fewer irrelevant tokens = cheaper and clearer. See the [glossary](08-glossary.md).)

## How this compares to ChatGPT or Claude "Projects"

Modern web apps now have project features that keep some context across chats. That's real, and for many people it's enough. Here's the honest difference:

| | Web app "Projects" | This workflow |
|---|---|---|
| Where your files live | Uploaded to the vendor | On your own disk |
| Can you edit the files directly? | Limited | Yes, with any program |
| Can the AI create and organize files? | Rarely | Yes |
| Can you read and edit the "recipe"? | No | Yes — it's a text file |
| Vendor lock-in | High | Low — files are portable |
| Setup effort | Almost none | 20–30 minutes |

If you only need light, occasional context, the web app is the better choice. If you have a **recurring, document-heavy project** and you want control over your files and process, this workflow is a real step up.

## A preview: the taxes project

Throughout this guide we'll build one example: a folder for your yearly taxes. By the end it will look like this:

```
taxes/
  README.md          <- what this project is
  context.md         <- facts the assistant should always know
  data/              <- statements, receipts, forms
  notes/             <- your working notes
  output/            <- finished returns and summaries
  skills/
    prepare-tax-return.md   <- the recipe
```

You'll do it once, and next year you'll reuse the folder and the recipe with new documents. The same pattern works for coursework, research, and anything else you repeat.

Ready? [Set it up →](02-setup.md)
