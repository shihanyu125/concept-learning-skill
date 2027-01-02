# concept-learning-skill

**作业1「用 AI 构建个人概念学习资料生成 Skill」交付仓库。**

仓库里有一个可复用的项目级 Skill（`concept-learner`）、由它生成并经本人核查的三份概念学习资料（Agent、大模型的上下文、Skill）、一份概念关系说明，以及本 README。作业完成之后，本仓库继续作为个人学习仓库使用（扩展内容集中在 `wiki/` 等目录，不影响作业交付路径）。

---

## 一、作业交付清单（一表速查）

| 作业要求 | 仓库位置 | 说明 |
|---|---|---|
| 项目级 Skill（`.workbuddy/skills/<名称>/SKILL.md`，YAML 含 name / description） | `.workbuddy/skills/concept-learner/SKILL.md` | 含适用场景、输入信息、生成步骤、输出结构、资料来源要求、自检要求、可复用性说明 |
| 概念 1：Agent | `learning-materials/agent.html` | 九段式：学习目标 / 核心问题 / 一句话解释 / 核心机制 / 应用场景 / 易混淆与边界 / 自测题 / 可核查来源 / 本人核查笔记 |
| 概念 2：大模型的上下文 | `learning-materials/llm-context.html` | 同上 |
| 概念 3：Skill | `learning-materials/skill.html` | 同上 |
| 概念关系说明 | `learning-materials/concept-relationship.md`（网页版 `concept-relationship.html`） | 文字 + 表格 + Mermaid 图；含「上下文如何影响 Agent」「Skill 如何沉淀可复用知识」「我的判断」 |
| README（用途 / Skill 路径 / 调用方式 / 已生成资料 / 人工核查修改） | 本文件 | — |
| 版本与安全（`.gitignore` 排除敏感信息） | `.gitignore` | 密钥、凭据、缓存等一律排除；例外规则只对 `*.md` 放行 |
| 扩展：用同一个 Skill 生成的第 4 份资料（验证可复用） | `learning-materials/vector-database.html` | 换一个概念「向量数据库」走同一套流程（第 9 段待本人填写） |

> 一个更短的文本版清单见根目录 [`SUBMISSION.md`](SUBMISSION.md)。

---

## 二、仓库用途

- 保存一个**可复用的项目级 Skill**：`concept-learner`，把任意陌生概念学透、沉淀成结构化学习资料。
- 保存由该 Skill 生成、并经本人核查的**概念学习资料**：作业要求的 **3 份**（Agent、大模型的上下文、Skill），加上用于验证可复用性的第 4 份（向量数据库）与概念关系说明。
- 保存一套 **LLM Wiki 个人知识库**（`raw/` / `wiki/` / `graph/` / `tools/` 四层）：独立于作业1的持续学习系统，详见 [`docs/llm-wiki.md`](docs/llm-wiki.md)。

---

## 三、目录结构

```
concept-learning-skill/
├── .workbuddy/
│   └── skills/
│       └── concept-learner/
│           └── SKILL.md            # ★ 项目级 Skill（作业核心交付物）
├── learning-materials/             # 作品输出区
│   ├── agent.html                  # ★ 概念 1：Agent（智能体）
│   ├── llm-context.html            # ★ 概念 2：大模型的上下文
│   ├── skill.html                  # ★ 概念 3：Skill（技能）
│   ├── concept-relationship.md     # ★ 概念关系说明（含 Mermaid 图）
│   ├── concept-relationship.html   #   概念关系说明网页版
│   ├── vector-database.html        #   扩展：第 4 份资料（验证 Skill 可复用）
│   ├── llm-wiki.html               #   扩展：LLM Wiki 概念资料
│   └── pumo.html                   #   扩展：传播学「普莫时代（PUMO）」资料
├── docs/
│   └── llm-wiki.md                 # 扩展：LLM Wiki 个人知识库详细说明
├── SUBMISSION.md                   # 作业交付速查
├── README.md                       # 本文件
├── .gitignore                      # 排除敏感信息
│
│   ── 以下为作业1完成后的扩展内容（不影响作业交付，详见 docs/llm-wiki.md）──
├── AGENTS.md                       # LLM Wiki 规范文件（schema 与工作流）
├── raw/                            # 不可变的事实来源层（只读，只新增）
├── wiki/                           # AI 维护的知识页面（151 页）
├── graph/                          # 知识图谱（graph.json / graph.html）
├── tools/                          # 零依赖 Python 脚本（health / lint / build_graph）
└── python/                         # 早期 Python 练习（01.py / 01.ipynb，非作业内容）
```

★ = 作业 1 评分直接对应的文件。

---

## 四、三个概念的关系（一图速览）

```mermaid
flowchart TB
    subgraph RT["一次任务运行的「大脑」"]
        A["Agent 智能体<br/>执行者 / 决策者"]
        C["上下文 Context<br/>工作记忆 / 工作台"]
    end
    S["Skill 技能包<br/>SKILL.md + 脚本/资源"]

    A -->|"① 判断任务相关，主动读取"| S
    S -.->|"② 指令与流程进入上下文"| C
    A <-->|"③ 每轮读写：目标、历史、工具结果"| C
```

一句话概括：**Agent 是干活的「人」，上下文是它眼前的「工作台」，Skill 是它抽屉里「随用随取的工具手册」。** 详细说明、对照表和「我的判断」在 [`learning-materials/concept-relationship.md`](learning-materials/concept-relationship.md)。

---

## 五、Skill：存放路径与调用方式

- **存放路径**：`.workbuddy/skills/concept-learner/SKILL.md`（项目级 Skill，随仓库版本管理、可分享）。
- **Skill 名称**：`concept-learner`。
- **如何调用**：在 WorkBuddy 中打开本仓库文件夹后，直接说「用 concept-learner 学习某个概念」，例如「用 concept-learner 学习『正则表达式』」。Skill 会按 SKILL.md 的九段式流程生成学习资料。
- **可选输入**：概念名称（必填）、学习深度（入门 / 进阶 / 深入，默认入门）、你的背景、特殊要求。
- **它怎么保证通用**：SKILL.md 不写死任何具体概念，只定义「学透任意概念」的流程；已验证同一套流程产出了 Agent、大模型的上下文、Skill、向量数据库、LLM Wiki 等不同主题的资料。
- **它的产物长什么样**：九段式 HTML —— ①学习目标 ②核心问题 ③一句话解释（含生活类比）④核心机制 / 组成 ⑤一个具体应用场景 ⑥容易混淆的点 / 使用边界 ⑦自测题（含答案）⑧可核查的资料来源（≥3 条）⑨我的理解与核查笔记（仅留占位，由本人填写）。

---

## 六、已生成的学习资料

**作业要求的三份（`concept-learner` 产出）**

| # | 概念 | 文件 | 一句话概括 |
|---|---|---|---|
| 1 | Agent（智能体） | `learning-materials/agent.html` | 能自己拿主意、自己动手做事的 AI 程序 |
| 2 | 大模型的上下文 | `learning-materials/llm-context.html` | 模型一次请求能「看到」的全部内容；装它的容量上限叫上下文窗口 |
| 3 | Skill（技能） | `learning-materials/skill.html` | 打包好的、按需加载的专业能力文件夹 |

**概念关系说明**：`learning-materials/concept-relationship.md`（+ 网页版 `.html`）。

**扩展产出（作业之外，用于验证可复用性与持续学习）**

| 产出 | 文件 | 说明 |
|---|---|---|
| 向量数据库 | `learning-materials/vector-database.html` | 用同一个 Skill 换一个概念生成的第 4 份资料（第 9 段待本人填写） |
| LLM Wiki | `learning-materials/llm-wiki.html` | 先「编译」成页面、再查询的个人知识库模式 |
| 普莫时代（PUMO） | `learning-materials/pumo.html` | 传播学概念资料 |

---

## 七、使用 AI 后的核查与修改记录

本仓库的初稿由 AI 生成，本人阅读、核对并参与了以下修改（多数可在 `git log` 里查到对应提交）：

1. **结构补全**：初稿是七段式；对照作业要求新增「学习目标」「核心问题」，扩充为九段式，并把 HTML 卡片编号统一为 1–9，与 `SKILL.md` 的输出结构一一对应（提交 `782b58c` 等）。
2. **逐条对照官方原文修正事实**（2027-01-02 集中修订，见 `llm-context.html`、`skill.html`、`agent.html`）：
   - **截断机制**：初稿写「一旦内容超过窗口上限，最早的内容会被挤出去（官方叫 truncated）」。核对 OpenAI《Conversation state》原文为 "Tokens generated in excess of the context window limit may be truncated"（说的是**输出**可能被截断），Anthropic 文档则是输入超限报 400 `prompt is too long`。已改为三种情况分写：输入超限报错 / 输出超限截断 / 长对话的「遗忘」来自产品侧的压缩与丢弃策略。
   - **「一视同仁」**：初稿的个人理解写「窗口里每条信息 AI 都一视同仁地记住」，与 Anthropic 文档的 *context rot* 相反。已改写，并在正文补上 context rot。
   - **Skill 的 frontmatter**：初稿写「SKILL.md 顶部**必须**有 YAML，至少写 name 和 description」。核对 Claude Code 官方文档原文 "All fields are optional. Only `description` is recommended" 后，改为区分「Anthropic 规范」与「Claude Code 实现」。
   - **Agent 的机制**：初稿只列了检索 / 工具 / 记忆三件套。补上 Anthropic 原文的循环定义 "LLMs using tools based on environmental feedback in a loop"（观察 → 决定 → 调工具 → 结果写回上下文 → 再决定），并注明三件套出自 augmented LLM。
3. **来源核查**：资料里的 9 条来源链接逐条访问核对（2027-01-02 复测，全部可访问、内容对题），没有伪造链接；修正了 3 处「注释里写了、正文没用到」的悬空引用；给第 4 份资料补了不同来源方的第 3 条来源（Milvus 官方文档）。
4. **自检闭环**：`SKILL.md` 的自检清单从「本人已填写」这类做不到的自查，改成生成时可检查的条目（第 9 段必须留占位、页脚不得写「经本人修改」、来源 ≥3 条且跨来源方）；并据此把 `vector-database.html` 的页脚改成「第 9 段待本人填写」，删掉了 `concept-relationship.html` 残留的模板提示。
5. **概念关系说明重写**：补上「Agent 主动读取 SKILL.md」这条边（原图缺边且有一条重复边）、把「上下文如何影响 Agent」从静态三句话扩成「三步动态例子」、增加「Skill vs 一次性提示词 vs RAG」对照与「什么时候不该用 Skill」边界、并把第五节改写为真正的「我的判断」（原稿只是重述类比）。
6. **安全清理**：收窄 `.gitignore` 的例外规则（由整目录 `!wiki/**` 改为仅 `*.md` 放行，避免把 `wiki/.env`、`raw/token.json` 这类敏感文件重新放回版本控制），并排除含第三方 API 调用的本地练习 notebook；仓库中不含任何 API Key、密码、token 或个人隐私信息。
7. **人工确认**：每份资料第 9 段「我的理解与核查笔记」由本人填写或改写，记下自己的误解、纠正过程与疑问；AI 只负责结构整理与文字润色。

---

## 八、版本与安全

- 全部内容已通过 `git commit` + `git push` 上传到 GitHub，仓库为**公开访问**，教师无需申请权限即可查看。
- `.gitignore` 已排除 `.env*`、`*.key`、`*.pem`、`credentials*`、`secrets*`、`*token*`、`id_rsa*`、`.ssh/`、`.netrc`、缓存与本地练习 notebook；内容层仅对 `*.md` 放行。
- 当前仓库中**没有** API Key、密码、凭据或私人文件；隐私性的工作笔记只存在本机 `.workbuddy/memory/`（已被 `.gitignore` 忽略，不上传）。

---

## 九、踩坑与解决记录

1. **GitHub SSH 端口被网络屏蔽** → 改用 HTTPS + 访问令牌完成认证与推送。
2. **`git push` 时 `github.com` 短暂不可达**（代理 502、直连失败，但 `api.github.com` 正常）→ 曾临时用 GitHub Contents API 同步；网络恢复后改回标准 `git commit` + `git push`，本地与云端历史已对齐。
3. **自动化环境里系统钥匙串凭据不可用** → 改用文件方式保存访问令牌（仅本机、600 权限），不写入仓库。
4. **`.gitignore` 的 `token*` 通配误伤 `wiki/concepts/Token.md`** → 加内容层兜底；后来又发现整目录兜底会放行敏感文件，2027-01-02 收窄为 `!wiki/**/*.md` / `!raw/**/*.md` 并回归测试（`wiki/.env` 等被忽略、`Token.md` 不被误伤）。

---

## 十、扩展：LLM Wiki 个人知识库（摘要）

作业完成之后，本仓库另外接入了一套 **LLM Wiki** 个人知识库（思路来自 Andrej Karpathy，规范参照开源实现 `SamurAIGPT/llm-wiki-agent`）：把学过的资料编译成互相双链的页面，并画出知识图谱。

- 四层：`raw/`（只读事实来源）/ `wiki/`（AI 维护的内容层，共 151 页 = 125 concept + 9 entity + 9 source + 3 synthesis + 5 元页面）/ `graph/`（151 节点 / 809 边 / 17 社区）/ `tools/`（health / lint / build_graph 三个零依赖脚本）。
- 触发词：`ingest raw/xxx.md`、`query: …`、`health`、`lint`、`build graph`。
- 每天 23:19 有一个本地定时任务做体检、摄取、候选征询，简报只写本机 `.workbuddy/memory/daily/`，不上云。

**详细说明（目录职责、五个触发词、人工核查案例、每日任务）见 [`docs/llm-wiki.md`](docs/llm-wiki.md)。**

> 这部分属于作业之外的持续学习系统，不影响作业 1 的评分路径；如果只想看作业，请直接看第一节的交付清单和上面标 ★ 的文件。

---

## 十一、后续迭代

用 `concept-learner` 继续学新概念（新增 `learning-materials/` 下的资料）、继续给 LLM Wiki 喂资料、或新增其他个人 Skill。
