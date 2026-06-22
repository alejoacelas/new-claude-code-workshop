# Final selection — handout-ready examples

Synthesized from the 41-idea brainstorm + adversarial review. Organized by **shape** (so a reader in any role can map it to their own work) with 1-2 concrete CEA instances under each. All examples pass the filter: they need local files / personal accounts web Claude can't reach, OR they need the plan → intermediate-artifact → review loop.

---

## Six shapes to pick from

### 1. Batch-score-against-rubric → human reviews the edge cases

The agent applies your rubric to a pile of documents, auto-handles the obvious yeses and nos, and gives you a short list of edge cases with the two sentences that most influenced its call. You review only the middles.

- *"Score these 40 CVs in `~/Recruiting/` against `rubric.md`, rank them with two-sentence justifications, flag anyone with EA-org experience."* — Recruiters
- *"Pull the 600 EAG Boston applications from Salesforce, auto-accept 8+, auto-reject <3, drop the 80-ish middle cases into a review sheet."* — EA Global

**Why only a coding agent:** it needs to read a local rubric file, touch Salesforce or a folder of PDFs, and produce an intermediate spreadsheet you'll work through.

---

### 2. Per-item briefing packet

One thing you'd normally prep by hand for each person/meeting/attendee, multiplied. The agent assembles from several sources into a one-pager per item.

- *"Before tomorrow's 1:1 with [person], read every doc we've co-edited in Drive this quarter, their last 30 Slack DMs with me, and any Forum posts they authored. One-page brief with open threads and suggested agenda."* — CoS / Exec Office
- *"For each of the 45 retreat attendees, pull their Notion CRM bio + last 3 Forum posts + any call transcripts in `~/cea/call-transcripts/`. One PDF per person."* — AI Events

**Why only a coding agent:** spans Drive + Slack + Forum API + local folders; web Claude can't reach any of them.

---

### 3. Call transcript → summary → where you actually want it ⭐

Connect the agent to your transcription tool (Granola / Fireflies / Otter), run Peter Hartree's summary prompt, push the result into Slack / Notion / Asana / email.

- *"Every call I record in Granola gets Peter's summary prompt applied, action items extracted, and posted to the matching project channel in Slack with a link to the full notes in Notion."*

Peter Hartree's journal entries to link in the handout:
- `wow.pjh.is/journal/call-transcription-with-granola`
- `wow.pjh.is/journal/prompt-format-call-transcript`
- `wow.pjh.is/journal/give-claude-call-transcripts`
- `wow.pjh.is/journal/meeting-summarization-prompts`

**Why only a coding agent:** cannot be done in web Claude — the agent needs OAuth or file-level access to your transcription tool AND your downstream channel.

---

### 4. Plan a project that's about to start ⭐

Describe the half-formed idea out loud. The agent interviews you, pushes back where you're hand-waving, and produces the planning doc you'd normally write — goals, stakeholders, risks, milestones, open questions. You edit it in markdown instead of in your head.

- *"I'm about to start [project]. Here's the half-formed idea. Interview me with lots of clarifying questions, then produce the planning doc our team normally writes. Save it as a markdown file I can keep editing."*

Peter:
- `wow.pjh.is/journal/use-llms-to-define-tasks-not-just-do-them`
- `wow.pjh.is/journal/how-to-plan-agent-coding-projects`

**Why only a coding agent:** the planning doc is a living file you iterate on across multiple sessions — chat windows don't persist it, and the editing loop is where the real thinking happens.

---

### 5. Structured extraction from a folder of unstructured docs

Give the agent a folder of PDFs (grant applications, contracts, meeting notes, papers), a tracker schema or list of questions, and let it fill in the table. You review rows, not the full documents.

- *"Process the 23 Q1 grantee reports in `~/EAFunds/AWF/Q1-reports/`: extract milestones / spend / risks into a tracker row per grantee, flag anyone with delays, scope changes, or unspent funds >20%."* — EA Funds
- *"Take the 23 interview transcripts in `~/interviews/groups-survey-2026/`, code against our 8 research questions, pull representative quotes with file + timestamp citations."* — Strategy

**Why only a coding agent:** the folder is on your disk; web Claude can't see it and can't handle the volume.

---

### 6. Cluster + synthesize from a pile of feedback

You have a CSV of survey responses, a folder of call transcripts, or a Slack channel full of questions. The agent clusters them into themes, pulls representative quotes per theme, and drafts the first version of the memo you'd write — matching the structure of last year's doc if you point at it.

- *"Cluster the 120 free-text responses in `~/cea/eagx-austin/feedback.csv` into themes, pull 5 representative quotes per theme, draft a retro matching the structure of `~/cea/eagx-berlin/retro.md`."* — EAGx

**Why only a coding agent:** needs a local CSV + a local prior doc for style; iterative clustering needs human steering between passes.

---

## Notes to self for the handout

- **Lead with shapes 1, 2, 3, 4.** They cover the whole audience (ops, events, execs, everyone with meetings). 5 and 6 are additional patterns to mention in passing or in a "Going further" section.
- Shapes 3 and 4 are the strongest **workshop demos** — both are set-up-once-and-use-forever.
- Keep the CEA-specific phrasings but frame each one as "here's the pattern; here's an example; now tell me yours." The audience adapts faster from a concrete anchor than from an abstract shape.
- **What to avoid showcasing** (learned from the adversarial review):
  - Anything that sends LLM-drafted text externally at volume (rejection emails, voice-mimicked posts, brand-voice rewrites).
  - Anything handling sensitive data (community health case notes, payroll).
  - Anything that's really a one-time script (reconciliation jobs, scheduling conflict audits).
  - Anything where the infrastructure doesn't exist yet (assumes clean Airtable schemas, pre-tagged emails).
