# 技术周报 · 2026-W49

## ① 结论速览

1. **GGUF模型在Hugging Face被植入恶意软件，受害者达2400人** —— 模型分发渠道投毒实案，直接命中安全风险课题信号②『agent/MCP/skills生态投毒实案』，且已有规模化受害者，证据强度高。（可信度：高｜课题：security-risk）
2. **CISA通报agentic AI攻击框架（ARTEX/Cairn/PentAGI/HexStrike）加速全球攻击** —— 由CISA官方通报，直接命中安全风险课题信号①『AI挖洞进入主流攻防实案』；与另一批ARTEX厂商披露构成同一线索，官方背书提升权重。（可信度：高｜课题：security-risk）
3. **权重空间编程（WSP）能力被多篇论文集中检验：基准、泛化性与局限、开源模型量化** —— 同批出现Bench the Weights、Generalization/Explainability/Limitation、How Much Weight Can Your LLM Bench三篇，加上『Do We Really Need an LLM for Weight-Space Programming?』的证伪性研究与『Edits Without Abilities』的能力边界研究，形成对该能力真实性的多视角交叉评估，是判断intra-weight注入路径成熟度的关键证据群。（可信度：高｜课题：自我进化智能体）
4. **TrojanMaxxing：用权重空间编程一次性植入VLM后门** —— 把WSP直接武器化为后门植入手段，命中自我进化（intra-weight injection）与安全风险（weight poisoning）的交汇点，是能力双用的高置信样本。（可信度：高｜课题：自我进化智能体）
5. **提示注入被形式化为系统性漏洞，防御侧出现内核层/授权基准/防御编排多路线** —— 同周出现Prompt Injection as a Systemic Vulnerability（威胁模型）、Kernel-Layer Runtime Defense、DefenseComposer、SudoBench授权基准、DP-Bits规划器影响上界、AVERT视觉注入防御等多条路线，说明防御侧正在从单点检测转向架构级与评测基建，但『Claude仍被旧越狱攻破』与『Re-Grading Prompt-Injection Benchmarks』揭示防御滞后与评测缺陷。（可信度：中｜课题：security-risk）
6. **Agent授权与身份可追溯成为独立问题簇：上下文压缩破坏授权归因、显式授权范围、CAPTA识别背后LLM、零信任证明架构** —— 多篇独立研究指向同一薄弱点——『谁下的指令、该方有何权限』在压缩/多agent/API调用场景下归因失效，对应安全课题的权限提升风险与agent-paradigm的治理方向。（可信度：中｜课题：security-risk）
7. **Jev/Laya决策模型生态出现开源复现与多模态扩展：OpenJev复现、Laya无GPU运行、Jev单次前向78ms出图与语音** —— 直接对应Jev课题watch项『Laya多模态跟进与0.4/1.0版本』与『StartLux独立验证』；OpenJev开源复现是社区独立验证的直接信号，Laya强调TypeSafe与无GPU本地运行构成轻量化竞争。（可信度：高｜课题：Jev / 决策模型）
8. **决策模型进入安全产品与Agent安全判定层：CrowdStrike SafeMind拦截恶意提示、NVIDIA用Groq 3 LPX降延迟保障Agent安全** —— 决策模型从评测榜单走向主流安全产品与harness判定层，对应Jev课题『决策模型进主流harness案例』与『Decision Index独立化』，是商业化落地的可证伪信号。（可信度：中｜课题：Jev / 决策模型）
9. **微软Agent Framework v1.0 GA收编AutoGen与Semantic Kernel，Google ADK v1.0与A2A协议并起** —— 平台把多agent编排与内核能力合并为统一框架，是agent-paradigm风险信号『平台一体化收编决策层/工具层』的典型动作；同时『AutoGen教程仍主导搜索但已过时』提示团队选型滞后风险。（可信度：中｜课题：Agent范式（伞形））
10. **CLI原生agent与harness生态演化：Pax（Pydantic AI终端coding agent，基于Harness SDK）、Truss（为agent写软件设计的语言）、Figma MCP开放设计数据** —— 对应agent-paradigm信号③『CLI原生MCP出口/包装器自动生成』与信号⑤harness演化；Truss代表agent范式向语言层渗透，Figma MCP是MCP出口进入设计工具生态的实例。（可信度：中｜课题：Agent范式（伞形））
11. **自我进化学习循环的标准化探索与理论拷问并存：SePO自优化系统提示、特权回顾蒸馏、TACO压缩规则复用、ManimAgent跨任务经验积累，同时『Waiting for Gödel』直接拷问递归自我改进是否成立** —— 对应self-evolving课题watch项『学习循环标准化/技能市场信号』；『When Skills Fail to Compose』揭示技能组合失败与保留问题，与『Waiting for Gödel』共同构成对该范式的可证伪检验，避免只采信正面样本。（可信度：中｜课题：自我进化智能体）
12. **Agent问责与治理框架密集出现：Accountable Agents Framework（AAF）、『When AI Agents Act, Who Answers?』、AI-Native SAFe定义Agent authority术语** —— 多机构同期发布agent责任与权限边界框架，是agent治理制度化的早期信号，与安全课题的权限提升风险互为表里。（可信度：中｜课题：Agent范式（伞形））
13. **后量子密码迁移从标准走向大规模部署：Cloudflare宣布2027全面后量子、Tailscale v1.106默认PQC密钥交换、NSA建议立即迁移** —— 头部CDN给出明确时间表、主流组网工具默认启用，说明PQC已下沉到终端与开发者层；与同周『ECC P-256被破』传闻及SSH/PGP密钥升级指南构成一组，需评估对agent签名/更新机制的影响。（可信度：高｜课题：security-risk）
14. **Anthropic密码分析成果引发密码学界独立审视：MIT密码学研讨会专设panel、论文标题泄露、CIRG初步评估** —— 该结果已进入密码学界正式讨论渠道，若属格密码方向将影响后量子迁移节奏；目前仅有泄露与初步评估，属待证实高影响线索。（可信度：低｜课题：general）
15. **独立评测验证基建持续起飞：SudoBench授权基准、ConTexture/CoAxBench垂直科学基准、Self-Evolving Evaluation Environments、agent评测方法论成文** —— 对应agent-paradigm信号④『独立评测验证基建起飞』与self-evolving的评测需求；同时『Re-Grading Prompt-Injection Benchmarks』暴露现有基准评分缺陷，提示评测结论可信度需打折。（可信度：中｜课题：Agent范式（伞形））
16. **开源权重模型竞争加剧与部署成本假设受挑战：MiniMax-M4原生多模态MoE、Prelude 9B欧洲模型、748B DeepSeek单卡4090运行** —— 开源与闭源差距讨论热度高，单卡运行748B若属实将改变推理部署成本结构，是agent底座选型与成本模型的重要变量，暂列general待技术细节核实。（可信度：中｜课题：general）

## ② 热榜汇总

**GitHub Trending 周榜**


**Hacker News（去重后）**

- [OpenSSH: "switch default key type generated to ECDSA NISTP384"](https://github.com/openssh/openssh-portable/commit/5b63da24d393ec5f08ec4371e09b692fc86587a8)（score=275 comments=135）
- [Mistral Vibe: The coding agent for chonky codebases](https://mistral.ai/products/vibe/)（score=56 comments=21）
- [Google Play Integrity locks out alternative operating systems](https://consumerrights.wiki/w/Google_Play_Integrity_locks_out_alternative_operating_systems)（score=596 comments=268）
- [OpenEMR Electronic Health Record Platform Under Siege](https://www.vulncheck.com/blog/openemr-under-siege)（score=76 comments=14）
- [Reinforcement Learning from Verifiable Rewards (eBook)](https://rlvrbook.com/)（score=34 comments=1）
- [OpenAI mcpfs: MCP Filesystem Tools](https://github.com/openai/mcpfs)（score=59 comments=28）
- [Are Your Hardware Keys Still Safe? Steelmanning the NSA Panic](https://vpetersson.com/2026/12/05/are-your-hardware-keys-still-safe/)（score=33 comments=11）
- [AI-Driven Scam Economy: Persuasion Knowledge, Consumer Vulnerability Empowerment](https://journals.sagepub.com/doi/10.1177/10949968261487442)（score=21 comments=2）
- [Show HN: Post-quantum secure boot for the ESP32 and Pico 2](https://github.com/microtun/microtun-boot)（score=47 comments=13）
- [Your Attention Costs $100k](https://tornikeo.com/your-attention-costs-100k/)（score=790 comments=365）

## ③ 课题跟踪

- **security-risk**：信号②投毒实案升级：GGUF/Hugging Face投毒已有2400受害者，从『风险预警』转为『规模化实案』；信号①获CISA官方通报背书（ARTEX等框架），权重上调。新增观察项：agent授权归因失效（上下文压缩破坏派生授权、CAPTA识别背后LLM）建议纳入watch；提示注入防御侧出现内核层/授权基准/防御编排多路线，但『Claude仍被旧越狱攻破』与基准评分缺陷表明防御侧AI化仍滞后，风险信号维持。
- **Jev / 决策模型**：Laya多模态跟进与版本观察项获实质进展（无GPU运行、TypeSafe、100+语言路由选checkpoint）；Jev单次前向约78ms出图与语音，多模态扩展确认。新增OpenJev开源复现项目，可作为StartLux独立验证的对照样本。决策模型进主流harness/安全产品出现落地案例（CrowdStrike SafeMind、NVIDIA Groq 3 LPX），建议将『决策模型进安全判定层』列为独立观察项。Jev 1.14 GA与OpenRouter份额本周无新数据。
- **自我进化智能体**：weight-space programming从单点论文转为论文群，且出现证伪性研究与能力边界研究，建议将『WSP能力真实性』列为阶段性重点；TrojanMaxxing表明该能力具备安全双用属性，需与security-risk联动跟踪。学习循环标准化出现SePO/特权回顾蒸馏/TACO/ManimAgent多路线，但『When Skills Fail to Compose』与『Waiting for Gödel』提示技能组合与递归自我改进仍未被证成，技能市场信号维持『未出现标准』。第4代载体特征（编排OS化）本周无新增强信号。
- **Agent范式（伞形）**：风险信号『平台一体化收编决策层/工具层』获实证：Microsoft Agent Framework v1.0 GA合并AutoGen与Semantic Kernel，Google ADK v1.0与A2A并起；信号③CLI原生MCP出口获Pax（Harness SDK）与Figma MCP两例；信号④独立评测基建持续起飞。新增观察项：Truss等『为agent写软件』的语言层渗透，以及AutoGen教程滞后导致的团队选型风险。harness类项目衰退加速本周无新增强证据。

## ④ 精选 deep-dive

- **权重空间编程（WSP）能力真实性交叉验证：从基准、泛化性到安全双用** —— 本周该方向论文密度最高且观点对立（支持性基准 vs 证伪性边界研究 vs 后门武器化），是判断intra-weight注入路径是否成立、以及是否需纳入安全风险跟踪的关键窗口，值得逐篇比对实验设置与结论。
- **Agent授权归因失效链：上下文压缩、多agent传播与API侧身份识别** —— 多篇独立研究指向同一结构性薄弱点，且与提示注入防御、零信任架构、企业权限术语标准化形成闭环，是安全课题中可形成系统性结论的少数方向。

## ⑤ 数据附录

- 本周分析 token：33554
- Laya 初筛效果（影子期）：样本 1589｜影子期未拦截
