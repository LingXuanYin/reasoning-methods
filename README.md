# reasoning-methods

一套跨 CLI（Claude Code、Antigravity、Cursor、Codex 等）通用、遵循开放 `SKILL.md` 渐进披露规范的**通用推理与破局方法库**。

## 设计特点

- **建构推进，无防御八股**：每招只写「适用局面 → 核心动作 → 必出产物 → 做实关键」，不写教科书定义、不堆否定禁令，直接产出能改变判断的真增量。
- **动态接力组合**：把单招产物当作中间脚手架；若已足以拍板或证伪就当场收口，若暴露出新的未决缺口，就顺势把上一步产物喂给下一招（可跨组接力），不套死固定套餐。
- **极省上下文**：常驻仅 1 行 `description`；主 [SKILL.md](SKILL.md) 仅 40 行局面路由；16 把武器按认知族打包为 4 份二级参考（每次触发按需读取，同族连招无需额外跳转）。

## 方法总览（4 组 16 招）

| 分组 | 二级参考 | 包含方法 |
|---|---|---|
| 核心推理 | [references/inference.md](references/inference.md) | 演绎与归谬 · 归纳抽机制与边界 · 溯因与区分检验 · 结构类比与断裂点 |
| 结构、表征与量级 | [references/structure.md](references/structure.md) | 正交拆解与操作化 · 去惯例重构 · 升降维与换表征 · 极限推演与不变量 · 量级估算与主导项 |
| 因果、反馈与多方博弈 | [references/dynamics.md](references/dynamics.md) | 反事实对照与消融 · 因果链与二阶反馈 · 激励与多方博弈 |
| 不确定性下注与破局 | [references/breakthrough.md](references/breakthrough.md) | 概率更新与翻盘点 · 可逆性与信息价值 · 逆向求解 · 辩证升维 |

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
