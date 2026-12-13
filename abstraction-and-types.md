# Abstraction Levels, Epistemic Types & Domain Triage

Use these diagnostics to classify the problem domain and catch category errors or wrong-level interventions before evaluating downstream execution.

## 1. Domain Triage: Complicated vs. Complex (Cynefin)

Classify mechanisms separately; a proposal may span several domains. Clear problems permit established practices; chaotic situations may require stabilization before analysis; uncertain classification calls for investigation. Not every problem is a complex adaptive system. Avoid over-engineering simple or complicated problems with unnecessary systems theory:

- **Complicated Domain:** Cause and effect are knowable through expertise and analysis; adversaries are minimal or predictable (e.g., cold-chain vaccine logistics, direct cash transfers, fixing a broken benefits intake form). Here, linear planning, engineering discipline, and parameter scaling (Level 3) are often the *right* move.
- **Complex Adaptive Domain:** Cause and effect are only clear in retrospect; agents adapt to the intervention, game metrics, or push back (e.g., housing supply, research culture, municipal permitting, regulatory capture). Here, linear rollouts may fail; probing, polycentricity, or sideways wedges may help, depending on evidence.

## 2. Epistemic Type Errors (Facts, Labels, Values, Strategies)

Distinguish four types of content; a single claim may combine several. Flag only when a proposal silently swaps one type for another in a way that breaks its causal logic:

- **Fact:** An empirical claim about how the world currently works or what causes what (falsifiable).
- **Label:** A human-constructed category, metric, credential, or boundary drawn on top of reality (may be valid, reliable, or misleading as a representation).
- **Value:** A normative preference, terminal goal, or trade-off weighting (cannot be derived purely from facts).
- **Strategy:** A conditional action plan or mechanism intended to move reality toward a value given certain facts.

### Common Type-Error Failure Modes

- **Label-as-Fact (Map-Territory Confusion):** Treating a proxy metric, survey score, or institutional classification as the underlying reality. Can lead to Goodhart's Law and legibility theater.
- **Strategy-as-Value (Means-Ends Inversion):** Defending a specific intervention (e.g., "increase enrollment", "build an app", "pass regulation X") as an intrinsic good rather than a replaceable tool.
- **Value-as-Fact (Is-Ought Smuggling):** Presenting a contested priority or trade-off as a neutral technical necessity.
- **Fact-as-Strategy (Information Fallacy):** Assuming that proving a problem exists or publishing a report automatically generates the incentive or mechanism to solve it.

## 3. David Marr's Three Levels of Analysis (Bottleneck Alignment)

Use Marr as an analogy for institutional analysis, not a literal mapping or proof of a bottleneck. Use it to locate **where the bottleneck sits** versus **where the proposal intervenes** (leave temporal feedback dynamics to Meadows):

### Level 1: Computational (Purpose & Binding Constraints)

- **Question:** What problem is this system actually solving, what is the true objective function, and what external constraints bound it?
- **Failure Mode:** Optimizing a mechanism for the wrong objective, or ignoring a binding constraint (e.g., improving a non-profit's fundraising efficiency when the binding constraint is a broken downstream market).

### Level 2: Algorithmic / Representational (Rules, Incentives & Information)

- **Question:** What representations, decision rules, information flows, and incentive structures translate inputs into outcomes?
- **Failure Mode:** Trying to fix a broken representation or perverse incentive by tweaking implementation details (e.g., adding more compliance officers when the reporting metric rewards hiding errors).

### Level 3: Implementation (Substrate & Parameters)

- **Question:** What specific people, software, funding amounts, physical infrastructure, or schedules execute the algorithm?
- **Failure Mode:** Over-investing in implementation polish (better decks, slightly larger grants, faster software) while leaving Level 1 and Level 2 bottlenecks untouched.
