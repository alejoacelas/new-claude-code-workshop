# Coding agents: first contact

Coding agent is a misnomer. You should think of them as LLMs with access to everything in your computer and the ability to run for longer, if you give them the right context. 

Today you're going to pick a work task that would take you 3+ hours, and try to specify it well enough that you can trust the final output the agent gives you. To specify it, we don't want you to plan in your head, but rather tell the agent any starting vague idea you have, and make it ask you questions until you figure out a good initial guess, then continually review and refine it's outputs until you trust it.

## Setup (5 min)

Pick either Claude Code or Codex (OpenAI), whichever you have a paid subscription for (otherwise you may not have access or run out of credits).

### Option A — Claude Code Desktop (Recommended)

[short one/two sentece description of what we're doing: install app, set it up on your computer, give it permissions to act]

1. Download [Claude app](https://claude.com/download) if you don't have it. Install the updates it offers if you have the app already**
2. Sign in with your paid Anthropic account
3. Open settings (Cmd + , on Mac [what's the key combo on windows?]), select Claude Code, then toggle on "Allow auto permissions mode"
3. Close settings and click the "Code" icon next to "Chat" on the left sidebar
4. Select the following settings from the dropdowns around the chat input bar:
- Local (instead of Cloud or Default)
- An empty folder on your computer
- Auto mode

### Option B — Codex Desktop

[short one/two sentece description of what we're doing: install app, set it up on your computer, give it permissions to act]

1. Download [Codex app](https://developers.openai.com/codex/app)
2. Sign in with your paid ChatGPT account.
3. Select a folder [how? where?]
4. Select the following settings from the dropdowns around the chat input bar:
- Set up agent sandbox (only if it asks you to)
- Work locally
- Full access

## Your task for the session

Pick something from work that, if you were to do it without coding agents, would take you 3 hours or more. It can be something you don't yet know how to approach, so you can practice clarifying the task with your agent. 

I'd suggest thinking on your own for 5 minutes, but here's some starting ideas if you prefer:

[have to draft this better]
* Help me figure out what the skeleton program for an EA Summit should be. Here's the things I've seen that I suspect work best... However, I'm still unclear on...
* Help me brainstorm possible patterns in free-text answers to spot underperforming OSP mentors. Here's a sample of feedback forms from the program. What I'm looking for is...
* I want to create a skill [add link] for making BOTECs of grants on... Here's a previous BOTEC I made, but we can't always apply that pattern because...
* Here's the priorities we're considering for Q3 (link to Gdocs)...
 

## Before you start

1. Don't try to figure out all the details in advance. Rather, start describing anything that comes to mind on what you know about the problem, what you think the output might look like or your current main uncertainties. On starting projects, I almost always end my prompt with something like "please ask me lots of questions to clarify ambiguities before implementing anything"

Here's an [example Claude session](https://demo-site-amber-seven.vercel.app) I was having right before preparing this session.

2. To give your AI as much input as you can, click the microphone icon and use voice dictation (after muting yourself on the call, ha!). Most of us can talk much faster than we type, and AIs appreciate all the helpful extra context we can give them that way. 

4. To trust the final output, you either have to know the AI will do things well (e.g., from previous experience) or be able to verify it. There's many ways to achieve that:
- Break down the task in simpler steps, ask it to save intermediate intermediate outputs in markdown and review them
- Figure out how to test (intermediate) results. If you're building a work automation, can you run it end to end? If you're doing a factual investigation, can you ask for atomic claims each with a source link?
- Ask it to launch a subagent for an adversarial review of the aspects of the output you care most about (this works surprising well, the adversarial agent is less likely to fool itself and be complacent on the ouput)
-  ...

5. Save any valuable piece of context in a markdown file:
- On your first conversation, ask the agent to save your goal and main design intuitions in a filed called CLAUDE.md (or AGENTS.md for Codex). That file is automatically loaded on every conversation for that folder, so you don't have to retype them every time
- Ask it to save every intermediate step or important design decision as a markdown
- Create a context/ folder and ask your agent to save there any GDocs, sheets, research paper, or anything you might want to reference

6. Don't stand still while your agent works, think of more things you can ask your agent to improve the outcome while you wait for a response (use Cmd/Ctrl + N). In making this session I had opened several tabs to:
- Research security concerns you guys might have about running agents on your computer
- Create a simple website for my Claude conversation demonstration
- Investigate roles at CEA to suggest project ideas
- Examine the writing style of a previous tutorial to improve this text
- Search instructions for installing the Claude/Codex apps

Now go ahead and start dictating your prompt. Remember, you don't need to have all the details figured out, just start rambling on what you want to achieve. 

> *"I want to [describe the task]. Here's what I already have opinions on: […]. Here's what I haven't figured out yet: […]. Before doing anything, please ask me lots of questions to clarify ambiguities, and save any plan or intermediate output as a markdown file."*

---

## After the session - Going further

- **useai.help** — curated recommendations for getting more out of AI tools.
- **Anthropic's AI fluency index** and **"Getting good at Claude" curriculum** — deeper learning paths.
- *[More links and example projects by task type — to be filled in.]*



## Data safety in 30 seconds

(link this somewhere earlier)

On CEA's Enterprise plan, Anthropic and OpenAI don't train on your data — that concern is off the table. What's left:

- **Your data leaves your laptop.** Whatever files the agent reads get sent to vendor servers (briefly retained under the enterprise contract, then deleted). Bar: *"I'd be OK with this in a shared Google Doc."* Not: *"never leaves my machine."*
- **Prompt injection is the real risk.** Untrusted content — a webpage, a PDF a grantee sent, an email thread — can contain hidden instructions that hijack the agent. The more tools it has (web fetch, send email, run commands), the worse a hijack gets.
- **"Skip permissions" skips the safety net.** With permissions off, the agent can delete files, overwrite work, or act in connected tools (Slack, Gmail) without asking. Keep it pointed at a clean working folder, not your whole Documents tree.
- **Further reading:** Chris Webster (Coefficient Giving) on [the lethal trifecta](https://www.chriswebster.me/p/the-lethal-trifecta-is-often-just) and [safely giving Claude Workspace access](https://www.chriswebster.me/p/how-we-let-claude-code-access-google).

## What's markdown?

(link this somewhere earlier)

Plain text with light formatting — `**bold**`, bullet lists, `# headers`. Agents like it because it's structured but easy to edit by hand. When your agent produces a plan, outline, or draft, ask it to save the file as `.md`.