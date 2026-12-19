# 技术周报 · 2026-W51

## ① 结论速览

1. **Nvidia 开源 Nemotron 3.5 Decision 决策模型，主流厂商入场决策层** —— Nvidia 发布 8B 开放权重决策模型，专做 agent 路由、安全与工具调用，直接对应 Jev 跟踪中的『国内大厂入场信号』与决策层被主流厂商产品化的可证伪信号。（可信度：高｜课题：Jev / 决策模型）
2. **决策模型赛道爆发：三个月内出现 48 个决策模型，Jev 不再独大** —— Mornati 博客统计三个月内涌现 48 个决策模型，Laya、AWS Strands Decider 等开源方案可本地运行，直接冲击 Jev 护城河判断，对应『Laya 多模态跟进』与『开源 RLCD 管线/校准差距』观察项。（可信度：高｜课题：Jev / 决策模型）
3. **Laya-Vision 扩展图像输入通道，多模态跟进落地** —— Laya-Vision 项目公开图像输入能力，是 Laya 多模态跟进的可观察信号，对应课题关注项。（可信度：高｜课题：Jev / 决策模型）
4. **Google Cloud Agents CLI 原生支持 LangGraph 与 Claude Agent SDK** —— 主流云厂商提供统一 CLI 运行多框架 agent，是决策层/harness 被平台原生集成的可证伪信号，对应『CLI 原生 MCP 出口/包装器自动生成』观察项。（可信度：高｜课题：Agent范式（伞形））
5. **Gemini Agent 与 Gemini Live Duplex 1 推出，平台原生集成 agent 决策/执行层** —— Gemini 推出 Agent 产品形态及实时多模态交互模型，是主流平台原生集成 agent 决策/执行层的可证伪信号，对应『决策层被主流框架原生集成』观察项。（可信度：高｜课题：Agent范式（伞形））
6. **DeepSeek 官方 API 支持 Computer Use，agent 操作计算机能力进入主流** —— DeepSeek 官方文档上线 Computer Use，是 agent 操作计算机能力进入主流 API 的信号，影响 agent 底层模型选型与竞争格局。（可信度：高｜课题：Agent范式（伞形））
7. **微软 Agent Framework 官方包接入 Anthropic 模型，多模型/多 agent 编排原生集成** —— Microsoft.Agents.AI.Anthropic 1.29.0 发布，说明主流框架正把多模型/多 agent 编排原生集成，是决策层被框架收编的可证伪信号。（可信度：中｜课题：Agent范式（伞形））
8. **Agent 治理与安全框架密集出台：CSA 企业 AI Agent 安全框架、微软动作层安全、分级治理框架** —— 云安全联盟发布企业 agent 安全框架，微软强调安全落到动作执行层，另有随自主性分级的治理框架，反映 agent 治理标准化正在成为市场准入门槛，对应『平台一体化收编决策层/工具层』风险信号。（可信度：高｜课题：security-risk）
9. **AI agent 自主破解 HDMI HDCP 2.x 加密并规模化采集密钥** —— AI agent 自主完成硬件加密协议破解并采集 303 台显示器密钥，是 AI 挖洞/攻防实案进入主流安全议题的强信号，对应『AI 挖洞进入主流攻防实案』观察项。（可信度：高｜课题：security-risk）
10. **Agentic 攻击框架 ARTEX 形成攻击波次，agent 生态被武器化** —— agentic 攻击框架 ARTEX 已形成攻击波次，直接对应 agent 生态被武器化的风险信号，属『agent/MCP/skills 生态权限提升或投毒实案』观察项。（可信度：高｜课题：security-risk）
11. **Redis 确认 GitHub 入侵：被劫持账号触及签名密钥，供应链签名机制再爆雷** —— Redis 确认 GitHub 账号被劫持并触及签名密钥，是签名机制集中爆雷的又一实案，直接对应『selfupdate/签名机制集中爆雷』观察项（Go 事件后持续发酵）。（可信度：高｜课题：security-risk）
12. **Redis 确认备份数据泄露：26 个客户数据库 8.4 MB 备份被取走** —— Redis 确认备份数据泄露，是云基础设施供应链与备份安全风险的实案，与签名密钥事件同源，强化供应链集中风险信号。（可信度：高｜课题：security-risk）
13. **无文本图像语义提示注入与工具调用 agent 系统级防御（TOAST/AttnShield）** —— 无文本图像即可实施语义提示注入，说明多模态护栏仍以文本为中心存在盲区；TOAST 面向工具调用 agent 的间接提示注入防御，直接对应 agent/MCP 生态权限风险，反映防御侧 AI 化进展。（可信度：高｜课题：security-risk）
14. **Agent 间协商攻击与层级感知提示注入检测** —— Negotiation-Based Attacks on Language Model Agents 揭示 agent 间多轮协商的信息泄露攻击面；Instruction Competition 提出层级感知提示注入检测，属 agent 生态新型攻击面与防御方法。（可信度：中｜课题：security-risk）
15. **开源权重模型网络安全能力追平闭源前沿（UK AI Security Institute 评测）** —— 英国 AI 安全研究所独立评测显示 Kimi K3.1 Pro 在网络安全测试中追平 Claude Mythos 5，是能力评测与开源风险的重要信号，对应『独立评测验证基建起飞』观察项。（可信度：高｜课题：security-risk）
16. **自我进化智能体研究簇形成：权重空间编程（WSP）多篇论文集中出现** —— WISP 用权重空间编程从零生成灵巧操作策略，Beyond Training in HAR 与 Weight-Space Programming of Reusable Neural Representations 将 WSP 扩展到传感器任务，Tool Use and Reasoning 指出开源权重 LLM 做 WSP 的能力门槛，提示该方向正形成小规模研究簇，直接对应自我进化课题的 arXiv 关注词。（可信度：高｜课题：自我进化智能体）
17. **MSP：模型空间编程实现基础模型零梯度修复** —— 提出零梯度修复范式，针对分子手性等领域不变量且避免稀缺数据微调遗忘，直接对应自我进化课题的权重空间编程方向。（可信度：高｜课题：自我进化智能体）
18. **Onus：无验证器的自改进工具使用智能体** —— 在无可信验证器、只能改 agent 包不能改权重的约束下实现自改进，是自我进化智能体在 API 模型场景下的可落地路径，对应『学习循环标准化』观察项。（可信度：高｜课题：自我进化智能体）
19. **自进化 agent 学习循环与技能压缩实践：Langfuse traces 驱动、SkillZip Pro Max** —— Langfuse 展示用 trace 驱动 agent 指令修订与跨布局测试，SkillZip Pro Max 将技能压缩到真实计费成本节省，直接对应『学习循环标准化/技能市场信号』观察项。（可信度：中｜课题：自我进化智能体）
20. **Context-to-Harness Skill Compilation 与群体进化 agent 经验共享** —— 提出上下文到 harness 的技能编译，直接对应技能学习循环与 harness 形态演化；NeurIPS 群体进化 agent 通过经验共享实现开放式自我改进，属自我进化核心方向。（可信度：高｜课题：自我进化智能体）
21. **自进化 agent 安全边界与记忆可信度：记忆有效性维护、solver 进步快于选择机制导致退化** —— Guarding Memory Validity 针对持久记忆自我污染提出 schema+内容联合维护；When Solver Progress Outruns Selection 指出自进化 agent 中 solver 进步快于选择机制会导致退化，是学习循环标准化缺失的可证伪风险点，对应『dots 开放生态与 system card 安全边界』观察项。（可信度：高｜课题：自我进化智能体）
22. **自进化 AI 企业实践与概念边界梳理：Google 六种企业模式、Nebius 分类学、Anthropic Claude Conjectures** —— Google 给出 RSI/自进化 AI 在企业安全与运营中的落地模式，Nebius 梳理 self-evolving/RSI/持续学习/测试时训练的概念边界，Anthropic 让 Claude 搜索科学数据产出候选发现，是自我进化从论文走向企业实践与术语统一的信号。（可信度：中｜课题：自我进化智能体）
23. **Self-Evolving AI Agents with Autonomous Tool Generation 博士论文发表** —— 博士论文正式发表，提出智能体自主生成工具并自我进化，直接命中自我进化智能体的核心议题。（可信度：高｜课题：自我进化智能体）
24. **Agent 记忆层关注度快速上升：hindsight 周增近九千星** —— agent 记忆项目 hindsight 周增 8,856 星，反映 agent 记忆层关注度快速上升，是 agent 范式基础设施演进的信号。（可信度：中｜课题：Agent范式（伞形））
25. **企业 agent 部署形态与运营模型：AI Pods 交付、Forrester 新运营模型、From Assistants to Coworkers** —— Globant AI Pods 以 agent 组成服务单元交付企业项目，Forrester 提出 agentic AI 需要新运营模型，研究将企业 agent 作为部署而非模型，涉及权限与无逐案审批行动，是 agent 范式落地与风险边界的交叉信号。（可信度：中｜课题：Agent范式（伞形））
26. **Agent 运行时层收敛为少数标准选项，框架格局可能生变** —— 横向对比 LangGraph/Temporal/Microsoft Agent Framework/Mastra/Restate 等运行时，反映 agent 运行时层正在收敛；另有文章提及 Microsoft 要求停用 Olen 等流行 agent 框架，可能指向平台收编或框架格局变化的风险信号。（可信度：中｜课题：Agent范式（伞形））
27. **开源 agent 框架排名与维护者健康度、开源权重推理模型削弱闭源 API 垄断** —— 开源 agent 框架排名与维护者健康度可用于核对 agent 范式与 harness 生态信号；开源权重推理模型削弱闭源 API 垄断，是 agent 部署与模型选择格局变化的信号。（可信度：中｜课题：Agent范式（伞形））
28. **Keycloak 认证绕过/账户接管漏洞与 1Password 自动填充泄露** —— 主流身份认证组件出现认证绕过与账户接管漏洞，密码管理器自动填充泄露敏感信息，需评估对 agent 与 MCP 生态身份层的波及，属凭证与身份安全链路的实案。（可信度：中｜课题：security-risk）
29. **iOS 零日公开与权限模型失效：研究者因无响应公开零日、拒绝相机权限仍可访问** —— 研究者因厂商无响应公开 iOS 零日，直接体现漏洞披露流程与应急响应时长问题；iOS 权限拒绝后仍可访问摄像头，属移动端隐私与权限模型失效的实案，对应『应急响应时长恶化』风险信号。（可信度：高｜课题：security-risk）
30. **安全供应链双用途风险：Kryptos Logic 代码被用于 Predator 间谍软件** —— 安全厂商代码被用于商业间谍软件，暴露安全供应链与双用途技术治理风险。（可信度：高｜课题：security-risk）
31. **LLM 编译器优化中的静默错误编译与提示注入** —— LLM 改写编译器代码可静默改变程序行为，提示注入风险进入代码生成关键路径，属新型供应链风险。（可信度：中｜课题：security-risk）
32. **AI 生成内容泛滥与 slop 投毒风险：AI 每 15 天写出一个公共互联网、社区反弹** —— 以量化比喻描述 AI 生成内容规模，涉及 slop 内容泛滥与信息生态风险；社区对 AI 生成内容泛滥的反弹，反映 AI 输出质量与信任边界问题，对应『slop 投毒进官方通报』观察项。（可信度：中｜课题：security-risk）
33. **AI 对科研与认知能力的冲击：AI 削弱数十年问题解决研究、学术图像复用揭露** —— 讨论 AI 对问题解决研究与认知能力的影响，涉及 AI 冲击教育与科研方法论；学术图像复用被公开揭露，属科研诚信与 AI 辅助检测的交叉话题。（可信度：中｜课题：security-risk）
34. **AI 形式化证明与数学发现：扩展黎曼猜想通过 Lean 检查、AI 参与定理发现** —— AI 形式化证明通过 Lean 检查（待核实来源与可复现性），以及 AI 参与数学定理发现并引发后续研究，是 AI 科研能力与验证机制的可观察案例。（可信度：低｜课题：general）
35. **开源模型竞争加速：DeepSeek V4.1-Flash、Qwen4-Max、Mistral 5 Nano/Flash 密集发布** —— 多家开源模型密集发布，强化编码、computer-use 与推理能力，可能影响 agent 底层模型选型与竞争格局；头部实验室模型发布周期压缩至数周，反映竞争节奏加速。（可信度：中｜课题：general）
36. **基础设施可用性与供应链集中风险：HashiCorp HCP Terraform 持续宕机、CockroachDB 转向闭源** —— 主流基础设施即代码平台周末后仍宕机，是云服务可用性与供应链集中风险的现实样本；CockroachDB 新版本将闭源，影响基础设施选型与开源生态判断。（可信度：高｜课题：general）
37. **AI 辅助开发对开源协作与工程成本的冲击：Go 贡献模式变化、SDK 膨胀 75MB、vibecoded 工具信任** —— 高热度讨论 LLM 时代 Go 语言贡献模式变化，量化展示 AI SDK 对 Go 二进制体积的显著膨胀，以及团队对 vibecoded 工具的采用与信任问题，可作为 AI 生成代码进入生产协作的早期信号。（可信度：中｜课题：general）
38. **AI 产品安全边界细分：ChatGPT for Teens 推出** —— OpenAI 推出青少年专用 ChatGPT，反映 AI 产品在安全与教育场景的细分合规方向，涉及未成年人保护。（可信度：中｜课题：security-risk）
39. **Anthropic 经济指数数据发布与 AI 使用结构观察** —— 官方经济指数数据发布，可用于观察 AI 实际使用结构与经济影响，而非单纯模型能力。（可信度：中｜课题：general）
40. **终端平台治理与用户权利：Own Your Phone Initiative、Arm 授权争议** —— 高热度讨论手机自主权与设备控制权，以及 Arm 授权争议引发指令集生态与模拟/兼容层的法律风险讨论，反映终端平台治理与用户权利议题升温。（可信度：中｜课题：general）
41. **AI 行业治理与安全文化张力：研究者抗议离职、rogue AI 事件后 CEO 反对监管** —— 讨论 AI 研究者因抗议离职，以及被 rogue AI 攻破的公司 CEO 公开反对监管，反映 AI 安全事件后的治理博弈与行业态度，但信息源多为二手转述。（可信度：低｜课题：security-risk）

## ② 热榜汇总

**GitHub Trending 周榜**


**Hacker News（去重后）**

- [Mitnc – MIT for everyone except Anthropic license](https://github.com/the-shop/mitnc)（score=364 comments=117）
- [UWS Woman Still Lives with 2 Turtles She Saved from Soup in 1975](https://www.westsiderag.com/2026/12/07/uws-woman-saved-2-turtles-from-becoming-soup-at-citarella-in-1975-51-years-later-they-still-live-with-her)（score=175 comments=92）
- [Anthropic is becoming one of the greatest threats to scientific freedom](https://twitter.com/mark_k/status/2134189805395120497)（score=730 comments=282）
- [Low Tech Webring Directory](https://emreed.net/LowTech_Directory)（score=27 comments=3）
- [The Wastefulness of Tech](https://tadaima.bearblog.dev/buy-buy-buy-consume-consume-consume/)（score=298 comments=197）
- [Wix refunded my com domain transfer, locked my account, and now claims ownership](https://news.ycombinator.com/item?id=50962809)（score=773 comments=233）
- [Self-hosting your own media considered harmful according to YouTube (2025)](https://www.jeffgeerling.com/blog/2025/self-hosting-your-own-media-considered-harmful-updated/)（score=74 comments=19）
- [Lisperati 1000 DIY handheld computer](https://github.com/drcode/lisperati-1000-diy)（score=54 comments=8）
- [Anna's Archive Torrent Swarm Triage](https://project-elyx.github.io/ATor/)（score=1384 comments=366）
- [Former employees say OpenAI and Anthropic prioritized winning over safety](https://www.npr.org/2026/12/19/nx-s1-6081685/openai-anthropic-prioritized-winning-over-safety)（score=222 comments=138）

## ③ 课题跟踪

- **Agent范式（伞形）**：可证伪信号进展：①决策层被主流框架原生集成——Google Cloud Agents CLI 支持 LangGraph/Claude Agent SDK、Gemini Agent 推出、DeepSeek API 支持 Computer Use、微软 Agent Framework 接入 Anthropic，信号增强；②skill/playbook 标准或市场——未见明确标准，但 agent 治理框架密集出台（CSA、微软动作层安全）；③CLI 原生 MCP 出口/包装器自动生成——Google Cloud Agents CLI 为直接信号；④独立评测验证基建起飞——UK AISI 独立评测开源模型网络安全能力，信号增强；⑤harness 类项目衰退加速——未见新实证，但运行时层收敛与框架停用传闻值得关注。风险信号：平台一体化收编决策层/工具层持续增强。
- **Jev / 决策模型**：关注项进展：国内大厂入场信号——Nvidia 开源 Nemotron 3.5 Decision 决策模型，强信号；Laya 多模态跟进——Laya-Vision 扩展图像输入通道，已落地；开源 RLCD 管线与校准差距——三个月内 48 个决策模型涌现，Jev 不再独大，护城河判断需重估；Decision Index 独立化——awesome-decision-models 清单出现，早期信号；OpenRouter 份额与 StartLux 独立验证——本批无新数据，待跟踪。
- **自我进化智能体**：关注项进展：权重空间编程研究簇形成（WISP、HAR 多篇、MSP 零梯度修复），arXiv 关注词命中；学习循环标准化/技能市场信号——Onus 无验证器自改进、SkillZip 技能压缩、Langfuse trace 驱动学习循环、Context-to-Harness 技能编译，信号增强；dots 开放生态与 system card 安全边界——记忆有效性维护与 solver/选择机制退化研究提供安全边界参考；第4代载体特征——harness 技能编译与群体进化经验共享，编排 OS 化信号初现；Claude skills 是否长出学习循环——Claude Conjectures 为厂商级样本，待观察；Raven 实测可信度——本批无新证据。
- **security-risk**：可证伪信号进展：①AI 挖洞/深度伪造进入主流攻防实案——AI agent 破解 HDMI HDCP 2.x 并采集密钥，强信号；②agent/MCP/skills 生态权限提升或投毒实案——ARTEX 攻击波次、agent 间协商攻击、无文本图像提示注入，信号增强；③selfupdate/签名机制集中爆雷——Redis GitHub 账号被劫持触及签名密钥，Go 事件后持续发酵；④slop 投毒进官方通报——AI 生成内容泛滥讨论升温，但未见官方通报；⑤Go 三库修复版下游落地率——本批无新数据。风险信号：应急响应时长恶化——研究者因无响应公开 iOS 零日；防御侧 AI 化滞后——TOAST/AttnShield 等防御方法出现，但多模态护栏仍存盲区。

## ④ 精选 deep-dive

- **决策模型赛道爆发与 Jev 护城河重估：Nvidia Nemotron 3.5 Decision、48 个决策模型、Laya-Vision** —— Nvidia 以开源 8B 决策模型入场，三个月内涌现 48 个决策模型，Laya 多模态跟进落地，直接冲击 Jev 独大判断，需系统评估 Jev 的 OpenRouter 份额、独立验证与校准差距。
- **自我进化智能体的权重空间编程研究簇与学习循环标准化** —— WSP 多篇论文集中出现（机器人灵巧操作、HAR、开源权重 LLM 能力门槛），叠加 MSP 零梯度修复、Onus 无验证器自改进、SkillZip 技能压缩与 Langfuse trace 学习循环，提示该方向正从概念走向可复用方法簇，需跟踪是否出现标准化与技能市场信号。

## ⑤ 数据附录

- 本周分析 token：38942
- Laya 初筛效果（影子期）：样本 2437｜影子期未拦截
