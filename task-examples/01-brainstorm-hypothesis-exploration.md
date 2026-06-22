# Brainstorm — hypothesis-driven data exploration tasks

Flavor: start with a hunch or suspicion, agent proposes how to operationalize it, you iterate, the first cut of analysis reshapes the question. The output shape is NOT pre-specified.

---

**H1.** I have a hunch that something's shifted in who's posting on the Forum — in the last several months it feels like we're getting more posts from people who are already well-regarded in the community, and those posts seem to be driving disproportionately more comment activity than they used to. Pull from the Forum API and help me figure out whether this is real, what "well-regarded" should even mean operationally, and if it is real, whether the effect is about who's posting or about how everyone else is responding.
*Roles*: Forum team, Community Strategy, Comms
*Why this isn't rote*: agent has to propose a working definition of "well-regarded" (karma threshold? prior post count? org affiliation? external profile?), pick a baseline window, and decide whether to measure shift in authorship, in engagement conditional on authorship, or both.

**H2.** Look at the last three rounds of the EA Survey together and help me understand whether the *shape* of how people describe their engagement with EA has changed — not the multi-choice engagement ladder, but the free-text "what does EA mean to you / how has your involvement changed" answers. I suspect the vocabulary has shifted but I don't know in what direction. Start somewhere and show me what you find.
*Roles*: Research, CEO office, Community Strategy
*Why this isn't rote*: no pre-set dimension to measure. Agent has to propose cuts (topic clusters? sentiment? reference to specific cause areas? length and hedging?) and iterate based on the residuals.

**H3.** Across all EAG + EAGx post-event feedback we have on file, I want to understand whether the "value per attendee" story is actually consistent across event types and regions, or whether we've been averaging over real differences. I don't know what the right unit of comparison is. Help me figure out where the interesting variance lives.
*Roles*: Events team, CEO office, Ops
*Why this isn't rote*: agent has to propose what "value" even means from the free-text, decide whether to segment by event size, region, attendee seniority, or first-time vs returning, and surface which cut actually explains variance.

**H4.** Pull the EA Funds grantee reports and milestone updates from the Airtable for the last two years. I have a vague worry that there's a pattern in *which kinds of grants quietly underperform their own stated milestones* — not outright failures, but a drift between what people said they'd do and what they report doing six months later. Help me see if that pattern exists and what shape it takes.
*Roles*: EA Funds grantmakers, Program evaluation
*Why this isn't rote*: "underperform" isn't defined — agent has to propose how to compare stated vs reported milestones (semantic drift? scope reduction? timeline slippage?), decide the unit, and likely discover the interesting pattern is different from the one the human suspected.

**H5.** Across the university-group tracking data, I want to understand what actually predicts a group having a strong second year versus fizzling. We have application data, first-year activity logs, and outcome data across several cohorts. I don't want a regression table — I want you to poke at it and tell me what the non-obvious signal is, if there is one.
*Roles*: Groups team, University Groups program
*Why this isn't rote*: human has explicitly declined to pre-specify the model. The real finding is likely in an interaction or a subgroup, not a main effect.

**H6.** Go through the organizer and grantee call transcripts from the last 6-12 months and help me figure out whether there are recurring concerns or framings that we're hearing across multiple conversations but haven't named internally yet. I'm not looking for a sentiment score — I'm looking for "huh, five different people said a version of this thing and we didn't notice."
*Roles*: CEO office, Community Strategy, Programs leads
*Why this isn't rote*: no target theme. Output is shaped entirely by the back-and-forth as the human reacts to candidate clusters.

**H7.** Take the Intro to EA and AISF cohort data — applications, completion rates, post-program feedback — and help me understand whether the programs are actually doing different things for different kinds of applicants, or whether we're running one program under two names. I suspect there's meaningful divergence but I don't know on what axis.
*Roles*: Programs team, AISF team, Intro team
*Why this isn't rote*: interesting finding is likely that the programs diverge on an axis the human wasn't tracking.

**H8.** Using the Salesforce donor CRM, I want to understand the "quiet attrition" question: donors who haven't formally lapsed but whose engagement pattern has changed in a way that probably predicts lapse. I don't have a definition of "engagement pattern changed" and I don't want to invent one in a vacuum — look at the data and propose what the early-warning signature actually looks like.
*Roles*: Development, CEO office
*Why this isn't rote*: agent has to look at lapsed donors retroactively, propose candidate signatures, validate which precede lapse vs co-occur, then find currently-active donors matching the signature.
