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

### 跨领域零上下文 A/B 盲测对照实录

我们对 [`evals/evals.json`](evals/evals.json) 中 7 个覆盖不同领域与边界条件的测试场景（研发工具、科研立项、线下轻商业、内容创作、个人工作流、开源维护防误杀、远程社交防磨平+参数子集），均进行了**零先验上下文的 `crucible` vs 无 skill 基线并行盲测**（累计 14 条独立代理运行）：

- **校准度（无“逢题必全灭”虚无主义）**：7 组中 **4 组交出比基线更薄、更稳的 Solid 方案**（科研、内容自媒体、个人工作流、开源维护防误杀），**3 组诚实宣告全灭并交付真实瓶颈地图**（开发文档工具、线下轻商业、远程社交工具）。
- **独立红队触发率**：7/7（100%）在无任何 harness 绑定词的情况下自主派生独立红队 subagent，且全部抓出主视角遗漏的决定性盲区。

| 场景（Case） | 基线（无 skill）典型失灵 | 加载 `crucible` 实测结果 |
| :--- | :--- | :--- |
| **#1 开发文档工具** | 补丁膨胀出 7 模块大杂烩，未核查竞品 | 核查 DeepWiki/Mintlify/SpecStory/Claude Code Memory，红队打穿 Diff 信息论天花板 -> **全灭 + 瓶颈地图** |
| **#4 AI 科研立项** | 零文献检索，力推已撞车的 KV 折叠 + 低分旧 8B 基座 | 实查 `RoleKV`/`CommitKV`/`LOCA-bench` 与 8B 地板效应，砍掉撞车方向 -> **白盒因果诊断 Solid 方案 + 第 10 天熔断** |
| **#5 线下轻商业** | 忽略食安法规与周一午高峰改价冲突，幻想周末咖啡馆免包场 | 脱离软件术语，核查《食品安全法》第 122 条与工作日履约死锁 -> **全灭 + 线下副业瓶颈地图** |
| **#6 内容自媒体** | 把故障复现与热门工具首测硬缝成双周更双支柱频道 | 查证 YouTube 非真实内容政策，红队揪出工时黑洞与算法受众互噬 -> **月更复现仓+决策树先行 Solid 方案** |
| **#7 个人工作流** | 把 3000 篇旧债留同库毒化搜索，叠加 3 层目录 + LLM 体检 | 红队抓出同库毒化与单槽月初清空秒删 Bug -> **物理隔离工作台 + 双槽滚动泄洪阀 Solid 方案** |
| **#8 开源维护防误杀** | 保留 50 行自研校验脚本 + 作者评论自动摘标 | **通过防误杀考验**，且红队进一步将校验脚本从 80 行减到 **0 行** -> **零脚本声明式单向托管 Solid 方案** |
| **#9 远程社交+子集** | 未查外部 API 限制，把原案磨平成 Slack 发歌群/会后留堂 | 严守子集仅评 #2/#5/#7，实查 Spotify 2026 API 5 人硬上限，拒绝磨平锋芒 -> **全灭 + 瓶颈地图** |

### 目录结构

```text
crucible/
├── SKILL.md           # 技能核心指令（90 行，零 harness 绑定）
├── evals/
│   └── evals.json     # 9 组跨领域与边界压测对照场景
├── README.md          # 中英双语说明文档
├── LICENSE            # MIT 许可证
└── .gitignore
```

### 设计说明

- **零 Harness 绑定**：Step 3 的红队机制仅通用描述“派一个独立上下文的 subagent”并内置无 subagent 环境下的同上下文降级路径，可无缝运行在 Claude Code、Antigravity、Cursor、Codex 等任意支持 `SKILL.md` 的代理环境中。
- **高信噪比剪枝**：遵循 `writing-for-agents` 编写原则，全文严控在 90 行内，所有迭代修订均由盲测暴露的真实摩擦驱动。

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
