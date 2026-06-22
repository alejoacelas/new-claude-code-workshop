# Turn a Claude Code conversation into a skimmable web page

Recipe for repeating what `demo-site/` does — useful for workshops, teaching
examples, or sharing what a good planning conversation looks like.

## 1. Find the session

Sessions are stored as JSONL at `~/.claude/projects/<encoded-project-dir>/<session-id>.jsonl`.

If you know the session ID (Claude Code prints it on `--resume`, or it's in the
URL bar on claude.com/code), glob for it:

```
ls ~/.claude/projects/**/<session-id>.jsonl
```

## 2. Delegate extraction to a sub-agent

Open a fresh Claude Code session in a scratch folder. Paste this, replacing
`<SESSION_ID>` and `<OUT_DIR>`:

> Extract content from Claude Code session `<SESSION_ID>` for use as a teaching
> example. Find the JSONL at `~/.claude/projects/**/<SESSION_ID>.jsonl`. If the
> session was compacted once, only extract turns *before* the compaction marker
> (an `isCompactSummary` flag or a synthetic system message summarizing prior
> context). Save into `<OUT_DIR>/`:
>
> - `conversation.md` — chronological user + assistant text. Skip tool calls and
>   tool results. Use `## User` / `## Assistant` headers.
> - `<artifact>-v1.md`, `<artifact>-v2.md` — the first two distinct versions of
>   the main artifact the assistant produced (pick the filename you care about —
>   e.g. `design.md`, `plan.md`). Extract from Write/Edit tool calls.
> - `NOTES.md` — where compaction occurred, message count, anything odd.

Expect some dupes in the JSONL (file-history snapshots can log user turns twice).
Tell the agent to dedupe consecutive identical turns.

## 3. Mark the user's "moves"

Open `conversation.md` and skim **your own turns**. Identify 15–25 sentences
across the whole session that show one of these recurring planning moves:

| label              | what it is                                                    |
|--------------------|---------------------------------------------------------------|
| `cite prior work`  | pointing the agent at past research / patterns / references   |
| `prefer simple`    | cutting complexity, minimizing parameters, picking MVP        |
| `specify output`   | naming the format, schema, or deliverable shape               |
| `ask options`      | requesting alternatives instead of a single plan              |
| `flag uncertainty` | admitting an unknown ("I'm not sure", "I don't know how…")    |
| `push back`        | disagreeing with the agent's proposed abstraction or approach |
| `endorse`          | accepting a proposal                                          |
| `instruct`         | telling the agent what to do next                             |
| `process`          | shaping how you'll work together (not what to build)          |

Fewer highlights is better. If every other sentence is bold, nothing stands out.

## 4. Render the page

Copy `demo-site/` to a new folder. In `index.html`, replace the content inside
`<main>` with your session. Keep the structure:

```html
<article class="turn user">
  <div class="role">You · short turn label</div>
  <div class="block">
    plain text, with <span class="hl">the bolded sentence</span><span class="tag">label</span> inline.
  </div>
  <div class="block">
    <div class="block-label">optional sub-header (e.g., "re: Q1 — output target")</div>
    more text…
  </div>
</article>

<details class="turn assistant">
  <summary>
    <div class="role">Claude · short turn label</div>
    <div class="preview">First 1–2 lines shown when collapsed.</div>
  </summary>
  <div class="content">
    full assistant message (markdown rendered as HTML)
  </div>
</details>
```

The page's JS automatically:
- wraps non-highlighted text in blurred `.dim` spans
- collapses highlight-free blocks behind a "click to read" teaser
- builds the sidebar from every `<span class="hl">`
- handles deep-link URLs (`#hl-5`) by auto-revealing and scrolling

No manual wrapping needed — just write the content with `.hl` + `.tag` pairs.

## 5. Deploy to fly.io

```
cd demo-site
fly auth login                      # once per machine
# edit fly.toml — change `app = '...'` to something unique
fly apps create <your-app-name>
fly deploy
```

The `Dockerfile` + `nginx.conf` serve `index.html` statically on port 80.
First deploy takes ~1 minute. Subsequent deploys are ~20 seconds.

## Tips

- **Assistant previews:** for the `<div class="preview">` inside `<summary>`, use
  the first 1–2 sentences verbatim — don't paraphrase.
- **Long assistant messages with tables/code:** hand-convert the markdown to
  HTML tables and `<pre>` blocks once; they live inside the collapsed `<details>`
  so verbosity doesn't hurt skimming.
- **Duplicate user turns in the JSONL:** render once. The extraction prompt
  above dedupes, but double-check.
- **If a session was never compacted:** ignore the compaction logic, extract
  everything.
