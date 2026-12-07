---
---
# 自我进化智能体 · 持续跟踪

> 建档：2026-11-02 ｜ 本文件是**活文档**（跟踪维度现状 + 渠道 + 日志），每次跟踪后更新；详细数据见同目录的日期快照。
> 背景：从《AI技术热点全景扫描-2026-11-02》中立项，与 [[jev-system1-tracking]]（决策模型）并行跟踪。

## 为什么跟踪（核心判断）

- 自我进化智能体是 2026 年 agent 领域公认的未来方向：agent 从"被动调用工具"走向"从经验中持续改进自己"
- **两层结构**（立项时确立的分析框架）：
  - **载体层 = 常驻智能体（always-on runtime）**：7×24 常驻、跨会话记忆、多渠道交互——是自我进化的**基础**
  - **机制层 = 进化机制**：学习循环、技能沉淀、harness 自我改进——是自我进化的**本体**
- **跟踪原则（用户判断，2026-11-02 确立）**：载体层**产品换代极快**——OpenClaw 8 个月从"史上最快增长"到基本无人提起，接棒者为 Hermes Agent（爱马仕）、DeepSeek Harness 等。因此**盯范式迁移与进化机制，不盯单一产品**；单品热度只作为范式验证信号
- 进化路线共识：不碰模型权重、只进化外围（技能库、记忆、harness 程序）——API 模型时代唯一可落地路线

## 载体层换代史（活表格：新品出现即追加）

| 代际 | 产品 | 主体 | 时间 | 状态（2026-11-02） | 范式贡献 |
|---|---|---|---|---|---|
| 1 | OpenClaw | 开源社区 | 2026 初爆发（60 天破 React 十年星标纪录） | **已退热**：社区"不会成为真产品"讨论、替代品清单泛滥 | 证明常驻个人助手需求：本地运行 + Discord/iMessage/Slack 等既有渠道 |
| 2 | **Hermes Agent（爱马仕）** | Nous Research | 2026-02 开源，持续更新中 | 活跃（28.4k⭐ 4 月口径；v0.23.1 @11-10）；Hermes Cloud 付费托管常驻（11 月口径） | 内置学习循环（"首个"11-20 复核修正：与 GenericAgent 同月同期，公开提交证据后者略先约一周；Hermes 为首个广泛传播实现）：每 15 任务复盘、经验生成技能、两层记忆（MEMORY.md + FTS5 跨会话检索）——载体与进化机制首次大规模结合；商业化路径=官方托管常驻 |
| 2.5 | NanoClaw / NemoClaw 等 | 社区/NVIDIA | 2026 中 | 细分存续 | 极简（树莓派）/ 安全增强（NVIDIA 官方教程）等垂直方向 |
| 2.7 | **GenericAgent** | 开源社区（复旦 A³LAB × 深圳 Aquaintelling） | 2026-01 创建，持续日更 | 活跃（14.4k⭐ @11-18；arXiv 2604.17091 + 评测数据集随仓公开；第三方复现未见） | 与 2 代同赛道（开源常驻单品+内置学习循环）的最完整开源实证：3.3K 行种子自举技能树——运行时把执行路径固化 SOP 写入 L0–L4 分层记忆（L1 防写坏护栏）、反思由记忆系统触发而非用户；Lifelong AgentBench token 6.0x 优 OpenClaw（跨基准 2.9–3.9×，头条口径）；11-18 实测入表（[快照](2026-11-18.html)）。注：**学习循环公开证据早于 Hermes 约一周**（agent 自提交+SOP 落地 2026-01-29~31，vs Hermes 技能系统 2026-02-03 起——其仓 2025-07 建但 2026-01-08 前零学习循环痕迹；11-20 API 直查复核已决） |
| 3 | **DeepSeek Harness** | DeepSeek | 2026-10 v1.2 | 活跃 | **智能体编排/操作系统化**：Codex 与 Claude Code 作为子智能体插件、Git 工作树、思考翻译、Cordis 插件化四层解构 |
| 3.1 | dsh-superagent-prototype | DeepSeek | 2026-10-31 开源（MIT） | 活跃（研究原型） | 3 代载体官方常驻化：事件驱动常驻 coding agent（监听 GitHub/飞书→自动出 PR、可并行、"会主动干活更懂何时闭嘴"分寸规则）——编排 OS 厂商亲自下场常驻智能体 |
| 3.5 | **TechRadar（本课题实验管线）** | 自建（38服务器） | 2026-11-02 上线 | 活跃 | 载体替代实证：OpenClaw→dsh 架构的 API 模式先行（dsh 集成待二期）；日采集+Laya 影子初筛+DeepSeek 周报，全链路 systemd 化；**11-15 自主化路径立项**（[演进注记](2026-11-15.html)）：巡检/蒸馏/push 三环节从人工断点降级为 agent 闭环，判断资产显式化优先、载体后选 |
| ? | dots | OpenAI | DevDay 2026-09-29 发布 | 平台级变量 | 独立云电脑 + 4000+ 应用连接 + Astra 驱动；闭源平台派常驻智能体，已出 system card |

> 📌 2026-11-02 实录：OpenClaw（1 代）在 38服务器正式退役（系统级+用户级双单元均下线）——生命周期 2026 初爆红 → 11 月自建替代，全程约 10 个月，再次验证"载体换代快、盯机制不盯单品"。

## 跟踪维度与现状

| # | 维度 | 现状（2026-12-07） | 下次关注 |
|---|---|---|---|
| 1 | **载体层（常驻运行时）** | 无第 4 代信号，三路线在"常驻+自我改进"处合流：3 代 DSH 官方下场常驻化（dsh-superagent，10-31 MIT）；2 代 Hermes 托管商业化（Hermes Cloud）；平台派吸收学习循环（Managed Agents Dreaming）；插件生态大到长出 curation 基建（awesome-dsh-plugin 每日自动抓取+人工复核，11-12） | 第 4 代载体特征判定（编排 OS 常驻化 vs 平台吞并）；dsh-superagent 是否转正；dots 开放生态 |
| 2 | **进化机制（学习循环/技能沉淀）** | 🚨 第三深度（harness 自我改写）标准化收敛（[11-14 快照](2026-11-14.html)）：学术定名 Self-Harness（2606.09498，被引 111+）→ Lilian Weng 工程化长文（07-04）→ DSH 创造模式产品化（待验证）→ Claude Managed Agents Dreaming/Outcomes 平台原生；Hermes 学习循环仍是最完整开源实现；11-15 蒸馏散点 +2 经 11-18 核实修正（[快照](2026-11-18.html)）：智元 LIFE **部分实证**（感知-记忆前半环真代码+LoRA 权重，EDM 技能环 paperware，22★@11-18）；SkillAnchor **实体不存在**（合成失真第 4 例，撤——"格式级互通"正确锚点=arXiv 2608.14036 技能跨框架鲁棒性实证）；**首个可量化对照基准=EAT**（Berkeley Sky Lab，NeurIPS'26，arXiv 2610.36848；FlashInfer-Bench 47 负载 1.21x mean——**引用必带限定语：追加预算；匹配 $800 预算 0.72x 仍低于专家 kernel**）；11-18 实测：**WSP 权重直接编辑实证**（gpt-6-astra 无梯度改 Qwen-0.8B 权重 0.016%，MATH-500 7.9→48.1——"碰权重"从不可能变为实证通路；原"Astra"条目系周报改名）＋GenericAgent **实证**（运行时 SOP 固化+分层记忆，14.4K★@11-18；6x 系头条口径，跨基准 2.9–3.9×）；**11-20 watch 核查：WSP 成 arXiv 子领域**（[快照](2026-11-20.html)——11-16~19 四天 ≥10 篇六路齐发：第三方复现/机制理论/架构学/基准 IWIBench/框架/域扩散；**大改小边界维持、小自改零复现无逆转**）；互通线新锚点 **SkCC**（2605.03353 v4，跨框架技能编译器+安全）；**11-23 W47 蒸馏合入：WSP 边界挂新线**（[快照](2026-11-23.html)）——arXiv 2611.21885（11-16，open 27B）**自改自身权重**+8 sessions 迭代，"自改自"首例候选（摘要级直查吻合）：**自改自≠复现大改小，单列新线**——大改小复现线边界维持（speechlab0210 无 push），原"小自改零复现"口径限缩为复现线描述；**11-29 全文核实+扩容：自改自成 8 天 3 篇爆发线，WSP 边界三线定形**（[快照](2026-11-29.html)）——2611.21885 全文坐实（Qwen3.5-27B Python 会话内读写自身权重张量、梯度封死、held-out +6.6pt、8 sessions 单调升、修复噪声损伤副本至 80%+（写入自己的值非还原原件）、**规模涌现仅 27B 成功小尺寸自毁**）；**同周制衡 Self-WSP 2611.28833**（Qwen3.5-0.8B 自改 GSM8K 11.8→62.2，但**随机搜索可比拟、模型不理解自己的编辑**——"涨分"≠"推理自改"；引用纪律：引 21885 必并引 28833，同 EAT 限定语先例）；第三例 Self-Upgrading Embodied 2611.31117（27B 具身"夜修"，与规模涌现口径互证）；三线=**大改小（复现线维持）/ 自改自（3 例主张-反例并存）/ 确定性免 LLM（2611.34612 候选线）**；**11-30 W48 蒸馏合入**（[快照](2026-11-30.html)）：**Perplexity Brain 自改进技能产品级实证**（官方博客 11-18：会话经验→自动写/更新技能，生产数据 9-04~11-14 期间 10 万+ 更新/3 万+ 个人技能——深度 1 首个产品级案例，合入核实置信度中→高；仍 per-user 个性化、无开放格式，"技能市场"判断维持）；技能线散点 +2（Evolve Where It Matters 轨迹→skill 修订、EvolveMAS 多 agent 编排自进化）；验证/评测两翼学术化（DoppelVet 比较安全验证 + SEABench 内生失准基准——单篇无采纳信号）；**12-02 周中清偿专题**（[快照](2026-12-02.html)，11-30 挂账 8 项全清）：**WSP 三线证据等级上移**——21449 全文（F3 读权重=读输入层、F4 纯权重审计浅而可行、GPT-6 简单编辑在单随机编辑分布内）；28833 全文精化（**随机对照数据集依赖：GSM8K 打平、MATH500 自编辑显著胜**；涨分主通道=止循环——原模型 90% 题目答不完，与 21432/MIT 帖统一；"真自改"重定义为**模型规模×编辑接口二维**，非单纯规模线）；IWIBench 官方横评清偿（**无人过十目标**：structured response 11 配置恒零；6.1-sol 0.4601 居首、Astra 0.4356、GLM 5.3 九族全零——"等周报"策略对 arXiv 子领域失效实证，日扫词表 +intra-weight injection）；34612 谨慎维持候选不立线（单作者摘要堆大数，W50 无响应即降级）；**技能同族成线**（14036 锚定 65.7%/34398 同操作块不可互换——伙伴特化；工程解=编排分步调用）；SkCC 互通线升级子领域（11 引+ACM CAIS 2026 workshop 接收，降频低频扫）；Perplexity 技能三层厘清（custom 层开放 Agent Skills 格式但 project-scoped，分发层仍缺——市场判断维持）；**12-07 W49 蒸馏合入**（[快照](2026-12-07.html)）：WSP 子领域测绘进入**第二阶段"自我拷问"**——周报 #3 五篇（三测绘+证伪/边界各一）同批；其中 "Do We Really Need an LLM for WSP" 经合入 arXiv 直查=**2611.34612 同物跨周重复**（C6 纪律②，W45 EAT 同型，非新增量）；**TrojanMaxxing（11-20，arXiv 实证）=WSP 武器化第二例**（One-shotting VLM Backdoors，与安全课题 27920 并列攻击侧——WSP 能力与投毒面同源增长）；技能线转向"机理拷问"（Waiting for Gödel 递归自我改进可证伪拷问 12-03 + When Skills Fail to Compose 入媒体可见层）但**跨项目循环协议/技能格式仍未现**——范式酝酿期维持；第 4 代连续第七周无产品级证据 | "Self-Harness"为标准检索词；框架采纳（LangChain 内置？）；技能市场/共享机制——**Perplexity 两个具体信号点**（12-02 细化：①Brain personal skills 可否导出/转入 API custom 格式 ②custom 跨 project 共享机制）；SkCC 子领域低频扫（SIGIL/SkillEffect 后续+工业采纳）；FWSP 34612 二次观察【W50 判定——12-04 捎带：v3 已出（updated 12-02，+OpenWSP v8/WeightBench TR02-LOOP 交叉评测 0.373>Opus 5.5 0.284），"版本响应"算不算社区响应待判；代码仓仍未兑现，无则降级；**12-07 注记：该篇以"Do We Really Need an LLM for WSP?"题名再现于 W49 周报 #3（同物跨周重复），周报二次出现是否计入社区响应一并判**】；WeightSpaceBench/2611.27920 已清偿交接（12-04，[安全课题快照](../安全风险跟踪/2026-12-04.html)）——真身 **WeightBench 2611.18553**（"WeightSpaceBench"系会话速记名拼接失真，非周报失真不入 C6 计数；负结果基准，READ track 含找后门任务）+ 27920 v2（12-03 更新）入安全课题"权重层攻击面"线；自改自线"规模×接口"二维观察（21885/28833 并引纪律维持）；**W49 周报 arXiv 覆盖率首验通过（12-06 🟡 验收：因果链闭合，W47 仅 1 条→W48 零条→W49 ≥14 条且 HN 周榜零 WSP 条目）——观察项建议结项待拍板**；W49 蒸馏合入完成（12-07，两项新校验首验通过）；WSP 论文群其余四篇 arXiv 号补录入案（验收已逐字实证，号待录）；TrojanMaxxing 代码/复现（攻击侧第二例归安全课题判定）；技能散点补录（SePO 带号/特权回顾蒸馏/TACO/ManimAgent 带原提交日）与"Waiting for Gödel"跟进；**watch ②⑥ 设错复核【优先·第三次顺延，再不处置即显式降级】**；CodeEvolve 深度博文【优先·第三次顺延，下轮无则降级】；第 4 代判定（连续第七周无产品级证据） |
| 3 | **Harness 自我进化研究** | 锚点文献确立：Self-Harness（2606.09498）三段循环（失败挖掘→harness 提案→回归测试）；EvolveNet（2608.04968）；self-evolving-agent-patterns（1000+ 模式）；Raven（EverMind，repo 6.2k★@11-18 + arXiv 2609.33439）：**离线 harness 进化（验证器门控）实证偏强 2.5/3**（HarnessBank 七基准 held-out），"L3 数字生命"系通稿自设话术 0/3——11-02 挂起关闭；HyperVolve 融资（待证实）；EvoGroup 部分实证（11-18：论文 arXiv 2611.03868 真实——群聊记忆垂直域的 Self-Harness 变体、无回归门，但**代码未兑现**且周报"群体互进化"系误读，仅作限定用途旁证）；Verify by Doing（arXiv 2611.15276，11-11，W47 蒸馏录入）——执行/评测协同进化、无需外部 ground-truth 的自改进回路，Self-Harness 三段循环同族（单篇方法论文，非标准化信号）；**W48 录入：DoppelVet**（比较安全验证，arXiv 实证）**+ SEABench**（内生失准基准，真名已录）——学习循环的"验证回路/漂移评测"两翼学术化，与 SFR-AutoR&D 证据门控、Raven 验证器门控的工程惯例侧对应（均单篇无采纳信号） | Self-Harness 复现与主流框架采纳；Raven 独立复现/同行评审（自报口径）；EvoGroup 代码兑现复查（低频） |
| 4 | 平台厂商 | OpenAI dots（常驻+云电脑）；**Claude Managed Agents 已长出学习循环（Dreaming 持续学习 + Outcomes 自验证，官方文档）——watch 命中，但在平台层非 skills 层**；**百度伐谋**（"Famou"系拼音转写，11-20 官方核实——自我演化**决策智能体**：进化计算+运筹域，1.0=2025-11/2.0=2026-05 商业落地实，"3.0"版本号未证实）；**Salesforce SFR-AutoR&D**（11-11 官方实证，[11-20 快照](2026-11-20.html)——生产 embedding 模型自主改进：nDCG@10 +6.13、80h 周期、证据门控+人工约束，平台吞并线首个人工核实级案例）；Manus、Claude Cowork 等 | Dreaming 出研究预览后的采用数据；skills 层是否跟进学习循环；dots system card 安全边界；CodeEvolve 深度博文（Salesforce 预告）；伐谋 3.0 版本号核实（低频） |
| 5 | 学术线 | 2026-06 系统性 survey（Model-Centric → Environment-Driven Co-Evolution）；harness 进化成为新分支 | 顶会专题；世界模型（Genie 4）作为进化训练场的交叉 |
| 6 | 安全与治理 | 常驻代理权限事件（Meta Muse 读私信→苹果收紧 macOS FDA）；"代理攻击面"（认证/审计/权限分级） | L3 级自主性的治理框架；常驻代理的权限最小化标准 |
| 7 | 与决策模型交叉 | 决策模型（Jev 生态）可作 harness 内高频门控组件；RLCD²（决策前简短推理）与 harness 进化同构 | 决策层进入主流 harness 框架的案例 |

## 跟踪渠道

| 类型 | 入口 |
|---|---|
| GitHub | [NousResearch/hermes-agent](https://github.com/nousresearch/hermes-agent) ｜ [AFunLS/self-evolving-agent-patterns](https://github.com/AFunLS/self-evolving-agent-patterns) ｜ [Zhang-Henry/CoEvoSkills](https://github.com/Zhang-Henry/CoEvoSkills) ｜ DeepSeek Harness 官方仓库（待锁定） |
| arXiv | 搜索：`self-evolving agent` / `harness evolution` / `agent skill learning` / `continual agent learning` |
| 厂商 | OpenAI（dots system card）｜ Anthropic（Claude Code skills/changelog）｜ Nous Research 博客 ｜ DeepSeek |
| 社区 | r/AgentsOfAI、r/selfhosted、Hacker News、宝玉等中文博主、CSDN/知乎（DeepSeek Harness 解析多为中文首发） |
| 综述锚点 | [Self-Evolving Agents: The Emerging Stack](https://blog.agihouse.org/posts/self-evolving-agents-the-emerging-stack-and-field-insights) ｜ [Vellum: OpenClaw Alternatives](https://www.vellum.ai/blog/best-openclaw-alternatives)（换代风向标） |

## 快照日志

| 日期 | 快照文件 | 要点 |
|---|---|---|
| 2026-11-02 | [2026-11-02.md](2026-11-02.html) | 建档：两层框架（载体/机制）+ 载体换代史（OpenClaw→Hermes→DS Harness→dots）+ 现状基线 |
| 2026-11-08 | [2026-11-08.md](2026-11-08.html) | W45 周报蒸馏（标题级待证实）：「学习循环标准化」watch 首次密集命中但均为散点（Astra 权重级/EvoGroup harness 级/GenericAgent 技能级）；编排 OS 化基建同批出现（Amazon Infinity/Rivet/Temporal）；Astra 为反共识信号（碰权重，粒度待核）；HyperVolve 大额融资；国内通稿两条待验证 |
| 2026-11-14 | [2026-11-14.md](2026-11-14.html) | 🚨 第三深度（harness 自我改写）标准化收敛：Self-Harness 定名→Lilian Weng 工程化→DSH 创造模式（待验证）→Managed Agents Dreaming/Outcomes 平台原生；载体层 dsh-superagent（3 代官方常驻化，10-31 MIT）+ Hermes Cloud（2 代托管商业化）；无第 4 代信号，三路线在"常驻+自我改进"合流 |
| 2026-11-15 | [2026-11-15.md](2026-11-15.html) | W46 蒸馏（无 🚨）：学习循环标准化散点 +2（智元 LIFE、SkillAnchor 跨模型技能互通）；首个可量化对照基准 Self-Reorganising 1.21x 超 FlashInfer（通稿类主张以此为尺）；平台吞并线三案例强化（百度 Famou 3.0/Salesforce R&D Agents/IBM+微软）——第 4 代判定证据继续偏向"平台吞并"但无产品级实锤；GenericAgent/EvoGroup 实测第三次顺延 |
| 2026-11-17 | [2026-11-17.md](2026-11-17.html) | **点位 4 首期人工合入**（W46 蒸馏 agent 草稿 `ebe9d32` 产出 11-17、审合入 11-20）：事实集与 11-15 人工快照一致（无新事实），价值=agent 侧判断结构 + GAP-1/2 修复实证（四次顺延链数出、判断带 11-08 出处、watch 未命中如实记录）；合入时应用 11-18 修正清单（SkillAnchor 撤、EAT 真名+限定语、LIFE 收窄、GenericAgent 入表 2.7 行）并修两处已知瑕疵（基线语义、.html 链接）；🚨 提议复核=不采纳 |
| 2026-11-18 | [2026-11-18.md](2026-11-18.html) | **B 线欠账全清专题**（两波 7 实体全验：三仓四顺延红线 + W46 条目/Raven 尺子各二顺延同日清）：Astra=周报改名→真身 **WSP 权重直接编辑实证**（反共识通路打开，两重降速随行）；GenericAgent **实证**入表 2.7 行；EvoGroup 部分实证（代码未兑现）；LIFE 部分实证（技能环 paperware，归类收窄）；**SkillAnchor 实体不存在**（失真第 4 例，撤）；Raven 双层拆分（"L3"通稿 0/3 / 离线 harness 进化 2.5/3，11-02 挂起关闭）；1.21x 尺子真身=EAT/Berkeley（够格，引用必带"匹配预算 0.72x 低于专家 kernel"限定语；且与 11-08 W45 #4 同物跨周重复）。**累计实体级硬失真 4/7**——rubric C6 当日立项当日两验，另获 API 直查/同物异名两条方法纪律 |
| 2026-11-23 | [2026-11-23.md](2026-11-23.html) | **W47 蒸馏·agent 首次生产运行合入**（点位 4 第 2 期：草稿 `b528ba6` 03:01 产出，全回路 40s/59.2 万 tokens 一次过，非演练）：无 🚨；**WSP 边界挂新线**——arXiv 2611.21885 open 27B 自改自身权重="自改自"首例候选（**自改自≠复现大改小，新线登记**，完整改写待全文核实，11-22 拍板承接）；W47 综述条目双失真（改名+虚假最高级，累计硬失真第 5 例）置信度高→低；Verify by Doing 入第三深度方法线；第 4 代连续第四周无产品级证据。三重核对修正草稿两处：误清偿 1 处（Salesforce 线后续恢复开放）、漏挂起 1 处（2611.21449 全文口径补录）——"合入不是纯搬运"W47 再实证 |
| 2026-11-20 | [2026-11-20.md](2026-11-20.html) | **watch 线低频检查 + B 线非优先项清偿专题**（API 直查+官方页原文，C6 纪律首次全流程实操）：**WSP 成 arXiv 子领域**——11-16~19 四天 ≥10 篇六路齐发（首个 arXiv 第三方复现 2611.21449（Opus 5.5 亦能写权重）、绕圈修复机制理论化 2611.21432、架构学 22055、基准 IWIBench 2611.08647（大改小范式）、框架 WeightCode、域扩散 VLM/扩散/材料/真拖拉机、伦理安全面 24330）——**大改小边界维持、小模型自改零复现无逆转**；互通线新锚点 **SkCC**（2605.03353 v4，跨框架技能编译器+安全）；**第二波 B 线全清**：Salesforce R&D Agents=**SFR-AutoR&D 官方实证**（生产模型自主改进 nDCG@10 +6.13/80h，证据门控——平台吞并线首个人工核实级）；"Famou"=**百度伐谋拼音转写**（归类收窄：进化计算决策智能体非 LLM 学习循环，"3.0"未证实——改名失真第 3 形态：音译回写）；"首个内置学习循环"归属已决（公开证据 GenericAgent 01-29~31 早于 Hermes 02-03 约一周，同月同期）；EvoGroup 代码仍未兑现、Raven 无复现评审（均无变化）。同日点位 4 首期合入见 [11-17 快照](2026-11-17.html) |
| 2026-11-29 | [2026-11-29.md](2026-11-29.html) | **自改自线全文核实+扩容专题**：2611.21885 全文坐实（Qwen3.5-27B 会话内读写自身权重、梯度封死、held-out +6.6pt、8 sessions 单调升、修复噪声受损副本至 80%+、规模涌现仅 27B 成功——大改小 vs 自改自系作者自己划线）；**同周制衡 Self-WSP 2611.28833**：0.8B 自改 GSM8K 11.8→62.2 但**随机搜索可比拟、模型不理解自己的编辑**——"涨分"≠"推理自改"（引用纪律：21885 必并引 28833）；第三例具身夜修 2611.31117；确定性免 LLM 2611.34612 候选——**WSP 边界三线定形**。同日管线修复：collector arXiv 日扫源上线（11-23 拍板当日实施，首版 days=2 因官宣滞后返工→5，实跑 +15 条含 W48 周报漏掉的 WSP 5 篇）+ W48 验收 ✅（C6 抽样 8 条 7 实证+1 弱失真 GLM-5.4"首个"缺限定，方法纪律⑤ arXiv https+L 入 rubric）；顺延清偿两项（21885 全文核实【优先·顺延1】/watch-素材窗口对齐） |
| 2026-11-30 | [2026-11-30.md](2026-11-30.html) | **W48 蒸馏·生产运行第 2 次合入**（点位 4 第 3 期：草稿 `dc9790d` 03:00 timer 触发产出，48s/71.3 万 tokens 一次过，无 🚨）：**Perplexity Brain 深度 1（技能沉淀）产品级实证**（合入核实置信度中→高：官方博客 11-18，会话经验→自动写/更新技能，生产数据 10 万+ 更新/3 万+ 个人技能；仍 per-user 无开放格式——"技能市场"判断维持，新挂"技能格式开放性"观察）；DoppelVet+SEABench 验证/评测两翼学术补位；技能线散点 +2（Evolve Where It Matters 轨迹修订/EvolveMAS 多 agent 编排）；第 4 代连续第五周无产品级证据（PrismShadow 低置信候选不入换代史）。三重核对：勘误 4 条承接良好、无误清偿无漏挂起（11-29 专题无下次关注节，顺延以 11-23 为基+1）；两项 🚨 复核点：①Perplexity 核实不升级 ②WSP 主源切 arXiv 日扫**建议采纳待拍板**；Karpo 73.9 分数挂 Jev 待核 |
| 2026-12-02 | [2026-12-02.md](2026-12-02.html) | **W49 周中清偿专题（11-30 挂账 8 项全清+工程 2 项）**：三个顺延红线全解除——21449 全文（F3/F4 到手：读权重=读输入层、纯权重审计浅而可行）、IWIBench 直查清偿（官方 RESULTS.md：**无人过十目标**，6.1-sol 0.4601>Astra 0.4356>…>GLM 0.0135）、SkCC 升级子领域（11 引+workshop 接收，降频）；28833 全文精化（**随机对照数据集依赖**+止循环主通道+规模×接口二维）；34612 谨慎不立线；技能同族成线（14036+34398：锚定/伙伴特化/编排解）；Karpo 73.9 回源（中→高，与 GLiDE 并列，0.4.1@11-12 板）；Perplexity 三层厘清（custom 开放格式 project-scoped，观察项细化两点）；CodeEvolve 仍预告。工程：validate_draft 标题日期校验上线（pytest 32 过）+spec 输入清单+试点日志+日扫词表 +intra-weight injection（放权一期首动作） |
| 2026-12-07 | [2026-12-07.md](2026-12-07.html) | **W49 蒸馏·生产运行第 3 次合入**（点位 4 第 4 期：草稿 `95410ac` 03:01 产出，61.5 万 tokens 一次过，无 🚨；**两项新校验首验通过**——标题日期=产出日、试点日志入输入清单）：WSP 子领域进入测绘第二阶段"自我拷问"（周报 #3 五篇：三测绘+证伪/边界各一）；**"Do We Really Need an LLM for WSP"=2611.34612 同物跨周重复**（合入 arXiv 直查核实，C6 纪律②，确定性免 LLM 线不立线维持候选）；**TrojanMaxxing（11-20 实证）=WSP 武器化第二例**（与安全课题 27920 并列攻击侧）；技能线"机理拷问"（Waiting for Gödel 12-03+When Skills Fail to Compose 媒体层）但循环协议/技能格式仍未现；第 4 代连续第七周无产品级证据（快照链核实：11-23 四→11-30 五→12-02 六→本周七）。三重核对：勘误 7 条（2 应用+1 置信度修正+2 路由 Jev+2 合入补安全）、无误清偿无漏挂起、拍板承接（WSP 辅助源口径✓/"授权归因失效"合入补）；跨课题挂账：Jev（OpenJev 三仓/SafeMind）+安全（GGUF 工具链层/CIRG/授权归因 watch） |

## 更新约定

1. 每次跟踪：新增 `YYYY-MM-DD.md` 快照 + 更新本 README（现状列、换代史表、快照日志）
2. star 数等时效数据必须标注日期；厂商通稿口径（如 Raven）标注"待验证"
3. 重大变化（第 4 代载体出现、学习循环标准化、平台开放/吞并生态）在快照开头用"🚨 变化"标出
4. **单品退热不算新闻，范式迁移才算**——换代史表格是本课题最核心的资产
