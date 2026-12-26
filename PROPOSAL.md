# GitHub Profile Redesign Proposal (`Azhi-ss`)

> 本文件仅作建议清单，**尚未对 GitHub 账号设置、Bio、置顶项目或任何仓库做线上修改**。确认后可逐项执行。

---

## 1. Profile Bio 建议（上限 160 字符）

**当前 Bio（127 字符，已过时，含高分子 / 计算化学旧定位）：**

> `AI4Science researcher | Polymer Informatics & Computational Chemistry | ML potentials, polymer prediction & quantum chemistry `

**主推荐（105 字符，英文，精准对齐「DP FDE + AI4S Agent」）：**

> `Forward Deployed Engineer @ DP Technology · Building agents, developer skills & workflows for AI4Science.`

**备选 A（86 字符，更干练）：**

> `FDE @ DP Technology · AI4S agent engineering, developer skills & verifiable workflows.`

**备选 B（93 字符，偏工程交付口吻）：**

> `Forward Deployed Engineer @ DP Technology | AI4S Agents, Developer Skills & Production Loops.`

---

## 2. Company / Location / Profile 元信息建议

| 字段 | 当前值 | 建议 | 理由 |
| :--- | :--- | :--- | :--- |
| `Name` | `Zorya` | **保持不变** | 与主页 Hero 视觉一致 |
| `Company` | `DP Technology` | **保持不变** | 准确体现深势科技身份，无需改动 |
| `Location` | `Beijing, China` | **保持不变** | 简洁清晰 |
| `Website / Blog` | *(空)* | **暂保持为空**（或按需填 `https://www.skills.sh/azhi-ss/academic-figure-skills`） | 无个人独立博客前不必硬凑链接 |

---

## 3. 置顶 6 个项目（Pinned Repositories）新顺序与理由

**现状问题**：当前只置顶了 5 个仓库（`academic-figure-skills`、`cursorcli2api`、`algorithm-evolve`、`feishu-agent`、`Pi-Swarm`），空着第 6 个槽位；同时把 0★ 且缺失 description 的 `algorithm-evolve` 排在了第 3 位，漏掉了 7★ 的 `html-effectiveness`。

**建议新顺序（与新版 README 6 张精选卡 1:1 呼应）：**

1. **`academic-figure-skills`**（269★ · 16 forks · Python）
   - 绝对旗舰门面，精准踩中「AI4S × Agent Skills」两条主线。
2. **`cursorcli2api`**（89★ · 17 forks · TypeScript）
   - 第二高星项目，直接证明 Agent 网关 / 运行时基础设施的工程交付力。
3. **`html-effectiveness`**（7★ · HTML）
   - 第三高星，体现 FDE 面向可读交付物与 Agent Skill 设计的判断力，补齐当前漏置顶的空缺。
4. **`feishu-agent`**（1★ · TypeScript）
   - 贴合 FDE 现场交付：飞书自动化、长记忆与高风险审批门禁，企业工作流代表作。
5. **`Pi-Swarm`**（0★ · TypeScript）
   - 435 个单测通过、带完整架构文档，代表「去中心化多智能体 + 客观机器裁判」的工程品味。
6. **`algorithm-evolve`**（0★ · Python）
   - Codex 插件形态的受限算法搜索（MCGS + 独立评估器），且与前面形成 Python / TypeScript / HTML 语言均衡（**执行置顶前请先补齐它的 repo description**）。
   - *备选第 6 位*：若更想突出「个人前端视觉规范」或「最新自主科研底座」，也可在补齐 description 后替换为 `frontend-taste`（2026-12-25 刚更新，含 5 套审美主题与 agent skill）或 `evoK`（2026-11-16 更新，1 fork，Pi SDK 自主研究 harness）。

> **不建议置顶**：`mamba2poly`、`polyevo`、`gaff2kme`、`autoscf`、`JCTC-` 均属高分子 / 计算化学旧方向，应从主页与置顶位退出。

---

## 4. 需要补齐或修复 Description 的公开仓库清单

以下公开源仓库目前 `description` 为空，或存在格式瑕疵，建议按优先级补齐：

| 优先级 | 仓库 | 现状 | 建议 Description（可直接粘贴） |
| :--- | :--- | :--- | :--- |
| **P0（置顶）** | `algorithm-evolve` | **空** | `Codex plugin for bounded algorithm search using Monte Carlo Graph Search, isolated candidates, objective evaluators, and reviewer subagents.` |
| **P1（主页自身）** | `Azhi-ss` | **空** | `GitHub profile README for Zorya — Forward Deployed Engineer @ DP Technology building AI4S agents & skills.` |
| **P1（活跃/有星）** | `Azhi_skills` | **空**（1★） | `Personal engineering workflow skills for coding agents (e.g. orca-ticket-loop). Install via npx skills add Azhi-ss/Azhi_skills.` |
| **P1（活跃/有 fork）** | `evoK` | **空**（1 fork） | `Standalone autonomous research harness on Pi SDK — mission control, task DAG, isolated experiments, and evidence-gated promotion.` |
| **P2（有星/有 fork）** | `BOagent` | **空**（1★ · 1 fork） | `Bayesian Optimization research codebase separating validated core algorithms (bo-core) from isolated competition experiments.` |
| **P2（一般公开）** | `dl-research-workflow` | **空** | `A file-based handoff protocol for AI-assisted deep learning research across sessions and agents.` |
| **P2（格式修复）** | `autoscf` | 含未渲染的 `**RDKit**` / `**PySCF**` 星号 | 去掉 Markdown 粗体符号，改为纯文本：`AutoSCF — automated SMILES-to-quantum-chemistry workflow integrating RDKit, PySCF, and geomeTRIC with a modern GUI.` |
| **P3（旧方向归档）** | `mamba2poly` | **空**（1★） | `Efficient polymer foundation model with bidirectional Mamba-2 and 3D state fusion.` |
| **P3（旧方向归档）** | `polyevo` | **空** | `Pluggable fragment-graph genetic algorithm for polymer repeat-unit inverse design with oracle caching and lineage tracking.` |
