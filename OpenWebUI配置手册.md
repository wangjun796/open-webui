# Open WebUI 配置手册

> 适用版本：本仓库源码（含 Skills / Sub-agents / Automations / Calendar / Builtin Tools 等特性的版本）。
> 手册基于对 `backend/open_webui/` 与 `src/lib/components/` 源码的实际核对编写，配置键均为后端 `Config` 表中的真实键名或保存 API 的字段名。

---

## 目录

1. [为什么问答会打印 query_knowledge_files / search_knowledge_files](#1-为什么问答会打印-query_knowledge_files--search_knowledge_files)
2. [内置工具（Builtin Tools）机制详解](#2-内置工具builtin-tools机制详解)
3. [配置体系与优先级](#3-配置体系与优先级)
4. [管理后台设置（Admin Settings）逐页详解](#4-管理后台设置admin-settings逐页详解)
5. [用户权限体系（Permissions）](#5-用户权限体系permissions)
6. [工作区（Workspace）逐页详解](#6-工作区workspace逐页详解)
7. [模型编辑弹窗详解（Capabilities / Builtin Tools）](#7-模型编辑弹窗详解)
8. [用户设置弹窗逐页详解](#8-用户设置弹窗逐页详解)
9. [聊天界面控件速查](#9-聊天界面控件速查)
10. [常用环境变量速查](#10-常用环境变量速查)
11. [FAQ](#11-faq)

---

## 1. 为什么问答会打印 query_knowledge_files / search_knowledge_files

### 1.1 结论（先说答案）

**这不是 Skill，也不是 MCP，而是 Open WebUI 的「内置工具（Builtin Tools）」机制。**

这个版本的 Open WebUI 把知识库检索、网页搜索、时间计算、记忆、笔记、频道等能力做成了**后端内置的 function-calling 工具**。只要满足注入条件，后端会在每次聊天请求发给模型之前，**自动把这些工具的定义（名称 + 描述 + 参数 schema）塞进请求的 `tools` 列表**。模型在工具列表里"看见"了 `query_knowledge_files`、`search_knowledge_files` 这些函数及其 docstring（"Search knowledge base files using semantic/vector search…"），所以它天然"知道有知识库"，并可能主动调用——你在界面上看到的就是这些工具调用记录。

关键点：**这些开关默认全部是"开"的**。代码里 `builtinTools.get(category, True)`——模型没有显式配置时按 `True` 处理（见 [tools.py](file:///workspace/backend/open_webui/utils/tools.py#L538-L540)）。

### 1.2 注入链路（代码级）

**第一步：判定是否注入内置工具** — [middleware.py](file:///workspace/backend/open_webui/utils/middleware.py#L2643-L2649)

```python
use_builtin_tools = (
    chat and (chat.meta or {}).get('internal') is True and (chat.meta or {}).get('type') == 'note'
) or (
    bool(metadata.get('session_id'))                              # ① 请求来自 Web UI（非纯 API 调用）
    and metadata.get('params', {}).get('function_calling') != 'legacy'  # ② 未切到 Legacy 模式
    and (model.get('info', {}).get('meta', {}).get('capabilities') or {}).get('builtin_tools', True)  # ③ 模型能力未关闭
)
```

三个条件默认全为真：网页聊天自带 `session_id`；`function_calling` 默认不是 `legacy`；`builtin_tools` 能力默认 `True`。

**第二步：按分类组装工具列表** — [tools.py get_builtin_tools()](file:///workspace/backend/open_webui/utils/tools.py#L520-L638)

知识库分支逻辑（`ENABLE_KB_EXEC` 环境变量默认 `False`，见 [env.py](file:///workspace/backend/open_webui/env.py#L906)，所以走 `elif/else` 分支）：

```python
if is_builtin_tool_enabled('knowledge'):        # 默认 True！
    if ENABLE_KB_EXEC:
        ...
    elif model_knowledge:                        # 模型附件了知识库
        builtin_functions.extend(
            [list_knowledge, search_knowledge_files, grep_knowledge_files, query_knowledge_files]
        )
        ...
    else:                                        # 模型没有附件知识库 —— 照样注入！
        builtin_functions.extend([
            list_knowledge_bases, search_knowledge_bases, query_knowledge_bases,
            grep_knowledge_files, search_knowledge_files, query_knowledge_files, view_knowledge_file,
        ])
```

注意 `else` 分支：**即使你没有给模型挂任何知识库、甚至一个知识库都没建过，这 7 个知识库工具也照样注入给模型**。这就是"没配置却触发知识库查询"的直接原因。

**第三步：模型调用后** — 工具结果会被解析成引用来源展示（[middleware.py](file:///workspace/backend/open_webui/utils/middleware.py#L299) 的 `query_knowledge_files` 分支），界面上就会打印出工具名和调用过程。

### 1.3 各工具是干什么的

定义在 [builtin.py](file:///workspace/backend/open_webui/tools/builtin.py)：

| 工具名 | 类型 | 作用 |
|---|---|---|
| `query_knowledge_files` | 语义/向量检索 | 在用户可访问的知识库、文件、笔记中做 RAG 语义搜索，返回相关片段（带引用） |
| `search_knowledge_files` | 文件名搜索 | 按**文件名**跨知识库搜索文档；模型挂了知识库时只搜挂载范围 |
| `grep_knowledge_files` | 精确匹配 | 在知识库文件内容里做字符串/正则精确查找，返回行号 |
| `list_knowledge_bases` / `search_knowledge_bases` / `query_knowledge_bases` | 库级浏览 | 列出/搜索/查询"知识库"这一层级的元信息 |
| `view_knowledge_file` / `view_file` | 全文读取 | 读取单个知识库文件/上传文件的完整内容 |
| `kb_exec` | 沙箱执行 | 仅当环境变量 `ENABLE_KB_EXEC=true` 时注入，允许在知识库目录里执行代码 |

### 1.4 如何关闭（四种方式，按推荐顺序）

| 方式 | 操作位置 | 影响范围 |
|---|---|---|
| **① 按模型关闭知识库工具** | Workspace → Models → 编辑模型 → **Builtin Tools** → 取消勾选 *Knowledge Base* | 只影响该模型（写入 `meta.builtinTools.knowledge=false`） |
| **② 全局默认关闭** | Admin Settings → **Models → Model Defaults** → Builtin Tools → 取消 *Knowledge Base* | 影响所有未单独配置的模型 |
| **③ 关闭整个内置工具体系** | 用户设置 → General → Advanced Parameters → **Function Calling 切到 Legacy**；或模型 Capabilities 里关闭 `builtin_tools` | Legacy 模式下不再注入任何内置工具（改为传统 prompt 注入式函数调用） |
| **④ 从源头关掉功能** | 知识库工具不受全局开关控制（只受上面 ①②③ 控制）；但如 *Web Search / Notes / Calendar / Automations* 等其他内置工具，关掉 Admin 对应页面的 enable 开关即可停止注入 | 按功能域 |

> 为什么模型会"主动"调用？因为工具的 docstring 明确写了 "Helpful for internal documentation, uploaded knowledge…"，具备函数调用能力的模型（尤其被训练得爱用工具的模型）会在回答事实性问题时倾向于先查一遍。若模型本身不支持 function calling，后端会退化为 legacy 模板注入，同样可能出现工具名文本。

---

## 2. 内置工具（Builtin Tools）机制详解

`get_builtin_tools()`（[tools.py L520-770](file:///workspace/backend/open_webui/utils/tools.py#L520-L770)）的完整注入条件表。每一类都先检查模型 `meta.builtinTools.<category>`（**默认 True**），再叠加下列额外条件：

| 分类 key | 注入的工具 | 额外条件（全部满足才注入） |
|---|---|---|
| `time` | `get_current_timestamp`, `calculate_timestamp` | 无 |
| `files` | `list_chat_files`, `query_chat_files`, `grep_chat_files`, `view_file` | 模型能力 `file_upload`=true 且 `file_context`=false，且当前聊天有上传文件，且用户有 `chat.file_upload` 权限 |
| `knowledge` | 见第 1.3 节（视挂载情况注入 4 或 7 个工具） | 无其他条件（`ENABLE_KB_EXEC` 只决定走哪个分支） |
| `chats` | `search_chats`, `view_chat` | 无 |
| `subagents` | `delegate_task`, `timer` | Admin 开启 `subagents.enable`，且非内部/直连请求 |
| `memory` | `search_memories`, `list_memories`, `list_memory_paths`, `read_memory_path`, `update_memory`, `add_memory`, `replace_memory_content`, `delete_memory` | 聊天开启 Memory 功能 + 模型能力 `memory` + 用户有 memories 权限 |
| `web_search` | `search_web`, `fetch_url` | Admin 开启 `web.search.enable` + 模型能力 `web_search` + 聊天开启联网开关 + 用户权限 |
| `image_generation` | `generate_image` / `edit_image` | Admin 开启 `image_generation.enable`（edit 另需 `images.edit.enable`）+ 模型能力 + 聊天开关 + 用户权限 |
| `code_interpreter` | `execute_code` | Admin 开启 `code_interpreter.enable` + 模型能力 + 聊天开关 + 用户权限 |
| `notes` | `search_notes`, `view_note`, `write_note`, `replace_note_content` | Admin 开启 `notes.enable` + 用户权限；Note 内部聊天强制注入 |
| `channels` | `search_channels`, `search_channel_messages`, `view_channel_thread`, `view_channel_message` | Admin 开启 `channels.enable` + 用户权限 |
| `tasks` | `create_tasks`, `update_task` | 当前是已保存的聊天 |
| `automations` | `create/update/list/toggle/delete_automation` | Admin 开启 `automations.enable` + 用户权限 |
| `calendar` | `search/create/update/delete_calendar_event` | Admin 开启 `calendar.enable` + 用户权限 |
| `notifications` | `notify` | Admin 开启 `ui.enable_user_webhooks` + 用户 webhooks 权限 |
| （Skills） | `view_skill` | 请求携带 skill_ids 时注入，供模型按需展开技能全文 |

UI 开关位置：模型编辑弹窗的 **Builtin Tools** 区块（[BuiltinTools.svelte](file:///workspace/src/lib/components/workspace/Models/BuiltinTools.svelte)）与 Admin → Models → **Model Defaults**。注意前端语义：**勾选=保持默认（不写字段）；取消=写入 `false`**。所以"没配置"等于"全开"。

---

## 3. 配置体系与优先级

Open WebUI 的配置分四层，后者覆盖前者：

1. **环境变量 / `.env`**（`backend/open_webui/env.py`）— 进程级默认值，首次启动时写入数据库 Config 表作为初始值。
2. **Admin Settings（管理后台设置）** — 存于数据库 `config` 表，全局生效，是绝大多数功能键（`web.search.enable`、`rag.*`、`user.permissions` 等）的真正来源。
3. **Workspace / 模型级配置** — 模型编辑弹窗里的 `meta`（capabilities、builtinTools、knowledge、绑定的 Tools/Functions/Skills/MCP、默认参数），按模型生效。
4. **用户设置 / 聊天参数** — 用户浏览器与账号级 settings（`params.*`、界面偏好、个人系统提示词），以及单次聊天顶部的临时开关。

另外存在两类"函数化"扩展：**Functions**（pipe/action/filter，代码级钩子）与 **Tools**（给模型调用的 Python 函数），以及 **MCP / Tool Server** 连接。它们与第 1 节的内置工具是**并行的三套工具来源**，排查"模型为什么能看到某工具"时三处都要查。

---

## 4. 管理后台设置（Admin Settings）逐页详解

入口：管理员账号 → 右上角/侧边栏 **Admin Panel → Settings**。共 16 个页面（[Settings.svelte](file:///workspace/src/lib/components/admin/Settings.svelte#L77-L295)）：General、Authentication、Connections、Models、Sub-agents、Evaluations、Analytics、Integrations、Documents、Web Search、Code Execution、Interface、Audio、Images、Pipelines、Database（Events 独立管理页）。

### 4.1 General（常规）

| UI 标签 | 配置键/字段 | 类型 | 默认 | 说明 |
|---|---|---|---|---|
| Enable Community Sharing | `ui.enable_community_sharing` | 开关 | 开 | 允许用户把模型/提示词/知识库分享到社区广场 |
| Enable Message Rating | `rating.enabled` | 开关 | 关 | 聊天里显示点赞/点踩，数据进 Evaluations 页 |
| Enable Folders | `folders.enable` | 开关 | 开 | 侧边栏聊天文件夹分组 |
| Folder Max File Count | `folders.max_count` | 数字 | — | 单文件夹可含会话数 |
| Enable Memories | `memories.enable` | 开关 | 开 | 用户记忆功能（同时控制 memory 内置工具注入） |
| Memories System Context | `memories.system_context.enable` | 开关 | 开 | 把记忆摘要注入系统提示词 |
| Enable Notes | `notes.enable` | 开关 | 开 | 笔记功能与 notes 内置工具 |
| Enable Channels | `channels.enable` | 开关 | 关 | 团队频道；Model Response Mode 下拉：`manual`/`automatic`（`channels.model_response_mode`） |
| Enable Calendar | `calendar.enable` | 开关 | 关 | 日历功能与 calendar 工具 |
| Enable Automations | `automations.enable` | 开关 | 开 | 定时任务；配套 `automations.max_count`、`automations.min_interval`、`automations.auth_token_expires_in` |
| Enable User Webhooks | `ui.enable_user_webhooks` | 开关 | 开 | 用户自定义 webhook 与 notify 工具 |
| Enable User Status | `users.enable_status` | 开关 | — | 显示用户在线状态 |
| Response Watermark | `RESPONSE_WATERMARK` | 文本域 | 空 | 在助手回复底部追加水印文本 |
| WebUI URL | `webui.url` | 文本 | `WEBUI_BASE_URL` | 生成分享链接/回调使用的对外地址 |
| Language / Theme（管理员个人） | localStorage `ui.*` | 下拉 | 跟随浏览器 | 仅管理员本人界面偏好 |
| Banners | `ui.banners` | 列表编辑器 | 空 | 顶部公告条：内容、级别（info/warn/error/success）、可关闭、生效时间 |
| Version / Update Check | — | 只读+开关 | — | 显示版本、检查更新 |

### 4.2 Authentication（认证）

**User Access 区块**

| UI 标签 | 配置键 | 类型 | 默认 | 说明 |
|---|---|---|---|---|
| Default User Role | `ui.default_user_role` | 下拉 | `user` | 新用户注册后的角色：pending / user / admin |
| Default User Group | `ui.default_group_id` | 下拉 | 空 | 新用户自动加入的组（继承组权限） |
| Enable New User Registration | `ui.enable_signup` | 开关 | 开（`ENABLE_SIGNUP`） | 关闭后仅管理员可建号 |
| Enable Login Form | `ui.enable_login_form` | 开关 | 开 | 关闭登录表单（配合 SSO 强制跳转用） |
| Enable API Keys | `auth.enable_api_keys` | 开关 | 开 | 用户是否可在 Account 页生成 API Key |
| Enable API Key Endpoint Restrictions | `auth.api_key.endpoint_restriction` | 开关 | 关 | 开启后 API Key 只能访问白名单端点 |
| Allowed Endpoints | `auth.api_key.allowed_endpoints` | 列表 | `/v1/chat/completions` | 白名单端点 |
| JWT Expiration | `auth.jwt_expiry` | 文本 | `1M`（`WEBUI_JWT_EXPIRE_IN`） | 登录态有效期，如 `1H`/`7D`/`1M` |

**Pending Accounts 区块**：Enable Admin Details（`auth.admin.show`）、Admin Contact Email（`auth.admin.email`）、Pending Overlay Title/Content——pending 用户在登录墙看到的提示。

**LDAP 区块**（键前缀 `ldap.`）

| 字段 | 配置键 | 说明 |
|---|---|---|
| Enable LDAP | `ldap.enable` | 开启 LDAP 登录 |
| Label / Host / Port | `ldap.server.label` / `host` / `port` | 服务器连接信息 |
| Application DN / Password | `ldap.server.app_dn` / `app_password` | 绑定账号 |
| Mail Attribute / Username Attribute | `ldap.server.attribute_for_mail` / `attribute_for_username` | 用户属性映射 |
| Search Base DN / Search Filter | `ldap.server.users_dn` / `search_filter` | 用户搜索范围与过滤 |
| Use TLS / CA Cert / Validate Cert / Ciphers | `ldap.server.use_tls` / `ca_cert_file` / `validate_cert` / `ciphers` | 传输安全 |
| Enable LDAP Group Management / Group Creation | `ldap.group.enable_management` / `enable_creation` | 用 LDAP 组映射 Open WebUI 组 |
| Group Attribute / Attribute For Groups | `ldap.server.attribute_for_groups` | 组成员属性名 |

**OAuth / OIDC 区块**

| 字段 | 配置键 | 说明 |
|---|---|---|
| Provider Name / Client ID / Client Secret | `OAUTH_PROVIDERS`（结构化存储） | 每个 IdP 一组凭据 |
| Auth URL / Token URL / Well-Known URL | 同上 | 端点；支持 `/.well-known/openid-configuration` 自动发现 |
| Scopes | 同上 | 默认 `["openid","email","profile"]` |
| Email Claim / Username Claim / Sub Claim | `oauth.email_claim` / `oauth.sub_claim` | 从 id_token/userinfo 取哪个字段 |
| Enable OAuth Signup | `OAUTH_SIGNUP` | 允许 OAuth 首次登录自动建号 |
| Merge Accounts By Email | `oauth.merge_accounts_by_email` | 同邮箱自动合并本地账号 |
| Auto Redirect | `OAUTH_AUTO_REDIRECT` | 打开站点直接跳 IdP，不显示登录页 |
| Allowed Domains | `oauth.allowed_domains` | 邮箱域名白名单，空=不限 |
| End Session Endpoint | `oauth.end_session_endpoint` | 登出时调用的 IdP 端点 |
| Role Claim / Group Claim + 映射表 | `OAUTH_ROLES_CLAIM` / `OAUTH_GROUPS_CLAIM` + mapping | IdP 角色/组 → Open WebUI 角色/组自动映射 |

### 4.3 Connections（连接）

| UI 标签 | 配置键 | 类型 | 说明 |
|---|---|---|---|
| Enable OpenAI API | `openai.enable` | 开关 | 总开关 |
| OpenAI Connections（增/删/改列表） | `openai.api_configs` | 连接卡片 | 每条含：Name、Base URL（`openai.api_base_urls`）、Key（`openai.api_keys`）、每连接 Config JSON（覆盖参数）、Validation（是否校验）、Models 白/黑名单 |
| Enable Ollama API | `ollama.enable` | 开关 | 总开关 |
| Ollama Connections | `ollama.api_configs` / `ollama.base_urls` | 连接卡片 | Name、Base URL、Key、API 版本、白/黑名单、Sync 拉取模型 |
| Allow Users To Create Their Own Connections | `connection_validation.enable`（用户权限 `connections`） | 开关 | 用户设置里可否自加后端地址 |
| Direct Connections | `enable_direct_connections` | 开关 | 浏览器直连后端（不经服务端代理） |
| Cache Base Model List | `models.base_models_cache` | 开关 | 缓存上游模型列表减少重复请求 |

### 4.4 Models（模型）

**Manage 子页**：模型列表管理——创建/导入 GGUF/编辑/删除/归档；控制哪些模型对用户可见（见第 6 节 Workspace 模型编辑）。

**Model Defaults 子页**（[ModelDefaultsPanel.svelte](file:///workspace/src/lib/components/admin/Settings/Models/ModelDefaultsPanel.svelte)，写入 `models.default_metadata` / `models.default_params`）

| UI 区块 | 存储 | 说明 |
|---|---|---|
| Default Models / Pinned | `DEFAULT_MODELS`、`DEFAULT_PINNED_MODELS` | 新用户默认选中和置顶的模型 |
| Model Order | `ui.model_order_list` | 模型选择器排序 |
| Default Capabilities | `models.default_metadata.capabilities` | 所有模型未单独设置时的能力默认值（vision、file_upload、web_search…见第 7 节） |
| Default Features | `models.default_metadata.defaultFeatureIds` | 聊天默认开启的功能（联网、代码执行、图像生成、知识库等） |
| **Builtin Tools** | `models.default_metadata.builtinTools` | **全局内置工具开关——本手册第 1 节问题的全局修复入口** |
| Default Parameters | `models.default_params` | 全局默认推理参数（temperature、num_ctx 等） |
| Prompt Suggestions | `ui.prompt_suggestions` | 新会话欢迎页的推荐提示词卡片 |

### 4.5 Sub-agents（子代理）

| UI 标签 | 配置键 | 类型 | 说明 |
|---|---|---|---|
| Enable Sub-agents | `subagents.enable` | 开关 | 允许模型把任务委派给并行子代理（`delegate_task` 工具） |
| Max Concurrent | `subagents.max_concurrent` | 数字 | 一次请求内并行子代理上限 |
| Enable Background Sub-agents | `subagents.background_enabled` | 开关 | 允许后台异步运行的子代理 |
| Max Async | `subagents.max_async` | 数字 | 后台子代理并发上限 |
| Max Iterations | `subagents.max_iterations` | 数字 | 单个子代理最大循环轮数 |
| Max Output | `subagents.max_output` | 数字 | 子代理回传主模型的最大 token/字符 |
| System Prompt | `subagents.system_prompt` | 文本域 | 子代理的基础系统提示词 |

### 4.6 Evaluations（评估）

| UI 标签 | 配置键 | 说明 |
|---|---|---|
| Enable Arena Models | `ENABLE_EVALUATION_ARENA_MODELS` | 开启"竞技场"双模型对比评测 |
| Arena Models 列表 | `evaluation.arena.models` | 参与对比的模型集合（增删改） |
| Feedback / Leaderboard | — | 查看用户点赞点踩统计与模型排行（配合 General 的 Message Rating） |

### 4.7 Analytics（分析）

用量统计页：按模型/用户/时间统计消息数、token 用量、评分分布。无持久化配置项；由 `features.enable_admin_analytics` 控制是否显示该 tab。

### 4.8 Integrations（集成）

| UI 区块 | 配置键 | 说明 |
|---|---|---|
| Tool Server Connections | `tool_server.connections` | **MCP 服务器连接**列表：Name、Server URL、Provider（`local`/`external`）、Auth Type（none / API Key / Bearer / Basic）、Info 描述、Admin/User 可见性。连接里的工具会以 function calling 形式暴露给模型 |
| Terminal Server Connections | `terminal_server.connections` | 远程命令执行服务：Name、Server URL、Auth、Tool Mode（`full`/`restricted`/`none`）。开启后注入 `kb_exec`/终端类工具 |
| Knowledge → External Knowledge | 见下 | 外部向量库接入 |

**External Knowledge（外部知识库）**（[ExternalKnowledge.svelte](file:///workspace/src/lib/components/admin/Settings/ExternalKnowledge.svelte)）：
连接表单字段：Name、Provider（Milvus / pgvector / 其他向量库）、Description、Endpoint、Timeout、API Key/Token、Database、Collection/Table、Content Field、Vector Field、Metadata Field、Document ID Field、Test Query。用于把已有向量库挂到聊天上下文，不产生本手册第 1 节的内置工具。

### 4.9 Documents（文档 / RAG）

对应后端 `rag.*` 键与 `RAGConfig` API。

**文件与解析**

| UI 标签 | 配置键 | 类型 | 默认 | 说明 |
|---|---|---|---|---|
| Content Extraction Engine | `rag.content_extraction_engine` | 下拉 | Default | 文档解析引擎：Default（内置）、External、Tika、Docling、Datalab Marker、Document Intelligence、Mistral OCR、PaddleOCR-vl、MinerU |
| 各引擎子配置 | `EXTERNAL_DOCUMENT_LOADER_URL/API_KEY/HEADERS`、`DOCLING_SERVER_URL/API_KEY/DOCLING_PARAMS`、`MINERU_API_MODE/URL/API_KEY/TIMEOUT/MINERU_PARAMS/MINERU_FILE_EXTENSIONS`、`MARKER_URL`、`DOCUMENT_INTELLIGENCE_*`、`MISTRAL_OCR_*` | 文本/JSON | — | 选中对应引擎时显示 |
| Extract Images from PDF | `rag.pdf_loader.extract_images`（`PDF_EXTRACT_IMAGES`） | 开关 | 关 | PDF 内图片走视觉模型描述 |
| PDF Loader Mode | `PDF_LOADER_MODE` | 下拉 | Page | Page（逐页，页边界即 chunk 边界）/ Single（整篇连续切分） |
| Allowed File Extensions | `rag.file.allowed_extensions` | 列表 | 空=不限 | 上传扩展名白名单 |
| Max File Size | `rag.file.max_size` | 数字(MB) | — | 上传大小限制 |
| Bypass Embedding and Retrieval | `rag.bypass_embedding_and_retrieval` | 开关 | 关 | 只做文件存储不建向量索引（配合内置工具让模型自己 grep/read 文件） |

**检索与切分**

| UI 标签 | 配置键 | 默认 | 说明 |
|---|---|---|---|
| Enable Citations | `rag.citation` | 开 | 回答里显示引用角标 |
| Template | `rag.template` | 内置模板 | 注入上下文的提示词模板，可用 `{QUESTION}` `{CONTEXT}` 等变量 |
| Top N | `rag.top_k` | 3 | 召回片段数 |
| Top K Reranker | `rag.k_reranker` | 3 | 重排后保留数 |
| Hybrid Search | `rag.hybrid` | 关 | BM25+向量混合检索 |
| Relevance Threshold | `rag.relevance_threshold` | 0.0 | 相似度过滤阈值 |
| Text Splitter | `RAG_TEXT_SPLITTER` | — | 切分策略（Recursive / Token Transformers / Sentence Transformers 等） |
| Chunk Size / Overlap | `rag.chunk_size` / `rag.chunk_overlap` | 1000 / 100 | 切块大小与重叠 |
| Embedding 模型/引擎 | `rag.embedding_*`（引擎、模型名、base url、key、维度、batch） | 内置 | 更换向量模型；改动后需重建索引 |
| Reranker 模型 | `rag.reranker.*` | 内置 | Cross-encoder 重排 |

> 注意：Documents 页只管**传统 RAG 上下文注入**。第 1 节的 `query_knowledge_files` 等是**工具化检索**，两者独立，工具化检索不看这里的开关。

### 4.10 Web Search（网页搜索）

| UI 标签 | 配置键 | 说明 |
|---|---|---|
| Enable Web Search | `web.search.enable` | 总开关；关闭后 `search_web`/`fetch_url` 内置工具不再注入 |
| Enable Confirmation | `web.search.confirmation` + 确认文案 | 每次联网前弹确认 |
| Search Engine | `web.search.engine` | 下拉全选项：`ollama_cloud`、`perplexity_search`、`searxng`、`google_pse`、`brave`、`kagi`、`tavily`、`bing`、`duckduckgo`、`mojeek`、`serper`、`serply`、`yacy`、`linkup`、`external` 等；选中后显示对应 Key/URL 字段（如 Searxng Base URL+Language、Yacy URL+User+Pass、Tavily API Key…） |
| Search Query Max Context / Result Count | `web.search.result_count` | 返回结果条数 |
| Filter Domains | `web.search.domain_filter_list` | 域名白/黑名单 |
| Safe Search | `web.search.safe_search` | 内容过滤级别 |
| Fetch Content | `web.fetch.enable` | 搜索后是否抓取正文 |
| Max Content Length | `web.fetch.max_content_length` | 抓取正文截断长度 |
| Web Loader Engine / 各 loader 参数 | `web.loader_*`、`YOUTUBE_LOADER_LANGUAGE`、超时参数 | 正文提取引擎与 YouTube 等专用加载器 |

### 4.11 Code Execution（代码执行）

| UI 区块 | 配置键 | 说明 |
|---|---|---|
| Python Code Execution（Pipe 内 `exec()` 用） | `code_execution.engine`（`pyodide`/`jupyter`/`internal`）+ `code_execution.jupyter.url/auth/auth_token/auth_password/timeout` | 函数/管道里运行 Python 的沙箱 |
| Code Interpreter（聊天 `execute_code` 工具用） | `code_interpreter.enable`、`code_interpreter.engine`、`code_interpreter.jupyter.*`、`code_interpreter.prompt_template` | 总开关关闭后不再注入 `execute_code` 内置工具 |

### 4.12 Interface（界面）

**Chat/上下文压缩**

| UI 标签 | 配置键 | 说明 |
|---|---|---|
| Enable Context Compaction | `enable_context_compaction` | 长对话自动摘要压缩 |
| Token Threshold / Token Cap / Retained Messages | `context_compaction.token_threshold` 等 | 触发阈值、上限、保留最近消息数 |
| Compaction Prompt Template | `context_compaction.prompt_template` | 摘要生成模板 |

**Generation（任务模型与提示词模板）**

| UI 标签 | 配置键 | 说明 |
|---|---|---|
| Task Model | `task.model.default` | 标题/标签/改写等小任务用的模型 |
| External Task Model | `task.model.external` | 用 OpenAI 兼容接口跑任务 |
| Enable Auto Title Generation | `task.title.enable` + `task.title.prompt_template` | 自动生成会话标题 |
| Enable Follow-up Prompts | `task.follow_up.enable` + 模板 | 生成追问建议 |
| Enable Chat Tags | `task.tags.enable` + 模板 | 自动打标签 |
| Enable Autocomplete | `task.autocomplete.enable` + 模板 + `task.autocomplete.input_max_length` | 输入框自动补全 |
| Enable Query Generation / Retrieval / Web Search Query | `task.query.retrieval.enable`、`task.query.search.enable` + `task.query.prompt_template` | 检索/联网前的问题改写 |
| Image Prompt Template | `task.image.prompt_template` | 生成图片时的提示词改写模板 |
| Tools Function Calling Prompt | `tools.function_calling.prompt` | legacy 模式下注入的工具调用说明模板 |
| Default Vision Prompt / Memory 相关 | `default_vision_prompt` 等 | 视觉兜底提示词 |

**其他**：默认视图（Chat/Notes/Knowledge…）、站点标题/图标/Favicon、`ui.default_models` 展示、Markdown 行为开关、水印、Banners（同 4.1）。

### 4.13 Audio（音频）

| UI 区块 | 配置键 | 说明 |
|---|---|---|
| STT Engine | `audio.stt.engine` | whisper.cpp / openai / azure / deepgram / mistral / external |
| Whisper Model | `audio.stt.whisper_model` | tiny→large 各档位 |
| STT API Base URL / Key | `audio.stt.openai.api_base_url` / `api_key` / `api_request_format` | 外部 STT 服务 |
| Azure STT | `audio.stt.azure.region/api_key/locales/max_speakers/base_url` | Azure 语音 |
| Deepgram / Mistral STT | `audio.stt.deepgram.api_key`、`audio.stt.mistral.*` | 对应引擎参数 |
| Supported MIME Types / Allowed Extensions | `audio.stt.supported_content_types` / `allowed_extensions` | 输入限制 |
| TTS Engine | `audio.tts.engine` | none / api / openai / azure / mistral / elevenlabs 等 |
| TTS Voice / Model / Params | `audio.tts.voice` / `model` / `openai.params` | 输出音色与参数 |
| Azure TTS | `audio.tts.azure.speech_region/speech_key/speech_output_format/speech_base_url` | Azure 语音合成 |
| Response Splitting | `audio.tts.split_on` | 长文本切分策略 |

### 4.14 Images（图像）

| UI 标签 | 配置键 | 说明 |
|---|---|---|
| Enable Image Generation | `image_generation.enable` | 总开关；关闭后不再注入 `generate_image` 工具 |
| Enable Image Generation Prompt Revision | `image_generation.prompt.enable` | 先用任务模型润色绘图提示词 |
| Image Generation Prompt Template | `image_generation.prompt.template` | 润色模板 |
| Engine | `image_generation.engine` | automatic1111 / comfyui / openai / gemini / doubao 等 |
| API Base URL / Key | `image_generation.api_base_url` / `api_key` | 上游服务 |
| Size / Quality / Style / Response Format | `image_generation.*` | 默认出图参数 |
| ComfyUI 高级 | Workflow JSON、Workflow Nodes 映射、参数 | 选 comfyui 引擎时显示 |
| Enable Image Editing | `images.edit.enable` | 是否注入 `edit_image` 工具 |

### 4.15 Pipelines（管道）

管理外部 Pipelines 服务：添加 Pipeline URL、从 GitHub URL 安装、上传 pipeline 文件；选择 pipeline 后动态渲染其 **Valves**（enum→下拉、boolean→开关、text→输入，支持 None/Custom），保存到对应 pipeline 服务。Pipelines 是旧式扩展通道，与 Functions 功能重叠但作用于独立服务。

### 4.16 Database（数据库）

无键值配置，提供运维操作：Import Config（导入配置 JSON）、Export Config（导出全部管理配置）、Download Database（下载 SQLite 文件）、Export All Chats（全部会话 JSON）、Export Users（CSV）。迁移服务器时按"Database → Export Config + 下载库文件"处理。

### 4.17 Events（事件 Webhook，独立管理页）

事件总线：创建 webhook 订阅系统事件（chat.created、message.completed 等）。表单字段：Name、URL、Enabled、Events（全选 All events 或按 pattern 搜索挑选）、Targets（限定用户/组）。与用户级 Webhooks 共用 `ui.enable_user_webhooks` 权限控制。

---

## 5. 用户权限体系（Permissions）

Admin Settings → General 底部（或 Users/Groups 页）的权限树，整体存于 `user.permissions`（[Permissions.svelte](file:///workspace/src/lib/components/admin/Users/Groups/Permissions.svelte)）。每个权限可选 `所有用户 / 指定管理员 / 指定用户与组 / 仅管理员 / 禁用`。

**Chat Permissions**

| 键 | 作用 |
|---|---|
| `chat.delete` / `chat.edit` / `chat.share_publicly` / `chat.share_with_all_users` / `chat.temporary` | 会话删除/编辑/公开分享/全员分享/临时会话 |
| `chat.file_upload` | 上传文件（同时决定 files 内置工具可否注入） |
| `chat.web_search` | 使用联网搜索 |
| `chat.view_image_generation` / `chat.image_generation` | 查看/生成图片 |
| `chat.code_interpreter` | 使用代码执行 |
| `chat.tts` / `chat.stt` | 语音合成/识别 |
| `chat.memory` | 使用记忆功能 |
| `chat.automations` / `chat.calendar` / `chat.notes` / `chat.channels` / `chat.webhooks` | 对应功能可用性 |
| `chat.mcp` / `chat.tools` / `chat.knowledge` | 聊天中可否挂 MCP/工具/知识库 |
| `chat.continue_generation`、`chat.import`、`chat.export` | 继续生成、导入导出 |

**Workspace Permissions**：`workspace.models/knowledge/prompts/tools/skills/functions.读写/创建/导入导出` 等分组矩阵。

**Sharing Permissions**：`sharing.models/knowledge/prompts/tools/skills/notes/folders/chats.public` 控制能否把资源共享给他人。

**Settings Permissions**：`settings.interface`、`settings.personalization`、`settings.account.api_keys` 等控制用户设置弹窗里哪些 tab 可见。

> 内置工具注入时会实时校验这些权限（`has_user_permission(...)`），所以"关权限"也能精准停掉某类工具而不影响其他用户。

---

## 6. 工作区（Workspace）逐页详解

入口：用户头像 → **Workspace**。tab 组成随权限变化：Models、Knowledge、Prompts、Tools、Functions、Skills、Automations 等。

### 6.1 Models
- 展示当前用户可用的模型（含管理员共享/社区导入）。
- 有编辑权的用户可打开**模型编辑弹窗**（详见第 7 节）。
- 操作：Create Model（自定义模型壳）、Edit、Delete/Archive、Export/Import Modelfile（Ollama）。

### 6.2 Knowledge（知识库）
- 新建/编辑知识库：Name、Description、Visibility（个人/指定用户/组/公开）、Files（上传或从已有文件选择、支持文件夹）、同步策略。
- 每个库可设：Embedding 配置（沿用 Documents 全局配置）、访问权限、是否允许下载原文。
- 知识库可被模型"挂载"（Model Editor → Knowledge 选择器），挂载后走第 1 节的工具化检索。

### 6.3 Prompts
- 字段：Title、Content、Description。用 `{{变量名}}` 定义占位符；聊天里 `/标题` 唤出。
- 权限：创建/编辑/删除/分享由 `workspace.prompts.*` 控制。

### 6.4 Tools
- Python 函数集合，**供模型 function calling 调用**。编辑器字段：Name、Content（代码，函数带 docstring 即工具 schema）、Valves（声明式配置项）。
- 与第 1 节内置工具叠加使用；工具可绑定到模型（Model Editor → Tools 选择器）。

### 6.5 Functions
- 三类钩子函数：**Pipe**（接管整个生成流程）、**Action**（消息/侧边栏按钮触发）、**Filter**（消息进出前后加工）。
- 编辑器字段：Name、Content、Valves、Type（自动识别装饰器）、开关（全局/个人启用）。
- 社区安装入口：Function 页 Import from URL/GitHub。

### 6.6 Skills
- 提示词包（Markdown 指令集）。字段：Name、Description、Content、启用开关、@提及触发。
- 机制（[middleware.py L2651-2670](file:///workspace/backend/open_webui/utils/middleware.py#L2651-L2670)）：聊天 `@` 提及的 skill 全文直接注入系统消息；未提及的以清单形式给出并注入 `view_skill` 工具让模型按需展开。
- 与第 1 节无关——知识库工具不是 skill 触发的。

### 6.7 Automations
- 定时任务：名称、cron/间隔、提示词、模型、目标（新会话/已有会话）。受 `automations.enable` 与 `automations.max_count` 限制。

---

## 7. 模型编辑弹窗详解

Workspace → Models → Edit（或 Admin → Models 管理页编辑）。弹窗分 General / About / Advanced 等区块，核心结构化字段存入模型的 `meta`。

### 7.1 基础字段

| 字段 | 存储 | 说明 |
|---|---|---|
| ID / Name | 模型 id、`meta.name` | 显示名与调用 id |
| Description | `meta.description` | 模型卡片说明 |
| System Prompt | `meta.system` | 该模型强制附加的系统提示词 |
| Categories / Tags | `meta.categories` | 分组展示 |
| Knowledge 附件 | `meta.knowledge` | 挂载知识库/文件/笔记 → 触发第 1 节 `elif model_knowledge` 分支（只注入 4 个检索工具） |
| Tools / Actions / Filters 绑定 | `meta.tool_ids`、`meta.action_ids`、`meta.filter_ids`、`default_filter_ids` | 该模型固定携带的工具与钩子 |
| Skills 绑定 | `meta.skill_ids` | 默认技能 |
| MCP 服务器 | `meta.mcp_ids` | 绑定的 Tool Server 连接 |
| 参数（Advanced） | `meta.params` | temperature、top_p、num_ctx、seed、keep_alive、function_calling 等按模型固化 |
| TTS 语音 | `meta.tts` | 该模型专属朗读音色 |

### 7.2 Capabilities（[Capabilities.svelte](file:///workspace/src/lib/components/workspace/Models/Capabilities.svelte)）

控制"这个模型能不能做某事"，后端以 `meta.capabilities.<key>` 读取，**未设置默认 true**：

| key | 作用 |
|---|---|
| `vision` | 收图；关闭则上传图片被拒 |
| `audio` | 语音输入 |
| `citation` | 显示 RAG 引用角标 |
| `file_upload` | 允许上传文件 |
| `file_context` | 文件内容直接塞上下文（true 时不注入 files 工具，false 时模型用工具读文件） |
| `web_search` | 允许联网（决定 `search_web` 工具注入） |
| `image_generation` | 允许生图（`generate_image`） |
| `code_interpreter` | 允许执行代码（`execute_code`） |
| `terminal` | 允许终端工具 |
| `usage` | 上报用量 |
| `status_updates` | 显示状态更新事件 |
| `memory` | 允许记忆工具 |
| `builtin_tools` | **总开关：false 时第 2 节所有内置工具一律不注入** |

### 7.3 Builtin Tools（[BuiltinTools.svelte](file:///workspace/src/lib/components/workspace/Models/BuiltinTools.svelte)）

15 个分类逐项开关，写入 `meta.builtinTools.<category>`，**缺省=开**。分类与注入工具的映射见第 2 节表格。**要停掉知识库工具打印，就在这里取消 Knowledge Base**（单模型），或到 Admin → Models → Model Defaults 取消（全局）。

---

## 8. 用户设置弹窗逐页详解

入口：聊天界面左下角头像 → **Settings**。tab 集合（[SettingsModal.svelte](file:///workspace/src/lib/components/chat/SettingsModal.svelte#L103-L117)）：General、Interface、Notifications、Shortcuts、Connections、Tools、Personalization、Audio、Data Controls、Usage、Archived Chats、Account、About——部分 tab 受 `settings.*` 权限隐藏。

### 8.1 General

| UI 标签 | 存储键 | 类型/选项 | 说明 |
|---|---|---|---|
| System Prompt | `settings.system` | 文本域 | 全局个人系统提示词（支持 `{{USER_NAME}}` 等变量） |
| Advanced Parameters（Show/Hide 展开，[AdvancedParams.svelte](file:///workspace/src/lib/components/chat/Settings/Advanced/AdvancedParams.svelte)） | `settings.params.*` | — | 下列全部 |
| Stream Response | `params.stream_response` | 开关 | 流式输出 |
| Stream Delta Chunk Size | `params.stream_delta_chunk_size` | 数字 | 流式分块大小 |
| **Function Calling** | `params.function_calling` | Default / Native / Legacy | **Default=跟随模型/全局；Native=原生 tools 协议（内置工具在此模式下注入）；Legacy=传统 prompt 注入，停用第 2 节全部内置工具注入** |
| Reasoning Tags | `params.reasoning_tags` | 文本 | 思考内容标签名（think/reasoning 解析） |
| Reasoning Effort | `params.reasoning_effort` | 下拉 | 推理强度（模型支持时） |
| Think | `params.think` | On/Off/Custom | Ollama 思考模式 |
| Seed | `params.seed` | 数字 | 随机种子 |
| Temperature / Top P / Top K / Min P / Repetition Penalty | 同名 `params.*` | 数字 | 采样参数 |
| Max Tokens | `params.max_tokens` | 数字 | 输出上限 |
| Logit Bias | `params.logit_bias` | JSON | token 偏置 |
| Stop | `params.stop` | 逗号列表 | 停止词 |
| Format | `params.format` | JSON/Schema | 强制结构化输出 |
| Num Keep / Num_ctx / Keep Alive | `params.num_keep` 等 | 数字 | Ollama 上下文与驻留 |
| use_mmap / use_mlock | 同名 | 开关 | Ollama 内存策略 |
| Request Mode | `settings.request_mode` | Direct/Proxy | 直连或代理上游 |
| Connection Verification | `settings.connection_verification` | 开关 | 校验后端连通性 |

### 8.2 Interface

| UI 标签 | 存储键 | 说明 |
|---|---|---|
| Theme / 深浅色 | `ui.theme`、`ui.darkMode` | 主题与配色 |
| Language | `ui.language` | 界面语言 |
| Font Size / Document Font / Monospace Font | `ui.fontSize` 等 | 字体 |
| High Contrast / System Colors / Custom CSS | `ui.highContrast` 等 | 视觉 |
| Enable Sidebar / Scroll To Bottom / Show Username Initials / Chat Bubble / Sticky User Info | `ui.*` | 布局行为 |
| Show Embeds / Show Code Download Button / Code Block Line Numbers | `ui.*` | 消息渲染 |
| Auto Title Generation / Follow-up Prompts / Chat Tags / Auto Complete | `ui.*`（受管理员 task 开关约束） | 个人侧关闭自动任务 |
| Auto Copy / Auto Scroll To Bottom / Insert Follow-up Prompt | `ui.*` | 交互习惯 |
| Haptic Feedback / Enable User Location / Copy Rendered/Plain Markdown | `ui.*` | 杂项 |
| Expand Details By Default / Render Mermaid / Preview Markdown | `ui.*` | 渲染 |
| Prompt Suggestions | `ui.*` | 欢迎页建议 |
| Archived Chats | 独立 tab | 归档会话恢复/删除 |

### 8.3 Personalization

- **Memory**（[Personalization.svelte](file:///workspace/src/lib/components/chat/Settings/Personalization.svelte)）：Enable Memory 开关（`settings.memory`）、记忆条目列表（搜索/添加/删除，存于用户记忆库；受 `memories.enable` 与 `memories.user_char_limit` 全局约束）。
- Profile 字段（姓名、简介等）供系统提示词变量引用。

### 8.4 Audio / Connections / Tools / Integrations

| 页面 | 项 | 说明 |
|---|---|---|
| Audio | Voice Input（STT 引擎选择）、Voice Output（TTS 模型/音色） | 受管理员 Audio 配置约束 |
| Connections | 用户自建 OpenAI/Ollama Base URL + Key | 需管理员允许 Direct Connections |
| Tools / Functions | 添加/导入个人工具与函数、启用开关 | 与 Workspace 数据同源 |
| Integrations | 个人 MCP/外部服务凭据 | 视版本展示 |

### 8.5 Account

- Profile：头像、Name、Bio、Gender、Date of Birth。
- **User Variables**：键值对，供 `{{VAR}}` 注入提示词。
- JWT Token：查看/复制当前令牌（调试 API 用）。
- **API Keys**：创建/命名/复制/删除（受 `auth.enable_api_keys` 与端点限制约束）。
- Password：本地账号改密；Sign Out。

### 8.6 Data Controls

聊天导入（JSON 文件合并）、导出（单条/全部）、Shared Chats 管理（取消分享）、Archive All Chats、Delete All Chats、Files 管理（删除上传文件释放向量库空间）。

### 8.7 Notifications / Shortcuts / Usage / About

| 页面 | 项 |
|---|---|
| Notifications | 浏览器通知开关、声音开关、Webhook 目标管理（需 `ui.enable_user_webhooks`） |
| Shortcuts | Enable Keyboard Shortcuts 总开关 + 快捷键列表 |
| Usage | 个人用量统计（消息数、token 估算） |
| About | 版本号、许可、更新入口 |

---

## 9. 聊天界面控件速查

输入框上方/模型选择器内的开关，全部写入该聊天 `params`/`features`，且受第 5 节权限约束：

| 控件 | 对应参数 | 依赖的管理开关 |
|---|---|---|
| Web Search | `features.web_search` | `web.search.enable` |
| Thinking / Reasoning | `params.think` | 模型能力 |
| Citations | `params.citations` | `rag.citation` |
| Code Interpreter | `features.code_interpreter` | `code_interpreter.enable` |
| Image Generation | `features.image_generation` | `image_generation.enable` |
| Memory | `features.memory` | `memories.enable` |
| Knowledge（附件） | 消息级 KB 选择 | `chat.knowledge` 权限 |
| MCP 选择 | `params.mcp_ids` | Tool Server 连接 + `chat.mcp` 权限 |
| Skills `@` 提及 | 消息级 skill_ids | Skills 权限 |
| Advanced Params 面板 | 同 8.1（含 Function Calling 切换） | — |

---

## 10. 常用环境变量速查

首次启动写入 Config 表，之后以管理后台为准（部分仍强制生效）：

| 变量 | 默认 | 说明 |
|---|---|---|
| `WEBUI_AUTH` | True | 关闭=免登录单用户模式 |
| `ENABLE_SIGNUP` | True | 注册开关（对应 `ui.enable_signup`） |
| `DEFAULT_USER_ROLE` | pending | 新用户角色 |
| `WEBUI_BASE_URL` / `WEBUI_URL` | — | 站点地址 |
| `OPENAI_API_BASE_URL` / `OPENAI_API_KEY` | — | 初始上游连接 |
| `OLLAMA_BASE_URL` | http://localhost:11434 | 初始 Ollama |
| `ENABLE_KB_EXEC` | **False** | 知识库沙箱执行工具（见 1.3） |
| `RAG_...` 系列 | 内置 | 初始 RAG 参数 |
| `WEBUI_SECRET_KEY` | — | JWT 签名密钥，多实例必须一致 |
| `DATABASE_URL` | SQLite | 外部 Postgres |
| `VECTOR_DB` / `QDRANT_*` / `CHROMA_*` / `PGVECTOR_*` | sqlite-vec | 向量库选择 |
| `ENABLE_...` 各功能 | 见各页 | 对应管理页开关的初始值 |

---

## 11. FAQ

**Q1：没配 Skill/MCP，模型为什么"知道"知识库？**
见第 1 节。内置工具默认全开，工具 schema 随每次请求注入，与 Skill/MCP 无关。

**Q2：只想关知识库工具，别的一律不动？**
Admin → Models → Model Defaults → Builtin Tools 取消 *Knowledge Base*（全局），或逐个模型编辑取消。不要动 Documents/RAG 页——那里管不到它。

**Q3：Function Calling 切 Legacy 有什么副作用？**
不再注入任何内置工具；自定义 Tools 改走提示词模板模拟调用，支持原生 tools 的模型效果会下降。

**Q4：界面上打印工具调用记录很吵？**
工具调用折叠面板属 UI 展示；关闭对应工具注入（Q2/Q3）后自然消失。也可用 Filter Function 在响应前过滤 `__event__` 中的 tool 事件（进阶）。

**Q5：模型没挂知识库时 `search_knowledge_files` 查的是什么范围？**
用户有权限的全部知识库/文件/笔记（else 分支注入的是库级浏览工具集）。若用户没有任何知识库，调用只会返回空结果——但调用本身仍会发生。

**Q6：改了 Embedding 模型后旧知识库检索失效？**
需要重建向量索引（知识库页重新处理或删除重建），Documents 页的 embedding 配置只对之后入库的文件生效。
