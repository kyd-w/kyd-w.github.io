---
---
# Agent 范式演进 · 持续跟踪

> 建档：2026-10-12 ｜ **活文档**（工作假设 + 演进时间线 + 跟踪维度 + 可证伪信号 + 日志），每次跟踪后更新
> 定位：**伞形文档**——横跨 Jev（决策层）/ REA（工具中间件）/ AgentRQ（控制平面）等专项跟踪之上的范式级综合；专项细节见各专项目录，本文只记范式级变化
> 建档动机：2026 下半年 Jev、REA 相继爆火，范式处于升级关口——需要一个持续校正的对照系，判断"当前的判断"还有多久有效期

## 工作假设（当前范式判断，2026-10-12 版）

下一阶段垂直领域 agent 的三特征范式：**快（决策分层）、瘦（LLM 退场）、可验证（证据与校准）**。

1. **快**：高频小决策（路由/分类/门控）从 LLM 挪入独立决策层——弱形式是确定性规则（现在就能做），强形式是 Jev/Laya 类校准决策模型（成熟后换芯）；弱形式是强形式的接口
2. **瘦**：LLM 从运行时依赖降级为**开发时依赖 + 异常处理器**——"编译，而不是解释"：开发时 LLM 生成 playbook/skill/脚本（可复用资产），运行时只在 playbook 未命中的新情况兜底
3. **可验证**：快和瘦没有信任只是便宜地犯错——Jev 的校准概率、REA 的证据契约、playbook 的验证命令是同一件事的三个面；分层升级架构能部署的前提是每层自带验证回路

由此推导的**分层升级架构**（escalation architecture，与 SRE 自动化修复同构）：

```
Tier 0  确定性执行：playbook 命中 → 执行 → 验证        （无 LLM，绝大多数流量）
Tier 1  快速决断：路由/分类/置信度（规则 → Jev 类模型）   （毫秒级，微量成本）
Tier 2  LLM 推理：新情况根因分析                        （贵，按需）
Tier 3  人工断点：危险操作审批（HITL，AgentRQ 验证的模式） （最贵，例外）
设计目标：让流量死在低层，LLM 和人都是异常处理器
```

配套判断：**资产类别从"模型"转向"编码后的专家经验"**（skill/playbook 资产化）；价值从 harness 编排层（最薄、最先商品化）向上（方法论编码）和向下（确定性内核+决策层）迁移。

## 演进时间线（粗粒度，待逐期校正）

| 阶段 | 时间 | 主导形态 | 标志 |
|---|---|---|---|
| LLM 即运行时 | 2023–2024 | 每个动作一次模型调用；chat/插件形态 | API 生态 |
| Harness 时代 | 2025–2026 上半年 | "agent = LLM + 工具 + 循环"，人人自建 agent 框架 | openclaw/picoclaw 生态；各家 harness 竞赛 |
| 平台商品化 | 2026 上半年– | Claude Code/Codex 等平台 agent 把 harness 做成标配，独立 harness 生存空间归零 | openclaw 逐渐无人提及——不是失败，是被吸收 |
| **中间件/分层时代（当前）** | 2026 下半年– | 栈拆分：决策层（Jev 09-15 发布）/ 工具方法论中间件（REA 10 月爆发，131k⭐@10-12）/ HITL 控制平面（AgentRQ）；LLM 退居生成与规划两极 | 本文档的跟踪对象 |

## 跟踪维度与现状

| # | 维度 | 现状（2026-10-12） | 下次关注 | 专项 |
|---|---|---|---|---|
| 1 | 决策层 | Jev 闭源 early access；开源对标 Laya/Von/kev 竞速 | 主流框架原生集成决策层的首个案例；Laya 大版本 | [Jev跟踪/](../Jev跟踪/README.html) |
| 2 | 工具/方法论中间件 | REA 爆发验证"存量工具 MCP 化 + skill 方法论编码"模式；x64dbg-MCP 等同类涌现 | MCP 包装器自动生成；更多垂直域出现 REA 同构者 | [REA 调研](../2026-10-12-REA-逆向框架调研.html) |
| 3 | HITL 控制平面 | AgentRQ（MCP+ACP 双协议，55 agent 接入）；平台原生审批功能在挤压其空间 | ACP 协议采纳度；平台是否原生收编审批/通知 | [AgentRQ 调研](../2026-10-12-AgentRQ-项目调研.html) |
| 4 | 平台 agent 能力 | Claude Code/Codex 持续吸收 harness 功能——商品化的持续来源 | 平台是否开始收编决策层/工具层（若是，中间件窗口收窄） | — |
| 5 | skill/playbook 资产化 | skills.sh 分发、AgentRQ distributed skills、REA skill 各自为政 | 出现标准或市场（= 资产类别转移完成的标志） | — |
| 6 | 验证/评测基建 | 散点（Jev 校准概率、REA 证据契约、各家 eval） | 独立验证基建项目起飞（脱离 LLM 运行的前提） | — |
| 7 | **非线性爆点（异轨突破）** | Jev 是样本：与既有发展思路完全不同、直接改写范式方向；12-16 候选"语音×computer use×常驻"经 12-18 拍板立为维度 8 | 见下方"范式漂移风险" | — |
| 8 | **语音×computer use×常驻（实时多模态操机）** | 立项（2026-12-18 用户拍板）：两周三厂商密集到位——Astra persistent mode+原生音视频（12-11）/dots 全球开放（12-14）/Skydive 实时操机（12-14，GPT-6.1 Terra：实时视频流替代截图循环·17×/26× 响应·OSWorld 11→2min 持平·Fastest ~300cpm）；交互形态从"托管后离开"转向"实时协作、可随时打断"（用户输入恒优先） | Windows 版扩容；Google Gemini 后台 agent/DeepSeek V4.1-Flash CUA 同类节奏；额度经济学（Pro500 Fastest 仅 2.7h/w）演化；独立测速（现全为 OpenAI 自测口径） | [报告](../Astra-Skydive跟踪报告-2026-12-18.html) |

## 可证伪信号（建档时的预测，逐期打勾/打叉）

| # | 信号（若范式判断正确，应观察到） | 状态 |
|---|---|---|
| 1 | 决策层模型被主流 agent 框架原生集成 | ⏳（11-08 边缘证据待核：Pydantic AI 等原生集成 MCP/OpenTelemetry、Google System One 进 A2UI 管线；11-15 候选证据强化：Google Gemini Decisions API 官方上线并宣称 LangChain 集成——[官方源已核](../Jev跟踪/2026-11-15.html)，集成深度待核；12-14 W50：Spring AI Agent/Gemini 平台原生编排治理层多点——⚠️ 同批 Microsoft Agent Framework 条目经验收 C6 注记：SK+AutoGen 合并官宣系 2025-10，本周条目旧文新炒候选，未见证伪/证实增量） |
| 2 | skill/playbook 出现标准或市场 | ⏳（11-08 强化待核：cloudflare/security-audit-skill 周增 9,155 星；11-15 高置信强化：google/skills 官方集合 +1,933★/wk 与 addyosmani/agent-skills +3,502★/wk 同周高速起量——平台方+社区双线，star 口径待核；12-14 W50：Claude-BugHunter 安全技能包 +8k★/周量级〔TrendShift +10,451/周报口径 7,983 双口径，验收 C6 实证〕——攻防侧高热，非标准/市场信号） |
| 3 | CLI 工具原生带 `--agent`/MCP 出口；MCP 包装器自动生成 | ⏳（11-15 待核：vercel-labs/agent-desktop 周增 6,414★——computer use CLI 原生出口候选） |
| 4 | 评测/验证基础设施开始热 | ⏳（11-08 苗头待核：MaxxBench 质疑 DeepSWE 分数真实性；11-15 强化待核：AWS 开源 UAEF 跨框架评测框架（含防 prompt injection）；评测可信度议题群成形——基准饱和研究+MaxxBench 同批；12-14 W50：Nature 多 agent 通信架构信息变异可证伪评测〔标题级〕） |
| 5 | harness 类项目（openclaw 同类）衰退加速 | ⏳（11-08 旁证待核：Amazon Infinity/Rivet/Temporal AI GA 挤压独立 harness 空间；12-14 W50：**首获学术侧证据（标题级待核）**——Freehand"The Bitter Lesson Comes to Agent Harnesses"（过度工程化 harness 反削 agent 智能）+harness 活锁/回滚竞态工程失效样本） |

**证伪条件**：若 2–3 个季度内多数信号未出现、且平台 agent 一体化吞掉决策与工具层，则"分层中间件"假设不成立，范式走向平台一体化——届时本文档改写为平台范式跟踪。

## 范式漂移风险（对"明年落地"类计划的评估框架）

对长周期落地的计划，核心风险往往不是能力与眼光，而是范式演进速度：Jev 这种异轨爆点可能直接改写方向。

层的**衰减速度**不同，计划的耐久度 = 其假设所在层的耐久度：

| 层 | 衰减速度 | 对 2027 落地计划的含义 |
|---|---|---|
| 模型能力 | 周 | 任何押注具体模型能力的假设默认一年内过期 |
| Harness/编排 | 月 | 已被商品化，不可作为价值锚点 |
| 协议（MCP/ACP） | 季度 | 可依赖但需松耦合 |
| **方法论/领域专家编码** | **年** | 唯一值得重仓的层；且编码过程无捷径（冷启动即护城河） |

评估动作：把计划的价值假设按层拆开——若主要价值坐在快衰减层，范式漂移风险不可控；若能沉入慢衰减层（垂直方法论资产、验证回路），则范式变化反而是利好（每次范式升级都在抬高方法论资产的需求）。

异轨爆点（维度 7）的监测口径：**会改写分层结构本身**的事件——新模型类别（Jev 式）、协议范式更替（MCP 之后）、交互形态变化（agent 数量级跳跃）、硬件/成本结构突变。出现即触发本工作假设的全量复审。

## 跟踪渠道

| 类型 | 入口 |
|---|---|
| 专项 | [Jev跟踪/README.md](../Jev跟踪/README.html)（含其自有渠道表） |
| GitHub | awesome-decision-models ｜ morluto/rea ｜ agentrq/agentrq ｜ GitHub Trending（周扫） |
| 社区 | Hacker News（Show HN 是中间件爆点的先导指标）｜ r/LocalLLaMA ｜ X（Austen Allred 等）｜ 国内：53AI/开源中国/腾讯云开发者 |
| 官方 | Anthropic/OpenAI/Google 的 agent 平台更新日志（维度 4 的主信源） |

## 更新约定

1. 每次跟踪：更新"跟踪维度与现状"列 + 可证伪信号状态 + 时间线校正，并在日志记一行；重大范式事件在日志用 🚨 标出
2. 信号打勾/打叉时必须注明证据链接；单一来源标注"待证实"
3. 工作假设本身被挑战时：不直接改写，先在日志记录挑战证据，两次以上验证后再修订假设版本号
4. 与专项跟踪的关系：专项记细节（如 Jev 的价格/延迟数据），本文只记范式级变化（如"决策层首次被框架原生集成"）

## 日志

| 日期 | 事件 |
|---|---|
| 2026-10-12 | 建档：从 Jev/REA/AgentRQ 三专项综合出三特征范式假设（快/瘦/可验证）+ 分层升级架构 + 5 条可证伪信号 |
| 2026-10-12 | 脱敏外发版：移除涉及个人项目背景的内容，范式判断与评估框架不受影响 |
| 2026-11-08 | W45 周报蒸馏（标题级待证实，详见 [Jev跟踪/2026-11-08](../Jev跟踪/2026-11-08.html)）：信号①②④⑤均获边缘证据但无链接核实，维持 ⏳；**证伪方向信号密集**——平台一体化收编决策/工具层（Snowflake 动态路由、Cisco Antares-3B、Amazon Infinity、Rivet、Temporal GA），若 1-2 个季度内坐实则触发工作假设全量复审；另新增风险面证据群：Agent 工具链安全事件（Langflow RCE、Claude Code 凭据泄露 1122 文件、Firecracker VM 逃逸、美监管首个 rogue-agent 框架）——支撑分层架构中验证回路层的必要性 |
| 2026-11-15 | W46 周报蒸馏：信号①获官方核实级候选证据（Google Gemini Decisions API 上线+LangChain 集成，[Jev 快照](../Jev跟踪/2026-11-15.html)）；信号②④高置信强化（google/skills 与 agent-skills 双线起量、AWS UAEF 开源）。**证伪方向第二批次**：平台收编决策层实质化——Google 亲自下场决策 API（此前 OpenAI/Microsoft），叠加 IBM+微软行业平台、LangChain $300M、百度 DuMate——按更新约定 #3 记录为对工作假设的第二次挑战验证，若下批次再坐实（平台吞掉决策与工具层的集成案例）则启动全量复审。「平台一体化收编」自本日起从风险观察升级为主动跟踪项 |
| 2026-12-14 | W50 周报蒸馏（标题级，部分经 W50 验收 C6 核实）：**平台收编信号①多点强化**——Spring AI Agent 类型安全编排图/Gemini 平台全生命周期/AWS Agent Tokenomics 开源；⚠️ Microsoft Agent Framework 条目经验收注记（SK+AutoGen 合并官宣系 2025-10，本周条目旧文新炒候选，不采作本周增量）；**信号⑤ harness 衰退首获学术侧证据**（Freehand"The Bitter Lesson Comes to Agent Harnesses"+活锁/回滚竞态失效样本，标题级）；信号② skills 攻防侧高热（Claude-BugHunter +8k★/周，C6 实证）但标准/市场仍未现；跨框架互操作痛点（LangGraph/CrewAI/Pydantic AI 横评/6 框架退款实验）+FCA 责任归属企业+Nature 通信架构信息变异评测——标准化/制度面/评测面素材。**证伪方向第三批次累积（按更新约定 #3 记录，未达全量复审触发线：无"平台吞掉决策层"的集成级实锤新增）** |
| 2026-12-16 | 官方一手核验（OpenAI/DeepSeek 公告直查）：**dots 12-14 全球开放**（Plus/Pro/全部 Business+EEA/UK/瑞士，Enterprise 默认开；9 月发布→12-02 进 Plus）——常驻 agent 成 ChatGPT 标配而非独立单品，证伪方向"平台一体化"线常驻 agent 侧实据（语音通话+自有云电脑+4000+ app+specialist dots 企业试点）；**DeepSeek V4.1-Flash-1214**（12-14）官方适配 Codex/Claude Code/OpenCode/DSH 调用 CUA——computer use 能力下沉到模型层、模型厂向 harness 生态供能；GPT-6.3 Astra persistent mode（>24h 独立工作）+原生音视频感知——"语音×computer use×常驻"两周内三厂商同时到位，**维度 7"交互形态变化"候选信号**（是否立观察待拍板） |
| 2026-12-18 | 拍板立项（用户："可以作为新维度跟踪"）：**维度 8"语音×computer use×常驻（实时多模态操机）"**——12-16 候选信号转正；首个立项样本 Skydive（12-14，与 dots 全球开放同日；**GPT-6.1 Terra 驱动非 Astra**，系统卡附录直查；实时视频流+流式音频 token 替代截图循环=架构级变化；17×/26× 响应·OSWorld 2.1 约 2min/任务 vs 人手中位 1.6h·准确率持平=提速来自管线非智能〔openagents 推断〕；两段式实时 safeguard+特定动作留人复审）；详见[报告](../Astra-Skydive跟踪报告-2026-12-18.html) |
