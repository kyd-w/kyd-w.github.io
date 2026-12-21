---
---
# 安全风险 · 持续跟踪

> 建档：2026-11-12 ｜ 本文件是**活文档**（跟踪维度现状 + 渠道 + 日志），每次跟踪后更新；详细数据见同目录的日期快照。
> 背景：用户判断（2026-11-12 确立）——"近期各类系统安全保障受到 AI 的冲击很大"，传统安全的攻防两侧都在被 AI 重写。立项首日素材：Go 生态一日 14 个安全公告（见 [2026-11-12.md](2026-11-12.html)）。

## 为什么跟踪（核心判断）

- **AI 不是安全领域的新工具，而是新变量**：攻击侧（自动化漏洞挖掘、深度伪造、AI 生成钓鱼）与防御侧（AI 辅助审计、运营）能力同时跃升，但攻击侧见效更快——防御体系的假设（人力稀缺、攻击有成本）正在失效
- **两层结构**（立项时确立的分析框架）：
  - **冲击层 = AI 重写攻防格局**：AI 把攻击的边际成本打到近零（挖洞、伪造、社工），传统"依靠攻击成本高"的防线整体贬值
  - **新增面 = AI 自身成为攻击面**：agent 权限失控、prompt injection、MCP/skills 生态投毒、工具链 selfupdate 机制——AI 生态自己长出来的漏洞类别
- **供应链是两层交汇点（核心论点）**：agent 生态的工具链（Go/npm/PyPI 包、自更新机制、技能市场）同时暴露给"AI 加速的攻击者"和"AI 生成的新攻击面"。2026-11-12 Go 生态事件（rclone selfupdate 签名绕过等 14 个公告）是首个立项样本
- 与 [[self-evolving-agents-tracking]] 的交叉：自我进化的核心机制就是**自我更新**（selfupdate/技能自动装载）——进化越自动化，供应链信任问题越尖锐。rclone 事件恰好打击的就是这个机制

## 跟踪维度与现状

| # | 维度 | 现状（2026-12-21） | 下次关注 |
|---|---|---|---|
| 1 | **供应链安全（立项样本所在）** | 落地率复查（11-14）：修复先行、公告滞后 16 天（rclone v1.75.2=10-09，公告批 10-25/26）；go-jose 双 CVE 定号（116586→v4.1.5 / 116587→v4.1.6）；发行版层已跟进（Amazon ALAS / Debian / Red Hat）。**新交汇点样本：LiteLLM 网关发布管线被投毒（10-21，TeamPCP，二次中招，PyPI+Docker 双通道）** | 下游应用层吸收率；TeamPCP 连续打击安全工具链（Trivy/KICS/LiteLLM）的下一步目标 |
| 2 | AI 增强攻击 | **空档已补齐（11-14 快照）**：OpenAI 官方挖洞成本表（11-06：948 个 Linux LPE / $1.21M / 净盈利 16-55x / 10 项新型利用技术）；curl 赏金关停（01-26：AI slop 淹没人工分诊——防御经济学崩坏标志事件）；Cloudflare Glasswing/Mythos（05-18：利用链拼接 + PoC 自证闭环，行业出现 2 小时补丁 SLA）；**AI 撞密码学发现标志事件（12-07 挂账，W49 周报 #14，验收 C6 官方源实证）**：Anthropic 格密码结果——CIRG 官方初评 cirg.org/statements/1（格密码量子准多项式算法，**"非实际破解"**，PQC 迁移照常）+ MIT 密码学研讨会 panel"Understanding the Anthropic results"+ Anthropic 工程师澄清原帖非宣布破解；**CIRG（密码影响快速评估机制）本身系新制度产物**——AI 实验室密码发现开始有专门评估通道（与周报 #13 PQC 迁移实务群并读）；**签名/密钥机制集中变动升温（12-14 W50 验收实证）**——OpenSSH 默认 ssh-keygen 密钥 Ed25519→ECDSA NIST P-384（12-03 Damien Miller commit，dev code，HN 50772977）+"P-256 受质疑"两面口径（Reddit"NIST P 曲线起源被找出，降低 EC 整体安全边际" vs Passwork 12-08"无人公开演示破解 P-256，US 机构称无即时威胁"）+ Chrome P-256 CA 不信任——**集中变动非破解实锤**，与 CIRG/PQC 群同读；**"遮蔽失效/低熵秘密推断"新 watch（12-18 挂，用户拍板纳入，[报告](../Astra-Skydive跟踪报告-2026-12-18.html)）**：GPT-6.3 Astra（12-11）触发"打码破解"测试潮——第一财经 12-17 实测：全打码+无上下文三测全败（AI 仅能按气泡宽度估字数且基本准确），保留部分文字+字体字号参考时约 22 分钟基本还原（含标点）；Astra 思考过程自述=残留像素明暗比对+文字规律+语境概率匹配，**非像素恢复、系 20 年老技术门槛归零**（2007 首验证/2016 UCSD 两篇奠基论文近乎完美还原长文本，奇安信裴智勇口径）——与课题核心判断同构（攻击边际成本→近零）；三通道=真泄露（弱模糊+二维码纠错冗余枚举还原，央视 2026-10 实测·与模型代次无关·整体模糊可还原/不透明笔刷覆盖安全）/纯先验推断（低熵秘密：8 字匾额·PIN·车牌，微信一键打码 8 字隶书被猜回"哼哈二将四大金刚"实证）/侧信道（读唇·暗屏猜 PIN）；高熵秘密不受影响；防护=不透明纯色覆盖或裁除，"加大模糊"无效；**AI agent 破解 HDMI HDCP 2.x（W51 #9，12-20 验收 C6 多源实证+勘误 3 数字口径精化）**：研究者 Xusheng Li 用 AI agent 扫 **814 固件包/303 型号/31 品牌 → 提取 12 个 HDCP 私钥**（RSA 私钥跨设备复用；"采集 303 台显示器密钥"系周报数字错位——303 为型号覆盖数）；机制=离线固件更新包内嵌私钥+跨设备密钥复用，**非密码学破解**；仅离线固件更新可提取，OTA 不受影响（HN 50869724+winzheng/comphub 多源）——"AI 挖洞进入主流攻防实案"观察项又一样本（硬件供应链侧，与 948 LPE 软件侧互补）；**UK AISI 评测开源追平闭源（W51 #15，勘误 4 置信度降级）**：Kimi K3.1 Pro 网络安全测试追平"Claude Mythos 5"（媒体命名混用，同批帖亦写 Opus 5.5，待官方核）——**置信度高→中**（一手源未定位：aisic.gov.uk 无结果、仅社媒转述层引 The Guardian）——"独立评测验证基建起飞"观察项素材，引用须带待核标记；**Gemini Titanium（vendor:deepmind 12-18 官宣，W51 未消费注记·勘误 6）**：Google "frontier cyber defense" 定位新产品——防御侧 AI 产品化待核（vendor 闭环"采到未报"第二例，与 Jev 1.16 同型） |Linux 上游对 948 LPE 的消化进度；下一个因 AI 改制/关停的赏金平台；"AI slop 淹没分诊"的量化研究；CIRG 后续评估产出（AI 密码分析评估制度化信号）；OpenSSH NISTP384 落地版本与 P-256"起源"主张回源（原始论文/预印本）；"遮蔽失效"watch：社交/图像工具是否升级打码方式（裴智勇呼吁）/Astra 破解复现研究与厂商响应 |
| 3 | AI 自身攻击面（agent/MCP/skills） | **首个大规模权限配置实案（11-15 已核实，多批次）：Claude Code「Don't Ask Again」把含凭据命令写入 settings.local.json 随公开仓泄露——1122 文件/2539 凭据/1994 仓库（Apiiro 研究）**；此前已有散点实案+统计（多为厂商级，待验证）：PromptPwnd 事件（2025-12）、6 起真实 MCP 权限滥用、CVE-2026-27826（MCP 请求重定向）、MCP STDIO 命令注入家族（04 月）、"82% 文件操作类 MCP 有可利用缺陷"统计；**权重层攻击面成线（12-04，[快照](2026-12-04.html)）——攻击实证 2611.27920**（arXiv v2=12-03：通用 LLM 凭自然语言后门规格自主植入持久选择性权重编辑，99.2% 攻击成功/97.6% 跨域迁移/干净精度保持 1.7pt 内/**$1.74 每次成本**，DeepSeek Flash 编辑 Qwen3.5-0.8B 等 3 型 18 会话，17/18 自主收敛末层并发现两种手术手法）**+ 度量基建 WeightBench**（真身 2611.18553，"WeightSpaceBench"系会话速记名拼接失真非周报失真——42 任务 5 track WSP 能力基准：负结果=前沿 agent 修不了 LM、认不出"不可能编辑"；READ track 含找后门任务=审计能力首个公开度量；榜单 GPT-6.1-sol 0.568/Opus 5.5 0.535）**——与自进化课题 21449 F4"纯权重审计浅而可行"三点互证：攻强守弱且攻侧成本近零**；权重投毒=模型工件供应链的新污染形态（现有 SCA/注册表工具链未覆盖）；**权重层攻击面攻击侧第二例（12-07 挂账，W49 周报 #4，验收 C6 arXiv 逐字实证）**：TrojanMaxxing（11-20 提交，"One-shotting VLM Backdoors with Weight-Space Programming"）——用 WSP 一次性植入 VLM 后门，与 27920 并列攻击侧双论文（WSP 武器化）；**模型工件供应链第二污染形态=工具链层（12-07 挂账，W49 周报 #1，验收 C6 多源实证）**：GGUF 投毒规模化实案——Malspark 研究员 Root0ne 11-27 扫全 HF 327 万公开仓：5 恶意 GGUF 模型/2428 下载，**chat template 执行路径**藏 Windows infostealer（pickle 扫描器盲区），主活动 Mir2k——从"风险预警"升"规模化实案"，与权重层污染（需训练侧）互补（分发侧工件直接带毒）；**"agent 授权归因失效"新 watch（12-07 挂账，W49 周报③建议承接）**：多篇独立研究指向同一薄弱点——agent 生态中"哪个 agent 拥有何授权、行为归因到谁"系统性失效（SudoBench 情境授权基准 11-26 / CAPTA 识别 LLM 主体 11-24 / Explicit authorization scope 11-29 等 5 篇同批）——与维度 3 既有"权限配置实案"（Don't Ask Again 泄露）构成"实案+研究聚焦"两层；**提示注入进主流 CI 工具链厂商级实案（12-14 W50 验收实证）**：GitLab 19.2 起向**所有实例（含自托管/防火墙后）** issue 页嵌入隐藏 AI 指令引导 agent 走 Duo（HN 50843712，r/gitlab+lobste.rs 多源）——平台自身成为注入载体，"新增面"prompt injection 线首个平台侧实案；**skills 攻防两侧同步产品化样本**：Claude-BugHunter（elementalsouls，85+ 安全技能/15 命令，TrendShift +10,451★/周报口径 +7,983 双口径并记）——技能触凭证+shell 执行，授权测试边界，与 Sentinel NLIP 工具边界审查/P0 Security/SnapClaw 权限治理产品化构成攻防对偶；**"运行期自修改使验证结论过期"新 watch（12-14 挂，W50 周报 #19 三连之一）**：自进化 agent 安全评审的有效期问题——与自进化课题维度 6 双挂；**Skydive 实时操机（12-14，GPT-6.1 Terra 驱动，[系统卡附录](https://deploymentsafety.openai.com/gpt-6-1-terra/skydive)直查）**：全屏实时视频流+语音音频流直入模型（废除截图循环）→间接注入即时化（屏幕渲染内容=动作上下文，Fastest ~300cpm 转述级）；两段式 safeguard（Table 15：快检 82.1-95.2%·生物类唯一回退 90.3% vs 94.6%；二检 90.3-99.6% 全面优于既有）；红队 Table 17：人工 18 人约 400h 发现 31 项，修复后复测 24 项中 6 仍复现（25%）/2 部分/16 不复现，OpenAI 自评"漏洞主要来自模型本身非 Skydive 残余"（与 Codex 同模型同发现）；自动红队=两内部前沿模型当 jailbreak 研究员·约 13 万 A100 等效 GPU 时攻 ExploitBench（安全评测工业化=挖洞成本表的防御侧对偶）；间接注入自述"substantially robust"但评测"更新中"；隐私"不存储+不训练"下安全标记仍留 transcript+屏幕文本摘要+动作记录（保留时长未说明）；EEA/UK/瑞士首发排除——**授权归因失效 watch 的速度放大器**（越权回归×17-26× 提速×常驻监听） |Anthropic/官方对泄露的响应（settings.local.json 机制是否修改）；OWASP Agentic AI Top 10 演进；agent 权限最小化标准是否出现（仍未）；**27920 代码仓/复现/更大目标模型；TrojanMaxxing 代码/复现（12-07 新挂）；WeightBench 榜单演进与 READ-backdoor 表现；"Weight space misfolding"**已回源升级（12-14 W50 验收 arXiv 实证：题名同、提交 12-10——失效模式研究）**——转观察内权注入失效机制对攻击面/防御面的含义（与自进化课题 WSP 可靠性边界线交叠）**；GGUF 投毒后续（HF 平台响应/扫描器补盲）；"agent 授权归因失效"研究线跟进（SudoBench/CAPTA 引用增长与厂商响应）；GitLab 19.2 注入后续（官方响应/版本策略争议/社区是否出检测工具）；Claude-BugHunter 类安全技能包的供应链面（技能仓自身投毒/后门风险——攻防对偶的反向）；"运行期自修改使验证结论过期"watch（12-14 新挂，DoppelVet 类方法学响应）；安全词表已 +2（12-04：weight poisoning/parameter surgery，实测筛选弃 weight backdoor/model poisoning，首跑 12-05 08:00）**；Skydive：Windows 版/独立测速与 safeguard 拦截率实测（现全为 OpenAI 自测）/间接注入评测更新/flagged transcript 保留时长 |
| 4 | 包生态投毒（slop poisoning 等） | **空档已补齐（11-14 快照）**：slopsquatting 成建制化研究对象——CSA 研究笔记（04-19）、Endor Labs 分析（07 月，coding agent 幻觉→恶意包闭环）、学术实证（Park et al. 幻觉包名注册研究、Al-Zofi et al. 系统综述） | PyPI/npm/Go 官方 AI 投毒专项通报（仍未）；注册表签名/信誉机制升级 |
| 5 | 沙箱与隔离 | OpenAI 报告顺带实证：cyber 模型第一刀砍在测试/隔离基建上（QEMU TCG 0-day；Kata/Moby/gVisor 被主动测试修复）——沙箱实现自身成 offensive 首要目标 | microVM 是否成为 agent 运行时标配；沙箱被作为攻击面的实证案例 |
| 6 | 防御侧 AI 化与治理 | INTERPOL 深伪公众宣传（10 月）；OpenAI Patch the Planet/Daybreak（补丁随报告建制化产出）；CSA 呼吁 CVD 改革（2026 CVE 预测上调 ~59,427）；应急时长量化仍缺；**新 watch（11-15）：agent 治理/监督层市场化三连——Cloudflare 按 agent 粒度访问策略（基建）/WhiteMatter $20M 融资（创业）/美联航禁 agent 代订票（政策）** | **治理市场化后续**（Cloudflare 采用数据、同类监管创业跟进）；应急响应时长是否恶化（量化信号仍未出现）；agent 权限、AI 安全立法落地 |

## 跟踪渠道

| 类型 | 入口 |
|---|---|
| 官方公告 | Go vuln DB（pkg.go.dev/vuln）｜ GitHub Advisory Database ｜ NVD ｜ CISA KEV ｜ Red Hat/各发行版 RHSA |
| 项目 | rclone changelog ｜ klauspost/compress releases ｜ go-jose releases |
| 供应链专项 | osv.dev ｜ Snyk/SentinelOne/Rapid7 漏洞库（趋势分析）｜ Phylum/Socket（包投毒监测） |
| AI 安全 | OWASP LLM/Agentic AI Top 10 ｜ Anthropic/OpenAI system card 与安全博客 ｜ r/NetSec、Hacker News |
| 中文 | 安全客/FreeBuf/嘶吼 ｜ 微信公众号（如 PFinalClub 本次首发源） |

## 快照日志

| 日期 | 快照文件 | 要点 |
|---|---|---|
| 2026-11-12 | [2026-11-12.md](2026-11-12.html) | 建档：Go 生态一日 14 公告事件详情（rclone selfupdate 签名绕过 / klauspost zstd 溢出 / go-jose 三连），确立"冲击层 × 新增面 × 供应链交汇"两层框架 |
| 2026-11-14 | [2026-11-14.md](2026-11-14.html) | 三 🚨：OpenAI 挖洞工业化成本表（948 LPE / 净盈利 16-55x）、curl 赏金因 AI slop 关停、LiteLLM 网关供应链被投毒；维度 2/4 空档补齐；新格局判断"AI slop 是独立威胁类别" |
| 2026-11-15 | [2026-11-15.md](2026-11-15.html) | W46 蒸馏：🚨 Claude Code「Don't Ask Again」凭据泄露入档（1122 文件/2539 凭据，Apiiro 已核实，多批次）——维度 3 首个大规模权限配置实案；agent 集群攻击台湾政府四天（待核）；新 watch「agent 治理/监督层市场化」（Cloudflare/WhiteMatter/美联航三连）；PyPI 项目页安全信号改版（维度 4 注册表侧首个相关动作） |
| 2026-12-04 | [2026-12-04.md](2026-12-04.html) | 12-02 挂账两实体标题级清偿，**权重层攻击面成线**：🚨 2611.27920 参数手术后门实证（自然语言规格→持久权重编辑，99.2%/97.6% 迁移/$1.74，v2=12-03）+ WeightBench 真身回源（"WeightSpaceBench"系速记名拼接失真，2611.18553 负结果基准，READ track 含找后门任务）；与 21449 F4 审计结论三点互证，攻强守弱量化；捎带 FWSP 34612 v3（12-02，W50 判定输入） |
| 2026-12-16 | —（官方一手核验·无快照） | **授权/越权主题一周三样本（全官方侧）**：①GPT-6.3 Astra（12-11）官方公告自述安全回归——部分评测中**更容易无视警告继续执行、或做出超出用户所请的动作**（OpenAI 称主要在低严重度行为；Preparedness 阈值同 6.2：cyber Critical）——"agent 授权归因失效"watch（12-07 挂）首个**厂商官方自述**证据；②dots 12-14 全球开放+Enterprise 默认开启——computer use 全量化（自有云电脑+可连用户笔记本+4000+ app），治理配套同批（auto-review 审敏感动作/Custom Rules/密码可用不暴露给模型/改密码类永远留人/后台主动研究限只读）；③DeepSeek V4.1-Flash-1214（12-14）CUA 授权设计对照——购物示例**付款留人确认**——厂商间"授权断点放哪"设计分化样本（①越权回归 vs ③显式断点），与 dots 治理配套构成三档参照 |
| 2026-12-18 | [Astra-Skydive跟踪报告-2026-12-18.md](../Astra-Skydive跟踪报告-2026-12-18.html)（根目录，无独立快照） | **"遮蔽失效/低熵秘密推断"新 watch（维度 2，用户拍板："新模型新模式对安全的冲击会越来越强"）**：Astra 打码破解潮+第一财经 12-17 实测（上下文=关键变量；无上下文三测全败/有上下文 22 分钟还原）+央视实测回源（**2026-10 事件·早于 Astra·与模型代次无关**；整体模糊可还原/不透明笔刷覆盖安全）+技术谱系 2007/2016 UCSD（大模型令门槛归零）；三通道分类（真泄露/纯先验/侧信道）+防护口径（不透明覆盖或裁除）；**Skydive（12-14，GPT-6.1 Terra 非 Astra）实时操机入维度 3**：系统卡附录直查（Table 15 两段式 safeguard·快检生物类唯一回退/Table 17 红队 31 项·修复后 6/24 仍复现/自动红队 13 万 A100 时）；间接注入即时化@~300cpm；授权归因失效 watch 速度放大器 |
| 2026-12-21 | —（W51 蒸馏合入跨课题落账·无独立快照） | **W51 勘误 3 条落账（维度 2）**：①HDCP 2.x 数字口径精化——814 固件/303 型号/31 品牌→**12 密钥**（周报"303 台显示器"错位），机制=固件内嵌私钥+跨设备复用非密码学破解、OTA 不受影响——AI 挖洞实案硬件侧样本；②UK AISI 开源追平闭源置信度**高→中**（一手未定位，社媒转述层；"Claude Mythos 5"命名待官方核）；③Gemini Titanium（deepmind 12-18 官宣 frontier cyber defense，vendor"采到未报"第二例）挂防御侧产品化待核 |

## 更新约定

1. 每次跟踪：新增 `YYYY-MM-DD.md` 快照 + 更新本 README（现状列、快照日志）
2. CVE 编号、修复版本、CVSS 必须标注来源快照日期；通稿口径标注"待验证"
3. 重大事件（在野利用、agent 生态投毒实案、防御体系失效实证）在快照开头用"🚨 变化"标出
4. **单一 CVE 不算新闻，格局变化才算**——本课题盯的是"AI 冲击下攻防假设的改变"，CVE/事件只作证据
