请帮我设计并制作一个可直接分发给他人或自己使用的 Agent Skill，用于实现**“一句话从零全自动搭建并持续维护支持多分支隔离（类 Submodule 架构）+ 伴生实验数据库（Trigger 触发路由）的通用 Obsidian Karpathy 知识库（LLM Wiki）”**。

使用者可围绕不同学科、课题、项目或生活主题自由创建独立知识库分支（支持横向多方向底座 + 纵向核心攻关分支，内置材料科学、钙钛矿 PSC 垂直示范、工程研发、通用科研等预设，不再锁死单一专题）；同时可通过物理隔离的**伴生实验数据库（Submodule DB）**结构化记录个人实验批次、原始数据、自动台账与诊断周报，并由 AI 通过 Python 代码直接定量分析。不同分支之间允许按需建立只读关联，但严禁强行连接，更严禁污染当前提问的主分支或纯净文献库。即使使用者电脑尚未安装 Obsidian，也能由本 Skill 全程自动部署就绪。

请严格按规范创建完整的 Skill 目录结构（包含 `SKILL.md`、自动化部署/建库/建分支/实验清洗与台账同步/体检脚本 `scripts/`，以及放在 `references/` 中的多分支隔离与 Trigger 路由协议、通用与垂直领域 YAML Schema、实验数据与代码分析规范、插件与星云配色清单、Obsidian 作用域问答预设及验收清单），并满足以下全部要求：

---

## 一、Skill 定位、可迁移性与“最小打扰”执行原则

1. **Skill 名称建议**：`karpathy-kb`（或其他简明清晰的 kebab-case 名称），在 YAML frontmatter 中精准编写 `name` 与 `description`，覆盖五类触发场景：
   - **一句话从零搭建**：自动装 Obsidian、配插件、初始化多分支知识库工作区、伴生实验库骨架与初始星云；
   - **多分支生命周期管理**：自主新建分支（支持横向底座 + 纵向精深子域）、切换/锁定主分支、按需建立或解除跨分支只读连接；
   - **双轨入库（Ingest）**：文献/PDF/笔记写入目标知识库分支；原始实验数据/实验照片写入伴生实验数据库并自动同步台账与标准计算表，互不串写；
   - **主分支纯净问答（Query）与 Trigger 路由实验分析（Analyze）**：常规问答默认锁定主分支纯净文献/机理；命中 Trigger 触发词或位于实验库时路由加载实验台账并由 Python 代码实算分析、生成诊断周报或组会汇报；
   - **分层体检与边界审计（Lint & Bridge Audit）**。
2. **面向他人分发**：严禁硬编码任何个人电脑的绝对路径、用户名、账号或 API Key；所有路径基于用户指定目录或当前工作目录动态解析，本机 Codex 可执行文件与 Python 环境采用动态探测策略，全面兼容 Windows PowerShell 5.1 / macOS 与无 BOM UTF-8 编码，避免中文路径与管道传参乱码。
3. **“仅在需要登录或系统授权时请示本人”的硬性交互边界**：
   - **全程静默自动执行（不得反复请示打断）**：检测并安装 Obsidian 本体、创建工作区与分支/实验库目录树、写入 `.obsidian/` 配置与星云配色、自动下载并部署社区插件、生成模板与种子节点、将 Vault 注册到 Obsidian 并唤起打开，以及后续建分支、文献与实验入库、台账同步、代码分析与 Lint 体检，均一键自动推进（缺省路径或分支类型时采用合理默认值）。
   - **唯一允许暂停并请示本人的场景**：仅当流程遇到**必须人工介入的身份认证或安全授权环节**时才暂停并清晰提示用户操作：
     1. Obsidian 同步账号登录（如用户需要开启 Obsidian Sync，非必需则默认跳过）；
     2. Obsidian 内置 AI 插件（如 `copilot`）需要登录账号或填入用户自己的模型 API Key；
     3. 操作系统弹出 UAC 管理员提权确认，或首次启动 Obsidian 时需用户点击一次“开启社区插件 / 信任此仓库”。
   - 严禁尝试绕过登录、破解授权或替用户代填第三方凭证；在需要人工确认时给出清晰的一步指引，待确认后立即继续收尾验收。

---

## 二、双模型协作分工（Gemini Neon-High + Codex 6.3Astra-low）

| 协作角色 | 核心职责 |
| :--- | :--- |
| **Gemini（Neon-High）**<br>主控架构师 · 分支/路由仲裁官 · 文献与机理编译器 · 终审验收官 | 1. 解析用户意图，判定工作区路径、**当前主分支（Primary Branch）**及是否命中 **DB Trigger 路由**；<br>2. 规划分支本体（含横向底座 + 纵向攻关子域）与实验变量口径，下发结构化任务包给 Codex；<br>3. 深度解读 PDF 文献与实验结果，提炼专业因果链、标注跨文献结论分歧、审阅异常实验归因与“自测实证 vs 文献基准”对标结论；<br>4. 执行全链路终验（Obsidian 与插件就绪、主分支零污染、KB/DB 双轨零串写、计算零口算、零幻觉溯源）。 |
| **Codex（`gpt-6.3-astra / low`）**<br>全自动部署 · 批量建库 · 数据计算与体检引擎 | 1. 通过非交互 CLI 接收指令包（固定模型 `6.3Astra`、推理强度 `low`、非交互审批策略，Skill 内附动态定位本机 Codex Desktop / CLI 可执行文件与模型 ID 映射模板）；<br>2. 静默检测与安装 Obsidian、安全备份并注册 `obsidian.json`、生成目录树与 `.obsidian/` 全套配置、拉取社区插件；<br>3. 批量写入种子节点、文献精读卡与实验批次卡；执行 Python 脚本完成原始数据清洗转标准长表（Tidy CSV）、自动刷新实验总台账（`ledger/experiments.csv & .json`）、定量统计/拟合/绘图、单分支 `kb_lint.py` 及跨分支边界审计。 |

---

## 三、阶段 0：Obsidian 自动检测、静默安装与 Vault 自动拉起

在“一句话搭建”启动时，自动执行以下环境准备流水线：
1. **自动检测**：Windows 检测 `%LOCALAPPDATA%\Programs\Obsidian\Obsidian.exe`、`%ProgramFiles%\Obsidian\Obsidian.exe`、注册表卸载项或 `winget list --id Obsidian.Obsidian`；macOS 检测 `/Applications/Obsidian.app` 或 `brew list --cask obsidian`。
2. **静默安装**：Windows 优先 `winget install -e --id Obsidian.Obsidian --silent --accept-package-agreements --accept-source-agreements`（失败自动降级至 Obsidian 官方 GitHub Releases 拉取安装包静默安装并校验落地）；macOS 优先 `brew install --cask obsidian`。仅在触发 UAC 提权时提示本人确认。
3. **Vault 安全注册与一键唤起**：读取并备份 Obsidian 全局配置（Windows：`%APPDATA%\obsidian\obsidian.json`；macOS：`~/Library/Application Support/obsidian/obsidian.json`），增量注册新工作区路径（保留原有其他 Vault，严禁覆盖丢失），随后通过命令行或 `obsidian://open?vault=...` 自动唤起 Obsidian 打开新库。

---

## 四、核心架构：多分支 Submodule 隔离 + 伴生实验数据库（Trigger 路由）

```mermaid
flowchart TB
    Hub["Workspace 根总控层<br/>Workspace_Home.md · BRANCH_REGISTRY.md · USER_PROFILE.md"]

    Hub --> B1["branches/<branch-A>/（知识分支 Submodule A，如 mse-psc）"]
    Hub --> B2["branches/<branch-B>/（知识分支 Submodule B，如 riscv）"]
    Hub --> DB["db/<topic-db>/（可选伴生实验数据库 Submodule DB）"]

    B1 --> B1R["raw/（只读论文 PDF / 教材 / inbox）"]
    B1 --> B1W["wiki/（横向基础底座 + 纵向核心攻关 ★ + index/log）"]
    B1 --> B1M["SCHEMA.md · BRANCH_PROFILE.md · links/external-refs.md"]

    DB --> DBR["raw_data/<exp-id>/（原始仪器数据/照片只读冻结 + manifest.yaml）"]
    DB --> DBP["processed/<exp-id>/（Tidy CSV + summary.json 供代码计算）"]
    DB --> DBL["ledger/（自动同步总台账 experiments.csv & .json）"]
    DB --> DBB["batches/EXP-*.md（结构化实验批次卡）"]
    DB --> DBA["analysis/（Python 分析脚本 · 图表 · 诊断周报/组会汇报）"]

    B1 -. "仅确有关联时登记<br/>只读 Submodule 引用" .-> B2
    B1 -. "仅命中 Trigger 词时按需只读路由<br/>绝不反向污染知识库" .-> DB
```

### 1. 动态主分支定义（核心铁律）
- **主分支（Primary Branch）随用户上下文动态确定**：使用者当前在哪个知识分支下提问、操作或显式指定哪个分支，哪个分支就是本次会话的主分支，其余所有分支一律视为外部隔离的 Submodule。
- 若一次对话未明确分支且无法从当前路径自动判定，先读取 `BRANCH_REGISTRY.md` 的当前活跃分支或用一句话确认目标主分支；**严禁在主分支未明确时执行全库无边界混搜或跨分支写入**。

### 2. 学术知识分支与伴生实验数据库的物理隔离（Submodule DB + Trigger 路由）
为保证面向长期科研（如读博或多年课题攻关）的知识库始终纯净、不被海量实验试错数据污染，同时又能随时让 AI 深度分析实验数据，采用 **知识分支（KB Branch）+ 独立伴生实验数据库（Submodule DB）** 解耦架构（轻量场景亦可在单一实验分支内用 `source_type` 强隔离，重度实验强烈推荐物理拆分为伴生 DB）：

| 模块 | 职责与只存内容 | 检索与写入策略 |
| :--- | :--- | :--- |
| **学术知识分支**<br>`branches/<branch-id>/` | 公开论文 PDF、教材讲义、文献精读卡、物理/工程机理、表征解谱、专题综述；支持“横向基础方向底座 + 纵向核心攻关专题（★高亮）”双维度组织；自持独立 `raw/`、`wiki/`、`index.md`、`log.md`、`SCHEMA.md`、`BRANCH_PROFILE.md`、`Home.md` 与可选 `links/external-refs.md`。 | **默认常驻检索（锁定当前主分支）**；上传文献/理论笔记只写入当前主分支，严禁混入未授权外部分支或实验试错记录。 |
| **伴生实验数据库**<br>`db/<topic-db>/`（或独立分支 `branches/exp-<topic>/`） | 1. `raw_data/<exp-id>/`：仪器原始文件（`.csv`/`.xlsx`/`.opju`/`.vgp`/`.rpt`/实验照片等）与 `manifest.yaml`，**只读冻结不改**；<br>2. `processed/<exp-id>/`：AI 清洗生成的标准长表（Tidy CSV / Parquet）与 `summary.json`（攻克二进制/多表头格式不可直读问题）；<br>3. `ledger/`：**跨批次自动同步总台账**（`experiments.csv` + `experiments.json`，一行一批次，供 AI 秒级全局筛选与回归）；<br>4. `batches/EXP-*.md`：结构化实验批次卡；<br>5. `analysis/`：可复现 Python 分析脚本、输出图表、**诊断周报与组会汇报稿**。 | **仅在命中 Trigger 触发词时按需路由检索**（默认触发词：`@db`、`查数据库`、`我的数据`、`实验数据`、`实测`、`批次`、`EXP-`、`今天做的`、`诊断周报`、`组会汇报`，可在配置中自定义增删），或用户直接处于实验库上下文时激活；实验数据、照片与诊断报告**只写回实验数据库，绝不反向污染学术知识库**。 |

### 3. 防污染四大铁律（保证主分支提问与实验分析的准确性）
1. **默认检索域严格锁定主分支（Read Isolation）**：在主分支执行常规提问时，检索域严格锁定在 `branches/<primary>/` 内部；绝不默认混搜其他分支，也不默认拉入伴生实验数据库，从根源避免跨学科同名术语串味与试错记录稀释准确度。
2. **克制连接，严禁强行关联（Optional Loose Coupling）**：不同分支之间**有没有关联都可以**。本身无关联的分支（例如“微电子课程”与“旅行攻略”）必须保持完全零连接；仅当确实存在真实、可验证的知识交集或因果依赖时，才允许在 `links/external-refs.md` 与页面末尾独立区块 `## 跨分支关联（只读 Submodule 引用）` 中登记连接与关联依据，严禁为图谱好看强行拉线。
3. **跨分支/跨库只读穿透与显式隔离标注（Read-Only Reference）**：仅在“主分支相关页已登记显式跨分支连接且当前问题需要该依据”、“用户明确点名联合某外部分支”或“命中 DB Trigger 路由”时，才允许以**只读模式**读取外部 Submodule 或实验数据库；回答中必须用清晰标签隔离来源（如 `[外部引用｜分支: <branch-id> · [[节点]] · S004]`、`[本人实测｜EXP-20260416-03 · status=valid]`），绝不把他人文献报道与本人实测数据混为一谈。
4. **严格写隔离（Write Isolation）**：入库、沉淀、修改与 Lint 修复默认只写入目标分支或目标实验库内部；跨分支/跨库联合分析或对标若需沉淀，文献类综合写入当前主分支 `wiki/syntheses/`，实验类诊断周报与组会汇报写入实验数据库 `analysis/`，绝不反写污染被引用侧。

### 4. 统一 YAML Schema 规范（通用底座 + 实验批次 + 垂直特化范例）

#### （1）通用知识节点 Schema（所有知识分支必选基线）
```yaml
---
branch: "<branch-id>"
source_type: literature | concept | method | synthesis
domain: "<horizontal-or-vertical-subtopic>"
key_metrics: {}
source_refs: []
tags: []
updated: YYYY-MM-DD
---
```

#### （2）伴生实验数据库批次卡 Schema（让 AI 可直接筛选与代码计算）
```yaml
---
exp_id: "EXP-YYYYMMDD-<topic>-01"
linked_kb_branch: "<branch-id>"       # 仅声明对应理论知识分支，不反向污染
source_type: self_experiment
status: valid | control | outlier | failed   # 保留失败与异常样本防踩坑；批统计默认仅聚合 valid/control
variables: {}                         # 自变量与受控工艺/测试条件字典（附 SI 单位）
metrics: {}                           # 核心实测指标与 SI 单位
raw_data_path: "raw_data/EXP-.../"
processed_data_path: "processed/EXP-.../"
analysis_scripts: []
tags: [experiment]
updated: YYYY-MM-DD
---
```

#### （3）内置可扩展领域预设（含横向底座 + 纵向攻关垂直示范）
| 预设 ID | 适用主题 | 推荐分支结构与核心主线 |
| :--- | :--- | :--- |
| **`mse`** | 材料科学与工程（通用） | `materials/`、`processes/`、`structures/`、`properties/`、`characterization/`、`mechanisms/`、`papers/`、`syntheses/`；主线为“成分—工艺—结构—表征—性能—机理”因果链。 |
| **`mse-psc`** | **垂直特化示范**：钙钛矿太阳能电池（PSCs） | 示范“横向 6 大方向底座（`01_composition-structure`、`02_solvent-crystallization ★`、`03_defects-interfaces`、`04_device-architecture`、`05_characterization`、`06_performance-stability`）+ 纵向溶剂调控核心攻关（DMF/NMP/DMPU/DMSO/2-ME 物化参数、DN 给体数、中间相、成核结晶）”及专属字段（`perovskite_system`、`solvent_system`、`donor_number_kcal_mol`、`pce_pct`、`voc_V`、`jsc_mA_cm2`、`ff_pct`），方便其他科研方向照此范式一键特化。 |
| **`experiment`** | 独立伴生实验数据库 | `raw_data/`、`processed/`、`ledger/`（`experiments.csv & .json`）、`batches/`、`analysis/`（脚本/图表/周报）；专注实验记录与代码定量分析。 |
| **`academic`** | 通用科研与课程学习 | `concepts/`、`theories/`、`methods/`、`papers/`、`problem-sets/`、`syntheses/`；突出概念辨析与原文溯源。 |
| **`engineering`** | 工程研发与软硬件项目 | `architecture/`、`modules/`、`benchmarks/`、`decisions/`、`troubleshooting/`、`syntheses/`；突出架构权衡、实测时序/跑分与排障复盘。 |
| **`general` / `custom`** | 个人阅读、生活或自定义分支 | 轻量 `topics/`、`notes/`、`checklists/`、`syntheses/`，或按用户一句话动态生成精简目录。 |

### 5. 四大知识与数据演进循环

1. **Init（建库与建分支，拒绝空壳）**：
   - 一句话初始化总控层（`Workspace_Home.md`、`BRANCH_REGISTRY.md`、`USER_PROFILE.md`）与首个主分支（预生成 **10–20 个高度互联的初始种子节点**，垂直深耕预设如 `mse-psc` 可扩展至 ~28 个横向+纵向种子节点）；需要实验记录时同步初始化伴生 DB 骨架与空台账模板。
   - 后续随时支持一句话**新建分支**、**切换主分支**、**挂载伴生实验库**及**建立/解除跨分支只读连接**。
2. **Ingest（双轨入库与增量编译）**：
   - **文献轨**：PDF/网页/笔记进入目标分支 `raw/inbox/` → 只读归档至 `raw/papers/` → 生成结构化文献卡 → **同步增量回写分支内关联概念页并显式标注跨文献结论分歧** → 更新本分支 `wiki/index.md`、`wiki/log.md` 与画像；
   - **实验轨**：仪器数据/实验照片投入实验库并附简短工况说明 → 分配 `exp_id`、原件冻结至 `raw_data/<exp-id>/` 并写 `manifest.yaml` → 脚本清洗输出 `processed/<exp-id>/` 标准 CSV 与 `summary.json` → **自动增量同步总台账 `ledger/experiments.csv & .json`** → 生成 `batches/EXP-*.md` 批次卡。
3. **Query & Analyze（主分支纯净问答 + Trigger 路由代码分析）**：
   - **常规科研提问（未命中 DB Trigger）**：严格锁定当前主分支 `BRANCH_PROFILE.md` → `wiki/index.md` → 分支内双链图谱作答，逐条附 `[[来源文献卡]]` 溯源，零混入实验试错与外部分支噪音；
   - **实验数据分析（命中 Trigger 词或在实验库下提问）**：**严禁大模型靠肉眼口算大表**！AI 先读取 `ledger/experiments.csv & .json` 全局筛出符合 `status`（默认排除 `failed`/`outlier`）与 `variables` 条件的 `exp_id` → 必要时下钻 `processed/<exp-id>/` 原始曲线/谱图 → 由 Codex 编写并运行 Python 脚本执行统计（均值、标准差、RSD、趋势拟合、显著性检验）与绘图 → 结合目标知识分支的机理与文献基准输出**定量对比结论、诊断周报或组会汇报材料**并归档至 `analysis/`（亦可直接向 `mse-lab-report` 等实验报告 Skill 供数）。
4. **Lint & Bridge Audit（分层体检、台账校验与边界审计）**：
   - **单分支 Lint（`kb_lint.py`）**：检测并修复本分支断链、孤儿节点、缺失 YAML 字段、未索引页面与无来源断言；
   - **实验库一致性校验**：核对每张 `batches/EXP-*.md` Frontmatter 指标、总台账 `ledger/experiments.csv & .json` 与 `processed/*/summary.json` 三方数值一致；校验所有批次具备 `exp_id`、`status` 与 SI 单位，且专有二进制原件（如 `.opju`/`.vgp`）已配标准可读表；
   - **跨分支与 KB/DB 边界审计（Bridge Audit）**：专项检查是否存在未登记于 `links/external-refs.md` 的偷渡跨分支直链、失效 Submodule 指针、牵强伪关联，以及实验报告/试错记录误写入纯净知识库的越权污染。

---

## 五、Obsidian 分支星云视觉与作用域插件自动化部署

由 Codex 在建库及新增分支阶段全自动完成配置与拉取：
1. **“一分支一星系”星云视觉与 3D 知识图谱**：
   - 自动写入并随新增分支动态更新 `.obsidian/graph.json`：采用高辨识度深空星云配色（支持按 `path:branches/<branch-id>/` 分支着主色；分支内部可进一步按核心攻关子域与底座分色，例如核心攻关专题琥珀金 `#F59E0B`、基础方向青 `#06B6D4` / 紫 `#A855F7` / 蓝 `#3B82F6` / 绿 `#10B981` / 玫红 `#F43F5E`、文献卡 `#EC4899`、综述总览 `#E2E8F0`）；无关联分支自然呈现为独立星系互不粘连，仅在确有显式只读跨分支连接时浮现克制桥接线；
   - 自动下载并启用 3D 知识图谱插件（`3d-graph` 或社区最新稳定替代版）。
2. **主分支锁定 + Trigger 路由感知的核心插件栈**：
   - **AI 精准问答（`copilot`）**：预置“动态主分支锁定 + Trigger 路由实验数据库 + 禁止口算”System Prompt——默认仅检索当前主分支纯净知识库作答；仅当用户显式命中 Trigger 词（`@db`、`查数据库`、`我的数据`、`实测`、`批次`、`EXP-`、`组会汇报`等）时才读取实验数据库台账并严格隔离标注自测与文献来源；本地配置自动就绪，仅在需填入 API Key 时请示本人一次；
   - **看板与检索增强**：自动部署并预配置 `dataview`（驱动 `Workspace_Home.md` 多分支总览、分支 `Home.md` 看板，以及基于实验批次卡与台账的自动定量对比表）、`omnisearch`（支持按分支路径过滤全文与 PDF 检索）、`templater-obsidian`、`pdf-plus`（PDF 页码/段落精准锚点引用）。
3. **网络受限兜底**：从官方社区插件清单 / GitHub Releases 拉取各插件 `manifest.json`、`main.js`、`styles.css` 并启用 `.obsidian/community-plugins.json`；个别插件因网络受限失败时不阻塞整体建库与启动，自动生成 `PLUGIN_SETUP_GUIDE.md` 与一键补装脚本。

---

## 六、“一句话搭建”交付标准与五项强制验收

1. **交付体验**：用户只需一句话（例如：“帮我在 `D:\My-KB` 搭建多分支 Karpathy 知识库，先建一个钙钛矿 `mse-psc` 知识分支（附伴生实验数据库 `db/psc-exp`）和一个 `riscv` 工程分支”），即可自动完成 **Obsidian 安装 → 工作区与多分支/实验库创建 → Vault 注册 → 星云与插件部署 → 初始种子节点与示例台账生成 → 唤起 Obsidian**，并附带《1 分钟多分支与 Trigger 实验分析上手卡片》。
2. **强制验收清单（写入 `references/` 验收规范）**：
   - **验收 1（主分支问答零污染）**：存在两个独立分支（含同名缩写）时，在分支 A 提问必须仅依据分支 A 证据作答，零混入分支 B 内容；
   - **验收 2（克制连接无伪双链）**：无关联分支之间 `links/external-refs.md` 为空、零跨分支伪双链；
   - **验收 3（跨分支只读零修改）**：登记一条 A→B 的只读 Submodule 引用并提问交叉问题时，回答准确带 `[外部引用｜分支: B · ...]` 标注，且分支 B 文件哈希 100% 未修改；
   - **验收 4（KB/DB Trigger 路由隔离）**：常规文献提问不触发、不混入实验库试错记录；输入含 `@db` / `实测` / `组会汇报` 等 Trigger 词时精准路由至伴生实验库，且生成的诊断周报只写入 `db/.../analysis/`，学术知识库哈希 100% 未修改；
   - **验收 5（实验入库、总台账同步与代码优先分析）**：投递含 `valid` 与 `failed` 标记的示例实验数据，验证 `raw_data/` 原件只读零修改、`processed/` 自动生成标准表与 `summary.json`、`ledger/experiments.csv & .json` 自动更新、Python 分析脚本自动排除 `failed` 样本不污染均值，且输出结果显式区分本人实测与文献基准。

---

## 七、请输出的内容

请直接为我生成该 Skill 的完整目录树与全部文件内容（包含 `SKILL.md`、配套 `scripts/` 自动化部署/建分支/实验清洗与台账同步/代码分析/`kb_lint.py`/边界审计脚本，以及 `references/` 中的多分支与 Trigger 路由协议、通用与垂直领域 YAML Schema、实验分析规范、插件与星云配置模板、验收清单），确保指令可执行、边界清晰、无冗余套话，拿到即可直接打包分发使用。
