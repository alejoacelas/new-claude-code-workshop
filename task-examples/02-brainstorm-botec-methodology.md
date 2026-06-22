# Brainstorm — BOTEC / methodology co-design tasks

Flavor: the core work is figuring out *what calculation to do* for this specific case. The framework has to be built fresh because the causal chain is case-dependent. Agent proposes a scaffold, you push back, iterate until the structure captures the actual mechanism.

---

**B1.** I'm reviewing an LTFF application from a researcher proposing to spend 9 months building an interpretability evaluation benchmark. I don't want to apply our generic "research output" heuristic — the value here routes through whether other labs adopt the benchmark, not through the paper itself. Read the proposal in `~/ea-funds/ltff/applications/2026-Q2/app-0412-interp-bench.md`, figure out what the actual causal chain from grant to impact looks like, and propose a BOTEC structure that captures the adoption-dependent nature of the value. Start by telling me what you think the load-bearing uncertainties are before writing any numbers.
*Roles*: EA Funds (LTFF) grant evaluator, Fund manager
*Why this isn't rote*: Value flows through downstream adoption, not direct outputs — needs a multi-stage conditional structure (build quality → adoption → counterfactual lab behavior change), not a linear hours-to-impact formula.

**B2.** Across the Animal Welfare Fund I keep rebuilding impact estimates from scratch for each grant, and the shape of the estimate depends heavily on whether it's a corporate campaign, movement-building, welfare science research, or an advocacy org's general operating support. Look through the last ~15 funded grants in `~/ea-funds/awf/grants-2025/` and help me design a BOTEC skill that branches on grant type — each branch with its own parameter set and sensitivity structure. Iterate on the typology with me first (what are the actual clusters?), then co-design the per-type templates. End artifact should be a reusable skill.
*Roles*: EA Funds (AWF) fund manager, Grants operations
*Why this isn't rote*: The "formula" is actually a taxonomy plus a family of formulas — agent has to discover the natural clusters in grant history before any calculation is well-defined.

**B3.** We're debating whether to add an EAG-scale event in São Paulo next year. I don't want a generic conference ROI model — the case for a Latin America event routes through community-building effects that don't show up in connection-counts the way they do for established hubs. Pull the post-event survey data from our last three EAGs in `~/events/eag/post-event-surveys/` and our community-growth tracking, and help me build an estimate where the structure explicitly separates "marginal connections for existing EAs" from "new entrants to the pipeline" from "long-tail regional ecosystem effects." Push back on me if I try to reuse the standard EAG impact model.
*Roles*: Events team lead, Strategy team
*Why this isn't rote*: The value mechanism in a new region (ecosystem seeding) is qualitatively different from marginal-EAG-in-established-hub (connection density) — parameters and even units change.

**B4.** Cambridge EA is asking for a significantly larger budget next year to run a more intensive fellowship model. I want to figure out whether that's a good bet specifically for them — not using our general group-funding heuristic, which averages over very different situations. Look at their organizer reports in `~/groups/uni/cambridge/2025-reports/` and the historical pipeline data for their alumni, and help me structure an estimate that captures what's idiosyncratic about their situation (strong existing alumni network, saturated recruitment pool, specific organizer strengths). Land on 3-5 parameters that actually move the decision, not 20 that average out.
*Roles*: Groups team program officer, University Groups lead
*Why this isn't rote*: The right model for a saturated high-quality group (deepen vs. scale) is different from the model for an early-stage group, even though both live under "fund a university group."

**B5.** Strategy is considering whether to spin up an in-house program for mid-career professional transitions into high-impact roles. The standard "people moved to impactful jobs × value per placement" model doesn't fit because our counterfactual isn't "nothing" — it's "80,000 Hours and Successif continue doing their thing." Read the proposal doc at `~/strategy/program-proposals/mid-career-2026.md` and help me build an estimate whose structure foregrounds the counterfactual-substitution question. Make it easy to stress-test the "what does CEA add that the ecosystem doesn't" claim.
*Roles*: Strategy team, CEO/leadership
*Why this isn't rote*: The core uncertainty is a counterfactual-displacement question, which needs a model structure that prices substitutability explicitly rather than treating outputs as net-new.

**B6.** Comms is running an increasing number of distinct campaign types — op-ed pushes, podcast tours, launch-moment coordinated pushes, evergreen SEO work — and I've been ballparking impact inconsistently across them. Review the campaign retros in `~/comms/campaigns/2024-2025/retros/` and help me build a BOTEC skill that takes campaign type as input and produces the appropriate scaffold: different attribution windows, different conversion funnels, different meaningful units (audience-weighted reach vs. decision-maker reach vs. searchability). Propose the taxonomy first, then we fill in one branch together before you generalize.
*Roles*: Marketing/Comms team lead, Strategy
*Why this isn't rote*: The unit of impact itself changes across campaign types (reach vs. depth vs. durability).

**B7.** We're considering moving Intro EA from 8-week cohorts to a 6-week + optional deepening module format. The "expected additional engaged EAs per cohort" frame is too coarse — the real question is how the change shifts the distribution of outcomes. Look at the outcomes data in `~/courses/intro-ea/cohort-outcomes-2024-2025.csv` and the facilitator debriefs, and help me build a model of the change that tracks distributional shifts, not just means. Iterate on what "outcome bucket" categorization actually predicts long-term engagement before we commit.
*Roles*: Courses team lead, Programs analyst
*Why this isn't rote*: The decision hinges on a distributional tradeoff (breadth vs. depth), so a point-estimate expected-value model hides the thing you're choosing between.

**B8.** Across EA Funds I keep redoing the same kind of reasoning — "this grant works via mechanism M, so the key parameters are P1...Pk with these sensitivities" — but I'm inconsistent across grants and across fund managers. Go through my last 20 grant writeups in `~/ea-funds/writeups/2024-2025/`, extract the implicit theory-of-change archetypes I'm actually using (field-building, direct research, talent pipeline, infrastructure, advocacy, etc.), and help me build a BOTEC skill that, given a grant description, proposes the right archetype(s) and the corresponding scaffold. Iterate: you propose the archetype set, I push back, we refine. End state is a reusable skill I can invoke when reviewing any new grant.
*Roles*: EA Funds fund manager, Grants operations lead
*Why this isn't rote*: The skill's value is in the archetype taxonomy, which has to be inferred from actual grant history.
