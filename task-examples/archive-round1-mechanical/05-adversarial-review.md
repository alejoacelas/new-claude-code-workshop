# Adversarial review of the 41 brainstormed ideas

Reviewer brief: be skeptical. The filter is (a) needs local files/accounts web Claude can't reach, OR (b) needs the plan → intermediate-artifact → review loop. Plus: must actually save 2+ hours. The workshop audience is CEA staff, mostly non-technical, first encounter with coding agents.

---

## KEEP (strongest)

1. **#1** — Score 600 EAG Boston applications against rubric, auto-accept/reject extremes, middle to review sheet (Events). Real recurring volume, genuine 2h+ save, rubric in local file is the exact "give it your tools" story.
2. **#3** — Cluster 120 post-event feedback responses into themes with representative quotes, draft retro matching last year's structure (Events). Classic LLM strength, tangible artifact, needs local past-retro as style reference.
3. **#5** — Build retreat briefing packets: CRM bio + Forum posts + call transcripts → 1-page PDF per attendee for 45 people (AI Events). Multi-source synthesis, local transcripts web Claude can't reach, obvious per-attendee time sink.
4. **#22** — Score 40 CVs against rubric.md, ranked CSV with justifications + EA-experience flag (Recruiting). Universally relatable, local files, high hourly-rate recipient, the canonical useful example.
5. **#24** — Process 23 Q1 grantee reports: extract milestones/spend/risks to tracker, flag delays + unspent >20% (EA Funds). Structured extraction from local PDFs, recurring quarterly, concrete financial flags.
6. **#29** — Read 15 GHW grant applications, score against criteria, one-page memo per app with recommendation + risks (EA Funds). High-stakes-enough-to-actually-review, intermediate-artifact loop is genuinely needed.
7. **#34** — Pre-1:1 briefing: co-edited Drive docs + Slack DMs + Forum posts → 1-page brief with open threads (Exec). Multi-account reach web Claude lacks, daily recurring for execs, obvious time save per meeting.
8. **#35** — 47 local board-prep PDFs → extract claims for 3 priorities, draft 6-page memo with sources appendix (Exec/Strategy). Large document volume, quarterly cadence, plan→review loop is essential because errors are costly.
9. **#39** — 23 interview transcripts (~400pp), code against 8 research questions, quotes with timestamp citations (Strategy). Qualitative coding is the textbook LLM-at-scale task, local files, weeks of human work compressed.
10. **#31** — Process 60 invoices: extract vendor/amount/GL, match to PO, draft Xero bills, queue vendor emails (Finance). High-volume recurring, local inbox, clear review checkpoint before payment.

---

## TRANSFORM

- **#2** — Shape is right (reconcile across Airtable + Slack + Gmail label) but "speaker list" is narrow and the value depends entirely on whether discrepancies actually exist. Broaden to the recurring pain. → *"Weekly reconcile EAG speaker/session Airtable against #eag-london-speakers Slack and speaker-confirmations Gmail label; output a diff of confirmed-but-missing and replied-yes-but-not-in-Airtable rows."*

- **#8** — "Decisions blocked on me" is the right exec pain, but "2 weeks of calendar + Slack" is fuzzy and the output is vague. → *"Scan my calendar and #ai-events-planning from the last 14 days; produce a numbered list of open decisions waiting on me, each with the originating thread link and a draft reply I can send or edit."*

- **#17** — "Weekly digest of intake forms with triage prep" is good, but community-health intake is precisely the data you should NOT hand to an outside agent casually. Reframe as local-only. → *"Each Monday, pull this week's intake Form entries into a local file, draft a triage-prep brief per case (severity tag, prior-context check against local case log, suggested liaison), for human review before anything leaves the machine."* Flag sensitivity explicitly in the handout.

- **#23** — "Portfolio balance report with charts" is cute but a human analyst already produces this. Sharpen to the slow part. → *"Pull LTFF grants from last 18 months from Airtable, tag each with cause area + grantee type using grant descriptions, produce a balance table vs. the strategy doc's target mix and flag the 5 largest drifts."*

- **#32** — "Draft intro in Toby's voice" is a fun demo but style mimicry is weak and easily slop. Reframe to the shortlisting work. → *"Last 7 days of EA Forum posts via API, cluster by theme, produce a shortlist of 10 discussion-worthy posts with a one-sentence case each; I'll write the intro."*

- **#33** — Right idea, but "owe-list with draft replies for top 15" is too ambitious as a first demo and draft-reply quality will be mid. → *"Last 10 days of Gmail + Asana + Calendar → prioritized list of the 15 threads where someone's waiting on me, with the ask summarized in one line and the original thread link. Drafts optional, only for the top 3."*

- **#38** — Good scope but "Google Alerts folder + Twitter exports + journalist emails" smells like infrastructure that may not actually exist in one place. Pin to what does. → *"Read this quarter's journalist emails in the media-relations Gmail label and local ~/media-hits/, produce a tracker with outlet, sentiment, relationship status, and flag 10 to proactively reply to."*

---

## REJECT

- **#4** — Personalized rejection emails at volume is exactly where LLM slop becomes externally visible and damages reputation. Sensitive-by-proxy.
- **#6** — Schedule conflict audit is a script-a-human-already-wrote problem; 50-line Python file against Airtable export beats an agent, and timezones are where LLMs make subtle errors.
- **#7** — Invoice-vs-budget variance is better as Sheets formula + pivot; redundant with #31.
- **#9** — Nice but marginal; tiered-nudge emails save maybe 30 minutes — mail-merge, not agent task.
- **#10** — 90 proposals is low volume for a multi-step ranking pipeline; human reads them faster than specifying the agent. Annual, not recurring.
- **#11** — Assumes Airtable activity data + check-in notes are structured enough to cross-ref. Usually they aren't; becomes "help me clean the data" not the advertised task.
- **#12** — Sub-2h payoff; one-afternoon FAQ draft, not a recurring workflow.
- **#13** — Redundant with #3 (thematic clustering of transcripts/feedback), and #3 is cleaner.
- **#14** — Pure data-reconciliation script. A vlookup solves this.
- **#15** — Wiki audit is once-a-year cleanup; not worth learning an agent workflow for.
- **#16** — Aggregate patterns from community-health notes is the single most sensitive dataset on the list. Don't model this for a non-technical audience; failure mode is a leak.
- **#18** — "Unfulfilled commitments from calendar + email" sounds powerful but commitments are rarely stated in calendar invites; low precision, high review cost.
- **#19** — Predictive analysis across 3 cohorts with n<100 is statistically uninformative; agent will confidently find noise.
- **#20** — Gap analysis of email topics vs. handbook is genuine but small (1-2h), overlaps with #12.
- **#21** — Xero↔Salesforce reconciliation is a scripted integration job; financial-correction memos shouldn't be auto-drafted.
- **#25** — Scheduling conflicts is classic "script already exists"; timezone errors from LLMs will hurt.
- **#26** — 5 reference-check emails is under an hour of human time.
- **#27** — Salesforce data hygiene is an admin job with dedupe tools built-in.
- **#28** — Payroll reconciliation touches sensitive comp data and is script-territory; not demo-safe.
- **#30** — Onboarding packet is 90-minute task done once per hire; marginal.
- **#36** — Sentiment + topic analysis YoY is a real analysis project, not a delegable task — the value is the researcher's judgment.
- **#37** — Very narrow to Forum eng team, and GitHub + Figma audit is better done by GitHub-native tools.
- **#40** — "Score copy against brand voice" is exactly what LLMs are worst at (subjective style at scale).
- **#41** — Weekly diff of moderation log CSV is 15 lines of pandas.

---

## Patterns

The ideas that survived share three traits: (1) real local-file volume (15+ PDFs, transcripts, or a rubric file the agent needs to read), (2) a genuine per-item human task being repeated dozens of times, and (3) an output the human was going to review anyway — so LLM error is caught, not shipped.

The ideas that failed mostly fell into two buckets: reconciliation/audit tasks that are actually scripted-integration work where an agent is a worse tool than a 20-line Python file, and "generate personalized outputs at scale" tasks (rejection emails, voice-mimicked intros, brand-voice scoring) where the failure mode is slop going external.

Several ideas quietly assume infrastructure (clean Airtable fields, structured PDF folders, pre-existing Gmail labels) that a non-technical workshop audience almost certainly doesn't have. Those should either be cut or reframed so Step 1 is "set up the folder/label."

The community-health and finance-reconciliation clusters are systematically the wrong demos for this audience: data is too sensitive and consequences of quiet errors are too high for a first encounter with agent workflows.
