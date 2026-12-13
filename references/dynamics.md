# Causality, Feedback & Multi-Agent Dynamics (因果、反馈与多方博弈)

Test whether interventions truly work, trace delayed systemic feedback, and predict equilibrium behavior among adaptive actors.

## 10. Counterfactual & Ablation (反事实对照与消融)
- **Trigger**: You need to confirm whether A genuinely causes B, or whether a change, variable, or tactic delivers real contribution.
- **Execution**: Build an explicit counterfactual baseline: "Remove A while holding everything else fixed—does B still occur?" In debugging, experiments, or postmortems, run a minimal ablation or binary split (toggle half, drop one variable, or compare pairs differing only in A).
- **Deliverable**: Clear baseline or minimal ablation test + causal attribution with confounding factors stripped out.
- **Check**: Seek contrastive cases (`A present without B`, or `B present without A`) to separate true causation from co-occurring correlation cleanly.

## 11. Causal Chain & Second-Order Effects (因果链与二阶反馈)
- **Trigger**: A local change risks system-wide side effects, or a recurring issue worsens across successive fixes.
- **Execution**: Trace the mechanism forward: `change → first-order direct effect → state or behavior shift → reinforcing/balancing feedback loops and time delays → long-run steady state`. Locate loops driving oscillation and upstream leverage points that shift equilibrium.
- **Deliverable**: Key causal chain and feedback loops + non-obvious second-order consequences + leverage point that alters steady state.
- **Check**: Track two high-risk structures: balancing loops with long delays (which trigger overshoot and oscillation) and reinforcing loops (which trigger runaway cascades or lock-in).

## 12. Incentives & Strategic Equilibrium (激励与多方博弈)
- **Trigger**: The problem involves adaptive actors (users, partners, competitors, reviewers, or multiple agents) responding in their own interest.
- **Execution**: Write each actor's real objective, cost structure, and information asymmetry. Ask: **what is each actor's lowest-effort, highest-payoff best response under these rules?** Project two steps forward along mutual best responses to see which equilibrium the system settles into.
- **Deliverable**: Each actor's true incentives and best response + resulting steady-state equilibrium + rule adjustments that align incentives naturally.
- **Check**: Predict behavior from actual costs and payoffs; any design relying on an actor to voluntarily absorb ongoing loss will drift away from the intended equilibrium.
