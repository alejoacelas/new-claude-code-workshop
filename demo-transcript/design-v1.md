# Parametric biorisk + KYC cost model — first-draft design

This is a first-draft design doc for the estimation pipeline. It inherits the
ALORED model from Righetti (2025) as the spine, opens up two of its compartments
(A and O) to plug in KYC/KOC measures, and produces a mirror-image estimate of
legitimate customer cost from the same style of decomposition. The goal is to
answer: **under measure portfolio M, what are the marginal lone-wolf deaths
prevented per year, and what is the marginal screening cost per order?**

Nothing in here is final. Open questions are flagged inline with ⚠ and
consolidated at the bottom.


## 1. Core model

Two outputs, one equation each, both indexed by a measure portfolio `M`.

**Risk side**
```
deaths(M) = [ Σ A(c,r) · σ(s | c,r) · P_persevere( effort(M, c, r, s) )
                                   · (1 − interdict(M, c, r, s)) ] · L · O_other · R · E · D

                           summed over c ∈ cohorts, r ∈ regions, s ∈ {typical, sophisticated}
```

**Cost side**
```
cost_per_order(M) = Σ f(p, r) · Σ step_cost(M, step, p, r)

                  summed over p ∈ customer profile groups, r ∈ regions, step ∈ KYC steps
```

Indices:

| Symbol | Meaning | Source |
|---|---|---|
| `c` | attacker cohort ∈ {WLB PhD, STEM BSc, Other} | biorisk §2.2 |
| `r` | region (⚠ which cut — see Q3) | new |
| `s` | sophistication bin ∈ {typical, sophisticated} | new, binary |
| `p` | legitimate customer profile group | new, mirrored from tool-eval stage 4 |
| `M` | measure portfolio (bundle of KYC/KOC measures) | new |

The `effort(M, c, r, s) → P_persevere` composition is the deterrence mechanism
(design decision 2): a measure portfolio raises effort-months required; biorisk's
perseverance decay curve handles dropout; `interdict(·)` multiplies what's left.
Attacker sophistication stories from `cliver/wg/short/` serve as **calibration
anchors** for `effort(·)` and `interdict(·)`, not as first-class parameters.


## 2. Parameter inventory

Rows marked **frozen** copy biorisk directly. Rows marked **new** are the work
of this pipeline.

| Parameter | Description | Shape | Status | Evidence anchor |
|---|---|---|---|---|
| `A(c, r)` | Attacker pool size | 3 cohorts × N regions | **new** (from biorisk A, regional decomp) | biorisk Table 3.2.1; UNESCO R&D; World Inequality |
| `σ(s \| c, r)` | P(sophisticated \| cohort, region) | 3 × N × 2 → 1 free param per (c, r) | **new** | Claude Max / GPT Pro subscriber counts; CTF participation; infosec headcount |
| `P_persevere(t)` | Fraction willing to spend ≥ t months | function, monotone decreasing | **frozen** | biorisk §3.2.2 Table 3.2.2a |
| `effort(M, c, r, s)` | Effort-months added by M to obtain a successful order | scalar per cell | **new** | tool-eval stage 6 workflow simulation; cliver short/ stories |
| `interdict(M, c, r, s)` | P(detected & interdicted during attempt) | scalar per cell | **new** | cliver/wg/measures/ flag mechanics; provider self-reports |
| `L` | Lab success given effort | scalar | **frozen** | biorisk §3.2.3 |
| `O_other` | Operational success excl. synthesis screening | scalar | **new** (back-solved) | biorisk O, biocalc; flag as load-bearing |
| `O_synthesis` | Prob. of obtaining sequence — **folded into the A-reduction path above** | — | absorbed | — |
| `R` | Radicalization rate | scalar | **frozen** | biorisk §3.2.5 |
| `E` | Escalation to epidemic | scalar | **frozen** | biorisk §3.2.6 |
| `D` | Expected deaths given epidemic | distribution | **frozen** | biorisk §3.2.7 |
| `f(p, r)` | Fraction of global orders from profile p in region r | matrix | **new** | Twist / IDT / GenScript 10-Ks; Mordor / Precedence / Grand View |
| `step_cost(M, step, p, r)` | API + LLM + human cost per order | per cell | **new** | tool-eval stage 3 test data; stage 6 tier assignments |
| `q(M)` | Fraction of attacker attempts routed to a screening-compliant provider | scalar per M | **new, critical** | IGSC member share by region; provider market share |

Note on `q(M)`: if IGSC-member-only adoption leaves a non-screening fallback
open, the attacker's path through `M` is a mixture. `q` decouples **adoption**
from **efficacy**. It's the cleanest way to express the "attacker goes to
non-member provider" failure mode without hard-coding attack paths.

### Dependencies between parameters (explicit independence assumptions)

We keep the model simple by treating the following as independent. Each is a
modelling choice, not a claim about the world. Flagged for sensitivity tests.

- `σ(s | c, r)` independent of `A(c, r)` — sophistication rate doesn't shift
  cohort population sizes.
- `effort(M, ·)` and `interdict(M, ·)` are estimated **jointly per bundle M**,
  **not composed** from per-measure marginals. Captures your intuition about
  interaction effects on the attacker side. (Design decision 4.)
- `step_cost(M, ·)` on the legitimate side **is** composed from per-measure
  cell values — false flags on different measures don't amplify each other for
  legitimate customers.
- `P_persevere(·)` is cohort-invariant — we use one decay function, same as
  biorisk does initially.


## 3. Pipeline stages

Each stage outputs (a) a directory of YAML parameter files and (b) one markdown
summary table. Stages are numbered so `N+1` depends on `≤ N`.

| # | Stage | Output | Effort |
|---|---|---|---|
| 0 | **Scope, glossary, YAML schema, bundle catalog** | `00-scope.md`, `00-bundles.yaml`, schema spec | Light |
| 1 | **Baseline ALORED (biorisk replication)** | `01-baseline/*.yaml` + summary. Faithful port of biorisk numbers, in our schema. | Medium |
| 2 | **O decomposition** | `02-o-decomp.yaml`: back-solved `O_other`, implied `O_synthesis_baseline`. | Light |
| 3 | **Attacker extension** — regional split, sophistication share | `03-attackers/*.yaml`: `A(c,r)`, `σ(s\|c,r)` | Medium |
| 4 | **Legitimate customer mix** | `04-customers/*.yaml`: `f(p, r)` | Medium |
| 5 | **Measure catalog + per-step costs** | `05-measures/*.yaml`: catalog, per-measure flag rates, time tiers, API costs (from tool-eval) | Light (mostly import) |
| 6 | **Bundle effort + interdiction** | `06-bundles/*.yaml`: one file per bundle M, with `effort(M,c,r,s)`, `interdict(M,c,r,s)`, `q(M)`, justification drawing on cliver stories | Heavy |
| 7 | **Integration + results** | `07-results/`: bundle comparison table, marginal-measure table, sensitivity grids | Medium |
| 8 | **Highlights + exec summary** | `08-highlights.md`: single top-level table à la biorisk Table ES | Light |

Stages 3 and 4 are parallel. Stage 6 is the analytical heart — that's where
attacker stories earn their keep.


## 4. Measure bundles (catalog)

Eight bundles, ordered roughly by stringency. Adoption scope matters as much as
content, so each bundle is (measure content) × (adoption scope). Reader picks
pairwise comparisons.

| ID | Content | Adoption | Purpose |
|---|---|---|---|
| `B0` | None | — | Counterfactual floor |
| `B1` | IGSC harmonized screening (sequence + basic customer attestation) | IGSC members only (~status quo) | Current world |
| `B2` | IGSC harmonized | Global | Effect of universal adoption of existing floor |
| `B3` | Strengthened IGSC (sequence + verified affiliation + address-to-institution) | IGSC members only | Reform without new adopters |
| `B4` | Strengthened IGSC | Global | Reform with universal adoption |
| `B5` | B4 + tool-eval's 5 CSSWG steps (address, payment, email, residential, PO box) | Global | Realistic near-term target |
| `B6` | B5 + IAL2 per-order + vouching with enforced independence + biosafety review for SOC | Global | Stringent |
| `B7` | B5 but as a single-measure-delta battery | — | For the "marginal measure m on top of B5" policy view |

`B1` vs `B2` isolates the adoption-coverage question — does universal adoption
matter even without stronger measures? `B3` vs `B4` isolates the same question
for strengthened measures. `B5` → `B6` isolates the marginal value of
per-order identity + vouching + biosafety.


## 5. Open questions (not resolved; flag in Stage 0, delegate later)

**Q1. How exactly attacker stories plug into `effort(M, ·)` and `interdict(M, ·)`.**
Proposal: for each bundle M, pick 2-4 of the cliver short/ stories that fit
bundle M best (e.g., `entity-buildup` and `lab-manager-voucher` for B5) and
extract effort-month and interdiction estimates from them as anchor points.
The stories are calibration, not a taxonomy. We'd need a crisp method doc —
how we go from a narrative to an effort-months number with a CI — before
stage 6 is runnable. ⚠

**Q2. Bundle interaction effects: is there a simpler abstraction we're missing?**
Current plan estimates `effort(M, ·)` per bundle holistically. You flagged
this feels vague. Candidates for an underlying abstraction:

- **Single scalar "coverage":** each bundle reduces to one number = fraction
  of attacker paths blocked. Collapses too much info; probably wrong.
- **Two-factor:** bundle adds (a) `identity commitment required` — how much of
  the attacker's real identity ends up in records; (b) `story verification
  depth` — how hard it is to fabricate a coherent research narrative. Most
  bundles are combinations of these two. Might give us two latent dimensions
  instead of per-bundle estimates. Attractive but speculative.
- **Per-bundle estimation (current default):** honest but parameter-hungry.

I'd want to spend an hour with the cliver short/ files specifically looking for
this latent structure before committing.  ⚠

**Q3. Splitting dimension: region vs org type vs size.**
You're right that region might not be the sharpest cut. Options:

- **Region only** (3 bins): NA / EU+UK+AU+JP+KR+SG+IL / RoW. Aligns with API
  coverage (ROR, GLEIF).
- **Org type only** (3 bins): academic / industry / community-bio-and-other.
  Aligns with biorisk cohorts roughly (academic ≈ WLB PhD; industry ≈ also
  PhD-heavy; community-bio ≈ Other).
- **Region × org type** (9 bins): probably too many.
- **Dominant-factor approach:** use region for customer side (because APIs
  differ by region), org type for attacker side (because the sophistication
  prior differs), and cross only at the integration step.

I lean toward the dominant-factor approach. It halves the parameter count vs.
the cross product and tracks what each side actually varies on. But I want to
validate it against 3-4 concrete measures before committing. ⚠

**Q4. Provider choice / min-cost path.**
Partially resolved via `q(M)`: fraction of attacker attempts routed to a
screening-compliant provider under bundle M. But `q` hides a lot:

- Does a sophisticated attacker route differently from a typical one? (Yes —
  they'll find the non-screening provider. So `q(M, s)` not `q(M)`.)
- Is there a capacity constraint? (Some sequences might only be orderable
  from screening-compliant providers.)
- Does the effort-months cost to switch providers enter `effort(M)` or `q(M)`?

Default: `q(M, s)` with explicit per-sophistication values; switching cost
folded into `effort`. Flag as one of the more load-bearing assumptions.  ⚠

**Q5. What sophistication proxies to use.**
You suggested Claude Max / GPT Pro subscriber counts as AI-power-user proxy,
infosec hobbyists / CTF participation as cyber proxy. Agreed. Stage 3 needs
a short search for anchor numbers — I'd expect 3-5 proxies averaged with
ranges.  ⚠


## 6. File layout

```
pipeline/
  00-scope.md                      # stage 0
  00-bundles.yaml
  00-schema.md                     # YAML schema for a parameter
  01-baseline/
    A.yaml                         # biorisk A replication
    perseverance.yaml
    L.yaml
    O.yaml
    R.yaml
    E.yaml
    D.yaml
    summary.md
  02-o-decomp.yaml
  03-attackers/
    A-regional.yaml
    sophistication-share.yaml
    summary.md
  04-customers/
    f.yaml
    summary.md
  05-measures/
    {measure-slug}.yaml
    summary.md
  06-bundles/
    B0.yaml ... B6.yaml
    anchor-stories.md              # which cliver stories we used where
    summary.md
  07-results/
    bundle-comparison.md
    marginal-measures.md
    sensitivity.md
  08-highlights.md                 # exec summary table
tools/
  compute.py                       # reads YAML, produces result tables
  schema.py                        # validates parameter YAMLs
```

### Parameter YAML schema (draft)

```yaml
name: A_wlb_phd_global
description: Global population of wet-lab biology PhDs with ≥$10K disposable.
type: count | rate | distribution | function
value:
  central: 150000
  ci_low: 40000
  ci_high: 400000
  distribution: lognormal
estimation:
  method: "US anchor × global scaling factor"
  primary_source: "Righetti (2025) Table 3.2.1"
  derivation: |
    US PhDs/yr (NSF 2022) × cohorts_today × wealth_filter × global_scale
    = 2.6K × 16 × 0.6 × 3.5 × 0.85
corrections:
  - "Adjust for US share of high-income people (World Inequality 2022): 3X"
  - "Cross-check with private biosecurity firm estimate (biorisk §2.2)"
dependencies: []  # other parameters this derives from
notes: |
  Carried verbatim from biorisk. Sub-parameter breakdown in A-regional.yaml.
```


## 7. Proposed immediate next steps

1. You eyeball this doc, correct the framing / kill pieces you don't like.
2. If the shape is right, resolve Q1–Q3 with a short discussion (Q4–Q5 can
   default to my proposals and be revisited in-stage).
3. Draft stage 0 in full — bundles catalog, YAML schema formalised, scope
   boundary crisp. That becomes the first concrete deliverable.
4. Parallel-delegate stages 1 (biorisk replication) and 5 (tool-eval import)
   to sub-agents since both are mechanical imports.
5. Stage 6 (bundle effort + interdiction) is the analytical work and probably
   lives with us, not a sub-agent.
