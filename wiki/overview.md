---
title: "Overview — 跨来源综述"
type: synthesis
tags: [meta, overview, synthesis]
sources: [agent, llm-context, skill, vector-database, concept-relationship, llm-wiki-pattern, llm-wiki-learning-material, karpathy-llm-wiki-gist, pumo-era]
last_updated: 2026-12-11
---

# Overview — 跨来源综述

> 本页是**跨所有来源的"活的"综述**，随每次摄取修订。它回答的不是"某一页说了什么"，而是"把这些页放在一起看，整体图景是什么"。

## 这个 wiki 目前在收集什么

一句话：**都在回答同一个问题——怎么让 AI 不只是"聊得好"，而是"真能干活、且越干越省力"。**

已摄取 9 份来源，可归为四条主线与一条支线：

### 线一：AI 的"做事能力"从哪来

- [[Agent]] 是这条线的中心：能自己拿主意、自己动手做事，靠 [[RetrievalAugmentedGeneration|检索]]、[[ToolUse|工具]]、[[Memory|记忆]]三项增强。
- 它的边界由 [[Workflow]] 划出：**下一步由谁决定**——代码写死是 Workflow，模型动态决定才是 Agent。
- 它"变专业"的方式是加载 [[Skill]]；而 Skill 与 [[Prompt|提示词]] 的分界，同样落在**控制权**上：你每轮手动粘贴，还是 AI 按元数据自行判断该不该取用。
- 一个反复被强调的工程立场：**能用简单方案就不要上 Agent**。

### 线二：为什么"记不住"是核心约束

- [[Context]] 是硬约束：窗口有限、超出即截断、窗口内信息被平等对待（不会自动"记住重点"）。它的计量单位是 [[Token]]。
- 应对分两层：内容**还没进**窗口时用 [[ProgressiveDisclosure]]（按需分层加载，别乱吃）；内容**已经在**窗口里时用 [[ContextManagement]]（编辑 / 压缩 / 外置，吃多了怎么消化）。
- 这条约束解释了很多设计：为什么 [[Skill]] 要"平时只预读名片"、为什么 [[RetrievalAugmentedGeneration]] 要控制片段数量、为什么 [[LLMWiki]] 要先把知识编译到外部。

### 线三：把"记不住"从约束变成可管理的工程问题（记忆）

- 根因是**[[Statelessness|模型无状态]]**：每次请求都从头看一遍上下文，"AI 忘了"不是 bug 而是默认状态。见 [[Memory]]。
- 工程上把记忆拆成三段：**写入 / 存储 / 取回**；其中"存储"按作用范围分**三层**——云端（跨设备跨会话）、用户级（跨项目）、工作区（仅当前项目）。
- 工作区记忆内部还分**日志与结论**两个文件：日志**只追加**保真，结论**随时修订**求精炼。混在一起两边都会变差。
- 那条悬了很久的疑问——"说能记住偏好的 AI 靠长期记忆还是重灌上下文"——在这条线上**已实质回答**：不存在"凭空记住"，两条路只是同一机制在不同存储位置上的安排。
- 注意与 [[Skill]] 的分工：**记忆是信息（你是谁、项目什么规矩），技能是流程（这类任务怎么做）**。

### 线四：运行层的两个旋钮——什么时候跑、用多强的模型

- [[Automation]] 管**触发时机**：一次性（`scheduledAt`）与周期性（`rrule`）；识别信号是"每天 / 每周 / 定期 / 定时 / 提醒我"。
  - 它的六条设计原则里，**"prompt 必须自包含"**直接来自线三的无状态前提——到点执行时上下文早已清空，prompt 是唯一的传递通道。
  - 与 [[Workflow]] 的分工：**自动化管"何时跑"，Workflow 管"怎么跑"**，可叠加。
- [[ModelRouting]] 管**能力档位**：轻量 / 默认 / 强推理三档。判断标准不是"任务重要吗"，而是"**需要多少推理**"。
  - 与 [[Token]]、[[Context]] 相连：档位成本的一部分就是 token 计费，这给省上下文添了一层**经济动机**。
- 这两个旋钮是同一类东西：**它们都不改变任务本身，只改变任务"在什么条件下、以多大代价被执行"**。

### 支线：传播学（非 AI 主题）

- 2026-09-13 起新增：为回答"普莫社会是什么"摄取了一份社会环境框架来源，建了概念页 [[PumoEra]]——2025 年利希腾塔勒提出的时代环境框架（极化 / 难以想象 / 质变 / 过热），接替乌卡、巴尼。见 [[pumo-era]]。
- 这条线与 AI 四条线无直接内容交集，但**摄入它的动因是 AI 相关的**：wiki 模式不限主题（判据是"会不会反复用到"，见 [[LLMWiki]]），而学习动作本身由本仓库的 concept-learner 工作流完成。
- **学科理论地图**：沿传播学学科脉络建立起 14 个经典理论页——拟态环境、刻板成见、5W、守门人、两级传播、劝服研究、使用与满足、议程设置、沉默的螺旋、培养理论、传播的偏向、媒介即讯息、编码解码、文化工业，覆盖效果研究、宏观效果、媒介环境与批判学派四大传统。
- **学科本体补齐**：另建 [[CommunicationStudies]]（学科定义与研究对象）、[[SocialInformationSystem]]（系统机制）、[[CommonMeaningSpace]]（传播前提）、[[GoldenAgeOfCommunication]]（学科史）、[[SpiritualIntercourse]]（另一条理论源头）五页，与 [[communication-studies-founding-figures|人物线]] 互链，构成**学科线 + 时间线 + 人物线**的三角，让 14 个理论页有了挂载点。
- **2026-09-14 页级扩展**：经逐条批准，一次新建 **5 个概念页**——[[PublicOpinion]]（舆论 / 公众舆论，附《公众舆论》公版原文逐字核验）、[[TypesOfCommunication]]（传播的类型与层次）、[[OpinionLeader]]（意见领袖）、[[InternationalCommunication]]（国际传播）、[[MCP]]（AI 线的协议层缺口）。概念页 36→**41**。
  - 这一次的特殊之处：**横跨两条线**。前四个把传播学线的"起点（李普曼的先驱概念）—骨架（传播分层）—中介（意见领袖）—当下（国际传播）"补成闭环；第五个补的是 AI 线挂了最久的缺口（[[Anthropic]] 页的"待补充"、[[ToolUse]] 的"待补充"、本条空白清单第 1 条三处同时指向它）。
  - **来源层说明**：[[MCP]] 与 [[InternationalCommunication]] 的部分材料（官方文档、期刊论文、公版全文）**未进入 `raw/`**（公开层新增需先经用户同意），已在各页「来源」段写明 URL 与核验方式。
  - **概念页的来源口径**：这批学科概念页统一采用**教材表述 / 通用共识**的口径，不绑定单一材料；不确定处一律标"待核实"。
- **2026-10-12 页级扩展**：经逐条审核通过，一次新建 **6 个概念页**——[[SymbolicInteraction]]（象征性互动）、[[InformationTheoryAndCybernetics]]（信息论与控制论）、[[HotAndCoolMedia]]（热媒介与冷媒介）属传播学线；[[ClassAndObject]]（类与对象）、[[ModuleAndPackage]]（模块与包）属编程线；[[NeedhamQuestion]]（李约瑟难题）属中西比较线。概念页 44 → **50**。
  - 其中 [[HotAndCoolMedia]] 由 [[MediumIsTheMessage]] 里"冷媒介 / 热媒介"那一节拆出独立成页，把两套同名的"冷热"概念（量媒介 vs 量社会）分开锚定；[[InformationTheoryAndCybernetics]] 补上了 [[LasswellFormula]] 与 [[EncodingDecoding]] 共同的上游依赖——此前这两页的"过程"语言没有出处可挂。
  - **本轮未新增来源**：六页材料取自教材通行表述、官方文档与通用共识，均未进入 `raw/`，故 `sources` 一律留空；不确定处同样标"待核实"。
- **2026-10-24 页级扩展**：经逐条审核通过，一次新建 **18 个概念页 + 2 个实体页**，概念页 50 → **68**，实体页 7 → **9**，页面总数 74 → **94**。
  - **群体传播闭环（10 页）**：[[CollectiveBehavior]]（集合行为）、[[CrowdPsychology]]（群体心理）、[[Conformity]]（从众）、[[GroupPressureAndInformationPressure]]（群体压力与信息压力）、[[AschConformityExperiment]]（阿希三垂线实验）、[[GroupSuggestion]]（群体暗示）、[[GroupImitation]]（群体模仿）、[[Anonymity]]（匿名性）、[[OnlineGathering]]（群聚）、[[Rumor]]（流言）。此前 wiki 里"传播的类型与层次"只到"群体传播"这一层名，层内机制是空的；这一批把它补成了可拆解的机制组。
  - **舆论与危机（2 页）**：[[AllportRumorFormula]]（R = I × A）、[[CrisisPRGoldenHours]]（危机公关的黄金窗口）。两页把 [[Rumor]] 从"现象描述"推到"可计算的量"和"可干预的时点"，并接上 [[PublicOpinion]] 与 [[PseudoEnvironment]]。
  - **自我认知（2 页）**：[[LookingGlassSelf]]（镜中我）、[[JohariWindow]]（约哈里窗口）。属于传播学里"人内传播 / 自我"这一支，此前只有 [[SymbolicInteraction]] 一页孤悬，现互链成组。
  - **人物锚点（2 个实体页）**：[[GustaveLeBon]]（勒庞）、[[HaroldLasswell]]（拉斯韦尔）。前者是群体心理诸页的命题来源，后者填补了 [[LasswellFormula]] 长期"有理论、无人物页"的缺口。
  - **另四页**：[[BargainingPower]]（议价能力，组织与资源分配）、[[ConceptAsTool]]（概念即工具，方法论）、[[WithStatement]]（Python 上下文管理器）、[[WesternPseudohistory]]（西方伪史论，史学辨伪线）。
  - **就地修补**：新增页里发现 6 处残缺双链（缺开括号，形如 `群体暗示|群体暗示]]`），已统一修好；另从 [[ProgressiveDisclosure]]、[[ClassAndObject]]、[[LasswellFormula]]、[[NeedhamQuestion]] 四处补入链，孤儿页归零。
- **2026-12-08 页级扩展**：经用户批准整批直接上云，一次新建 **20 个概念页**，概念页 83 → **103**，页面总数 109 → **129**。
  - **传播学前沿理论线（20 页）**：全部出自 2025 年度综述与年度报告口径——综述级转向 2 页（[[CommunicationAsScene]] 场景化转向、[[MediaInfrastructuralization]] 基础设施化）；理论建构 3 页（[[GroupTheoryOfPoliticalCommunication]]、[[MemorableMessages]]、[[GenerousEpistemology]]）；平台与算法 3 页（[[VisibilityJustice]]、[[MediaAsCognition]]、[[ThreeDimensionalIntegration]]）；智能传播原创概念 10 页（[[MachineSocialCapital]]、[[MediatedAuthenticity]]、[[NewsNarrativeMovement]]、[[HumanMachineSymbiosis]]、[[CognitiveBlending]]、[[NegotiatedDigitalFeedback]]、[[AIKnowledgeDistillation]]、[[SelfInteractionAI]]、[[StackingAndFolding]]、[[MatterStatesIntimacy]]、[[GlobalCommons]]、[[DigitalTwin]]）。这批页面与既有 14 个经典理论页形成「经典—前沿」的对照面：[[MediumIsTheMessage]] → [[MediaAsCognition]] 是「媒介即 X」的三代家谱，[[LasswellFormula]] → [[CommunicationAsScene]] 是线性范式到场景范式的更替，[[TwoStepFlow]] → [[MachineSocialCapital]] 是意见领袖链路到机器中转链路的升级。
  - **来源层说明**：本批材料取自用户提供的年度综述编译页面，原始文献未进入 `raw/`；各页「来源」段写明期刊出处（部分含 DOI），`sources` 留空。
- **2026-12-11 页级扩展：新增 13 概念页**（审核上云），概念页 103（12-10 增 KnowledgeGap 后为 112）→ **125**。两个主题群入网：
  - **经典理论补全与网络时代修正（6 页）**：[[MagicBulletTheory]]（效果研究第一代范式，被伊里县调查证伪的起点）、[[NetworkAgendaSetting]]（议程设置第三层：影响对象从议题节点变成关联结构）、[[ReverseAgendaSetting]]（公众议程反向设置媒体议程，与 NAS 合成双向互构）、[[ReverseSpiralOfSilence]]（沉默的螺旋的网络反向修正）、[[FilterBubble]]（过滤气泡：算法装置层，与信息茧房分工为装置 vs. 结果）、[[ReCentralization]]（再中心化：去中心化之后的平台权力聚拢）。[[AgendaSetting]] 补 NAS 与反向两条入链，[[SpiralOfSilence]] 补反螺旋入链，[[Gatekeeping]] 补再中心化入链。
  - **算法时代受众与广告（4 页）+ 新闻史骨架（3 页）**：[[PseudoDemandAndAlgorithmDomestication]]（伪需求与算法驯化：使用与满足的需求一环被预先安排）、[[TwoRecommendationMechanisms]]（内容推荐与协同过滤）、[[ComputationalAdvertising]]（情境-广告-用户三元匹配）、[[IntegratedMarketingCommunication]]（IMC：台前台后一致）；[[ThreeSocialConditionsOfPennyPress]]（工业革命×内战×西进的叠加共振）、[[ThreeWsContentFormula]]（女人/金钱/犯罪的内容公式）、[[PrefigurativeCulture]]（米德后喻文化：数字反哺的学理源头）。[[UsesAndGratifications]] 补魔弹与伪需求两条入链，[[AttentionResaleChain]] 补三个 W、计算广告、过滤气泡三条入链，[[PennyPressAndKnowledgeMonopoly]] 补两个新闻史页入链，[[NegotiatedDigitalFeedback]] 与 [[CorporateIdentitySystem]] 各补一条。
  - **来源层说明**：材料来自 12 月上旬的传播学与广告史通识整理（教材表述 / 通用共识口径）；出处标注沿用各页「来源」段的诚实分级（已核对二手综述 / 未读原文待核实）。

## 四条线怎么接在一起

```
        ┌──────────── 约束层 ────────────┐
        │  [[Context]] 有限 ← 这是一切设计的起点 │
        │  （根因：模型无状态）              │
        └───────────────┬────────────────┘
                        │
        ┌───────────────┴────────────────┐
        │                                │
   省着用（[[ProgressiveDisclosure]]）   搬进来（[[RetrievalAugmentedGeneration]]）
        │                                │
   [[Skill]] 按需加载             [[VectorDatabase]] 按语义找
        │                                │
        └───────────────┬────────────────┘
                        ▼
                  [[Agent]] 据此行动
                        │
        ┌───────────────┴────────────────┐
        │                                │
  [[Memory]] 把状态外置            [[LLMWiki]] 把知识外置
  （记"干过什么"，分三层）          （记"知道什么"，先编译后查询）
                        │
                        ▼
        ┌────── 运行层：两个旋钮 ──────┐
        │ [[Automation]] 何时跑         │
        │ [[ModelRouting]] 用多强的模型  │
        └──────────────────────────────┘
```

其中"约束层"还有一条常被忽略的支线：窗口真的装满了怎么办——那是 [[ContextManagement]] 的地盘。

## 目前 wiki 的整体判断

1. **最有价值的三个概念页**：[[Agent]]、[[Context]]、[[Skill]]——它们构成了理解其余一切的基础设施。
2. **最值得注意的四组对照**：
   - [[Workflow]] vs [[Agent]] —— 控制权归属
   - [[RetrievalAugmentedGeneration|RAG]] vs [[LLMWiki]] —— 解释器 vs 编译器
   - [[Prompt]] vs [[Skill]] —— 一次性说明 vs 常备说明书
   - [[Memory]] vs [[Skill]] —— 信息 vs 流程

   共同的：**都不是谁取代谁，而是适用场景不同**。四条对照里有三条最终都落在"**控制权 / 归属在谁手上**"这一个问题上。
3. **贯穿全部来源的一条原则**：**human owns verification**。wiki 可以交给 AI 维护，但验证责任在人——这也是本 wiki 给所有不确定信息标"待核实"的原因。

## 已知的空白（下次摄取该补什么）

按价值排序：

1. **MCP（Model Context Protocol）** —— ✅ **已收口（2026-09-14）**：见 [[MCP]]。与 [[Skill]]、[[ToolUse]] 强相关，页内给出"连接层 vs 流程层"的分工，并说明它在本 wiki 载体上的日常形态。材料为 MCP 官方文档与 [[Anthropic]] 公告（外部一手来源，**尚未进入 `raw/`**，故该页 `sources` 字段为空）。
   - **注（2026-09-13 首次记录，2026-09-14 复核仍在）**：这一条是人工复核出来的——它被 3 个页面提到却无页面，已命中"缺页"判据，但 `tools/lint.py` 的「缺页候选」仍报 0（该判据对 MCP 这类缩写不敏感）。**"缺页候选 0"不等于没有缺口**，每次 lint 都要人工再数一遍候选词。
2. **上下文管理的具体做法** —— [[ContextManagement]] 只搭了框架（截断 / 编辑 / 压缩 / 外置四种思路）。缺：各家 context editing 的触发阈值与限制、"context rot" 的确切定义与实测表现、三种做法的成本对比。见 [[Anthropic]]、[[OpenAI]]。
3. **提示词工程的系统方法** —— [[Prompt]] 已建页，但少样本示例、思维链、输出格式约束等具体做法，以及模型厂商侧的**提示词分层**（系统 / 开发者 / 用户）机制，仍完全空白。
4. **工具调用的协议与护栏** —— [[ToolUse]] 目前只讲了"是什么"，没讲报文格式（function calling）、权限控制与 guardrails 的工程做法。
5. **自动化的调度细节与治理** —— [[Automation]] 已建页、六条设计原则已收录，但缺：`rrule` 各字段的确切含义、时区处理、错过执行时间怎么办、失败如何重试与告警、多条自动化如何盘点清理。
6. **模型路由的落地细节** —— [[ModelRouting]] 给了三档取向，但缺：档位与具体模型型号的对应关系、质量与成本的实测数据、是否可由系统自动路由。
7. **[[WorkBuddy]] 平台本身** —— 目前只从本仓库的实际痕迹反推了记忆 / 技能 / 自动化 / 模型档位四块，平台背后的模型提供方与完整能力清单仍空白。
8. **向量数据库的选型与竞品** —— 目前只有 [[Pinecone]] 一家、单一视角（该页来源还是厂商自家文档）。见 [[VectorDatabase]]。
9. **RAG 的模型厂商侧一手材料** —— [[RetrievalAugmentedGeneration]] 目前缺 [[OpenAI]]/[[Anthropic]] 的官方最佳实践。
10. **"多 Agent 协作"** —— [[Agent]] 页面只提及未展开。
11. **本仓库自身的经验** —— `README.md` 里的踩坑记录、[[ConceptLearner]] 的 `SKILL.md` 元数据写法，都还没进 wiki。
12. **三个悬而未决的学习者疑问**（分别记在三个 source 页里）：如何判断一个产品算 Workflow 还是 Agent；"能记住偏好"的 AI 靠长期记忆还是重灌上下文；Skill 与提示词的边界在哪。
    - 第二条：已由 [[Memory]] 的三层记忆分工**实质回答**（保留"人的验证"）→ **实质收口**。
    - 第三条：已由 [[Prompt]] 落成**三条判据**（进入窗口的时机 / 结构 / 谁触发），"存成文件算不算 Skill"已有明确判断方法 → **收口**。
    - 第一条：[[Workflow]] 与 [[Agent]] 的对照已经很完整，但**缺一个可操作的判定流程**（拿到一个产品怎么逐步判断）→ **仍未收口**。

## 修订记录

- **2026-12-08** **页级扩展：新增 8 概念页**（审核上云），概念页 83 → **91**。三个主题群入网：①媒介经济与新闻史三页——[[PennyPressAndKnowledgeMonopoly]]（大众报刊与知识垄断突破口）、[[AttentionResaleChain]]（注意力买卖链：二次销售从便士报到流量）、[[AdvertisingOverheating]]（广告过热：标王是浓缩样本）；②效果研究一页——[[PoliticalPredispositionIndex]]（IPP：既有倾向挡宣传，有限效果论枢纽）；③推论统计两页——[[SamplingDistribution]]（抽样分布：一个点就是一个样本）、[[ConfidenceIntervalTradeoff]]（置信区间：宽窄换把握）；④文化人类学与民俗两页——[[FireAndDomesticationDivide]]（火与驯化：人兽分界与两种火的神话人格）、[[HeHarmonyInFoodCulture]]（和：中国饮食文化的三合）。交叉引用回填：[[UsesAndGratifications]] 补注意力买卖链与大众报刊两条入链，[[TwoStepFlow]] 补 IPP 入链。

- **2026-12-02** **页级扩展：新增 13 概念页**（审核上云），概念页 70 → **83**。四个主题群入网：①广告理论与行业史六页——[[TraditionalModernAdvertisingDivide]]（供需翻转）、[[BrandAdvertisingVsProductAdvertising]]（品牌 vs 产品广告）、[[MultiBrandMatrix]]（多品牌矩阵）、[[AdvertisingAgencySystem]]（代理制）、[[AdvertisingDreamMaking]]（造梦功能）、[[CorporateIdentitySystem]]（CI 三层识别）；②文化研究与传播三页——[[AnachronisticBackfill]]（当代概念回填古代）、[[HeritageLicensingPricingParadox]]（文化授权定价悖论）、[[ConsumerNationalismGuohuoAds]]（消费民族主义与国货广告）；③媒介与内容生产两页——[[PanMediaPerspective]]（泛媒介观）、[[CentralKitchenContentModel]]（中央厨房模式）；④文学与调研各一页——[[HeroicEpics]]（英雄史诗谱系）、[[ParticipantObservationResearch]]（参与式观察）。多页与既有 [[WesternPseudohistory]]、[[CultureIndustry]]、[[MediumIsTheMessage]]、[[Gatekeeping]] 建立交叉引用；广告史与设计线尚有若干下游概念（注意力经济、消费者购买动机等）在审核池排队，其页内双链暂标「待建页」。

- **2026-09-13** 首次成稿。摄取 7 份来源，建立 8 个概念页、6 个实体页、2 个综合页。
- **2026-09-13** 从 `raw/agent.html` 重新摄取 Agent 资料（内容与首次摄取一致，来源层改到 `raw/`）。补建概念页 [[ToolUse]]、[[Memory]]，概念页增至 10 个。
- **2026-09-13** 从 `raw/llm-context.html` 重新摄取上下文资料（内容与首次摄取一致，来源层改到 `raw/`）。补建概念页 [[Token]]、[[ContextManagement]]，概念页增至 12 个。
- **2026-09-13** 从 `raw/skill.html` 重新摄取 Skill 资料（内容与首次摄取一致，来源层改到 `raw/`）。补建概念页 [[Prompt]]（此前被 4 个页面提到却没有自己的页面），概念页增至 13 个；[[Skill]] 补入"个人级 / 项目级存放"，并收录"三组对照"。
- **2026-09-13** **新增一份 AI 工程实践类来源**（本 wiki 首份**非重复**摄取）。新建概念页 [[Automation]]、[[ModelRouting]] 与实体页 [[WorkBuddy]]；重写 [[Memory]] 补入三层分工；线三拆出独立记忆线、新增线四"运行层两个旋钮"；"最值得注意的对照"由三组增至四组。概念页增至 15 个。
- **2026-09-13** **摄取 `raw/pumo-era.md`（首个传播学/社会学线来源）**：为学习「普莫社会」新建概念页 [[PumoEra]] 与 source 页 [[pumo-era]]，概念页增至 16 个；overview 新增"支线"段。来源为 AI 汇编的可核查材料（原论文 DOI + 北师大周敏 2026 论文 PDF）。
- **2026-09-13** **来源迁移收尾 + 首次语义层 lint**：把 `vector-database.html`、`concept-relationship.md` 也复制进 `raw/`——**至此 8 份来源全部指向事实来源层**；随后按 lint 判据做语义层检查，补链 [[ToolUse]]（此前只有 1 条入链）与 [[agent-context-skill-relationship]]、补齐 `index.md` 漏掉的两处来源标注、收录此前未编译的"三个反直觉点"与"什么时候不该建自动化"；统一了 `## 待补` / `## 待补充` 两种章节名，并把 [[LLMWiki]] 的"模式三层 vs 本仓库四层"写清限定语。
- **2026-09-13** **建立传播学学科理论地图**：新建 **14 个传播学经典理论概念页**（拟态环境 / 刻板成见 / 5W / 守门人 / 两级传播 / 劝服研究 / 使用与满足 / 议程设置 / 沉默的螺旋 / 培养理论 / 传播的偏向 / 媒介即讯息 / 编码解码 / 文化工业），概念页 17→**31**。这条支线至此从"单个概念"扩展为"学科理论地图"，覆盖效果研究、宏观效果、媒介环境与批判学派四大传统。
- **2026-09-13** **补齐传播学"学科本体"**：新建 **5 个概念页**（[[CommunicationStudies]]、[[SocialInformationSystem]]、[[CommonMeaningSpace]]、[[GoldenAgeOfCommunication]]、[[SpiritualIntercourse]]）与 **1 个 synthesis 页**（[[communication-studies-founding-figures]]），概念页 31→**36**。补上了此前的结构性失衡——14 个理论页之外，第一次有了**学科总纲（学科线）**、**时间轴（时间线）**与**人物锚点（人物线）**，三者与四位奠基人的既有理论页（[[LasswellFormula]]、[[Gatekeeping]]、[[PersuasionResearch]]、[[TwoStepFlow]]）互链成网。
- **2026-09-13** 接入第 9 份来源 [[llm-wiki-learning-material]]（concept-learner 第 6 份产出《LLM Wiki》学习资料）：新建 source 页并补 [[LLMWiki]] 的适用范围小节。
- **2026-09-14** **元数据与计数校正**：`sources` 字段补入 `llm-wiki-learning-material`（此前只列 10 个 slug）；正文来源总数更正为 9。计数依据为 `wiki/sources/` 实际页面数与建立顺序，与 `README.md` 的 source 计数一致。
- **2026-09-14** **页级扩展：一次新建 5 个概念页**（[[PublicOpinion]]、[[TypesOfCommunication]]、[[OpinionLeader]]、[[InternationalCommunication]]、[[MCP]]），概念页 36→**41**。本轮**没有新增来源**，全部材料来自既有 source 页 + 外部一手材料（MCP 官方文档与 Anthropic 公告、《公众舆论》Gutenberg 公版全文、程曼丽论国际传播、周敏 2026 论文 PDF）。同时收口了空白清单第 1 条（MCP），并回填双链、更新 [[Anthropic]] 与 [[ToolUse]] 的"待补充"段。
- **2026-09-15** **内容结构调整**：整理来源层与主题页，撤下若干不再需要的来源页与主题页；保留的学科概念页统一为**中性来源口径**（教材表述 / 通用共识），并同步 `index.md`、`README.md`、`raw/README.md` 与知识图谱。当前：来源 **9** 份、概念页 **41** 个、实体页 **7** 个、综合页 **3** 个。
- **2026-09-15** **修复整理残留**：上一轮整理在 `concepts/KnowledgeEquity.md` 的「来源」段截出一个空洞，已按其实际依据重写为 5 条外部可核查线索；同页入链由 1 条补至 3 条（从 [[RetrievalAugmentedGeneration]] 与 [[PumoEra]] 各补一条）。本次**未新增页面、未新增来源**，规模不变。
- **2026-09-23** **概念页扩展：新增 3 页**（[[Statelessness]]、[[PythonDataType]]、[[JupyterNotebook]]），概念页 41→**44**，页面总数 65→**68**。本轮**未新增来源**：三页材料取自通用技术共识与官方文档通行表述，未进入 `raw/`。同轮回填入链——[[Memory]]、[[Prompt]] 指向 [[Statelessness]]；[[LLMWiki]] 指向 [[JupyterNotebook]]；[[JupyterNotebook]] 与 [[PythonDataType]] 互链；线三补入无状态页的显式链接。图谱重建为 **68 节点 / 367 边 / 8 社区**。
- **2026-09-28** **图谱产物陈旧漂移修正**：上一轮图谱重建发生在 09-23，而本综述与本仓库操作日志里指向那三个新概念页的条目在其后落笔，导致已发布的图谱边集合落后于实际链接 6 条。重跑图谱构建工具后补齐，规模为 **68 节点 / 373 边**（359 条确定性抽取 + 14 条语义推断）/ **8 个社区**。本次**未新增页面、未新增来源**，规模仍是 68 页；新增边全部是「本综述 / 操作日志 ↔ 那三页」形态，内容页之间没有新关系。
- **2026-10-12** **页级扩展：新增 6 页**（[[SymbolicInteraction]]、[[InformationTheoryAndCybernetics]]、[[NeedhamQuestion]]、[[ClassAndObject]]、[[ModuleAndPackage]]、[[HotAndCoolMedia]]），概念页 44 → **50**，页面总数 68 → **74**。本轮**未新增来源**。同轮回填入链——[[CommonMeaningSpace]] → 象征性互动；[[LasswellFormula]]、[[SocialInformationSystem]] → 信息论与控制论；[[GoldenAgeOfCommunication]] → 李约瑟难题；[[PythonDataType]]、[[JupyterNotebook]] → 类与对象 / 模块与包；[[MediumIsTheMessage]] 的冷热段 → 热媒介与冷媒介。六个新页均至少 1 条入链，断链与孤儿页均为 0。
- **2026-10-24** **页级扩展：新增 20 页**（18 概念 + 2 实体），概念页 50 → **68**，实体页 7 → **9**，页面总数 74 → **94**。主题从「群体传播的机制组」展开：集合行为、群体心理、从众、群体压力与信息压力、阿希实验、群体暗示、群体模仿、匿名性、群聚、流言，再加流言的量化（奥尔波特公式）与干预（危机公关黄金窗口）；另补自我认知两页（镜中我、约哈里窗口）、人物两页（勒庞、拉斯韦尔）、组织与资源分配一页（议价能力）、方法论一页（概念即工具）、编程一页（with 语句）、史学辨伪一页（西方伪史论）。本轮**未新增来源**，`sources` 一律留空，口径为教材表述 / 通用共识。修补：新页内 6 处残缺双链已修；四页补入链后孤儿页归零。
