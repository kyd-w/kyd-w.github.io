# 技术周报 · 2026-W52

## ① 结论速览

1. **Google 官方发布自我进化 AI 六种企业模式与 Project Chrysalis 参考设计** —— 【持续发酵】跨批出现且升级：从概念讨论（六种企业模式）升级为官方参考设计（Project Chrysalis 人在控制下自我打补丁），直接命中 self-evolving 课题『第4代载体特征（编排OS化/平台吞并）』与『学习循环标准化』观察点。（可信度：高｜课题：自我进化智能体）
2. **实测：自我进化智能体新增任务同时回退已解决任务** —— 【持续发酵】与 LoRA 微调漂移修复论文、ASPIRE 权重空间编程同批出现，构成『能力回退』的可证伪负面证据链，可用于校准 Raven 等通稿可信度，并呼应 HN 对模型能力削弱的抱怨。（可信度：高｜课题：自我进化智能体）
3. **NVIDIA Nemotron 3.5 Decision 开源决策模型上线 Ollama** —— 【持续发酵】跨批出现且升级：从发布消息到上线 Ollama 可本地部署，直接命中 Jev 课题『主流厂商入场』观察点，且 8B 单卡可跑可能压低决策层供给门槛。（可信度：高｜课题：Jev / 决策模型）
4. **Jev 开源替代品生态扩散（Kev、mammoth-1、Nimble、Bison-1、FlitAI One 等）** —— 【持续发酵】跨批出现且升级：从社区复刻（Kev）扩展到多家厂商开源决策模型与榜单排名，说明 Jev 托管 API 护城河正被开源侧侵蚀，需跟踪份额与校准差距。（可信度：中｜课题：Jev / 决策模型）
5. **Jev 1.16 官宣并给出 24 个月保证寿命** —— 直接对应 Jev 课题版本节奏与 LTSafe 长期支持口径，是首个长期支持版的一手信号。（可信度：高｜课题：Jev / 决策模型）
6. **OpenAI AgentKit、Evals 与 RFT 发布 + 微软 Agent Framework 支持 Agent Skills** —— 【持续发酵】跨批出现且升级：从框架对比到平台厂商原生集成评测、微调与技能层，直接命中 agent-paradigm 课题风险信号『平台一体化收编决策层/工具层』。（可信度：高｜课题：Agent范式（伞形））
7. **agent skills 生态投毒实案：4k 恶意 skills 投递 Windows infostealer + Milvus PyPI 包被植入凭据窃取器** —— 【持续发酵】跨批出现且升级：从 skills 市场聚合到投毒实案，直接命中 security-risk 课题『agent/MCP/skills 生态权限提升或投毒实案』与供应链投毒信号。（可信度：高｜课题：security-risk）
8. **AI 工具被用于攻破美国司法部告警系统（NemesIIS 漏洞）** —— 命中 security-risk 课题『AI 挖洞进入主流攻防实案』的可证伪信号，是 AI 工具进入真实攻击链的实证。（可信度：高｜课题：security-risk）
9. **上游 anacron 自 2025 年 12 月起存在后门** —— 上游软件供应链后门实案，对应 security-risk 课题『selfupdate/签名机制集中爆雷』观察点，需核对下游修复落地率。（可信度：高｜课题：security-risk）
10. **Anthropic 安全护栏外溢争议：Opus 5.5 拒绝生物邻近代码、MIT+NO CLAUDE 许可、科研自由反弹** —— 【持续发酵】跨批出现且升级：从厂商政策扩展到社区许可反制与科研自由公开争议，反映安全护栏与科研可用性冲突正在制度化。（可信度：中｜课题：security-risk）
11. **Claude Opus 5.6 与 Sonnet 5.6 发布** —— 主流厂商旗舰模型迭代且社区讨论量极高，是评估 Agent 能力基线与 harness 生态适配的关键参照。（可信度：高｜课题：Agent范式（伞形））
12. **DeepSeek-V4.1-Flash-1214 发布：More Autonomy, Less Effort** —— 国产厂商强化 agent 长程复杂任务能力，是 Agent 范式供给端竞争信号；同期 API 降级提示版本节奏与稳定性张力。（可信度：中｜课题：Agent范式（伞形））
13. **agent 日志/trace 开放共享讨论升温** —— 两条高热度讨论共同指向 agent 日志开放共享，可能催生独立评测与训练数据基建，关联 agent-paradigm 课题『独立评测验证基建起飞』观察点。（可信度：中｜课题：Agent范式（伞形））
14. **sickn33/agentic-awesome-skills 周增 3231 星** —— 近四千个可复用 agent skills 的聚合库热度飙升，是 skill 市场/标准化信号，命中 agent-paradigm 课题观察点②。（可信度：中｜课题：Agent范式（伞形））
15. **Google Antigravity 向 Android/iOS 扩展** —— Google 的 agent 开发平台向移动端扩展，是平台一体化收编工具层/决策层的风险信号观察点。（可信度：中｜课题：Agent范式（伞形））
16. **自我进化智能体在垂直场景落地：AlphaResearch（金融 alpha 挖掘）与 MOFAgent（材料发现）** —— self-evolving 从通用框架向高价值科学/金融场景扩展，是学习循环标准化的早期应用样本。（可信度：中｜课题：自我进化智能体）
17. **ASPIRE 权重空间编程系统与 LoRA 微调漂移修复论文** —— 直接命中 self-evolving 课题的 weight-space programming/参数手术方向，为权重级技能注入与能力回退修复提供方法路径。（可信度：中｜课题：自我进化智能体）
18. **PinPatch：从失败中学习且无需自诊断的自我进化 agent 程序** —— 直接命中 self-evolving 课题的 skill learning 方向，提供失败学习的新方法。（可信度：中｜课题：自我进化智能体）
19. **OpenAI 更新 safety cases 方法与 Anthropic 公开对齐方法** —— 前沿实验室安全治理框架的官方信号，与 security-risk 课题的监管侧及 self-evolving 安全边界相关。（可信度：中｜课题：security-risk）
20. **DeepMind 发布 agent 实时安全监督能力** —— 主流厂商在 agent 安全护栏上的动作，值得跟踪其是否形成标准，对应 security-risk 课题防御侧 AI 化观察。（可信度：中｜课题：security-risk）
21. **Prompt injection 防护在分布漂移与投毒下的误报保证** —— 直接对应 security-risk 课题的防御侧校准问题，提供可证伪的误报保证方法。（可信度：高｜课题：security-risk）
22. **Cognition 收购 Zellic 并整合自主 hacking agent V12 做 Devin Security** —— agent 能力向攻防侧迁移的产业动作，是 security-risk 课题的攻防实案信号。（可信度：中｜课题：security-risk）
23. **Firecracker vs. GVisor for AI Agent Sandboxes** —— AI Agent 沙箱隔离方案对比，直接关系 agent 执行环境的安全边界与性能取舍，可作安全风险课题的基建侧参考。（可信度：中｜课题：security-risk）
24. **OpenRouter 推出 Verified ZDR** —— 模型路由平台的隐私合规与数据留存治理，可能影响其份额与生态信任，关联 Jev 课题的 OpenRouter 份额观察。（可信度：中｜课题：Jev / 决策模型）
25. **国内开源决策模型能力分排全球第二** —— 直接命中 Jev 课题的国内厂商入场与决策模型竞争维度，需核对榜单口径与校准差距。（可信度：中｜课题：Jev / 决策模型）
26. **Baseten 推出基于 Gemma 4 的决策模型（bison-1/groundhog-1）** —— 决策模型供给端新玩家信号，关联 Jev 课题的开源替代品与份额观察。（可信度：中｜课题：Jev / 决策模型）
27. **Qwen3-Next / Qwen4-35B-A3B 与 Mistral 5 架构笔记发布** —— 国产与欧洲厂商新代际模型发布，是模型能力与架构走向的一手信号，影响 agent 部署成本与开放权重格局。（可信度：中｜课题：general）
28. **Claude 新宪法发布** —— Anthropic 更新模型行为边界与对齐治理口径，是厂商政策级信号，与安全护栏争议呼应。（可信度：高｜课题：general）
29. **Claude Conjectures 与 AlphaFold Kinome：模型驱动科学发现流水线** —— 厂商级 AI for Science 动作，与 DeepMind 同批科学条目呼应，反映模型进入科学发现流水线。（可信度：中｜课题：general）
30. **Video models are in-context learners（DeepMind）** —— 视频模型可借 in-context 示例超越零样本，属多模态能力范式新证据，值得关注是否外溢到 agent 场景。（可信度：中｜课题：general）
31. **开源 AI 阵营组织化游说华盛顿** —— 开源 AI 阵营开始组织化游说，可能影响后续开源模型与监管政策走向，值得跟踪政策博弈信号。（可信度：中｜课题：general）
32. **荷兰法院叫停 Meta 智能眼镜销售** —— 法院叫停智能眼镜销售，涉及隐私与 AI 硬件的监管边界，评论量极高说明争议大。（可信度：中｜课题：general）
33. **AI 检测工具 Pangram 误报深度调查** —— AI 内容检测可靠性与评测问题，涉及独立评测基建的信任度。（可信度：中｜课题：general）
34. **Inferrax：Rust+Metal 在 23GiB 跑 95B MoE** —— 端侧/本地推理效率突破，对本地 LLM 引擎生态与 agent 部署成本有参考价值。（可信度：中｜课题：general）
35. **Gemini 聊天标题被实时泄露** —— AI 产品数据隔离与隐私事故实案，属安全风险课题的常规素材。（可信度：中｜课题：security-risk）
36. **零点击 AirDrop 攻击链（TLS 漏洞）** —— 主流攻防实案，值得纳入安全风险跟踪。（可信度：中｜课题：security-risk）
37. **AI Chernobyl：顶级公司安全人才流失** —— 安全人才流失是风险侧能力恶化的领先指标，与安全护栏争议同批出现。（可信度：中｜课题：security-risk）
38. **OpenAI Skydive 与竞品语音 agent 同期推出** —— 多家厂商同期推出可操作电脑的语音 agent，反映 agent 范式向实时多模态执行演进。（可信度：中｜课题：Agent范式（伞形））
39. **Open-source LLM licences for commercial use（2026）与 DeepSeek V5 闭源传闻** —— 开源模型商用许可与闭源化风险信号，可辅助判断模型供给格局。（可信度：低｜课题：general）
40. **OpenAI 页面出现 GPT-Live-1.2 与 Skydive 产品** —— 厂商发布节奏线索，但内容截断需一手核验。（可信度：低｜课题：general）

## ② 热榜汇总

**GitHub Trending 周榜**


**Hacker News（去重后）**

- [Frontier AI arrives in laptop-sized open models approximately 11 months later](https://epoch.ai/data-insights/laptop-open-models-eci-gap)（score=149 comments=60）
- [Everyone is building something and no one is using anything](https://news.ycombinator.com/item?id=51061881)（score=363 comments=268）
- [Global Blackboard service outage due to security incident](https://status.blackboard.com/incidents/c35ypdd8l8zq)（score=39 comments=7）
- [Using Opus 5.6? Check your projects/skills with another provider immediately](https://www.reddit.com/r/claude/comments/1ytw0ew/warning_if_you_have_been_using_opus_56_check_your/)（score=205 comments=62）
- [We are investigating a security incident affecting the Gem platform](https://status.gem.com)（score=61 comments=39）
- [Simpler, Faster, Alternative to Nix](https://namios.dev/#)（score=201 comments=103）
- [Show HN: Touch screens for Home Assistant – esphome / lvgl](https://github.com/MaxGramser/homeassistant_espscreen)（score=179 comments=50）
- [Freenet 1.0](https://freenet.org/about/news/freenet-1-0/)（score=1326 comments=486）
- [Superintelligence 1: 72.9M SOTA frontier reasoning language model](https://github.com/CyberTofue/Superintelligence-1)（score=125 comments=85）
- [End of an Era](https://www.highcaffeinecontent.com/blog/20261224-End-Of-An-Era)（score=819 comments=691）

## ③ 课题跟踪

- **Agent范式（伞形）**：观察点①『决策层被主流框架原生集成』出现强信号：OpenAI AgentKit 含 Evals/RFT、微软 Agent Framework 支持 Agent Skills；观察点②『skill 市场』出现 sickn33/agentic-awesome-skills 周增 3231 星；观察点④『独立评测基建』出现 agent 日志/trace 开放共享讨论；风险信号『平台一体化收编』因 Antigravity 移动端扩展而强化。
- **Jev / 决策模型**：『主流厂商入场』维度命中 NVIDIA Nemotron 3.5 Decision 开源并上线 Ollama；开源替代品生态扩散（Kev、mammoth-1、Nimble、Bison-1、FlitAI One、Baseten bison-1/groundhog-1）侵蚀护城河；国内开源决策模型能力分排全球第二；Jev 1.16 官宣 24 个月保证寿命，版本节奏与 LTSafe 口径确认；OpenRouter Verified ZDR 可能影响份额。
- **自我进化智能体**：『第4代载体特征（编排OS化/平台吞并）』因 Google 六种企业模式与 Project Chrysalis 参考设计而强化；『学习循环标准化』出现 PinPatch、knolo-core 等信号；weight-space programming 方向出现 ASPIRE 与 LoRA 漂移修复论文；实测能力回退负面证据可用于校准 Raven 可信度；垂直场景落地（AlphaResearch、MOFAgent）扩展。
- **security-risk**：观察点①『AI 挖洞进入主流攻防实案』命中司法部告警系统被 AI 工具攻破；观察点②『agent/MCP/skills 生态投毒实案』命中 4k 恶意 skills 与 Milvus PyPI 包投毒；观察点③『selfupdate/签名机制爆雷』出现 anacron 上游后门；防御侧出现 prompt injection 误报保证、DeepMind 实时安全监督；安全护栏外溢争议（Opus 5.5 拒绝生物邻近代码、MIT+NO CLAUDE 许可）持续发酵。

## ④ 精选 deep-dive

- **自我进化智能体的能力回退与权重空间修复：从实测负面证据到 ASPIRE/LoRA 手术方法** —— 本周跨批出现『新增任务同时回退已解决任务』的实测负面证据、LoRA 微调漂移修复论文与 ASPIRE 权重空间编程系统，构成从问题到方法链的完整信号，直接关系 self-evolving 课题的 weight-space programming 方向与安全边界，值得深挖以校准 Raven 等通稿可信度。
- **决策模型层竞争格局：NVIDIA Nemotron 3.5 Decision 开源入场与 Jev 开源替代品生态扩散** —— 跨批出现主流厂商开源决策模型上线 Ollama、多家开源替代品与国内模型榜单排名，直接冲击 Jev 托管 API 护城河，需深挖份额、校准差距与开源 RLCD 管线进展，以更新 Jev 课题判断。

## ⑤ 数据附录

- 本周分析 token：40475
- Laya 初筛效果（影子期）：样本 3079｜影子期未拦截
