---
---
# Jev / System One 决策模型 · 持续跟踪

> 建档：2026-10-05 ｜ 本文件是**活文档**（跟踪维度现状 + 渠道 + 日志），每次跟踪后更新；详细数据见同目录的日期快照。

## 为什么跟踪（核心判断）

- 当前各 Agent 的底层竞争集中在 **LLM（生成/推理 = "慢思考"）**
- Jev 证明了独立的**决策层**（"快思考"：路由、门控、评分、校验、护栏）可以比 LLM 快 40–200x、便宜 100–400x，且类型安全、输出带校准概率
- 由此可能产生**新的 Agent 范式**：LLM 负责生成与规划，System One 模型承担高频决策——两层解耦、各自演进
- 跟踪目标：持续验证（或证伪）上述判断，重点盯**开源对标（尤其 Laya）**与**训练方法（RLCD 及开源复刻）**

## 跟踪维度与现状

| # | 维度 | 现状（2026-12-21） | 下次关注 |
|---|---|---|---|
| 1 | Jev 本体 | 1.14 状态澄清（11-14 官方博文核读）：1.14.0 于 10-14 以 jev-preview 发布、约一周后并入 jev-latest——无独立 GA 事件；`box` 类型=首个非 smart-if 类型（"决策之外"形态预告）；弃用政策出台（60/30 天警告）。**OpenRouter 份额硬指标首次入档：周请求 987M ≈ Top10 总量 97%、为第 2 名 146 倍**（10-08 数据口径）；Vercel"最快被采用"（11 月，待证实）；**Jev 1.16（12-16 发布，W51 验收回源一手坐实：`typesafe.ai/blog/jev-1-16`）——首个 LTSafe 长期支持模型**：24 个月支持保障（至 2028-12）+12 个月弃用预告+2026 内 5 折，$0.04/M 输入/64K 上下文；"6 决策模型中最快/准确率第 4"系第三方转述级待核；**LTSafe=决策模型进入企业级支持承诺阶段的品类信号**（"giant leap for prod"所指）——与 1.13（12 初）→1.14→1.16 的版本节奏并读：本体功能迭代放缓、企业保障层开始建设；vendor 源"采到未报"首例（12-18 扫到、周报漏报，勘误 5 补录） | OpenRouter 份额周环比（腰部 d1/Kev 4B 高增速能否持续）；box/1.15 生产化；私有化部署；**LTSafe 采纳数据（企业客户响应）与"最快/准确率第 4"评测回源** |
| 2 | **训练方法** | RLCD 论文已落地：arXiv 2609.29429（Just Ask Jev）+ OpenJev-RLCD 开源实现（2609.38850）+ RLCD²（AutoThink 2610.17309，决策前简短推理） | 开源 RLCD 管线与 Jev 的校准差距实测；RLCD² 是否成"难例慢通道"标准解法 |
| 3 | **Laya 专项** | 无新权重；迭代在运行时：0.3.11 加载快 10x → 0.3.13 TileLang GPU fast path → 0.3.14（10-08）新文档站；laya-serve 已 Jev 兼容；官方文档标注 label bias 限制；生态位从"唯一对标"变"开源第一梯队之一"。**11-04 首份自有实测**（[快照](2026-11-04.html)）：零样本双偏置——中文问题保守漂移全糊待定、英文问题字面偏置误报；Pi4B 热启动 2s/条；结论=边界问题非知识问题，LoRA 校准（数百条级）可解，无需 RLCD 全量；影子样本积累至 301 条（@11-08）；**11-14 弱零样本获外部交叉验证**（第三方长文：零样本 ~0.362 近随机，与自有实测同向）；receptron JS/TS 集成长出 | **11-16 影子期评估**（命中率/ECE）定 LoRA 校准路线；是否跟进多模态（已落后 Clef-omni/d1-omni 半拍）；0.3.x→0.4/1.0 信号；昇腾路线 |
| 4 | 其他开源对标 | 品类爆发：Cloudflare Clef/flash/omni（Apache-2.0 + 完全 Jev 兼容）、AWS Strands Decider 2B（含数据全开）、pplx-decider 27B、Liquid d1/d1-omni、kev 家族化（0.5B–9B）、StartLux-Decision（中国，HF 开源榜一，待证实）、Jiwo（sub-1B 第一）、Ollaya 本地运行时；11-08 蒸馏（待证实）：Baseten joey-1（2B/$0.01/M）、Liquid d1-2B、Sarvam Prism（开放权重）同批入场，价格战进入 2B 段位；**Karpo-Decision-31B**（W48 周报条目；**12-02 回源完成，置信度中→高**：HF 官方模型卡 MachinePulseAI/karpo-decision-31B"Full score 73.9, rank #1, highest of 300 entries; Private tests 70.7"+多源一致——Reddit r/LocalLLaMA 确认**与 GLiDE 并列 #1**、benchlm.ai 快照第三名落后 0.9 分；限定语：**Decision Index 0.4.1 版 2026-11-12 板、维护者榜自报口径**；31B 基于 Gemma 4 31B 微调、94ms 中位延迟/单 GPU、零生成文本；GitHub 全家桶（karpo-browser/karpo-browserbench）实体实证。弱源警告（Facebook 群组，只记方向不采信）：公榜涨而未见域精度降——过拟合疑云）；**OpenJev 三仓复现生态（12-07 挂账，W49 周报 #7，验收 C6 实证）**：TheoLeeCJ/SemIf-OpenJev（5003★，自标"not affiliated with Jev or TypeSafe"）/ razorback16/openjev（814★，Jev-compatible System One server on DiffusionGemma）/ ekzhang/openjev-sglang（334★）——社区复现从单仓长成三仓梯队；**蚂蚁 LingDT-Decision-Fast-1.0（12-14 W50 验收 C6 官方多源实证）**——蚂蚁数科开源（官方 X @AntLingAGI，基于 Ling-3.0-tiny 后训练）：非自回归+混合线性注意力**单前向出决策**，四任务型（二判/单选/评分/原生信息抽取），100+ 语言，HF antdigital-ai org+**OpenRouter 免费路由**——**"国内大厂入场"观察项直接命中**（开源权重+免费路由双落地，官方级，与 StartLux 民间开源并列） | 头部收敛；Qwen3.5 基座 lineage 合规问题；StartLux 独立验证；**d3 系列待证实**（W47 验收挂账 11-23：仅两聚合站提及、HF API 无 d3-flash/d3-ultra 权重、归属"vLLM Semantic Router"非 Liquid——弱源，不可与已核实竞品并列，按 StartLux 先例处理）；Karpo 后续：Decision Index 滚动板位次变化（0.4.1@11-12 为时点值）；**OpenJev 主复现仓锁定**（三仓中谁成事实标准；与 StartLux 独立验证并列观察）；**LingDT 后续**（OpenRouter 免费路由对份额统计口径的影响；Ling-3.0-tiny 基座与校准指标细节） |
| 5 | 应用范式 | 基础设施化完成：vLLM/llama.cpp systemone 端点、Snowflake SQL 函数、Cloudflare Workers、Airflow/Camunda/Kestra 集成；TypeSafe schema 成为事实标准（类比 Chat Completions API）；11-08 蒸馏（待证实）：Snowflake 按复杂度动态路由、Google System One 进 A2UI 生成管线；**决策模型进主流安全产品官方实证（12-07 挂账，W49 周报 #8，验收 C6 官方双源）**：CrowdStrike SafeMind——Falcon Guardian 内 SafeMind decision models 规模化拦截恶意 prompt（官方博客《SafeMind Decision Models Catch Malicious Prompts at Scale》）+ NVIDIA Groq 3 LPX 加速该负载（CrowdStrike×NVIDIA 官方新闻稿）——"决策模型进安全判定层"观察项**直接命中，升现状**（低延迟/typed 输出特性与安全网关负载匹配的首个主流产品案例） | LangChain 等框架是否把决策层做成一等公民；国内工作流/低代码平台集成；SafeMind 采用规模/Groq 3 LPX 性能数据后续（12-07 新挂） |
| 6 | 学术与批评 | label-flip 实证（交换 yes/no 标签语义→准确率崩塌，Laya 已列为已知限制）；首个对抗基准（typed 输出被操纵时无可见异常）；共性弱点：数字/日期/序数；各家"第一"均为自选子集，独立评测缺位 | HF Decision Index 私有题机制（60%+40%）能否压制刷榜；独立对抗评测 |
| 7 | 产业信号 | **Google 入场（11-15 官方核实）：Gemini Decisions API——$0.1/1M 输入 + $0 输出计费、150-250ms、单次 1000 typed 问题、音视频/PDF 多模态，已上 OpenRouter+LangChain**；此前已有 OpenAI Decisions API 公测（10-06，$0.10/M，GPT-6 Luna 套壳）、Microsoft Decision-1（Foundry+OpenRouter）、Snowflake Decision 私有预览——三巨头齐下场，价格战打到计费结构；Perplexity Decider v1.3 公开训练/评测（待证实）；KDnuggets Jev 替代盘点（待证实）；国内大厂观望（"暂缓系理性选择"），开源侧 StartLux/InternLM 活跃；价值向平台/评测工具/编排层转移；11-08 蒸馏（待证实）：「Jev 低成本调用 Opus 达同等准确率、4 倍成本优势」获外部验证——**11-14 复查未检索到独立复现，继续挂起**；OpenRouter 已为品类设独立榜单 + CC BY 4.0 数据集（品类制度化完成）；**Decision Index 独立化多点强化（12-14 W50 验收实证）**——JevBench v1.6.1（Benchmark Heaven，自称独立于 TypeSafe AI，1500 decisions/1200 sealed；Show HN 榜 Jev 74.4/SemIf 73.1/djev 73.0）+ **Artificial Analysis Decision Index v1.0**（Jev 1.13=58 分领先 GLiDE/Microsoft-Decision-1=54）+ HF Jev Decision Index（multimodalart）**三线并立**——独立评测从单点长成多点格局；**GPT-6.3 Astra 12-11 发布**（OpenAI 官方实证；"比 Claude Fable 5.2 落后 1 分/每任务成本约 1/4"系媒体口径未核）；Amazon Ergo-1.0（1.1T 开放权重 coding agent 向，$1 输入/$3 输出/百万 token——底座成本结构变量）；**Nvidia 入场（W51 #1，12-15 发布，验收 C6 实证）**：Nemotron 3.5 Decision——8.49B 开放权重、Ministral 3 底座、128K、单次前向出决策概率（非生成）、RTX PRO 6000 中位 18ms、LoRA 可微调、AA Decision Index 66 分（orcarouter 转述级）——**主流（美）厂商入场决策层**（勘误 1：不挂"国内大厂"——该项已由蚂蚁 LingDT 命中，Nvidia 挂"决策层被主流厂商产品化"）；**赛道密度量化（W51 #2，Mornati 实测型博主长文）**：三个月 48 个决策模型、Laya/AWS Strands Decider 等可本地运行——副题 **"Jev Is No Longer Alone, and No Longer First"**（勘误 7：引用必带——"首个"归属需谱系核对，TypeSafe 之前是否有更早者待查）；**Laya-Vision 归属双线（W51 #3，勘误 2）**：社区 fork 线（GitHub r33drichards/laya-vision+HF 三 fork，SmolVLM-256M backbone ~201M，JevDirectory 收录）+ 官方线（pip `laya[vision]` extra/v0.6.0 CLI `--image/--audio/--video`，12-16 已核）——"多模态跟进"按双线记录，社区先行半拍、官方 CLI 兜底 | **48 模型清单与"首个"谱系归属核对**（Mornati 文内证据 vs TypeSafe 2026-09-15 发布时点）；**Laya-Vision 双线后续**（社区 fork 活跃度 vs 官方 vision extra 采量）；Nemotron AA 66 分与 LingDT/Karpo 的榜位并读（转述级待核） | **OpenRouter 榜单 google/gemini-decision-1 首周份额（最高优先）**；Jev 定价/计费结构响应；国内大厂入场**已实证（12-14：蚂蚁 LingDT，OpenRouter 免费路由）**——转 LingDT 份额/采用跟踪；Decision Index 独立化（**三线并立已现 12-14**：JevBench/AA/HF——盯方法论收敛与刷榜防御）；**watch ⑥"决策模型进主流 harness 案例"已并入本课题"决策模型进安全判定层"观察项（12-14 拍板）**——供给端单一口径跟踪（SafeMind 安全产品侧+未来 harness 门控侧）；「Opus 同准确率」独立复现；**「人工复核分流 8% vs Jev 50%」待核**（W47 周报自标数据、来源口径未核实——验收挂账 11-23，核实前不可作事实引用） |

## 跟踪渠道

| 类型 | 入口 |
|---|---|
| 官方 | <https://typesafe.ai/blog> |
| 基准榜（10 月新增） | [HF Jev Decision Index](https://huggingface.co/spaces/multimodalart/jev-decision-index)（v0.4.1，60% 私有题+40% 私有任务）｜ [JevBench](https://github.com/fstandhartinger/jevbench)（准确率/校准/延迟/成本）｜ OpenRouter 决策模型流量榜 |
| GitHub 总入口 | [AnotiaWang/awesome-decision-models](https://github.com/AnotiaWang/awesome-decision-models) |
| GitHub 重点仓库 | [jaredpalmer/kev](https://github.com/jaredpalmer/kev) ｜ [wfzyx/von](https://github.com/wfzyx/von) ｜ [receptron/laya](https://github.com/receptron/laya) ｜ [yibie/awesome-jev](https://github.com/yibie/awesome-jev)（Convai Innovations 组织页也要看 Laya 主仓库） |
| 大厂官方博客（10 月新增） | commandline.microsoft.com（Decision-1）｜ Cloudflare blog（Clef）｜ Liquid AI（d1）｜ Snowflake（Decision）｜ OpenAI（Decisions API） |
| arXiv | 搜索：`decision model` / `typed decision model` / `calibrated decision` / `RLCD`（"System One" 已不是品类通用名） |
| Hugging Face | Laya / Von / kev / Clef / pplx-decider / StartLux 权重页 ｜ [davanstrien 开放决策数据集](https://huggingface.co/collections/davanstrien/jev-style-decision-models-open-data)（2352 decisions，23 语言） |
| 社区 | r/LocalLLaMA、Hacker News、X（Austen Allred 每日 AI 栏目）、Kai Waehner 博客（本系列第 4 篇）、国内：53AI / 腾讯云开发者 / 开源中国 / 36kr |

## 快照日志

| 日期 | 快照文件 | 要点 |
|---|---|---|
| 2026-10-05 | [2026-10-05.md](2026-10-05.html) | 建档：Jev 发布 3 周全景——技术特征、价格/延迟、生态 5 层拆解（开源权重/微调/免训练/应用/索引）、7 个开源对标 |
| 2026-11-02 | [2026-11-02.md](2026-11-02.html) | 🚨 品类成立：OpenAI/微软/AWS/Cloudflare/Snowflake/Perplexity/Liquid 一月内全部入场，TypeSafe schema 成事实标准；TypeSafe 融资 $870M@$7.5B；RLCD 论文落地；Jev 1.14 预览（图像+bbox+262k）；中国 StartLux 登 HF 开源榜一、大厂观望；核心假设强验证 |
| 2026-11-04 | [2026-11-04.md](2026-11-04.html) | 自有实证：Laya 影子管线 3 天 142 条 + 中英对照实验——零样本双偏置（中文保守漂移/英文字面偏置），边界问题非知识问题，LoRA 百条级校准可解；官方三 checkpoint 分任务发布=分场景有效实证；决策服务候选托管 37服务器 |
| 2026-11-08 | [2026-11-08.md](2026-11-08.html) | W45 周报蒸馏（标题级待证实）：价格战入 2B 段位（joey-1 $0.01/M、d1-2B、Prism）；「低成本校准达 Opus 同等准确率」外部验证；平台收编具体化（Snowflake 路由/Cisco Antares-3B/Google A2UI）；Laya 影子样本 301 条备 11-16 评估 |
| 2026-11-14 | [2026-11-14.md](2026-11-14.html) | 稳态周（无 🚨）：OpenRouter 份额硬指标入档（Jev 987M 周请求 ≈ Top10 的 97%、146 倍于第 2 名）；1.14"GA"实为 latest 通道切换（box 类型=形态扩展预告）；Laya 弱零样本获外部交叉验证；「Opus 同准确率」独立复现继续挂起 |
| 2026-11-15 | [2026-11-15.md](2026-11-15.html) | W46 蒸馏，🚨 Google 入场：Gemini Decisions API（$0.1/1M 输入+$0 输出、多模态、已上 OpenRouter，官方源核实）——极限定价成大厂标配，下期份额榜见需求侧答案；Perplexity v1.3/Kakao/Sarvam/KDnuggets 盘点（待证实）；周报"国内大厂入场"口径有误已修正（国际大厂≠国内） |
| 2026-12-16 | —（官方一手核验·无快照） | **GPT-6.3 Astra 对比句勘误候选（维度 7 现状列待改）**：OpenAI 官方公告直查——Terminal-Bench 4.1 **高于 Gemini 4 Neon 与 Claude Fable 5.2、每任务成本为 Fable 的 1/10**（官方口径），与已录"落后 1 分/成本 1/4"（媒体口径未核）不一致；同批核实：persistent mode（单请求独立工作 >24h：开放数学难题 78.5% vs max effort 67.3%、KernelGen 1P 76.5% vs 60.8%）、原生音视频感知（声音直接作 token/视频帧联合编码）、API 价格持平 6.2（$8/$0.40/$40）+速度 25%+Plus/Pro/Business 用量 3x |
| 2026-12-16 | —（GitHub/HF 直查·无快照） | **Laya 版本跃迁核验（维度 3 watch"0.3.x→0.4/1.0 信号"命中）**：runtime 0.3.14（10-08）→0.5.0（11-19，pypi 侧口径）→0.5.13→**v0.6.0**（GitHub releases 直查确认存在，0.6.0 日期待补）；主仓 NandhaKishorM/laya **36.2k⭐/3.2k fork/3,187 commits（@12-16 直查）**、多外部贡献者（0.5.6/0.5.11/0.5.13 各见 New Contributors）+六语言绑定（Python/TS/Java/Rust/C++/dotnet）；**媒体输入支持**（--image/--audio/--video CLI 标志、vega lane 覆盖视频）——"多模态落后 Clef-omni 半拍"口径需更新；HF 三仓 ~12-04 同步更新：laya（0.4B，19.6k 下载/5.91k 赞 org 页口径）、laya-multilingual（0.3B）、**新权重仓 laya-typed-decisions（0.4B）**；生态：LangChain/agno/Unsloth 文档/AWS AgentCore 托管（AWS 中国官方博客）；**势头判断**：开源社区维度 Laya 已成品类最大开源件（36.2k⭐ 超 Hermes 28.4k），托管 API 市场 Jev 霸主（OpenRouter 987M/周@10-08）——但 OpenRouter 口径**结构性看不见本地部署**（Laya 未上 OpenRouter，直查 NONE@12-16；PyPI laya 包 **29.1 万下载/月、5.67 万/周**@12-16 pypistats 直查=本地部署可得代理）——**两市场不可直接比：**"势头比 Jev 高"在开源/本地侧成立、在托管 API 侧不成立，"总用量"无统一度量**；另注：OpenRouter 公开模型表本快照（473 模型）decision 品类仅见 typesafe/jev-router，gemini-decision-1/LingDT 等未见——与 11-15 记录有出入（下架/聚合/端点口径待核，下次份额核对一并查） |
| 2026-12-21 | —（W51 蒸馏合入跨课题落账·无独立快照） | **W51 勘误 4 条落账（维度 1/7）**：①**Jev 1.16 LTSafe**（12-16 官宣，vendor 源"采到未报"首例补录）——首个长期支持模型：24 个月保障/12 个月弃用预告/2026 内 5 折/$0.04/M——**企业级支持承诺的品类信号**，版本节奏读作"功能迭代放缓、企业保障层开建"；②Nvidia Nemotron 3.5 Decision（12-15，8.49B/Ministral 3/18ms 中位/LoRA）——主流（美）厂商入场，路由修正不挂"国内大厂"；③48 决策模型/3 个月（Mornati）——引用带副题 "and No Longer First"，"首个"谱系归属挂核对；④Laya-Vision 双线口径（社区 fork+官方 vision extra）；另 Mornati 谱系口径（勘误 7）与维度 3 Laya 12-16 快照衔接 |

## 更新约定

1. 每次跟踪：新增 `YYYY-MM-DD.md` 快照（含数据快照日期、来源链接）+ 更新本 README 的"现状"列与快照日志
2. star 数等时效数据必须标注日期；单一来源的传言标注"待证实"
3. 重大变化（GA、RLCD 论文、Laya 大版本、框架原生集成）在快照开头用"🚨 变化"标出
