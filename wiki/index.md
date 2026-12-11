---
title: "Wiki Index"
type: synthesis
tags: [meta, index]
sources: []
last_updated: 2026-12-08
---

# Wiki Index

> 本 wiki 所有页面的目录。**每次摄取（ingest）后必须更新。**
> 用法：提问时先读这一页定位相关页面，再钻进具体页面——不要一上来就翻遍全库。

## Overview

- [Overview](overview.md) — 跨所有来源的"活的"综述，随每次摄取修订

## Sources

- [概念学习资料：Agent（智能体）](sources/agent.md) — Agent = 增强型 LLM，叠加检索/工具/记忆；关键在"下一步由谁决定"（原始资料：[raw/agent.html](../raw/agent.html)）
- [概念学习资料：大模型的上下文](sources/llm-context.md) — 上下文窗口的定义、token 计量、截断行为（原始资料：[raw/llm-context.html](../raw/llm-context.html)）
- [概念学习资料：Skill（技能包）](sources/skill.md) — Skill 的文件夹结构、YAML 元数据与渐进式披露（原始资料：[raw/skill.html](../raw/skill.html)）
- [概念学习资料：向量数据库](sources/vector-database.md) — 按"意思有多接近"检索的数据库，RAG 的地基（原始资料：[raw/vector-database.html](../raw/vector-database.html)）
- [概念关系说明：Agent、上下文、Skill 三者关系](sources/concept-relationship.md) — 不解释单个概念，而是把三者串成闭环（原始资料：[raw/concept-relationship.md](../raw/concept-relationship.md) ｜ [网页版](../raw/concept-relationship.html)）
- [概念学习资料：LLM Wiki](sources/llm-wiki-learning-material.md) — 本仓库自身组织模式的九段式学习资料，concept-learner 第 6 份产出（原始资料：[raw/llm-wiki.html](../raw/llm-wiki.html)）
- [LLM Wiki 模式](sources/llm-wiki-pattern.md) — 本仓库所安装模式的目录布局与四条工作流
- [Karpathy 的 llm-wiki 原始材料](sources/karpathy-llm-wiki-gist.md) — 编译器 vs 解释器、三层架构、规模与边界（含待核实标注）
- [概念学习资料：普莫时代（PUMO）](sources/pumo-era.md) — 2025 年提出的最新时代环境框架：极化、难以想象、质变、过热（原始资料：[raw/pumo-era.md](../raw/pumo-era.md)）

## Entities

- [Anthropic](entities/Anthropic.md) — Claude 的开发方；Agent/Workflow、Skill、Context 三个主题的主要来源
- [OpenAI](entities/OpenAI.md) — GPT 与 Agents SDK 的开发方；来源方之一
- [Pinecone](entities/Pinecone.md) — 向量数据库代表厂商
- [AndrejKarpathy](entities/AndrejKarpathy.md) — LLM Wiki 模式的提出者
- [LlmWikiAgent](entities/LlmWikiAgent.md) — 开源参考实现 `SamurAIGPT/llm-wiki-agent`，本仓库的规范参照
- [ConceptLearner](entities/ConceptLearner.md) — 本仓库里真实存在的概念学习 Skill，是 [[Skill]] 的活例子
- [WorkBuddy](entities/WorkBuddy.md) — 本 wiki 所在的 Agent 平台；记忆分层、自动化、模型档位三个主题的共同载体
- [GustaveLeBon（古斯塔夫·勒庞）](entities/GustaveLeBon.md) — 群体心理学的源头人物，《乌合之众》作者；"心理群体"这一区分的提出者
- [HaroldLasswell（哈罗德·拉斯韦尔）](entities/HaroldLasswell.md) — 传播学四大奠基人之一，政治学出身；5W 与三功能说的提出者

## Concepts

- [Agent（智能体）](concepts/Agent.md) — 能自己拿主意、自己动手做事的 AI 程序
- [Context（上下文）](concepts/Context.md) — 模型单次请求能看到的全部内容及其上限
- [Token（词元）](concepts/Token.md) — 上下文的计量单位；"还剩多少余量"就是靠它算的
- [ContextManagement（上下文管理）](concepts/ContextManagement.md) — 窗口满了之后怎么办：编辑 / 压缩 / 外置
- [ToolUse（工具调用）](concepts/ToolUse.md) — 让模型从"只会说"变成"真能动手"的那座桥
- [MCP（Model Context Protocol）](concepts/MCP.md) — AI 接外部世界的"通用插座"；host/client/server 三角色 + tools/resources/prompts 三原语
- [Memory（记忆）](concepts/Memory.md) — 让 AI 跨步骤保持连贯；分云端 / 用户级 / 工作区三层
- [Skill（技能包）](concepts/Skill.md) — 打包好的专业能力文件夹，按需加载；分个人级与项目级存放
- [Prompt（提示词）](concepts/Prompt.md) — 一次性输入，用完即散；与 Skill 的分界在于"谁决定它何时进入上下文"
- [ProgressiveDisclosure（渐进式披露）](concepts/ProgressiveDisclosure.md) — 按需分层加载，节约上下文的核心策略
- [Workflow（工作流）](concepts/Workflow.md) — 流程由代码写死；Agent 的对照面
- [Automation（自动化）](concepts/Automation.md) — 让任务到点自己跑：一次性 vs 周期性，以及六条设计原则
- [ModelRouting（选模型策略）](concepts/ModelRouting.md) — 按"任务需要多少推理"选档位，而不是一律上最强
- [VectorDatabase（向量数据库）](concepts/VectorDatabase.md) — 按语义相似度检索的数据库
- [RetrievalAugmentedGeneration（RAG）](concepts/RetrievalAugmentedGeneration.md) — 先检索、再生成；与 LLM Wiki 形成对照
- [LLMWiki（LLM Wiki 模式）](concepts/LLMWiki.md) — 编译式知识库：先编译，再查询
- [PumoEra（普莫时代 / PUMO）](concepts/PumoEra.md) — 2025 年提出的时代环境框架：极化、难以想象、质变、过热；首个传播学线概念
- [KnowledgeEquity（知识公平）](concepts/KnowledgeEquity.md) — 公共知识库中被记录与呈现的机会不均等；维基偏差会传导成 AI 偏差
- [PseudoEnvironment（拟态环境）](concepts/PseudoEnvironment.md) — 我们活在媒介转述的世界里；李普曼 1922
- [Stereotype（刻板成见）](concepts/Stereotype.md) — 先有图样再看世界，滤镜决定你能看见什么；李普曼 1922
- [PublicOpinion（舆论 / 公众舆论）](concepts/PublicOpinion.md) — 舆论是"头脑里的图景"而非民意；附《公众舆论》公版原文逐字核验；李普曼 1922
- [LasswellFormula（拉斯韦尔 5W 模式与三功能）](concepts/LasswellFormula.md) — 传播学的研究地图：谁→说什么→渠道→对谁→效果；1948
- [Gatekeeping（守门人）](concepts/Gatekeeping.md) — 信息到你面前前总有"采购员"把关；卢因 1947
- [TwoStepFlow（两级传播与意见领袖）](concepts/TwoStepFlow.md) — 媒介先说服身边更懂的人，再由他影响你；有限效果论起点
- [OpinionLeader（意见领袖）](concepts/OpinionLeader.md) — 在某件具体事上"身边人会去问"的那个人；与守门人、KOL 的分工
- [PersuasionResearch（劝服研究 / 耶鲁学派）](concepts/PersuasionResearch.md) — 用实验拆解"怎么说才更说服人"；霍夫兰 1953
- [UsesAndGratifications（使用与满足）](concepts/UsesAndGratifications.md) — 别问媒介对你做了什么，问你对媒介做了什么；卡茨 1974
- [AgendaSetting（议程设置）](concepts/AgendaSetting.md) — 媒介不能决定你怎么想，但很能决定你想什么；1972
- [SpiralOfSilence（沉默的螺旋）](concepts/SpiralOfSilence.md) — 怕孤立使少数派闭嘴、多数声浪越滚越大；1980
- [CultivationTheory（培养理论）](concepts/CultivationTheory.md) — 电视不改变你一时想法，它把你"泡"出世界观；格伯纳
- [KnowledgeGap（知沟）](concepts/KnowledgeGap.md) — 信息变多，知识差距反而拉大；蒂奇诺等 1970
- [BiasOfCommunication（传播的偏向）](concepts/BiasOfCommunication.md) — 文明用什么媒介就长成什么形状；英尼斯 1951
- [MediumIsTheMessage（媒介即讯息）](concepts/MediumIsTheMessage.md) — 改变社会的是媒介本身，不是它运送的内容；麦克卢汉 1964
- [EncodingDecoding（编码 / 解码）](concepts/EncodingDecoding.md) — 传者装意义、观者按立场拆；三种解码姿态；霍尔 1973
- [CultureIndustry（文化工业）](concepts/CultureIndustry.md) — 文化被流水线化成罐头：包装不同、配方一致；法兰克福学派 1947
- [CommunicationStudies（传播学：学科定义与研究对象）](concepts/CommunicationStudies.md) — 研究社会信息系统及其运行规律的科学；人内→大众传播的谱系
- [SocialInformationSystem（社会信息系统）](concepts/SocialInformationSystem.md) — 学科对象的说明书：开放性、双重偶然性、两类故障、自我修复
- [CommonMeaningSpace（共同意义空间）](concepts/CommonMeaningSpace.md) — 传播成立的前提：没有共同地面就"传而不通"
- [TypesOfCommunication（传播的类型与层次）](concepts/TypesOfCommunication.md) — 人内 / 人际 / 群体 / 组织 / 大众：传播不是单个动作，而是层层放大的系统
- [GoldenAgeOfCommunication（传播学的黄金三十年）](concepts/GoldenAgeOfCommunication.md) — 为何诞生于 20 世纪初的美国：技术/政治/经济/社会/学术五条件
- [SpiritualIntercourse（精神交往理论）](concepts/SpiritualIntercourse.md) — 马克思、恩格斯：物质交往决定精神交往；用时间消灭空间
- [InternationalCommunication（国际传播）](concepts/InternationalCommunication.md) — 以国家为主体的跨国界传播：两个方向、三个特征、普莫时代的韧性
- [Statelessness（无状态）](concepts/Statelessness.md) — 系统不保留上一次调用的痕迹；记忆、上下文、外置存储三条线共同的那块地基
- [PythonDataType（Python 数据类型）](concepts/PythonDataType.md) — 类型决定一个值能做什么：核心类型与容器类型，以及"括号口诀"
- [JupyterNotebook（Jupyter Notebook）](concepts/JupyterNotebook.md) — 既是笔记又是程序：单元、内核与可复现的操作记录
- [SymbolicInteraction（象征性互动）](concepts/SymbolicInteraction.md) — 用具体事物表示抽象含义，再以符号为中介互动；米德提出、布鲁默系统化
- [InformationTheoryAndCybernetics（信息论与控制论）](concepts/InformationTheoryAndCybernetics.md) — 信源—编码—信道—解码—信宿 + 反馈：传播学最早借来的那套"过程"语言
- [NeedhamQuestion（李约瑟难题）](concepts/NeedhamQuestion.md) — 技术长期领先，为何没有发生近代科学革命；价值在提问方式
- [ClassAndObject（类与对象）](concepts/ClassAndObject.md) — 类是图纸、对象是按图造出的实物；self 指谁被调用就指谁
- [ModuleAndPackage（模块与包）](concepts/ModuleAndPackage.md) — 一个 .py 文件即一个模块；拆开写、导入用，包是模块的上一层
- [HotAndCoolMedia（热媒介与冷媒介）](concepts/HotAndCoolMedia.md) — 冷热量的不是温度而是"受众要不要补全"；含电视归类的争议与两套冷热概念的辨析
- [CollectiveBehavior（集合行为）](concepts/CollectiveBehavior.md) — 某种刺激下发生的非常态社会集合；缺一个关键词，定义就不完整
- [CrowdPsychology（群体心理）](concepts/CrowdPsychology.md) — 一群人凑到一起不是简单相加：理智被削弱，同时获得群体共有的属性
- [Conformity（从众）](concepts/Conformity.md) — 在群体压力下改变自己的判断或行为，哪怕答案一眼可辨
- [GroupPressureAndInformationPressure（群体压力与信息压力）](concepts/GroupPressureAndInformationPressure.md) — 趋同的两台发动机：怕被孤立，与"说的人多就比较可信"
- [AschConformityExperiment（阿希三垂线实验）](concepts/AschConformityExperiment.md) — 把从众做成可重复实验的那一次；关键是"一个人 vs 一群同谋"
- [GroupSuggestion（群体暗示）](concepts/GroupSuggestion.md) — 情绪先于事实到达：身体先动，判断后到
- [GroupImitation（群体模仿）](concepts/GroupImitation.md) — 行为向多数看齐，且是不自觉的复制
- [Anonymity（匿名性）](concepts/Anonymity.md) — 身份被淹没后，自我约束与社会代价一起失效
- [OnlineGathering（群聚）](concepts/OnlineGathering.md) — 集合行为的线上形态：话题驱动、可匿名、来得快去得也快
- [Rumor（流言）](concepts/Rumor.md) — 信源不明、无法确认的信息，在恐惧与模糊中高速扩散
- [AllportRumorFormula（奥尔波特公式）](concepts/AllportRumorFormula.md) — R = I × A：流言量正比于重要性乘模糊性，任一为零则不传
- [CrisisPRGoldenHours（危机公关的黄金窗口）](concepts/CrisisPRGoldenHours.md) — 首响时间就是战场：抢在信息真空被填满之前压缩模糊性
- [LookingGlassSelf（镜中我）](concepts/LookingGlassSelf.md) — 人的自我概念来自"我以为别人怎么看我"；库利 1902
- [JohariWindow（约哈里窗口）](concepts/JohariWindow.md) — 自我认知的四格：我知道 / 我不知道 × 别人知道 / 别人不知道
- [BargainingPower（议价能力）](concepts/BargainingPower.md) — 一个机构能说多硬的话，取决于手里有多少别人需要的东西；专业水平不在这张表上
- [ConceptAsTool（概念即工具）](concepts/ConceptAsTool.md) — 手里有锤子才看得见冰箱：概念决定你能不能提出问题
- [WithStatement（with 语句）](concepts/WithStatement.md) — 上下文管理器：不管中途是否出错，退出时都把资源收干净
- [WesternPseudohistory（西方伪史论）](concepts/WesternPseudohistory.md) — 一类主张"西方古典文明系伪造"的叙事；与疑古、辨伪的分界在可证伪性与证据完整性
- [MediaArchaeology（媒介考古学）](concepts/MediaArchaeology.md) — 把媒介当装置、专挖死媒介：问"这台机器让什么成为可能"，不问"它表达了什么"
- [MediaGeography（媒介地理学）](concepts/MediaGeography.md) — 媒介与空间、地方互相生成；邵培仁五要素 + Adams 四象限；别与"媒介地质学"混
- [AnachronisticBackfill（当代概念回填古代）](concepts/AnachronisticBackfill.md) — 把今天的观念塞进古代叙事当"古人也这么想"；判断入手点是埋藏过程，不是画面感人程度
- [HeritageLicensingPricingParadox（文化授权定价悖论）](concepts/HeritageLicensingPricingParadox.md) — 文创的传播目标（越广越好）与商业逻辑（稀缺才贵）天然打架；卖的是情怀，情怀定价靠稀缺
- [HeroicEpics（英雄史诗谱系）](concepts/HeroicEpics.md) — 藏蒙柯三大史诗与《吉尔伽美什》一头一尾撑起史诗坐标系；中华文学是多民族交融的整体
- [ConsumerNationalismGuohuoAds（消费民族主义与国货广告）](concepts/ConsumerNationalismGuohuoAds.md) — 把"买什么"说成"爱不爱国"：近代广告最持久的修辞；爱国动员与商业算计常是同一句话
- [PanMediaPerspective（泛媒介观）](concepts/PanMediaPerspective.md) — 凡是延伸、转换、重塑了人的某种能力或经验的东西都算媒介；照明没有内容却重塑了作息与城市
- [CentralKitchenContentModel（中央厨房模式）](concepts/CentralKitchenContentModel.md) — 一次采集、多种生成、多端分发；集约化提效，也把选题多样性押在同一个入口上
- [TraditionalModernAdvertisingDivide（传统广告与现代广告的分水岭）](concepts/TraditionalModernAdvertisingDivide.md) — "我有啥"vs"你要啥"：分水岭不是创意水平，是供需关系的翻转
- [ParticipantObservationResearch（参与式观察调研法）](concepts/ParticipantObservationResearch.md) — 有质量的调查是进入使用现场：同吃同住、蹲点、亲自用；问卷只能问出对方"知道并且愿意说"的
- [MultiBrandMatrix（多品牌矩阵）](concepts/MultiBrandMatrix.md) — 东边不亮西边亮：多品牌全价段罩住市场；增长期用矩阵抢地盘，收缩期砍矩阵保利润
- [AdvertisingAgencySystem（广告代理制）](concepts/AdvertisingAgencySystem.md) — 卡在广告主与媒体之间的制度化中间商：服务费＋媒体让渡的固定比例代理费；代理的对象是版面和时段
- [BrandAdvertisingVsProductAdvertising（品牌广告与产品广告）](concepts/BrandAdvertisingVsProductAdvertising.md) — 卖"记住这个名字"还是"记住这个卖点"；评估标准取决于买的是当期销量还是长期认知资产
- [AdvertisingDreamMaking（广告的造梦功能）](concepts/AdvertisingDreamMaking.md) — 把匮乏年代的欲望对象拍给你看；今天失效不是广告人变笨，是匮乏没了、情绪转向断舍离
- [CorporateIdentitySystem（CI 企业形象识别）](concepts/CorporateIdentitySystem.md) — 理念/行为/视觉三层打包的识别系统：MI 是灵魂、BI 是手脚、VI 是脸面；商标是名字，CI 是人设
- [CommunicationAsScene（作为场景的沟通）](concepts/CommunicationAsScene.md) — 场景不是传播发生的地点，场景就是传播本身；2025 年度综述的「场景化转向」
- [MediaInfrastructuralization（媒介基础设施化）](concepts/MediaInfrastructuralization.md) — 把媒介当水电公路一样的底层系统研究：技术架构、协议标准、网络化关系三要素
- [GroupTheoryOfPoliticalCommunication（政治传播的群体理论）](concepts/GroupTheoryOfPoliticalCommunication.md) — 群体才是基本单元：群体靠传播长出来、与政治围绕权力互相塑造
- [MemorableMessages（难忘信息理论）](concepts/MemorableMessages.md) — 一句话记二十年还能重塑自我：2025 年补齐时间性、效价协商、语境、社会化、可颠覆五命题
- [VisibilityJustice（可见性正义）](concepts/VisibilityJustice.md) — 「被看见」成了稀缺资源，算法决定谁能被看见——可见性既是权力资源也是规训机制
- [DigitalTwin（数字孪生）](concepts/DigitalTwin.md) — 不是现实的镜子，是代码搭的可操作环境：风被写成可调用、可替换、可计价的代码
- [MachineSocialCapital（机器社会资本）](concepts/MachineSocialCapital.md) — 大模型成为交往节点，但本质是对人的社会资本的高效中转，不是取代
- [MediatedAuthenticity（介态真实）](concepts/MediatedAuthenticity.md) — AI 复生里「说真不真、说假不假」的真实感：靠互动撑起来，错一句就散
- [GenerousEpistemology（慷慨认识论）](concepts/GenerousEpistemology.md) — 「谁说的都先算一份」：门槛降了，被挡的人进来了，谣言也一起进来了
- [MediaAsCognition（媒介即认知）](concepts/MediaAsCognition.md) — 媒介即讯息 → 隐喻 → 认知的第三代：AI 搜索连「我自己想吃什么」这步都代劳了
- [NewsNarrativeMovement（新闻叙事运动）](concepts/NewsNarrativeMovement.md) — 新闻单元从「一篇报道」变成围绕事件的多元主体接力叙事实践
- [HumanMachineSymbiosis（人机共生）](concepts/HumanMachineSymbiosis.md) — 机器从交互行动者升级为交互主体：从「我使唤它」到「我们一起干活」
- [CognitiveBlending（认知混合）](concepts/CognitiveBlending.md) — 新闻认知是记者、算法、用户、平台多方认知搅在一起后的产物，不再单人头脑工作
- [NegotiatedDigitalFeedback（协商式数字反哺）](concepts/NegotiatedDigitalFeedback.md) — 反哺不是单方面教：长辈会不满、会讨价还价，按自己的节奏协商出学会的版本
- [AIKnowledgeDistillation（AI 大模型知识蒸馏）](concepts/AIKnowledgeDistillation.md) — 知识过大模型「蒸馏器」后：真实还原、部分还原、传播失真、传播幻象四种结果
- [SelfInteractionAI（自我互动论 · AI 时代）](concepts/SelfInteractionAI.md) — 人机对话本质是为人类主体服务的自我互动：AI 是镜状的对话搭子
- [StackingAndFolding（堆叠与展褶）](concepts/StackingAndFolding.md) — 借德勒兹褶子看人机交互：每轮对话都在信息空间上叠一层、展一道
- [MatterStatesIntimacy（气态／液态／固态亲密）](concepts/MatterStatesIntimacy.md) — 人机亲密关系的三个物态阶段与「间歇性中辍」：固态也能退回气态
- [GlobalCommons（全球共通）](concepts/GlobalCommons.md) — DeepSeek 开源后提的范式：基础设施、数据、文化意义、主体间四个层次的共享
- [ThreeDimensionalIntegration（算法—情绪—意义三维整合）](concepts/ThreeDimensionalIntegration.md) — 计算传播学的整合框架：技术、心理、文化三条线拧成一股绳，别各管一段
- [PennyPressAndKnowledgeMonopoly（大众报刊：知识垄断的突破口）](concepts/PennyPressAndKnowledgeMonopoly.md) — 价格降到最小货币单位、内容转向日常生活：媒介第一次走到普通读者手里；「大众」的教材平视与《乌合之众》精英俯视不是一回事
- [AttentionResaleChain（注意力买卖链）](concepts/AttentionResaleChain.md) — 一次卖内容常常亏、二次卖注意力才是利润：从便士报到流量，同一本旧账的当代结算名
- [PoliticalPredispositionIndex（政治既有倾向指数 IPP）](concepts/PoliticalPredispositionIndex.md) — 进场前立场已定，媒介宣传多半被弹回；伊里县调查终结魔弹想象，假说结构可外推到消费与理解
- [AdvertisingOverheating（广告过热）](concepts/AdvertisingOverheating.md) — 广告增速跑在内容与质量前面：版面暴增、人情广告、新闻广告、标王；标王是浓缩样本
- [SamplingDistribution（抽样分布）](concepts/SamplingDistribution.md) — 不是数据的分布，是统计量的分布：一个点就是一个样本；大数定律垫底，中间高两边低
- [ConfidenceIntervalTradeoff（置信区间与置信水平）](concepts/ConfidenceIntervalTradeoff.md) — 宽窄换把握：越宽越容易罩住但越没用，越窄越精确但越容易落空；两个数必须一起报
- [FireAndDomesticationDivide（火与驯化：人兽分界）](concepts/FireAndDomesticationDivide.md) — 火把不能吃的变成能吃的，驯化把野兽变成依附于人的家畜；盗火受罚与钻木成圣，神话给技术定价的方式是文化性格
- [HeHarmonyInFoodCulture（和：中国饮食文化的底层逻辑）](concepts/HeHarmonyInFoodCulture.md) — 字义即「把不同的东西弄到一块儿」：食材之和、滋味之和、意境之和；节日食物是仪式的开关
- [MagicBulletTheory（魔弹论）](concepts/MagicBulletTheory.md) — 效果研究第一代范式：媒介是魔弹、受众是靶子；伊里县调查证伪后，效果研究从媒介本位转向受众本位
- [ThreeSocialConditionsOfPennyPress（大众报纸诞生的三个社会条件）](concepts/ThreeSocialConditionsOfPennyPress.md) — 工业革命造出必须快卖的商品、内战把社会切换成市场购买、西进铺好基建与读者群——三者叠加共振才等来廉价报纸
- [ThreeWsContentFormula（三个 W：大众报纸的内容公式）](concepts/ThreeWsContentFormula.md) — 女人、金钱、犯罪三类共同兴趣配煽情手法：大众报纸商业模式的内容引擎，今天热搜与短视频的三大流量池仍与之同构
- [ComputationalAdvertising（计算广告）](concepts/ComputationalAdvertising.md) — 不是广告形态而是运作方法：情境、广告、用户三者匹配；精准投放解决人对，它进一步要求时机与语境也对
- [IntegratedMarketingCommunication（整合营销传播 IMC）](concepts/IntegratedMarketingCommunication.md) — 台前台后必须是一个人设：员工言行、代工厂与关联方新闻同样在塑造认知；检验法是出得厅堂也对得上后厨
- [PseudoDemandAndAlgorithmDomestication（伪需求与算法驯化）](concepts/PseudoDemandAndAlgorithmDomestication.md) — 推送先于欲望，刷到的内容被投喂成伪需求；以为在用算法，实际被算法塑造——使用与满足链条的需求一环被人预先安排
- [TwoRecommendationMechanisms（两种推荐机制）](concepts/TwoRecommendationMechanisms.md) — 基于内容的推荐只看你本人，协同过滤把画像扩成「你+关系网」：朋友搜过的东西出现在你面前，且你不知情
- [FilterBubble（过滤气泡）](concepts/FilterBubble.md) — 算法按个人画像持续生成看不见的个性化过滤层：你没主动挑选、也察觉不到它的存在；与信息茧房的分工是装置 vs. 结果
- [ReCentralization（再中心化）](concepts/ReCentralization.md) — 去中心化之后流量分配权、数据与规则制定权悄悄聚拢到平台：新中心比旧媒体中心更不透明
- [NetworkAgendaSetting（网络议程设置 NAS）](concepts/NetworkAgendaSetting.md) — 议程设置第三层次：媒体影响的对象从议题节点变成议题间的关联结构；算法共现投喂天然是 NAS 式操作
- [ReverseAgendaSetting（反向议程设置）](concepts/ReverseAgendaSetting.md) — 议程箭头掉头：公众网络热议反过来设置传统媒体议程；与 NAS 合起来才是双向互构的完整图景
- [ReverseSpiralOfSilence（反沉默螺旋）](concepts/ReverseSpiralOfSilence.md) — 匿名削弱孤立恐惧、圈层聚合提供替代气候感知：少数意见可能越压越响；参照系从全社会换成圈层+平台可见性
- [PrefigurativeCulture（后喻文化）](concepts/PrefigurativeCulture.md) — 米德三型框架的第三型：变化快到长辈经验整体过期时文化传承箭头掉头——数字反哺、技术反哺的学理源头

## Syntheses

- [Agent、上下文、Skill 三者是什么关系？](syntheses/agent-context-skill-relationship.md) — 三者的定位、闭环与两条关键因果链
- [为什么要「先编译」而不是「每次检索」？](syntheses/why-compile-not-retrieve.md) — 编译式 wiki 与 RAG 的差异、边界与不可让渡的原则
- [四大奠基人与施拉姆（人物—出身—理论对照）](syntheses/communication-studies-founding-figures.md) — 传播学史的人物线：谁是谁、谁属于哪个学科、合起来干了什么
