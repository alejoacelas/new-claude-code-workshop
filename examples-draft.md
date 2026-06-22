# Task examples for the handout — working draft

Filter applied: only tasks that (a) require the agent to touch your local files, accounts, or tools that web Claude can't reach, OR (b) are large enough to benefit from the plan → intermediate outputs → review loop that a chat can't hold.

## Current candidates

### 1. Learn-to-decide, not "lit review"
> "I need to pick [a CRM / a therapist / a supply-chain strategy under the new tariffs / a framework for X] by Friday. Teach me enough to decide confidently. Pull sources, quiz me, produce a one-pager with the decision and the dissenting view."

Why it survives the filter: involves iterating on a living document, not a one-shot answer.

### 2. Landscape with buying/hiring intent
> "Find every org/vendor/person who does [narrow thing]. Pull pricing, case studies, funding, founders, integrations with [tool we use]. Scored table, flag the 3 worth a 30-min call."

Why it survives: builds a persistent spreadsheet you can interrogate and extend.

### 3. Call transcript → summary → somewhere useful ⭐
Connect the agent to Granola / Fireflies / Otter → run Peter Hartree's summary prompt → push the result into Slack, Notion, Asana, or email.

Peter Hartree journal entries to link:
- `wow.pjh.is/journal/call-transcription-with-granola`
- `wow.pjh.is/journal/prompt-format-call-transcript`
- `wow.pjh.is/journal/give-claude-call-transcripts`
- `wow.pjh.is/journal/meeting-summarization-prompts`

Why it survives: cannot be done in web Claude — needs to reach your transcription tool AND your downstream channel.

### 4. Plan a project about to start ⭐
> "I'm about to start [project]. Here's the half-formed idea. Interview me, then produce the planning doc our team normally writes — goals, stakeholders, risks, milestones, open questions. Push back where I'm hand-waving."

Peter: `use-llms-to-define-tasks-not-just-do-them`, `how-to-plan-agent-coding-projects`.

Why it survives: relies on iterative planning-doc editing that only works when the file lives on disk.

### 5. Recurring personal automation
- Weekly digest from 5-10 sources → Monday brief
- Inbox triage every morning
- Meeting prep 30 min before each calendar event
- Expense/invoice bookkeeping

Peter: `claude-code-does-my-bookkeeping`, `claude-skill-send-my-invoices`.

Why it survives: the whole point is that it runs without you — impossible in a web chat.

### 6. Enrich a table you already have
> "Here's a 200-row Airtable/Sheet. Fill in the missing fields from the web, batch-by-batch, so I can spot-check each batch before you continue."

Peter: `spreadsheet-data-enrichment`, `airtable-field-agents`.

Why it survives: iterative review of batches is the whole trick.

### 7. Local data analysis
> "Folder of PDFs (contracts / applications / papers). Extract these fields into a structured table, flag anomalies, summarize trends."

Why it survives: web Claude can't see your folder.

## Open question

Are these too generic? The user's feedback: #1 and #2 feel superficial. Need to replace with role-specific instances grounded in CEA's actual roles (see role-specific brainstorm below, pending).
