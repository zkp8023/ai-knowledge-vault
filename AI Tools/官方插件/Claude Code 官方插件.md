# Claude Code 官方插件清单

来源：Anthropic 官方 `claude-plugins-official` marketplace、Claude Code 插件安装文档和 Claude 插件官网。当前清单共 222 个插件，下面按当前官方分类拆成多张表。

官网链接：[Claude 插件官网](https://claude.com/plugins)；[Claude Code 插件安装文档](https://code.claude.com/docs/en/discover-plugins)；[官方 marketplace 仓库](https://github.com/anthropics/claude-plugins-official)。

查询日期：2026-06-09。

使用方式：在 Claude Code 中输入 `/plugin`，进入 `Discover` 查看官方 marketplace；安装格式是 `/plugin install <plugin-name>@claude-plugins-official`。如果找不到插件，先运行 `/plugin marketplace update claude-plugins-official` 刷新清单，再用 `/reload-plugins` 重新加载。

安全边界：Claude Code 插件可能加入 `skills`、`agents`、`hooks`、`MCP servers` 或 `LSP servers`，属于高信任组件。安装前要看插件详情中的 `Will install`，只安装你信任的来源。

说明：本版把官方英文描述改成中文说明，并把“官方描述”和“怎么用”拆成两段；产品名、API、SDK、MCP、LSP 等必要术语保留英文。

## 本次更新

- [AlloyDB Omni](#plugin-claude-alloydb-omni)：新增官方 Database 插件。用于创建、连接和查询本地或自托管的 AlloyDB Omni 数据库；安装方式是 `/plugin install alloydb-omni@claude-plugins-official`，适合 PostgreSQL 兼容数据库开发、数据检查和查询调试。
- [BigQuery Data Analytics](#plugin-claude-bigquery-data-analytics)：新增官方 Database 插件。用于连接 BigQuery 数据集、运行查询并生成数据洞察；安装方式是 `/plugin install bigquery-data-analytics@claude-plugins-official`，适合数据分析、报表排查和指标探索。
- [Cloud SQL MySQL](#plugin-claude-cloud-sql-mysql)：新增官方 Database 插件。用于连接和操作 Cloud SQL for MySQL 数据库；安装方式是 `/plugin install cloud-sql-mysql@claude-plugins-official`，适合 MySQL 兼容应用的数据查询和问题定位。
- [Cloud SQL SQL Server](#plugin-claude-cloud-sql-sqlserver)：新增官方 Database 插件。用于连接 Cloud SQL for SQL Server；安装方式是 `/plugin install cloud-sql-sqlserver@claude-plugins-official`，适合 SQL Server 迁移、查询和云数据库排查。
- [Dataproc](#plugin-claude-dataproc)：新增官方 Database 插件。用于管理 Dataproc 集群和作业；安装方式是 `/plugin install dataproc@claude-plugins-official`，适合 Spark、Hadoop 和批处理任务运维。
- [Firestore Native](#plugin-claude-firestore-native)：新增官方 Database 插件。用于连接 Firestore 数据库、集合和文档；安装方式是 `/plugin install firestore-native@claude-plugins-official`，适合 Firebase 或 Google Cloud 应用的数据检查。
- [Knowledge Catalog](#plugin-claude-knowledge-catalog)：新增官方 Database 插件。用于发现、管理、监控和治理数据及 AI artifact；安装方式是 `/plugin install knowledge-catalog@claude-plugins-official`，适合数据目录、治理和资产盘点。
- [Looker](#plugin-claude-looker)：新增官方 Database 插件。用于连接 Looker 并通过 LookML 操作数据；安装方式是 `/plugin install looker@claude-plugins-official`，适合 BI 建模、语义层排查和指标解释。
- [OracleDB](#plugin-claude-oracledb)：新增官方 Database 插件。用于连接、查询和操作 Oracle Database；安装方式是 `/plugin install oracledb@claude-plugins-official`，适合 Oracle 数据库查询、迁移评估和应用排障。
- [Spanner](#plugin-claude-spanner)：新增官方 Database 插件。用于用自然语言连接和操作 Spanner 数据；安装方式是 `/plugin install spanner@claude-plugins-official`，适合分布式关系数据库查询和架构排查。

## 2026-05-29 插件加载规则补充

来源：Claude Code `2.1.157` 官方 changelog。

- `.claude/skills` 目录中的插件会自动加载，不再必须依赖 marketplace。适合把团队内部 skills、agents、hooks、MCP 或 LSP 组件随项目分发。
- 新增 `claude plugin init <name>`，可以在 `.claude/skills` 中脚手架创建插件，减少手工创建 `plugin.json` 和目录结构时的出错概率。
- `/plugin` 参数补全现在覆盖子命令、已安装插件和已知 marketplace 插件，适合在官方插件清单较长时快速定位。
- 插件仍是高信任组件。即使来自项目目录，也要先审查能安装什么、会启用哪些 hooks / MCP / agents，以及是否会触发写入、网络或凭据访问。


## Productivity（效率协作）

这一类主要连接项目管理、办公协作、销售、会议、邮件、知识库和业务系统。适合查记录、总结上下文、整理待办、准备回复或在确认后更新业务对象。

| 插件名 | 显示名称 | 能做什么 / 怎么用 |
| --- | --- | --- |
| `airtable` | Airtable | <br>官方描述：Airtable 是您的代理的数据库和运营层 - 无论是运行产品、营销、销售、运营、人力资源还是自定义业务应用程序。它将结构化数据与人类和代理共享的多人视觉界面（网格、看板、日历、图库、时间线）相结合，再加上与 Jira、Salesforce、Zendesk、Google Drive、Databricks 以及堆栈的其余部分的同步集成，所有这些都由企业治理提供支持。该插件使 Claude 能够流利地使用 Airtable：创建基础和模式、处理记录以及共享 UI 以进行协作。捆绑官方 Airtable MCP 服务器。<br><br>怎么用：先用 /plugin install airtable@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `apollo` | Apollo | <br>官方描述：使用 Apollo.io 进行勘探、丰富销售线索、加载外展序列和查询销售分析 — 适用于 Claude Code 和 Cowork 的一键式 MCP 服务器集成。 Claude Code 的<br><br>怎么用：先用 /plugin install apollo@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `asana` | Asana | <br>官方描述：Asana 项目管理集成。创建和管理任务、搜索项目、更新分配、跟踪进度并将您的开发工作流程与 Asana 的工作管理平台集成。<br><br>怎么用：先用 /plugin install asana@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `atlassian` | Atlassian | <br>官方描述：连接到 Atlassian 产品，包括 Jira 和 Confluence。搜索和创建问题、访问文档、管理冲刺并将您的开发工作流程与 Atlassian 的协作工具集成。<br><br>怎么用：先用 /plugin install atlassian@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `box` | Box | <br>官方描述：直接从 Claude Code 处理您的 Box 内容 — 搜索文件、组织文件夹、与您的团队协作以及使用 Box AI 来回答问题、总结文档和提取数据，而无需离开您的工作流程。<br><br>怎么用：先用 /plugin install box@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `carta-cap-table` | Carta Cap Table | <br>官方描述：Carta Cap Table 插件 — 用于查询上限表、拨款、SAFE、409A 估值、瀑布情景等的技能和挂钩<br><br>怎么用：先用 /plugin install carta-cap-table@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `carta-crm` | Carta Crm | <br>官方描述：对话式管理 Carta CRM — 通过 Carta CRM 搜索、添加、更新和丰富投资者、公司、联系人、交易、注释和筹款MCP 服务器。<br><br>怎么用：先用 /plugin install carta-crm@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `carta-investors` | Carta Investors | <br>官方描述：Carta Investors 插件 — 通过 Carta MCP 服务器查询投资者数据、绩效基准、监管报告、年度股东大会甲板生成、品牌提取等的技能。<br><br>怎么用：先用 /plugin install carta-investors@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `circleback` | Circleback | <br>官方描述：Circleback 对话上下文集成。搜索和访问会议、电子邮件、日历活动等。<br><br>怎么用：先用 /plugin install circleback@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `claude-code-setup` | Claude Code Setup | <br>官方描述：分析代码库并推荐定制的 Claude 代码自动化，例如挂钩、技能、MCP 服务器和子代理。<br><br>怎么用：先用 /plugin install claude-code-setup@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `claude-md-management` | Claude Md Management | <br>官方描述：维护和改进 CLAUDE.md 文件的工具 - 审核质量、捕获会话学习内容并保持项目内存最新。<br><br>怎么用：先用 /plugin install claude-md-management@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `code-review` | Code Review | <br>官方描述：使用多个具有基于置信度的评分的专业代理对拉取请求进行自动代码审查，以过滤误报<br><br>怎么用：先用 /plugin install code-review@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `code-simplifier` | Code Simplifier | <br>官方描述：代理可简化和细化代码，以实现清晰度、一致性和可维护性，同时保留功能。重点关注最近修改的代码。<br><br>怎么用：先用 /plugin install code-simplifier@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `coderabbit` | Coderabbit | <br>官方描述：您的代码审查合作伙伴。 CodeRabbit 使用专门的 AI 架构和 40 多个集成静态分析器提供外部验证，提供捕获错误、安全漏洞、逻辑错误和边缘情况的不同视角。通过 AST 解析和代码图关系进行上下文感知分析。自动将 CLAUDE.md 和项目编码指南纳入评论中。在编写或修改代码之后、提交之前、实现复杂或安全敏感逻辑时，或者当第二意见会增加对更改的信心时，非常有用。返回具体的结果以及可以立即应用的建议修复。免费使用。<br><br>怎么用：先用 /plugin install coderabbit@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `commit-commands` | Commit Commands | <br>官方描述：git 提交工作流程的命令，包括提交、推送和 PR 创建<br><br>怎么用：先用 /plugin install commit-commands@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `cwc-makers` | Cwc Makers | <br>官方描述：使用一个 /maker-setup 命令装载 Code-with-Claude Makers Cardputer — 克隆 build-with-claude 存储库、刷新 UIFlow 固件并安装 Claude Buddy 应用程序包。<br><br>怎么用：先用 /plugin install cwc-makers@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `desktop-commander` | Desktop Commander | <br>官方描述：MCP 服务器，用于跨文本、代码、PDF、DOCX、Excel、图像和结构化数据的终端命令、流程管理和文件操作。<br><br>怎么用：先用 /plugin install desktop-commander@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `discord` | Discord | <br>官方描述：带有内置访问控制的Discord消息传递桥。通过 /discord:access 管理配对、白名单和策略。<br><br>怎么用：先用 /plugin install discord@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `exa` | Exa | <br>官方描述：Exa AI Web 搜索、深度研究和内容提取。提供用于综合网络搜索、人员发现、公司研究、学术论文等的 MCP 工具和研究技能。<br><br>怎么用：先用 /plugin install exa@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `github` | GitHub | <br>官方描述：用于存储库管理的官方 GitHub MCP 服务器。创建问题、管理拉取请求、审查代码、搜索存储库，并直接从 Claude Code 与 GitHub 的完整 API 进行交互。<br><br>怎么用：先用 /plugin install github@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `gitlab` | GitLab | <br>官方描述：GitLab DevOps 平台集成。管理存储库、合并请求、CI/CD 管道、问题和 wiki。完全访问 GitLab 的综合 DevOps 生命周期工具。<br><br>怎么用：先用 /plugin install gitlab@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `hookify` | Hookify | <br>官方描述：通过分析对话模式或显式指令，轻松创建自定义挂钩以防止不良行为。通过简单的 Markdown 文件定义规则。<br><br>怎么用：先用 /plugin install hookify@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `hunter` | Hunter | <br>官方描述：直接在 Claude 中查找并验证专业电子邮件地址、按域搜索联系人并丰富公司数据。<br><br>怎么用：先用 /plugin install hunter@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `imessage` | Imessage | <br>官方描述：iMessage 消息传递桥，具有内置访问控制。直接读取chat.db，通过AppleScript发送。通过 /imessage:access 管理配对、白名单和策略。<br><br>怎么用：先用 /plugin install imessage@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `intercom` | Intercom | <br>官方描述：Claude Code 对讲集成。搜索对话、分析客户支持模式、查找联系人和公司以及安装 Intercom Messenger。连接您的 Intercom 工作区，从客户数据中获取实时洞察。<br><br>怎么用：先用 /plugin install intercom@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `legalzoom` | Legalzoom | <br>官方描述：律师指导和满足业务和个人需求的法律工具。人工智能驱动的文件审查可以识别关键风险和重要条款，建议何时聘请律师，并在需要专业知识时转至 LegalZoom 网络。<br><br>怎么用：先用 /plugin install legalzoom@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `linear` | Linear | <br>官方描述：线性问题跟踪集成。使用 Linear 的现代问题跟踪器创建问题、管理项目、更新状态、跨工作区搜索以及简化您的软件开发工作流程。<br><br>怎么用：先用 /plugin install linear@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `notion` | Notion | <br>官方描述：Notion 工作区集成。搜索页面、创建和更新文档、管理数据库以及直接从 Claude Code 访问团队的知识库，以实现无缝的文档工作流程。<br><br>怎么用：先用 /plugin install notion@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `pigment` | Pigment | <br>官方描述：通过自然语言分析业务数据并构建自定义 Pigment 模型、指标和板。<br><br>怎么用：先用 /plugin install pigment@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `pr-review-toolkit` | Pr Review Toolkit | <br>官方描述：全面的 PR 审查代理，专门从事评论、测试、错误处理、类型设计、代码质量和代码简化<br><br>怎么用：先用 /plugin install pr-review-toolkit@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `save-to-spotify` | Save To Spotify | <br>官方描述：使用 TTS 旁白、丰富的时间线、封面图像创建精美的音频剧集，并通过“保存到 spotify”CLI 将它们保存到 Spotify。<br><br>怎么用：先用 /plugin install save-to-spotify@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `session-report` | Session Report | <br>官方描述：从本地 ~/.claude/projects 记录生成 Claude Code 会话使用情况的可探索 HTML 报告 - 令牌、缓存效率、子代理、技能和最昂贵的提示。<br><br>怎么用：先用 /plugin install session-report@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `slack` | Slack | <br>官方描述：Slack 工作区集成。在编码时搜索消息、访问频道、阅读主题并与团队的通信保持联系。快速查找相关讨论和背景。<br><br>怎么用：先用 /plugin install slack@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `spotify-ads-api` | Spotify Ads Api | <br>官方描述：使用自然语言管理 Spotify 广告活动。创建营销活动、广告组、广告、提取报告并处理 OAuth——所有这些都通过对话进行。<br><br>怎么用：先用 /plugin install spotify-ads-api@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `telegram` | Telegram | <br>官方描述：具有内置访问控制的 Telegram 消息传递桥。通过 /telegram:access 管理配对、白名单和策略。<br><br>怎么用：先用 /plugin install telegram@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `airwallex` | Airwallex | <br>官方描述：Airwallex CLI 插件，提供支付、账单、发票、收款人创建、卡片配置和现金流管理相关 skills。<br><br>怎么用：先用 /plugin install airwallex@claude-plugins-official 安装，再告诉 Claude Code 需要查询或处理的账户、付款、账单、发票、卡片或现金流对象。涉及创建收款人、付款、开票或改财务配置前，必须先让它列出计划动作并逐项确认。<br> |
| `lusha` | Lusha | <br>官方描述：Lusha 销售情报插件，用于查找和丰富潜在客户、联系人、公司资料以及销售线索。<br><br>怎么用：先用 /plugin install lusha@claude-plugins-official 安装，再说明目标公司、行业、职位、地区或潜在客户筛选条件。适合销售线索开发和 CRM 补全；限制是结果受 Lusha 账户权限、数据覆盖和隐私合规边界影响，外联前要人工复核。<br> |
| `vibe-prospecting` | Vibe Prospecting | <br>官方描述：Vibe Prospecting 将 Claude 连接到实时 B2B 公司和联系人数据，以便用户可以大规模搜索、匹配、丰富、过滤和导出潜在客户。它将自然语言请求转化为结构化的 GTM 工作流程，用于 Claude Cowork 和 Claude Code 内的潜在客户开发、CRM 丰富、公司研究、高管发现和多步骤勘探自动化。<br><br>怎么用：先用 /plugin install vibe-prospecting@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `windsor-ai` | Windsor Ai | <br>官方描述：通过 Windsor.ai 将 Claude Code 连接到 325 多个业务数据源。直接从您的终端查询来自 Google Ads、Meta、HubSpot、Salesforce、Shopify、Stripe 等数百个数据的营销、销售、CRM、电子商务、财务和分析数据。<br><br>怎么用：先用 /plugin install windsor-ai@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `youdotcom-agent-skills` | Youdotcom Agent Skills | <br>官方描述：You.com 代理的网络搜索、引用研究和内容提取技能。 Vercel AI SDK、Claude Agent SDK、OpenAI Agents SDK、crewAI、LangChain、Microsoft Teams.ai、直接 REST API 和 bash CLI 的引导集成。<br><br>怎么用：先用 /plugin install youdotcom-agent-skills@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `zapier` | Zapier | <br>官方描述：将 8,000 多个应用程序连接到您的 AI 工作流程。直接从您的客户端发现、启用和执行 Zapier 操作。<br><br>怎么用：先用 /plugin install zapier@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `zoominfo` | ZoomInfo | <br>官方描述：搜索公司和联系人、丰富潜在客户、查找相似者并获得人工智能排名的联系人推荐。预构建的技能将多个 ZoomInfo 工具链接到完整的 B2B 销售工作流程中。<br><br>怎么用：先用 /plugin install zoominfo@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |

## Development（开发）

这一类主要增强开发工作流，包括框架/SDK 指南、语言服务、MCP、云服务开发、API 集成和工程改造。适合让 Claude Code 在真实项目里读代码、补实现、查官方用法和排障。

| 插件名 | 显示名称 | 能做什么 / 怎么用 |
| --- | --- | --- |
| `agent-sdk-dev` | Agent Sdk Dev | <br>官方描述：用于与 Claude Agent SDK 配合使用的开发套件<br><br>怎么用：先用 /plugin install agent-sdk-dev@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `agentforce-adlc` | Agentforce Adlc | <br>官方描述：Agentforce 代理开发生命周期 — 创作、发现、构建、部署、测试和优化 .agent 文件<br><br>怎么用：先用 /plugin install agentforce-adlc@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `apollo-skills` | Apollo Skills | <br>官方描述：Apollo GraphQL 代理技能 — Apollo 客户端、服务器、联合、连接器、路由器、Rover CLI、iOS、Kotlin 和 Apollo MCP 服务器。涵盖架构设计、查询优化和 GraphQL 最佳实践。<br><br>怎么用：先用 /plugin install apollo-skills@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `appwrite` | Appwrite | <br>官方描述：Claude Code 的 Appwrite 工具，包括 SDK 技能、Appwrite MCP 服务器和部署命令。<br><br>怎么用：先用 /plugin install appwrite@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `astronomer-data-agents` | Astronomer Data Agents | <br>官方描述：Apache Airflow 和 Astronomer 的数据工程。使用最佳实践编写 DAG、调试管道故障、跟踪数据沿袭、配置文件表、将 Airflow 2 迁移到 3 以及管理本地和云部署。<br><br>怎么用：先用 /plugin install astronomer-data-agents@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `atomic-agents` | Atomic Agents | <br>官方描述：使用原子代理框架构建人工智能代理的综合开发工作流程。包括用于模式设计、架构规划、代码审查和工具开发的专门代理。具有指导工作流程、渐进式披露技能和最佳实践验证。<br><br>怎么用：先用 /plugin install atomic-agents@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `aws-agents` | Aws Agents | <br>官方描述：在 AWS 上构建、部署和运行 AI 代理。使用 Amazon Bedrock AgentCore 搭建脚手架代理、连接工具、内存、策略、评估、调试和生产强化的技能。<br><br>怎么用：先用 /plugin install aws-agents@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `aws-amplify` | Aws Amplify | <br>官方描述：使用 AWS Amplify Gen 2 使用身份验证、数据模型、存储、GraphQL API 和 Lambda 函数的引导工作流程构建全栈应用程序。<br><br>怎么用：先用 /plugin install aws-amplify@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `aws-core` | Aws Core | <br>官方描述：在 AWS 上构建、部署和运行应用程序。编写基础设施即代码、使用核心服务和完成常见任务的技能。<br><br>怎么用：先用 /plugin install aws-core@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `aws-data-analytics` | Aws Data Analytics | <br>官方描述：使用 S3 Tables、AWS Glue 和 Athena 的数据湖、分析和 ETL 工作流程。<br><br>怎么用：先用 /plugin install aws-data-analytics@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `aws-dev-toolkit` | Aws Dev Toolkit | <br>官方描述：AWS 开发工具包 — 34 项技能、11 个代理和 3 个 MCP 服务器，用于在 AWS 上构建、迁移和执行架构审查。<br><br>怎么用：先用 /plugin install aws-dev-toolkit@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `aws-serverless` | Aws Serverless | <br>官方描述：使用 AWS 无服务器服务设计、构建、部署、测试和调试无服务器应用程序。<br><br>怎么用：先用 /plugin install aws-serverless@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `aws-startup-advisor` | Aws Startup Advisor | <br>官方描述：面向在 AWS 上构建产品的创业团队，包含 AWS Activate 知识库、提示库、可安装 agents 和交互式架构发现工作流。<br><br>怎么用：先用 /plugin install aws-startup-advisor@claude-plugins-official 安装，再告诉 Claude Code 创业项目阶段、目标架构、AWS 服务偏好和约束。适合做 AWS 初始架构、credits / programs 资料查询、启动阶段方案梳理。注意：建议依赖 AWS 官方资料和你的项目上下文，真实部署、成本承诺或账号操作前要人工确认。<br> |
| `migration-to-aws` | Migration To Aws | <br>官方描述：规划从 Google Cloud Platform 以及 OpenAI / Gemini AI 工作负载迁移到 AWS，支持分析 IaC、应用代码和 GCP billing 数据，并生成 AWS 架构、成本估算和迁移产物。<br><br>怎么用：先用 /plugin install migration-to-aws@claude-plugins-official 安装，再提供 IaC 文件、应用代码、账单导出或迁移目标。适合做 GCP 到 AWS 迁移评估、AI provider 到 Amazon Bedrock 的映射和迁移工件生成。注意：官方说明强调处理在本地环境中进行，但输入材料仍可能包含敏感架构和账单信息，执行迁移或修改云资源前要先确认。<br> |
| `sagemaker-ai` | SageMaker AI | <br>官方描述：把 Amazon SageMaker AI 的模型构建、训练和部署经验带入编码助手。<br><br>怎么用：先用 /plugin install sagemaker-ai@claude-plugins-official 安装，再说明模型类型、训练数据、部署目标或 SageMaker 任务。适合规划训练流程、排查部署、整理 SageMaker 项目代码和 AI/ML 工程实践。注意：云资源创建、训练作业和部署可能产生费用，运行前要确认账号、区域、权限和预算。<br> |
| `base44` | Base44 | <br>官方描述：使用 CLI 项目管理和 JavaScript/TypeScript SDK 开发技能构建和部署 Base44 全栈应用程序<br><br>怎么用：先用 /plugin install base44@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `buildkite` | Buildkite | <br>官方描述：官方 Buildkite 技能Claude Code、Cursor 和其他 AI 编码代理 — 管道、迁移、预检、代理运行时、CLI 和 API<br><br>怎么用：先用 /plugin install buildkite@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `cds-mcp` | Cds Mcp | <br>官方描述：AI 辅助 SAP Cloud 应用程序编程模型 (CAP) 项目的开发。搜索 CDS 模型和 CAP 文档。<br><br>怎么用：先用 /plugin install cds-mcp@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `chrome-devtools-mcp` | Chrome Devtools Mcp | <br>官方描述：通过编码代理控制和检查实时 Chrome 浏览器。记录性能跟踪、分析网络请求、使用源映射堆栈跟踪检查控制台消息，并使用 Puppeteer 自动执行浏览器操作。<br><br>怎么用：先用 /plugin install chrome-devtools-mcp@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `circle-skills` | Circle Skills | <br>官方描述：更快地发布稳定币应用程序。 USDC 支付、跨链转账、钱包和智能合约的最佳实践技能，以及用于实时 SDK 和文档指导的 Circle 的 MCP 服务器。<br><br>怎么用：先用 /plugin install circle-skills@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `clangd-lsp` | clangd LSP | <br>官方描述：用于代码智能的 C/C++ 语言服务器 (clangd)<br><br>怎么用：先用 /plugin install clangd-lsp@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `code-modernization` | Code Modernization | <br>官方描述：通过结构化评估/映射/提取规则/重新构想/转换/强化工作流程和专家审查代理，对遗留代码库（COBOL、遗留 Java/C++、整体式 Web 应用程序）进行现代化改造<br><br>怎么用：先用 /plugin install code-modernization@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `codspeed` | Codspeed | <br>官方描述：CodSpeed 是一款一体化性能测试工具包。深入研究基准测试结果、火焰图和性能比较 — 为 Claude 提供精细的分析上下文，以查明瓶颈并通过 CodSpeed MCP 服务器自动迭代性能。<br><br>怎么用：先用 /plugin install codspeed@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `context7` | Context7 | <br>官方描述：Upstash Context7 MCP 服务器用于最新文档查找。将特定于版本的文档和代码示例直接从源存储库提取到您的 LLM 上下文中。<br><br>怎么用：先用 /plugin install context7@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `csharp-lsp` | C# LSP | <br>官方描述：用于代码智能的 C# 语言服务器<br><br>怎么用：先用 /plugin install csharp-lsp@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `data` | Data | <br>官方描述：Apache Airflow 和 Astronomer 的数据工程。使用最佳实践编写 DAG、调试管道故障、跟踪数据沿袭、配置文件表、将 Airflow 2 迁移到 3 以及管理本地和云部署。<br><br>怎么用：先用 /plugin install data@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `data-agent-kit-starter-pack` | Data Agent Kit Starter Pack | <br>官方描述：该插件为在 Google Cloud 上工作的数据工程师和数据库从业人员提供了一套专门的技能。它充当专家助理，允许您在首选编码代理中使用自然语言提示来构建复杂的数据管道、使用 dbt 转换数据、编写 Spark 和 BigQuery SQL 笔记本，以及在 GCP 数据生态系统中编排端到端工作流程。<br><br>怎么用：先用 /plugin install data-agent-kit-starter-pack@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `datarobot-agent-skills` | Datarobot Agent Skills | <br>官方描述：AI/ML 工作流程的 DataRobot 技能 — 模型训练、部署、预测、特征工程、监控、可解释性、数据准备、应用程序框架 CI/CD 和外部代理监控。<br><br>怎么用：先用 /plugin install datarobot-agent-skills@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `dominodatalab` | Dominodatalab | <br>官方描述：完整的 Domino 数据实验室平台支持 — 工作区、作业、模型部署、实验跟踪、GenAI 跟踪、Spark/Ray/Dask 以及数据科学团队的应用程序部署<br><br>怎么用：先用 /plugin install dominodatalab@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `expo` | Expo | <br>官方描述：使用 Expo 构建、部署、升级和调试 React Native 应用程序的官方 Expo 技能。涵盖使用 Expo Router、SwiftUI 和 Jetpack Compose 组件进行 UI 开发、Tailwind CSS 设置、API 路由、数据获取、CI/CD 工作流程、App Store 和 Play Store 部署、SDK 升级、DOM 组件和开发客户端分发。<br><br>怎么用：先用 /plugin install expo@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `fakechat` | Fakechat | <br>官方描述：用于测试频道通知流的本地主机网络聊天。没有令牌，没有访问控制，没有第三方服务。<br><br>怎么用：先用 /plugin install fakechat@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `feature-dev` | Feature Dev | <br>官方描述：全面的功能开发工作流程，具有专门的代理，用于代码库探索、架构设计和质量审查<br><br>怎么用：先用 /plugin install feature-dev@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `firecrawl` | Firecrawl | <br>官方描述：由 Firecrawl 提供支持的网络抓取和爬行。将任何网站转变为干净的、可供法学硕士使用的降价或结构化数据。抓取单个页面、爬行整个网站、搜索网络并提取结构化信息。包括用于自主多源数据收集的人工智能代理 - 只需描述您需要的内容，它就会自动查找、导航和提取。 Atlassian Forge 的<br><br>怎么用：先用 /plugin install firecrawl@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `forge-skills` | Forge Skills | <br>官方描述：以 Forge 为中心的技能和 MCP 配置：支架和部署应用程序（锻造创建、模板、开发空间）、为 Rovo Search/Rovo Chat 构建 Teamwork Graph 连接器、预部署审查、系统调试，以及通过 MCP 进行 Forge 文档和 Atlassian Design System 查找。<br><br>怎么用：先用 /plugin install forge-skills@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `frontend-design` | Frontend Design | <br>官方描述：创建具有高设计质量的独特、生产级前端界面。生成富有创意、精美的代码，避免通用人工智能美学。<br><br>怎么用：先用 /plugin install frontend-design@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `gopls-lsp` | gopls LSP | <br>官方描述：用于代码智能和重构的 Go 语言服务器<br><br>怎么用：先用 /plugin install gopls-lsp@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `greptile` | Greptile | <br>官方描述：AI 支持的代码库搜索和理解。使用自然语言查询您的存储库，以查找相关代码、了解依赖关系并获取有关代码库架构的上下文答案。<br><br>怎么用：先用 /plugin install greptile@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `huggingface-skills` | Huggingface Skills | <br>官方描述：构建、训练、评估和使用开源人工智能模型、数据集和空间。<br><br>怎么用：先用 /plugin install huggingface-skills@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `jdtls-lsp` | JDTLS LSP | <br>官方描述：用于代码智能的 Java 语言服务器 (Eclipse JDT.LS)<br><br>怎么用：先用 /plugin install jdtls-lsp@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `kotlin-lsp` | Kotlin LSP | <br>官方描述：用于代码智能的 Kotlin 语言服务器<br><br>怎么用：先用 /plugin install kotlin-lsp@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `laravel-boost` | Laravel Boost | <br>官方描述：Laravel 开发工具包 MCP 服务器。为 Laravel 应用程序提供智能帮助，包括 Artisan 命令、Eloquent 查询、路由、迁移和特定于框架的代码生成。<br><br>怎么用：先用 /plugin install laravel-boost@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `liquid-lsp` | Liquid Lsp | <br>官方描述：通过 Shopify CLI 主题语言服务器进行 Shopify Liquid 模板的 LSP 集成。<br><br>怎么用：先用 /plugin install liquid-lsp@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `liquid-skills` | Liquid Skills | <br>官方描述：Liquid 语言基础知识、CSS/JS/HTML 编码标准以及 Shopify 主题的 WCAG 可访问性模式<br><br>怎么用：先用 /plugin install liquid-skills@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `lua-lsp` | Lua LSP | <br>官方描述：用于代码智能的 Lua 语言服务器<br><br>怎么用：先用 /plugin install lua-lsp@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `lumen` | Lumen | <br>官方描述：通过 MCP 进行精确的本地语义代码搜索。使用 Go AST 解析为您的代码库建立索引，嵌入 Ollama 或 LM Studio，并通过 MCP 服务器向 Claude 公开矢量搜索 — 无需云，无需 npm。<br><br>怎么用：先用 /plugin install lumen@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `mcp-apps` | MCP Apps | <br>官方描述：使用 MCP Apps SDK 创建 MCP 应用程序的技能<br><br>怎么用：先用 /plugin install mcp-apps@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `mcp-server-dev` | MCP Server Dev | <br>官方描述：设计和构建与 Claude 无缝协作的 MCP 服务器的技能。指导您完成部署模型（远程 HTTP、MCPB、本地）、工具设计模式、身份验证和交互式 MCP 应用程序。<br><br>怎么用：先用 /plugin install mcp-server-dev@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `mcp-tunnels` | MCP Tunnels | <br>官方描述：通过 Anthropic MCP 隧道将 Claude 连接到专用 MCP 服务器。 /create-docker-mcp-tunnel 命令端到端驱动 Docker Compose 快速入门：证书、代理配置、cloudflared 和可验证的示例服务器。<br><br>怎么用：先用 /plugin install mcp-tunnels@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `mercadopago` | Mercadopago | <br>官方描述：Mercado Pago 全产品集成工具包。一个代理路由到四种编排技能（mp-集成向导、mp-webhooks、mp-test-setup、mp-review），这些技能从官方 Mercado Pago MCP 服务器实时提取每个端点、负载和代码片段。 MCP 必须始终保持连接 — 没有离线模式。<br><br>怎么用：先用 /plugin install mercadopago@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `microsoft-docs` | Microsoft Docs | <br>官方描述：访问 Microsoft 官方文档、API 参考以及 Azure、.NET、Windows 等的代码示例。<br><br>怎么用：先用 /plugin install microsoft-docs@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `mintlify` | Mintlify | <br>官方描述：使用 Mintlify 构建精美的文档站点。将非 Markdown 文件转换为格式正确的 MDX 页面，使用正确的组件使用添加和修改内容，并自动更新文档。<br><br>怎么用：先用 /plugin install mintlify@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `netlify-skills` | Netlify Skills | <br>官方描述：Claude Code 的 Netlify 平台技能 — 函数、边缘函数、blob、数据库、图像 CDN、表单、配置、CLI、框架、缓存、AI 网关和部署。 Oracle 的<br><br>怎么用：先用 /plugin install netlify-skills@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `netsuite-suitecloud` | Netsuite Suitecloud | <br>官方描述：NetSuite 代理技能 — SuiteCloud 开发框架 (SDF) 对象和 UIF 单页应用程序组件的创作指南，以及 NetSuite AI 服务连接器的运行时指南。<br><br>怎么用：先用 /plugin install netsuite-suitecloud@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `oracle-ai-data-platform-workbench-spark-connectors` | Oracle Ai Data Platform Workbench Spark Connectors | <br>官方描述：适用于 Claude Code 的 Oracle AI Data Platform Workbench Spark 连接器。涵盖客户通常需要的每个数据源工作台的 18 种连接器技能：通过钱包/IAM-DB-Token/API-key 实现的 Oracle 自治数据库系列 (ALH/ADW/ATP)、ExaCS、Fusion ERP REST、Fusion BICC、EPM 云规划、Essbase 21c、OCI Streaming (Kafka)、OCI 对象存储、Apache Iceberg，以及外部系统（PostgreSQL、MySQL/HeatWave、SQL Server、Snowflake、Azure ADLS Gen2、AWS） S3、通用 REST、自定义 JDBC、Excel）。在工作台 `tpcds` 集群 (Spark 3.5.0) 上进行实时验证：21 个测试行中有 17 个通过/4 个按原样交付。<br><br>怎么用：先用 /plugin install oracle-ai-data-platform-workbench-spark-connectors@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `outputai` | Outputai | <br>官方描述：用于 Claude Code 的 Output.ai 工作流程开发工具包。添加 5 名专业代理（规划者、构建者、调试者、提示编写者、质量审核者）、40 多种斜线命令技能（涵盖脚手架、调试、评估和凭证管理），以及自动加载输出 SDK 约定的 SessionStart 挂钩，以便 Claude 在第一次提示之前了解框架。<br><br>怎么用：先用 /plugin install outputai@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `nvidia-skills` | Nvidia Skills | <br>官方描述：NVIDIA 加速计算工作流技能，当前从基于 cuOpt Python API 的车辆路径优化、TSP 和取送货问题开始。<br><br>怎么用：先用 /plugin install nvidia-skills@claude-plugins-official 安装，再提供优化问题类型、输入数据结构、约束条件和期望输出。适合做 GPU 加速优化、物流路径规划和 NVIDIA 生态技能试验。注意：实际运行能力依赖本地或远程 Python 环境、NVIDIA 相关依赖和数据规模。<br> |
| `php-lsp` | PHP LSP | <br>官方描述：用于代码智能的 PHP 语言服务器 (Intelephense)<br><br>怎么用：先用 /plugin install php-lsp@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `playground` | Playground | <br>官方描述：创建交互式 HTML 游乐场 — 具有视觉控件、实时预览和带有复制按钮的提示输出的独立单文件资源管理器。包括设计游乐场、数据浏览器、概念图和文档评论的模板。<br><br>怎么用：先用 /plugin install playground@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `plugin-dev` | Plugin Dev | <br>官方描述：用于开发 Claude Code 插件的综合工具包。包括 7 项专业技能，涵盖挂钩、MCP 集成、命令、代理和最佳实践。人工智能辅助插件创建和验证。<br><br>怎么用：先用 /plugin install plugin-dev@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `postman` | Postman | <br>官方描述：Claude Code 的完整 API 生命周期管理。同步集合、生成客户端代码、发现 API、运行测试、创建模拟、发布文档和审核安全性。由 Postman MCP 服务器提供支持。<br><br>怎么用：先用 /plugin install postman@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `pydantic-ai` | Pydantic Ai | <br>官方描述：从一开始就编写准确的 Pydantic AI 代码。代理、工具、结构化输出、流媒体和多代理应用程序的最新模式、决策树和常见问题。<br><br>怎么用：先用 /plugin install pydantic-ai@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `pyright-lsp` | Pyright LSP | <br>官方描述：用于类型检查和代码智能的 Python 语言服务器 (Pyright)<br><br>怎么用：先用 /plugin install pyright-lsp@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `qodo-skills` | Qodo Skills | <br>官方描述：Qodo Skills 提供了一个可重用 AI 代理功能的精选库，可扩展 Claude 的软件开发工作流程功能。每项技能都旨在无缝集成到您的开发流程中，从而支持代码质量检查、自动化测试、安全扫描和合规性验证等任务。技能适用于整个 SDLC（从 IDE 到 CI/CD），确保标准一致并尽早发现问题。<br><br>怎么用：先用 /plugin install qodo-skills@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `qt-development-skills` | Qt Development Skills | <br>官方描述：Qt 软件开发的代理工程技能 — Qt C++/QML 代码审查、QML 编码和 Qt C++/QML 代码文档。<br><br>怎么用：先用 /plugin install qt-development-skills@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `quarkus-agent` | Quarkus Agent | <br>官方描述：MCP 服务器，用于 AI 编码代理创建、管理 Quarkus 应用程序并与之交互。提供用于项目脚手架、开发模式生命周期、扩展技能、Dev MCP 代理和文档搜索的工具。<br><br>怎么用：先用 /plugin install quarkus-agent@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `ralph-loop` | Ralph Loop | <br>官方描述：用于迭代开发的交互式自参考 AI 循环，实施 Ralph Wiggum 技术。克劳德反复执行同一任务，查看其先前的工作，直到完成。<br><br>怎么用：先用 /plugin install ralph-loop@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `rc` | Rc | <br>官方描述：直接从 Claude Code 配置 RevenueCat 项目、应用程序、产品、权利和产品。无需离开开发工作流程即可管理您的应用内购买后端。<br><br>怎么用：先用 /plugin install rc@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `resend` | Resend | <br>官方描述：使用 Resend 发送和接收电子邮件的代理技能 - 电子邮件 API 集成、代理收件箱、CLI、React Email 组件和交付最佳实践。包括重新发送 MCP 服务器。<br><br>怎么用：先用 /plugin install resend@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `revenuecat` | Revenuecat | <br>官方描述：直接从 Claude Code 配置 RevenueCat 项目、应用程序、产品、权利和产品。无需离开开发工作流程即可管理您的应用内购买后端。<br><br>怎么用：先用 /plugin install revenuecat@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `ruby-lsp` | Ruby LSP | <br>官方描述：用于代码智能和分析的 Ruby 语言服务器<br><br>怎么用：先用 /plugin install ruby-lsp@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `rust-analyzer-lsp` | rust-analyzer LSP | <br>官方描述：Rust 语言服务器，用于代码智能和分析<br><br>怎么用：先用 /plugin install rust-analyzer-lsp@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `sanity` | Sanity | <br>官方描述：Sanity 内容平台与 MCP 服务器、代理技能和斜杠命令集成。查询和创作内容、构建和优化 GROQ 查询、设计架构以及设置可视化编辑。<br><br>怎么用：先用 /plugin install sanity@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `sap-cds-mcp` | SAP CDS MCP | <br>官方描述：AI 辅助 SAP Cloud 应用程序编程模型 (CAP) 项目的开发。搜索 CDS 模型和 CAP 文档。<br><br>怎么用：先用 /plugin install sap-cds-mcp@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `sap-fiori-mcp-server` | SAP Fiori MCP Server | <br>官方描述：MCP 服务器，用于 Claude Code 的 SAP Fiori 开发工具。在 AI 协助下构建和修改 SAP Fiori 应用程序。<br><br>怎么用：先用 /plugin install sap-fiori-mcp-server@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `sap-mdk-server` | SAP MDK Server | <br>官方描述：SAP 移动开发套件 (MDK) 的 MCP 服务器。利用 AI 辅助构建和修改 MDK 应用程序 — 模式查找、操作验证、规则编辑和项目脚手架。<br><br>怎么用：先用 /plugin install sap-mdk-server@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `serena` | Serena | <br>官方描述：语义代码分析 MCP 服务器通过语言服务器协议集成提供智能代码理解、重构建议和代码库导航。<br><br>怎么用：先用 /plugin install serena@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `servicenow-sdk` | Servicenow Sdk | <br>官方描述：通过 Claude AI 使用 Fluent SDK 轻松创建、编辑和部署 ServiceNow 应用程序。<br><br>怎么用：先用 /plugin install servicenow-sdk@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `shopify` | Shopify | <br>官方描述：适用于 Claude Code 的 Shopify 开发人员工具 — 搜索 Shopify 文档，生成和验证 GraphQL、Liquid 和 UI 扩展代码<br><br>怎么用：先用 /plugin install shopify@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `shopify-ai-toolkit` | Shopify Ai Toolkit | <br>官方描述：Shopify 的 AI 工具包提供了 18 种在 Shopify 平台上构建的开发技能，涵盖文档搜索、API 模式访问、GraphQL 和 Liquid 代码验证、Hydrogen 店面、Polaris UI 扩展、通过 CLI 进行商店管理以及为开发人员和商家提供的入职指导。<br><br>怎么用：先用 /plugin install shopify-ai-toolkit@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `skill-creator` | Skill Creator | <br>官方描述：创造新技能、提高现有技能并衡量技能绩效。当用户想要从头开始创建技能、更新或优化现有技能、运行评估来测试技能或通过方差分析对技能性能进行基准测试时使用。<br><br>怎么用：先用 /plugin install skill-creator@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `snowflake-cortex-code` | Snowflake Cortex Code | <br>官方描述：自动将 Snowflake 提示从 Claude Code 路由到 Cortex Code 来执行。提供用于代码审查和任务委派的斜线命令，以及路由、运行和设置的技能。<br><br>怎么用：先用 /plugin install snowflake-cortex-code@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `sourcegraph` | Sourcegraph | <br>官方描述：跨代码库的代码搜索和理解。跨存储库搜索、读取和跟踪引用；分析重构影响；通过提交和差异搜索调查事件；运行有针对性的安全扫描。<br><br>怎么用：先用 /plugin install sourcegraph@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `stripe` | Stripe | <br>官方描述：Claude 的 Stripe 开发插件<br><br>怎么用：先用 /plugin install stripe@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `sumup` | Sumup | <br>官方描述：SumUp 跨终端和在线结帐流程的支付集成。使用 SumUp 读卡器构建 Android 和 iOS POS 应用程序，使用服务器 SDK 和结帐小部件进行在线结帐，并通过云 API 远程控制读卡器。<br><br>怎么用：先用 /plugin install sumup@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `superpowers` | Superpowers | <br>官方描述：Superpowers 教授 Claude 头脑风暴、子代理驱动开发以及内置代码审查、系统调试和红/绿 TDD。此外，它还教克劳德如何创作和测试新技能。<br><br>怎么用：先用 /plugin install superpowers@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `swift-lsp` | Swift LSP | <br>官方描述：用于代码智能的 Swift 语言服务器 (SourceKit-LSP)<br><br>怎么用：先用 /plugin install swift-lsp@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `teamcity-cli` | Teamcity Cli | <br>官方描述：使用 teamcity CLI 与 TeamCity CI/CD 交互的代理技能。使 Claude 能够探索构建、查看日志、启动作业、管理队列、代理等。<br><br>怎么用：先用 /plugin install teamcity-cli@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `terraform` | Terraform | <br>官方描述：Terraform MCP 服务器提供与 Terraform 生态系统的无缝集成，为基础设施即代码 (IaC) 开发提供高级自动化和交互功能。<br><br>怎么用：先用 /plugin install terraform@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `togetherai-skills` | Togetherai Skills | <br>官方描述：Together AI 平台的代理技能 — 推理、训练、嵌入、音频、视频、图像、函数调用和基础设施。涵盖无服务器聊天完成、图像/视频生成、微调、批量推理、评估、沙箱、专用端点和 GPU 集群。<br><br>怎么用：先用 /plugin install togetherai-skills@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `twilio-developer-kit` | Twilio Developer Kit | <br>官方描述：Twilio Skills 为 AI 编码代理提供程序知识 — 使用哪些 API、按什么顺序以及要避免什么。涵盖短信、语音、WhatsApp、Verify、SendGrid、Compliance 等 30 多种产品。<br><br>怎么用：先用 /plugin install twilio-developer-kit@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `typescript-lsp` | TypeScript LSP | <br>官方描述：TypeScript/JavaScript 语言服务器，用于增强代码智能<br><br>怎么用：先用 /plugin install typescript-lsp@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `ui5` | UI5 | <br>官方描述：用于编码代理的 SAPUI5 / OpenUI5 插件。创建和验证 UI5 项目、访问 API 文档、运行 UI5 linter、获取 UI5 开发的开发指南和最佳实践。<br><br>怎么用：先用 /plugin install ui5@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `ui5-typescript-conversion` | Ui5 Typescript Conversion | <br>官方描述：用于编码代理的 SAPUI5 / OpenUI5 插件。将基于 JavaScript 的 UI5 项目转换为 TypeScript。<br><br>怎么用：先用 /plugin install ui5-typescript-conversion@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `wix` | Wix | <br>官方描述：构建、管理和部署 Wix 站点和应用程序。使用 Wix 设计系统的仪表板扩展、后端 API、站点小部件和服务插件的 CLI 开发技能，以及用于站点管理的 MCP 服务器。<br><br>怎么用：先用 /plugin install wix@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `zoom-plugin` | Zoom Plugin | <br>官方描述：Claude 插件，用于规划、构建和调试跨 REST API、SDK、Webhook、机器人和 MCP 工作流程的 Zoom 集成。<br><br>怎么用：先用 /plugin install zoom-plugin@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |

## Database（数据库与数据平台）

这一类主要连接数据库、数据仓库、向量库、语义层和数据治理平台。适合查询结构、写 SQL、建模、排查性能、处理迁移或分析数据资产。

| 插件名 | 显示名称 | 能做什么 / 怎么用 |
| --- | --- | --- |
| `alloydb` | Alloydb | <br>官方描述：创建、连接 AlloyDB for PostgreSQL 数据库和数据并与之交互。<br><br>怎么用：先用 /plugin install alloydb@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `alloydb-omni` | <span id="plugin-claude-alloydb-omni"></span>[AlloyDB Omni](https://github.com/gemini-cli-extensions/alloydb-omni) | <br>官方描述：创建、连接 [AlloyDB Omni](https://cloud.google.com/alloydb/omni/docs) 数据库和数据并与之交互。<br><br>怎么用：先用 /plugin install alloydb-omni@claude-plugins-official 安装，再告诉 Claude Code 目标数据库、连接方式、查询或排查目标。适合 PostgreSQL 兼容数据库开发、本地或自托管 AlloyDB Omni 环境检查。注意：数据库连接、写入和结构变更涉及真实数据风险，执行前要确认环境和权限边界。<br> |
| `azure-cosmos-db-assistant` | Azure Cosmos Db Assistant | <br>官方描述：Azure Cosmos DB 专家助理 — 数据建模、查询优化、性能调整和最佳实践。<br><br>怎么用：先用 /plugin install azure-cosmos-db-assistant@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `bigdata-com` | Bigdata Com | <br>官方描述：官方 Bigdata.com 插件，提供由 Bigdata MCP 提供支持的金融研究、分析和情报工具。<br><br>怎么用：先用 /plugin install bigdata-com@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `bigquery-data-analytics` | <span id="plugin-claude-bigquery-data-analytics"></span>[BigQuery Data Analytics](https://github.com/gemini-cli-extensions/bigquery-data-analytics) | <br>官方描述：连接、查询并为 [BigQuery](https://cloud.google.com/bigquery/docs) 数据集和数据生成洞察。<br><br>怎么用：先用 /plugin install bigquery-data-analytics@claude-plugins-official 安装，再提供项目、数据集、表、指标口径或分析问题。适合数据分析、SQL 草拟、报表核对和异常指标排查。注意：查询可能产生成本，生产数据访问要遵守组织权限和隐私规则。<br> |
| `clickhouse` | Clickhouse | <br>官方描述：将 Claude 连接到您的 ClickHouse Cloud 数据库。浏览组织、服务、数据库和表架构。针对您的数据运行只读 SQL 查询并获得即时分析答案。监控服务备份、审查计费成本并检查 ClickPipe 配置 - 所有这些都通过自然对话进行。<br><br>怎么用：先用 /plugin install clickhouse@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `clickhouse-best-practices` | Clickhouse Best Practices | <br>官方描述：ClickHouse 架构设计、查询优化和数据提取的 28 条最佳实践规则 - 按影响优先级<br><br>怎么用：先用 /plugin install clickhouse-best-practices@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `cloud-sql-mysql` | <span id="plugin-claude-cloud-sql-mysql"></span>[Cloud SQL MySQL](https://github.com/gemini-cli-extensions/cloud-sql-mysql) | <br>官方描述：连接 [Cloud SQL for MySQL](https://cloud.google.com/sql/mysql/docs) 数据库和数据并与之交互。<br><br>怎么用：先用 /plugin install cloud-sql-mysql@claude-plugins-official 安装，再提供实例、数据库、表、查询或报错上下文。适合 MySQL 兼容应用的数据查询、迁移检查和线上问题定位。注意：涉及写入、索引、权限或连接配置变更前，要先确认目标实例和回滚方案。<br> |
| `cloud-sql-postgresql` | Cloud Sql Postgresql | <br>官方描述：创建、连接 Cloud SQL for PostgreSQL 数据库和数据并与之交互。<br><br>怎么用：先用 /plugin install cloud-sql-postgresql@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `cloud-sql-sqlserver` | <span id="plugin-claude-cloud-sql-sqlserver"></span>[Cloud SQL SQL Server](https://github.com/gemini-cli-extensions/cloud-sql-sqlserver) | <br>官方描述：连接 [Cloud SQL for SQL Server](https://cloud.google.com/sql/sqlserver/docs) 数据库。<br><br>怎么用：先用 /plugin install cloud-sql-sqlserver@claude-plugins-official 安装，再提供实例、数据库、表、T-SQL 查询或迁移问题。适合 SQL Server 云数据库排查、查询验证和应用兼容性分析。注意：权限、连接字符串和生产数据访问需要按组织安全要求处理。<br> |
| `cockroachdb` | Cockroachdb | <br>官方描述：将 Claude Code 直接连接到您的 CockroachDB 集群以进行数据库实践工作 — 探索模式、编写优化的 SQL、调试查询和管理分布式数据库集群。该插件提供跨两个活动 MCP 后端（自托管 MCP Toolbox 和托管 CockroachDB Cloud MCP 服务器）的 14 个工具、三个专业代理（DBA、开发人员、操作员）、跨 6 个操作域的 32 种技能以及内置安全挂钩。<br><br>怎么用：先用 /plugin install cockroachdb@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `convex` | Convex | <br>官方描述：Claude Code 的官方 Convex 插件，具有捆绑的 Convex 技能、用于代码编写的凸专家子代理、运行时错误监视器以及用于后端开发、模式设计、实时功能、身份验证、文件存储、计划作业和 AI 代理的 MCP 访问。<br><br>怎么用：先用 /plugin install convex@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `databases-on-aws` | Databases On Aws | <br>官方描述：针对 AWS 数据库组合的专家数据库指南。设计架构、执行查询、处理迁移并为您的工作负载选择正确的数据库。<br><br>怎么用：先用 /plugin install databases-on-aws@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `datahub-skills` | Datahub Skills | <br>官方描述：DataHub 开发和交互工具包，包括连接器规划、PR 审查、目录搜索、元数据丰富、沿袭跟踪、数据质量管理和连接设置技能<br><br>怎么用：先用 /plugin install datahub-skills@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `dataproc` | <span id="plugin-claude-dataproc"></span>[Dataproc](https://github.com/gemini-cli-extensions/dataproc) | <br>官方描述：管理 [Dataproc](https://cloud.google.com/dataproc/docs) 集群和作业。<br><br>怎么用：先用 /plugin install dataproc@claude-plugins-official 安装，再提供集群、作业、日志或批处理目标。适合 Spark、Hadoop、Hive 等大数据作业排查、提交和运行状态检查。注意：集群和作业操作可能影响成本、运行中任务和数据处理结果，执行前要确认项目与区域。<br> |
| `dataverse` | Dataverse | <br>官方描述：使用 Dataverse MCP、PAC CLI 和 Python SDK 构建、分析和管理 Microsoft Dataverse 的代理技能。<br><br>怎么用：先用 /plugin install dataverse@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `duckdb-skills` | Duckdb Skills | <br>官方描述：DuckDB 支持的 Claude Code 技能：读取任何数据文件、附加和查询 DuckDB 数据库、搜索 DuckDB/DuckLake 文档、搜索过去的会话日志以及安装/更新 DuckDB 扩展。<br><br>怎么用：先用 /plugin install duckdb-skills@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `firebase` | Firebase | <br>官方描述：Google Firebase MCP 集成。管理 Firestore 数据库、身份验证、云功能、托管和存储。直接从您的开发工作流程构建和管理您的 Firebase 后端。<br><br>怎么用：先用 /plugin install firebase@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `firestore-native` | <span id="plugin-claude-firestore-native"></span>[Firestore Native](https://github.com/gemini-cli-extensions/firestore-native) | <br>官方描述：连接 [Firestore](https://cloud.google.com/firestore/docs) 数据库、集合和文档并与之交互。<br><br>怎么用：先用 /plugin install firestore-native@claude-plugins-official 安装，再提供项目、数据库、集合、文档路径或查询目标。适合 Firebase / Google Cloud 应用的数据检查、规则排查和文档结构分析。注意：文档写入、删除和安全规则调整可能影响线上应用，要先确认范围。<br> |
| `knowledge-catalog` | <span id="plugin-claude-knowledge-catalog"></span>[Knowledge Catalog](https://github.com/gemini-cli-extensions/knowledge-catalog) | <br>官方描述：连接 [Knowledge Catalog](https://cloud.google.com/data-catalog/docs) 以发现、管理、监控和治理数据及 AI artifact。<br><br>怎么用：先用 /plugin install knowledge-catalog@claude-plugins-official 安装，再提供数据资产、目录、标签、治理问题或盘点范围。适合数据目录治理、资产发现、元数据维护和 AI artifact 管理。注意：目录信息受权限、标签规范和组织治理流程约束，不能替代数据 owner 审批。<br> |
| `looker` | <span id="plugin-claude-looker"></span>[Looker](https://github.com/gemini-cli-extensions/looker) | <br>官方描述：连接 [Looker](https://cloud.google.com/looker/docs) 并使用 LookML 与数据交互。<br><br>怎么用：先用 /plugin install looker@claude-plugins-official 安装，再提供 model、explore、dashboard、LookML 文件或指标问题。适合 BI 建模、语义层排查、指标解释和报表问题定位。注意：LookML 修改会影响下游报表和业务口径，合并前需要走团队审核。<br> |
| `mongodb` | Mongodb | <br>官方描述：MongoDB 的官方 Claude 插件（MCP 服务器 + 技能）。连接到数据库、探索数据、管理集合、优化查询、生成可靠的代码、实施最佳实践、开发高级功能等等。<br><br>怎么用：先用 /plugin install mongodb@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `neon` | Neon | <br>官方描述：使用 neon-postgres 代理技能和 Neon MCP 服务器管理您的 Neon 项目和数据库。<br><br>怎么用：先用 /plugin install neon@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `oracledb` | <span id="plugin-claude-oracledb"></span>[OracleDB](https://github.com/gemini-cli-extensions/oracledb) | <br>官方描述：连接、查询 [Oracle Database](https://www.oracle.com/database/) 并与其数据交互。<br><br>怎么用：先用 /plugin install oracledb@claude-plugins-official 安装，再提供连接目标、schema、SQL、执行计划或迁移问题。适合 Oracle 应用排障、查询分析、迁移评估和数据核对。注意：Oracle 权限、许可、生产写入和性能影响需要单独确认。<br> |
| `pinecone` | Pinecone | <br>官方描述：松果载体数据库集成。使用用于管理矢量索引、查询数据和快速原型设计的强大工具简化您的 Pinecone 开发。使用 /quickstart 等斜杠命令生成 AGENTS.md 文件并初始化 Python 项目和 /query 来快速探索索引。访问 Pinecone MCP 服务器，与 Claude 一起创建、描述、更新插入和查询索引。非常适合使用 Pinecone 构建语义搜索、RAG 应用程序、推荐系统和其他基于矢量的应用程序的开发人员。<br><br>怎么用：先用 /plugin install pinecone@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `planetscale` | Planetscale | <br>官方描述：经过身份验证的托管 MCP 服务器，用于访问您的 PlanetScale 组织、数据库、分支、架构和 Insights 数据。查询您的数据、显示慢速查询并获取组织和帐户信息。<br><br>怎么用：先用 /plugin install planetscale@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `qdrant-skills` | Qdrant Skills | <br>官方描述：Qdrant 矢量搜索的代理技能，涵盖跨 Python、TypeScript、Rust、Go、.NET 和 Java 的扩展、性能优化、搜索质量、监控、部署、模型迁移、版本升级和 SDK 使用。<br><br>怎么用：先用 /plugin install qdrant-skills@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `redis-development` | Redis Development | <br>官方描述：Redis 开发最佳实践 — 数据结构、查询引擎、向量搜索、缓存和性能优化<br><br>怎么用：先用 /plugin install redis-development@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `spanner` | <span id="plugin-claude-spanner"></span>[Spanner](https://github.com/gemini-cli-extensions/spanner) | <br>官方描述：使用自然语言连接 [Spanner](https://cloud.google.com/spanner/docs) 数据并与之交互。<br><br>怎么用：先用 /plugin install spanner@claude-plugins-official 安装，再提供实例、数据库、表、查询目标或架构问题。适合分布式关系数据库查询、容量与架构排查、事务和一致性问题分析。注意：Spanner 操作可能涉及成本、生产流量和强一致事务语义，执行前要确认环境。<br> |
| `supabase` | Supabase | <br>官方描述：Supabase MCP 集成，用于数据库操作、身份验证、存储和实时订阅。管理您的 Supabase 项目、运行 SQL 查询并直接与后端交互。<br><br>怎么用：先用 /plugin install supabase@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `zilliz` | Zilliz | <br>官方描述：Zilliz Cloud 管理插件，具有 14 项技能，涵盖集群生命周期、集合模式、向量搜索、索引调整、批量导入、RBAC、备份和监控。<br><br>怎么用：先用 /plugin install zilliz@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |

## Deployment（部署与云平台）

这一类主要连接部署、云平台和基础设施工作流。适合检查资源、生成部署配置、排查上线失败、优化成本或维护环境。

| 插件名 | 显示名称 | 能做什么 / 怎么用 |
| --- | --- | --- |
| `azure` | Azure | <br>官方描述：将克劳德转变为 Azure 专家。该插件集成了 Azure MCP 服务器和专门的 Azure 技能，超越了一般建议。它使 Claude 能够执行实际任务：列出资源、验证部署、诊断基础架构问题以及优化 50 多个 Azure 服务的成本。<br><br>怎么用：先用 /plugin install azure@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `cloudflare` | Cloudflare | <br>官方描述：Cloudflare 开发者平台的技能：Workers、Durable Objects、Agents SDK、MCP 服务器、Wrangler CLI 和 Web 性能。<br><br>怎么用：先用 /plugin install cloudflare@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `deploy-on-aws` | Deploy On Aws | <br>官方描述：通过架构建议、成本估算和 IaC 部署将应用程序部署到 AWS。<br><br>怎么用：先用 /plugin install deploy-on-aws@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `railway` | Railway | <br>官方描述：在铁路上部署和管理应用程序、数据库和基础设施。涵盖项目设置、部署、环境配置、网络、故障排除和监控。<br><br>怎么用：先用 /plugin install railway@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `valtown` | <span id="plugin-claude-valtown"></span>[Val Town](https://val.town) | <br>官方描述：在 Val Town 上构建和部署。打包 Val Town MCP server 和平台技能，覆盖 HTTP vals、cron/intervals、SQLite、email、OAuth、React UI、第三方集成和模板。<br><br>怎么用：先用 /plugin install valtown@claude-plugins-official 安装，再告诉 Claude Code 要创建、部署或排查的 Val Town 项目、val 类型、定时任务、数据库或集成目标。涉及部署、发送邮件、OAuth 配置或第三方服务写入前，先让它列出计划动作再确认。<br> |
| `vercel` | Vercel | <br>官方描述：Vercel 部署平台集成。管理部署、检查构建状态、访问日志、配置域并直接从 Claude Code 控制您的前端基础设施。<br><br>怎么用：先用 /plugin install vercel@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |

## Monitoring（监控与分析）

这一类主要连接监控、日志、错误追踪、产品分析和事件响应平台。适合定位线上问题、总结影响范围、分析指标变化和准备修复路径。

| 插件名 | 显示名称 | 能做什么 / 怎么用 |
| --- | --- | --- |
| `amplitude` | Amplitude | <br>官方描述：使用 Amplitude 作为专家分析师 - 使用 Amplitude 工具、发现产品机会、分析图表、创建仪表板、管理实验以及了解用户和帐户。<br><br>怎么用：先用 /plugin install amplitude@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `dash0` | Dash0 | <br>官方描述：Claude 代码会话的 OpenTelemetry 可观测性。捕获工具调用、LLM 调用、令牌使用情况和错误作为 OTel 跟踪。将遥测数据发送到 Dash0 或任何与 OpenTelemetry 兼容的后端。<br><br>怎么用：先用 /plugin install dash0@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `datadog` | Datadog | <br>官方描述：通过预配置的 Datadog MCP 服务器直接在 Claude Code 中使用 Datadog。通过自然对话查询日志、指标、跟踪、仪表板等。该插件处于预览状态。<br><br>怎么用：先用 /plugin install datadog@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `fullstory` | Fullstory | <br>官方描述：将 Claude 连接到 Fullstory 以查询行为分析、会话重播和客户体验见解。<br><br>怎么用：先用 /plugin install fullstory@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `logfire` | Logfire | <br>官方描述：通过针对 FastAPI、httpx、asyncpg、SQLAlchemy 等的自动检测，将 Logfire 可观察性添加到 Python 应用程序中<br><br>怎么用：先用 /plugin install logfire@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `pagerduty` | Pagerduty | <br>官方描述：通过 PagerDuty 风险评分和事件关联增强代码质量和安全性。在发货前根据历史事件数据和表面部署风险对提交前差异进行评分。<br><br>怎么用：先用 /plugin install pagerduty@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `posthog` | Posthog | <br>官方描述：直接从 Claude Code 访问 PostHog 分析、功能标记、实验、错误跟踪和见解。<br><br>怎么用：先用 /plugin install posthog@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `rootly` | Rootly | <br>官方描述：全生命周期事件管理：部署安全、事件响应、待命管理和回顾。<br><br>怎么用：先用 /plugin install rootly@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `sentry` | Sentry | <br>官方描述：Sentry 错误监控集成。直接从开发环境访问错误报告、分析堆栈跟踪、通过指纹搜索问题以及调试生产错误。<br><br>怎么用：先用 /plugin install sentry@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `sentry-cli` | Sentry Cli | <br>官方描述：使用 Sentry CLI 从命令行与 Sentry 交互的技能<br><br>怎么用：先用 /plugin install sentry-cli@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |

## Security（安全与合规）

这一类主要面向安全、合规、身份、漏洞、依赖和供应链风险。适合做扫描、解释风险、生成修复建议并核对修复结果。

| 插件名 | 显示名称 | 能做什么 / 怎么用 |
| --- | --- | --- |
| `42crunch-api-security-testing` | 42crunch Api Security Testing | <br>官方描述：使用 42Crunch 直接在 Claude Code 中自动化 API 安全 - 自动审核 OpenAPI 规范，检测与 OWASP API 安全风险（包括 BOLA/BFLA）相关的漏洞，并应用 AI 驱动的修复。它专为人工智能辅助开发工作流程而设计，通过审核->扫描->修复->验证循环提供连续的防护，确保 API 在部署前满足企业安全标准。<br><br>怎么用：先用 /plugin install 42crunch-api-security-testing@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `auth0` | Auth0 | <br>官方描述：使用 Auth0 将身份验证添加到任何应用程序。该插件会检测您的框架，构建正确的 Auth0 SDK 集成，并指导您使用当前的 SDK 模式完成登录、注销、会话和受保护的路由。<br><br>怎么用：先用 /plugin install auth0@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `crowdstrike-falcon-foundry` | Crowdstrike Falcon Foundry | <br>官方描述：CrowdStrike Falcon Foundry 在 Falcon 平台上构建网络安全应用程序的开发技能。包括 UI 开发、集合、函数、工作流程、API 集成、安全模式和调试工作流程。<br><br>怎么用：先用 /plugin install crowdstrike-falcon-foundry@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `duende-skills` | Duende Skills | <br>官方描述：Duende 开发技能和 Claude Code 代理 — 涵盖 OAuth/OIDC 协议、IdentityServer、令牌管理、ASP.NET Core 身份验证/授权、BFF 模式和安全身份架构<br><br>怎么用：先用 /plugin install duende-skills@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `jfrog` | Jfrog | <br>官方描述：使用 Claude Code 的 JFrog 平台：Artifactory 存储库和工件、安全发现和暴露、目录包安全和下载、跨 SDLC 的工作流程以及平台管理。<br><br>怎么用：先用 /plugin install jfrog@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `security-guidance` | Security Guidance | <br>官方描述：Claude 生成的代码的安全审查。基于模式的编辑警告、LLM 支持的 Stop 差异审查，以及捕获注入、XSS、SSRF、硬编码秘密和 25 多个其他漏洞类别的代理提交审查器。<br><br>怎么用：先用 /plugin install security-guidance@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `semgrep` | Semgrep | <br>官方描述：Semgrep 实时捕获安全漏洞，并指导 Claude 从一开始就编写安全的代码。<br><br>怎么用：先用 /plugin install semgrep@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `sonarqube` | Sonarqube | <br>官方描述：在代理编码循环中自动实施 SonarQube 代码质量和安全性 — 超过 40 种语言的 7,000 多个规则、秘密扫描、代理分析和质量门。 PostToolUse 挂钩在每次文件编辑后运行分析。工具前秘密扫描可防止 450 多种模式达到法学硕士。 Slash 命令可以按需访问质量门状态、覆盖范围、重复和依赖性风险。包括 SonarQube CLI、MCP 服务器、技能、挂钩和斜线命令。<br><br>怎么用：先用 /plugin install sonarqube@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `sonatype-guide` | Sonatype Guide | <br>官方描述：Sonatype Guide MCP 服务器，用于软件供应链智能和依赖性安全。分析漏洞的依赖关系，获取安全版本建议，并检查组件质量指标。<br><br>怎么用：先用 /plugin install sonatype-guide@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `vanta` | Vanta | <br>官方描述：Vanta 插件通过 Vanta MCP 服务器把 Claude Code 连接到 Vanta 安全与合规平台，并结合本地仓库上下文帮助修复合规测试失败。<br><br>怎么用：先用 /plugin install vanta@claude-plugins-official 安装，再提供 Vanta 测试、控制项、仓库或合规问题范围。适合处理审计准备、控制项整改和合规失败定位；限制是结果受 Vanta 工作区权限和测试数据完整度影响，合规结论需要负责人复核。<br> |
| `vanta-mcp-plugin` | Vanta Mcp Plugin | <br>官方描述：Vanta 插件通过 Vanta MCP 服务器将 Claude Code 连接到 Vanta 的安全与合规平台。它将 Vanta 的测试特定修复智能与您的本地存储库上下文相结合，帮助您更快地修复合规性故障。<br><br>怎么用：先用 /plugin install vanta-mcp-plugin@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `workos` | WorkOS | <br>官方描述：WorkOS AuthKit、SSO、目录同步、RBAC、Vault、审核日志、迁移和 API 参考的集成技能。<br><br>怎么用：先用 /plugin install workos@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `zscaler` | Zscaler | <br>官方描述：管理 Zscaler 云安全平台，包括 ZPA（私有访问）、ZIA（互联网访问）、ZDX（数字体验）、ZCC（客户端连接器）、EASM（攻击面）和 Z-Insights（分析）。创建和管理策略、排除连接故障、审核安全配置以及调查整个 Zscaler 生态系统中的事件。<br><br>怎么用：先用 /plugin install zscaler@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |

## Design（设计与创意）

这一类主要连接设计、视频、图像、白板和创意工具。适合从设计稿、素材或文字需求出发，生成视觉方案、视频、图示或前端实现建议。

| 插件名 | 显示名称 | 能做什么 / 怎么用 |
| --- | --- | --- |
| `adobe-for-creativity` | Adobe For Creativity | <br>官方描述：利用 Adob​​e 的 AI 创意工具来编辑图像、自动化设计工作流程，并将创意愿景变为现实 — 从背景去除到矢量化和专业修饰。<br><br>怎么用：先用 /plugin install adobe-for-creativity@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `figma` | Figma | <br>官方描述：Figma 设计平台集成。访问设计文件、提取组件信息、读取设计标记并将设计转换为代码。弥合设计和开发工作流程之间的差距。<br><br>怎么用：先用 /plugin install figma@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `hyperframes` | HyperFrames | <br>官方描述：HeyGen 的 HyperFrames。编写 HTML，渲染视频。合成、GSAP 和运行时适配器动画、字幕、画外音、音频反应视觉效果以及 HyperFrames 的网站到视频捕获。<br><br>怎么用：先用 /plugin install hyperframes@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `miro` | Miro | <br>官方描述：安全访问 Miro 板。使 AI 能够读取电路板上下文、创建图表并生成具有企业级安全性的代码。<br><br>怎么用：先用 /plugin install miro@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `runway-api` | Runway Api | <br>官方描述：大规模视频生成。使用 Runway 的 API 生成视频、图像和音频 — 批量广告活动、产品视频、多镜头故事和创意迭代。支持seedance2、gen4.5、veo3、Nano、Banana Pro 等。<br><br>怎么用：先用 /plugin install runway-api@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |

## Testing（测试）

这一类主要增强测试和浏览器自动化能力。适合写端到端测试、复现 UI 问题、截图验证和回归检查。

| 插件名 | 显示名称 | 能做什么 / 怎么用 |
| --- | --- | --- |
| `playwright` | Playwright | <br>官方描述：Microsoft 的浏览器自动化和端到端测试 MCP 服务器。使 Claude 能够与网页交互、截取屏幕截图、填写表单、单击元素以及执行自动化浏览器测试工作流程。<br><br>怎么用：先用 /plugin install playwright@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |

## Learning（学习风格）

这一类主要调整输出风格或学习体验。适合让回答更偏解释、教学、复盘或训练。

| 插件名 | 显示名称 | 能做什么 / 怎么用 |
| --- | --- | --- |
| `explanatory-output-style` | Explanatory Output Style | <br>官方描述：添加有关实现选择和代码库模式的教育见解（模仿已弃用的解释性输出样式）<br><br>怎么用：先用 /plugin install explanatory-output-style@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `learning-output-style` | Learning Output Style | <br>官方描述：交互式学习模式，要求在决策点贡献有意义的代码（模仿未交付的学习输出风格）<br><br>怎么用：先用 /plugin install learning-output-style@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |

## Location（地图与位置）

这一类主要连接地图、地理位置、路线和地点数据服务。适合写地图功能、查询位置数据或规划地理信息集成。

| 插件名 | 显示名称 | 能做什么 / 怎么用 |
| --- | --- | --- |
| `amazon-location-service` | Amazon Location Service | <br>官方描述：指导开发人员使用 Amazon Location Service 添加地图、地点搜索、地理编码、路由和其他地理空间功能，包括身份验证设置、SDK 集成和最佳实践。<br><br>怎么用：先用 /plugin install amazon-location-service@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `mapbox` | Mapbox | <br>官方描述：Mapbox 技能和 MCP 服务器，用于使用 AI 构建位置感知应用程序。包括地理空间工具、样式管理以及 Web、iOS、Android 和 AI 代理框架的模式。<br><br>怎么用：先用 /plugin install mapbox@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |

## Math（数学）

这一类主要增强数学推理、证明、推导和竞赛题处理。适合拆解题目、检查推导和讲解解题路径。

| 插件名 | 显示名称 | 能做什么 / 怎么用 |
| --- | --- | --- |
| `math-olympiad` | Math Olympiad | <br>官方描述：通过对抗性验证解决竞争数学问题（IMO、Putnam、USAMO），以捕捉自我验证遗漏的内容。新上下文验证者使用特定的失败模式来攻击证明。对虚张声势的校准弃权。<br><br>怎么用：先用 /plugin install math-olympiad@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |

## Uncategorized（未分类）

这些插件在官方清单中未声明明确分类，通常是特定平台、工作流或工具集成。使用前建议先在插件详情里确认安装内容、权限和数据范围。

| 插件名 | 显示名称 | 能做什么 / 怎么用 |
| --- | --- | --- |
| `ai-plugins` | Ai Plugins | <br>官方描述：设置 endorctl 并使用 Endor Labs 扫描、确定优先级并修复整个软件供应链中的安全风险<br><br>怎么用：先用 /plugin install ai-plugins@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `aikido` | Aikido | <br>官方描述：Aikido Claude 代码安全扫描 — 由 Aikido 提供支持的 SAST、机密和 IaC 漏洞检测MCP 服务器。<br><br>怎么用：先用 /plugin install aikido@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `atlan` | Atlan | <br>官方描述：Claude Code 的 Atlan 数据目录插件。通过自然语言搜索、探索、治理和管理您的数据资产。由 Atlan MCP 服务器提供支持，具有语义搜索、谱系遍历、词汇表管理、数据质量规则等功能。<br><br>怎么用：先用 /plugin install atlan@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `brightdata-plugin` | Brightdata Plugin | <br>官方描述：由 Bright Data 提供支持的网络抓取、Google 搜索、结构化数据提取和 MCP 服务器集成。包括 7 项技能：以 Markdown 形式抓取任何网页（通过机器人检测/验证码绕过）、使用结构化 JSON 结果搜索 Google、从 40 多个网站（Amazon、LinkedIn、Instagram、TikTok、YouTube 等）提取数据、编排 Bright Data 的 60 多个 MCP 工具、Web Unlocker、SERP API、Web Scraper API 和浏览器 API 的内置最佳实践、brightda 的 Python SDK 最佳实践...<br><br>怎么用：先用 /plugin install brightdata-plugin@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `cloudinary` | Cloudinary | <br>官方描述：直接在Claude中使用Cloudinary。通过自然对话来管理资产、应用转换、优化媒体等。<br><br>怎么用：先用 /plugin install cloudinary@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `data-engineering` | Data Engineering | <br>官方描述：数据工程插件 - 仓库探索、管道创作、Airflow 集成<br><br>怎么用：先用 /plugin install data-engineering@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `fastly-agent-toolkit` | Fastly Agent Toolkit | <br>官方描述：快速开发工具和平台技能<br><br>怎么用：先用 /plugin install fastly-agent-toolkit@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `fiftyone` | Fiftyone | <br>官方描述：构建高质量的数据集和计算机视觉模型。可视化数据集、分析模型、查找重复项、运行推理、评估预测以及开发自定义插件。<br><br>怎么用：先用 /plugin install fiftyone@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `nightvision` | Nightvision | <br>官方描述：使用 NightVision（一个 DAST 和 API 发现平台，可查找 Web 应用程序和 REST API 中的可利用漏洞）的技能<br><br>怎么用：先用 /plugin install nightvision@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `nimble` | Nimble | <br>官方描述：Nimble Web 数据工具包 — 搜索、提取、映射、抓取网络并使用结构化数据代理<br><br>怎么用：先用 /plugin install nimble@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `postiz` | Postiz | <br>官方描述：社交媒体自动化 CLI，用于跨 28 个以上平台（包括 X、LinkedIn、Reddit、YouTube、TikTok、Instagram 等）安排帖子、管理集成、上传媒体和跟踪分析<br><br>怎么用：先用 /plugin install postiz@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `prisma` | Prisma | <br>官方描述：Prisma MCP 集成，用于 Postgres 数据库管理、架构迁移、SQL 查询和连接字符串管理。配置 Prisma Postgres 数据库、运行迁移并直接与数据交互。<br><br>怎么用：先用 /plugin install prisma@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `remember` | Remember | <br>官方描述：Claude 代码的连续内存。提取、总结对话并将其压缩为分层的每日日志。克劳德记得你昨天做了什么。<br><br>怎么用：先用 /plugin install remember@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
| `wordpress.com` | Wordpress Com | <br>官方描述：在将更改部署到 WordPress.com 网站之前，使用 Claude Code 通过 WordPress Studio 创建和编辑 WordPress 网站。<br><br>怎么用：先用 /plugin install wordpress.com@claude-plugins-official 安装，再告诉 Claude Code 具体对象、时间范围、权限边界和期望输出。涉及写入、发布、付款、删除或改配置前，先让它列出计划动作再确认。<br> |
