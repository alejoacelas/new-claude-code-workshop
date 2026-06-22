# Final task examples — combined best-of

Two distinct flavors of task survive the filter. Both need local files or personal accounts web Claude can't reach, both benefit from the plan → artifact → review loop. What separates them is *who decides what the output should look like*.

- **Mechanical tasks**: you know what you want; the agent executes it at volume.
- **Exploratory tasks**: you don't yet know what you want; the agent helps you figure it out.

For a workshop audience, **lead with exploratory**. The mechanical shapes are useful but less exciting demos — they look like "a slightly smarter mail merge." The exploratory shapes are where coding agents change what's possible, and they teach the deeper lesson: that specifying + reviewing *is* the work.

---

## Exploratory tasks (the new focus)

### Shape A — Hypothesis-driven data exploration

> **What it looks like:** you have a suspicion or hunch. You don't know the right metric, the right window, or the right comparison. The agent proposes an operationalization, you react, it iterates. First cut of analysis reshapes the question.
>
> **Key filter (from the review):** the human should be able to **write down their prior before the agent starts**. Otherwise the LLM invents a plausible pattern and you nod along.

**A1. Grant milestone drift across EA Funds.**
*"Pull the EA Funds grantee reports and milestone updates from the Airtable for the last two years. I suspect there's a pattern in which kinds of grants quietly drift from what they said they'd do to what they actually report doing. Propose how you'd compare stated vs reported milestones — semantic drift? scope reduction? timeline slippage? — show me the first cut, and let's iterate."*
*Roles: EA Funds grantmakers, Program evaluation*

**A2. Do Intro EA and AISF serve different applicants differently?**
*"Take the Intro to EA and AISF cohort data — applications, completion rates, post-program feedback. I suspect we're running one program under two names, or that they diverge on an axis we don't track. Propose comparison axes, show me what you find, and tell me when I'm pattern-matching on noise."*
*Roles: Courses team, Groups, Strategy*

**A3. Has the EA Survey free-text shifted?** (transformed — hunch pre-specified)
*"I have a specific worry that EA Survey free-text 'what does EA mean to you' answers have shifted toward more hedged / institutional / less cause-prioritization-flavored language since 2022. Read the free-text across the last 4 rounds. First tell me whether my specific hunch holds (with sample quotes). Then separately flag at most two other shifts you noticed — mark them as exploratory and tell me what would falsify them."*
*Roles: Strategy, Online, Community Strategy*

**A4. Named-pair comparison for university groups.** (transformed — no fishing for n<50 patterns)
*"Pull the last 3 years of university group data. I'll name 4-5 pairs of groups that looked similar at end of year 1 but diverged in year 2. For each pair, read what's available (organizer applications, retro docs, Slack if accessible) and tell me the single most specific thing that differs between the strong and the fizzling one. I don't want a general theory — I want 4-5 concrete observations I can check against my own knowledge."*
*Roles: Groups team*

---

### Shape B — BOTEC / methodology co-design

> **What it looks like:** the core work is figuring out *what calculation to do* for this specific case. The formula has to be built fresh because the causal chain is case-dependent. Agent proposes a scaffold, you push back, iterate until the structure captures the actual mechanism.
>
> **Key filter:** works best when the theory-of-change is **weird and specific**. Fails when the brief is "build a reusable skill" before any single instance has been validated.

**B1. Custom BOTEC for a specific LTFF grant.**
*"I'm reviewing an LTFF application proposing to spend 9 months building an interpretability evaluation benchmark. Our generic 'research output' heuristic doesn't fit — value routes through whether other labs adopt the benchmark. Read the proposal in `~/ea-funds/ltff/applications/...`, tell me what you think the load-bearing uncertainties are before writing any numbers, then propose a BOTEC that captures the adoption-dependent value."*
*Roles: LTFF evaluator, Fund manager*

**B2. EAG in São Paulo — counterfactual value with a different mechanism.**
*"We're debating adding an EAG-scale event in São Paulo next year. Our standard EAG model doesn't fit because the value in a new region routes through ecosystem seeding, not connection density. Pull post-event survey data from our last three EAGs and our community-growth tracking. Help me build an estimate with explicitly separated buckets: marginal connections for existing EAs / new entrants to the pipeline / long-tail regional ecosystem effects. Push back if I try to reuse the standard model."*
*Roles: Events lead, Strategy*

**B3. Counterfactual-displacement for an in-house mid-career program.**
*"Strategy is considering spinning up an in-house mid-career professional transitions program. Our usual 'placements × value per placement' model doesn't work because the counterfactual isn't nothing — it's 80,000 Hours and Successif continue doing their thing. Read `~/strategy/program-proposals/mid-career-2026.md` and help me build an estimate that foregrounds the substitution question. Make it easy to stress-test 'what does CEA add that the ecosystem doesn't.'"*
*Roles: Strategy, Exec*

**B4. Distributional-shift model for an Intro EA structure change.**
*"We're considering moving Intro EA from 8-week cohorts to 6-week + optional deepening modules. A point-estimate 'additional engaged EAs per cohort' model hides the thing we're actually choosing between (breadth vs depth). Look at the outcomes data and facilitator debriefs, and help me build a model that tracks the distributional shift. Iterate on what outcome-bucket categorization actually predicts long-term engagement before we commit."*
*Roles: Courses lead*

---

### Shape C — Thought companion for half-formed ideas

> **What it looks like:** you have a vague feeling, a big idea you can't yet articulate, or a decision whose options aren't yet visible. The agent interviews you, pulls up relevant internal evidence when it would sharpen the conversation, and helps you converge on a thesis you couldn't have reached alone.
>
> **Key filter:** works when the human has a **half-formed opinion** the agent can stress-test against artifacts. Fails when the starting point is pure aesthetic feeling with no falsifier.

**C1. Intro fellowship curriculum — wrong *shape*, not wrong content.**
*"I have a nagging sense that the intro fellowship curriculum is doing something subtly wrong — not in content, in shape. Like we're optimizing for the wrong kind of engagement. I don't know what I mean yet. Ask me questions. Pull up the last two cohorts' exit surveys and facilitator debriefs in Drive. Push back when my answers are vague. I want to come out of this with a one-paragraph thesis I can take to the team, even if the thesis is 'my hunch was wrong.'"*
*Roles: Groups, Courses*

**C2. New fund scoping — stress-test my aesthetic preferences.**
*"We're about to scope a new fund and my opinions are more aesthetic preferences than load-bearing positions. Read the last three fund launch memos and the post-mortem on the one that underperformed. Then interview me. Catch me when I'm reasoning from what sounds good versus what the prior evidence supports. I want a decision memo at the end, but only if I actually earn it."*
*Roles: EA Funds, Exec*

**C3. Annual planning — what's stopped being true?**
*"Annual planning is in six weeks and I can feel last year's theory of change isn't quite right anymore, but I haven't done the work of figuring out what's changed. Pull up last year's strategy doc, the board decks from Q3 and Q4, and the staff survey results. Interview me — start with what I'd keep, push on what I'd drop, make me justify each one. I want to walk out with three to five sentences I actually believe, not a full doc."*
*Roles: Exec, CoS, Strategy*

**C4. A different kind of EAG — escape the "EAG-with-tweaks" trap.**
*"I think we should run a different kind of EAG, but every time I try to pitch it I end up describing the current one with tweaks. That's a sign I haven't actually thought it through. Read the attendee feedback from the last four EAGs, the ops retros, and the 2019 'why we started doing EAG this way' doc. Then interview me about what I'd do if we were starting from scratch today. End with either a genuinely different concept or the honest conclusion that tweaks are the right call."*
*Roles: Events, Strategy*

**C5. Surface the disagreement on admissions framing.** (transformed — prior written first)
*"Before you read anything, ask me to write down in 3 sentences what I think is wrong with how we frame EAG admissions. Save that. Then read admissions docs, rejection templates, and the 5 most-upvoted Forum critiques from the last 18 months. Come back with (a) which parts of my 3 sentences the evidence supports, (b) which parts it contradicts, (c) what critics are saying my framing doesn't capture. Surface the disagreement, don't smooth it over."*
*Roles: Events, Exec*

---

## The two workshop-canonical shapes (keep from earlier)

### Shape D — Call transcript → summary → somewhere useful ⭐

*"Every call I record in Granola gets Peter Hartree's summary prompt applied, action items extracted, and posted to the matching Slack channel with a link to full notes in Notion."*

Why it's the best demo: one setup, used forever after. Peter Hartree's journal has the full recipe — `wow.pjh.is/journal/call-transcription-with-granola`, `prompt-format-call-transcript`, `give-claude-call-transcripts`, `meeting-summarization-prompts`.

### Shape E — Plan a project that's about to start ⭐

*"I'm about to start [project]. Here's the half-formed idea. Interview me with lots of clarifying questions, then produce the planning doc our team normally writes. Save it as a markdown file I can keep editing."*

Why it's the best live demo: maps directly onto the workshop's own structure (pick a task, spend time specifying). Peter: `use-llms-to-define-tasks-not-just-do-them`, `how-to-plan-agent-coding-projects`.

---

## Mechanical backup examples (best of round 1)

Useful as contrast and for anyone who comes in with "I just have this one batch job." Don't lead with these.

- **M1. Batch-score CVs against a rubric.** *"Score these 40 CVs in `~/Recruiting/` against `rubric.md`, rank them with two-sentence justifications, flag anyone with EA-org experience."* (Recruiters)
- **M2. Per-attendee briefing packet.** *"For each of the 45 retreat attendees, pull their Notion CRM bio + last 3 Forum posts + any call transcripts in `~/cea/call-transcripts/`. One PDF per person."* (AI Events)
- **M3. Extract structured data from a folder of PDFs.** *"Process the 23 Q1 grantee reports: extract milestones / spend / risks into a tracker row per grantee, flag anyone with delays, scope changes, or unspent funds >20%."* (EA Funds)
- **M4. Pre-meeting briefing from many accounts.** *"Before tomorrow's 1:1 with [person], read co-edited Drive docs + last 30 Slack DMs + any Forum posts they authored. One-page brief with open threads and suggested agenda."* (CoS / Exec)

---

## Notes for the handout

**The deepest lesson**, if it comes through at all: *the agent is most valuable when you don't know the answer yet*. Shapes A–C let you use a coding agent the way you'd use a sharp colleague — not to execute, but to think with.

**The principle that should frame the whole session** (from the adversarial review): *"Can you write down your prior before the agent starts?"* If yes, the agent has something to push against. If no, you're paying the ambiguity tax to get an essay back. This is the answer to "when is a task actually ready to delegate?"

**What to avoid showing off:**
- Tasks where the LLM has to discover a taxonomy or pattern from scratch with no falsifier (A1 with no hunch, H1/H3/H6/H8 from the brainstorm).
- Anything subjective-pattern-matching at scale (brand voice drift, sentiment-over-time without a named hypothesis).
- Anything touching Community Health case notes, payroll, or donor-specific data — too sensitive for first contact.
- "Build a reusable skill" before any single instance has been validated.

**Good demo candidates for the live session:**
- Shape E (project planning) — lands in 5 minutes, everyone has a project.
- Shape D (call transcripts) — one-time setup, lifetime payoff. Strongest "holy shit" moment.
- Shape C2 or C3 (thought companion for fund scoping or annual planning) — for execs in the room.
- Shape B1 (custom BOTEC for a real grant) — for EA Funds staff. Feels like real strategic work.
