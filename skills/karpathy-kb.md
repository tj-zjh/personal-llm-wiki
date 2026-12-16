请帮我设计并制作一个可直接分发给他人或自己使用的 Agent Skill，用于实现**“一句话从零全自动搭建并持续维护支持多分支隔离（类 Submodule 架构）的通用 Obsidian Karpathy 知识库（LLM Wiki）”**。使用者可围绕不同学科、课题、项目或生活主题自由创建独立知识库分支（内置材料科学与工程等专业预设，不再锁死单一专题）；不同分支之间允许按需建立只读关联，但严禁强行连接，更严禁污染当前提问的主分支。即使使用者电脑尚未安装 Obsidian，也能由本 Skill 全程自动部署就绪。

请严格按规范创建完整的 Skill 目录结构（包含 `SKILL.md`、自动化部署/建库/分支管理/体检脚本 `scripts/`，以及放在 `references/` 中的多分支隔离协议、内置领域 Schema 预设、插件清单、Obsidian 分支作用域 AI 问答预设与验收清单），并满足以下全部要求：

## 一、Skill 定位、可迁移性与“最小打扰”执行原则
1. **Skill 名称建议**：`karpathy-kb`（或其他简明清晰的 kebab-case 名称），在 YAML frontmatter 中精准编写 `name` 与 `description`，覆盖四类触发场景：
   - **一句话从零搭建**：自动装 Obsidian、配插件、初始化多分支知识库工作区与首个分支星云；
   - **多分支生命周期管理**：自主新建分支、切换/锁定当前主分支、按需建立或解除跨分支只读连接；
   - **分支内持续导入资料（Ingest）**：将 PDF 论文、综述、教材、网页或笔记编译沉淀进指定分支，不越界改动其他分支；
   - **主分支精准无污染问答（Query）与分层体检（Lint & Bridge Audit）**。
2. **面向他人分发**：严禁硬编码任何个人电脑的绝对路径、用户名、账号或 API Key；所有路径基于用户指定目录或当前工作目录动态解析，本机 Codex 可执行文件与 Python 环境采用动态探测策略，全面兼容 Windows PowerShell 5.1 与无 BOM UTF-8 编码，避免中文路径与管道传参乱码。
3. **“仅在需要登录或系统授权时请示本人”的硬性交互边界**：
   - **全程静默自动执行（不得反复请示打断）**：检测并安装 Obsidian 本体、创建工作区与分支目录树、写入 `.obsidian/` 配置与分支星云配色、自动下载并部署社区插件、生成模板与种子节点、将 Vault 注册到 Obsidian 并唤起打开，以及后续分支创建、文献入库与 Lint 体检，均应一键自动推进（未指定路径或分支类型时采用合理默认值）。
   - **唯一允许暂停并请示本人的场景**：仅当流程遇到**必须人工介入的身份认证或安全授权环节**时才暂停并清晰提示用户操作，包括：
     1. Obsidian 同步账号登录（如用户需要开启 Obsidian Sync，非必需则默认跳过）；
     2. Obsidian 内置 AI 问答插件（如 `Copilot` / `Smart Connections`）需要登录账号或填入用户自己的模型 API Key；
     3. 操作系统弹出 UAC 管理员提权确认，或首次启动 Obsidian 时需用户点击一次“开启社区插件 / 信任此仓库”。
   - 严禁尝试绕过登录、破解授权或替用户代填第三方凭证；在需要用户登录/授权时，给出清晰的一步操作说明，待用户确认完成后立即继续收尾验收。

## 二、双模型协作分工（Gemini Neon-High + Codex 6.3Astra-low）
本 Skill 必须固化清晰的协作闭环：
1. **Gemini（Neon-High）——主控架构师、分支边界仲裁官、文献编译器与终审验收官**：
   - 解析用户一句话指令，确定工作区路径、**当前主分支（Primary Branch）**及分支领域预设（无指定时采用通用轻量预设，不强套单一学科模板）；
   - 编排安装、建库、分支创建与入库任务包下发给 Codex，并在完成后执行全链路验收（Obsidian 本体可用、Vault 已注册、插件与分支星云就绪、双链连通、**主分支零污染边界达标**、无幻觉溯源）；
   - 在持续加入资料（Ingest）时，深度阅读原始 PDF/文献，按该分支专属 `SCHEMA.md` 提炼核心逻辑链与定量结论，规划需新建与增量更新的分支内 Wiki 节点与冲突标注；仅当发现真实且必要的跨分支关联线索时，才审慎决定是否登记只读跨分支引用，绝不为了图谱“好看”强行拉线。
2. **Codex（6.3Astra-low）——全自动部署与批量工程执行引擎**：
   - 通过非交互 CLI 接收 Gemini 指令包执行（固定指定模型 `6.3Astra`、推理强度 `low`、非交互审批策略，并在 Skill 中提供动态定位本机 Codex Desktop / CLI 可执行文件及模型 ID 别名映射的说明）；
   - 高速完成：Obsidian 本体自动检测与静默安装、Vault 注册表安全写入、工作区与各分支 Submodule 目录树及 `.obsidian/` 配置生成、社区插件自动拉取部署、模板与种子节点批量写入、日常资料批量编译写回以及 Python 自动化脚本（PDF 抽取、单分支 Lint 检查、跨分支隔离审计）运行。

## 三、阶段 0：Obsidian 自动检测、静默安装与 Vault 自动拉起
在“一句话搭建”启动时，自动执行以下环境准备流水线（无需人工干预）：
1. **自动检测 Obsidian 是否已安装**：
   - Windows：检测 `%LOCALAPPDATA%\Programs\Obsidian\Obsidian.exe`、`%ProgramFiles%\Obsidian\Obsidian.exe`、注册表卸载项或 `winget list --id Obsidian.Obsidian`；
   - macOS：检测 `/Applications/Obsidian.app` 或 `brew list --cask obsidian`。
2. **未安装时自动静默安装**：
   - Windows 优先执行 `winget install -e --id Obsidian.Obsidian --silent --accept-package-agreements --accept-source-agreements`；若 `winget` 不可用或失败，自动降级为从 Obsidian 官方 GitHub Releases 拉取最新 Windows 安装包并静默执行安装，随后校验 `Obsidian.exe` 落地成功；
   - macOS 优先执行 `brew install --cask obsidian`。
   - 仅当触发系统 UAC 弹窗或需用户手动确认安装权限时提示本人点击确认。
3. **自动注册 Vault 并一键唤起**：
   - 建库完成后，安全读取并备份 Obsidian 全局配置文件（Windows：`%APPDATA%\obsidian\obsidian.json`；macOS：`~/Library/Application Support/obsidian/obsidian.json`），将新建的知识库工作区路径自动注册为有效 Vault 条目（保留用户原有其他 Vault，严禁覆盖丢失）；
   - 自动通过命令行或 `obsidian://open?vault=...` 启动 Obsidian 并直接打开新知识库。

## 四、核心架构：多分支类 Submodule 知识库与动态主分支隔离协议

### 1. 动态主分支定义（核心铁律）
- **主分支（Primary Branch）并非永久写死的单一目录，而是随用户上下文动态确定：使用者当前在哪个分支下进行询问、操作或显式指定哪个分支，哪个分支就是本次任务的主分支，其余所有分支一律视为外部隔离的 Submodule（External Branches）。**
- 若用户一次对话未点明分支且无法从当前文件路径自动判定，先读取根级 `BRANCH_REGISTRY.md` 的当前活跃分支或用一句话确认目标主分支；**严禁在主分支未明确时直接执行全库混搜或跨分支写入**。

### 2. 工作区总控层 + 独立分支 Submodule 骨架
整个 Vault 采用“轻量根总控 + 独立自包含分支子库”结构（每个 `branches/<branch-id>/` 具备完整边界，类似 Git Submodule，可独立创建、独立检索、独立体检，甚至单独打包迁移或作为真实 Git Submodule 挂载）：

- **根工作区总控层（只做导航与注册，不堆放具体知识正文）**：
  - `Workspace_Home.md`：多分支总控仪表盘（列出所有分支入口、活跃主分支、各分支最近更新与显式跨分支连接概览）；
  - `BRANCH_REGISTRY.md`：分支注册表（记录每个分支的 `branch_id`、显示名、领域预设、路径、创建时间、状态、以及经批准登记的只读外部引用列表）；
  - `USER_PROFILE.md`：跨分支共享的全局基础偏好（语言、默认回答清晰度、全局工具偏好）；
  - `scripts/`：部署、建分支、单分支 Lint 与跨分支隔离审计脚本。
- **独立分支 Submodule 层（`branches/<branch-id>/`，每个分支完整自包含三层 Karpathy 架构）**：
  - **Layer 1：`branches/<branch-id>/raw/`（本分支原始资料只读层，LLM 只读不改）**
    - `raw/papers/`（或 `raw/sources/`）、`raw/notes/`、`raw/inbox/`（本分支专属投递箱）。
  - **Layer 2：`branches/<branch-id>/wiki/`（本分支独立编译知识图谱层）**
    - 按该分支专属本体分目录组织（见下方领域预设）；
    - `wiki/index.md`（仅索引本分支节点与一句话摘要，严禁混入其他分支节点）；
    - `wiki/log.md`（按时间倒序记录仅属于本分支的建库、入库、更新与体检轨迹）；
    - `wiki/syntheses/`（本分支高价值专题综合与问答沉淀）。
  - **Layer 3：`branches/<branch-id>/` 专属治理与契约层**
    - `Home.md`：本分支独立首页与看板；
    - `SCHEMA.md`：本分支专属目录本体、YAML Frontmatter 字段（强制含 `branch: <branch-id>` 以做硬隔离标识）与入库编译标准；
    - `BRANCH_PROFILE.md`：本分支专属课题焦点、关注指标与回答风格（继承并可覆盖根级 `USER_PROFILE.md`）；
    - `_templates/`：本分支专属笔记与文献模板；
    - `links/external-refs.md`：**可选的只读跨分支引用契约表**（类似 Submodule Pointer，记录 `ref_id`、`from_node`、`target_branch`、`target_node`、`relation_reason`、`verified_at`；**若本分支与其他分支无自然关联，则保持为空或暂不创建**）。

### 3. 防主分支污染四大铁律（保证主分支提问准确性）
1. **默认检索域严格锁定主分支（Read Isolation）**：
   - 在主分支执行 Query（提问）时，检索链路强制限定为：`branches/<primary>/BRANCH_PROFILE.md` → `branches/<primary>/wiki/index.md` → `branches/<primary>/wiki/**` → `branches/<primary>/raw/**`。
   - **严禁默认全库混搜其他分支**：即使其他分支存在同名术语或相近缩写（例如材料学分支的“相”与信号/电路分支的“相位”），也绝不未经授权召回、拼接或混入主分支回答上下文，从根源避免上下文污染与准确率下降。
2. **克制连接，严禁强行关联（Optional Loose Coupling）**：
   - 不同分支之间**有没有关联都可以**。本身无关联的分支（例如“微电子课程”与“旅行攻略”）必须保持完全零连接。
   - 仅当两个分支中确实存在真实、可验证的知识交集或因果依赖（例如“材料分支的高熵离子凝胶传感材料”与“微电子分支的传感器接口电路”）时，才允许建立显式跨分支连接，并必须写明关联依据；严禁为了星云图谱连线密集而制造牵强伪双链。
3. **跨分支只读穿透与显式隔离标注（Read-Only Submodule Reference）**：
   - 仅在以下两种显式条件下才允许读取外部 Submodule：
     1. 主分支相关页面中已登记经确认的**显式跨分支引用**（位于页面末尾独立区块 `## 跨分支关联（只读 Submodule 引用）` 及 `links/external-refs.md`），且当前问题确实需要该外部依据；
     2. 用户在提问中**明确点名**要求结合某外部分支作答（如“结合 `mse` 分支的相关资料一起回答”）。
   - 外部引用永远是**单向只读指针**：回答中必须用清晰前缀与主分支原生证据隔离标注（例如 `[外部引用｜分支: <target-branch> · [[节点名]] · S004]`），绝不伪装成主分支原生结论。
4. **严格写隔离（Write Isolation）**：
   - 任何向某分支执行的 Ingest（资料入库）、Query 沉淀、Schema 调整或 Lint 修复，**只允许写入该分支目录内部**，严禁顺手改写其他分支的节点、索引、日志或画像。
   - 跨分支联合问答若需沉淀，仅允许作为附带外部只读引用的专题页写入**当前主分支**的 `wiki/syntheses/`，严禁反写污染被引用分支。

### 4. 内置可扩展领域预设（不锁死单一专题）
用户在创建工作区或新建分支时，可自由指定任意主题，或直接选用内置预设（新建分支自动匹配对应本体，不污染其他分支）：

| 预设 ID | 适用主题 | 推荐分支内 `wiki/` 本体目录与核心主线 |
| :--- | :--- | :--- |
| **`mse`** | 材料科学与工程 | `materials/`、`processes/`、`structures/`、`properties/`、`characterization/`、`mechanisms/`、`papers/`、`syntheses/`；核心主线为“成分/体系—制备工艺—微观组织/结构—表征手段—宏观性能—内在机理”因果链。 |
| **`academic`** | 通用科研与课程学习 | `concepts/`、`theories/`、`methods/`、`papers/`、`problem-sets/`、`syntheses/`；突出概念对比、公式条件、题型与原文出处。 |
| **`engineering`** | 工程研发与软硬件项目 | `architecture/`、`modules/`、`experiments/`、`benchmarks/`、`decisions/`、`troubleshooting/`、`syntheses/`；突出架构权衡、实测指标与排障复盘。 |
| **`general`** | 个人阅读、兴趣与日常专题 | `topics/`、`notes/`、`checklists/`、`sources/`、`syntheses/`；极简灵活、低维护负担。 |
| **`custom`** | 用户自定义任意新分支 | 按用户一句话描述动态生成精简目录与 YAML 字段，仅建当下用得上的层级。 |

### 5. 多分支全生命周期操作与三大知识循环
- **分支管理操作**：
  - **新建分支（Create Branch）**：一句话创建独立分支（如“新建一个 `riscv` 分支，用 `engineering` 预设”），自动生成自包含 Submodule 目录、专属 `SCHEMA.md`/`BRANCH_PROFILE.md`/`Home.md` 与初始种子页，并登记到 `BRANCH_REGISTRY.md`；
  - **切换 / 定位主分支（Focus / Query in Branch）**：按用户当前提问所处分支动态锁定主分支；
  - **建立 / 解除跨分支连接（Link / Unlink Submodule Ref）**：仅对确有关联的节点登记只读指针与关联理由；解除连接时仅清理 `links/external-refs.md` 与对应引用区块，绝不破坏双方分支内部结构。
- **分支内三大知识循环**：
  - **Ingest（分支内入库编译）**：仅写入目标分支的 `raw/` 与 `wiki/`，提取结构化要点与量化参数，增量更新本分支概念页与 `wiki/index.md`、`wiki/log.md`，显式保留同分支内不同文献的分歧与适用条件；
  - **Query（主分支精准问答）**：锁定当前主分支检索作答并逐条溯源，严守跨分支只读边界；高价值问答按需反哺至当前主分支 `wiki/syntheses/`；
  - **Lint & Bridge Audit（分层体检）**：
    - **单分支 Lint**：检查本分支断链、孤儿节点、缺失 `branch` 或 Frontmatter 字段、无来源断言与同义术语未归并；
    - **跨分支隔离审计（Bridge Audit）**：专项检查是否存在**未登记于 `links/external-refs.md` 的偷渡跨分支直链**、指向已删/改名外部节点的失效 Submodule 指针、越权修改其他分支的异常记录，以及无实质依据的牵强伪连接。

## 五、Obsidian 分支星云视觉与作用域插件自动化部署
由 Codex 在建库及新增分支阶段全自动完成配置与拉取（不打断用户）：
1. **“一分支一星系”星云视觉与 3D 知识图谱**：
   - 自动写入并随新增分支动态更新 `.obsidian/graph.json`：按 `path:branches/<branch-id>/` 为不同分支分配辨识度高且克制的深空星云色系，使每个分支内部高度聚簇、无关联分支自然呈现为彼此独立的“星系”，仅在确有显式跨分支只读连接时才出现稀疏克制的跨星系桥接线；
   - 自动下载并启用 3D 知识图谱社区插件（优先部署 `Stellar Graph 3D` / `Nebula Graph` / `New 3D Graph` 中社区最新稳定版本）并预置默认参数。
2. **支持主分支作用域锁定的精准问答插件**：
   - **库内 AI 精准问答与语义检索**：自动下载并预配置 `Copilot`（及/或 `Smart Connections`），在插件配置中**预置“多分支主分支隔离 System Prompt”**——要求 AI 先读取 `BRANCH_REGISTRY.md` 确定用户当前所在/指定的主分支，默认仅检索该分支的 `BRANCH_PROFILE.md`、`wiki/index.md` 与分支内笔记作答，**严禁将其他无关分支内容混入上下文**；仅在存在显式跨分支只读引用或用户明确点名时才引用外部 Submodule 并标注分支来源；所有本地配置自动就绪，**仅在需要用户登录或填入模型 API Key 时发出一次清晰请示**；
   - **结构化看板与文献联动插件**：自动下载并预配置 `Dataview`（驱动根级 `Workspace_Home.md` 多分支总览与各分支独立 `Home.md` 看板）、`Omnisearch`（支持按分支路径过滤检索）、`Templater`、`PDF++`（PDF 页码/段落锚点精准引用）。
3. **自动安装与网络受限兜底**：
   - 通过脚本自动从 Obsidian 官方社区插件清单 / GitHub Releases 下载各插件的 `manifest.json`、`main.js`、`styles.css` 到 `.obsidian/plugins/<plugin-id>/`，并写入 `.obsidian/community-plugins.json` 启用清单；
   - 若因网络波动导致个别插件下载失败，不阻塞整体建库与 Obsidian 启动，自动生成 `PLUGIN_SETUP_GUIDE.md` 与一键补装脚本，方便后续一键补齐。

## 六、“一句话搭建”交付标准与防污染验收（拒绝空壳）
1. 用户只需输入一句类似：“帮我在 `D:\My-KB` 搭建多分支 Karpathy 知识库，先建一个材料科学与工程（`mse`）分支和一个数字体系结构（`riscv`）分支”，本 Skill 即自动完成 **Obsidian 安装 → 工作区与多分支 Submodule 创建 → Vault 注册 → 分支星云与 AI 作用域插件部署 → 初始种子节点生成 → 唤起 Obsidian** 的全流程；中间仅在确实遇到需要用户登录/填 Key/点信任授权时才请示本人。
2. **初始星云种子节点与上手卡片**：
   - 建库完成时必须生成 `Workspace_Home.md`、`BRANCH_REGISTRY.md`，并在首个主分支内预生成 **10–16 个高度互联的高质量初始种子页面** 与分支 `Home.md`（若同时创建多个分支，则为各分支分别生成独立种子骨架，且**无关联分支之间保持零跨分支连线**）；
   - 附带极简《1 分钟多分支上手卡片》（说明如何一句话新建分支、如何把资料丢进指定分支的 `raw/inbox/`、如何在某分支下提问以锁定主分支、以及如何在确有关联时建立/解除只读跨分支连接）。
3. **强制验收项（写入 `references/` 验收清单）**：
   - **主分支问答零污染实测**：在存在两个独立分支（含故意构造的同名缩写或不同领域主题）时，在分支 A 提问必须仅依据分支 A 证据作答，零混入分支 B 内容；
   - **克制连接实测**：无关联分支之间 `links/external-refs.md` 为空、零跨分支伪双链；
   - **显式跨分支只读引用实测**：当分支 A 登记一条指向分支 B 的只读 Submodule 引用并在分支 A 提问相关交叉问题时，回答能准确带 `[外部引用｜分支: B · ...]` 标签引用，且分支 B 文件哈希保持 100% 未修改。

## 七、请输出的内容
请直接为我生成该 Skill 的完整目录树与全部文件内容（包含 `SKILL.md`、配套 `scripts/` 自动化部署/建分支/边界体检脚本，以及 `references/` 中的多分支隔离协议、内置领域 Schema 预设、插件与作用域问答预设、验收清单），确保指令可执行、边界清晰、无冗余套话，拿到即可直接打包分发使用。
