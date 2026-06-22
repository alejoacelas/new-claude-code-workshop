# Adversarial review of the 24 exploratory tasks

Reviewer brief: the new filter is that tasks should be **underspecified by design** — the analytical approach or output shape emerges from the conversation. Watch for: LLM slop from small-n, hallucinated patterns, confident essays about "feels off" with no ground truth, sensitive-data risks, or disguised-mechanical tasks.

---

## KEEP (strongest)

- **B1** — Custom BOTEC for LTFF interpretability-benchmark grant where value routes through lab adoption. Grant is concrete, theory-of-change genuinely non-obvious, and the job (force a specific causal chain) has ground truth the evaluator can push back on.
- **B3** — EAG São Paulo counterfactual separating existing-EA connections vs new entrants vs ecosystem seeding. The three-bucket structure is already a real reframe; agent helps populate and stress-test, human retains judgment.
- **B5** — CEA in-house mid-career program vs 80k/Successif counterfactual-displacement model. A real strategic question with clear alternatives; counterfactual framing forces specificity.
- **B7** — 8→6 week Intro EA cohort distributional-shift model. "Point estimates hide the tradeoff" is exactly the kind of BOTEC reframe agents are good at, grounded in exit-survey data.
- **T2** — Intro fellowship curriculum has wrong *shape* not content. Narrow, real artifacts (exit surveys + facilitator debriefs), explicit success condition (one-paragraph thesis).
- **T4** — New fund scoping with past launch memos + underperformer post-mortem. Grounded in specific internal docs, produces a decision memo the human must defend.
- **T6** — Annual planning, stale theory of change, produces 3-5 sentences human actually believes. Success condition is the right forcing function.
- **T7** — From-scratch EAG redesign, escaping "EAG-with-tweaks". Specific failure mode named, specific artifacts (2019 design doc + years of feedback).
- **H4** — EA Funds grant milestone drift. Has ground truth (stated vs reported milestones are both written down), pattern is falsifiable, directly actionable.
- **H7** — Whether Intro EA and AISF do different things for different applicants. Two programs with real application + outcome data; specific enough hypothesis to test.

---

## TRANSFORM

- **H2** — *What's wrong:* "axes we haven't pre-specified" across survey rounds is exactly the setup where an LLM invents plausible-sounding axes and the human nods along. No ground truth.
  *Rewrite:* "I have a specific worry that EA Survey free-text 'what does EA mean to you' answers have shifted toward more hedged / institutional / less cause-prioritization-flavored language since 2022. Read the free-text responses across the last 4 rounds. First tell me whether my specific hunch holds or doesn't (with sample quotes). Then, separately, flag at most two other shifts you noticed — but mark them as exploratory and tell me what would falsify them."

- **H5** — *What's wrong:* "non-obvious signal" with n of probably <50 strong/fizzling groups is a hallucination factory.
  *Rewrite:* "Pull the last 3 years of university group data. I'll name 4-5 pairs of groups that look similar at end of year 1 but diverged in year 2. For each pair, read what's available (organizer applications, retro docs, Slack if accessible) and tell me the *single most specific thing* you can find that differs between the strong and the fizzling one. I don't want a general theory — I want 4-5 concrete observations I can check against my own knowledge of these groups."

- **H6** — *What's wrong:* "recurring concerns we haven't named" across 6-12 months of transcripts is a canonical LLM-slop setup.
  *Rewrite:* "I'll give you three framings I *have* named internally (e.g. 'grantees feel squeezed on reporting', 'organizers worry about AI-cause monoculture', 'midcareers confused about fit'). For each transcript, tag whether it touches one of these and how. Separately, surface the 5 transcript excerpts that *don't* fit any of my three framings and seem to be gesturing at something else — quote them verbatim, don't theorize. I'll do the pattern-finding on those 5."

- **B2** — *What's wrong:* "Taxonomy inferred from past grants" in one pass produces a taxonomy that sounds right but isn't load-bearing. Reusable skill on a bad taxonomy is worse than no skill.
  *Rewrite:* "Step 1 only, this session: read the last ~40 AWF grant writeups. Propose 3-5 intervention-type buckets with the 2-3 grants that most clearly exemplify each, plus a 'doesn't fit' pile. I want to argue with the taxonomy before we build any BOTEC scaffold on top of it. Don't produce the skill yet."

- **T1** — *What's wrong:* Lot of surface area for the agent to wander; risk of confirming whatever worry the human walked in with.
  *Rewrite:* "Before you read anything, ask me to write down in 3 sentences what I think is wrong with how we frame EAG admissions. Save that. Then read admissions docs, rejection templates, and the 5 most-upvoted Forum critiques from the last 18 months. Come back with: (a) which parts of my 3 sentences the evidence supports, (b) which parts it contradicts, (c) what the critics are actually saying that my framing doesn't capture. I want the disagreement surfaced, not smoothed over."

- **T8** — *What's wrong:* High-signal but high-risk (surfacing internal disagreement in a written artifact).
  *Rewrite:* "Pick the 3 most significant pieces of public criticism CEA has responded to in the last 2 years. For each, I want a two-column comparison: what the public response said vs what the internal Slack/doc workshopping shows we actually believed or debated. Output stays local, no written summary — just the side-by-side quotes. I'll read them and form my own view. Do not generalize across the three cases."

---

## REJECT

- **H1** — "Well-regarded" definition chosen by the agent; too many researcher degrees of freedom. Better done by a human with a specific hypothesis.
- **H3** — "Value per attendee" across EAG/EAGx with no predefined unit is a recipe for comparing apples to oranges convincingly. Small-n across events, noise dominates.
- **H8** — Salesforce "quiet attrition" signature with undefined early-warning pattern is a textbook small-n pattern-hallucination setup; donor data is also sensitive.
- **B4** — Cambridge EV ambiguity is mostly "I don't have numbers yet" not "I don't know the shape" — mechanical once the human lists inputs for 30 min.
- **B6** — Comms BOTEC across 4 campaign types in one skill; too many moving parts. Each type deserves its own session.
- **B8** — Grant-BOTEC archetype taxonomy across *all* EA Funds in one pass is B2's failure mode scaled up 4x. Do one fund first.
- **T3** — "Comms voice drift" is the subjective-pattern-matching failure mode; "feels off" has no falsifier.
- **T5** — Community Health cases across private notes carries real confidentiality risk; structure still ends in agent validating a pre-formed view on sensitive data. Human should step back for 2 hours here.

---

## Patterns

The exploratory tasks that land share three features:
1. A **concrete artifact** the agent has to read (a specific grant, a 2019 design doc, a pair of programs).
2. A **pre-committed position from the human** that the agent can confirm or contradict.
3. An **output shape with a forcing function** (decision memo, 3-5 sentences you'll actually defend, side-by-side quotes, named pairs).

The tasks that fail share a different pattern: they ask the agent to *discover* a taxonomy, pattern, or axis from unstructured data in a single pass, with no ground truth and no falsifier — the exact regime where LLMs produce confident slop humans rubber-stamp.

BOTEC co-design works when the theory-of-change is **weird and specific** (B1, B3, B5, B7); it fails when it's "build a reusable skill" before any single instance has been validated (B2, B6, B8).

Thought-companion tasks work when the human has a **half-formed opinion** the agent can stress-test against artifacts (T2, T4, T6, T7); they fail when the starting point is a vague aesthetic feeling (T3) or the data is too sensitive to cross-reference safely (T5, T8 unmitigated).

**The single strongest filter: can the human write down their prior before the agent starts? If yes, the agent has something to push against. If no, you're paying the ambiguity tax to get an essay back.**
