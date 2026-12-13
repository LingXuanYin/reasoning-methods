# Core Inference (核心推理)

Derive necessary consequences from fixed premises, extract mechanisms from scattered evidence, diagnose anomalies, and reason across unfamiliar domains.

## 1. Deduction & Reductio ad absurdum (演绎与归谬)
- **Trigger**: Premises, axioms, requirements, or hard constraints are fixed, and you need their unavoidable consequences, hidden costs, or fast pruning of impossible paths.
- **Execution**: Lock the stated premises and chain valid entailments step-by-step to non-obvious downstream consequences. To test a suspect claim or design, assume it holds and follow its implications until they collide with a hard constraint (*reductio ad absurdum*).
- **Deliverable**: Necessary downstream entailments (or the exact contradiction point) plus any implied costs.
- **Check**: Ground every inference strictly in stated premises; whenever a bridge requires an unstated assumption, label it explicitly as `Added assumption: X` to expose hidden leaps.

## 2. Induction & Scope (归纳抽机制与边界)
- **Trigger**: Scattered samples, papers, experiment logs, or historical cases need to be synthesized into a reusable law.
- **Execution**: Strip surface phrasing across cases to abstract the shared **structural mechanism**. Then construct boundary cases to map the validity scope and the failure inflection point.
- **Deliverable**: One transferable mechanism statement + explicit validity scope + at least one boundary condition or counterexample that breaks it.
- **Check**: Separate sample coincidence from structural necessity by testing the mechanism on a re-skinned scenario; a real mechanism survives surface changes.

## 3. Abduction & Discriminating Test (溯因与区分检验)
- **Trigger**: An anomaly, contradiction, unexpected failure, or puzzling behavior requires locating the true root cause.
- **Execution**: Propose 2–4 candidate hypotheses with **genuinely distinct mechanisms**, each explaining all observed facts. Find where their predictions diverge most sharply and design the cheapest observation or experiment that separates them.
- **Deliverable**: 2–4 candidate mechanisms ranked by explanatory coverage + **one minimal discriminating test** mapping each outcome to the hypothesis it confirms or eliminates.
- **Check**: Prioritize fork points that eliminate multiple hypotheses in a single observation, optimizing for discrimination rather than generic confirming evidence.

## 4. Structural Analogy (结构类比与断裂点)
- **Trigger**: A novel, unprecedented, or unfamiliar problem lacks both established axioms and sufficient data.
- **Execution**: Find a solved problem in a mature domain with an **isomorphic relational skeleton** (aligned entity roles, constraints, and flows) and transfer its solution mechanism. Audit differences between source and target item-by-item to mark where the analogy breaks.
- **Deliverable**: Source-to-target structural mapping + transferred candidate solution + **explicit breakdown points with local adaptations**.
- **Check**: Map causal and structural relations rather than surface similarity; breakdown points pinpoint where bespoke target-domain design is required.
