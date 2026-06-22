# Parametric biorisk + KYC cost model — design

Inherits the ALORED model from Righetti (2025) as the spine, opens up two of
its compartments (A and O) to plug in KYC/KOC measures, and produces a
mirror-image estimate of legitimate customer cost from the same style of
decomposition. The goal is to answer: **under measure portfolio M, what are
the marginal lone-wolf deaths prevented per year, and what is the marginal
screening cost per order?**

Open questions are flagged inline with ⚠ and consolidated at the bottom.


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
  **not composed** from per-measure marginals. Captures the intuition about
  interaction effects on the attacker side. (Design decision 4.)
- `step_cost(M, ·)` on the legitimate side **is** composed from per-measure
  cell values — false flags on different measures don't amplify each other for
  legitimate customers.
- `P_persevere(·)` is cohort-invariant — we use one decay function, same as
  biorisk does initially.


## 3. Measure bundles (catalog)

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


## 4. Methodology conventions

Inherited from Righetti (2025) — see `notes/methodology-reference.md` for the
full distillation. Every parameter folder is expected to follow these.

**M1. Multiplicative decomposition with meaningful intermediates.**
`A × L × O_other` (actors who could engineer a virus), `A × L × O_other × R × E`
(annual epidemic likelihood), and `A × L × O_other × R × E × D` (ex-ante deaths)
are each reported in every result table. The reader should see which stage
drives the final number.

**M2. Multi-method triangulation per parameter.**
Each numeric estimate is built from **≥3 independent methods** plus at least
one deliberately weak "sanity check" reference class. Each method is tagged
with its direction of bias: `↑` (likely overestimate / upper bound), `↓`
(likely underestimate / lower bound), `~` (neutral). The final number is an
explicit **holistic synthesis**, not a weighted average — the synthesis move
is a visible, justified step, not hidden.

**M3. Case-for / case-against tables precede every numeric estimate.**
Qualitative disagreement is structured into for/against columns, split by
dimension where useful (e.g. radicalization → three independent sub-dimensions).
No number appears without its qualitative frame stated first.

**M4. Source discipline — long list → short list.**
Stronger than biorisk here. For each parameter we first brainstorm a long list
of candidate sources / reference classes, then filter to the short list that
actually informs the estimate, with per-source reasoning for inclusion or
exclusion. This makes the source choice auditable.

**M5. 90% credible intervals on every number.**
Inputs, intermediates, outputs. Lognormal distributions by default; beta for
0–1-bounded parameters. Output CIs come from Monte Carlo (100K iterations
following biorisk), not analytical propagation.

**M6. Actor-type differentiation preserved end-to-end.**
Every risk-side parameter is estimated separately per cohort. Results tables
show per-cohort values plus the merged row, as biorisk Table 3.3.1 does.

**M7. Baseline vs. scenario side-by-side with changed cells highlighted.**
Every headline result is a pair (or tuple) of scenarios — here, measure
portfolios `B0` vs `Bk`. Parameters that changed across scenarios are
highlighted and every change is footnoted with its reasoning.

**M8. External validation is optional but pre-planned.**
Biorisk ran a 6-expert + 5-superforecaster panel. We should at least reserve
the interface for it: our YAML schema includes a `external_panel` field so
alternative estimates can be attached later. ⚠ Whether to actually run a
panel is Q7.

**M9. Shared interactive artifact.**
Biocalc was both the deliverable *and* the elicitation tool. We should target
a similar single artifact — a computation script plus a simple UI — as the
final deliverable, not just a PDF.


## 5. File structure — two options to choose between

Both options organise by **parameter** (one folder per row of §2 above). Every
folder has a `CLAUDE.md` orienting a new reader and the two standard files:
one with the final machine-readable estimate, one with the empirical
investigation. The options differ in how granular the investigation is.

Pick one; I'd mildly prefer **Option B** because it makes the source-selection
step (M4) its own visible artifact, which is the place you flagged wanting
more discipline than biorisk. Option A is simpler and reads more like the
biorisk paper end-to-end.

### Shared skeleton (both options)

```
biorisk-parametrized/
├── parameters/
│   ├── A/                        # Number of actors — one folder per parameter in §2
│   ├── sigma/
│   ├── effort/
│   ├── interdict/
│   ├── O_other/
│   ├── f/
│   ├── step_cost/
│   ├── q/
│   └── _frozen/                  # Parameters copied verbatim from biorisk
│       ├── CLAUDE.md             # Names what's frozen, why, and how to unfreeze
│       ├── L.yaml                # One file per frozen parameter
│       ├── R.yaml
│       ├── E.yaml
│       ├── D.yaml
│       └── P_persevere.yaml
├── bundles/
│   ├── CLAUDE.md                 # Bundle catalog, how bundles are composed
│   ├── B0.yaml … B7.yaml
│   └── measures/                 # Individual KYC/KOC measure specs
│       ├── CLAUDE.md
│       └── {measure-slug}.yaml
├── results/
│   ├── CLAUDE.md                 # Computation instructions; table recipes
│   ├── compute.py                # Reads all parameter YAMLs, runs Monte Carlo
│   ├── bundle-comparison.md      # Biorisk Table 3.3.x-style side-by-sides
│   ├── sensitivity.md            # Single- and two-parameter sweeps
│   └── exec-summary.md           # Top-level table in biorisk Table ES style
└── notes/
    ├── methodology-reference.md  # Distillation of biorisk methodology
    ├── lone-wolf-biorisk.md      # Source paper
    └── biorisk.cleaned.md
```

### Option A — Flat per-parameter folder (investigation in one file)

Each parameter folder:

```
parameters/A/
├── CLAUDE.md             # Orientation + interface spec
├── estimate.yaml         # Final value(s) with CI, distribution, per-cohort, per-region
├── investigation.md      # Full narrative: arguments → sources → methods → synthesis
└── sources/              # Optional: fetched source excerpts, per-citation
    └── {slug}.md
```

`investigation.md` mirrors the biorisk paper's narrative flow for one parameter
(Biorisk §2.X): qualitative case-for/against → long list of sources → short
list with reasoning → multi-method triangulation table → holistic synthesis
paragraph. All in one document, readable end-to-end.

**Pros:** one-file narrative per parameter, reads like biorisk. Fewer files
to jump between.
**Cons:** `investigation.md` grows long (1–3K words per parameter). Harder
for sub-agents to work on one phase in isolation. Source-selection reasoning
lives inside a bigger doc instead of its own artifact.

### Option B — Granular per-parameter folder (one file per methodology phase)

Each parameter folder:

```
parameters/A/
├── CLAUDE.md             # Orientation + interface spec
├── estimate.yaml         # Final value(s) with CI, distribution
├── 01-arguments.md       # Case-for / case-against tables (M3)
├── 02-sources.md         # Long list → short list with per-source reasoning (M4)
├── 03-methods.md         # Multi-method triangulation table, bias-tagged (M2)
├── 04-synthesis.md       # Holistic combination; why the final number (M2)
└── sources/              # Fetched source excerpts, referenced from 02-sources.md
    └── {slug}.md
```

**Pros:** standard-file names predictably tell you what you'll find. Easy for
sub-agents to work one phase at a time. Source-selection reasoning is its own
visible artifact — closer to what you asked for (M4 discipline stronger than
biorisk). Each phase can be reviewed independently before the next begins.
**Cons:** more files to navigate. Narrative is fragmented across four docs;
needs cross-linking. Slight risk of format drift between parameters.

### CLAUDE.md per parameter folder (shared across options)

Standard structure so a new reader or sub-agent can orient in ~60 seconds:

```markdown
# Parameter: A — Number of actors

## What this folder estimates
<One paragraph. What the parameter is, what it's a function of, what its units are.>

## Interface (what consumers read)
<Path to estimate.yaml and the schema keys. Example consumer snippet.>

## Dependencies
<Other parameter folders this depends on, with arrows. "None" for leaf params.>

## Navigation
<Files in reading order, with one-line description of each.>

## Status
<draft | estimated | externally-validated | frozen>
```

### `estimate.yaml` schema (shared across options)

```yaml
name: A
description: Number of actors who have relevant education and ≥ $10K disposable wealth.
units: count
shape: [cohort, region]

values:
  wlb_phd:
    na:   { central: 55000, ci_low: 15000, ci_high: 150000, dist: lognormal }
    eu:   { … }
    row:  { … }
  stem_bsc: { … }
  other:    { … }

estimation:
  primary_methods: [us_anchor_global_extrapolation, unesco_rd_shares]
  sanity_checks:  [world_inequality_high_income_share]
  holistic_adjustment: "cross-checked against private biosecurity firm (biorisk §2.2); no change"

references:
  short_list:
    - { id: righetti_2025,  role: primary,       bias: ~ }
    - { id: nsf_2022,       role: us_phd_count,  bias: ~ }
    - { id: unesco_2021,    role: global_rd,     bias: ↑ }
  long_list_excluded:
    - { id: openalex_output, reason: "biased toward English-language publishing; not used" }

external_panel: null           # reserved; see M8

derived_from: []               # parameter ids this depends on
```

The `references` block is what makes source-selection auditable (M4). The
`external_panel` field is the hook for M8.


## 6. Open questions

**Q1. How attacker stories plug into `effort(M, ·)` and `interdict(M, ·)`.**
Proposal: for each bundle M, pick 2-4 of the cliver short/ stories that fit
bundle M best (e.g., `entity-buildup` and `lab-manager-voucher` for B5) and
extract effort-month and interdiction estimates from them as anchor points.
The stories are calibration, not a taxonomy. We'd need a crisp method doc —
how we go from a narrative to an effort-months number with a CI — before
`parameters/effort/` is runnable. ⚠

**Q2. Bundle interaction effects: is there a simpler underlying abstraction?**
Current plan estimates `effort(M, ·)` per bundle holistically. This feels
vague. Candidates:

- **Single scalar "coverage":** each bundle reduces to one number = fraction
  of attacker paths blocked. Collapses too much info; probably wrong.
- **Two-factor latent:** bundle adds (a) `identity commitment required` — how
  much of the attacker's real identity ends up in records; (b) `story
  verification depth` — how hard it is to fabricate a coherent research
  narrative. Most bundles are combinations of these two. Attractive but
  speculative.
- **Per-bundle estimation (current default):** honest but parameter-hungry.

Would want to spend an hour with the cliver short/ files specifically looking
for this latent structure before committing.  ⚠

**Q3. Splitting dimension: region vs org type vs size.**
Region might not be the sharpest cut. Options:

- **Region only** (3 bins): NA / EU+UK+AU+JP+KR+SG+IL / RoW. Aligns with API
  coverage (ROR, GLEIF).
- **Org type only** (3 bins): academic / industry / community-bio-and-other.
  Aligns with biorisk cohorts roughly.
- **Region × org type** (9 bins): probably too many.
- **Dominant-factor:** region for customer side (APIs differ by region), org
  type for attacker side (sophistication prior differs), cross only at
  integration. Halves parameter count vs. the cross product.

Lean: dominant-factor. Validate against 3–4 concrete measures before
committing. ⚠

**Q4. Provider choice / min-cost path.**
Partially resolved via `q(M)`: fraction of attacker attempts routed to a
screening-compliant provider under bundle M. But `q` hides:

- Does a sophisticated attacker route differently from a typical one? (Yes —
  they'll find the non-screening provider. So `q(M, s)` not `q(M)`.)
- Is there a capacity constraint?
- Does the effort-months cost to switch providers enter `effort(M)` or `q(M)`?

Default: `q(M, s)` with explicit per-sophistication values; switching cost
folded into `effort`. Load-bearing assumption.  ⚠

**Q5. Sophistication proxies.**
Claude Max / GPT Pro subscriber counts as AI-power-user proxy; infosec
hobbyists / CTF participation as cyber proxy. Needs a short search for
anchor numbers in `parameters/sigma/` — expect 3–5 proxies averaged with
ranges.  ⚠

**Q6. File-structure option A vs B.** Your call.  ⚠

**Q7. External validation panel (M8).** Reserve schema field now; decide later
whether to actually elicit. Probably not worth the overhead at MVP stage;
revisit once bundle comparisons are stable. ⚠
