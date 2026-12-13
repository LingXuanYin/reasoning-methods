---
name: reasoning-methods
description: Routes non-trivial reasoning problems through 17 composable analytical moves across four families—core inference, structure and magnitude, causal and game dynamics, and uncertainty breakthrough. Use for unexplained anomalies, root-cause puzzles, scattered evidence synthesis, strict deduction, tangled systems, special-case/patchwork bloat, trade-off deadlocks, or stuck analysis (反常现象、提炼规律、推演后果、拆解重构、特例膨胀、权衡取舍、想不通).
---

# Reasoning Methods (通用推理与破局方法库)

For routine questions with an immediate answer, answer directly and skip this library. Under genuine analytical tension, open with the move matching the sharpest bottleneck. Treat each move's output as intermediate scaffolding: feed any newly exposed gap into the next matching move (within or across families), loading additional reference files on demand.

**Stopping criterion**: Stop chaining once the core crux resolves into a concrete epistemic or decision delta—an actionable decision, a falsifying test, a dominant bottleneck, or an explicit flip condition.

## Situation Router

### 1. Core Inference (核心推理) → [references/inference.md](references/inference.md)
Load when deriving entailments from fixed premises, synthesizing scattered evidence, diagnosing anomalies, or mapping unfamiliar domains.
- **Fixed premises or constraints; need entailments or fast pruning** → `Deduction & Reductio ad absurdum (演绎与归谬)` — trace strict consequences, hidden costs, or contradictions.
- **Scattered logs, papers, or cases; need transferable laws** → `Induction & Scope (归纳抽机制与边界)` — extract the shared mechanism, validity scope, and breaking counterexample.
- **Anomaly, contradiction, or unexpected failure; need root cause** → `Abduction & Discriminating Test (溯因与区分检验)` — propose 2–4 distinct mechanisms + 1 minimal split test.
- **Novel domain lacking axioms and data** → `Structural Analogy (结构类比与断裂点)` — transfer an isomorphic relational skeleton and adapt where it breaks.

### 2. Structure, Representation & Magnitude (结构、表征与量级) → [references/structure.md](references/structure.md)
Load when concepts are tangled, legacy designs are bloated, analysis loops in place, bottlenecks hide at scale, or minor details dominate debate.
- **Tangled problem or vague terms ("better", "slow", "unstable")** → `Orthogonal Decomposition & Operationalization (正交拆解与操作化)` — define measurable metrics, split on one orthogonal axis, and recompose.
- **Bloated legacy design or heavy default convention** → `Constraint Stripping (去惯例重构)` — separate hard constraints from inherited conventions; delete surplus steps before rebuilding.
- **Each new edge case or critique spawns another enum, mode head, or `if-else` branch** → `Symmetric Primitive Collapse (对称原语归约)` — collapse special-case branches into regimes of one symmetric operator under conservation/cost pressure.
- **Stuck in one framing or drowned in detail** → `Abstraction Shift & Re-representation (升降维与换表征)` — solve `N=1`, lift to symmetry, or recast as state machine, graph, matrix, or equation.
- **Options look viable; hidden bottlenecks or fragility** → `Limiting Cases & Invariants (极限推演与不变量)` — push variables to `0`/`1`/`∞` for first failure; prune with conserved invariants.
- **Disputed minor details or unclear feasibility/worth** → `Fermi / Order-of-Magnitude & Dominance (量级估算与主导项)` — write an explicit 1-line estimate to isolate the 80%+ dominant term.

### 3. Causality, Feedback & Multi-Agent Dynamics (因果、反馈与多方博弈) → [references/dynamics.md](references/dynamics.md)
Load when isolating true causation, tracing systemic ripples, or predicting strategic responses from adaptive actors.
- **Verify whether A genuinely causes B or a change adds value** → `Counterfactual & Ablation (反事实对照与消融)` — build the "remove A, hold rest fixed" baseline or minimal binary ablation.
- **Local tweak ripples globally or bugs recur** → `Causal Chain & Second-Order Effects (因果链与二阶反馈)` — trace first-order effect → delayed feedback loops → steady state and leverage point.
- **Users, rivals, reviewers, or agents respond strategically** → `Incentives & Strategic Equilibrium (激励与多方博弈)` — derive each actor's lowest-effort best response and resulting equilibrium.

### 4. Uncertainty, Commitment & Breakthrough (不确定性下注与破局) → [references/breakthrough.md](references/breakthrough.md)
Load when deciding under incomplete data, weighing action against research, structuring an open-ended goal, or breaking a false binary.
- **Incomplete info or new evidence shifts judgment** → `Belief Updating & Crux (概率更新与翻盘点)` — state current bet, confidence band, and flip condition (`recommend X; switch to Z if Y`).
- **Torn between acting now vs. researching more** → `Reversibility & Value of Information (可逆性与信息价值)` — take the fast path when reversible; buy only decision-changing info when irreversible.
- **Vague goal, too many paths, unclear first step** → `Inversion & Back-chaining (逆向求解)` — back-chain necessary preconditions from end-state, or eliminate guaranteed failure modes.
- **Two sound goals collide in a painful either-or** → `Dialectical Synthesis (辩证升维)` — steelman both poles, expose the shared premise forcing mutual exclusion, and dissolve or partition it.

## Execution Discipline
1. **Chain for state transitions**: Feed each move's output into the next move only while an open gap remains; stop as soon as the crux closes.
2. **Deliver an epistemic delta**: Each invoked move produces a concrete artifact unaided intuition would miss (non-obvious entailment, scope boundary, discriminating test, order-of-magnitude equation, causal leverage point, or flip condition).
3. **Integrate naturally**: Fold derived results directly into the response, scaling depth to the task (concise recommendation + crux for quick calls; full chain for deep research or design).
4. **Pair risks with scale or tests**: Attach an order of magnitude or the cheapest concrete verification check to every risk surfaced.
5. **Collapse case-splits into primitives**: When addressing multiple requirements or review critiques, widen the underlying symmetric primitive to cover them uniformly; run `Symmetric Primitive Collapse` when new edge cases or critiques start spawning dedicated enums, mode flags, or control-flow forks (whack-a-mole patchwork).
