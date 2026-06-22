# Setup (draft — for review before merging into handout-v1.md)

> Replaces the current **Setup (2 min)** section in `handout-v1.md`. Expand to ~5 min — the extra time up front saves troubleshooting later.

---

## Setup (5 min)

Pick either Claude Code or Codex (OpenAI), whichver you alreayone app. Either works for today.

- **Claude Code Desktop** — needs a Claude Pro or Max subscription (~$20/mo). Best if you're already paying for Claude.
- **Codex Desktop** — included with ChatGPT Plus (~$20/mo). Works on the free ChatGPT tier too, but credits run out fast.

Then turn on **voice input** on your laptop (Mac: System Settings → Keyboard → Dictation. Windows: Win+H). You'll dictate a lot — speaking is faster than typing and helps you think out loud.

---

### Option A — Claude Code Desktop

1. **Download** from [claude.com/download](https://claude.com/download). Install and open.
2. **Sign in** with your Anthropic account (the one your Pro/Max subscription is on).
3. **Click the "Code" tab** at the top of the window. (There are three tabs — Chat, Cowork, Code. You want Code.)
4. **Make sure the environment dropdown says "Local"**, then click **Select folder** and pick the folder you want the agent to work in. Anything it creates will live there.
5. **Enable bypass permissions** (recommended for today so you're not clicking "Allow" every 10 seconds):
   - Open **Settings → Claude Code** and turn on **"Allow bypass permissions mode."**
   - Back in the Code tab, click the **mode selector next to the send button** (or press `Cmd+Shift+M`) and choose **Bypass permissions**.
   - If you'd rather be a bit more cautious, pick **Auto accept edits** instead — the agent edits files freely but still asks before running other shell commands.
6. **Pick a model** from the dropdown next to the send button. Sonnet is a good default; switch to Opus for harder thinking.

> **Windows only:** Claude Code needs Git installed. If you don't have it, grab it from [git-scm.com](https://git-scm.com/) — click Next on every screen.

---

### Option B — Codex Desktop

1. **Download:**
   - **Mac:** [Apple Silicon](https://persistent.oaistatic.com/codex-app-prod/Codex.dmg) or [Intel](https://persistent.oaistatic.com/codex-app-prod/Codex-latest-x64.dmg)
   - **Windows:** [Microsoft Store](https://apps.microsoft.com/detail/9plm9xgg6vks)
2. **Sign in** with your ChatGPT account.
3. **Pick a project folder** when prompted. Make sure **Local** is selected (not Cloud).
4. **Click "Set up agent sandbox"** above the message box when it appears on first run. This lets Codex actually touch files instead of just reading them.
5. **Reduce permission prompts:** Open **Settings** (`Cmd+,`) → **Agent configuration** and set the approval mode to **Full access** (the "let it run" mode). If that feels too loose, **Auto / workspace-write** lets it edit inside your folder but asks before anything outside it.
6. **If you're on the ChatGPT free plan:** click the model dropdown and pick **GPT-5.2**. The stronger models are subscription-only, and the defaults will eat through free credits quickly.

---

### Before you start the task

- **Open your working folder** in Finder / File Explorer on the side — you'll want to see files appear as the agent creates them.
- **Have a markdown viewer ready.** If you don't already use one, [VS Code](https://code.visualstudio.com/) previews `.md` files cleanly. In Claude Code Desktop, clicking a file opens it in a side panel you can edit directly — no extra tool needed.

---

## Open questions / things to verify live before running the workshop

- **Codex folder-picker button label.** Docs don't specify; I wrote "Pick a project folder when prompted" — confirm the exact wording on the day.
- **Codex first-run sandbox prompt.** Documented on Windows; unclear whether macOS shows the same prompt. Walk through once on a clean install to confirm.
- **Codex approval-mode labels.** I used "Full access" / "Auto / workspace-write" based on OpenAI's docs, but the in-app wording may differ slightly. Screenshot before the workshop.
- **Codex on free ChatGPT.** Docs imply Plus is expected but don't explicitly block free users. The handout says "works without a subscription, but credits run out fast" — verify that's still true.
