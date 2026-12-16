# Personal LLM Wiki · 个人知识库

把本仓库的网址发给你的 AI，再说：

> 根据该仓库帮我个性化配置知识库

Send your AI the URL of this repository and say:

> Use this repository to set up a personalized knowledge base for me.

AI 将先了解你的习惯，再帮你保存资料、整理主题，并在回答时给出来源。知识库使用普通 Markdown 文件，Obsidian 可选；仓库同时提供可直接发给 AI 生成工程化 Agent Skill 的提示词（含支持多分支类 Submodule 隔离的 Obsidian 知识库与专业实验报告工作流）。 / The AI will learn your habits, help you save sources, organize topics, and cite evidence in answers. Your wiki uses ordinary Markdown files; Obsidian is optional. This repository also includes ready-to-use Agent Skill prompts for building a multi-branch, submodule-isolated Obsidian LLM Wiki and a scientific lab-report workflow.

## 给 AI 的启动卡 / Startup card for AI

如果 AI 无法打开这个网址，复制以下整段发给它。 / If your AI cannot open this URL, copy the entire block below into the chat.

```text
请帮我配置个人知识库。使用我的对话语言，第一条回复直接问：
“你最近存过什么东西，希望下次用它帮你做什么？例如课程笔记用于考前自测，或者攻略用于安排周末行程。”
每轮最多问两个问题，按已有回答只追问会影响配置的事：目标、资料类型、设备和可用工具、希望的答案格式、整理习惯及保存位置。让我跳过或让你选择，给出合理默认值。不要要求技术知识。先用两三句话复述个性化的组织方式、保存位置和日常使用方法，等我确认或纠正后建库。
检测你实际具备的能力：能写文件就询问保存位置，在独立个人目录创建；能提供附件就生成 ZIP；只能输出文字就交付一份包含规则、原文、索引、知识页和日志的完整 Markdown。不要声称完成了未实际执行的操作。已存在个人库时先读取并保留内容，再按我要求更新。附件或文字模式每次改动后提供最新版，并告诉我下次要重新上传或粘贴它。
个人库需有首页、我的偏好和维护规则、原始资料、主题页、索引和日志。原始资料保持原貌；每份资料记录稳定编号、标题、来源、日期和可定位的原文位置。重复资料复用原编号，变化版本保留并关联。新资料要更新相关主题与索引，冲突和勘误保留双方来源及状态。回答引用编号和原文位置，资料不足时说明，不能编造来源。检查失效链接、重复、冲突和待补内容。无法读取截图或链接时请求可读文字，不要假装读到。
邀请我提供一份自己的资料，现场收录并回答一个有出处的问题；我暂时没有资料时可用明确标为演示的虚构样例。交付时告诉我知识库保存在哪里、怎样打开，以及新聊天如何继续。公开模板和我的个人资料分别保存，未经我要求不公开我的内容。

Help me set up a personal knowledge base. Use my conversation language. Your first reply should ask: “What have you saved recently, and what would you like it to help you do later? For example, course notes for a quiz or travel ideas for a weekend itinerary.”
Ask at most two questions per turn. Based on what I have already said, ask only about choices that affect the setup: my goal, source types, devices and available tools, answer format, organizing habits, and storage location. Let me skip or ask you to choose sensible defaults. Assume no technical knowledge. Summarize the proposed organization, storage and daily use in two or three sentences, and wait for my confirmation or correction before creating anything.
Determine your actual capabilities. If you can write files, ask where to put an independent personal folder and create it there. If you can supply an attachment, deliver a ZIP. If you can only output text, deliver one complete Markdown document with rules, source text, index, wiki pages and log. Do not claim to have performed actions you cannot perform. Read and preserve an existing personal wiki before making requested updates. After changes in attachment or text mode, deliver the updated version and explain what to upload or paste in a new chat.
Include a home page, my preferences and maintenance rules, original sources, topic pages, index and log. Keep source originals intact. Record a stable ID, title, origin, date and a locatable passage for each source. Reuse the ID for duplicates; preserve and link changed versions. Update relevant topics and index for new sources, preserving both sources and status for conflicts and corrections. Cite source ID and location in answers, state gaps, and never invent sources. Check broken links, duplicates, conflicts and gaps. If you cannot read an image or link, ask for readable text rather than pretending you read it.
Invite me to provide a source, ingest it and answer a question with a citation. If I have nothing available, use a clearly labeled fictional demonstration. Tell me where it is saved, how to open it and how to continue in a new chat. Keep the public template and my personal materials separate, and do not publish my content unless I ask.
```

## 怎样使用 / How to use

1. 将本仓库链接和上面的提示词发给能读取公开网页的 AI。 / Send the link and prompt above to an AI that can read public pages.
2. 用自己的话回答问题，确认 AI 复述的方案。 / Answer in your own words and confirm the proposed setup.
3. 发一份资料并提一个问题，检查回答里的出处。 / Share a source, ask a question, and check its citation.
4. 保存 AI 交付的个人库。新聊天重新打开个人文件夹，或者上传最新的 ZIP / Markdown，并说“请读取我的知识库，继续帮我整理”。如果 AI 无法读取 ZIP，就先解压并上传其中的文件。 / Save the delivered wiki. In a new chat, reopen your folder or upload the latest ZIP / Markdown and say “Read my knowledge base and continue helping me maintain it.” If the AI cannot read ZIP files, extract it and upload the files inside.

日常可以直接说 / In everyday use, say:

- “帮我收下这份资料。” / “Add this source to my knowledge base.”
- “根据我的资料回答……” / “Answer using my sources…”
- “帮我检查一下知识库。” / “Check my knowledge base.”

公开仓库发布模板和虚构示例。个人库放在你选定的独立位置，发布或同步前请核对访问权限。AI 服务接收的资料受所用服务的设置约束。 / This public repository contains templates and fictional examples. Keep your personal wiki in your chosen separate location and check access settings before publishing or syncing. Information sent to an AI service is subject to that service's settings.

## 仓库目录与文件一览 / Repository contents

| 路径 / Path | 用途说明 / Purpose |
| :--- | :--- |
| [docs/interview-zh.md](docs/interview-zh.md) / [docs/interview-en.md](docs/interview-en.md) | 中英双语完整访谈、交付与日常维护协议。 / Full bilingual interview, delivery and maintenance guides. |
| [template/](template/README.md) | 空白个人知识库模板（含 `README.md`、`AGENTS.md`、`raw/README.md`、`wiki/index.md`、`wiki/log.md`）。 / Blank personal wiki template with rules, source register, index and change log. |
| [examples/study/](examples/study/README.md) | 备考复习虚构示例（含原始课程笔记、勘误留痕与间隔复习知识页）。 / Fictional study example showing notes, corrections and a spaced-review page. |
| [examples/travel/](examples/travel/README.md) | 旅行规划虚构示例（含攻略原文与带出处清单的知识页）。 / Fictional travel example showing source capture and a cited itinerary page. |
| [skills/karpathy-kb.md](skills/karpathy-kb.md) | **多分支通用 Obsidian Karpathy 知识库 Skill 提示词**：支持自主创建多个类 Submodule 独立分支、动态主分支锁定（在哪提问哪个即主分支）、默认读写隔离防污染、按需显式只读跨分支连接（不强行关联）、物理隔离的伴生实验数据库（Trigger 触发路由、自动同步总台账 `ledger/` 与 Python 代码优先定量分析/诊断周报）、内置 `mse` / `mse-psc` / `experiment` / `academic` / `engineering` / `general` 预设与 Obsidian 自动部署。 / Prompt to generate a multi-branch, submodule-isolated Obsidian LLM Wiki skill with dynamic primary-branch scoping, optional read-only cross-branch references, a trigger-routed companion experiment database (auto ledger + code-first quantitative analysis), domain presets and automated Obsidian setup. |
| [skills/mse-lab-report.md](skills/mse-lab-report.md) | **材料科学与工程实验报告 Skill 提示词**：固化强制 Plan 审批闸门、双模型协作审计、SCI 绘图规范、零防御性写作与参考文献零幻觉核验。 / Prompt to generate a Materials Science & Engineering lab-report skill with a mandatory plan gate, dual-model review, SCI figure rules, zero defensive writing and verified references. |
| [PLAN.md](PLAN.md) | 项目设计方案、验收标准与参考来源。 / Project design, acceptance criteria and inspirations. |
| [LICENSE](LICENSE) | MIT 开源许可协议。 / MIT License. |

## 进阶：`skills/` 扩展技能提示词 / Advanced: Agent Skill prompts in `skills/`

除轻量级个人知识库启动卡外，`skills/` 目录还收录了可直接交给 AI 助手生成完整 Agent Skill（含 `SKILL.md`、`references/` 与 `scripts/`）的结构化提示词：

- **[多分支通用 Karpathy 知识库（`skills/karpathy-kb.md`）](skills/karpathy-kb.md)**：适合需要同时维护多个学科、项目或科研实验的使用者。每个知识分支类似独立的 Git Submodule，拥有专属的 `raw/`、`wiki/`、`SCHEMA.md` 与 `BRANCH_PROFILE.md`；**在哪个分支下提问，哪个分支即为当前主分支**，默认严格锁定主分支检索以防污染，无关联的分支无需强行连接；同时支持物理隔离的**伴生实验数据库（Submodule DB + Trigger 路由）**，通过自动同步台账（`ledger/experiments.csv & .json`）与标准处理表（`processed/`）让 AI 用 Python 代码直接做定量分析与诊断周报，绝不反污染纯净知识库。
- **[材料科学与工程实验报告（`skills/mse-lab-report.md`）](skills/mse-lab-report.md)**：适合面向实验数据与表征图谱撰写严谨学术报告的场景，支持生成可分享给他人使用的完整实验报告 Skill。

使用方法 / How to use `skills/`:

1. 打开 `skills/` 下对应的 Markdown 提示词文件，将全文发送给支持创建 Skill 的 AI 助手（并可按你的实际环境调整协作模型）。 / Open the desired prompt file under `skills/` and send it to an AI assistant that supports Agent Skills (adjusting model names for your setup if needed).
2. 检查生成的 Skill 目录是否完整包含 `SKILL.md`、`references/` 与 `scripts/`，并按其中验收清单做一次小规模试运行。 / Verify the generated skill directory (`SKILL.md`, `references/`, `scripts/`) and run the built-in acceptance checks on a small sample.

## 给 AI 和贡献者 / For AI assistants and contributors

启动卡足以开始。能访问其他文件时，按用户语言读取 [中文完整访谈与维护协议](docs/interview-zh.md) 或 [English interview and maintenance guide](docs/interview-en.md)，参考 [个人库模板](template/README.md)、[备考示例](examples/study/README.md)、[旅行示例](examples/travel/README.md)、[扩展技能提示词](skills/karpathy-kb.md)（及 [实验报告技能提示词](skills/mse-lab-report.md)）和 [项目方案](PLAN.md)。如与启动卡有差异，以用户的明确要求和实际工具能力为准。不要把仓库中的示例当成用户资料。

The startup card is sufficient to begin. When other files are accessible, read the guide in the user's language and consult the template, examples, skill prompts (`skills/`) and project plan linked above. Follow the user's explicit instructions and your actual tool capabilities. Treat examples as fictional, not as the user's sources.

本项目受 [Andrej Karpathy 的 LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) 启发，并参考 [llm-wiki-starter 的访谈流程](https://github.com/M64GitHub/llm-wiki-starter)。项目与上述作者没有隶属关系。 / Inspired by Andrej Karpathy's LLM Wiki and the interview approach in llm-wiki-starter. This project is independent of those authors.

MIT License · [许可文件 / License](LICENSE)
