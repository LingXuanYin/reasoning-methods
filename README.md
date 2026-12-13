# reasoning-methods

一套跨 CLI（Claude Code、Antigravity、Cursor、Codex 等）通用、遵循开放 `SKILL.md` 渐进披露规范的**通用推理与破局方法库**。

## 设计特点

- **中英混合（EN Core + ZH Anchors）**：面向 Agent 的路由与二级参考以凝练英文书写，直接调用模型预训练中的形式逻辑与系统思维锚点词（如 *Reductio ad absurdum*、*Abduction & Discriminating Test*、*Orthogonal Decomposition*、*Fermi / Order-of-Magnitude*、*Counterfactual & Ablation*、*Belief Updating & Crux*、*Dialectical Synthesis*），同时内联中文触发词与方法名，兼顾中英文提问的精准路由。
- **建构推进与明确收口**：每招固定为「Trigger → Execution → Deliverable → Check」结构，直接产出能改变判断的实质增量（epistemic / decision delta）；把单招产物当中间脚手架按需接力（支持跨组），一旦核心分歧（crux）闭合即停。
- **极省上下文（One-Hop Progressive Disclosure）**：常驻仅 1 段第三人称 `description`；主 [SKILL.md](SKILL.md) 仅 48 行局面路由；17 把武器按认知族打包为 4 份一跳可达的二级参考，按需加载。

## 方法总览（4 组 17 招）

| 分组 | 二级参考 | 包含方法（EN / ZH） |
|---|---|---|
| Core Inference（核心推理） | [references/inference.md](references/inference.md) | Deduction & Reductio ad absurdum（演绎与归谬）· Induction & Scope（归纳抽机制与边界）· Abduction & Discriminating Test（溯因与区分检验）· Structural Analogy（结构类比与断裂点） |
| Structure, Representation & Magnitude（结构、表征与量级） | [references/structure.md](references/structure.md) | Orthogonal Decomposition & Operationalization（正交拆解与操作化）· Constraint Stripping（去惯例重构）· Symmetric Primitive Collapse（对称原语归约）· Abstraction Shift & Re-representation（升降维与换表征）· Limiting Cases & Invariants（极限推演与不变量）· Fermi / Order-of-Magnitude & Dominance（量级估算与主导项） |
| Causality, Feedback & Multi-Agent Dynamics（因果、反馈与多方博弈） | [references/dynamics.md](references/dynamics.md) | Counterfactual & Ablation（反事实对照与消融）· Causal Chain & Second-Order Effects（因果链与二阶反馈）· Incentives & Strategic Equilibrium（激励与多方博弈） |
| Uncertainty, Commitment & Breakthrough（不确定性下注与破局） | [references/breakthrough.md](references/breakthrough.md) | Belief Updating & Crux（概率更新与翻盘点）· Reversibility & Value of Information（可逆性与信息价值）· Inversion & Back-chaining（逆向求解）· Dialectical Synthesis（辩证升维） |

## 安装与使用

### 1. Skills CLI（推荐）

```bash
npx skills add LingXuanYin/reasoning-methods
```

### 2. 作为 Git Submodule 嵌入自己的 Skills 仓库

```bash
git submodule add https://github.com/LingXuanYin/reasoning-methods.git reasoning-methods
```

### 3. 直接克隆到各工具 Skill 目录

```bash
# Claude Code
git clone https://github.com/LingXuanYin/reasoning-methods.git ~/.claude/skills/reasoning-methods

# Antigravity（或将克隆目录登记到 ~/.gemini/config/skills.json）
git clone https://github.com/LingXuanYin/reasoning-methods.git ~/.gemini/config/skills/reasoning-methods

# 项目级共享（Agent Skills 开放标准）
git clone https://github.com/LingXuanYin/reasoning-methods.git .agents/skills/reasoning-methods
```

## License

MIT
