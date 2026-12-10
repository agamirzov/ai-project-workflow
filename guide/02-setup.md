# 2. Set it up

[Back to the map](../README.md)

This part takes about 20–30 minutes. Do it once.

> **As of December 2026.** Menu names and pricing change. If a label differs, look for the equivalent — the steps are the same.

## Step 1: Install Zed

Zed is a text editor. It's fast, it's free, and it has a built-in AI assistant. Despite the "code editor" label, you'll use it to read and write ordinary text files.

1. Go to **zed.dev** and download the version for your computer (macOS, Windows, or Linux).
2. Install it like any other app.
3. Open it. You'll see an empty window with a welcome screen.

You don't need to configure anything else yet.

## Step 2: Connect an AI model

You have two paths. **Start with the first one** — it's the simplest.

### Path A: Use Zed's built-in AI (easiest)

If your version of Zed offers a built-in AI plan, this is the lowest-friction option: you sign in, and the models are ready — no API key, no separate billing.

1. Open the **agent panel** (the AI icon in the sidebar, or from the command palette — see below).
2. Sign in with your Zed account when prompted.
3. Pick a model from the model selector at the bottom of the panel.
4. Type a test message like "Say hello and tell me what model you are."

If you get a reply, you're done. Skip to [Step 3](#step-3-set-a-spend-limit).

> If your version doesn't offer this, or you'd rather use your own provider account, use Path B.

### Path B: Connect your own provider with an API key

An **API key** is a long password that lets a program use your AI account and bill you for usage. You create it in the provider's website, then paste it into Zed.

**Pick one provider to start.** Don't shop around yet — that's a distraction. Good first choices:

- **Anthropic** (Claude models) — strong at careful, document-heavy work.
- **OpenRouter** — one account and one key that can access many models. Good if you want to experiment later.

Steps (the exact labels vary by provider):

1. Create an account on the provider's website and add a small amount of credit (a few dollars is plenty to start).
2. Find the **API keys** section and create a new key. **Copy it immediately** — most providers show it only once.
3. In Zed, open the **agent panel**, open the **model selector**, and choose **Configure** or **Add provider**.
4. Choose your provider, paste the key, and save.
5. Select a model and send a test message.

> **Treat the API key like a password.** Anyone who has it can spend your money. Never paste it into a website, a chat, or a shared document. If it leaks, delete it in the provider's dashboard and create a new one.

## Step 3: Set a spend limit

Do this **before** you use the assistant for real work. It's the single best protection against a surprise bill.

- **Anthropic / OpenAI:** in the provider's dashboard, find **Billing** or **Limits** and set a monthly spend limit.
- **OpenRouter:** buy credits in fixed amounts, so you can't overspend by design.
- **Zed's built-in plan:** check the plan's usage limits in your account settings.

Start low (for example, $5–$10 per month). You can raise it later. Most personal projects cost far less than that.

## Step 4: Check that it works

1. Open the agent panel.
2. Type: `Create a file called hello.md with the text "It works."`
3. Approve the action when asked.
4. Look in the file list — you should see `hello.md`.

If that worked, your setup is complete. Delete `hello.md` and move on.

## If something went wrong

- **No models appear:** you may not be signed in, or the key wasn't saved. Re-open the model selector and check.
- **"Invalid API key" or "unauthorized":** the key was copied incorrectly or was deleted. Create a new one and paste it again.
- **"Insufficient credit" or "quota exceeded":** add credit or raise your limit.
- **The panel won't open:** check the command palette (see below) for "agent."

More in [Troubleshooting](07-troubleshooting.md).

## A note on the command palette

Zed has a **command palette** — a search box for every action in the app. On macOS it's usually `Cmd+Shift+P`; on Windows/Linux, `Ctrl+Shift+P`. If you can't find a menu item, open the palette and type what you're looking for (e.g., "agent", "settings"). This is the fastest way to find anything.

Next: [organize your first project →](03-organize-a-project.md)
