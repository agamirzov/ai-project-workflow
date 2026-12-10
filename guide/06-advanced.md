# 6. Advanced

[Back to the map](../README.md)

You don't need any of this to get value from the workflow. Come back when you're comfortable with the basics and want more.

## Global skills

Project skills live in the project's `skills/` folder. **Global skills** work across all your projects — useful for habits you always want available (e.g., "write in plain language," "always cite sources").

Global skills live in a special folder in your home directory:

```
~/.agents/skills/
  plain-language/SKILL.md
  cite-sources/SKILL.md
```

> **As of December 2026.** The exact location may vary by version. Ask the agent "where do global skills live?" if unsure.

## Connecting other tools (MCP)

**MCP** (Model Context Protocol) is a standard way to connect the assistant to other systems — a calendar, a notes app, a database, a web service. Once connected, the agent can read from and act on those systems.

This is powerful but more technical. Start only if you have a specific need, and ask the agent to walk you through it. Zed's documentation lists available MCP servers.

## Running models locally

For maximum privacy, you can run an AI model on your own computer — nothing is sent anywhere. The trade-off is quality and speed: local models are usually weaker than hosted ones and need a decent machine.

Tools like **Ollama** make this relatively easy. Zed can connect to a local model. If privacy is your top priority and you're willing to accept lower quality, this is worth exploring.

## Multiple providers

You can connect more than one provider and switch between models per task:

- A **strong model** for careful work (taxes, legal, analysis).
- A **cheap, fast model** for routine tasks (summarizing, formatting).

This is an easy way to control cost. See the [provider appendix](appendix-providers.md).

## Version control with Git (optional)

Git records every change to your files, so you can see what changed and undo mistakes. It's a developer tool, but the basics are learnable — and the agent can help.

If you want to try it, ask:

> Set up Git for this project and make an initial commit. Explain each step in plain language.

This gives you a safety net beyond cloud backups.

Next: [troubleshooting →](07-troubleshooting.md)
