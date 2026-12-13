# Structure, Representation & Magnitude (结构、表征与量级)

Untangle fuzzy problems, strip legacy bloat, collapse special-case branches into symmetric primitives, switch representations when stuck, stress-test limits, and isolate dominant terms.

## 5. Orthogonal Decomposition & Operationalization (正交拆解与操作化)
- **Trigger**: Requirements, theories, or systems are tangled, key terms are vague ("better", "more stable", "too slow", "poor UX"), and discussion talks past itself.
- **Execution**: Operationalize vague adjectives into observable, comparable metrics or behaviors. Select a **single orthogonal cutting axis** to partition the whole cleanly (mutually exclusive, collectively exhaustive), mark cross-block couplings, and recompose into a simpler overall structure.
- **Deliverable**: Measurable definitions + orthogonal blocks with key couplings + a cleaner recomposed structure (recompose after splitting).
- **Check**: Blurry boundaries between two blocks signal that two dimensions are mixed into one axis—pick one clean axis and re-cut.

## 6. Constraint Stripping (去惯例重构)
- **Trigger**: A legacy design keeps accumulating patches, or everyone defaults to heavy industry conventions.
- **Execution**: Divide all constraints into two columns: **hard constraints** (physical limits, real goals, non-negotiable requirements) versus **inherited conventions** (historical baggage, default workflows, assumed norms). Zero out inherited conventions and redundant steps, then rebuild the minimal design from hard constraints alone.
- **Deliverable**: Hard-constraint vs. removable-convention list + deleted steps + minimal solution rebuilt from hard constraints.
- **Check**: Subtract before optimizing—confirm which steps can disappear entirely before tuning the remaining core.

## 7. Abstraction Shift & Re-representation (升降维与换表征)
- **Trigger**: Analysis spins in place within one framing, overwhelmed by details or tangled prose.
- **Execution**: Deliberately shift abstraction level or representation medium: **step down** to `N=1` or a minimal toy case to expose core mechanics; **step up** by stripping domain nouns to reveal general form and symmetry; **re-represent** prose as a state machine, causal graph, matrix, timeline, or equation.
- **Deliverable**: The new representation or toy-case solution + the pattern or solution that becomes immediately visible in it.
- **Check**: Re-representation succeeds when formerly tangled constraints collapse into a direct geometric, topological, or algebraic relation.

## 8. Limiting Cases & Invariants (极限推演与不变量)
- **Trigger**: Candidate solutions all appear workable, while real bottlenecks or structural fragility remain hidden.
- **Execution**: Push key variables (scale, concurrency, time, cost, noise, sample count) to `0`, `1`, `∞`, or `100×` to expose what fails first. In parallel, identify **conserved invariants** (total time, information bounds, resource ceilings, state conservation) that hold under all transformations.
- **Deliverable**: First failure point at the extreme (the true bottleneck) + conserved invariants used to prune violating routes immediately.
- **Check**: The structure that stays intact at the extreme is the core skeleton worth betting on.

## 9. Fermi / Order-of-Magnitude & Dominance (量级估算与主导项)
- **Trigger**: Debate stalls on minor details, feasibility or worth is unclear, or many factors receive equal weight.
- **Execution**: Write an explicit estimation formula using rough but realistic physical, engineering, or business parameters (2–3× tolerance is acceptable). Compute magnitudes to isolate the **dominant term or sole hard bottleneck** representing 80%+ of the total, and defer terms at least an order of magnitude smaller.
- **Deliverable**: One-line explicit estimation equation + single dominant term/bottleneck + resulting priority call.
- **Check**: Even when only upper and lower bounds exist, write the interval formula explicitly so relative scale directs effort.

## 17. Symmetric Primitive Collapse (对称原语归约)
- **Trigger**: Every new edge case, failure mode, or review critique spawns another enum, classifier head, mode flag, or `if-else` branch—whack-a-mole patchwork across ML architectures, APIs/compilers, or mechanism/game rules.
- **Execution**: ① **Tabulate all case-splits**: list every dedicated enum, tag, special rule, and control-flow fork in one table; ② **Extract the shared state transformation**: strip human taxonomic labels to find the single underlying isomorphic operation all branches perform on the state space, reducing branches to distinct value regimes of one symmetric operator; ③ **Replace branch rules with conservation tension**: pair task utility against an explicit resource/description-length/complexity cost so distinct phenomena differentiate automatically into their own steady states under optimization or runtime pressure.
- **Deliverable**: Deleted enum/branch list + the unified symmetric operator and conservation cost + back-substitution table verifying every original edge case emerges without cross-talk or degenerate collapse.
- **Check**: Zero dedicated branches remain for the covered edge cases; if merging two branches causes cross-talk, add the missing orthogonal degree of freedom to the underlying state (e.g., decoupling instance identity from type anchor) rather than restoring a hardcoded `if-else`.
