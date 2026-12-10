# 7. Troubleshooting

[Back to the map](../README.md)

Most problems fall into a few categories. Find yours below.

## Setup and connection

**No models appear in the model selector.**
- Make sure you're signed in (for Zed's built-in plan) or that your API key was saved.
- Re-open the model selector and check the provider is listed.
- Restart Zed.

**"Invalid API key" / "unauthorized" / "401".**
- The key was copied incorrectly (missing characters, extra spaces) or was deleted.
- Create a new key in the provider's dashboard and paste it again.

**"Insufficient credit" / "quota exceeded" / "429".**
- Add credit or raise your spend limit.
- If you're on a free tier, you may have hit a rate limit — wait a bit and retry.

**The agent panel won't open.**
- Use the command palette (`Cmd/Ctrl+Shift+P`) and search for "agent."

## The agent behaves oddly

**It ignores my files.**
- Make sure the folder is open as the project (the files should be in the left sidebar).
- Name the files explicitly: "Read `context.md` and `data/receipts.csv`."

**It makes things up.**
- Ask it to cite the file and line for every claim: "For each number, tell me which file it came from."
- Add a rule to your skill: "Never guess. If a value is missing, ask."

**It changes files I didn't want changed.**
- Reject the edit before approving. You can also restore from a backup.
- In the future, make a copy of the folder before big tasks.

**Answers got worse over a long session.**
- Start a fresh session. Long sessions accumulate noise. This is expected — see [Part 4](04-working-with-the-agent.md).

## Files and data

**I can't find a file the agent created.**
- Check the left sidebar; refresh if needed.
- Ask the agent: "What's the full path of the file you just created?"

**I accidentally deleted something.**
- Restore from your cloud backup or Git history.
- This is why backups matter — set them up in [Part 4](04-working-with-the-agent.md).

**The agent can't read a PDF or spreadsheet.**
- Some formats need conversion. Ask the agent to convert it, or export it as text/CSV first.

## Cost

**My bill is higher than expected.**
- Long sessions and big files cost more. Use focused sessions and only the files you need.
- Set a hard spend limit (see [Part 2](02-setup.md)).
- Use a cheaper model for routine tasks (see [Advanced](06-advanced.md)).

## Still stuck?

Ask the agent itself: "I'm stuck on X. Explain what's happening and give me the simplest fix." It's often the fastest help. If it can't, search the exact error message, or check Zed's documentation.
