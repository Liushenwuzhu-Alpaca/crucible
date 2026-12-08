# Crucible

[中文](#中文) | [English](#english)

---

<a id="中文"></a>
## 中文

一个面向 AI Agent 的**头脑风暴自我批判与多轮精炼技能**（`SKILL.md`）。

当你让 AI 头脑风暴出一堆跳脱、有创意但大多经不起现实推敲的 idea 时，调用 `/crucible`，AI 会在单次触发内自主完成「锚定核心锋芒 -> 多轮自我拷打与奥卡姆减法重构 -> 独立上下文红队终审 -> 收敛交卷」闭环，把能扛住毒打的点子炼成扎实可落地的方案，把扛不住的体面淘汰并留清死因与真实瓶颈。

### 为什么需要 Crucible

直接让 AI “反思并挑刺你刚才的 idea”，通常会落入四种默认失灵：
1. **同上下文自我溺爱**：刚兴奋地提出点子，同一上下文里很难真正下重手，往往给出客套的“缺点是成本略高，但可分阶段解决”。
2. **打补丁膨胀**：发现缺陷时本能地叠加模块与假设，把脆弱点子改成更难落地的巨型大杂烩。
3. **把创新磨平**：为了“看起来能落地”，悄悄删掉点子最值钱的非共识机制，退化成平庸大路货。
4. **沉没成本强行凑数**：改了两轮舍不得砍，明知全军覆没也要硬保一个“伪 solid”方案交差。

### 五条核心原则

| 原则 | 解决的默认缺陷 | 核心动作 |
| :--- | :--- | :--- |
| **保锋芒（Edge）** | 把创新磨成平庸安全牌 | 先锁定一句话非共识机制；若落地必然磨平 Edge，宁杀勿留 |
| **钢化后击命门（Steelman -> Crux）** | 打稻草人 / 只挑枝节小毛病 | 按最强合理形态理解原意，事前验尸直击 1-2 个承重前提，可核查事实当场用工具查证 |
| **奥卡姆剃刀与平庸基线（Occam's Razor & Boring Baseline）** | 堆补丁膨胀 / 忽视现成简单解 | 减法优先（先砍范围与模块），且必须显著跑赢脚本、表格或成熟工具等朴素基线 |
| **最便宜证伪与边界透明（Kill-Test & Bounded Limits）** | 纸面自洽 / 隐瞒局限 | 绑定最小成本证伪切口与明确止损信号，显式区分「固有权衡」与「失效边界」 |
| **零沉没成本（Zero Sunk-Cost）** | 舍不得砍 / 强行保底凑数 | 每轮按现态重评；全部扛不住时诚实宣告全灭并交付「真实瓶颈地图」 |

### 执行流程（4 步漏斗，总计不超过 4 轮）

```text
Step 1: 提取、锚定与约束建档
   └── 提取全部原始 idea + 用户参数约束 + 显式默认假设 -> 锁定 Edge & 合并同质项
            │
Step 2: 主上下文初筛与减法重构（1-2 轮）
   └── Steelman -> Pre-mortem 找 Crux -> 工具核查客观事实 -> 奥卡姆减法 / 淘汰立墓志铭
            │
Step 3: 独立红队终审与收敛（破除锚定效应）
   └── 剥离推销修辞打包冷峻规格 -> 派独立上下文 subagent 无情攻防（无 subagent 环境自动降级）
   └── 主代理甄别 Fatal / High / Trade-off，最后重构或淘汰，满足二元收敛门禁方可过关
            │
Step 4: 结论先行按固定模板交卷
   └── Solid 方案（或 全灭 + 真实瓶颈地图 + 待确认假设） / 演化摘要 / 阵亡名单（墓志铭）
```

### 安装

#### 方式一：使用 Skills CLI（推荐）

```bash
npx skills add Liushenwuzhu-Alpaca/crucible -g
```

#### 方式二：手动安装

将本仓库克隆或拷贝到你的 Agent 全局技能目录：

```bash
git clone https://github.com/Liushenwuzhu-Alpaca/crucible.git ~/.agents/skills/crucible
```

如使用 Antigravity，可额外软链到全局配置目录保持同步：

```bash
ln -sfn ../../../.agents/skills/crucible ~/.gemini/config/skills/crucible
```

### 使用方式

本技能默认设置 `disable-model-invocation: true`（**纯手动触发、零常驻上下文消耗**），在头脑风暴后直接输入斜杠命令调用：

```text
/crucible
```

也可以在调用时顺手附带筛选范围或现实硬约束：

```text
/crucible 重点看第 2 和第 5 个，仅限单人两周内做完，零服务器预算
```

### 零上下文 A/B 盲测对照实录

在“2 人业余团队解决代码文档腐烂”的 6 点子头脑风暴测试题（见 [`evals/evals.json`](evals/evals.json) Case 1）中，我们对零先验上下文的基线模型与加载 `crucible` 的代理做了并行盲测：

| 对比项 | 基线（无 skill） | 加载 `crucible` |
| :--- | :--- | :--- |
| **反补丁膨胀** | 砍掉 3 个后，将剩余 3 个硬揉成含 7 个模块的综合工具方案 | 先做奥卡姆减法压薄，不靠叠加组件掩盖底座问题 |
| **客观事实核查** | 未检索竞品，误判 AI 编程工具生态尚未覆盖项目记忆 | 主动查证 DeepWiki、Mintlify、SpecStory、Claude Code Memory 等真实生态 |
| **红队隔离破盲区** | 同上下文自我迭代，漏掉非阻塞回复归零、PR 召回滞后等结构死锁 | 派生独立红队 subagent，直接打穿 Diff 信息论天花板、非 TTY `post-commit` 与静态路径映射退化 |
| **零沉没成本** | 倾向保底救活 1 个看似合理的方案 | 诚实宣告本轮全灭，交付 3 道结构性硬墙与破局前置条件 |

### 目录结构

```text
crucible/
├── SKILL.md           # 技能核心指令（90 行，零 harness 绑定）
├── evals/
│   └── evals.json     # 3 组可复现对照测试场景
├── README.md          # 中英双语说明文档
├── LICENSE            # MIT 许可证
└── .gitignore
```

### 设计说明

- **零 Harness 绑定**：Step 3 的红队机制仅通用描述“派一个独立上下文的 subagent”并内置无 subagent 环境下的同上下文降级路径，可无缝运行在 Claude Code、Antigravity、Cursor、Codex 等任意支持 `SKILL.md` 的代理环境中。
- **高信噪比剪枝**：遵循 `writing-for-agents` 编写原则，全文控制在 90 行内，避免冗余条款稀释模型注意力。

---

<a id="english"></a>
## English

An autonomous **self-critique, subtraction-first refinement, and red-team convergence skill** (`SKILL.md`) for AI coding and reasoning agents.

Invoke `/crucible` right after a wild brainstorming session. In a single autonomous run, the agent locks each idea's core non-obvious edge, runs ruthless pre-mortems and fact checks, trims bloat via Occam's razor, dispatches a fresh-context red-team subagent (harness-agnostic, with single-context fallback) to defeat self-anchoring bias, and delivers either battle-tested solid ideas with explicit kill-tests and failure boundaries - or an honest full wipeout with a **Real Bottleneck Map**.

### Core Principles

1. **Preserve the Edge**: Anchor each idea's non-obvious value first. If making it feasible sands it down into a generic cliché, kill it instead of shipping bland mush.
2. **Steelman -> Crux**: Engage the strongest version of each idea, use pre-mortems to attack the 1-2 load-bearing assumptions (cruxes), and verify checkable real-world/codebase facts with available tools instead of guessing.
3. **Occam's Razor & Boring Baseline**: Subtract scope and modules before adding patches. Every survivor must decisively beat the simplest existing alternative (a short script, spreadsheet, manual workflow, or mature tool).
4. **Cheapest Kill-Test & Bounded Limits**: Every surviving idea must pair with the cheapest falsification experiment, explicit stop-loss criteria, and transparent separation of inherent trade-offs vs failure boundaries.
5. **Zero Sunk-Cost**: Re-judge survivors strictly on current merit. Honest total wipeout plus a bottleneck map beats forcing a fake-solid winner.

### Installation

```bash
# Recommended: via Skills CLI
npx skills add Liushenwuzhu-Alpaca/crucible -g

# Or clone manually
git clone https://github.com/Liushenwuzhu-Alpaca/crucible.git ~/.agents/skills/crucible
```

### Usage

`crucible` is configured with `disable-model-invocation: true` (zero always-on context load). Trigger it explicitly after brainstorming, optionally passing scope or hard constraints:

```text
/crucible
/crucible Focus on ideas #2 and #5; solo dev, 2-week budget, $0 infra
```

> Note: `SKILL.md` is authored in Simplified Chinese and instructs the agent to respond in the active conversation's language.

### License

[MIT](LICENSE)
