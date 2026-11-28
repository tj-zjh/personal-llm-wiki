# 项目方案 / Project plan

## 目标 / Goal

让使用者发送公开仓库链接和一句请求后，与 AI 对话完成个性化知识库，并用自己的一份资料得到有出处的回答。新会话加载保存的个人库后可以继续。 / After receiving the public repository link and one request, an AI interviews the user, sets up a personalized wiki and answers a question citing the user's own source. A new session can continue from the saved wiki.

## 设计 / Design

访谈从真实需求开始，每轮最多两问，询问会改变配置的习惯。AI 复述方案并等待用户确认，然后按实际文件、附件或文本能力交付。个人库保存原始资料、主题页、索引、操作日志以及使用者的维护规则。每次收录更新相关主题，记录来源、重复、冲突或勘误。查询指出可定位的来源，检查操作报告问题和缺口。 / Start with an actual need, ask at most two questions per turn and focus on choices that affect the configuration. Summarize and await confirmation, then deliver using the available file, attachment or text capability. The personal wiki contains original sources, topic pages, an index, log and personalized maintenance rules. Ingestion updates relevant topics and records sources, duplicates, conflicts or corrections. Queries cite locatable evidence and checks report problems and gaps.

公开仓库保存模板和虚构例子。个人库保存在使用者选定的位置。Markdown 可用常见编辑器或 Obsidian 打开。无法访问链接的 AI 可使用 README 的完整启动卡。 / The public repository holds templates and fictional examples. Personal wikis live in a location chosen by their owners. Markdown opens in common editors or Obsidian. The README startup card supports assistants unable to open the link.

## 验收 / Acceptance

1. 以空白会话发送公开链接与启动提示。首条回复询问使用习惯。分别使用备考和旅行场景，确认不同的主题结构与输出方式。 / Start fresh chats with the public URL and prompt. The first reply asks about habits. Try study and travel scenarios and verify distinct topic structures and output formats.
2. 加入一份资料并提问，答案能追溯到原文；重复提交不会产生重复条目。加入勘误后，主题页保留原先与更新后的证据。 / Ingest a source and ask a question with a traceable citation. Re-ingesting does not duplicate it. Add a correction and verify the topic preserves both pieces of evidence.
3. 分别测试可写文件、ZIP 和纯文本模式。新会话读回交付物，沿用偏好并继续收录。ZIP 无法读取时解压并上传文件。 / Exercise file, ZIP and text modes. Load each saved deliverable in a new chat, retain preferences and add a source. If ZIP cannot be read, extract and upload the files.
4. 实测中英双语、不可访问链接时的启动卡，以及无法读取图片时请求文字。 / Exercise both languages, the startup card when the link is inaccessible, and a request for text when an image cannot be read.

## 来源 / Sources

- [Andrej Karpathy, LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)
- [llm-wiki-starter](https://github.com/M64GitHub/llm-wiki-starter)
