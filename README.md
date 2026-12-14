# 自托管精选

自托管（Self-hosted）是指在您完全掌控的硬件设备（如个人电脑、树莓派、家庭NAS、Homelab服务器）或云服务器上，运行和维护软件应用程序，而不是依赖第三方云服务商（如 Google、iCloud 或 Notion）。这种方式让您将数据完全掌握在自己手中，同时保障极高的隐私自主权和定制灵活性。

以下是自托管的核心优势和常用方案：

* **数据主权**：个人照片、笔记、密码和代码完全保存在您自己的硬盘上，不受第三方平台审查或隐私泄露风险。
* **成本控制**：虽然初期需要购买硬件或租用云服务器，但长期来看，可以免去按用户/按月支付的高额订阅费，且没有服务商停用的风险。
* **完全定制**：您可以自定义域名、修改源代码、调整数据库结构，并打造专属的工作流。

您可以将许多主流的商业 SaaS 服务替换为完全免费、开源的自托管平替版本：

* 相册备份：[Immich](https://zituoguan.com/software/immich/)（可平替 Google 相册，支持 AI 识别）
* 密码管理：[Vaultwarden](https://zituoguan.com/software/vaultwarden/)（Bitwarden 的轻量级替代方案）
* 代码托管：[Forgejo](https://zituoguan.com/software/forgejo/)（轻量级的纯粹 Git 托管平台）
* 笔记与知识库：[AppFlowy](https://zituoguan.com/software/appflowy/)（开源、隐私优先的 Notion 替代品）
* 文件存储与网盘：[Nextcloud](https://zituoguan.com/software/nextcloud/) 或 [Cloudreve](https://zituoguan.com/software/cloudreve/)（构建个人专属的云端硬盘）

要开始自托管之旅，通常建议使用容器化技术进行部署，这样易于安装和迁移：

* [Docker](https://zituoguan.com/software/docker/)：用于打包和运行应用的标准容器技术。
* [Docker Compose](https://zituoguan.com/software/docker-compose/)：通过编写简单的文本文件来同时启动和管理多个关联应用（如程序本体加数据库）。
* [Nginx Proxy Manager](https://zituoguan.com/software/nginx-proxy-manager/)：直观的图形化反向代理工具，可让您通过自己购买的域名安全访问本地服务。
* Cloudflare Tunnels：Cloudflare 提供的零信任网络隧道，无需公网 IP 和复杂的端口映射，即可将您的自托管服务安全地发布到互联网上。

随着生成式人工智能（GenAI）的爆发，自托管领域也涌现出大量 AI 应用。在自有设备上运行大语言模型（LLM）和 AI 智能体，既能保护数据隐私，又能摆脱对闭源 API 的依赖：

* **本地推理**：[Ollama](https://zituoguan.com/software/ollama/) 一键运行 Llama、DeepSeek、Phi 等开源模型；[Open WebUI](https://zituoguan.com/software/open-webui/) 提供媲美 ChatGPT 的浏览器交互界面。
* **编码助手**：[OpenCode](https://zituoguan.com/software/opencode/) 是终端 AI 编码代理；[Hermes Agent](https://zituoguan.com/software/hermes-agent/) 是可自我进化的 AI 代理，具备持久记忆和技能自动创建能力。
* **个人助手**：[OpenClaw](https://zituoguan.com/software/openclaw/) 是跨平台个人 AI 助手，可通过聊天应用管理邮件和任务。
* **第二大脑**：[Khoj](https://zituoguan.com/software/khoj/) 让你的 AI 记住你的文档和笔记；[Mem0](https://zituoguan.com/software/mem0/) 为 AI 智能体提供持久化记忆层。

无论你是想用本地模型替代 ChatGPT，还是构建自己的 AI 工作流，自托管都为你提供了完全的自由。

--------------------

## 目录

- [软件](#软件)
  - [AI 上下文工程](#ai-上下文工程)
  - [AI 个人助手](#ai-个人助手)
  - [AI 个性化](#ai-个性化)
  - [AI 智能体](#ai-智能体)
  - [AI 第二大脑](#ai-第二大脑)
  - [AI 记忆与持久化](#ai-记忆与持久化)
  - [ChatOps](#chatops)
  - [DNS](#dns)
  - [DNS - 控制面板与域名管理](#dns---控制面板与域名管理)
  - [DNS - 服务器](#dns---服务器)
  - [IT 资产管理](#it-资产管理)
  - [PaaS](#paas)
  - [RSS 阅读器](#rss-阅读器)
  - [URL 缩短服务](#url-缩短服务)
  - [Web 服务器](#web-服务器)
  - [个人仪表板](#个人仪表板)
  - [书签和链接分享](#书签和链接分享)
  - [人力资源管理（HRM）](#人力资源管理（hrm）)
  - [代理](#代理)
  - [代码粘贴工具](#代码粘贴工具)
  - [代码编辑器](#代码编辑器)
  - [任务管理和待办清单](#任务管理和待办清单)
  - [企业资源规划（ERP）](#企业资源规划（erp）)
  - [会议管理](#会议管理)
  - [健康和健身](#健康和健身)
  - [内容管理系统（CMS）](#内容管理系统（cms）)
  - [分布式文件系统](#分布式文件系统)
  - [分析](#分析)
  - [制造设备管理](#制造设备管理)
  - [办公套件](#办公套件)
  - [包管理](#包管理)
  - [协同办公](#协同办公)
  - [博客平台](#博客平台)
  - [图表绘制](#图表绘制)
  - [在线学习与课程](#在线学习与课程)
  - [地图和全球定位系统（GPS）](#地图和全球定位系统（gps）)
  - [备份](#备份)
  - [媒体管理](#媒体管理)
  - [客户关系管理（CRM）](#客户关系管理（crm）)
  - [家谱研究](#家谱研究)
  - [容器](#容器)
  - [密码管理器](#密码管理器)
  - [工单](#工单)
  - [工时记录](#工时记录)
  - [库存管理](#库存管理)
  - [投票和活动](#投票和活动)
  - [持续集成和持续部署](#持续集成和持续部署)
  - [指标采集](#指标采集)
  - [控制面板](#控制面板)
  - [搜索引擎](#搜索引擎)
  - [故障排查](#故障排查)
  - [数据库管理](#数据库管理)
  - [文件传输 - 分布式文件系统](#文件传输---分布式文件系统)
  - [文件传输 - 单击和拖放上传](#文件传输---单击和拖放上传)
  - [文件传输 - 基于 Web 的文件管理器](#文件传输---基于-web-的文件管理器)
  - [文件传输 - 对象存储和文件服务器](#文件传输---对象存储和文件服务器)
  - [文件传输 - 点对点文件共享](#文件传输---点对点文件共享)
  - [文件传输和同步](#文件传输和同步)
  - [文档管理](#文档管理)
  - [文档管理 - 图书馆自动化系统（ILS）](#文档管理---图书馆自动化系统（ils）)
  - [文档管理 - 机构知识库和数字图书馆](#文档管理---机构知识库和数字图书馆)
  - [文档管理 - 电子书](#文档管理---电子书)
  - [旅行规划与管理](#旅行规划与管理)
  - [日历和联系人](#日历和联系人)
  - [日志管理](#日志管理)
  - [时间服务器](#时间服务器)
  - [服务发现](#服务发现)
  - [构建工具](#构建工具)
  - [档案和数字保存](#档案和数字保存)
  - [流媒体](#流媒体)
  - [流媒体 - 多媒体流媒体](#流媒体---多媒体流媒体)
  - [流媒体 - 视频流媒体](#流媒体---视频流媒体)
  - [流媒体 - 音频流媒体](#流媒体---音频流媒体)
  - [消息队列](#消息队列)
  - [游戏](#游戏)
  - [游戏 - 管理工具和控制面板](#游戏---管理工具和控制面板)
  - [版本控制](#版本控制)
  - [物联网（IoT）](#物联网（iot）)
  - [生成式人工智能（GenAI）](#生成式人工智能（genai）)
  - [电子商务](#电子商务)
  - [监控和状态页面](#监控和状态页面)
  - [相册](#相册)
  - [知识管理](#知识管理)
  - [社区支持农业（CSA）](#社区支持农业（csa）)
  - [笔记工具](#笔记工具)
  - [维基](#维基)
  - [网络工具](#网络工具)
  - [网络配置管理](#网络配置管理)
  - [联邦身份和认证](#联邦身份和认证)
  - [自动化](#自动化)
  - [自托管解决方案](#自托管解决方案)
  - [虚拟专用网络（VPN）](#虚拟专用网络（vpn）)
  - [虚拟化](#虚拟化)
  - [视频监控](#视频监控)
  - [财务与预算管理](#财务与预算管理)
  - [路由器](#路由器)
  - [身份管理 - LDAP](#身份管理---ldap)
  - [身份管理 - 单点登录（SSO）](#身份管理---单点登录（sso）)
  - [身份管理 - 工具和 Web 界面](#身份管理---工具和-web-界面)
  - [软件开发](#软件开发)
  - [软件开发 - API 管理](#软件开发---api-管理)
  - [软件开发 - FaaS 和无服务器](#软件开发---faas-和无服务器)
  - [软件开发 - IDE 和工具](#软件开发---ide-和工具)
  - [软件开发 - 低代码](#软件开发---低代码)
  - [软件开发 - 功能开关](#软件开发---功能开关)
  - [软件开发 - 持续集成和部署](#软件开发---持续集成和部署)
  - [软件开发 - 本地化](#软件开发---本地化)
  - [软件开发 - 测试](#软件开发---测试)
  - [软件开发 - 项目管理](#软件开发---项目管理)
  - [远程桌面客户端](#远程桌面客户端)
  - [远程访问](#远程访问)
  - [通信 - IRC](#通信---irc)
  - [通信 - SIP](#通信---sip)
  - [通信 - XMPP - Web 客户端](#通信---xmpp---web-客户端)
  - [通信 - XMPP - 服务器](#通信---xmpp---服务器)
  - [通信 - 定制通信系统](#通信---定制通信系统)
  - [通信 - 电子邮件 - Web 邮件客户端](#通信---电子邮件---web-邮件客户端)
  - [通信 - 电子邮件 - 完整解决方案](#通信---电子邮件---完整解决方案)
  - [通信 - 电子邮件 - 邮件传输代理](#通信---电子邮件---邮件传输代理)
  - [通信 - 电子邮件 - 邮件列表和通讯](#通信---电子邮件---邮件列表和通讯)
  - [通信 - 电子邮件 - 邮件投递代理](#通信---电子邮件---邮件投递代理)
  - [通信 - 社交网络和论坛](#通信---社交网络和论坛)
  - [通信 - 视频会议](#通信---视频会议)
  - [邮件客户端](#邮件客户端)
  - [部署自动化](#部署自动化)
  - [配置管理](#配置管理)
  - [配置管理数据库](#配置管理数据库)
  - [静态网站生成器](#静态网站生成器)
  - [预约与日程管理](#预约与日程管理)
  - [食谱管理](#食谱管理)
- [List of Licenses](#list-of-licenses)
- [反特性](#反特性)
- [外部链接](#外部链接)
- [贡献](#贡献)
- [许可证](#许可证)

--------------------

## 软件

### AI 上下文工程

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

管理和优化 AI 智能体上下文信息的工具与框架，包括上下文数据库、上下文管理器和个性化上下文引擎。

- [Agentic Context Engine](https://www.kayba.ai) - 让 AI 智能体从经验中学习。通过上下文管理实现智能体的持续改进和知识积累。 ([源代码](https://github.com/kayba-ai/agentic-context-engine)) `Apache-2.0` `Python/Docker`
- [Alive](https://alivecontext.com) - Claude Code 的个人上下文管理器，持久化你的工作上下文、偏好和学习历程。 ([源代码](https://github.com/alivecontext/alive)) `MIT` `Python/Docker`
- [Context Portal](https://github.com/GreatScottyMac/context-portal) - 基于 MCP 的记忆库服务，构建项目级知识图谱来增强 AI 助手的能力和上下文理解。 `Apache-2.0` `Python/Docker`
- [OpenContext](https://0xranx.github.io/OpenContext) - 个人上下文存储，为 AI 智能体提供持久化上下文管理，支持内置技能和桌面 GUI。 ([源代码](https://github.com/0xranx/OpenContext)) `MIT` `Node.js/Docker`
- [OpenViking](https://openviking.ai) - 自进化上下文数据库，统一 AI 智能体的记忆、知识 RAG 和技能，通过文件系统范式管理智能体上下文。 ([源代码](https://github.com/volcengine/OpenViking)) `AGPL-3.0` `Python/Docker`
- [Personal Context Manager](https://github.com/mikhashev/personal-context-manager) - 本地上下文技术，为 AI 个性化提供持久的个人上下文存储和管理。 `MIT` `Docker`


### AI 个人助手

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

个人 AI 助手与 AI 操作系统，提供对话交互、任务自动化、跨平台集成和个性化服务。

- [DeepChat](https://deepchat.thinkinai.xyz) - 连接强大 AI 到个人世界的智能助手，支持多模型、MCP 插件和跨平台桌面运行，具备智能体技能和个性化配置。 ([源代码](https://github.com/ThinkInAIXYZ/deepchat)) `Apache-2.0` `Docker`
- [Inbox Zero](https://getinboxzero.com) - AI 个人邮件助手，帮助你快速清空收件箱。支持自动分类、批量处理、模板回复等。 ([源代码](https://github.com/elie222/inbox-zero)) `AGPL-3.0` `TypeScript/Docker`
- [LifeOS](https://ourlifeos.ai) - 通用 AI 增强平台。捕获你的身份、目标和上下文，通过了解你的 AI 辅助完成编码、创作、商业等任务。 ([源代码](https://github.com/danielmiessler/LifeOS)) `MIT` `TypeScript/Docker`
- [Nanobot](https://nanobot.wiki) - 超轻量个人 AI 智能体，支持 WebUI、Telegram、Discord 等聊天渠道，具备工具调用、记忆、MCP 和自动化工作流。 ([源代码](https://github.com/HKUDS/nanobot)) `MIT` `Python/Docker`
- [NanoClaw](https://nanoclaw.dev) - 轻量级个人 AI 聊天助手。 ([源代码](https://github.com/nanocoai/nanoclaw)) `GPL-3.0` `Docker`
- [OpenClaw](https://openclaw.ai) - 个人 AI 助手，可运行在自有设备上。通过 WhatsApp、Telegram 等聊天应用管理邮件、日历、航班签到等任务。 ([源代码](https://github.com/openclaw/openclaw)) `MIT` `TypeScript/Node.js/Docker`
- [OpenHanako](https://github.com/liliMozi/openhanako) - 具备记忆、个性和自主能力的个人 AI 智能体，基于 Electron 构建，支持多平台桌面运行和 MCP 扩展。 `Apache-2.0` `Docker`
- [OpenHuman](https://tinyhumans.ai/openhuman) - 个人 AI 超级智能，构建本地优先的生活记忆，协调智能体完成任务，注重隐私和简洁。 ([源代码](https://github.com/tinyhumansai/openhuman)) `GPL-3.0` `Rust/Docker`
- [Second Me](https://home.second.me) - 训练你的 AI 分身，学习你的思维模式和知识体系，辅助决策并拓展你的能力边界。 ([源代码](https://github.com/mindverse/Second-Me)) `Apache-2.0` `Python/Docker`
- [ZeroClaw](https://www.zeroclawlabs.ai) - 快速小巧的全自主 AI 个人助理基础设施，支持 30+ 通信渠道和 20+ LLM 提供商，单二进制部署。 ([源代码](https://github.com/zeroclaw-labs/zeroclaw)) `Apache-2.0/MIT` `Rust/Docker`


### AI 个性化

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

让 AI 理解和适应用户的个人化工具，涵盖用户画像建模、个性化微调和跨平台数据整合。

- [AI Data Extraction](https://github.com/0xSero/ai-data-extraction) - 从 Cursor、Codex、Claude Code、Windsurf、Trae 等工具中提取你的个人 AI 对话历史数据。 `MIT` `Python/Docker`
- [CatchMe](https://github.com/HKUDS/CatchMe) - 让 AI 智能体真正了解用户。通过屏幕记录和检索系统捕捉用户行为，实现深度个性化交互。 `Apache-2.0` `Python/Docker`
- [Cura](https://cura.heyshreyas.com) - 个人 AI 健康助手，管理用药提醒、健康追踪和个性化健康建议。 ([源代码](https://github.com/Shreyas-29/cura)) `MIT` `TypeScript/Docker`
- [Open MedKit](https://open-medkit.vercel.app) - AI 驱动的个人药品管理器，帮助追踪用药计划、剂量和健康数据。 ([源代码](https://github.com/MonoYan/open-medkit)) `MIT` `TypeScript/Docker`
- [PersonalizationMCP](https://github.com/YangLiangwei/PersonalizationMCP) - 基于 MCP 的统一个人数据中枢，让 AI 助手访问 Steam、YouTube、Bilibili 等平台的用户数据。 `MIT` `Python/Docker`


### AI 智能体

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

AI 智能体框架、自动化平台和自主工作流引擎，支持任务编排、工具调用和持续学习。

- [Agent Skills](https://github.com/addyosmani/agent-skills) - 生产级工程技能包，为 AI 编码智能体提供代码审查、测试、部署等专业能力。 `MIT` `JavaScript/Docker`
- [Aider](https://aider.chat) - 终端中的 AI 结对编程助手，支持 Git 感知、多文件编辑和多种 LLM 提供商。 ([源代码](https://github.com/Aider-AI/aider)) `Apache-2.0` `Python/Docker`
- [CLI-Anything](https://clianything.cc) - 让所有命令行工具成为 AI 智能体可调用的能力，打通 AI 与终端工具链。 ([源代码](https://github.com/HKUDS/CLI-Anything)) `Apache-2.0` `Python/Docker`
- [Cline](https://cline.bot) - 自主编码智能体，可作为 SDK、IDE 扩展或 CLI 助手运行，支持代码库上下文理解和工具调用。 ([源代码](https://github.com/cline/cline)) `Apache-2.0` `TypeScript/Docker`
- [Continue](https://continue.dev) - 开源编码智能体，提供 IDE 内 AI 代码补全、对话和代码库上下文理解。 ([源代码](https://github.com/continuedev/continue)) `Apache-2.0` `TypeScript/Docker`
- [Crucix](https://crucix.live) - 个人情报智能体，监控多个数据源（网页、社交媒体等）并在内容变化时主动通知你。 ([源代码](https://github.com/calesthio/Crucix)) `AGPL-3.0` `Node.js/Docker`
- [Grok Build](https://x.ai/cli) - xAI 推出的编码智能体终端界面。全屏、鼠标交互、可扩展的 AI 编程助手。 ([源代码](https://github.com/xai-org/grok-build)) `Apache-2.0` `Rust/Docker`
- [GSV](https://gsv.space) - 个人 AI 计算机。跨所有设备的分布式操作系统，统一智能体运行环境。 ([源代码](https://github.com/deathbyknowledge/gsv)) `MIT` `TypeScript/Docker`
- [Hermes Agent](https://hermes-agent.nousresearch.com) - 可自我进化的 AI 代理，具备内置学习循环。通过 Telegram、Discord 等平台交互，支持持久记忆、技能自动创建和定时任务。 ([源代码](https://github.com/nousresearch/hermes-agent)) `MIT` `Python/Docker`
- [LoopKit](https://github.com/Archive228/loopkit) - 33 个经过实战检验的 AI 技能集合，搭配极简 Claude 框架，兼容 Claude Code、Cursor、Codex 等编码智能体。 `MIT` `Docker`
- [OpenHands](https://openhands.dev) - AI 驱动的软件开发平台，自主编写代码、管理终端、浏览网页并与你协作。 ([源代码](https://github.com/OpenHands/OpenHands)) `MIT` `Python/Docker`
- [OpenSpec](https://openspec.dev) - 面向 AI 编码助手的规范驱动开发（SDD）标准，通过结构化规范指导 AI 生成更准确的代码。 ([源代码](https://github.com/Fission-AI/openspec)) `MIT` `TypeScript/Docker`
- [PersonalAgentKit](https://github.com/gbelinsky/PersonalAgentKit) - 培育个人 AI 的种子包。通过持续使用和学习不断进化的个人智能体框架。 `MIT` `Python/Docker`
- [PraisonAI](https://praison.ai) - 低代码多智能体 AI 框架，支持创建 24/7 自主工作的 AI 员工团队，自动解决复杂任务。 ([源代码](https://github.com/MervinPraison/PraisonAI)) `MIT` `Python/Docker`
- [ResearchClaw](https://ymx10086.github.io/ResearchClaw) - 个人 AI 研究助手，支持文献综述、笔记记录、实验追踪和论文撰写全流程。 ([源代码](https://github.com/ymx10086/ResearchClaw)) `Apache-2.0` `Python/Docker`
- [Rowboat](https://www.rowboatlabs.com) - 开源 AI 同事，具备记忆能力，可协作完成任务、管理知识库和自动化工作流程。 ([源代码](https://github.com/rowboatlabs/rowboat)) `Apache-2.0` `TypeScript/Docker`
- [Skills](https://github.com/mattpocock/skills) - 面向真实工程师的 AI 编码技能集合，可直接加载到 Claude Code 等编码智能体中使用。 `MIT` `Docker`
- [Superpowers](https://github.com/obra/superpowers) - AI 智能体技能框架与软件开发方法论，提供结构化构建和使用编码智能体的完整体系。 `MIT` `Docker`
- [Understudy](https://understudy-ai.github.io/understudy) - AI 替补演员。观察你的操作，然后在你需要时自动执行重复性任务。 ([源代码](https://github.com/understudy-ai/understudy)) `MIT` `TypeScript/Docker`
- [Vessel](https://vessel.cartcs.com) - 物理 AI 运行时平台，连接数据流、检测事件、控制设备，支持物联网与自动化场景。 ([源代码](https://github.com/cartesiancs/vessel)) `Apache-2.0` `TypeScript/Docker`


### AI 第二大脑

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

AI 驱动的个人知识管理与第二大脑工具，结合 RAG、语义搜索和智能笔记来扩展个人认知能力。

- [Dcup](https://dcup.dev) - 面向个人知识的高级 RAG 引擎，支持智能检索、知识关联和个性化问答。 ([源代码](https://github.com/Dcup-dev/dcup)) `GPL-3.0` `TypeScript/Docker`
- [Huntly](https://github.com/lcomplete/huntly) - AI 驱动的个人信息中心，聚合 RSS 订阅、书签收藏和笔记，支持自托管部署和智能检索。 `Apache-2.0` `Docker`
- [Logseq](https://logseq.com) - 隐私优先的开源知识管理和协作平台，支持双向链接、图谱视图和本地优先存储。 ([源代码](https://github.com/logseq/logseq)) `AGPL-3.0` `Docker`
- [Notabase](https://notabase.io) - 知识、思想和创意的第二大脑，支持知识图谱、双向链接和 Zettelkasten 笔记法，帮助建立互联的个人知识库。 ([源代码](https://github.com/churichard/notabase)) `AGPL-3.0` `Docker`
- [OrbitOS](https://github.com/MarsWang42/OrbitOS) - AI 驱动的个人生产力系统，智能编排知识管理与每日任务规划，打造统一的第二大脑。 `MIT` `Docker`
- [Personal Vault](https://www.personalvault.dev) - 拥有你的个人上下文，让 AI 智能体通过 MCP 协议查询和利用你的知识库。 ([源代码](https://github.com/lovincyrus/personal-vault)) `MIT` `Go/Docker`
- [PrivateGPT](https://www.privategpt.dev) - 与文档私密对话的 API 层。支持 RAG、技能、工具、MCP 和本地模型，完全保护数据隐私。 ([源代码](https://github.com/zylon-ai/private-gpt)) `Apache-2.0` `Python/Docker`
- [Quivr](https://quivr.app) - 你的 GenAI 第二大脑。与文档对话，支持多种文件格式和 RAG 检索，可自托管部署。 ([源代码](https://github.com/QuivrHQ/quivr)) `Apache-2.0` `Python/Docker`
- [Smart2Brain](https://github.com/your-papa/obsidian-Smart2Brain) - Obsidian 插件，为你的第二大脑提供隐私优先的 AI 助手，支持本地 LLM 和语义搜索。 `MIT` `Docker`
- [Surf](https://deta.surf) - 个人 AI 笔记本。整理文件和网页并自动生成笔记，支持本地优先存储、多模型选择和丰富的媒体类型。 ([源代码](https://github.com/deta/surf)) `Apache-2.0` `Docker`


### AI 记忆与持久化

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

为 AI 智能体提供持久化记忆存储、检索和管理的系统与工具，涵盖基于图、向量和文件的长期记忆方案。

- [A-Mem](https://github.com/agiresearch/A-mem) - 面向 LLM 智能体的智能记忆系统，支持多级记忆组织和上下文感知检索。 `MIT` `Python/Docker`
- [AgentMemory](https://agent-memory.dev) - 为 AI 编码智能体提供持久化记忆，解决长任务上下文丢失问题，支持多会话知识积累。 ([源代码](https://github.com/rohitg00/agentmemory)) `Apache-2.0` `TypeScript/Docker`
- [AutoMem](https://automem.ai) - 图-向量混合记忆服务，为 AI 助手提供持久化关系型记忆，支持多跳关联发现和记忆巩固。 ([源代码](https://github.com/verygoodplugins/automem)) `MIT` `Python/Docker`
- [Basic Memory](https://basicmemory.com) - 让 AI 拥有持久记忆的本地优先工具。以 Markdown 文件存储知识，支持语义搜索、知识图谱和 MCP 协议，人类与 AI 可共同读写。 ([源代码](https://github.com/basicmachines-co/basic-memory)) `AGPL-3.0` `Python/Docker`
- [Cognee](https://www.cognee.ai) - 开源 AI 记忆平台，为智能体提供持久化长期记忆，基于知识图谱和混合向量检索。 ([源代码](https://github.com/topoteretes/cognee)) `Apache-2.0` `Python/Docker`
- [Enbizcard](https://github.com/vishnuraghavb/EnBizCard) - AI 智能体的记忆存储和检索平台。 `MIT` `Docker`
- [EverOS](https://github.com/EverMind-AI/EverOS) - 为每个 AI 智能体提供便携记忆层。本地优先、Markdown 原生、用户所有、可自我进化。 `Apache-2.0` `Python/Docker`
- [Graphiti](https://github.com/getzep/graphiti) - 为 AI 智能体构建实时知识图，支持时间感知的关系推理和动态知识更新。 `Apache-2.0` `Python/Docker`
- [GraphRAG](https://microsoft.github.io/graphrag) - 基于知识图谱的检索增强生成系统，由 LLM 自动提取实体和关系构建可查询的知识图。 ([源代码](https://github.com/microsoft/graphrag)) `MIT` `Python/Docker`
- [Hindsight](https://hindsight.vectorize.io) - 智能体记忆系统，通过经验积累和模式识别实现持续学习和自我改进。 ([源代码](https://github.com/vectorize-io/hindsight)) `MIT` `Python/Docker`
- [Letta](https://docs.letta.com) - 具有高级记忆功能的状态型智能体平台。智能体可随时间学习和自我改进，支持 CLI 运行、桌面应用和 Slack 等渠道集成。 ([源代码](https://github.com/letta-ai/letta)) `Apache-2.0` `Python/Docker`
- [Mem0](https://mem0.ai) - AI 智能体的通用记忆层。自动提取和存储用户偏好、会话上下文与事实信息，支持多级记忆（用户/会话/智能体）和语义检索。 ([源代码](https://github.com/mem0ai/mem0)) `Apache-2.0` `Python/Docker`
- [MemMachine](https://github.com/MemMachine/MemMachine) - AI 智能体的通用记忆层，提供可扩展、可互操作的记忆存储和检索，支持多种后端。 `Apache-2.0` `Python/Docker`
- [Memobase](https://memobase.io) - 基于用户画像的长期记忆系统，专为 AI 聊天应用设计。支持结构化画像、事件时间线和批量处理，兼容多种 LLM。 ([源代码](https://github.com/memodb-io/memobase)) `Apache-2.0` `Python/Docker`
- [MemOS AI](https://github.com/MemTensor/MemOS) - AI 记忆操作系统，为 LLM 和 AI 智能体提供超持久记忆、混合检索和跨任务技能复用。 `Apache-2.0` `TypeScript/Docker`
- [MemVid](https://github.com/memvid/MemVid) - AI 智能体的记忆层。用单文件无服务器替代复杂 RAG 管线，提供嵌入式记忆存储和检索。 `Apache-2.0` `Rust/Docker`
- [Nocturne Memory](https://github.com/Dataojitori/nocturne_memory) - 轻量级、可回滚、可视化的长期记忆服务器，专为 MCP 智能体设计，支持记忆时间线浏览。 `MIT` `Python/Docker`
- [OpenMemory](https://github.com/CaviraOSS/OpenMemory) - 本地持久化记忆存储，兼容 Claude Desktop、GitHub Copilot、Codex 等 LLM 应用，支持 MCP 协议。 `Apache-2.0` `TypeScript/Docker`
- [OpenRecall](https://github.com/openrecall/openrecall) - 完全开源、隐私优先的记忆回溯工具，定期记录屏幕活动并支持 AI 搜索和检索。 `AGPL-3.0` `Python/Docker`
- [Pensieve](https://github.com/arkohut/pensieve) - 被动屏幕截图记录工具，提供 OCR 和语义搜索，所有数据本地存储，完全离线运行。 `Apache-2.0` `Python/Docker`
- [Speaches](https://github.com/speaches-ai/speaches) - OpenAI 兼容的本地语音转文字和文字转语音服务，基于 faster-whisper 实现高性能转录。 `MIT` `Python/Docker`
- [Supermemory](https://supermemory.ai) - AI 记忆与上下文引擎。从对话中自动提取事实、构建用户画像、处理知识更新与矛盾，支持混合搜索和多种数据源连接器。 ([源代码](https://github.com/supermemoryai/supermemory)) `MIT` `TypeScript/Python/Docker`
- [Surya](https://github.com/datalab-to/surya) - 现代 OCR 引擎，支持 90+ 语言的文字检测、版面分析和阅读顺序识别。 `Apache-2.0` `Python/Docker`
- [txtai](https://neuml.github.io/txtai) - 一体化 AI 框架，支持语义搜索、LLM 编排、RAG 和工作流自动化，可嵌入或独立部署。 ([源代码](https://github.com/neuml/txtai)) `Apache-2.0` `Python/Docker`
- [Unsloth Studio](https://unsloth.ai/docs) - 在本地训练和微调开源大语言模型的统一界面。 ([源代码](https://github.com/unslothai/unsloth)) `GPL-3.0` `Docker`
- [Windrecorder](https://github.com/yuka-friends/Windrecorder) - Windows 记忆搜索应用，通过小体积屏幕记录和 OCR 实现过去内容的检索与回顾。 `Apache-2.0` `Python/Docker`
- [Zep](https://www.getzep.com) - AI 智能体的长期记忆层，基于时间知识图构建，支持会话历史、用户画像和语义检索。 ([源代码](https://github.com/getzep/zep)) `Apache-2.0` `Python/Docker`


### ChatOps

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

对话驱动的开发与管理。

- [Eggdrop](https://www.eggheads.org/) - 最早的 IRC 机器人，仍在积极开发中。 ([源代码](https://github.com/eggheads/eggdrop)) `GPL-2.0` `C`
- [Errbot](https://errbot.io/) - 基于插件的聊天机器人，易于部署、扩展和维护。 ([源代码](https://github.com/errbotio/errbot)) `GPL-3.0` `Python`
- [Hubot](https://hubot.github.com/) - 可定制的自动化机器人。 ([源代码](https://github.com/hubotio/hubot)) `MIT` `Node.js`


### DNS

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[DNS](https://en.wikipedia.org/wiki/Domain_Name_System)服务器和带有广告屏蔽功能的管理工具，主要针对家庭或小型网络。

_另见: [awesome-sysadmin/DNS - 服务器](https://github.com/awesome-foss/awesome-sysadmin#dns---servers), [awesome-sysadmin/DNS - 控制面板和域名管理](https://github.com/awesome-foss/awesome-sysadmin#dns---control-panels--domain-management)_

- [AdGuard Home](https://adguard.com/en/adguard-home/overview.html) - 用户友好的广告和跟踪器拦截 DNS 服务器。 ([源代码](https://github.com/AdguardTeam/AdGuardHome)) `GPL-3.0` `Docker`
- [AdGuardHome Sync](https://github.com/bakito/adguardhome-sync) - DNS 域名解析和管理服务。 `GPL-3.0` `Docker`
- [blocky](https://0xerr0r.github.io/blocky/latest/) - 快速轻量的 DNS 代理，作为本地网络广告拦截器，具备多种功能（Pi-hole 的替代方案）。 ([源代码](https://github.com/0xERR0R/blocky)) `Apache-2.0` `Go/Docker`
- [ddclient](https://ddclient.net) - DNS 管理和域名解析工具。 ([源代码](https://github.com/ddclient/ddclient)) `GPL-3.0` `Docker`
- [DDNS Updater](https://github.com/qdm12/ddns-updater) - 自动更新 DNS 记录以指向动态 IP 的工具。 `GPL-3.0` `Docker`
- [GoAway](https://pommee.github.io/goaway/) - AI 驱动的智能应用和智能体平台。 DNS 管理和域名解析工具。 ([源代码](https://github.com/pommee/goaway)) `GPL-3.0` `Docker`
- [Maza ad blocking](https://maza-ad-blocking.andros.dev/) - 本地广告拦截器。类似于Pi-hole，但是在本地运行并使用您的操作系统。 ([源代码](https://github.com/tanrax/maza-ad-blocking)) `Apache-2.0` `Shell`
- [Numa](https://numa.rs/) - 带 DNSSEC 验证递归解析的广告拦截 DNS 解析器，支持 DoH/DoT/Oblivious DoH、临时覆盖和本地服务域名，以单个 Rust 二进制文件运行（Pi-hole、AdGuard Home、NextDNS 的替代品）。 ([源代码](https://github.com/razvandimescu/numa)) `MIT` `Rust/Docker/Nix`
- [Pi-hole](https://pi-hole.net/) - 互联网广告黑洞，并提供用于管理和监控的图形界面。 ([源代码](https://github.com/pi-hole/pi-hole)) `EUPL-1.2` `Shell/PHP/Docker`
- [Technitium DNS Server](https://technitium.com/dns/) - 具有广告拦截功能的权威/递归 DNS 服务器。 ([源代码](https://github.com/TechnitiumSoftware/DnsServer)) `GPL-3.0` `Docker/C#`


### DNS - 控制面板与域名管理

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

DNS 服务器控制面板、Web 界面和域名管理工具。

- [Atomia DNS](https://github.com/atomia/atomiadns/) - DNS 管理系统。 `ISC` `Perl`
- [Designate](https://wiki.openstack.org/wiki/Designate) - OpenStack 的 DNSaaS 服务。 ([源代码](https://opendev.org/openstack/designate)) `Apache-2.0` `Python`
- [DNSControl](https://docs.dnscontrol.org/) - 使用简单 DSL 同步多个提供商的 DNS。 ([源代码](https://github.com/dnscontrol/dnscontrol)) `MIT` `Go/Docker`
- [DomainMOD](https://domainmod.org) - 在中心位置管理你的域名和其他互联网资产。 ([源代码](https://github.com/domainmod/domainmod)) `GPL-3.0` `PHP`
- [nsupdate.info](https://www.nsupdate.info/) - 动态 DNS 服务。 ([演示](https://www.nsupdate.info/account/register/), [源代码](https://github.com/nsupdate-info/nsupdate.info)) `BSD-3-Clause` `Python`
- [octoDNS](https://github.com/octodns/octodns) - DNS 即代码 - 管理多提供商 DNS 的工具。 `MIT` `Python`
- [Poweradmin](https://www.poweradmin.org/) - PowerDNS 服务器的 Web 控制面板。 ([源代码](https://github.com/poweradmin/poweradmin)) `GPL-3.0` `PHP`
- [SPF Toolbox](https://spftoolbox.com) - 用于查询 SPF、MX、Whois 等 DNS 记录的应用。 ([源代码](https://github.com/charlesabarnes/SPFtoolbox)) `MIT` `PHP`


### DNS - 服务器

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[DNS](https://en.wikipedia.org/wiki/Name_server) 服务器。

- [Bind](https://www.isc.org/bind/) - 多功能、经典、完整的名称服务器软件。 ([源代码](https://gitlab.isc.org/isc-projects/bind9)) `MPL-2.0` `C`
- [CoreDNS](https://coredns.io/) - 灵活的 DNS 服务器。 ([源代码](https://github.com/coredns/coredns)) `Apache-2.0` `Go`
- [djbdns](https://cr.yp.to/djbdns.html) - 一组 DNS 应用，包括 tinydns。 ([源代码](https://salsa.debian.org/debian/djbdns)) `CC0-1.0` `C`
- [dnsmasq](https://www.thekelleys.org.uk/dnsmasq/doc.html) - 为小型网络提供 DNS、DHCP、路由通告和网络引导等基础设施。 ([源代码](https://thekelleys.org.uk/gitweb/?p=dnsmasq.git;a=tree)) `GPL-2.0` `C`
- [Knot](https://www.knot-dns.cz/) - 高性能权威 DNS 服务器。 ([源代码](https://gitlab.nic.cz/knot/knot-dns)) `GPL-3.0` `C`
- [NSD](https://www.nlnetlabs.nl/projects/nsd/about/) - 以速度、可靠性、稳定性和安全性为目标开发的权威 DNS 名称服务器。 ([源代码](https://github.com/NLnetLabs/nsd)) `BSD-3-Clause` `C`
- [PowerDNS Authoritative Server](https://doc.powerdns.com/authoritative/) - 支持多种后端的多功能名称服务器。 ([源代码](https://github.com/PowerDNS/pdns)) `GPL-2.0` `C++`
- [Unbound](https://nlnetlabs.nl/projects/unbound/about/) - 支持验证、递归和缓存的 DNS 解析器。 ([源代码](https://github.com/NLnetLabs/unbound)) `BSD-3-Clause` `C`
- [Yadifa](https://www.yadifa.eu/) - 由 .eu 从零开发，简洁、小巧、轻量且符合 RFC 的名称服务器实现。 ([源代码](https://github.com/yadifa/yadifa)) `BSD-3-Clause` `C`


### IT 资产管理

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

IT [资产管理](https://en.wikipedia.org/wiki/Asset_management) 软件。

- [GLPI](https://www.glpi-project.org/) - 信息资源管理器，带有额外的管理界面。 ([源代码](https://github.com/glpi-project/glpi)) `GPL-3.0` `PHP`
- [OCS Inventory NG](https://ocsinventory-ng.org/) - 适用于 IT 部门所有设备的资产管理与部署解决方案。 ([源代码](https://github.com/OCSInventory-NG)) `GPL-2.0` `PHP/Perl`
- [openDCIM](https://opendcim.org/) - GPL v3 授权的数据中心资产管理（DCIM）工具。 ([演示](https://opendcim.org/demo.html), [源代码](https://github.com/opendcim/openDCIM)) `GPL-3.0` `PHP/JavaScript`
- [OpenUEM](https://openuem.eu) - IT 资产和库存管理平台。 ([源代码](https://github.com/open-uem/openuem-console)) `GPL-3.0` `Docker`
- [OPSI](https://www.opsi.org) - Linux 和 Windows 的硬件/软件清单、客户端管理、部署和补丁。 ([源代码](https://github.com/opsi-org/)) `GPL-3.0/AGPL-3.0` `OVF/Python`
- [Rackpad](https://rackpad.net) - IT 资产和库存管理平台。 ([源代码](https://github.com/Kobii-git/rackpad)) `GPL-3.0` `Docker`
- [RackTables](https://racktables.org/) - 数据中心和机房资产管理，如硬件资产、网络地址、机架空间、网络配置等文档化。 ([演示](https://www.racktables.org/demo.php), [源代码](https://github.com/RackTables/racktables)) `GPL-2.0` `PHP`
- [Ralph](https://github.com/allegro/ralph) - 适用于大型数据中心和小型局域网的资产管理、DCIM 和 CMDB 系统。 ([演示](https://github.com/allegro/ralph#live-demo)) `Apache-2.0` `Python/Docker`
- [Snipe IT](https://snipeitapp.com/) - 资产与许可证管理软件。 ([源代码](https://github.com/snipe/snipe-it)) `AGPL-3.0` `PHP`
- [Stock Scanner](https://github.com/DR-lin-eng/stock-scanner) - IT 资产和库存管理平台。 `MIT` `Docker`


### PaaS

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[平台即服务（PaaS）](https://en.wikipedia.org/wiki/Platform_as_a_service) 软件允许用户无需构建和维护底层基础设施即可部署、运行和管理计算平台及应用。也包括[无服务器计算](https://en.wikipedia.org/wiki/Serverless_computing)和[函数即服务（FaaS）](https://en.wikipedia.org/wiki/Function_as_a_service)软件。

- [CapRover](https://caprover.com/) - 几分钟内搭建自己的 PaaS。 ([演示](https://captain.server.demo.caprover.com/#/login), [源代码](https://github.com/caprover/caprover)) `Apache-2.0` `Docker/Node.js`
- [Coolify](https://coolify.io/) - 开源自托管 Heroku/Netlify 替代方案。 ([源代码](https://github.com/coollabsio/coolify)) `Apache-2.0` `Docker`
- [Dokku](https://dokku.com/) - 开源 PaaS（Heroku 替代）。 ([源代码](https://github.com/dokku/dokku)) `MIT` `Docker/Shell/Go/deb`
- [Dokploy](https://dokploy.com) - 开源 PaaS 平台（Vercel/Heroku 替代品）。支持多服务器部署、Docker Compose、数据库管理和实时监控。 ([源代码](https://github.com/Dokploy/dokploy)) `Apache-2.0` `TypeScript/Docker`
- [fx by metrue](https://github.com/metrue/fx) - 让你在自有服务器上轻松实现 FaaS 的工具。 `MIT` `Go`
- [Kubero](https://www.kubero.dev/) - 基于 Kubernetes 的自托管 Heroku PaaS 替代，支持 GitOps。 ([演示](https://demo.kubero.dev/), [源代码](https://github.com/kubero-dev/kubero)) `GPL-3.0` `K8S/Node.js/Go`
- [Nhost](https://nhost.io/) - GraphQL 的 Firebase 替代方案，几分钟内配置好数据库和后端。 ([源代码](https://github.com/nhost/nhost)) `MIT` `Docker/Node.js/Go`
- [OpenFaaS](https://www.openfaas.com/) - Docker 和 Kubernetes 的无服务器函数平台。 ([源代码](https://github.com/openfaas/faas)) `MIT` `Go`
- [Parse Server](https://parseplatform.org) - 开源 BaaS 平台（Firebase 替代品）。提供 REST/GraphQL API、推送通知、文件存储和社交登录。 ([源代码](https://github.com/parse-community/parse-server)) `BSD-3-Clause` `Node.js/Docker`
- [Tau](https://taubyte.com) - 轻松构建云计算平台，支持无服务器 WebAssembly、前端托管、CI/CD、对象存储、K/V 数据库和消息队列。 ([源代码](https://github.com/taubyte/tau)) `BSD-3-Clause` `Go/Rust/Docker`
- [Trusted-CGI](https://github.com/reddec/trusted-cgi) - 轻量级自托管 lambda/应用/cgi/无服务器函数平台。 `MIT` `Go/deb/Docker`


### RSS 阅读器

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[新闻聚合器](https://en.wikipedia.org/wiki/News_aggregator)，也称为订阅聚合器、订阅阅读器、新闻阅读器、[RSS](https://en.wikipedia.org/wiki/RSS)阅读器，是一种将网页内容（如报纸/博客/视频博客/播客）集中在一个位置以便轻松查看的应用程序。

- [Bookheaven.reader](https://github.com/BookHeaven/BookHeaven.Reader) - BookHeaven Reader is an ebook reader app developed for Android e-ink readers (although it can work on any Android device) with the ability to 连接 to a BookHeaven 服务器 instance to 下载 ebooks, fonts and 同步 reading progress. `MIT` `HTML`
- [Bubo Reader](https://github.com/georgemandis/bubo-rss) - 非常极简的 RSS 阅读器。 ([演示](https://bubo-rss-demo.netlify.app/)) `MIT` `Node.js`
- [Comics Reader](https://github.com/onigoetz/Comics-Reader) - 在平板上阅读漫画扫描件！ `MIT` `JavaScript`
- [CommaFeed](https://www.commafeed.com/) - 受Google Reader启发的自托管RSS阅读器。 ([演示](https://www.commafeed.com/#/app/category/all), [源代码](https://github.com/Athou/commafeed)) `Apache-2.0` `Java/Docker`
- [Extensions](https://github.com/FreshRSS/Extensions) - Extensions 是一个自托管的  应用。 `MIT` `Docker`
- [Feedbin](https://feedbin.com) - RSS 订阅和新闻阅读器。 数据库管理和查询工具。 电子书和阅读管理平台。 ([源代码](https://github.com/feedbin/feedbin)) `GPL-3.0` `Docker`
- [Feedcraft](https://github.com/Colin-XKL/FeedCraft) - Feedcraft 是一个自托管的  应用。 `MIT` `Docker`
- [Feedlynx](https://github.com/wezm/feedlynx) - RSS 订阅和新闻阅读器。 `Apache-2.0` `Docker`
- [Feedme](https://github.com/Seanium/FeedMe) - Feedme 是一个自托管的  应用。 `MIT` `Docker`
- [Feeds Fun](https://feeds.fun/) - 带标签、评分和 AI 的新闻阅读器。 ([源代码](https://github.com/Tiendil/feeds.fun)) `BSD-3-Clause` `Python`
- [FreshRSS](https://freshrss.org/) - 可自托管的 RSS 聚合器。 ([演示](https://demo.freshrss.org/i/), [源代码](https://github.com/FreshRSS/FreshRSS)) `AGPL-3.0` `PHP/Docker`
- [Fusion](https://github.com/0x2E/fusion) - 轻量级的 RSS 聚合器和阅读器。 `MIT` `Go/Docker`
- [Goeland](https://github.com/slurdge/goeland) - 将任意 RSS/Atom 订阅源转换为精美的电子邮件摘要。 `MIT` `Go/Docker`
- [html2rss](https://html2rss.github.io/web-application/) - RSS 订阅和新闻阅读器。 ([源代码](https://github.com/html2rss/html2rss-web)) `GPL-3.0` `Docker`
- [JARR](https://1pxsolidblack.pl/jarr-en.html) - JARR（Just Another RSS Reader）是一个基于Web的新闻聚合器和阅读器（是Newspipe的分支）。 ([演示](https://www.jarr.info/), [源代码](https://github.com/jaesivsm/JARR)) `AGPL-3.0` `Docker/Python`
- [Kill-the-Newsletter](https://kill-the-newsletter.com) - RSS 订阅和新闻阅读器。 AI 驱动的智能应用和智能体平台。 ([源代码](https://github.com/leafac/kill-the-newsletter)) `GPL-3.0` `Docker`
- [Koodo Reader](https://github.com/troyeguo/koodo-reader) - Koodo Reader 是一个自托管的  应用。 `MIT` `Docker`
- [Koreader](https://github.com/koreader/koreader) - 支持 PDF、DjVu、EPUB、FB2 等多种格式的电子书阅读应用，可运行于 Cervantes、Kindle、Kobo、PocketBook 和 Android 设备。 `MIT` `Lua`
- [Kriss Feed](https://github.com/tontof/kriss_feed) - 简单而智能（或愚蠢）的Feed阅读器。 `CC0-1.0` `PHP`
- [Leed](https://github.com/LeedRSS/Leed) - 极简 RSS 聚合器（Leed 即 Light Feed）。 `AGPL-3.0` `PHP`
- [LetterFeed](https://github.com/LeonMusCoden/LetterFeed) - RSS 订阅和新闻阅读器。 AI 驱动的智能应用和智能体平台。 `GPL-3.0` `Docker`
- [Librum Server](https://github.com/Librum-Reader/Librum-Server) - The Librum 服务器。 `MIT` `C#`
- [Miniflux](https://miniflux.app/) - 极简新闻阅读器。 ([源代码](https://github.com/miniflux/v2)) `Apache-2.0` `Go/deb/Docker`
- [Mrrss](https://github.com/WCY-dt/MrRSS) - Mrrss 是一个自托管的  应用。 `MIT` `Docker`
- [NewsBlur](https://www.newsblur.com/) - 个人新闻阅读器，将人们聚集在一起讨论世界。一种古老乐器的新声音。 ([源代码](https://github.com/samuelclay/NewsBlur)) `MIT` `Python`
- [Newsnow](https://github.com/ourongxing/newsnow) - Newsnow 是一个自托管的  应用。 `MIT` `Docker`
- [Newspipe](https://git.sr.ht/~cedric/newspipe) - 网页新闻阅读器。 ([演示](https://www.newspipe.org/signup)) `AGPL-3.0` `Python`
- [Nextcloud News](https://apps.nextcloud.com/apps/news) - RSS 订阅和新闻阅读器。 电子书和阅读管理平台。 ([源代码](https://github.com/nextcloud/news)) `GPL-3.0` `Docker`
- [OpenReader](https://docs.openreader.richardr.dev/) - EPUB、PDF、DOCX、MD 和 TXT 文件的文本转语音文档阅读器。使用高质量 TTS 实时朗读文档，或提取有声书。 ([源代码](https://github.com/richardr1126/openreader)) `MIT` `Docker`
- [reader](https://github.com/lemon24/reader) - 仅依赖标准库和纯 Python 的订阅阅读器 Web 应用与库（可用于自定义构建）。 `BSD-3-Clause` `Python`
- [Readflow](https://readflow.app) - 轻量级新闻阅读器，拥有现代化界面和功能：全文搜索、自动分类、归档、离线支持和通知。 ([源代码](https://github.com/ncarlier/readflow)) `AGPL-3.0` `Go/Docker`
- [Refeed](https://github.com/michaelkremenetsky/Refeed) - RSS 订阅和新闻阅读器。 电子书和阅读管理平台。 `MIT` `Docker`
- [RSS-Bridge](https://github.com/RSS-Bridge/rss-bridge) - 为没有提供 RSS/ATOM 订阅的网站生成相应的订阅源。 `Unlicense` `PHP/Docker`
- [Rss Funnel](https://github.com/shouya/rss-funnel) - Rss Funnel 是一个自托管的  应用。 `MIT` `Docker`
- [RSS Monster](https://github.com/pietheinstrengholt/rssmonster) - 易用的基于 Web 的 RSS 聚合与阅读器，兼容 Fever API（Google Reader 的替代方案）。 `MIT` `PHP`
- [Rss](https://github.com/ssddanbrown/rss) - Rss 是一个自托管的  应用。 `MIT` `Docker`
- [RSS2EMail](https://github.com/rss2email/rss2email) - 获取 RSS/Atom 源并将新内容推送到任意邮箱，支持 OPML。 `GPL-2.0` `Python/deb`
- [RSSBox](https://rssbox.app) - RSS 订阅和新闻阅读器。 ([源代码](https://github.com/versun/RSSBox)) `GPL-3.0` `Docker`
- [RSSHub](https://docs.rsshub.app) - 易用且可扩展的 RSS 聚合器，几乎可以为所有内容生成 RSS 源，从社交媒体到高校部门均可覆盖。 ([演示](https://rsshub.app), [源代码](https://github.com/DIYgod/RSSHub)) `MIT` `Node.js/Docker`
- [Rsspub](https://github.com/harshit181/RSSPub) - Rsspub 是一个自托管的  应用。 `MIT` `Docker`
- [Selfoss](https://selfoss.aditu.de/) - 新型多用途 RSS 阅读器、实时流、混搭、聚合 Web 应用程序。 ([源代码](https://github.com/fossar/selfoss)) `GPL-3.0` `PHP`
- [Send2ereader](https://github.com/daniel-j/send2ereader) - Send2ereader 是一个自托管的  应用。 `MIT` `Docker`
- [Sprout Track](https://www.sprout-track.com) - RSS 订阅和新闻阅读器。 ([源代码](https://github.com/Oak-and-Sprout/sprout-track)) `GPL-3.0` `Docker`
- [Stringer](https://github.com/stringer-rss/stringer) - 仍在开发中的反社交 RSS 阅读器。 `MIT` `Ruby`
- [Tiny Tiny RSS](https://tt-rss.org) - 基于 Web 的新闻源（RSS/Atom）阅读与聚合工具。 ([源代码](https://github.com/tt-rss/tt-rss)) `GPL-3.0` `Docker/PHP`
- [TinyFeed](https://feed.lovergne.dev/) - 使用简单 CLI 从多个订阅源生成静态 HTML 页面。 ([演示](https://feed.lovergne.dev/demo), [源代码](https://github.com/TheBigRoomXXL/tinyfeed)) `MIT` `Go/Docker`
- [Ttrss](https://github.com/framasoft/ttrss) - Ttrss 是一个自托管的  应用。 `MIT` `Docker`
- [Upvote RSS](https://www.upvote-rss.com/) `⚠` - 从 Reddit、Hacker News、Lemmy、Mbin 等生成丰富的 RSS 源。 ([演示](https://www.upvote-rss.com/), [源代码](https://github.com/johnwarne/upvote-rss)) `MIT` `Docker/PHP`
- [Wewe Rss](https://github.com/cooderl/wewe-rss) - Wewe Rss 是一个自托管的  应用。 `MIT` `Docker`
- [Yarr](https://github.com/nkanaev/yarr) - Yarr（yet another rss reader）是一个基于 Web 的订阅聚合器，既可作为桌面应用，也可作为个人服务器使用。 `MIT` `Go`
- [Zenfeed](https://github.com/glidea/zenfeed) - Zenfeed 是一个自托管的  应用。 `MIT` `Docker`


### URL 缩短服务

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[URL 缩短](https://en.wikipedia.org/wiki/URL_shortening)是将 [URL](https://en.wikipedia.org/wiki/Uniform_Resource_Locator) 缩短以使其更短而仍然指向所需页面的操作。在托管之前，请查看 [URL 缩短服务的缺点](https://en.wikipedia.org/wiki/URL_shortening#Disadvantages)。

- [Awesome](https://github.com/YOURLS/awesome) - 网址缩短和链接管理服务。 `MIT` `Docker`
- [bit](https://github.com/sjdonado/bit) - 快速、轻量、资源高效、编译型的 URL 缩短器。 `MIT` `Docker/Crystal`
- [Chhoto URL](https://chhoto.link) - 简单、极其快速且没有臃肿的 URL 缩短工具（simply-shorten 的分支）。 ([演示](https://github.com/SinTan1729/chhoto-url?tab=readme-ov-file#demo), [源代码](https://github.com/SinTan1729/chhoto-url), [客户端](https://github.com/SinTan1729/chhoto-url/blob/main/TOOLS.md)) `MIT` `Rust/Docker`
- [clink](https://git.crueter.xyz/crueter/clink) - 一个超轻量的链接缩短服务，采用纯 C 语言编写，专注于小型可执行文件、可移植性和易配置性。 ([演示](https://short.crueter.xyz)) `AGPL-3.0` `C`
- [Dub](https://dub.co) - 开源链接管理平台，支持短链接创建和分析。 ([源代码](https://github.com/dubinc/dub)) `GPL-3.0` `Docker`
- [Fli.so](https://Fli.so) - 网址缩短服务。 ([源代码](https://github.com/thisuxhq/fli.so)) `MIT` `Docker`
- [Flink](https://gitlab.com/rtraceio/web/flink) - 创建二维码、可嵌入的链接预览以及网站的元数据抓取/爬取。 ([演示](https://flink.is)) `MIT` `Docker`
- [Kutt](https://kutt.to) - 现代化短链接服务，支持自定义域名和自定义短链。 ([演示](https://kutt.to), [源代码](https://github.com/thedevs-network/kutt)) `MIT` `Node.js/Docker`
- [Marreta](https://marreta.link) - 网址缩短和链接管理服务。 ([源代码](https://github.com/manualdousuario/marreta)) `GPL-3.0` `Docker`
- [nah.pet](https://github.com/heyitswit/nah.pet) - 轻量简单的网址缩短服务，可作为 TinyURL、YOURLS、Shlink 的替代品。 `MIT` `Node.js/Docker`
- [re:Director](https://re-director.github.io/) - 简单的域名重定向管理工具。 ([源代码](https://github.com/re-Director/re-director)) `Apache-2.0` `Java/Docker`
- [Redirecterr](https://github.com/varthe/Redirecterr) - 网址缩短和链接管理服务。 `Apache-2.0` `Docker`
- [rs-short](https://git.42l.fr/42l/rs-short) - 用 Rust 编写的轻量级短链接服务，具备缓存、防垃圾机器人和钓鱼检测等功能。 ([演示](https://s.42l.fr/)) `MPL-2.0` `Rust`
- [Shlink](https://shlink.io) - 具有 REST API 和命令行界面的 URL 缩短服务。包括官方的渐进式 Web 应用和 Docker 镜像。 ([源代码](https://github.com/getshlink/shlink), [客户端](https://shlink.io/apps)) `MIT` `PHP/Docker`
- [Simple-URL-Shortener](https://github.com/azlux/Simple-URL-Shortener) - KISS URL缩短服务，支持公共或私有（需要帐户）。简约轻便，无依赖。 ([演示](https://u.azlux.fr)) `MIT` `PHP`
- [Sink](https://Sink.Cool) - 简洁高效的网址缩短服务。 ([源代码](https://github.com/miantiao-me/Sink)) `GPL-3.0` `Docker`
- [SuperBin](https://github.com/Zhoros/SuperBin) - 网址缩短服务。 代码片段和文本分享工具。 `GPL-3.0` `Docker`
- [YOURLS](https://yourls.org/) - 一组 PHP 脚本，用于运行自己的 URL 缩短服务。功能包括密码保护、URL 自定义、书签工具、统计、API、插件、jsonp。 ([源代码](https://github.com/YOURLS/YOURLS)) `MIT` `PHP`


### Web 服务器

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

Web 服务器和反向代理。[Web 服务器](https://en.wikipedia.org/wiki/Web_server) 是一款通过 [HTTP](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol)（用于分发网页内容的网络协议）或其安全变体 [HTTPS](https://en.wikipedia.org/wiki/HTTPS) 接受请求的软件及底层硬件。[反向代理](https://en.wikipedia.org/wiki/Reverse_proxy) 是一种代理服务器，对任何客户端而言看似普通的 Web 服务器，但实际上仅作为中介，将请求转发给一个或多个普通 Web 服务器。

_相关: [代理](#代理)_

- [Algernon](https://algernon.roboticoverlords.org/) - 小型自包含的纯 Go Web 服务器，支持 Lua、Markdown、HTTP/2、QUIC、Redis 和 PostgreSQL。 ([源代码](https://github.com/xyproto/algernon)) `BSD-3-Clause` `Go/Docker`
- [Apache HTTP Server](https://httpd.apache.org/) - 安全、高效且可扩展的服务器，提供与当前 HTTP 标准同步的 HTTP 服务。 ([源代码](https://svn.apache.org/repos/asf/httpd/httpd/trunk/)) `Apache-2.0` `C/deb/Docker`
- [BunkerWeb](https://www.bunkerweb.io) - 下一代 Web 应用防火墙 (WAF)，可保护您的 Web 服务。 ([演示](https://demo.bunkerweb.io), [源代码](https://github.com/bunkerity/bunkerweb), [客户端](https://docs.bunkerweb.io/latest/plugins/)) `AGPL-3.0` `deb/Docker/K8S/Python`
- [Caddy](https://caddyserver.com/) - 强大、企业级、开源的 Web 服务器，支持自动 HTTPS。 ([源代码](https://github.com/caddyserver/caddy)) `Apache-2.0` `Go/deb/Docker`
- [Ferron](https://ferron.sh/) - 用 Rust 编写的快速、内存安全的 Web 服务器。 ([源代码](https://github.com/ferronweb/ferron)) `MIT` `Rust/Docker/deb`
- [go-doxy](https://github.com/yusing/godoxy) - 轻量、简单且高性能的反向代理，带有 WebUI、Docker 集成，可根据流量自动关闭/启动容器。 `MIT` `Docker/Go`
- [Lighttpd](https://www.lighttpd.net/) - 安全、快速、符合规范且非常灵活的 web 服务器，经过优化，适用于高性能环境。 ([源代码](https://git.lighttpd.net/lighttpd/lighttpd1.4)) `BSD-3-Clause` `C/deb/Docker`
- [Nginx Proxy Manager](https://nginxproxymanager.com/) - 用于管理 Nginx 代理主机的 Docker 容器，具有简洁而强大的界面。 ([源代码](https://github.com/NginxProxyManager/nginx-proxy-manager)) `MIT` `Docker`
- [NGINX](https://nginx.org/en/) - HTTP 和反向代理服务器、邮件代理服务器以及通用的 TCP/UDP 代理服务器。 ([源代码](https://github.com/nginx/nginx)) `BSD-2-Clause` `C/deb/Docker`
- [Pangolin](https://digpangolin.com/) - 身份感知的隧道反向代理，具有仪表盘 UI、访问控制和基于 WireGuard 的隧道（Cloudflare Tunnel、Tailscale 的替代品）。 ([源代码](https://github.com/fosrl/pangolin)) `AGPL-3.0` `Docker`
- [Pomerium](https://www.pomerium.io) - 具备身份感知能力的反向代理，是现已过时的 oauth_proxy 的后继者。它会在将请求代理到后端之前插入 OAuth 步骤，从而可以安全地将自己的网站暴露到公网。 ([源代码](https://github.com/pomerium/pomerium)) `Apache-2.0` `Go/Docker`
- [SafeLine](https://waf.chaitin.com/) - Web 应用防火墙/反向代理，用于保护你的 Web 应用免受攻击和利用。 ([演示](https://demo.waf.chaitin.com/), [源代码](https://github.com/chaitin/SafeLine)) `GPL-3.0` `Docker`
- [Static Web Server](https://static-web-server.net/) - 跨平台、高性能且异步的静态文件服务 Web 服务器。 ([源代码](https://github.com/static-web-server/static-web-server)) `Apache-2.0/MIT` `Rust/Docker`
- [SWAG (Secure Web Application Gateway)](https://github.com/linuxserver/docker-swag) - Nginx webserver 和带有 PHP 支持的反向代理，内置 Certbot（Let's Encrypt）客户端和 fail2ban 集成。 `GPL-3.0` `Docker`
- [Traefik](https://traefik.io/) - HTTP 反向代理和负载均衡器，使微服务部署变得简单。 ([源代码](https://github.com/traefik/traefik)) `MIT` `Go/Docker`
- [UUSEC WAF](https://waf.uusec.com/) - 行业领先的高性能、AI 与语义技术 Web 应用防火墙和 API 安全网关（nginx 分支）。 ([源代码](https://github.com/Safe3/uusec-waf)) `GPL-3.0` `C/Lua/Docker`
- [Vinyl Cache](https://vinyl-cache.org/) - Web 应用加速器/缓存型 HTTP 反向代理（前身为 Varnish）。 ([源代码](https://code.vinyl-cache.org/vinyl-cache/vinyl-cache)) `BSD-2-Clause` `Go/deb/Docker`
- [Zoraxy](https://zoraxy.aroz.org/) - 通用的 HTTP 反向代理和转发工具。 ([源代码](https://github.com/tobychui/zoraxy)) `AGPL-3.0` `Go/Docker`


### 个人仪表板

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

用于访问信息和应用程序的仪表板。

_相关: [监控和状态页面](#监控和状态页面), [书签和链接分享](#书签和链接分享)_

- [Compass](https://adinhodovic.github.io/compass/) - 面向服务、仪表板和文档的导航页，可从 Docker、Kubernetes、Tailscale 等来源自动发现服务。 ([源代码](https://github.com/adinhodovic/compass)) `Apache-2.0` `Go/Docker/K8S`
- [Dashboard Icons](https://github.com/walkxhub/dashboard-icons) - 自托管仪表板。 `MIT` `Docker`
- [Dasherr](https://github.com/erohtar/Dasherr) - A minimal and 轻量级 仪表板 for your 自托管 services (and bookmarks)。 `MIT` `JavaScript/Docker`
- [Dashlet](https://github.com/jaberio/dashlet) - 轻量级 仪表板 for small apps。 `MIT` `JavaScript/Docker`
- [DashLit](https://dashlit.cwec.dev/) - DashLit is 自托管 startpage for your 服务器. ([源代码](https://github.com/codewec/dashlit)) `MIT` `TypeScript`
- [Dashmachine](https://github.com/rmountjoy92/DashMachine) - 应用仪表板和起始页。 `MIT` `Docker`
- [Dashy](https://dashy.to/) - 针对您的家庭实验室（homelab）的功能丰富的主页，带有简单的 YAML 配置。 ([演示](https://demo.dashy.to/), [源代码](https://github.com/lissy93/dashy)) `MIT` `Node.js/Docker`
- [Fenrus](https://github.com/revenz/Fenrus) - Fenrus 是一个自托管的  应用。 `GPL-3.0` `Docker`
- [Flame](https://github.com/pawelmalak/flame) - 自托管的起始页仪表板。可轻松管理应用链接、书签和服务器状态概览。 `MIT` `TypeScript/Docker`
- [Glance](https://github.com/glanceapp/glance) - 高度可定制的仪表板，将所有订阅聚合到一个界面。 `AGPL-3.0` `Docker/Go`
- [gobookmarks](https://github.com/arran4/gobookmarks) - 显示存储在 GitHub、GitLab 或本地 Git 中的书签的登录页面。 `AGPL-3.0` `Go/Docker`
- [Heimdall](https://heimdall.site/) - 优雅地整理所有网页应用的解决方案。 ([源代码](https://github.com/linuxserver/Heimdall)) `MIT` `PHP`
- [Homarr iFrames](https://github.com/diogovalentte/homarr-iframes) - 现代化自托管仪表板。 `GPL-3.0` `Docker`
- [Homarr](https://homarr.dev) - 时尚现代的仪表板，具有多种集成和基于网页的配置。 ([源代码](https://github.com/homarr-labs/homarr)) `MIT` `Docker/Node.js`
- [Homepage by gethomepage](https://github.com/gethomepage/homepage) - 高度可定制的主页（或起始页/应用仪表板），支持 Docker 和服务 API 集成。 `GPL-3.0` `Docker/Node.js`
- [Homepage by tomershvueli](https://github.com/tomershvueli/homepage) - 简单、独立、自托管的PHP页面，是您访问服务器和互联网的窗口。 `MIT` `PHP`
- [Homepage](https://gethomepage.dev) - 高度可定制的应用仪表板起始页，支持 Docker 和服务 API 自动集成。 ([源代码](https://github.com/gethomepage/homepage)) `GPL-3.0` `Node.js/Docker`
- [Homer](https://github.com/homer-dashboard/homer) - 一个极其简单的静态主页，用于展示你的服务器服务，支持简单的 YAML 配置和连通性检查。 ([演示](https://homer-demo.netlify.app)) `Apache-2.0` `Docker/K8S/Node.js`
- [Hubleys](https://github.com/knrdl/hubleys-dashboard) - 个人仪表板，通过中心化的 YAML 配置为多个用户组织链接。 `MIT` `Docker`
- [Laravel Admin Sortable](https://github.com/xiaoxuan6/laravel-admin-sortable) - 个人起始页和服务仪表板。 `MIT` `Docker`
- [LinkStack](https://linkstack.org/) - 将您所有的社交媒体平台链接集中在一个页面上，通过直观、易于使用的用户/管理界面进行定制（是Linktree和Manylink的替代品）。 ([演示](https://linksta.cc/), [源代码](https://github.com/LinkStackOrg/LinkStack)) `AGPL-3.0` `PHP/Docker`
- [LittleLink](https://littlelink.io/) - 简洁的个人主页链接工具，提供 100+ 品牌按钮（Linktree 的替代品）。 ([演示](https://littlelink.io/), [源代码](https://github.com/sethcottle/littlelink)) `MIT` `JavaScript`
- [Mafl](https://mafl.hywax.space/) - 极简灵活的个人主页。 ([源代码](https://github.com/hywax/mafl)) `MIT` `Docker/Node.js`
- [Nimbus](https://nimbus.turboot.com/) - 支持拖放的现代化家庭实验室仪表板，提供可视化编辑器和简单配置。 ([演示](https://nimbus.turboot.com/), [源代码](https://github.com/Turbootzz/Nimbus)) `AGPL-3.0` `Docker`
- [Organizr](https://github.com/causefx/Organizr) - 自托管服务的统一仪表板，可集中管理和访问所有服务。 `GPL-3.0` `Docker`
- [Personal Management System](https://volmarg.github.io/) - 组织日常生活的必需品，从简单的待办事项和笔记到付款和日程安排。 ([演示](https://github.com/Volmarg/personal-management-system#documentation--demo), [源代码](https://github.com/Volmarg/personal-management-system)) `MIT` `Docker`
- [portkey](https://portkey.page) - 一个简洁的 Web 门户，可作为启动页展示链接与 URL 集合，同时支持添加自定义页面，且全部通过单个配置文件进行管理。 ([演示](https://demo.portkey.page), [源代码](https://github.com/kodehat/portkey)) `AGPL-3.0` `Go/Docker`
- [ryot](https://github.com/ignisda/ryot) - 跟踪你生活的各个方面——媒体、健身等。 ([演示](https://github.com/IgnisDa/ryot?tab=readme-ov-file#-demo)) `GPL-3.0` `Docker`
- [Starbase 80](https://github.com/notclickable-jordan/starbase-80) - 一个简单的主页，具有iPad风格的应用程序网格，适用于移动设备和桌面。只需一个JSON配置文件。 `MIT` `Docker`
- [Your Spotify](https://github.com/Yooooomi/your_spotify) `⚠` - 允许您记录Spotify播放活动，并通过Web应用程序提供有关它们的统计信息。 `MIT` `Node.js/Docker`


### 书签和链接分享

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

软件允许用户添加、注释、编辑和分享[网络文档](https://en.wikipedia.org/wiki/Bookmark_(digital))的书签。

_相关: [个人仪表板](#个人仪表板)_

- [Anylink](https://github.com/bjdgyc/anylink) - 书签收藏和链接管理工具。 `MIT` `Docker`
- [Betula](https://joinbetula.org) - 支持 Fediverse 联合的单用户书签管理器，带有存档功能。 ([源代码](https://codeberg.org/bouncepaw/betula)) `AGPL-3.0` `Go`
- [Buku](https://github.com/jarun/Buku) - 强大的书签管理器和个人文本迷你网页。 `GPL-3.0` `Python/deb`
- [Digibunch](https://ladigitale.dev/digibunch/#/) - 创建链接捆绑，与您的学员或同事分享。 ([演示](https://ladigitale.dev/digibunch/#/b/5f67b12092b60), [源代码](https://codeberg.org/ladigitale/digibunch)) `AGPL-3.0` `Node.js/PHP`
- [Espial](https://github.com/jonschoning/espial) - 支持多用户账户的基于 Web 的书签服务器。 `AGPL-3.0` `Haskell`
- [Faridoon](https://jamesread.github.io/Faridoon/) - 即时通讯和社交平台。 ([源代码](https://github.com/jamesread/Faridoon)) `GPL-3.0` `Docker`
- [Faved](https://faved.to/) - 精心设计的书签管理器，结合强大的标签、即时搜索和简洁无干扰的界面，专为大型收藏和高效工作流优化。 ([演示](https://demo.faved.to/), [源代码](https://github.com/denho/faved)) `MIT` `Docker`
- [Firefox Account Server](https://mozilla-services.readthedocs.io/en/latest/howtos/run-fxa.html) - 自己托管 Firefox 账户服务器。 ([源代码](https://github.com/mozilla/fxa)) `MPL-2.0` `Node.js/Java`
- [GitSave](https://github.com/TimWitzdam/GitSave) - 日历和日程管理服务。 `Apache-2.0` `Docker`
- [Grimoire](https://github.com/goniszewski/grimoire) - 书签收藏和链接管理工具。 电子书和阅读管理平台。 `MIT` `Docker`
- [It's MyTabs](https://github.com/louislam/its-mytabs) - 书签收藏和链接管理工具。 `GPL-3.0` `Docker`
- [Jelu](https://bayang.github.io/jelu-web) - 已读和待读书单追踪器。 ([源代码](https://github.com/bayang/jelu)) `MIT` `Java/Docker`
- [Journiv](https://www.journiv.com) - 书签收藏和链接管理工具。 ([源代码](https://github.com/journiv/journiv-app)) `GPL-3.0` `Docker`
- [Karakeep](https://karakeep.app/) - 一款为数据控打造、带有 AI 功能的“一切皆可收藏”应用。 ([演示](https://try.karakeep.app/signin), [源代码](https://github.com/karakeep-app/karakeep)) `AGPL-3.0` `Docker`
- [Kisslists](https://github.com/vincent/kisslists) - 书签收藏和链接管理工具。 `MIT` `Docker`
- [LinkAce](https://www.linkace.org/) - 书签存档工具，支持自动备份至互联网档案馆、链接监控和完整的 REST API。可通过 Docker 或简单的 PHP 应用方式安装。 ([演示](https://demo.linkace.org/guest/links), [源代码](https://github.com/Kovah/LinkAce/)) `GPL-3.0` `Docker/PHP`
- [linkding](https://linkding.link/) - 极简书签管理工具，界面简洁流畅。支持通过 Docker 快速安装，可运行在树莓派上。 ([演示](https://demo.linkding.link/login/), [源代码](https://github.com/sissbruecker/linkding)) `MIT` `Docker`
- [LinkWarden](https://linkwarden.app/) - 书签与存档管理器，用于保存实用链接。 ([源代码](https://github.com/linkwarden/linkwarden)) `MIT` `Docker/Node.js`
- [NeonLink](https://github.com/AlexSciFier/neonlink) - 具有独特设计且可通过 Docker 简单安装的书签服务。 `MIT` `Docker`
- [Pinkary](https://pinkary.com) - 书签收藏和链接管理工具。 ([源代码](https://github.com/pinkary-project/pinkary.com)) `GPL-3.0` `Docker`
- [Pinry](https://pinry.github.io/pinry/) - 图片和链接的收藏与分享板。 ([源代码](https://github.com/pinry/pinry)) `MIT` `Docker`
- [Postmarks](https://postmarks.glitch.me) - 书签收藏和链接管理工具。 电子书和阅读管理平台。 ([源代码](https://github.com/ckolderup/postmarks)) `GPL-3.0` `Docker`
- [Readeck](https://readeck.org/en/) - 保存你喜欢并想永久保留的网页可读内容。可视为书签管理器和稍后阅读工具。 ([源代码](https://codeberg.org/readeck/readeck), [客户端](https://codeberg.org/readeck/browser-extension)) `AGPL-3.0` `Go/Docker`
- [RSS Librarian](https://www.rsslibrarian.ch/librarian.php) - RSS 订阅和新闻阅读器。 电子书和阅读管理平台。 ([源代码](https://github.com/thefranke/rss-librarian)) `GPL-3.0` `Docker`
- [Servas](https://github.com/beromir/Servas) - 一款自托管的书签管理工具。它支持通过标签、分组和专门用于以后访问的列表进行组织。支持多用户，并提供双因素认证 (2FA)。还提供了适用于 Firefox 和 Chrome 的伴侣浏览器扩展。 ([客户端](https://github.com/beromir/Servas#browser-extensions)) `GPL-3.0` `Docker/Node.js/PHP`
- [Shaarli](https://github.com/shaarli/Shaarli) - 个人、极简、超快、无数据库的书签和链接分享平台。 ([演示](https://demo.shaarli.org)) `Zlib` `PHP/deb`
- [Shiori](https://github.com/go-shiori/shiori) - 使用 Go 构建的简单书签管理器。 `MIT` `Go/Docker`
- [Slash](https://github.com/yourselfhosted/slash) - 开源自托管的书签与链接分享平台。 `GPL-3.0` `Docker`
- [SyncMarks](https://codeberg.org/Offerel/SyncMarks-Webapp) - 从 Edge、Firefox 和 Chromium 同步和管理您的浏览器书签。 ([客户端](https://codeberg.org/Offerel/SyncMarks-Extension)) `AGPL-3.0` `PHP`
- [Ties](https://github.com/raffomania/ties) - 书签收藏和链接管理工具。 电子书和阅读管理平台。 `GPL-3.0` `Docker`


### 人力资源管理（HRM）

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[人力资源管理系统](https://en.wikipedia.org/wiki/Human_resource_management_system)整合了多个系统和流程，以确保轻松管理[人力资源](https://en.wikipedia.org/wiki/Human_resources)、业务流程和数据。

- [admidio](https://www.admidio.org/) - 用于组织和团体网站的用户管理系统。该系统具有灵活的角色模型，可以反映您组织的结构和权限。 ([演示](https://www.admidio.org/demo/), [源代码](https://github.com/Admidio/admidio)) `GPL-2.0` `PHP/Docker`
- [Anchr](https://anchr.io) - 用于互联网小型任务的工具箱，包括书签收集、URL 缩短和（加密）图片上传。 ([源代码](https://github.com/muety/anchr)) `GPL-3.0` `Node.js`
- [Bililive Go](https://github.com/hr3lxphr6j/bililive-go) - 人力资源和员工管理平台。 `MIT` `Docker`
- [Frappe HR](https://frappe.io/hr) - 完整的 HRMS 解决方案，涵盖 13 个不同的模块，包括员工管理、入职、请假、薪资、税务等。 ([源代码](https://github.com/frappe/hrms)) `GPL-3.0` `Docker/Python/Node.js`
- [MintHCM](https://minthcm.org/) - 基于两个流行的业务应用程序SugarCRM Community Edition和SuiteCRM的人力资本管理工具。 ([源代码](https://github.com/minthcm/minthcm)) `AGPL-3.0` `PHP`
- [Orangehrm](https://github.com/jmlcas/orangehrm) - 人力资源和员工管理平台。 `MIT` `Docker`


### 代理

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[代理](https://en.wikipedia.org/wiki/Proxy_server) 是一种服务器应用程序，充当请求资源的客户端与提供该资源的服务器之间的中介。本节介绍正向（即出站）代理。有关反向代理，请参见 Web 服务器部分。

_相关: [Web 服务器](#web-服务器)_

- [13ft Ladder](https://13ft-ladder.vercel.app/) - HTTP 反向代理和流量管理工具。 ([源代码](https://github.com/wasi-master/13ft)) `GPL-3.0` `Docker`
- [Anonymous Overflow](https://aohub.httpjames.space) - HTTP 反向代理和流量管理工具。 ([源代码](https://github.com/httpjamesm/AnonymousOverflow)) `GPL-3.0` `Docker`
- [Apache APISIX](https://apisix.apache.org/) - 云原生高性能 API 网关，支持动态路由、负载均衡、认证、可观测性和 100+ 插件。基于 NGINX 和 etcd 构建。 ([源代码](https://github.com/apache/apisix)) `Apache-2.0` `Lua/Docker`
- [Caddy Proxy Manager](https://host.yt) - 基于 Caddy 的自托管反向代理管理器，Nginx Proxy Manager 的平替方案。支持自动 HTTPS、WAF、GeoIP 过滤和多租户。 ([源代码](https://github.com/host-yt/caddy-proxy-manager)) `MIT` `Go/Docker`
- [CaddyManager](https://github.com/caddymanager/caddymanager) - 自动 HTTPS 的现代化 Web 服务器。 `Apache-2.0` `Docker`
- [Cloudflared](https://github.com/cloudflare/cloudflared) - Cloudflare Tunnel 客户端，用于建立安全隧道。 `GPL-3.0` `Docker`
- [Docker Socket Proxy](https://github.com/Tecnativa/docker-socket-proxy) - HTTP 反向代理和流量管理工具。 容器化部署和管理工具。 `GPL-3.0` `Docker`
- [FlareSolverr](https://github.com/FlareSolverr/FlareSolverr) - 用于绕过 Cloudflare 保护的代理服务器。 `GPL-3.0` `Docker`
- [g3proxy](https://g3-project.readthedocs.io/projects/g3proxy/en/latest/) - 支持代理链、协议检查、MITM 拦截、ICAP 适配和透明代理的前向代理服务器。 ([源代码](https://github.com/bytedance/g3/tree/master/g3proxy)) `Apache-2.0` `Rust/deb`
- [GitProxy](https://git-proxy.finos.org/) - Git 代理，为所有出站 git push 操作应用规则和工作流并确保合规。支持 HTTP/HTTPS 和 SSH 协议，并提供安全扫描与验证。 ([源代码](https://github.com/finos/git-proxy)) `Apache-2.0` `Node.js/Docker`
- [HAProxy](https://www.haproxy.org/) - 高性能 TCP/HTTP 负载均衡器和反向代理，广泛应用于高可用和流量分发场景。 ([源代码](https://git.haproxy.org/?p=haproxy.git;a=tree)) `GPL-2.0` `C/deb/Docker`
- [imagor](https://github.com/cshum/imagor) - 基于 libvips 的快速、安全的图像处理服务器和 Go 库，支持按需缩放、裁剪、滤镜、格式转换和图像合成，具备签名 URL 和流式管道，适用于高并发吞吐。 `Apache-2.0` `Docker`
- [imgproxy](https://imgproxy.net/) - 快速且安全的独立服务器，用于调整和转换远程图片。 ([源代码](https://github.com/imgproxy/imgproxy)) `MIT` `Go/Docker/K8S`
- [Immich Public Proxy](https://github.com/alangrainger/immich-public-proxy) - HTTP 反向代理和流量管理工具。 `GPL-3.0` `Docker`
- [KrakenD](https://www.krakend.io) - HTTP 反向代理和流量管理工具。 ([源代码](https://github.com/krakend/krakend-ce)) `GPL-3.0` `Docker`
- [Mantrae](https://mantrae.pages.dev) - HTTP 反向代理和流量管理工具。 ([源代码](https://github.com/MizuchiLabs/mantrae)) `GPL-3.0` `Docker`
- [Middleware Manager](https://github.com/hhftechnology/middleware-manager) - HTTP 反向代理和流量管理工具。 `GPL-3.0` `Docker`
- [nginx-proxy](https://github.com/nginx-proxy/nginx-proxy) - Docker 容器的自动化反向代理，自动生成 Nginx 配置。 `GPL-3.0` `Docker`
- [Nginx UI](https://nginxui.com) - 基于 Web 的 Nginx 管理界面，支持配置和监控。 ([源代码](https://github.com/0xJacky/nginx-ui)) `GPL-3.0` `Docker`
- [Nginxwebui](https://github.com/cym1102/nginxWebUI) - HTTP 反向代理和流量管理工具。 `MIT` `Docker`
- [NPMplus](https://github.com/ZoeyVid/NPMplus) - HTTP 反向代理和流量管理工具。 `GPL-3.0` `Docker`
- [NPS Enhanced](https://d-jy.net/docs/nps/) - HTTP 反向代理和流量管理工具。 ([源代码](https://github.com/djylb/nps)) `GPL-3.0` `Docker`
- [OAuth2 Proxy](https://oauth2-proxy.github.io/oauth2-proxy) - 为 HTTP 请求提供 OAuth 2.0 认证的反向代理。 ([源代码](https://github.com/oauth2-proxy/oauth2-proxy)) `GPL-3.0` `Docker`
- [Outline Server](https://getoutline.org/) - 代理服务器，为每个访问密钥运行一个Shadowsocks实例，并提供一个REST API来管理访问密钥。 ([源代码](https://github.com/OutlineFoundation/outline-server)) `Apache-2.0` `Docker/Node.js`
- [Privoxy](https://www.privoxy.org) - 一款非缓存的Web代理，具有先进的过滤功能，用于增强隐私、修改网页数据和HTTP头部、控制访问，并去除广告和其他令人讨厌的互联网垃圾。 `GPL-2.0` `C/deb`
- [Remnawave](https://docs.rw) - 基于 Xray-core 的强大代理管理面板，注重简洁易用。提供用户管理、流量统计和订阅链接生成等功能。 ([源代码](https://github.com/remnawave/panel)) `AGPL-3.0` `TypeScript/Docker`
- [Requestly](https://requestly.com/) - HTTP 请求拦截和修改工具，用于调试和测试。 ([源代码](https://github.com/requestly/requestly)) `GPL-3.0` `Docker`
- [Self-Hosted Gateway](https://gethomerun.app) - HTTP 反向代理和流量管理工具。 VPN 和网络安全连接工具。 容器化部署和管理工具。 ([源代码](https://github.com/hintjen/selfhosted-gateway)) `MIT` `Docker`
- [sish](https://github.com/antoniomika/sish) - 通过仅使用SSH实现到本地主机的HTTP(S)/WS(S)/TCP隧道（Serveo/ngrok的替代品）。 `MIT` `Go/Docker`
- [socks5-proxy-server](https://github.com/nskondratev/socks5-proxy-server) - 带有内置身份验证和Telegram机器人的SOCKS5代理服务器，用于用户管理和用户数据使用统计（在按数据量支付时非常方便）。已经Docker化，安装简便。 `Apache-2.0` `Docker`
- [Squid](http://www.squid-cache.org/) - Web缓存代理，支持HTTP、HTTPS、FTP等。通过缓存和重复使用频繁请求的网页，减少带宽并提高响应时间。 ([源代码](https://code.launchpad.net/squid)) `GPL-2.0` `C/deb`
- [Tinyproxy](https://tinyproxy.github.io/) - 轻量级的 HTTP/HTTPS 代理守护程序。 ([源代码](https://github.com/tinyproxy/tinyproxy)) `GPL-2.0` `C/deb`
- [Traefik Manager](https://traefik-manager.xyzlab.dev/) - 现代化反向代理和负载均衡器。 ([源代码](https://github.com/chr0nzz/traefik-manager)) `GPL-3.0` `Docker`
- [Z-Wave JS UI](https://zwave-js.github.io/zwave-js-ui) - HTTP 反向代理和流量管理工具。 物联网设备和智能家居管理平台。 ([源代码](https://github.com/zwave-js/zwave-js-ui)) `GPL-3.0` `Docker`


### 代码粘贴工具

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[Pastebin](https://en.wikipedia.org/wiki/Pastebin)是一种在线内容托管服务，用于分享和存储代码和文本。

- [1time](https://1time.io) - 零知识的一次性秘密分享。可为密码、API 密钥或文件创建一次性链接，在浏览器端加密、明文不会到达服务器，并在允许的查看次数（默认一次）后自动销毁。 ([演示](https://1time.io), [源代码](https://github.com/shingrus/1time.io)) `MIT` `Docker`
- [BinPastes](https://github.com/querwurzel/BinPastes) - 最小化的粘贴板，支持客户端加密、全文搜索和一次性消息。适用于希望简单部署粘贴板的一到少数用户。 `Apache-2.0` `Java`
- [ByteStash](https://github.com/jordan-dalby/ByteStash) - 粘贴板和文件存储服务，具有简单的网络界面。支持语法高亮、可选的用户身份验证和公开共享。 ([演示](https://github.com/jordan-dalby/ByteStash?tab=readme-ov-file#demo)) `GPL-3.0` `Docker`
- [Chiyogami](https://github.com/rhee876527/chiyogami) - 带有 API、客户端加密、用户账户、语法高亮、Markdown 渲染等功能的粘贴板。 ([演示](https://chiyogami.myaddr.dev/)) `BSD-3-Clause` `Docker`
- [dpaste](https://dpaste.org/) - 简单的粘贴板，支持多种文本和代码选项，并提供易记的短网址结果。 ([源代码](https://github.com/DarrenOfficial/dpaste)) `MIT` `Docker/Python`
- [Hasty Paste](https://github.com/enchant97/hasty-paste) - 代码片段和文本分享工具。 `MIT` `Docker`
- [lesma](https://lesma.eu) - 简洁的粘贴应用，兼容浏览器和命令行使用。 ([演示](https://lesma.eu), [源代码](https://gitlab.com/ogarcia/lesma)) `GPL-3.0` `Rust/Docker`
- [Local Content Share](https://github.com/Tanq16/local-content-share) - 在本地网络中存储和分享文本片段及文件。 `MIT` `Docker/Go`
- [MicroBin](https://microbin.eu) - 轻量级 Pastebin 和文件分享服务。 ([源代码](https://github.com/szabodanika/microbin)) `GPL-3.0` `Docker`
- [not-th.re](https://not-th.re) - 简单的粘贴分享平台，具有客户端加密功能，配备 Monaco 浏览器代码编辑器。 ([演示](https://not-th.re), [源代码](https://github.com/not-three/main)) `AGPL-3.0` `Node.js/Docker`
- [Opengist](https://opengist.io) - 由 Git 驱动的代码粘贴板。 ([演示](https://demo.opengist.io), [源代码](https://github.com/thomiceli/opengist)) `AGPL-3.0` `Docker/Go/Node.js`
- [paaster](https://paaster.io) - 以简洁为目标构建的端到端加密粘贴板。 ([源代码](https://github.com/WardPearce/paaster)) `AGPL-3.0` `Docker`
- [pacebin](https://git.crueter.xyz/crueter/pacebin) - 超精简的粘贴板和文件上传服务，注重小巧的可执行文件体积、可移植性和易于配置。 ([演示](https://paste.crueter.xyz)) `AGPL-3.0` `C`
- [Password Pusher](https://pwpush.com) - 极其简单的应用，用于通过网络安全传递密码（或文本）。密码在达到一定查看次数和/或经过一定时间后自动过期。 ([源代码](https://github.com/pglombardo/PasswordPusher)) `Apache-2.0` `Docker/K8S/Ruby`
- [Pastefy](https://pastefy.app/) - 美观、简洁且易于部署的粘贴板，支持可选的客户端加密、多标签粘贴、API、语法高亮编辑器等功能。 ([源代码](https://github.com/interaapps/pastefy), [客户端](https://github.com/topics/pastefy-addon)) `MIT` `Docker/K8S/Java`
- [PrivateBin](https://privatebin.info/) - 极简的 Pastebin/讨论板，服务器对托管数据零知情。 ([演示](https://privatebin.net/), [源代码](https://github.com/PrivateBin/PrivateBin)) `Zlib` `PHP`
- [rustypaste](https://github.com/orhun/rustypaste) - 极简的文件上传/粘贴板服务。 `MIT` `Rust`
- [Snipo](https://github.com/MohamedElashri/snipo) - 轻量级的代码片段管理器，支持文件夹、标签、API 和 GitHub Gist 同步，用于保存和组织代码与文本片段。 ([演示](https://snipo.melashri.dev/)) `AGPL-3.0` `Go/Docker`
- [SnyPy](https://snypy.com) - 开源的本地代码片段管理器。 ([演示](https://app.snypy.com), [源代码](https://github.com/snypy)) `MIT` `Docker`
- [Spacebin](https://spaceb.in) - Pastebin 服务器，支持服务端语法高亮、无 JavaScript 界面、密码加密的粘贴、集合和可选用户账户。 ([演示](https://spaceb.in), [源代码](https://github.com/lukewhrit/spacebin)) `Apache-2.0` `Go/Docker`
- [Sup3rS3cretMes5age](https://github.com/algolia/sup3rS3cretMes5age) - 使用 HashiCorp Vault 作为秘密存储的非常简单（部署和使用）的秘密消息服务。 `MIT` `Go`
- [Wastebin](https://github.com/matze/wastebin) - 轻量、极简和快速的过去式服务，带有SQLite后端。 ([演示](https://bin.bloerg.net)) `MIT` `Rust/Docker`
- [Yopass](https://github.com/jhaals/yopass) - 安全共享机密、密码和文件。 ([演示](https://yopass.se/)) `Apache-2.0` `Go/Docker`


### 代码编辑器

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

开源代码编辑器。

- [Atom Community](https://github.com/atom-community/atom) - [atom](https://github.com/atom/atom) 的分支，来自 Github 的可定制文本编辑器。 `MIT` `JavaScript`
- [Brackets](https://brackets.io/) - 面向网页设计师和前端开发者的代码编辑器。 ([源代码](https://github.com/brackets-cont/brackets)) `MIT` `JavaScript`
- [Eclipse](https://www.eclipse.org/) - 用 Java 编写、可扩展插件系统的 IDE。 ([源代码](https://git.eclipse.org/c/)) `EPL-1.0` `Java`
- [Geany](https://www.geany.org/) - 基于 GTK2 的文本编辑器。 ([源代码](https://github.com/geany/geany)) `GPL-2.0` `C/C++`
- [GNU Emacs](https://www.gnu.org/software/emacs/) - 可扩展、可定制的文本编辑器及更多功能。 ([源代码](https://github.com/emacs-mirror/emacs)) `GPL-3.0` `C`
- [Haroopad](http://pad.haroopress.com/) - 支持实时预览的 Markdown 编辑器。 ([源代码](https://github.com/rhiokim/haroopad)) `GPL-3.0` `JavaScript`
- [KDevelop](https://www.kdevelop.org/) - KDE 团队开发的 IDE。 ([源代码](https://invent.kde.org/kdevelop/kdevelop)) `GFDL-1.2` `C++`
- [Micro](https://micro-editor.github.io/) - 现代直观的终端文本编辑器。 ([源代码](https://github.com/zyedidia/micro)) `MIT` `Go`
- [Nano](https://nano-editor.org) - 易用、可定制的文本编辑器。 ([源代码](https://git.savannah.gnu.org/cgit/nano.git/tree/)) `GPL-3.0` `C`
- [Notepad++](https://notepad-plus-plus.org/) - GPLv2 多语言编辑器，支持 Windows 语法高亮。 ([源代码](https://github.com/notepad-plus-plus/notepad-plus-plus)) `GPL-2.0` `C++`
- [TextMate](https://macromates.com/) - OS X 图形化文本编辑器。 ([源代码](https://github.com/textmate/textmate/)) `GPL-3.0` `C++`
- [Vim](https://www.vim.org) - 高度可配置的文本编辑器，提升编辑效率。 ([源代码](https://github.com/vim/vim)) `Vim` `C`
- [VSCodium](https://vscodium.com/) - 基于 [微软 VS Code](https://code.visualstudio.com/) 的开源跨平台可扩展代码编辑器，去除了非自由部分。 ([源代码](https://github.com/VSCodium/vscodium)) `MIT` `TypeScript`


### 任务管理和待办清单

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[任务管理](https://en.wikipedia.org/wiki/Task_management#Task_management_software)软件。

_相关: [软件开发 - 项目管理](#软件开发---项目管理), [工单](#工单)_

- [4ga Boards](https://4gaboards.com) - 简单直观的实时看板管理，用于直观的任务跟踪。提供优雅的暗色模式、可折叠的待办事项列表和多任务工具，以大幅提升团队生产力。 ([演示](https://demo.4gaboards.com), [源代码](https://github.com/RARgames/4gaBoards)) `MIT` `Node.js/Docker/K8S`
- [Actionview](https://github.com/lxerxa/actionview) - An issue tracking 工具 based on laravel+reactjs for small and medium-sized enterprises, 开源 and free, similar to Jira. `MIT` `PHP`
- [AppFlowy](https://appflowy.io/) - 为不同项目构建详细的待办事项列表，并跟踪每项状态（Notion 的替代品）。 ([源代码](https://github.com/AppFlowy-IO/appflowy)) `AGPL-3.0` `Rust/Dart/Docker`
- [dayGLANCE](https://dayglance.app) - 支持拖放时间块、收件箱、重复任务、习惯、例程、目标和项目以及番茄钟专注模式的日程规划工具，并支持 iCal 和 CalDAV 日历同步。数据保存在浏览器中，可选 WebDAV 或 GLANCEvault 同步。 ([源代码](https://github.com/krelltunez/dayGLANCE), [客户端](https://github.com/glance-apps/glance-vault)) `MIT` `JavaScript/Docker`
- [Donetick](https://donetick.com) - 个人和家庭使用的任务和琐事管理工具，具有先进的调度、灵活的分配和群组共享功能，详细的历史记录，通过 API 实现自动化，简洁现代的设计。 ([演示](https://app.donetick.com/), [源代码](https://github.com/donetick/donetick)) `AGPL-3.0` `Go/Docker`
- [Dopplertask](https://github.com/dopplertask/dopplertask) - Dopplertask 是一个自托管的  应用。 `MIT` `Docker`
- [DumbAssets](https://dumbassets.dumbware.io) - DumbAssets 是一个自托管的  应用。 ([源代码](https://github.com/DumbWareio/DumbAssets)) `Apache-2.0` `Docker`
- [DumbDo](https://github.com/DumbWareio/DumbDo) - DumbDo 是一个自托管的  应用。 `Apache-2.0` `Docker`
- [DumbKan](https://github.com/DumbWareio/DumbKan) - DumbKan 是一个自托管的  应用。 `MIT` `Docker`
- [Geeftlist](https://codeberg.org/nanawel/geeftlist) - 供朋友和家人之间管理、共享和预定礼物的协作平台。 `GPL-3.0` `Docker`
- [HamsterBase Tasks](https://tasks.hamsterbase.com) - 帮助整理创意和规划项目的工具，支持计划、组织、构建和发布。 ([演示](https://tasks-app.hamsterbase.com), [源代码](https://github.com/hamsterbase/tasks)) `AGPL-3.0` `Docker`
- [Jpress](https://github.com/JPressProjects/jpress) - JPress，一个使用 Java 开发的建站神器，目前已经有 10w+ 网站使用 JPress 进行驱动，其中包括多个政府机构，200+上市公司，中科院、红+字会等。 `MIT` `JavaScript`
- [Jw Community](https://github.com/jogetworkflow/jw-community) - Joget is an 开源 no-code/low-code application platform that combines the best of rapid application development, 商业 process 自动化 and 工作流 管理. This Joget 开源 repository is licensed under GPLv3. For commercial licensing, please visit www.joget.org. `MIT` `JavaScript`
- [Kan](https://kan.bn/) - 灵活的看板应用，帮助组织工作、跟踪进度并交付成果（Trello 的替代品）。 ([源代码](https://github.com/kanbn/kan)) `AGPL-3.0` `Docker`
- [Kanba](https://kanba.co) - Kanba is an 开源 项目管理 工具 for 现代化 团队. ([源代码](https://github.com/Kanba-co/kanba)) `GPL-3.0` `TypeScript`
- [Kanboard](https://kanboard.org/) - 简洁的可视化任务看板。 ([源代码](https://github.com/kanboard/kanboard)) `MIT` `PHP`
- [Kept Notes](https://keepitkept.xyz) - 用于文本笔记、清单、图片、绘图、链接和附件的笔记应用，可通过标签和颜色整理，并支持提醒（Google Keep 的替代品）。 ([源代码](https://github.com/ericerkz/kept)) `AGPL-3.0/MIT` `Node.js/Docker`
- [Listaway](https://github.com/jeffrpowell/listaway/) - 列表管理应用，用于创建和公开分享条目列表。支持身份验证、管理工具、条目备注与优先级，以及可选的随机 URL 公开只读链接（Amazon Lists 的替代品）。 ([源代码](https://github.com/jeffrpowell/listaway)) `MIT` `Docker`
- [myTinyTodo](https://www.mytinytodo.net/) - 使用 AJAX 风格简单管理待办事项清单的方式。使用 PHP、jQuery、SQLite/MySQL。符合 GTD。 ([演示](https://www.mytinytodo.net/demo/), [源代码](https://github.com/maxpozdeev/mytinytodo/)) `GPL-2.0` `PHP`
- [Nullboard](https://github.com/apankrat/nullboard) - 单页极简看板；紧凑、易读且使用快捷。 ([演示](https://nullboard.io/preview)) `BSD-2-Clause` `JavaScript`
- [NutriTrace](https://traceapps.github.io/docs/) - 营养与饮食追踪工具，支持条码扫描、可穿戴设备集成（Fitbit、Withings、Garmin、Health Connect）、自适应卡路里目标、多用户共享和内置 AI 助手（MyFitnessPal、Cronometer 的替代品）。 ([源代码](https://github.com/TraceApps/nutritrace)) `AGPL-3.0` `Docker`
- [OpenHabitTracker](https://openhabittracker.net) - 追踪习惯、任务和笔记，具有时间追踪、日历视图和完成统计功能。 ([演示](https://pwa.openhabittracker.net), [源代码](https://github.com/Jinjinov/OpenHabitTracker)) `GPL-3.0` `Docker`
- [Operately](https://operately.com) - Operately 是一个自托管的  应用。 ([源代码](https://github.com/operately/operately)) `GPL-3.0` `Docker`
- [Our Shopping List](https://codeberg.org/nanawel/our-shopping-list) - 简单的共享列表应用，包括购物清单及其他需要协作使用的小型待办清单。 ([演示](https://osl.lanterne-rouge.info/)) `AGPL-3.0` `Docker`
- [Project Management](https://github.com/devaslanphp/project-management) - Project Management 是一个自托管的  应用。 `MIT` `Docker`
- [qBit Manage](https://github.com/StuffAnThings/qbit_manage) - qBit Manage 是一个自托管的  应用。 `GPL-3.0` `Docker`
- [Reor](https://github.com/reorproject/reor) - Reor 是一个自托管的  应用。 `MIT` `Docker`
- [Roundup](https://www.roundup-tracker.org/) - Roundup 是一个自托管的  应用。 ([源代码](https://github.com/roundup-tracker/roundup)) `GPL-3.0` `Docker`
- [SpendSpentSpent](https://lamarios.github.io/SpendSpentSpent/) - SpendSpentSpent 是一个自托管的  应用。 ([源代码](https://github.com/lamarios/SpendSpentSpent)) `GPL-3.0` `Docker`
- [Super Productivity](https://super-productivity.com) - 高级待办清单应用，集成时间盒与时间追踪功能，并可与 Jira、GitHub、GitLab、Redmine 和 OpenProject 集成。 ([源代码](https://github.com/super-productivity/super-productivity)) `MIT` `Docker`
- [Task Keeper](https://github.com/nymanjens/piga) - 面向高级用户的列表编辑器，由自托管服务器支持。 `Apache-2.0` `Scala`
- [Taskcafe](https://github.com/JordanKnott/taskcafe) - Taskcafe 是一个自托管的  应用。 `MIT` `Docker`
- [Taskrr](https://github.com/unmaykr-a/taskrr) - Taskrr 是一个自托管的  应用。 `MIT` `Docker`
- [Tasks.md](https://github.com/BaldissaraMatheus/Tasks.md) - 基于文件、支持 Markdown 语法的任务管理看板。 `MIT` `Docker`
- [TaskTrove](https://tasktrove.io) - TaskTrove 是一个自托管的  应用。 ([源代码](https://github.com/dohsimpson/TaskTrove)) `Apache-2.0` `Docker`
- [TaskView](https://taskview.tech/) - TaskView 是一个自托管的  应用。 ([源代码](https://github.com/Gimanh/taskview-community)) `GPL-3.0` `Docker`
- [Taskwarrior](https://taskwarrior.org/) - 通过命令行管理待办事项的工具。灵活、快速、高效且不打扰。完成工作后便退出你的视线。 ([源代码](https://taskwarrior.org/download/#git)) `MIT` `C++`
- [Teemii](https://github.com/dokkaner/teemii) - Teemii 是一个自托管的  应用。 `MIT` `Docker`
- [Tenzu](https://http://tenzu.net) - Tenzu 是一个自托管的  应用。 ([源代码](https://github.com/BIRU-Scop/tenzu-back)) `GPL-3.0` `Docker`
- [Thrifty](https://buymeacoffee.com/tiehfood) - Thrifty 是一个自托管的  应用。 ([源代码](https://github.com/tiehfood/thrifty)) `GPL-3.0` `Docker`
- [Ticky](https://github.com/dkorecko/Ticky) - Ticky 是一个自托管的  应用。 `GPL-3.0` `Docker`
- [Tracks](https://www.getontracks.org/) - 基于Web的应用，帮助您实施David Allen的[Getting Things Done™](https://en.wikipedia.org/wiki/Getting_Things_Done)方法论。 ([源代码](https://github.com/TracksApp/tracks)) `GPL-2.0` `Ruby`
- [TREK](https://github.com/liketrek/TREK) - 协作式旅行规划工具，支持交互式地图、逐日行程、预算、行李清单、预订、旅途日志和 PWA。 ([演示](https://demo.liketrek.com/)) `AGPL-3.0` `Docker/K8S`
- [tududi](https://tududi.com/) - 具备分层结构、智能重复任务和无缝 Telegram 集成的任务管理工具。 ([源代码](https://github.com/chrisvel/tududi)) `MIT` `Docker`
- [Unlocker](https://github.com/paolo-projects/unlocker) - Unlocker 是一个自托管的  应用。 `MIT` `Docker`
- [Vikunja](https://vikunja.io/) - 用于组织生活的待办事项应用。 ([演示](https://try.vikunja.io/login), [源代码](https://github.com/go-vikunja/vikunja)) `AGPL-3.0/GPL-3.0` `Go`
- [Weektodo](https://github.com/manuelernestog/weektodo) - Weektodo 是一个自托管的  应用。 `MIT` `Docker`
- [Wekan](https://wekan.github.io/) - 类似Trello的开源看板（kanban）。 ([源代码](https://github.com/wekan/wekan)) `MIT` `Node.js`
- [Will Be Done](https://will-be-done.app/) - 离线优先的任务管理器，支持每周规划、项目看板、实时同步、Vim 键位、桌面快速添加，并可从常用任务管理器导入（TickTick、Todoist 的替代品）。 ([演示](https://demo.will-be-done.app/), [源代码](https://github.com/will-be-done/will-be-done)) `AGPL-3.0` `Docker/Node.js`
- [Wishlist](https://github.com/cmintey/wishlist) - 可与亲友分享的愿望清单应用。 `MIT` `Docker/K8S`
- [Xteve](https://github.com/xteve-project/xTeVe) - Xteve 是一个自托管的  应用。 `MIT` `Docker`


### 企业资源规划（ERP）

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

用于[资源和供应规划](https://en.wikipedia.org/wiki/Resource_planning)的软件和工具，包括[企业资源和供应规划（ERP）](https://en.wikipedia.org/wiki/Enterprise_resource_planning)。

_相关: [财务与预算管理](#财务与预算管理), [库存管理](#库存管理)_

- [Atlas CMMS](https://atlas-cmms.com) - 企业计算机化维护管理系统（CMMS），支持工单管理、设备跟踪和预防性维护。 ([源代码](https://github.com/Grashjs/cmms)) `GPL-3.0` `TypeScript/Docker`
- [Aureus](https://aureuserp.com) - 综合性企业资源规划（ERP）系统。 ([源代码](https://github.com/aureuserp/aureuserp)) `GPL-3.0` `Docker`
- [Dolibarr](https://www.dolibarr.org/) - 现代化 CRM 软件包，用于管理您的公司或基金会活动（联系人、供应商、发票、订单、库存、日程、会计等）。 ([演示](https://www.dolibarr.org/onlinedemo.php), [源代码](https://github.com/Dolibarr/dolibarr)) `GPL-3.0` `PHP/deb`
- [ERPNext](https://frappe.io/erpnext) - 用于帮助您管理业务的ERP系统。 ([源代码](https://github.com/frappe/erpnext)) `GPL-3.0` `Python/Docker`
- [Etherpad Lite](https://github.com/ether/etherpad-lite) - 企业资源规划和业务管理平台。 `MIT` `Docker`
- [Euterpe Mobile](https://github.com/ironsmile/euterpe-mobile) - 企业资源规划和业务管理平台。 `MIT` `Docker`
- [farmOS](https://farmos.org/) - 基于Web的农场记录管理应用程序。 ([演示](https://farmos-demo.rootedsolutions.io/), [源代码](https://github.com/farmOS/farmOS)) `GPL-2.0` `PHP/Docker`
- [GoModel](https://gomodel.enterpilot.io/) - 用 Go 编写的 AI 网关，为多个 LLM 提供商提供统一的兼容 OpenAI 的 API，支持美元成本跟踪、预算、用量分析、护栏、缓存和管理仪表板。 ([源代码](https://github.com/ENTERPILOT/GoModel)) `MIT` `Go/Docker`
- [grocy](https://grocy.info/) - 超越冰箱的ERP。为您的家庭提供杂货和家务管理解决方案。 ([演示](https://en.demo.grocy.info/), [源代码](https://github.com/grocy/grocy)) `MIT` `PHP/Docker`
- [LedgerSMB](https://ledgersmb.org/) - 面向小型和中型企业的集成会计和企业资源规划（ERP）系统，具有复式会计、预算、发票、报价、项目、订单和库存管理、运输等功能。 ([源代码](https://github.com/ledgersmb/LedgerSMB)) `GPL-2.0` `Docker/Perl`
- [Odoo](https://www.odoo.com) - 面向 ERP 的 Web 业务应用套件。 ([演示](https://demo.odoo.com/), [源代码](https://github.com/odoo/odoo)) `LGPL-3.0` `Python/deb/Docker`
- [OFBiz](https://ofbiz.apache.org/) - 企业资源规划系统，具有一套灵活到可在任何行业中使用的业务应用程序。 ([源代码](https://github.com/apache/ofbiz-framework)) `Apache-2.0` `Java`
- [Qqbot](https://github.com/sliverp/qqbot) - 企业资源规划和业务管理平台。 `MIT` `Docker`
- [Tryton](https://www.tryton.org/) - 免费的开源商业解决方案。 ([演示](https://www.tryton.org/demo), [源代码](https://foss.heptapod.net/tryton/tryton)) `GPL-3.0` `Python`


### 会议管理

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

用于提交[摘要](https://en.wikipedia.org/wiki/Abstract_management)和准备/管理学术会议的软件。

_相关: [通信 - 视频会议](#通信---视频会议)_

- [indico](https://getindico.io/) - 功能丰富的会议管理系统，诞生于 CERN（万维网的发源地）。 ([演示](https://sandbox.getindico.io/), [源代码](https://github.com/indico/indico)) `MIT` `Python`
- [motion.tools (Antragsgrün)](https://motion.tools/) - 管理（政治）大会的动议和修正案。 ([演示](https://sandbox.motion.tools/createsite), [源代码](https://github.com/CatoTH/antragsgruen)) `AGPL-3.0` `PHP/Docker`
- [OpenSlides](https://openslides.com/) - 用于管理和投影会议议程、动议和选举的演示和大会系统。 ([演示](https://demo.openslides.org/login), [源代码](https://github.com/OpenSlides/OpenSlides)) `MIT` `Docker`
- [osem](https://osem.io/) - 面向自由软件大会的事件管理系统。 ([源代码](https://github.com/openSUSE/osem)) `MIT` `Ruby/Docker`
- [pretalx](https://pretalx.org) - 基于Web的事件管理，包括发起论文征集、审阅提交内容和安排演讲。支持与各种相关工具的导出和导入。 ([源代码](https://github.com/pretalx/pretalx)) `Apache-2.0` `Python`
- [Squirrel Servers Manager](https://squirrelserversmanager.io/) - 服务器集群管理和监控平台。 ([源代码](https://github.com/SquirrelCorporation/SquirrelServersManager)) `Apache-2.0` `Docker`


### 健康和健身

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[医疗](https://en.wikipedia.org/wiki/Medical_software)、[卫生](https://en.wikipedia.org/wiki/Health_information_technology)和[健身](https://en.wikipedia.org/wiki/Fitness_tracker)软件。

- [Baby Buddy](https://github.com/babybuddy/babybuddy) - 帮助照顾者追踪婴儿的睡眠、喂养、换尿布和俯卧时间。 ([演示](https://github.com/babybuddy/babybuddy#-demo)) `BSD-2-Clause` `Python`
- [bknd](https://bknd.io) - 健康数据和健身活动追踪工具。 ([源代码](https://github.com/bknd-io/bknd)) `GPL-3.0` `Docker`
- [eddrit](https://eddrit.com) - 健康数据和健身活动追踪工具。 ([源代码](https://github.com/corenting/eddrit)) `GPL-3.0` `Docker`
- [Endurain](https://docs.endurain.com/) - 健身追踪服务，旨在让用户完全控制他们的数据和托管环境。 ([源代码](https://codeberg.org/endurain-project/endurain)) `AGPL-3.0` `Docker`
- [Exercise Diary](https://github.com/aceberg/ExerciseDiary) - 健康和健身追踪管理工具。 `MIT` `Docker`
- [FitTrackee](https://docs.fittrackee.org/) - 简单的锻炼/活动跟踪器。 ([源代码](https://github.com/SamR1/FitTrackee)) `AGPL-3.0` `Python/Docker`
- [Flint](https://github.com/0xchasercat/flint) - 健康数据和健身活动追踪工具。 `GPL-3.0` `Docker`
- [Garmin Grafana](https://github.com/arpanghosh8453/garmin-grafana) - Garmin 健康数据的 Grafana 可视化仪表板。 `GPL-3.0` `Docker`
- [Habitica](https://habitica.com/) - 将你的目标变成角色扮演游戏的习惯追踪应用。 ([源代码](https://github.com/HabitRPG/habitica)) `GPL-3.0/CC-BY-SA-3.0` `Node.js/Docker`
- [MediKeep](https://github.com/afairgiant/MediKeep) - 健康和健身追踪管理工具。 `GPL-3.0` `Docker`
- [Mere Medical](https://meremedical.co/) `⚠` - 在一处统一管理来自 Epic MyChart、Cerner 和 OnPatient 患者门户的所有医疗记录。注重隐私、支持自托管且优先支持离线使用。 ([演示](https://demo.meremedical.co), [源代码](https://github.com/cfu288/mere-medical)) `GPL-3.0` `Docker/Node.js`
- [OpenELIS Global](https://openelis-global.org) - 面向临床、公共卫生、环境和病媒监测实验室的实验室信息系统（LIS/LIMS）。原生支持 FHIR，可集成分析仪（ASTM/HL7），具备质量控制和全国规模报告能力。 ([演示](https://openelis-global.org/getting-started/demo/), [源代码](https://github.com/DIGI-UW/OpenELIS-Global-2)) `MPL-2.0` `Java/Docker`
- [OpenEMR](https://www.open-emr.org/) - 电子健康记录和医疗实践管理解决方案。 ([演示](https://www.open-emr.org/demo/), [源代码](https://github.com/openemr/openemr)) `GPL-3.0` `PHP/Docker`
- [WeeWX](https://weewx.com/) - 用于您的气象站的开源软件。 ([演示](https://weewx.com/showcase.html), [源代码](https://github.com/weewx/weewx)) `GPL-3.0` `Python/deb`
- [wger](https://wger.de/) - 基于Web的个人锻炼、健身和体重记录/跟踪工具。还可以用作简单的健身房管理实用工具，并提供完整的REST API。 ([演示](https://wger.de/en/dashboard), [源代码](https://github.com/wger-project/wger)) `AGPL-3.0` `Python/Docker`
- [Workout Challenge](https://github.com/vanalmsick/workout_challenge) - 健康和健身追踪管理工具。 `GPL-3.0` `Docker`
- [Workout Tracker](https://github.com/jovandeginste/workout-tracker) - 网站统计和数据分析平台。 健康和健身追踪管理工具。 `GPL-3.0` `Docker`
- [Workout.cool](https://workout.cool) - 健康和健身追踪管理工具。 ([源代码](https://github.com/Snouzy/workout-cool)) `GPL-3.0` `Docker`


### 内容管理系统（CMS）

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[内容管理系统](https://en.wikipedia.org/wiki/Content_management_system)提供了一种实用的方式来设置具有许多功能的网站，使用第三方插件、主题和易于添加和定制的功能。

_相关: [博客平台](#博客平台), [静态网站生成器](#静态网站生成器), [相册](#相册)_

- [Alfresco Community Edition](https://www.alfresco.com/products/community/download) - 开源企业内容管理软件，可处理任何类型的内容，使用户能够轻松共享和协作。 ([源代码](https://github.com/Alfresco/alfresco-community-repo)) `LGPL-3.0` `Java`
- [Apostrophe](https://apostrophecms.com/) - 一款注重可扩展的现场编辑工具的内容管理系统 (CMS)。 ([演示](https://demo.apostrophecms.com/), [源代码](https://github.com/apostrophecms/apostrophe)) `MIT` `Node.js`
- [Automad](https://automad.org/) - 基于文件的内容管理系统和模板引擎。 ([演示](https://try.automad.org/), [源代码](https://github.com/marcantondahmen/automad)) `MIT` `PHP/Docker`
- [Backdrop CMS](https://backdropcms.org/) - 面向中小型企业和非营利组织的综合性 CMS。 ([源代码](https://github.com/backdrop/backdrop)) `GPL-2.0` `PHP`
- [Bludit](https://www.bludit.com/) `⚠` - 用几秒钟即可搭建网站或博客。Bludit 使用平面文件（JSON 格式的文本文件）来存储文章和页面。 ([源代码](https://github.com/bludit/bludit)) `MIT` `PHP`
- [Bolt CMS](https://boltcms.io/) - 内容管理工具，力求尽可能简单明了。 ([源代码](https://github.com/bolt/core)) `MIT` `PHP`
- [CMS Made Simple](https://www.cmsmadesimple.org/) - 更快更轻松地管理网站内容，适用于从小型企业到大型公司的扩展。 ([源代码](http://svn.cmsmadesimple.org/svn/cmsmadesimple/trunk/)) `GPL-2.0` `PHP`
- [Cockpit](https://getcockpit.com) - 简单的内容平台，用于管理任何结构化内容。 ([源代码](https://github.com/Cockpit-HQ/Cockpit)) `MIT` `PHP`
- [Concrete 5 CMS](https://www.concretecms.com) - 支持页面内所见即所得编辑、细粒度权限和版本化审批工作流的内容管理系统。 ([源代码](https://github.com/concretecms/concretecms)) `MIT` `PHP`
- [Contao](https://contao.org/) - 强大的内容管理系统，可用于创建专业网站和可扩展的 Web 应用程序。 ([演示](https://demo.contao.org/contao), [源代码](https://github.com/contao/contao/)) `LGPL-3.0` `PHP`
- [CouchCMS](https://www.couchcms.com/) - 面向设计师的内容管理系统（CMS）。 ([源代码](https://github.com/CouchCMS/CouchCMS)) `CPAL-1.0` `PHP`
- [Digicard](https://codeberg.org/ladigitale/digicard) - 创建简单的图形组合（文档以法语提供）。 ([演示](https://ladigitale.dev/digicard/)) `AGPL-3.0` `Node.js`
- [Drupal](https://www.drupal.org/) - 先进的开源内容管理平台。 ([源代码](https://git.drupalcode.org/project/drupal)) `GPL-2.0` `PHP`
- [eLabFTW](https://www.elabftw.net) - 用于研究实验室的在线实验笔记本。存储实验数据，使用数据库查找试剂或协议，使用受信任的时间戳对实验进行法律时间戳，导出为PDF或ZIP归档文件，与合作者共享……。 ([演示](https://demo.elabftw.net), [源代码](https://github.com/elabftw/elabftw)) `AGPL-3.0` `PHP`
- [Expressa](https://github.com/thomas4019/expressa) - 用于通过JSON模式驱动的数据库网站的内容管理系统。提供权限管理和自动REST API。 `MIT` `Node.js`
- [Garlic-Hub](https://garlic-signage.com/garlic-hub/) - 数字标牌设备与内容管理系统，支持 SMIL 播放列表和排期。 ([源代码](https://github.com/garlic-signage/garlic-hub)) `AGPL-3.0` `Docker`
- [Ghostboard](https://github.com/jon6fingrs/ghostboard) - 内容管理和网站建设平台。 `MIT` `Docker`
- [Ghosthub](https://github.com/BleedingXiko/GhostHub) - 内容管理和网站建设平台。 `MIT` `Docker`
- [Grav](https://getgrav.org) - 快速、简单、灵活的基于文件的 Web 内容管理系统。 ([源代码](https://github.com/getgrav/grav)) `GPL-3.0` `Docker`
- [Gravity](https://gravity.beryju.io) - DNS 管理和域名解析工具。 ([源代码](https://github.com/BeryJu/gravity)) `GPL-3.0` `Docker`
- [Hexo Generator Index](https://github.com/hexojs/hexo-generator-index) - 内容管理和网站建设平台。 `MIT` `Docker`
- [Hexo Theme Next](https://github.com/theme-next/hexo-theme-next) - 内容管理和网站建设平台。 `MIT` `Docker`
- [Hexon](https://github.com/gethexon/hexon) - 内容管理和网站建设平台。 `MIT` `Docker`
- [Hugo Theme Meme](https://github.com/reuixiy/hugo-theme-meme) - 内容管理和网站建设平台。 `MIT` `Docker`
- [Joomla!](https://www.joomla.org/) - 先进的内容管理系统（CMS）。 ([源代码](https://github.com/joomla/joomla-cms)) `GPL-2.0` `PHP`
- [KeystoneJS](https://keystonejs.com/) - CMS 与 Web 应用开发平台。 ([源代码](https://github.com/keystonejs/keystone)) `MIT` `Node.js`
- [Localess](https://localess.org/home) `⚠` - 强大的翻译管理和内容管理系统。使用人工智能加速翻译，将您的网站或应用内容翻译成多种语言。 ([源代码](https://github.com/Lessify/localess)) `MIT` `Docker`
- [MODX](https://modx.com/) - 高级内容管理与发布平台，当前版本名为"Revolution"。 ([源代码](https://github.com/modxcms/revolution)) `GPL-2.0` `PHP`
- [Neos](https://www.neos.io) - 现代 CMS。Neos 或 TYPO3 Neos（适用于版本 1）。 ([源代码](https://github.com/neos)) `GPL-3.0` `PHP`
- [Noosfero](https://gitlab.com/noosfero/noosfero) - 社会与团结经济网络平台，在同一系统中集成了博客、电子作品集、CMS、RSS、主题讨论、活动日程和团结经济的集体智慧。 `AGPL-3.0` `Ruby`
- [Omeka](https://omeka.org) - 在您的服务器上使用Omeka创建复杂的叙述并共享丰富的收藏，遵循Dublin Core标准，专为学者、博物馆、图书馆、档案馆和爱好者设计。 ([演示](https://omeka.org/classic/showcase/), [源代码](https://github.com/omeka/Omeka)) `GPL-3.0` `PHP`
- [Payload CMS](https://payloadcms.com/) - 面向开发者的无头CMS和应用程序框架。 ([源代码](https://github.com/payloadcms/payload)) `MIT` `Node.js`
- [Pimcore](http://www.pimcore.com/) - 多渠道体验与互动管理平台。 ([源代码](https://github.com/pimcore/pimcore)) `GPL-3.0` `PHP/Docker`
- [Plone](https://plone.org/) - 用于创建、编辑和管理网站、内网和定制解决方案等数字内容的内容管理系统。 ([源代码](https://github.com/plone)) `ZPL-2.0` `Python/Docker`
- [Publify](https://publify.github.io/) - 简单但功能齐全的Web发布软件。 ([源代码](https://github.com/publify/publify)) `MIT` `Ruby`
- [Pushword](https://pushword.piedweb.com) - 基于 Symfony 的内容管理系统，页面采用 Markdown、主题采用 Twig，可选基于 Git 的平面文件存储。 ([源代码](https://github.com/Pushword/Pushword), [客户端](https://pushword.piedweb.com/extensions)) `MIT` `PHP`
- [REDAXO](https://www.redaxo.org) - 简单、灵活且实用的内容管理系统（文档为德语）。 ([源代码](https://github.com/redaxo/core)) `MIT` `PHP/Docker`
- [Silex](https://www.silex.me) - 在线网站搭建和发布平台。 ([源代码](https://github.com/silexlabs/Silex)) `GPL-3.0` `Docker`
- [SilverStripe](https://www.silverstripe.org) - 易于使用的 CMS，具有强大的 MVC 框架作为基础。 ([演示](https://demo.silverstripe.org/), [源代码](https://github.com/silverstripe)) `BSD-3-Clause` `PHP`
- [SPIP](https://www.spip.net/fr) - 面向协同工作、多语言环境和Web作者使用简便的互联网发布系统。 ([源代码](https://git.spip.net/)) `GPL-3.0` `PHP`
- [Squidex](https://squidex.io) - 基于MongoDB、CQRS和事件溯源的无头CMS。 ([演示](https://cloud.squidex.io), [源代码](https://github.com/Squidex/squidex)) `MIT` `.NET`
- [Statamic](https://statamic.com) - 内容管理和网站建设平台。 ([源代码](https://github.com/statamic/cms)) `GPL-3.0` `Docker`
- [Strapi](https://strapi.io/) - 无头 CMS，让开发者快速构建内容 API，同时为内容创作者提供友好的编辑界面。 ([源代码](https://github.com/strapi/strapi)) `MIT` `Node.js`
- [Superdesk](https://superdesk.org/) `⚠` - 端到端的新闻创建、生产、策划、分发和发布平台。 ([源代码](https://github.com/superdesk/superdesk)) `AGPL-3.0` `Docker/Python/PHP`
- [Textpattern](https://textpattern.com/) - 灵活、优雅且易于使用的内容管理系统。 ([演示](https://textpattern.co/demo), [源代码](https://github.com/textpattern/textpattern)) `GPL-2.0` `PHP`
- [Typemill](https://typemill.net/) - 作者友好的基于文件的CMS，具有基于vue.js的可视化Markdown编辑器。 ([源代码](https://github.com/typemill/typemill)) `MIT` `PHP`
- [TYPO3](https://typo3.org/) - 强大而先进的CMS，拥有庞大的社区。 ([源代码](https://github.com/TYPO3/typo3)) `GPL-2.0` `PHP`
- [Umbraco](https://umbraco.com/) - 友好的 CMS，拥有出色的社区。 ([源代码](https://github.com/umbraco/Umbraco-CMS)) `MIT` `.NET`
- [Vanblog](https://github.com/Mereithhh/vanblog) - 内容管理和网站建设平台。 `MIT` `Docker`
- [Vvveb CMS](https://www.vvveb.com) - 强大且易用的 CMS，用于构建网站、博客或电子商务商店。 ([演示](https://demo.vvveb.com), [源代码](https://github.com/givanz/Vvveb)) `AGPL-3.0` `PHP/Docker`
- [Wagtail](https://wagtail.io/) - 基于Django的内容管理系统，注重灵活性和用户体验。 ([源代码](https://github.com/wagtail/wagtail)) `BSD-3-Clause` `Python`
- [Website Shot](https://github.com/flowko/website-shot) - 内容管理和网站建设平台。 `MIT` `Docker`
- [WinterCMS](https://wintercms.com/) - 基于Laravel PHP框架构建的快速且安全的内容管理系统。 ([源代码](https://github.com/wintercms/winter)) `MIT` `PHP`
- [Winwin Hexo Editor](https://github.com/YuJianghao/winwin-hexo-editor) - 内容管理和网站建设平台。 `MIT` `Docker`
- [WonderCMS](https://www.wondercms.com) - 自 2008 年以来最小的平面文件 CMS。 ([演示](https://www.wondercms.com/demo), [源代码](https://github.com/WonderCMS/wondercms)) `MIT` `PHP`
- [WordPress](https://wordpress.org/) - 全球最常用的博客和内容管理系统引擎。 ([源代码](https://github.com/WordPress/WordPress)) `GPL-2.0` `PHP`


### 分布式文件系统

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

网络分布式文件系统。

- [Ceph](https://ceph.com/en/) - 分布式对象、块和文件存储平台。 ([源代码](https://github.com/ceph/ceph)) `LGPL-3.0` `C++`
- [DRBD](https://linbit.com/drbd/) - 分布式复制存储系统，作为 Linux 内核驱动实现。 ([源代码](https://github.com/LINBIT/drbd)) `GPL-2.0` `C`
- [GlusterFS](https://www.gluster.org/) - 软件定义的分布式存储，可扩展到数 PB，支持对象、块和文件存储接口。 ([源代码](https://github.com/gluster/glusterfs)) `GPL-2.0/LGPL-3.0` `C`
- [Hadoop Distributed Filesystem (HDFS)](https://hadoop.apache.org/) - 提供高吞吐量访问应用数据的分布式文件系统。 ([源代码](https://github.com/apache/hadoop)) `Apache-2.0` `Java`
- [JuiceFS](https://juicefs.com/) - 基于 Redis 和 S3 构建的分布式 POSIX 文件系统。 ([源代码](https://github.com/juicedata/juicefs)) `Apache-2.0` `Go`
- [Kubo](https://github.com/ipfs/kubo) - IPFS 的实现，一个全球、版本化、点对点的文件系统，旨在连接所有计算设备。 `Apache-2.0/MIT` `Go`
- [LeoFS](https://github.com/leo-project/leofs) - 高可用、分布式、最终一致性的对象/Blob 存储。 `Apache-2.0` `Erlang`
- [Lustre](https://www.lustre.org/) - 并行分布式文件系统，常用于大规模集群计算。 ([源代码](https://git.whamcloud.com/?p=fs/lustre-release.git;a=summary)) `GPL-2.0` `C`
- [MooseFS](https://moosefs.com/) - 容错的网络分布式文件系统。 ([源代码](https://github.com/moosefs/moosefs)) `GPL-2.0` `C`
- [OpenAFS](https://www.openafs.org/) - 支持只读副本和多操作系统的分布式网络文件系统。 ([源代码](https://gerrit.openafs.org)) `IPL-1.0` `C`
- [Openstack Swift](https://docs.openstack.org/developer/swift/) - 高可用、分布式、最终一致性的对象/Blob 存储。 ([源代码](https://opendev.org/openstack/swift)) `Apache-2.0` `Python`
- [Perkeep](https://perkeep.org/) - 一组用于建模、存储、搜索、共享和同步数据的开源格式、协议和软件（前身为 Camlistore）。 ([源代码](https://github.com/perkeep/perkeep)) `Apache-2.0` `C`
- [TahoeLAFS](https://tahoe-lafs.org/trac/tahoe-lafs) - 安全、去中心化、容错的点对点分布式数据存储和文件系统。 ([源代码](https://github.com/tahoe-lafs/tahoe-lafs)) `GPL-2.0` `Python`
- [XtreemFS](https://www.xtreemfs.org/) - 面向联合 IT 基础设施的分布式、复制和容错文件系统。 ([源代码](https://github.com/xtreemfs/xtreemfs)) `BSD-3-Clause` `Java`


### 分析

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[分析](https://en.wikipedia.org/wiki/Analytics)是对数据或统计信息进行系统计算分析的过程。它用于发现、解释和传达数据中的有意义的模式。

_相关: [数据库管理](#数据库管理), [个人仪表板](#个人仪表板)_

- [Ackee](https://ackee.electerious.com) - 注重隐私的网站访问统计分析工具。 ([源代码](https://github.com/electerious/Ackee)) `GPL-3.0` `Docker`
- [ANALOG](https://github.com/orangecoloured/analog) - 一个极简分析工具。追踪 10-30 天内的事件。 `MIT` `Node.js/Docker`
- [Apache Superset](https://superset.apache.org/) - 面向可视化和商业智能的现代数据探索平台。 ([源代码](https://github.com/apache/superset)) `Apache-2.0` `Python/K8S/Docker`
- [Aptabase](https://aptabase.com/) - 面向隐私且简单的移动和桌面应用分析工具。 ([源代码](https://github.com/aptabase/aptabase)) `AGPL-3.0` `Docker`
- [Calorific](https://github.com/xdpirate/calorific) - Dead 简单 自托管 calorie tracker。 `Apache-2.0` `PHP`
- [Clean Slate](https://cleanslate.sh) - ☀️ 不设评判地记录饮食。 ([源代码](https://github.com/successible/cleanslate)) `GPL-3.0` `TypeScript`
- [Community Edition](https://github.com/plausible/community-edition) - 示例 Docker Compose 设置 for hosting Plausible 社区 Edition。 `MIT` `Docker`
- [Countly Community Edition](https://count.ly) - 实时移动和网页分析、崩溃报告和推送通知平台。 ([源代码](https://github.com/Countly/countly-server)) `AGPL-3.0` `Node.js/Docker`
- [Cube](https://cube.dev) - 开源语义层（Headless BI），为下游工具提供一致的指标定义和 SQL/REST/GraphQL API。 ([源代码](https://github.com/cube-js/cube)) `Apache-2.0` `Rust/TypeScript/Docker`
- [d8a.tech](https://d8a.tech) - 一项数据收集服务，与您现有的 Google Analytics 设置协同工作，以捕获用户活动并将其直接发送到您自己的私有数据库。 ([演示](https://lookerstudio.google.com/u/0/reporting/0e4102b6-c38b-4f55-aa25-c1fe91d1c1e9), [源代码](https://github.com/d8a-tech/d8a)) `MIT` `Go/Docker`
- [Daily Stars Explorer](https://emanuelef.github.io/daily-stars-explorer) `⚠` - 通过每日星标见解跟踪 GitHub 仓库趋势，查看增长和社区兴趣随时间的变化。 ([演示](https://emanuelef.github.io/daily-stars-explorer), [源代码](https://github.com/emanuelef/daily-stars-explorer)) `MIT` `Go/Node.js/Docker`
- [DataEase](https://dataease.io) - 开源 BI 分析平台（Tableau 替代品）。支持拖拽式可视化、多数据源连接和大屏展示。 ([源代码](https://github.com/dataease/dataease)) `GPL-3.0` `Java/Docker`
- [DollarDollar Bill Y'all](https://github.com/harung1993/dollardollar) - DollarDollar Bill Y'all 是一个自托管的  应用。 `GPL-3.0` `Docker`
- [Dreeve](https://dreeve.app/) `⚠` - 根据 Strava 数据生成的统计仪表板。 ([演示](https://statistics-for-strava.robiningelbrecht.be/), [源代码](https://github.com/dreeveapp/dreeve)) `AGPL-3.0` `Docker/K8S`
- [Druid](https://druid.apache.org) - 分布式、面向列、实时分析数据存储。 ([源代码](https://github.com/apache/druid)) `Apache-2.0` `Java/Docker`
- [EDA](https://github.com/jortilles/EDA) - 用于数据分析和可视化的Web应用程序。 `AGPL-3.0` `Node.js/Docker`
- [ghstats](https://github.com/vladkens/ghstats) `⚠` - 自己的 GitHub 分析。GitHub 会在 14 天后忘记你的流量数据，ghstats 则永久保留。跟踪星标、浏览量和克隆量，并通过卡片和徽章展示。 `MIT` `Docker`
- [GoAccess](http://goaccess.io/) - 实时 Web 日志分析器和交互式查看器，可在终端或浏览器中运行。 ([源代码](https://github.com/allinurl/goaccess)) `GPL-2.0` `C`
- [GoatCounter](https://www.goatcounter.com) - 无需跟踪个人数据的简易网络统计工具。 ([源代码](https://github.com/arp242/goatcounter)) `EUPL-1.2` `Go`
- [HabitTrove](https://demo.habittrove.com/) - HabitTrove 是一个自托管的  应用。 ([源代码](https://github.com/dohsimpson/HabitTrove)) `GPL-3.0` `Docker`
- [HitKeep](https://hitkeep.com/) - 隐私优先的网页分析工具，集成目标、漏斗、电子商务跟踪和团队管理于一个二进制文件中，内嵌 DuckDB（Google Analytics、Plausible、Umami 的替代方案）。 ([源代码](https://github.com/HitKeep/hitkeep)) `MIT` `Go/Docker`
- [Litlyx](https://litlyx.com) - 一体化分析解决方案。30秒内完成设置。在 AI 驱动的仪表板上展示所有数据。完全可自托管，并符合 GDPR 要求。 ([源代码](https://github.com/Litlyx/litlyx)) `Apache-2.0` `Docker`
- [Liwan](https://liwan.dev/) - 隐私优先的网站分析工具。 ([演示](https://demo.liwan.dev/p/liwan.dev), [源代码](https://github.com/explodingcamera/liwan)) `Apache-2.0` `Rust/Docker`
- [Matomo](https://matomo.org/) - 保护您和用户隐私的网站分析工具（Google Analytics 的替代品）。 ([源代码](https://github.com/matomo-org/matomo)) `GPL-3.0` `PHP`
- [Metabase](https://metabase.com/) - 让公司所有人都能轻松提问并从数据中获取洞察的工具。 ([源代码](https://github.com/metabase/metabase)) `AGPL-3.0` `Java/Docker`
- [Middleware](https://middlewarehq.com/) - 旨在帮助工程领导者使用DORA指标衡量和分析团队效能的工具。 ([源代码](https://github.com/middlewarehq/middleware)) `Apache-2.0` `Docker/Python/Node.js`
- [Netron](https://netron.app/) - 神经网络和机器学习模型的可视化工具。 ([源代码](https://github.com/lutzroeder/netron)) `MIT` `Python/Node.js`
- [Offen](https://www.offen.dev/) - 公平、轻量级和开放的Web分析工具。在用户完全访问其数据的同时获取见解。 ([演示](https://www.offen.dev/try-demo/), [源代码](https://github.com/offen/offen)) `Apache-2.0` `Go/Docker`
- [onWatch](https://onwatch.onllm.dev) - 网站统计和数据分析平台。 AI 驱动的智能应用和智能体平台。 ([源代码](https://github.com/onllm-dev/onWatch)) `GPL-3.0` `Docker`
- [Open Web Analytics](https://http://www.openwebanalytics.com) - 自托管的网站访问统计分析平台。 ([源代码](https://github.com/Open-Web-Analytics/Open-Web-Analytics)) `GPL-3.0` `Docker`
- [Plausible Analytics](https://plausible.io/) - 简单、轻量（小于 1 KB）且注重隐私的 Web 分析工具。 ([源代码](https://github.com/plausible/analytics/)) `AGPL-3.0` `Elixir`
- [PostHog](https://posthog.com) - 产品分析、会话录制、功能开关和 A/B 测试（Mixpanel、Amplitude、Heap 的替代品）。 ([源代码](https://github.com/posthog/posthog)) `MIT` `Python`
- [Postiz](https://postiz.com) `⚠` - 安排帖子发布，跟踪内容的表现，并在一个平台上管理所有社交媒体账户（Buffer、Hootsuite、Sprout Social 的替代品）。 ([源代码](https://github.com/gitroomhq/postiz-app)) `AGPL-3.0` `Docker`
- [Prisme Analytics](https://www.prismeanalytics.com) - 基于 Grafana、以隐私为核心的渐进式分析服务。 ([源代码](https://github.com/prismelabs/analytics)) `AGPL-3.0/MIT` `Docker`
- [Redash](http://redash.io) - 连接和查询您的数据源，构建可视化数据的仪表板，并与您的团队共享。 ([源代码](https://github.com/getredash/redash)) `BSD-2-Clause` `Docker`
- [Rotki](https://rotki.com) - Rotki 是一个自托管的  应用。 ([源代码](https://github.com/rotki/rotki)) `GPL-3.0` `Docker`
- [Rybbit](https://rybbit.com/) - 易于部署且更直观的 Web 与产品分析工具（Google Analytics 的替代方案）。 ([演示](https://demo.rybbit.com/1), [源代码](https://github.com/rybbit-io/rybbit)) `AGPL-3.0` `Docker`
- [SerpBear](https://docs.serpbear.com/) - SerpBear 是一个自托管的  应用。 ([源代码](https://github.com/towfiqi/serpbear)) `GPL-3.0` `Docker`
- [Shaper](https://taleshape.com/shaper/docs) - 纯用 SQL 构建数据仪表盘，由 DuckDB 驱动。 ([演示](https://demo.taleshape.com/view/pvggvdpiwb9wlyppuqbyx0nt), [源代码](https://github.com/taleshape-com/shaper)) `MPL-2.0` `Docker/Node.js/Python/Go`
- [Socioboard](https://github.com/Socioboard-developers/Socioboard-5.0) `⚠` - 支持九个社交媒体网络的社交媒体管理、分析和报告平台。 `GPL-3.0` `Node.js`
- [Swetrix](https://swetrix.com/) - 跟踪网站流量、监控网站速度、分析用户会话和页面流、查看用户流向等（Google Analytics 的替代品）。 ([演示](https://swetrix.com/projects/STEzHcB1rALV), [源代码](https://github.com/Swetrix/selfhosting)) `AGPL-3.0` `Docker`
- [TradeTally](https://tradetally.io) - TradeTally 是一个自托管的  应用。 ([源代码](https://github.com/GeneBO98/tradetally)) `GPL-3.0` `Docker`
- [Umami](https://umami.is/) - 简单、快速、注重隐私的Google Analytics替代方案。 ([演示](https://cloud.umami.is/share/LGazGOecbDtaIwDr), [源代码](https://github.com/umami-software/umami)) `MIT` `Node.js/Docker`


### 制造设备管理

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

用于管理[3D打印机](https://en.wikipedia.org/wiki/3D_printing)、[数控机床（CNC）](https://en.wikipedia.org/wiki/Numerical_control)和其他物理制造工具的软件。

- [CNCjs](https://cnc.js.org/) - 基于 Web 的 CNC 铣床控制器界面，支持 Grbl、Smoothieware 或 TinyG。 ([源代码](https://github.com/cncjs/cncjs/)) `MIT` `Node.js`
- [Fluidd](https://docs.fluidd.xyz/) - 用于Klipper 3D打印机固件的轻量且响应灵敏的用户界面。 ([源代码](https://github.com/fluidd-core/fluidd)) `GPL-3.0` `Docker/Node.js`
- [LinuxCNC](https://www.linuxcnc.org/) - 基于 Linux 的 CNC 机床控制器。可驱动铣床、车床、3D 打印机、激光切割机、等离子切割机、机械臂、六足机器人等。 ([源代码](https://github.com/LinuxCNC/linuxcnc)) `GPL-2.0/LGPL-3.0` `C/deb`
- [Mainsail](https://docs.mainsail.xyz/) - 适用于 Klipper 3D 打印机固件的现代化响应式用户界面，可在任意设备上随时随地控制和监控打印机。 ([源代码](https://github.com/mainsail-crew/mainsail)) `GPL-3.0` `Docker/Python`
- [Manyfold](https://manyfold.app) - 用于 3D 打印文件的数字资产管理器；支持 STL、OBJ、3MF 等格式。 ([源代码](https://github.com/manyfold3d/manyfold)) `MIT` `Docker`
- [Octoprint](https://octoprint.org/) - 用于控制消费级 3D 打印机的快捷 Web 界面。 ([源代码](https://github.com/OctoPrint/OctoPrint)) `AGPL-3.0` `Docker/Python`
- [Orkyo Community](https://orkyo.com) - 面向制造团队的生产排程——为运行作业的机器、人员和工具提供统一计划。 ([演示](https://orkyo.com/demo), [源代码](https://github.com/Kymr10n/orkyo-community)) `AGPL-3.0` `C#/Docker`


### 办公套件

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[办公套件](https://en.wikipedia.org/wiki/List_of_office_suites)是一套通常包含至少一个文字处理器、电子表格和演示程序的生产力软件集合。

- [Collabora Online Development Edition](https://www.collaboraoffice.com/code) - Collabora Online Development Edition (CODE) 是一个基于LibreOffice的强大的在线办公套件，支持所有主要的文档、电子表格和演示文件格式，可以集成到您自己的基础设施中。 ([源代码](https://gerrit.collaboraoffice.com/plugins/gitiles/online)) `MPL-2.0` `C++`
- [CryptPad](https://cryptpad.org) - 一个协作套件，支持实时同步文档更改。 ([源代码](https://github.com/cryptpad/cryptpad)) `AGPL-3.0` `Node.js/Docker`
- [Digislides](https://ladigitale.dev/digislides/) - 快速轻松地创建多媒体演示文稿（文档为法语）。 ([演示](https://ladigitale.dev/digislides/), [源代码](https://codeberg.org/ladigitale/Digislides)) `AGPL-3.0` `Node.js/PHP`
- [Etherpad](https://etherpad.org/) - 高度可定制的在线编辑器，支持实时协作编辑。 ([演示](https://demo.sandstorm.io/appdemo/h37dm17aa89yrd8zuqpdn36p6zntumtv08fjpu8a8zrte7q1cn60), [源代码](https://github.com/ether/etherpad)) `Apache-2.0` `Node.js/Docker`
- [Grist](https://getgrist.com/) - 新一代电子表格，具有关系型结构、基于公式的访问控制和可移植的自包含格式（Airtable 的替代品）。 ([演示](https://docs.getgrist.com), [源代码](https://github.com/gristlabs/grist-core)) `Apache-2.0` `Node.js/Python/Docker`
- [ONLYOFFICE](https://helpcenter.onlyoffice.com/faq/server-opensource.aspx) - 办公套件，使您能够在一个地方管理文档、项目、团队和客户关系。 ([源代码](https://github.com/ONLYOFFICE/DocumentServer)) `AGPL-3.0` `Node.js/Docker`


### 包管理

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[包管理器](https://en.wikipedia.org/wiki/Package_manager)或包管理系统是一组自动化安装、升级、配置和卸载计算机程序的软件工具，以一致的方式管理计算机上的软件。

- [aptly](https://www.aptly.info/) - Debian 仓库管理的瑞士军刀。 ([源代码](https://github.com/aptly-dev/aptly)) `MIT` `Go`
- [fpm](https://fpm.readthedocs.io/en/latest/) - 多格式通用包创建工具。 ([源代码](https://github.com/jordansissel/fpm)) `MIT` `Ruby`
- [omnibus-ruby](https://github.com/chef/omnibus) - 跨平台轻松为项目创建全栈安装包。 `Apache-2.0` `Ruby`
- [tito](https://github.com/dgoodwin/tito) - 为基于 git 的项目构建 RPM 包。 `GPL-2.0` `Python`


### 协同办公

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

协作软件或[协作套件](https://en.wikipedia.org/wiki/Collaborative_software)旨在帮助从事共同任务的人实现其目标。协作套件通常将多个服务整合在一个统一的应用程序中，例如文件共享、日历/事件管理、约会安排、地址簿等。

_相关: [预约与日程管理](#预约与日程管理)_

- [Citadel](https://www.citadel.org/) - 包括电子邮件、日历/日程安排、通讯簿、论坛、邮件列表、即时消息、维基和博客引擎、RSS聚合等的团队协作软件。 ([源代码](https://www.citadel.org/source.html)) `GPL-3.0` `C/Docker/Shell`
- [Colanode](https://colanode.com) - 协作套件，具有实时消息传递、富文本页面、文件管理和动态数据库 - 为离线工作而构建（Slack、Notion 的替代品）。 ([源代码](https://github.com/colanode/colanode)) `Apache-2.0` `K8S/Docker`
- [Cozy Cloud](https://cozy.io/) - 个人云平台，您可以在其中管理和同步您的文件、笔记、联系人、密码和文档。 ([源代码](https://github.com/cozy/), [客户端](https://github.com/cozy/cozy-store)) `GPL-3.0` `Node.js`
- [Digipad](https://digipad.app/) - 用于创建协作数字记事本的在线自托管应用（文档以法语为主）。 ([源代码](https://codeberg.org/ladigitale/digipad)) `AGPL-3.0` `Node.js`
- [Digistorm](https://digistorm.app/) - 创建协作调查、测验、头脑风暴和词云（文档为法语）。 ([演示](https://digistorm.app/), [源代码](https://codeberg.org/ladigitale/digistorm)) `AGPL-3.0` `Node.js`
- [Digiwall](https://digiwall.app/) - 为面对面或远程工作创建多媒体协作墙（法语文档）. ([源代码](https://codeberg.org/ladigitale/digiwall)) `AGPL-3.0` `Node.js`
- [egroupware](https://www.egroupware.org/) - 软件套件包括日历、通讯录、记事本、项目管理工具、客户关系管理工具（CRM）、知识管理工具、维基和内容管理系统（CMS）。 ([源代码](https://github.com/EGroupware/egroupware)) `GPL-2.0` `PHP`
- [Group Office](https://www.group-office.com) - 企业级CRM和群件工具。与同事和客户在线共享项目、日历、文件和电子邮件。 ([源代码](https://github.com/Intermesh/groupoffice/)) `AGPL-3.0` `PHP`
- [HymnoScribe](https://hymnoscribe.de) - 在线办公文档和表格协作工具。 ([源代码](https://github.com/Revisor01/HymnoScribe)) `Apache-2.0` `Docker`
- [Openmeetings](https://openmeetings.apache.org/index.html) - 使用 Red5 流媒体服务器的 API 功能实现视频会议、即时消息、白板、协作文档编辑及其他群组协作工具。 ([源代码](https://github.com/apache/openmeetings)) `Apache-2.0` `Java`
- [Skyoffice](https://github.com/kevinshen56714/SkyOffice) - 在线办公文档和表格协作工具。 `MIT` `Docker`
- [SOGo](https://www.sogo.nu/) - SOGo提供多种访问日历和消息数据的方式。支持CalDAV、CardDAV、GroupDAV，以及ActiveSync，包括原生Outlook兼容性和Web界面。 ([演示](https://demo.sogo.nu/SOGo/), [源代码](https://github.com/Alinto/sogo)) `LGPL-2.1` `Objective-C`
- [Tine](https://www.tine-groupware.de/) - 用于公司和组织的数字协作软件。从强大的团队协作功能到巧妙的附加组件，Tine集成了一切，以使日常团队协作更加轻松。 ([源代码](https://github.com/tine-groupware/tine)) `AGPL-3.0` `Docker`
- [Tracim](https://github.com/tracim/tracim) - 团队协作的协作平台：文件、讨论、笔记、日程等。 `AGPL-3.0/LGPL-3.0/MIT` `Python`
- [Zimbra Collaboration](https://www.zimbra.com/) - 具有Web界面和许多集成的电子邮件、日历、协作服务器。 ([源代码](https://github.com/zimbra)) `GPL-2.0/CPAL-1.0` `Java`


### 博客平台

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[博客](https://en.wikipedia.org/wiki/Blog)是由离散的、类日记式的文本条目（帖子）组成的讨论或信息性网站。

_相关: [静态网站生成器](#静态网站生成器), [内容管理系统（CMS）](#内容管理系统（cms）)_

_另见: [WeblogMatrix](https://www.weblogmatrix.org/)_

- [Antville](https://antville.org) - 功能丰富的博客托管软件，可托管数万个博客。 ([源代码](https://github.com/antville/antville)) `Apache-2.0` `JavaScript`
- [bloglite](https://github.com/rikhuijzer/bloglite) - 微博工具，提供内置语法高亮、移动发布等功能（Twitter、Bluesky 的替代方案）。 `MIT` `Docker`
- [Chyrp Lite](https://chyrplite.net) - 额外强大、额外轻量级的博客引擎。 ([源代码](https://github.com/xenocrat/chyrp-lite)) `BSD-3-Clause` `PHP`
- [Dotclear](https://git.dotclear.org/dev/dotclear) - 在博客上拥有更多控制权。 `GPL-2.0` `PHP`
- [Ech0](https://ech0.app/) - 轻量级的联邦发布平台，专注于个人想法分享（文档为中文）。 ([演示](https://memo.vaaat.com/), [源代码](https://github.com/lin-snow/Ech0)) `AGPL-3.0` `Docker/K8S`
- [FlatPress](https://flatpress.org/) - 一款轻量、易于设置的平面文件博客引擎。 ([源代码](https://github.com/flatpressblog/flatpress)) `GPL-2.0` `PHP`
- [Ghost](https://ghost.org/) - 仅仅是一个博客平台。 ([源代码](https://github.com/TryGhost/Ghost)) `MIT` `Node.js`
- [Haven](https://havenweb.org/) - 具有Markdown编辑和内置RSS阅读器的私人博客系统。 ([演示](https://havenweb.org/demo.html), [源代码](https://github.com/havenweb/haven)) `MIT` `Ruby`
- [HTMLy](https://www.htmly.com/) - 无需数据库的 PHP 博客平台。一个扁平文件 CMS，可让您在几秒钟内创建快速、安全且强大的站点或博客。 ([演示](http://demo.htmly.com/), [源代码](https://github.com/danpros/htmly)) `GPL-2.0` `PHP`
- [Known](https://withknown.com/) - 协作式社交发布平台。 ([源代码](https://github.com/idno/idno)) `Apache-2.0` `PHP`
- [Mataroa](https://mataroa.blog/) - 面向极简主义者的极简博客平台。 ([源代码](https://github.com/mataroablog/mataroa)) `MIT` `Python`
- [PluXml](https://pluxml.org) - 基于XML的博客/CMS平台。 ([源代码](https://github.com/pluxml/PluXml)) `GPL-3.0` `PHP`
- [Serendipity](https://docs.s9y.org/) - 使用 Smarty 模板的高度可扩展、可定制的 PHP 博客引擎（s9y）。 ([源代码](https://github.com/s9y/serendipity)) `BSD-3-Clause` `PHP`
- [WriteFreely](https://writefreely.org) - 用于创建极简、联合的博客或整个社区的写作软件。 ([源代码](https://github.com/writefreely/writefreely)) `AGPL-3.0` `Go`


### 图表绘制

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

用于创建网络、流程等图表的工具。

- [Diagrams.net](https://app.diagrams.net/) - 又名 [Draw.io](https://app.diagrams.net/)。易用的图表 UI，内置丰富模板。 ([源代码](https://github.com/jgraph/drawio)) `Apache-2.0` `JavaScript/Docker`
- [Digiwords](https://ladigitale.dev/digiwords/) - 用于创建词云的简单在线应用程序（文档以法语提供）。 ([源代码](https://codeberg.org/ladigitale/digiwords)) `AGPL-3.0` `Node.js/PHP`
- [Excalidraw Cn](https://github.com/korbinzhao/excalidraw-cn) - 图表、流程图和白板绘制工具。 `MIT` `Docker`
- [Excalidraw](https://excalidraw.com) - 开源虚拟白板工具，可用于绘制手绘风格图表、线框图和思维导图。支持端到端加密协作。 ([源代码](https://github.com/excalidraw/excalidraw)) `MIT` `TypeScript/Docker`
- [Kroki](https://kroki.io) - 基于文本描述生成图表的 API。 ([源代码](https://github.com/yuzutech/kroki)) `MIT` `Java`
- [Mermaid](https://mermaid-js.github.io/mermaid-live-editor/) - 具有独特简洁语法的 JavaScript 绘图模块，可集成到 Grafana 等多种工具。 ([源代码](https://github.com/mermaid-js/mermaid-live-editor)) `MIT` `Node.js/Docker`
- [penpot](https://penpot.app/) - 面向跨领域团队的基于 Web 的设计和原型制作平台。 ([源代码](https://github.com/penpot/penpot)) `MPL-2.0` `Docker`
- [Smart Excalidraw Next](https://github.com/liujuntao123/smart-excalidraw-next) - 图表、流程图和白板绘制工具。 `MIT` `Docker`
- [Tldraw](https://github.com/tldraw/tldraw) - 图表、流程图和白板绘制工具。 `MIT` `Docker`


### 在线学习与课程

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

用于辅助教育和学习的工具和软件。

- [Canvas LMS](https://www.instructure.com/canvas/) - 革命性地改变教育方式的学习管理系统（LMS）。 ([源代码](https://github.com/instructure/canvas-lms)) `AGPL-3.0` `Ruby`
- [Chamilo LMS](https://chamilo.org/) - 创建一个虚拟校园，用于提供在线或半在线培训。 ([源代码](https://github.com/chamilo/chamilo-lms)) `GPL-3.0` `PHP`
- [Digiflashcards](https://ladigitale.dev/digiflashcards/) - 一个在线应用程序，用于创建抽认卡（文档为法语）。 ([源代码](https://codeberg.org/ladigitale/digiflashcards)) `AGPL-3.0` `Node.js/PHP`
- [Digiquiz](https://ladigitale.dev/digiquiz/) - 一个在线应用程序，用于发布使用 H5P 创建的内容（文档为法语）。 ([源代码](https://codeberg.org/ladigitale/digiquiz)) `AGPL-3.0` `Node.js`
- [Digiscreen](https://ladigitale.dev/digiscreen/) - 课堂交互式白板/墙纸，支持远程和面对面教学（法语文档）。 ([演示](https://ladigitale.dev/digiscreen/), [源代码](https://codeberg.org/ladigitale/digiscreen)) `AGPL-3.0` `Node.js/PHP`
- [Digisteps](https://ladigitale.dev/digisteps/) - 一个简单的应用程序，用于创建在线教育路径（文档为法语）。 ([源代码](https://codeberg.org/ladigitale/digisteps)) `AGPL-3.0` `Node.js/PHP`
- [Digitools](https://ladigitale.dev/digitools) - 一套简单的工具，用于支持远程或面对面课程的动画教学（法语文档）. ([演示](https://ladigitale.dev/digitools/), [源代码](https://codeberg.org/ladigitale/digitools)) `AGPL-3.0` `PHP`
- [edX](https://www.edx.org/) - 支撑 edX.org 网站的在线学习平台。 ([源代码](https://github.com/edx/)) `AGPL-3.0` `Python`
- [Gibbon](https://gibbonedu.org/) - 灵活的学校管理平台，旨在让教师、学生、家长和管理者的生活更美好。 ([源代码](https://github.com/GibbonEdu/core)) `GPL-3.0` `PHP`
- [Helium](https://www.heliumedu.com) - 学生课程规划工具，支持彩色编码的作业、成绩和笔记管理，带智能通知和多设备同步。 ([演示](https://app.heliumedu.com), [源代码](https://github.com/inertlabs/platform)) `MIT` `Python/Docker`
- [ILIAS](https://www.ilias.de) - 能够应对各种需求的学习管理系统。 ([演示](https://demo.ilias.de), [源代码](https://github.com/ILIAS-eLearning/ILIAS)) `GPL-3.0` `PHP`
- [INGInious](https://inginious.org/?lang=en) - 智能评分系统，允许对学生编写的代码进行安全且自动化的测试。 ([源代码](https://github.com/INGInious/INGInious), [客户端](https://github.com/INGInious/plugins)) `AGPL-3.0` `Python/Docker`
- [Mirumoji](https://svdc1.github.io/mirumoji/docs) - 日语沉浸式学习工具包，提供可点击的分词字幕、词典查询和转写生成。 ([演示](https://svdc1.github.io/mirumoji/), [源代码](https://github.com/svdC1/mirumoji)) `MIT` `Docker/Python`
- [Moodle](https://moodle.org/) - 学习与课程平台，拥有全球最大的开源社区之一。 ([演示](https://moodle.org/demo/), [源代码](https://git.moodle.org/gw)) `GPL-3.0` `PHP`
- [Open eClass](https://www.openeclass.org/) - 可增强教学与学习过程的高级电子学习解决方案。 ([演示](https://demo.openeclass.org/), [源代码](https://github.com/gunet/openeclass)) `GPL-2.0` `PHP`
- [OpenOLAT](https://www.openolat.com/?lang=en) - 用于教学、教育、评估和沟通的学习管理系统。 ([演示](https://learn.olat.com), [源代码](https://github.com/OpenOLAT/OpenOLAT)) `Apache-2.0` `Java`
- [QST](https://qstonline.org) - 在线评估软件。从手机上的快速测验到大规模、高风险的监考桌面测试，简便、安全且经济实惠。 ([演示](https://qstonline.org/free_account.htm), [源代码](https://sourceforge.net/projects/qstonline/)) `GPL-2.0` `Perl`
- [RELATE](https://documen.tician.de/relate/) - 课程管理套件，包含灵活规则、统计、多课程支持、课程日历等功能。 ([源代码](https://github.com/inducer/relate)) `MIT` `Python`
- [RosarioSIS](https://www.rosariosis.org/) - 用于学校管理的学生信息系统。包含学生人口统计、成绩、排课、考勤、学生账单、纪律与餐饮等模块。 ([演示](https://www.rosariosis.org/demo/), [源代码](https://gitlab.com/francoisjacquet/rosariosis/)) `GPL-2.0` `PHP`
- [Scholarsome](https://http://scholarsome.com) - 在线教育和课程管理平台。 ([源代码](https://github.com/hwgilbert16/scholarsome)) `GPL-3.0` `Docker`


### 地图和全球定位系统（GPS）

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[地图](https://en.wikipedia.org/wiki/Map)、[制图学](https://en.wikipedia.org/wiki/Cartography)、[地理信息系统（GIS）](https://en.wikipedia.org/wiki/Geographic_information_system)和[全球定位系统（GPS）](https://en.wikipedia.org/wiki/Global_Positioning_System)软件。

_相关: [旅行规划与管理](#旅行规划与管理)_

_另见: [awesome-openstreetmap](https://github.com/osmlab/awesome-openstreetmap), [awesome-gis](https://github.com/sshuair/awesome-gis)_

- [AirTrail](https://airtrail.johan.ohly.dk) - 个人飞行跟踪系统。 ([源代码](https://github.com/johanohly/AirTrail)) `GPL-3.0` `Docker/Node.js`
- [Bicimon](https://github.com/knrdl/bicimon) - 自行车速度计作为渐进式Web应用。 ([演示](https://knrdl.github.io/bicimon/)) `MIT` `JavaScript`
- [Dawarich](https://dawarich.app/) - 可视化您的位置历史，跟踪您的移动轨迹，并在完全隐私和控制下分析您的旅行模式（Google Timeline 或 Google 位置历史的替代方案）。 ([源代码](https://github.com/Freika/dawarich)) `AGPL-3.0` `Docker`
- [Geo2tz](https://github.com/noandrea/geo2tz) - 通过地理坐标（纬度、经度）获取时区。 `MIT` `Go/Docker`
- [GeoPulse](https://tess1o.github.io/geopulse/) - 网站统计和数据分析平台。 地图和地理位置服务平台。 ([源代码](https://github.com/tess1o/geopulse)) `GPL-3.0` `Docker`
- [Global Threat Map](https://github.com/unicodeveloper/globalthreatmap) - 地图和地理位置服务平台。 `GPL-3.0` `Docker`
- [GraphHopper](https://graphhopper.com/) - 使用OpenStreetMap的快速路由库和服务器。 ([源代码](https://github.com/graphhopper/graphhopper)) `Apache-2.0` `Java`
- [Mind Map](https://github.com/wanglin2/mind-map) - 地图和地理信息服务平台。 `MIT` `Docker`
- [NextGIS Web](https://nextgis.com/nextgis-web/) - 用于地理空间数据管理、Web 地图发布和以 QGIS 为中心的协作工作流的 Web GIS 服务器。 ([演示](https://sandbox.nextgis.com), [源代码](https://github.com/nextgis/nextgisweb)) `GPL-3.0` `Docker`
- [Nominatim](https://nominatim.org/) - 用于在OpenStreetMap数据上进行地理编码（地址 -> 坐标）和反向地理编码（坐标 -> 地址）的服务器应用程序。 ([源代码](https://github.com/osm-search/Nominatim)) `GPL-2.0` `C`
- [Open Source Routing Machine (OSRM)](http://project-osrm.org/) - 高性能路由引擎，设计用于运行在OpenStreetMap数据上，并提供HTTP API、C++库接口和Node.js包装器。 ([演示](https://map.project-osrm.org/), [源代码](https://github.com/Project-OSRM/osrm-backend)) `BSD-2-Clause` `C++`
- [OpenRouteService](https://openrouteservice.org/) - 提供路线导航、等时线、时间距离矩阵、路线优化等功能的路线服务。 ([演示](https://openrouteservice.org/dev/#/api-docs/introduction), [源代码](https://github.com/GIScience/openrouteservice)) `GPL-3.0` `Docker/Java`
- [OpenStreetMap](https://www.openstreetmap.org/) - 协作项目，创建一个免费可编辑的世界地图。 ([源代码](https://github.com/openstreetmap/openstreetmap-website), [客户端](https://wiki.openstreetmap.org/wiki/Software)) `GPL-2.0` `Ruby`
- [OpenTripPlanner](https://www.opentripplanner.org/) - 基于OpenStreetMap数据的多模式旅行规划软件，使用发布的GTFS格式数据来建议使用本地公共交通系统的路线。 ([源代码](https://github.com/opentripplanner/OpenTripPlanner)) `LGPL-3.0` `Java/JavaScript`
- [OwnTracks Frontend](https://github.com/owntracks/frontend) - 地图和地理信息服务平台。 `MIT` `Docker`
- [OwnTracks Recorder](https://github.com/owntracks/recorder) `⚠` - 存储并访问由[OwnTracks](https://owntracks.org/)位置跟踪应用发布的数据。 `GPL-2.0` `C/Lua/deb/Docker`
- [Reitti](https://www.dedicatedcode.com/projects/reitti/) - 网站统计和数据分析平台。 地图和地理位置服务平台。 ([源代码](https://github.com/dedicatedcode/reitti)) `GPL-3.0` `Docker`
- [Scratch Map](https://github.com/ad3m3r5/scratch-map) - 网站统计和数据分析平台。 地图和地理位置服务平台。 `MIT` `Docker`
- [Seatable Plugin Map](https://github.com/seatable/seatable-plugin-map) - 地图和地理信息服务平台。 `MIT` `Docker`
- [Swing Client](https://github.com/geoffrey45/swing-client) - 地图和地理信息服务平台。 `MIT` `Docker`
- [TeslaMate](https://github.com/teslamate-org/teslamate) - 一款强大的特斯拉车辆数据记录器。 `MIT` `Elixir/Docker`
- [TileServer GL](https://tileserver.readthedocs.io/) - 使用 GL 样式的矢量和栅格地图。由 Mapbox GL Native 进行服务器端渲染。适用于 Mapbox GL JS、Android、iOS、Leaflet、OpenLayers、通过 WMTS 的 GIS 等的地图切片服务器。 ([源代码](https://github.com/maptiler/tileserver-gl)) `BSD-2-Clause` `Node.js/Docker`
- [Traccar](https://www.traccar.org/) - 用于追踪GPS位置的Java应用。支持大量追踪设备和协议，具有Android和iOS应用程序。拥有Web界面，可查看您的行程。 ([演示](https://demo.traccar.org/), [源代码](https://github.com/traccar)) `Apache-2.0` `Java`
- [TRIP](https://itskovacs-trip.netlify.app/) - 极简的兴趣点（POI）地图追踪与行程规划工具。 ([演示](https://itskovacs-trip.netlify.app/home), [源代码](https://github.com/itskovacs/trip)) `MIT` `Docker`


### 备份

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[备份](https://en.wikipedia.org/wiki/Backup)软件。

_相关: [档案和数字保存](#档案和数字保存)_

- [Backrest](https://garethgeorge.github.io/backrest/) - restic 备份的 Web UI 和编排器。 ([源代码](https://github.com/garethgeorge/backrest)) `GPL-3.0` `Docker/Go`
- [Backup X](https://github.com/jeessy2/backup-x) - 数据备份和恢复管理工具。 `MIT` `Docker`
- [Backupninja](https://0xacab.org/liberate/backupninja) - 轻量级、可扩展的元备份系统，提供集中方式配置和协调多种备份工具。 `GPL-2.0` `Shell`
- [BackupPC](https://github.com/backuppc/backuppc) - 数据备份和恢复工具。 `GPL-3.0` `Docker`
- [Bareos](https://www.bareos.org/) - 跨网络备份解决方案，可对所有主流操作系统的数据进行保存、归档和恢复。 ([源代码](https://github.com/bareos/bareos)) `AGPL-3.0` `C++/C`
- [Barman](https://pgbarman.org) - PostgreSQL 的备份和恢复管理器。 ([源代码](https://github.com/EnterpriseDB/barman)) `GPL-3.0` `Python`
- [Borg Backup Server](https://www.borgbackupserver.com) - 数据备份和恢复工具。 ([源代码](https://github.com/marcpope/borgbackupserver)) `GPL-3.0` `Docker`
- [Borg UI](https://docs.borgui.com) - 数据备份和恢复工具。 ([源代码](https://github.com/karanhudia/borg-ui)) `GPL-3.0` `Docker`
- [BorgBackup](https://www.borgbackup.org/) - 支持去重、压缩和认证加密的归档工具。 ([源代码](https://github.com/borgbackup/borg)) `BSD-3-Clause` `Python`
- [Burp](https://burp.grke.org/) - 网络备份和恢复程序。 ([源代码](https://github.com/grke/burp)) `AGPL-3.0` `C`
- [Civitai Data Manager](https://github.com/jmsltnv/civitai-data-manager) - 数据备份和恢复工具。 AI 驱动的智能应用和智能体平台。 `Apache-2.0` `Docker`
- [Clonezilla](https://clonezilla.org/) - 分区和磁盘镜像/克隆程序。 ([源代码](https://clonezilla.org/downloads/src/)) `GPL-2.0` `Perl/Shell/Other`
- [Dar](http://dar.linux.free.fr/) - Disk ARchive，功能丰富、健壮的归档和备份软件，类似 tar。 ([源代码](https://github.com/Edrusb/DAR)) `GPL-2.0` `C++`
- [Databasus](https://databasus.com/) - 支持 PostgreSQL、MySQL、MariaDB 和 MongoDB 的备份工具，提供 Web UI、外部存储（本地、S3、FTP、Google Drive 等）、通知（webhook、Discord、Slack 等）及团队管理功能。 ([源代码](https://github.com/databasus/databasus)) `Apache-2.0` `Docker`
- [Docker Volume Backup](https://offen.github.io/docker-volume-backup/) - 数据备份和恢复工具。 容器化部署和管理工具。 ([源代码](https://github.com/offen/docker-volume-backup)) `GPL-3.0` `Docker`
- [Duplicacy](https://duplicacy.com) - 跨平台加密备份工具，支持多种云端存储后端。 ([源代码](https://github.com/gilbertchen/duplicacy)) `MIT` `Docker`
- [Duplicati](https://www.duplicati.com) - 备份客户端，可将加密、增量、压缩的备份安全地存储到云存储服务和远程文件服务器。 ([源代码](https://github.com/duplicati/duplicati)) `LGPL-2.1` `C#`
- [Duplicity](https://duplicity.gitlab.io/) - 使用 rsync 算法的加密高效带宽备份工具。 ([源代码](https://gitlab.com/duplicity/duplicity)) `GPL-2.0` `Python`
- [Elysian](https://github.com/Aadityajoshi151/Elysian) - 数据备份和恢复工具。 书签收藏和链接管理工具。 电子书和阅读管理平台。 `MIT` `Docker`
- [Fog](https://www.fogproject.org/) - 克隆/镜像解决方案与救援套件。 ([源代码](https://github.com/FOGProject/fogproject)) `GPL-3.0` `PHP/Shell`
- [Git-Sync](https://github.com/AkashRajpurohit/git-sync/wiki) - 数据备份和恢复工具。 ([源代码](https://github.com/AkashRajpurohit/git-sync)) `GPL-3.0` `Docker`
- [Harborguard](https://github.com/HarborGuard/HarborGuard) - 数据备份和恢复管理工具。 `MIT` `Docker`
- [Kopia](https://kopia.io) - 跨平台备份工具，支持快照、加密和云端存储。 ([源代码](https://github.com/kopia/kopia)) `GPL-3.0` `Docker`
- [Minarca](https://minarca.org/) - 客户端-服务器备份平台，提供集中式 Web 控制台，支持通过 GUI 或 CLI 管理和恢复 Linux、Windows 和 macOS 备份。 ([源代码](https://gitlab.com/ikus-soft/minarca)) `AGPL-3.0` `Python`
- [Portabase](https://portabase.io/) - 服务器仪表盘工具，简化数据库实例的备份与恢复操作。 ([源代码](https://github.com/Portabase/portabase)) `Apache-2.0` `Docker`
- [Proxmox Backup Server](https://www.proxmox.com/en/proxmox-backup-server) - 企业级、客户端-服务器架构的备份解决方案，可备份虚拟机、容器和物理主机。 ([源代码](https://git.proxmox.com/?p=proxmox-backup.git;a=tree)) `GPL-3.0` `Rust`
- [rclone](https://rclone.org/) - 命令行程序，用于在不同云存储提供商之间同步文件和目录。 ([源代码](https://github.com/rclone/rclone)) `MIT` `Go`
- [Rdiff-backup](https://rdiff-backup.net/) - 反向增量备份工具，可通过网络或本地使用。 ([源代码](https://github.com/rdiff-backup/rdiff-backup)) `GPL-2.0` `Python`
- [Repliqate](https://lminlone.github.io/repliqate/) - 数据备份和恢复工具。 容器化部署和管理工具。 ([源代码](https://github.com/lminlone/repliqate)) `Apache-2.0` `Docker`
- [Restic](https://restic.net/) - 简单、快速、可验证、安全且高效的远程备份工具。 ([源代码](https://github.com/restic/restic)) `BSD-2-Clause` `Go`
- [Rsnapshot](https://rsnapshot.org/) - 基于 rsync 的文件系统快照工具。 ([源代码](https://github.com/rsnapshot/rsnapshot)) `GPL-2.0` `Perl`
- [Shield](https://github.com/shieldproject/shield) - 数据库系统备份与恢复的可插拔架构。 `MIT` `Go`
- [Uncloud](https://uncloud.run) - 服务器备份和管理平台。 ([源代码](https://github.com/psviderski/uncloud)) `GPL-3.0` `Docker`
- [UrBackup](https://www.urbackup.org/) - 面向 Windows、MacOS 和 Linux 的开源客户端/服务器网络备份。 ([源代码](https://github.com/uroni/urbackup_backend)) `AGPL-3.0` `C/C++`
- [Velld](https://velld.vercel.app) - 数据备份和恢复工具。 数据库管理和查询工具。 ([源代码](https://github.com/dendianugerah/velld)) `GPL-3.0` `Docker`
- [Vykar](https://vykar.borgbase.com) - 数据备份和恢复工具。 ([源代码](https://github.com/borgbase/vykar)) `GPL-3.0` `Docker`


### 媒体管理

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[数字媒体](https://en.wikipedia.org/wiki/Digital_media)管理工具和软件。

_相关: [自动化](#自动化), [流媒体](#流媒体), [流媒体 - 音频流媒体](#流媒体---音频流媒体), [流媒体 - 多媒体流媒体](#流媒体---多媒体流媒体), [流媒体 - 视频流媒体](#流媒体---视频流媒体)_

- [Bazarr](https://www.bazarr.media) - 字幕自动下载和管理工具。 ([源代码](https://github.com/morpheus65535/bazarr)) `GPL-3.0` `Docker`
- [Bgmi](https://github.com/BGmi/BGmi) - 自动追番工具，提供 CLI 和 Web UI 管理订阅的番剧（寻找维护者中）。 `MIT` `Python`
- [ChannelTube](https://github.com/TheWicklowWolf/ChannelTube) `⚠` - 使用 yt-dlp 定期从 YouTube 频道下载视频或音频。 `AGPL-3.0` `Docker`
- [Cobalt](https://cobalt.tools) - 快速便捷的在线媒体下载工具，支持多种平台。 ([源代码](https://github.com/imputnet/cobalt)) `GPL-3.0` `Docker`
- [Configarr](https://configarr.de/) - 同步 TRaSH 指南 + custom configs with Sonarr/Radarr。 ([源代码](https://github.com/raydak-labs/configarr)) `GPL-3.0` `TypeScript`
- [Deleterr](https://github.com/rfsbraz/deleterr) - 自动化媒体清理工具，根据可配置的规则从 Plex、Sonarr 和 Radarr 中删除已看过和陈旧的内容。 `MIT` `Docker`
- [Downtify](https://downtify.henriquesebastiao.com) `⚠` - 下载 Spotify 音乐并保留专辑封面和元数据。 ([源代码](https://github.com/henriquesebastiao/downtify)) `GPL-3.0` `Docker`
- [ebook2audiobook](https://github.com/DrewThomasson/ebook2audiobook) - 将电子书自动转换为有声书的工具。 `GPL-3.0` `Docker`
- [Elengrab](https://github.com/neosy/elengrab) - 快速跨平台视频和音频下载器与媒体查看器，提供灵活的格式与质量选项。支持 YouTube、Instagram、TikTok、Twitch 等 1000 多个网站。 ([演示](https://elengrab.n-hub.ru)) `AGPL-3.0` `Go/Docker`
- [Houndarr](https://av1155.github.io/houndarr/) - 为 Radarr、Sonarr、Lidarr、Readarr 和 Whisparr 定期搜索积压内容。以小批量、限速的方式处理缺失和未达截断值的项目，并为每个项目设置冷却时间和每小时上限，避免压垮索引器。 ([源代码](https://github.com/av1155/houndarr)) `AGPL-3.0` `Python/Docker`
- [Iptv M3u Maker](https://github.com/EvilCult/iptv-m3u-maker) - IPTV 国内+国外 电视台直播源m3u文件, 收集&汇总&本地源脚本。 `MIT` `HTML`
- [Iptv Sources](https://github.com/HerbertHe/iptv-sources) - 自动更新 IPTV 源。 `MIT` `TypeScript/Docker`
- [Iptv Speed Tester](https://github.com/evecus/IPTV-Speed-Tester) - Iptv Speed Tester 是一个自托管的  应用。 `MIT` `Docker`
- [Iptv](https://github.com/rebeliptv/iptv) - Automatic M3U playlist and XML 指南 updater for IPTV clients with interactive web 界面. `MIT` `Go/Docker`
- [Iptvnator](https://github.com/4gray/iptvnator) - 跨平台 IPTV 播放器，支持 m3u/m3u8 播放列表、收藏夹、节目指南和回看功能。 `MIT` `TypeScript`
- [Jackett](https://github.com/Jackett/Jackett) - 为多个 BitTorrent 追踪站提供统一 API 查询接口。 `GPL-3.0` `Docker`
- [Kaloscope](https://kaloscope.org) - 工作流驱动的本地媒体管理器，支持番剧、漫画、小说、电影等多种媒体类型的自动化管理。 ([源代码](https://github.com/kaloscope/kaloscope)) `GPL-3.0` `Python/Docker`
- [Katelyatv](https://github.com/katelya77/KatelyaTV) - 一个基于MoonTV(LunaTV)二次开发的项目。新项目：https://GitHub.com/Decohererk/DecoTV。 `MIT` `TypeScript`
- [Kometa](https://kometa.wiki) - Plex 媒体库的元数据管理和自定义工具。 ([源代码](https://github.com/Kometa-Team/Kometa)) `GPL-3.0` `Docker`
- [Kvideo](https://github.com/KuekHaoYang/KVideo) - 一个基于 Next.js 16 构建的现代化视频聚合播放平台。采用独特的 "Liquid Glass" 设计语言，提供流畅的视觉体验和强大的视频搜索功能。 `MIT` `TypeScript`
- [Libretv](https://github.com/bestZwei/LibreTV) - 不要fork此仓库，去fork上游：。 `MIT` `JavaScript`
- [Lidarr](https://lidarr.audio/) - 面向 Usenet 和 BitTorrent 用户的音乐收藏管理器。 ([源代码](https://github.com/Lidarr/Lidarr)) `GPL-3.0` `C#/Docker`
- [LidaTube](https://github.com/TheWicklowWolf/LidaTube) `⚠` - 通过 yt-dlp 查找和获取缺失的 Lidarr 专辑。 `GPL-3.0` `Docker`
- [Lidify](https://github.com/TheWicklowWolf/Lidify) `⚠` - 一款基于选定的 Lidarr 艺术家提供推荐的音乐发现工具，使用 Spotify 或 LastFM。 `MIT` `Docker`
- [Managarr](https://github.com/Dark-Alex-17/managarr) - Managarr 是一个自托管的  应用。 `GPL-3.0` `Docker`
- [Media Manager](https://github.com/laravel-admin-extensions/media-manager) - Media Manager 是一个自托管的  应用。 `MIT` `Docker`
- [Mediatracker](https://github.com/bonukai/MediaTracker) - Mediatracker 是一个自托管的  应用。 `MIT` `Docker`
- [Medusa](https://github.com/pymedusa/Medusa) - 自动化的视频库管理器，专为电视剧集设计。它会监控你喜欢的剧集的新剧集发布，并在发布时自动处理相关任务。 ([客户端](https://github.com/medusajs/nextjs-starter-medusa)) `GPL-3.0` `Python`
- [MeTube](https://github.com/alexta69/metube) - 用于 youtube-dl 的 Web 图形用户界面，支持播放列表。允许从数十个网站下载视频。 `AGPL-3.0` `Python/Node.js/Docker`
- [Migu Video](https://github.com/develop202/migu_video) - Migu Video 是一个自托管的  应用。 `MIT` `Docker`
- [MKVPriority](https://github.com/kennethsible/mkvpriority) - 使用可配置的优先级评分选择首选音频和字幕轨道，并设置相应的默认和强制标志。 `MIT` `Python/Docker`
- [Moontvplus](https://github.com/mtvpls/MoonTVPlus) - Moontvplus 是一个自托管的  应用。 `MIT` `Docker`
- [Movary](https://github.com/leepeuker/movary) `⚠` - 用于追踪和评分已观看电影的 Web 应用。 ([演示](https://github.com/leepeuker/movary?tab=readme-ov-file#demo)) `MIT` `Docker/PHP`
- [MyTube](https://github.com/franklioxygen/MyTube) `⚠` - 支持 yt-dlp 的视频下载器和播放器，带有频道订阅、云端上传支持和本地媒体库管理功能。 ([演示](https://mytube-demo.vercel.app)) `MIT` `Node.js/Docker`
- [nefarious](https://lardbit.github.io/nefarious/) - 自动下载电影和电视剧。 ([源代码](https://github.com/lardbit/nefarious)) `GPL-3.0` `Python`
- [Ombi](https://ombi.io/) - 适用于 Plex/Emby 的内容请求系统，可连接 SickRage、CouchPotato、Sonarr，功能不断增长。 ([演示](https://app.ombi.io/), [源代码](https://github.com/Ombi-app/Ombi)) `GPL-2.0` `C#/deb`
- [Pinchflat](https://github.com/kieraneglin/pinchflat) `⚠` - 使用 yt-dlp 构建的 YouTube 内容下载工具。 `AGPL-3.0` `Docker`
- [PodFetch](https://samtv12345.github.io/PodFetch) - 简洁高效的播客下载器。 ([源代码](https://github.com/SamTV12345/PodFetch)) `Apache-2.0` `Docker/Rust`
- [Posterizarr](https://github.com/fscorrupt/posterizarr) - Posterizarr 是一个自托管的  应用。 `GPL-3.0` `Docker`
- [Prowlarr](https://prowlarr.com) - 索引器管理工具，为 Starr 应用提供统一的索引器管理。 ([源代码](https://github.com/Prowlarr/Prowlarr)) `GPL-3.0` `Docker`
- [Radarr](https://radarr.video/) - 通过 Usenet 和 BitTorrent 自动下载电影（Sonarr 的分支）。 ([源代码](https://github.com/Radarr/Radarr)) `GPL-3.0` `C#/Docker`
- [Ratelog](https://ratelog.org) - 电影追踪与评分应用（Letterboxd 的替代品）。 ([源代码](https://github.com/golmenero/ratelog)) `AGPL-3.0` `Docker`
- [Readarr](https://readarr.com) - 电子书和有声书自动下载管理器（Sonarr for Ebooks），支持 Usenet 和 BitTorrent。 ([源代码](https://github.com/Readarr/Readarr)) `GPL-3.0` `C#/Docker`
- [Reaparr](https://www.reaparr.rocks/) `⚠` - 跨平台 Plex 媒体下载器，可将其他 Plex 服务器的媒体无缝添加到你的服务器中。 ([源代码](https://github.com/Reaparr/Reaparr)) `GPL-3.0` `Docker`
- [Recyclarr](https://recyclarr.dev) - Recyclarr 是一个自托管的  应用。 ([源代码](https://github.com/recyclarr/recyclarr)) `GPL-3.0` `Docker`
- [Replex](https://github.com/lostb1t/replex) - HTTP 反向代理和流量管理工具。 `MIT` `Docker`
- [Seerr](https://github.com/seerr-team/seerr) - 管理你的媒体库请求，支持 Plex、Jellyfin 和 Emby 媒体服务器（Overseerr 的分支）。 `MIT` `Docker/Node.js`
- [Sonarr](https://sonarr.tv/) - 自动化的电视剧下载和管理工具，适用于Usenet和BitTorrent。它能够获取、排序和重命名新的剧集，并在更高质量的格式可用时自动提升已下载文件的质量。 ([源代码](https://github.com/Sonarr/Sonarr)) `GPL-3.0` `C#/Docker`
- [SonaShow](https://github.com/TheWicklowWolf/SonaShow) - SonaShow 是一个自托管的  应用。 `GPL-3.0` `Docker`
- [Tautulli](https://tautulli.com) - Plex 媒体服务器的监控和统计分析工具。 ([源代码](https://github.com/Tautulli/Tautulli)) `GPL-3.0` `Docker`
- [Tracktor](https://tracktor.bytedge.in) - Tracktor 是一个自托管的  应用。 ([源代码](https://github.com/javedh-dev/tracktor)) `GPL-3.0` `Docker`
- [TrackWatch](https://trackwatch.emlopezr.com) `⚠` - Spotify 自动音乐发行追踪器，支持邮件通知、唱片集生成和无效曲目清理（Release Radar 替代品）。 ([源代码](https://github.com/emlopezr/trackwatch)) `MIT` `Docker`
- [tubesync](https://github.com/meeb/tubesync) `⚠` - 将YouTube频道和播放列表同步到本地托管的媒体服务器。 `AGPL-3.0` `Docker/Python`
- [Videotogether](https://github.com/VideoTogether/VideoTogether) - Videotogether 是一个自托管的  应用。 `MIT` `Docker`
- [Watcharr](https://github.com/sbondCo/Watcharr) - 添加并跟踪你正在观看的所有剧集和电影。支持用户认证，拥有现代简洁的界面，并且设置非常简单。 `MIT` `Docker`
- [Wizarr](https://wizarr.dev) - 自托管的媒体服务器用户邀请和管理系统，专为 Jellyfin、Plex 和 Emby 设计。 ([源代码](https://github.com/wizarrrr/wizarr)) `MIT` `Python/Docker`
- [Yamtrack](https://github.com/FuzzyGrim/Yamtrack) `⚠` - 媒体追踪器，可用于电影、电视剧、动漫、漫画、电子游戏和书籍。 ([演示](https://github.com/FuzzyGrim/Yamtrack?tab=readme-ov-file#demo)) `AGPL-3.0` `Docker/Python`
- [ydl_api_ng](https://github.com/Totonyus/ydl_api_ng) - 简单的youtube-dl REST API，用于在远程服务器上启动下载。 `GPL-3.0` `Python`
- [Youtarr](https://github.com/DialmasterOrg/Youtarr) `⚠` - 通过 yt-dlp 按计划从 YouTube 频道下载视频，带有 Web UI 供浏览和选择性下载，支持 Plex 集成和 Jellyfin/Kodi/Emby 的 NFO 元数据生成。 `ISC` `Docker`
- [youtube-dl-nas](https://hyeonsangjeon.github.io/youtube-dl-nas/) `⚠` - 带身份验证的 yt-dlp 下载队列，支持视频、音频和字幕，具备历史记录、移动端分享和 NAS 文件管理（youtube-dl-server 的分支）。 ([源代码](https://github.com/hyeonsangjeon/youtube-dl-nas)) `MIT` `Python/Docker`
- [YoutubeDL-Material](https://github.com/Tzahi12345/YoutubeDL-Material) - 基于 Web 的视频下载管理工具。 `GPL-3.0` `Docker`
- [YoutubeDL-Server](https://github.com/nbr23/youtube-dl-server) - Youtube-DL 的 Web 和 REST 接口，用于将视频下载到服务器上。 `MIT` `Python/Docker`
- [YTPTube](https://github.com/arabcoders/ytptube) - YTPTube 是一个自托管的  应用。 `GPL-3.0` `Docker`


### 客户关系管理（CRM）

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[客户关系管理 (CRM)](https://en.wikipedia.org/wiki/Customer_relationship_management) 是组织用来管理、分析和改善与客户互动的战略过程。

_相关: [通信 - 电子邮件 - 邮件列表和通讯](#通信---电子邮件---邮件列表和通讯), [分析](#分析), [日历和联系人](#日历和联系人)_

- [Atomic CRM](https://http://marmelab.com/atomic-crm/) - 客户关系和销售管理平台。 ([源代码](https://github.com/marmelab/atomic-crm)) `GPL-3.0` `Docker`
- [Corteza](https://docs.cortezaproject.org) - 包含统一工作区、企业消息和低代码环境的CRM，可快速且安全地交付基于记录的管理解决方案。 ([演示](https://latest.cortezaproject.org), [源代码](https://github.com/cortezaproject/corteza)) `Apache-2.0` `Go`
- [Django-CRM](https://DjangoCRM.github.io/info/) - 带有任务管理、邮件营销等功能的分析型 CRM。Django CRM 适用于个人使用、各类规模的企业或自由职业者，设计上支持轻松定制和快速开发。 ([源代码](https://github.com/DjangoCRM/django-crm)) `AGPL-3.0` `Python`
- [EspoCRM](https://www.espocrm.com/) - 具有设计为单页应用程序的前端和REST API的CRM系统。 ([演示](https://demo.espocrm.com/), [源代码](https://github.com/espocrm/espocrm)) `AGPL-3.0` `PHP`
- [Krayin](https://krayincrm.com/) - 中小型企业和大型企业的CRM解决方案，提供完整的客户生命周期管理。 ([演示](https://demo.krayincrm.com/), [源代码](https://github.com/krayin/laravel-crm)) `MIT` `PHP`
- [Laudspeaker](https://laudspeaker.com/?ref=github) - 客户关系和销售管理平台。 ([源代码](https://github.com/laudspeaker/laudspeaker)) `GPL-3.0` `Docker`
- [Meerkat CRM](https://fbuchner.github.io/meerkat-crm/) - 客户关系和销售管理平台。 ([源代码](https://github.com/fbuchner/meerkat-crm)) `GPL-3.0` `Docker`
- [Ocrmypdf](https://github.com/ocrmypdf/OCRmyPDF) - 客户关系和销售管理平台。 `MIT` `Docker`
- [SuiteCRM](https://suitecrm.com) - 获奖的企业级开源客户关系管理系统。 ([源代码](https://github.com/SuiteCRM/SuiteCRM)) `AGPL-3.0` `PHP`
- [Twenty](https://twenty.com) - 现代化的 CRM，兼具灵活性、先进功能和时尚设计。 ([源代码](https://github.com/twentyhq/twenty)) `AGPL-3.0` `Docker`


### 家谱研究

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[家谱软件](https://en.wikipedia.org/wiki/Genealogy_software)，用于记录、组织和发布家谱数据。

- [Genea.app](https://www.genea.app/) - 一款注重隐私的家谱工具，任何人都可以用来创建或编辑家谱。数据以 GEDCOM 格式存储，所有处理均在浏览器中完成。 ([源代码](https://github.com/genea-app/genea-app)) `MIT` `JavaScript`
- [Genealogy](https://genealogy.kreaweb.be/) - 记录家庭成员及其关系并构建家谱。 ([演示](https://genealogy.kreaweb.be/), [源代码](https://github.com/MGeurts/genealogy)) `MIT` `PHP`
- [GeneWeb](https://github.com/geneweb/geneweb/wiki) - 可以离线使用或作为 Web 服务使用的家谱软件。 ([源代码](https://github.com/geneweb/geneweb)) `GPL-2.0` `OCaml`
- [Gramps Web](https://www.grampsweb.org/) - 用于协同基于Gramps的家谱研究的Web应用，与Gramps开源家谱研究桌面应用兼容。 ([演示](https://gramps-project.github.io/gramps-web-api/), [源代码](https://github.com/gramps-project/gramps-web-api)) `AGPL-3.0` `Docker`
- [webtrees](https://www.webtrees.net) - 领先的在线协作家谱应用。 ([演示](https://dev.webtrees.net/demo-stable/index.php?ctype=gedcom&ged=demo), [源代码](https://github.com/fisharebest/webtrees)) `GPL-3.0` `PHP`


### 容器

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[操作系统级](https://en.wikipedia.org/wiki/OS-level_virtualization)虚拟化。

- [AnyAppStart](https://github.com/aceberg/AnyAppStart) - 容器化部署和管理工具。 `Apache-2.0` `Docker`
- [Atheos Docker](https://github.com/Atheos/Atheos-Docker) - 基于 Web 云 IDE and code editor with minimal footprint and requirements. `MIT` `Docker`
- [Container Hub](https://github.com/eznix86/docker-registry-ui) - 容器化部署和管理工具。 AI 驱动的智能应用和智能体平台。 `GPL-3.0` `Docker`
- [Containers](https://github.com/bitnami/containers) - Bitnami 容器镜像。 `MIT` `Shell/Docker`
- [Cup](https://cup.sergi0g.dev) - 容器化部署和管理工具。 AI 驱动的智能应用和智能体平台。 ([源代码](https://github.com/sergi0g/cup)) `GPL-3.0` `Docker`
- [Davical Docker](https://github.com/fintechstudios/davical-docker) - Standalone DAViCal Docker 图片 (based on official PHP 图片)。 `MIT` `PHP/Docker`
- [Dockcheck](https://github.com/mag37/dockcheck) - 容器化部署和管理工具。 AI 驱动的智能应用和智能体平台。 `GPL-3.0` `Docker`
- [Docker 1panel](https://github.com/okxlin/docker-1panel) - Docker 1panel 是一个自托管的  应用。 `MIT` `Docker`
- [Docker Chromium](https://github.com/linuxserver/docker-chromium) - Docker Chromium 是一个自托管的  应用。 `MIT` `Docker`
- [Docker Code Server](https://github.com/linuxserver/docker-code-server) - Docker Code Server 是一个自托管的  应用。 `MIT` `Docker`
- [Docker Compose](https://docs.docker.com/compose/) - 定义和运行多容器 Docker 应用。 ([源代码](https://github.com/docker/compose)) `Apache-2.0` `Go`
- [Docker Filezilla](https://github.com/jlesage/docker-filezilla) - Docker Filezilla 是一个自托管的  应用。 `MIT` `Docker`
- [Docker Flare](https://github.com/soulteary/docker-flare) - Docker Flare 是一个自托管的  应用。 `MIT` `Docker`
- [Docker Flarum](https://github.com/mondediefr/docker-flarum) - Docker Flarum 是一个自托管的  应用。 `MIT` `Docker`
- [Docker Handbrake](https://github.com/jlesage/docker-handbrake) - Docker Handbrake 是一个自托管的  应用。 `MIT` `Docker`
- [Docker Hexo](https://github.com/spurin/docker-hexo) - Docker Hexo 是一个自托管的  应用。 `MIT` `Docker`
- [Docker Image Pusher](https://github.com/tech-shrimp/docker_image_pusher) - Docker Image Pusher 是一个自托管的  应用。 `MIT` `Docker`
- [Docker Jitsi Meet](https://github.com/jitsi/docker-jitsi-meet) - Docker Jitsi Meet 是一个自托管的  应用。 `MIT` `Docker`
- [Docker Kspeeder](https://github.com/linkease/docker_kspeeder) - Docker Kspeeder 是一个自托管的  应用。 `MIT` `Docker`
- [Docker Mkvtoolnix](https://github.com/jlesage/docker-mkvtoolnix) - Docker Mkvtoolnix 是一个自托管的  应用。 `MIT` `Docker`
- [Docker Modem](https://github.com/apocas/docker-modem) - Docker Modem 是一个自托管的  应用。 `MIT` `Docker`
- [Docker Port Viewer](https://github.com/hollowpnt92/docker-port-viewer) - Docker Port Viewer 是一个自托管的  应用。 `MIT` `Docker`
- [Docker Registry Browser](https://github.com/klausmeyer/docker-registry-browser) - 容器化部署和管理工具。 `GPL-3.0` `Docker`
- [Docker Rss](https://github.com/thebigbone/docker-rss) - Docker Rss 是一个自托管的  应用。 `MIT` `Docker`
- [Docker Superset](https://github.com/amancevice/docker-superset) - Docker Superset 是一个自托管的  应用。 `MIT` `Docker`
- [Docker Swarm](https://docs.docker.com/engine/swarm/) - 管理 Docker 引擎集群。 ([源代码](https://github.com/moby/swarmkit)) `Apache-2.0` `Go`
- [Docker Switchboard](https://github.com/cfstcyr/docker-switchboard) - Docker Switchboard 是一个自托管的  应用。 `MIT` `Docker`
- [Docker Updater](https://github.com/liquidguru/docker-updater) - Docker Updater 是一个自托管的  应用。 `MIT` `Docker`
- [Docker Wechat](https://github.com/RICwang/docker-wechat) - Docker Wechat 是一个自托管的  应用。 `MIT` `Docker`
- [Docker.ui](https://github.com/gohutool/docker.ui) - Docker.ui 是一个自托管的  应用。 `MIT` `Docker`
- [Docker](https://www.docker.com/) - 为开发者和系统管理员构建、发布和运行分布式应用的平台。 ([源代码](https://www.docker.com/community/open-source/)) `Apache-2.0` `Go`
- [Dockerfile](https://github.com/typecho/Dockerfile) - Dockerfile 是一个自托管的  应用。 `MIT` `Docker`
- [Dockerizalo](https://github.com/undernightcore/dockerizalo) - 容器化部署和管理工具。 AI 驱动的智能应用和智能体平台。 `GPL-3.0` `Docker`
- [Dockhand](https://dockhand.pro) - 容器化部署和管理工具。 ([源代码](https://github.com/Finsys/dockhand)) `GPL-3.0` `Docker`
- [Docking Station](https://github.com/LooLzzz/docking-station) - 容器化部署和管理工具。 AI 驱动的智能应用和智能体平台。 `GPL-3.0` `Docker`
- [Dockpeek](https://github.com/dockpeek/dockpeek) - 容器化部署和管理工具。 AI 驱动的智能应用和智能体平台。 `Apache-2.0` `Docker`
- [DockTail](https://docktail.org) - 容器化部署和管理工具。 AI 驱动的智能应用和智能体平台。 ([源代码](https://github.com/marvinvr/docktail)) `GPL-3.0` `Docker`
- [Dockwatch](https://dockwatch.wiki) - 容器化部署和管理工具。 AI 驱动的智能应用和智能体平台。 ([源代码](https://github.com/Notifiarr/dockwatch)) `GPL-3.0` `Docker`
- [Doku](https://github.com/amerkurev/doku) - 容器化部署和管理工具。 `Apache-2.0` `Docker`
- [DweebUI](https://www.dweebui.com/) - 容器化部署和管理工具。 AI 驱动的智能应用和智能体平台。 ([源代码](https://github.com/lllllllillllllillll/DweebUI)) `MIT` `Docker`
- [ImgCompress](https://imgcompress.karimzouine.com) - 完全运行于 Docker 的图像处理工具，支持压缩、格式转换、调整尺寸、批量处理，以及使用本地 AI 去除背景。 ([源代码](https://github.com/karimz1/imgcompress)) `GPL-3.0` `Docker`
- [Lazydocker](https://github.com/jesseduffield/lazydocker) - The lazier way to 管理 everything Docker。 `MIT` `Go`
- [LoggiFly](https://clemcer.github.io/LoggiFly/) - 服务器和服务的监控与告警平台。 容器化部署和管理工具。 AI 驱动的智能应用和智能体平台。 ([源代码](https://github.com/clemcer/LoggiFly)) `GPL-3.0` `Docker`
- [LXC](https://linuxcontainers.org/lxc/) - Linux 内核容器特性的用户空间接口。 ([源代码](https://github.com/lxc/lxc)) `GPL-2.0` `C`
- [LXD](https://linuxcontainers.org/lxd/) - 容器“管理器”，为 LXC 提供更好的用户体验。 ([源代码](https://github.com/canonical/lxd)) `Apache-2.0` `Go`
- [Neko](https://neko.m1k1o.net) - 在 Docker 中运行并使用 WebRTC 的虚拟浏览器。 ([源代码](https://github.com/m1k1o/neko)) `Apache-2.0` `Docker/Go`
- [OpenVZ](https://github.com/OpenVZ) - Linux 的基于容器的虚拟化。 ([源代码](https://src.openvz.org/projects/OVZ)) `GPL-2.0` `C`
- [Openwrt Docker](https://github.com/SuLingGG/OpenWrt-Docker) - Openwrt Docker 是一个自托管的  应用。 `MIT` `Docker`
- [Oxker](https://github.com/mrjackwills/oxker) - 容器化部署和管理工具。 AI 驱动的智能应用和智能体平台。 `GPL-3.0` `Docker`
- [PatchPanda](https://github.com/dkorecko/PatchPanda) - 容器化部署和管理工具。 `GPL-3.0` `Docker`
- [Pms Docker](https://github.com/plexinc/pms-docker) - Pms Docker 是一个自托管的  应用。 `MIT` `Docker`
- [Podman](https://podman.io) - 无守护进程的容器引擎，支持以 root 或 rootless 模式运行。可直接 `alias docker=podman`。 ([源代码](https://github.com/containers/podman)) `Apache-2.0` `Go`
- [Portainer Community Edition](https://www.portainer.io/) - 简单易用的 Docker 管理界面。 ([源代码](https://github.com/portainer/portainer)) `Zlib` `Go`
- [Portall](https://github.com/need4swede/Portall) - 容器化部署和管理工具。 AI 驱动的智能应用和智能体平台。 `MIT` `Docker`
- [ProxCenter](https://www.proxcenter.io) - ProxCenter 是一个自托管的  应用。 ([源代码](https://github.com/adminsyspro/proxcenter-ui)) `GPL-3.0` `Docker`
- [Quant Ux Docker](https://github.com/bmcgonag/quant-ux-docker) - Quant Ux Docker 是一个自托管的  应用。 `MIT` `Docker`
- [Rclonebrowser Docker](https://github.com/romancin/rclonebrowser-docker) - Rclonebrowser Docker 是一个自托管的  应用。 `MIT` `Docker`
- [Sablier](https://sablierapp.dev/) - 按需启动和停止 Docker 容器的反向代理。 ([源代码](https://github.com/sablierapp/sablier)) `GPL-3.0` `Docker`
- [systemd-nspawn](https://www.freedesktop.org/software/systemd/man/systemd-nspawn.html) - 轻量级、类似 chroot 的环境，可直接在 systemd 下运行操作系统或命令。 ([源代码](https://github.com/systemd/systemd)) `GPL-2.0` `C`
- [Taiga Docker](https://github.com/taigaio/taiga-docker) - Taiga Docker 是一个自托管的  应用。 `MIT` `Docker`
- [Teleport](https://goteleport.com/) - 用于 SSH、Kubernetes、Web 应用和数据库的证书颁发机构和访问平面。 ([源代码](https://github.com/gravitational/teleport)) `Apache-2.0` `Go/Docker/K8S`
- [Traccar Docker](https://github.com/traccar/traccar-docker) - Traccar Docker 是一个自托管的  应用。 `MIT` `Docker`
- [Tugtainer](https://github.com/Quenary/tugtainer) - 数据备份和恢复工具。 容器化部署和管理工具。 AI 驱动的智能应用和智能体平台。 `GPL-3.0` `Docker`
- [Vcompose](https://github.com/zbrave/vcompose) - Vcompose 是一个自托管的  应用。 `MIT` `Docker`
- [Vnstat Docker](https://github.com/vergoh/vnstat-docker) - 网络流量监控工具。 `MIT` `Docker`
- [Webtop](https://github.com/linuxserver/docker-webtop) - Webtop 是一个自托管的  应用。 `GPL-3.0` `Docker`
- [Yacht](https://github.com/SelfhostedPro/Yacht) - 容器化部署和管理工具。 AI 驱动的智能应用和智能体平台。 `MIT` `Docker`


### 密码管理器

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[密码管理器](https://en.wikipedia.org/wiki/Password_manager)允许用户存储、生成和管理他们在本地应用程序和在线服务中的密码。

- [2FAuth](https://github.com/Bubka/2FAuth) - 管理您的双因素认证 (2FA) 账户并生成其安全码。 ([演示](https://demo.2fauth.app/)) `AGPL-3.0` `PHP/Docker`
- [AliasVault](https://www.aliasvault.net) - 端到端加密的密码管理器，内置电子邮件别名生成器和服务器。 ([源代码](https://github.com/aliasvault/aliasvault)) `MIT` `Docker`
- [Authman](https://github.com/simular/authman-server) - 身份认证和访问控制解决方案。 `MIT` `Docker`
- [Bitwarden Rs](https://github.com/dani-garcia/bitwarden_rs) - 密码和敏感凭据的安全管理工具。 `MIT` `Docker`
- [Bitwarden](https://bitwarden.com/) `⚠` - 带有网页应用、浏览器扩展和移动应用的密码管理器。 ([源代码](https://github.com/bitwarden/server)) `AGPL-3.0` `Docker/C#`
- [Cap](https://trycap.dev) - 自托管验证码系统，无需第三方服务。 ([源代码](https://github.com/tiagozip/cap)) `GPL-3.0` `Docker`
- [Einvault](https://github.com/davefatkin/EinVault) - 密码和敏感凭据的安全管理工具。 `MIT` `Docker`
- [FlashPaper](https://github.com/AndrewPaglusch/FlashPaper) - 密码和凭据安全管理工具。 `GPL-3.0` `Docker`
- [Kontoj](https://kontoj.galaksio.tech) - 密码和凭据安全管理工具。 ([源代码](https://github.com/galaksiotech/kontoj)) `MIT` `Docker`
- [OpenBao](https://openbao.org/) - 密钥和加密凭据的安全管理平台，Vault 的替代品。 ([源代码](https://github.com/openbao/openbao)) `GPL-3.0` `Docker`
- [OrigamiVault](https://github.com/origamivault/origamivault) - 密码和凭据安全管理工具。 `GPL-3.0` `Docker`
- [Padloc](https://padloc.app) - 现代开源密码管理器，支持团队协作。提供 Web PWA、浏览器扩展、桌面和移动客户端。 ([源代码](https://github.com/padloc/padloc)) `AGPL-3.0` `TypeScript/Docker`
- [Passbolt](https://www.passbolt.com/) - 协作式密码管理器。 ([源代码](https://github.com/passbolt/passbolt_api)) `AGPL-3.0` `PHP/deb/K8S/Docker`
- [PassIt](https://passit.io/) - 简单的密码管理工具，具有按组和用户共享的功能，但没有管理界面。 ([演示](https://app.passit.io/), [源代码](https://gitlab.com/passit)) `AGPL-3.0` `Docker/Python`
- [Psono](https://psono.com/) - 面向企业的密码管理器。 ([演示](https://www.psono.pw), [源代码](https://gitlab.com/esaqa/psono/psono-fileserver)) `Apache-2.0` `Python`
- [Pswd](https://github.com/remvze/pswd) - 密码和敏感凭据的安全管理工具。 `MIT` `Docker`
- [PWgen](https://github.com/jocxfin/pwgen) - 密码和凭据安全管理工具。 `MIT` `Docker`
- [Teampass](https://teampass.net/) - 专为以协作方式管理密码而设计的密码管理器。使用一个对称密钥加密所有共享/团队密码，并在服务器端以文件和数据库的形式存储。适用于任何 Apache、MySQL 和 PHP 服务器。 ([源代码](https://github.com/nilsteampassnet/TeamPass)) `GPL-3.0` `PHP`
- [VaulTLS](https://github.com/7ritn/VaulTLS) - 密码和敏感凭据的安全管理工具。 `GPL-3.0` `Docker`
- [Vaultwarden](https://github.com/dani-garcia/vaultwarden) - 用Rust编写的轻量级Bitwarden服务器API实现。 `GPL-3.0` `Rust/Docker`
- [YeetFile](https://github.com/benbusby/yeetfile) - 密码和敏感凭据的安全管理工具。 `Apache-2.0` `Docker`
- [Zero-TOTP](https://zero-totp.com) - 基于零知识加密的完整、可靠、安全且零信任的 Web 应用，用于存储您的 TOTP 验证码。 ([源代码](https://github.com/SeaweedbrainCY/zero-totp)) `GPL-3.0` `Docker`


### 工单

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[帮助台](https://en.wikipedia.org/wiki/Help_desk_software)、[缺陷](https://en.wikipedia.org/wiki/Bug_tracking_system)和[问题](https://en.wikipedia.org/wiki/Issue_tracking_system)跟踪软件，用于跟踪用户请求、缺陷和缺失的功能。

_相关: [任务管理和待办清单](#任务管理和待办清单), [软件开发 - 项目管理](#软件开发---项目管理)_

- [ARA](https://ara.recordsansible.org) - 工单管理和 Helpdesk 客服系统。 ([源代码](https://github.com/ansible-community/ara)) `GPL-3.0` `Docker`
- [BugPin](https://bugpin.io) - 面向 Web 应用的可视化缺陷报告与工单工具。 ([源代码](https://github.com/aranticlabs/bugpin)) `AGPL-3.0/MIT` `Docker`
- [Bugzilla](https://www.bugzilla.org/) - 通用缺陷跟踪器和测试工具，最初由Mozilla项目开发和使用。 ([源代码](https://github.com/bugzilla/bugzilla)) `MPL-2.0` `Perl`
- [Cert Warden](https://www.certwarden.com/) - 工单管理和 Helpdesk 客服系统。 ([源代码](https://github.com/gregtwallace/certwarden)) `GPL-3.0` `Docker`
- [ConvertX](https://github.com/C4illin/ConvertX) - 支持超过一千种不同格式的在线文件转换器。 `AGPL-3.0` `Docker`
- [Frappe Helpdesk](https://frappe.io/helpdesk) - 帮助台软件，帮助您简化公司的支持、提供简单的设置、干净的用户界面和自动化工具来高效解决客户查询。 ([源代码](https://github.com/frappe/helpdesk)) `AGPL-3.0` `Docker`
- [FreeScout](https://freescout.net/) - 基于电子邮件的客户支持应用、工单系统和共享邮箱（Zendesk 和 Help Scout 的替代品）。 ([演示](https://demo.freescout.net/login), [源代码](https://github.com/freescout-help-desk/freescout)) `AGPL-3.0` `PHP/Docker`
- [GlitchTip](https://glitchtip.com) - 用于收集应用程序错误报告的错误跟踪应用。 ([源代码](https://gitlab.com/glitchtip/glitchtip)) `MIT` `Python/Docker/K8S`
- [HortusFox](https://hortusfox.github.io) - 协作式植物管理与追踪系统，适合植物爱好者。 ([源代码](https://github.com/danielbrendel/hortusfox-web)) `MIT` `PHP/Docker`
- [ITFlow](https://itflow.org) - 面向MSP（托管服务提供商）的客户IT文档、工单、发票和会计管理。 ([演示](https://demo.itflow.org), [源代码](https://github.com/itflow-org/itflow)) `GPL-3.0` `PHP`
- [Libredesk](https://libredesk.io/) - 现代化全渠道客户支持平台，支持实时聊天、电子邮件等，单二进制文件应用。 ([演示](https://demo.libredesk.io), [源代码](https://github.com/abhinavxd/libredesk)) `AGPL-3.0` `Docker/Go/Node.js`
- [MantisBT](https://www.mantisbt.org/) - 缺陷追踪工具，最适合软件开发场景。 ([演示](https://www.mantisbt.org/bugs/my_view_page.php), [源代码](https://github.com/mantisbt/mantisbt)) `GPL-2.0` `PHP`
- [mkcert Web UI](https://github.com/jeffcaldwellca/mkcertWeb) - 工单管理和 Helpdesk 客服系统。 `GPL-3.0` `Docker`
- [osTicket](https://osticket.com) - 工单管理和 Helpdesk 客服系统。 ([源代码](https://github.com/osTicket/osTicket)) `GPL-3.0` `Docker`
- [OTOBO](https://otobo.io/en/) - 灵活的基于 Web 的工单系统，用于客户服务、帮助台和 IT 服务管理。 ([演示](https://otobo.io/en/service-management-plattform/otobo-demo/), [源代码](https://github.com/RotherOSS/otobo)) `GPL-3.0` `Perl/Docker`
- [Peppermint](https://peppermint.sh) - 轻量级工单管理和 Helpdesk 系统。 ([源代码](https://github.com/Peppermint-Lab/peppermint)) `Apache-2.0` `Docker`
- [PlanarAlly](https://www.planarally.io/) - 工单管理和 Helpdesk 客服系统。 ([源代码](https://github.com/Kruptein/PlanarAlly)) `GPL-3.0` `Docker`
- [Request Tracker](https://www.bestpractical.com/rt/) - 企业级问题跟踪系统。 ([源代码](https://github.com/bestpractical/rt)) `GPL-2.0` `Perl`
- [Roundup Issue Tracker](https://www.roundup-tracker.org/) - 易用易装的问题跟踪系统，支持命令行、Web、REST、XML-RPC 和电子邮件接口。注重灵活性设计，不只是另一个缺陷跟踪器。 ([源代码](https://www.roundup-tracker.org/code.html)) `MIT/ZPL-2.0` `Python/Docker`
- [Rustrak](https://rustrak.github.io/rustrak/) - 兼容 Sentry SDK 的错误跟踪服务器，空闲时仅占用 32 MB 内存并使用 SQLite 存储。 ([源代码](https://github.com/rustrak/rustrak)) `GPL-3.0` `Rust/Docker`
- [Secrover](https://secrover.org) - 工单管理和 Helpdesk 客服系统。 ([源代码](https://github.com/Secrover/Secrover)) `GPL-3.0` `Docker`
- [Usertour](https://www.usertour.io/) - 用户引导平台，可轻松创建应用内产品演示、清单和问卷。 ([源代码](https://github.com/usertour/usertour/)) `AGPL-3.0` `Docker`
- [Zammad](https://zammad.org/) - 易于使用但功能强大的开源支持和工单系统。 ([源代码](https://github.com/zammad/zammad)) `AGPL-3.0` `Ruby/deb`


### 工时记录

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[时间追踪软件](https://en.wikipedia.org/wiki/Time-tracking_software)是一类允许用户记录在任务或项目上花费的时间的计算机软件。

- [ActivityWatch](https://activitywatch.net) - 自动跟踪你在设备上的时间使用情况。 ([源代码](https://github.com/ActivityWatch/activitywatch)) `MPL-2.0` `Python`
- [Beaver Habit Tracker](https://github.com/daya0576/beaverhabits) - 习惯跟踪应用，帮助您在短暂人生中保存珍贵时刻。 ([演示](https://beaverhabits.com/demo)) `BSD-3-Clause` `Docker`
- [Ever Gauzy](https://gauzy.co) - 开放的业务管理平台，适用于协作型、按需和共享经济（ERP/CRM/HRM/ATS/PM）。 ([演示](https://demo.gauzy.co), [源代码](https://github.com/ever-co/gauzy)) `AGPL-3.0` `Docker/Node.js`
- [Kimai](https://www.kimai.org/) - 追踪工作时间，并按需打印活动摘要报告。 ([演示](https://www.kimai.org/demo/), [源代码](https://github.com/kimai/kimai)) `AGPL-3.0` `PHP`
- [solidtime](https://www.solidtime.io) - 现代化的时间追踪应用程序，适用于自由职业者和机构。 ([源代码](https://github.com/solidtime-io/solidtime)) `AGPL-3.0` `Docker`
- [TimeTagger](https://timetagger.app) - 基于交互式时间轴和强大报告的开源时间跟踪工具。 ([演示](https://timetagger.app/app/demo), [源代码](https://github.com/almarklein/timetagger)) `GPL-3.0` `Python`
- [TimeTracker](https://timetracker.drytrix.com/) - 跨项目和客户跟踪时间，具备计时器、看板任务、CRM、费用跟踪、多币种发票（PDF、Peppol/ZugFerd 电子发票）、报表、OIDC/SSO 和 REST API。 ([源代码](https://github.com/drytrix/TimeTracker)) `GPL-3.0` `Docker`
- [Wakapi](https://wakapi.dev/) - 用于跟踪编码统计的工具，与WakaTime兼容。 ([源代码](https://github.com/muety/wakapi)) `GPL-3.0` `Go/Docker`
- [Ziit](https://ziit.app) - 代码时间追踪的瑞士军刀（WakaTime 替代品）。 ([源代码](https://github.com/0pandadev/ziit)) `AGPL-3.0` `Docker`


### 库存管理

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[库存管理软件](https://en.wikipedia.org/wiki/Inventory_management_software)。

_相关: [财务与预算管理](#财务与预算管理), [企业资源规划（ERP）](#企业资源规划（erp）)_

_另见: [awesome-sysadmin/IT资产管理](https://github.com/awesome-foss/awesome-sysadmin#it-asset-management)_

- [Cannery](https://cannery.app) - 枪支和弹药追踪应用。 ([源代码](https://gitlab.com/shibaobun/cannery)) `AGPL-3.0` `Docker`
- [CellarBoss](https://cellarboss.org) - 葡萄酒库存管理系统。 ([源代码](https://github.com/CellarBoss/cellarboss)) `GPL-3.0` `Docker/Node.js`
- [HomeBox (SysAdminsMedia)](https://homebox.software/) - 为家庭用户打造的库存和组织管理系统。 ([演示](https://demo.homebox.software/), [源代码](https://github.com/sysadminsmedia/homebox)) `AGPL-3.0` `Docker/Go`
- [Inventaire](https://inventaire.io/welcome) - 协作资源映射项目，目前仅专注于使用Wikidata和ISBN探索图书映射。 ([源代码](https://codeberg.org/inventaire/inventaire)) `AGPL-3.0` `Node.js`
- [Inventree](https://docs.inventree.org/en/latest/) - 提供直观零件管理和库存控制的库存管理系统。 ([演示](https://inventree.org/demo), [源代码](https://github.com/inventree/InvenTree)) `MIT` `Python`
- [Open QuarterMaster](https://openquartermaster.com/) - 强大的库存管理系统，设计上具有灵活性和可扩展性。 ([源代码](https://github.com/Epic-Breakfast-Productions/OpenQuarterMaster)) `GPL-3.0` `deb/Docker`
- [Part-DB](https://docs.part-db.de/) - 用于电子元器件的库存管理系统。 ([演示](https://demo.part-db.de/en/), [源代码](https://github.com/Part-DB/Part-DB-server)) `AGPL-3.0` `Docker/PHP/Node.js`
- [Spoolman](https://github.com/Donkie/Spoolman) - 管理和追踪你的 3D 打印机耗材线轴库存。 `MIT` `Docker/Python`


### 投票和活动

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

用于组织[投票](https://en.wikipedia.org/wiki/Opinion_poll)和[事件](https://en.wikipedia.org/wiki/Event)的软件。

_相关: [预约与日程管理](#预约与日程管理)_

- [AniBridge](https://http://anibridge.eliasbenb.dev) - 让动漫列表始终保持完美同步的智能方式。 ([源代码](https://github.com/anibridge/anibridge)) `GPL-3.0` `Python/Docker`
- [Bitpoll](https://github.com/fsinfuhh/Bitpoll) - 用于日期、时间或一般问题的投票调查。 ([演示](https://bitpoll.de/)) `GPL-3.0` `Docker/Python`
- [Bracket](https://docs.bracketapp.nl/) - 灵活的比赛系统可以建立比赛安排，添加队伍，安排比赛时间，跟踪比分，并将排名实时呈现给公众。 ([演示](https://www.bracketapp.nl/demo), [源代码](https://github.com/evroon/bracket)) `AGPL-3.0` `Docker/Node.js`
- [Christmas Community](https://github.com/Wingysam/Christmas-Community) - 创建一个简单的地方，让您的整个家庭用于查找人们想要的礼物，并避免重复赠送。 `AGPL-3.0` `Docker/Node.js`
- [Claper](https://claper.co/) - 为幻灯片添加问答、投票、测验、表单、实时字幕和互动反应（Slido、AhaSlides 和 Mentimeter 的替代品）。 ([源代码](https://github.com/ClaperCo/Claper)) `GPL-3.0` `Elixir/Docker`
- [ClearFlask](https://clearflask.com) - 用于管理反馈并优先处理公共路线图的社区反馈工具（替代Canny、UserVoice、Upvoty）。 ([演示](https://product.clearflask.com), [源代码](https://github.com/clearflask/clearflask)) `AGPL-3.0` `Docker`
- [docassemble](https://docassemble.org/) - 基于 Python、YAML 和 Markdown，用于引导性访谈和文档组装的系统。 ([演示](https://demo.docassemble.org/run/legal), [源代码](https://github.com/jhpyle/docassemble)) `MIT` `Docker/Python`
- [ESMira](https://esmira.kl.ac.at) - 运行纵向研究（ESM、AA、EMA），数据收集和与参与者的通信完全匿名。 ([演示](https://demo-esmira.kl.ac.at/#admin,username:demo,password:demodemodemo), [源代码](https://github.com/KL-Psychological-Methodology/ESMira)) `AGPL-3.0` `PHP`
- [EventSchedule](https://eventschedule.com/) - 分享活动、销售门票，把社区聚在一起。 ([源代码](https://github.com/eventschedule/eventschedule)) `AAL` `PHP/Docker`
- [Fider](https://fider.io) - 开放平台，用于收集和优先处理反馈（与UserVoice的替代方案）。 ([演示](https://demo.fider.io), [源代码](https://github.com/getfider/fider)) `MIT` `Docker`
- [Formbricks](https://formbricks.com) - 建立在全球最大开源调查堆栈上的体验管理套件。在客户旅程的每一步优雅地收集反馈，了解您的客户需求。 ([演示](https://app.formbricks.com), [源代码](https://github.com/formbricks/formbricks)) `AGPL-3.0` `Node.js/Docker`
- [Forms.md](https://forms.md) - Forms.md 是一个自托管的  应用。 ([源代码](https://github.com/formsmd/formsmd)) `MIT` `Docker`
- [Foundry Virtual Tabletop](https://foundryvtt.com/) - Foundry Virtual Tabletop 是一个自托管的  应用。 ([源代码](https://github.com/foundryvtt/foundryvtt)) `GPL-3.0` `Docker`
- [Framadate](https://framadate.org/abc/) - 在线服务，快速轻松地安排约会或做决定：创建投票，定义选择的日期或主题，将投票链接发送给您的朋友或同事，讨论并做出决定。 ([演示](https://framadate.org/aqg259dth55iuhwm), [源代码](https://framagit.org/framasoft/framadate?)) `CECILL-B` `PHP`
- [Gancio](https://gancio.org/) - 本地社区活动和日程分享。 ([演示](https://demo.gancio.org/), [源代码](https://framagit.org/les/gancio)) `AGPL-3.0` `Node.js`
- [gathio](https://docs.gath.io/) - 自毁、可分享、无需注册的事件页面。 ([演示](https://gath.io/), [源代码](https://github.com/lowercasename/gathio)) `GPL-3.0` `Node.js/Docker`
- [HeyForm](https://heyform.net) - 表单构建器，允许任何人创建引人入胜的对话式表单，用于调查、问卷、测验和投票。 ([源代码](https://github.com/heyform/heyform)) `AGPL-3.0` `Docker`
- [hitobito](https://hitobito.com) - 管理复杂的群组层级、成员、活动等功能。 ([演示](https://demo.hitobito.com/en/users/sign_in), [源代码](https://github.com/hitobito/hitobito)) `AGPL-3.0` `Ruby`
- [Investbrain](https://investbra.in) - Investbrain 是一个自托管的  应用。 ([源代码](https://github.com/investbrainapp/investbrain)) `GPL-3.0` `Docker`
- [Kitsu](https://kitsu.cg-wire.com) - 协作 Platform for Animation and VFX Productions。 ([源代码](https://github.com/cgwire/kitsu)) `GPL-3.0` `Python`
- [LimeSurvey](https://www.limesurvey.org) - 功能丰富的 Web 问卷调查软件，支持复杂的调查逻辑。 ([演示](https://demo.limesurvey.org), [源代码](https://github.com/LimeSurvey/LimeSurvey)) `GPL-2.0` `PHP`
- [Lunar](https://lunarphp.com) - Lunar 是一个自托管的  应用。 ([源代码](https://github.com/lunarphp/lunar)) `GPL-3.0` `Docker`
- [Meetable](https://events.indieweb.org) - 极简活动聚合器。 ([源代码](https://github.com/aaronpk/Meetable)) `MIT` `PHP`
- [Mobilizon](https://mobilizon.org) - 联邦化工具，帮助你发现、创建和组织活动与群组。 ([源代码](https://framagit.org/framasoft/mobilizon/)) `AGPL-3.0` `Elixir/Docker`
- [Obico](https://obico.io) - Obico 是一个自托管的  应用。 ([源代码](https://github.com/TheSpaghettiDetective/obico-server)) `GPL-3.0` `Docker`
- [Octelium](https://octelium.com/docs) - Octelium 是一个自托管的  应用。 ([源代码](https://github.com/octelium/octelium)) `GPL-3.0` `Docker`
- [Ohmyform](https://github.com/ohmyform/ohmyform) - Ohmyform 是一个自托管的  应用。 `MIT` `Docker`
- [OpnForm](https://opnform.com) - 美观的开源表单构建器。 ([演示](https://opnform.com/forms/create/guest), [源代码](https://github.com/OpnForm/OpnForm)) `AGPL-3.0` `PHP/Node.js/Docker`
- [Pollinations](https://github.com/pollinations/pollinations) - Pollinations 是一个自托管的  应用。 `MIT` `Docker`
- [Revel](https://www.letsrevel.io) `⚠` - 面向社区的活动管理与票务平台。 ([演示](https://demo.letsrevel.io), [源代码](https://github.com/letsrevel/revel-backend), [客户端](https://github.com/letsrevel)) `MIT` `Python/Docker`
- [Sharkord](https://sharkord.com) - Sharkord 是一个自托管的  应用。 ([源代码](https://github.com/Sharkord/sharkord)) `GPL-3.0` `Docker`
- [SurveyJS](https://surveyjs.io/form-library) - SurveyJS 是一个自托管的  应用。 ([源代码](https://github.com/surveyjs/survey-library)) `GPL-3.0` `Docker`
- [Surveyking](https://github.com/javahuang/SurveyKing) - Surveyking 是一个自托管的  应用。 `MIT` `Docker`
- [TasmoAdmin](https://github.com/TasmoAdmin/TasmoAdmin) - TasmoAdmin 是一个自托管的  应用。 `GPL-3.0` `Docker`
- [Timeful](https://timeful.app) - Timeful 是一个自托管的  应用。 ([源代码](https://github.com/schej-it/timeful.app)) `GPL-3.0` `Docker`
- [Tymeslot](https://tymeslot.app) - Tymeslot 是一个自托管的  应用。 ([源代码](https://github.com/Tymeslot/tymeslot)) `GPL-3.0` `Docker`
- [Wapy.dev](https://www.wapy.dev) - Wapy.dev 是一个自托管的  应用。 ([源代码](https://github.com/meceware/wapy.dev)) `GPL-3.0` `Docker`


### 持续集成和持续部署

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[持续集成](https://en.wikipedia.org/wiki/Continuous_integration)/[持续部署](https://en.wikipedia.org/wiki/Continuous_deployment) 软件。

- [Airbyte](https://airbyte.com) - 开源数据集成平台（ELT）。支持 300+ 连接器，可编排数据同步到数据仓库和数据湖。 ([源代码](https://github.com/airbytehq/airbyte)) `MIT` `Python/Docker`
- [Arcane](https://getarcane.app) - 应用部署和基础设施管理平台。 ([源代码](https://github.com/getarcaneapp/arcane)) `GPL-3.0` `Docker`
- [ArgoCD](https://argo-cd.readthedocs.io/en/stable/) - 面向 Kubernetes 的声明式 GitOps 持续交付工具。 ([源代码](https://github.com/argoproj/argo-cd)) `Apache-2.0` `Go`
- [Buildbot](https://buildbot.net/) - 基于 Python 的持续集成工具包。 ([源代码](https://github.com/buildbot/buildbot)) `GPL-2.0` `Python`
- [CDS](https://ovh.github.io/cds/) - 企业级持续交付与 DevOps 自动化开源平台。 ([源代码](https://github.com/ovh/cds)) `BSD-3-Clause` `Go`
- [Concourse](https://concourse-ci.org/) - 以流水线为一等公民、每一步都容器化的 CI 工具。 ([演示](https://ci.concourse-ci.org/), [源代码](https://github.com/concourse/concourse)) `Apache-2.0` `Go`
- [drone](https://drone.io/) - 基于 Docker、用 Go 编写的持续交付平台。 ([源代码](https://github.com/drone/drone)) `Apache-2.0` `Go`
- [GitLab CI](https://about.gitlab.com/solutions/continuous-integration/) - GitLab 内置的全功能 CI/CD 解决方案。 ([源代码](https://gitlab.com/gitlab-org/gitlab-foss)) `MIT` `Ruby`
- [GoCD](https://www.go.cd/) - 持续交付服务器。 ([源代码](https://github.com/gocd/gocd)) `Apache-2.0` `Java/Ruby`
- [Jenkins](https://jenkins-ci.org/) - 持续集成服务器。 ([源代码](https://github.com/jenkinsci/jenkins/)) `MIT` `Java`
- [Komodo](https://komo.do) - 多服务器构建和部署管理平台。 ([源代码](https://github.com/moghtech/komodo)) `GPL-3.0` `Docker`
- [Laminar](https://laminar.ohwg.net) - 快速、轻量、简单且灵活的持续集成。 ([源代码](https://github.com/ohwgiles/laminar)) `GPL-3.0` `C++`
- [PHP Censor](https://github.com/php-censor/php-censor) - 面向 PHP 项目的自托管持续集成服务器。 `BSD-2-Clause` `PHP`
- [Strider](https://strider-cd.github.io/) - 开源持续部署/持续集成平台。 ([源代码](https://github.com/Strider-CD/strider)) `MIT` `Node.js`
- [Terrateam](https://terrateam.io) - 针对 Terraform 和 OpenTofu 工作流的 GitOps 优先自动化平台，支持自托管运行器。 ([源代码](https://github.com/terrateamio/terrateam)) `MPL-2.0` `OCaml/Docker`
- [werf](https://werf.io/) - 用于构建 Docker 镜像并通过 GitOps 部署到 Kubernetes 的开源 CI/CD 工具。 ([源代码](https://github.com/werf/werf)) `Apache-2.0` `Go`
- [Woodpecker](https://woodpecker-ci.org/) - Drone 的社区分支，使用 Docker 容器。 ([源代码](https://github.com/woodpecker-ci/woodpecker)) `Apache-2.0` `Go`


### 指标采集

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

指标采集和展示软件。

- [Beats](https://www.elastic.co/beats/) - 单一用途的数据收集器，将数据从数百或数千台机器发送到 Logstash 或 Elasticsearch。 ([源代码](https://github.com/elastic/beats)) `Apache-2.0` `Go`
- [Collectd](https://collectd.org/) - 系统统计信息收集守护进程。 ([源代码](https://github.com/collectd/collectd)) `MIT` `C`
- [Diamond](https://github.com/python-diamond/Diamond) - 收集系统指标并发布到 Graphite（及其他）的守护进程。 `MIT` `Python`
- [Grafana](https://grafana.com/) - Graphite 和 InfluxDB 的仪表盘与图形编辑器。 ([源代码](https://github.com/grafana/grafana)) `AGPL-3.0` `Go`
- [Graphite](https://graphite.readthedocs.org/en/latest/) - 可扩展的图形服务器。 ([源代码](https://github.com/graphite-project/graphite-web)) `Apache-2.0` `Python`
- [RRDtool](https://oss.oetiker.ch/rrdtool/) - 行业标准、高性能的时间序列数据记录与绘图系统。 ([源代码](https://github.com/oetiker/rrdtool-1.x)) `GPL-2.0` `C`
- [Statsd](https://github.com/statsd/statsd) - 监听计数器、定时器等统计信息的守护进程，通过 UDP 或 TCP 接收并聚合后发送到后端服务。 `MIT` `Node.js`
- [tcollector](http://opentsdb.net/docs/build/html/user_guide/utilities/tcollector.html) - 从本地采集器收集数据并推送到 OpenTSDB。 ([源代码](https://github.com/OpenTSDB/tcollector/)) `LGPL-3.0/GPL-3.0` `Python`
- [Telegraf](https://github.com/influxdata/telegraf) - 插件驱动的服务器代理，用于采集、处理、聚合和写入指标。 `MIT` `Go`
- [VictoriaMetrics](https://victoriametrics.com/) - 快速、经济高效的时序数据库和监控解决方案，可直接替换 Prometheus，支持 PromQL/MetricsQL。 ([源代码](https://github.com/VictoriaMetrics/VictoriaMetrics)) `Apache-2.0` `Go`


### 控制面板

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

Web 托管与服务器或服务控制面板。

- [1Panel](https://1panel.pro) - 现代化 Linux 服务器管理面板，支持一键部署应用。 ([源代码](https://github.com/1Panel-dev/1Panel)) `GPL-3.0` `Docker`
- [Ajenti](https://ajenti.org/) - Linux 和 BSD 的控制面板。 ([源代码](https://github.com/ajenti/ajenti)) `MIT` `Python/Shell`
- [Cockpit Project](https://cockpit-project.org/) - 服务器的 Web 图形界面。 ([源代码](https://github.com/cockpit-project/cockpit)) `LGPL-2.1` `C`
- [Froxlor](https://froxlor.org/) - 轻量级服务器管理软件，支持 Nginx 和 PHP-FPM。 ([源代码](https://github.com/Froxlor/Froxlor/)) `GPL-2.0` `PHP`
- [HestiaCP](https://hestiacp.com/) - Web 服务器控制面板（VestaCP 分支）。 ([演示](https://demo.hestiacp.com:8083/login/), [源代码](https://github.com/hestiacp/hestiacp)) `GPL-3.0` `PHP/Shell/Other`
- [ISPConfig](https://www.ispconfig.org) - 通过浏览器直接管理 Linux 服务器。 ([源代码](https://git.ispconfig.org/ispconfig/ispconfig3)) `BSD-3-Clause` `PHP`
- [OpenPanel](https://openpanel.com) - 服务器管理和运维控制面板。 ([源代码](https://github.com/stefanpejcic/OpenPanel)) `GPL-3.0` `Docker`
- [Sentora](https://github.com/sentora/sentora-core) - Linux、BSD 的开源 Web 托管控制面板（ZPanel 分支）。 `GPL-3.0` `PHP`
- [Virtualmin](https://www.virtualmin.com/) - Linux 和 BSD 系统的强大灵活的 Web 托管控制面板。 ([源代码](https://github.com/virtualmin)) `GPL-3.0` `Shell/Perl/Other`
- [Webmin](https://www.webmin.com/) - Unix 系统管理的 Web 界面。 ([源代码](https://github.com/webmin/webmin)) `BSD-3-Clause` `Perl`


### 搜索引擎

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[搜索引擎](https://en.wikipedia.org/wiki/Search_engine_(computing))是设计用于帮助找到存储在计算机系统上的信息的[信息检索系统](https://en.wikipedia.org/wiki/Information_retrieval)。这包括[网络搜索引擎](https://en.wikipedia.org/wiki/Web_search_engine)。

- [Aleph](https://aleph.occrp.org/) - 用于索引大量文档（PDF、Word、HTML）和结构化数据（CSV、XLS、SQL）以便轻松浏览和搜索的工具。它主要为调查报道而构建。 ([演示](https://aleph.occrp.org/), [源代码](https://github.com/alephdata/aleph)) `MIT` `Docker/K8S`
- [Amgix](https://amgix.io) - 为灵活部署和真实复杂数据打造的混合搜索引擎。 ([演示](https://findgovdata.org), [源代码](https://github.com/amgix/amgix-server), [客户端](https://github.com/orgs/amgix/repositories)) `AGPL-3.0` `Docker/K8S`
- [Apache Solr](https://lucene.apache.org/solr/) - 企业搜索平台，具备全文搜索、命中高亮显示、分面搜索、实时索引、动态聚类和处理丰富文档（如Word、PDF等）的功能。 ([源代码](https://github.com/apache/solr)) `Apache-2.0` `Java/Docker/K8S`
- [Deep Research](https://github.com/dzhng/deep-research) - 全文搜索引擎和索引管理服务。 `MIT` `Docker`
- [degoog](https://github.com/degoog-org/degoog) - 全文搜索引擎和索引管理服务。 `GPL-3.0` `Docker`
- [Diskover](https://diskoverdata.com) - 全文搜索引擎和索引管理服务。 ([源代码](https://github.com/diskoverdata/diskover-community)) `GPL-3.0` `Docker`
- [Edit Mind](https://github.com/IliasHad/edit-mind) - Edit Mind 是一个自托管的  应用。 `GPL-3.0` `Docker`
- [Fess](https://fess.codelibs.org/) - 强大且易于部署的企业级搜索服务器。 ([演示](https://search.n2sm.co.jp/), [源代码](https://github.com/codelibs/fess)) `Apache-2.0` `Java/Docker`
- [Manticore Search](https://github.com/manticoresoftware/manticoresearch/) - 全文搜索和数据分析，对于小、中、大数据具有快速的响应时间（替代Elasticsearch）。 `GPL-3.0` `Docker/deb/C++/K8S`
- [MeiliSearch](https://www.meilisearch.com) - 极其相关、即时且容错的全文搜索API。 ([源代码](https://github.com/meilisearch/MeiliSearch)) `MIT` `Rust/Docker/deb`
- [Meme Search](https://github.com/neonwatty/meme-search) - AI 驱动的表情包搜索引擎。使用视觉语言模型自动提取图像描述，再用向量嵌入进行索引，支持语义搜索和关键词搜索。 ([源代码](https://github.com/meme-search/meme-search)) `Apache-2.0` `Docker`
- [Nogon](https://nogon.eu/) - 个人 Web 搜索引擎，可自动索引访问过的网站。支持离线本地结果预览、本地文件、多用户处理和可选的语义搜索。 ([演示](https://demo.nogon.eu/), [源代码](https://github.com/asciimoo/nogon)) `AGPL-3.0` `Go/Docker`
- [OpenSearch](https://opensearch.org) - 分布式 RESTful 搜索引擎。 ([源代码](https://github.com/opensearch-project/OpenSearch)) `Apache-2.0` `Java/Docker/K8S/deb`
- [Quickwit](https://quickwit.io) - 云原生日志和追踪搜索引擎，兼容 Elasticsearch API 和 Jaeger/OTEL 协议。 ([源代码](https://github.com/quickwit-oss/quickwit)) `Apache-2.0` `Rust/Docker`
- [Search Plugins](https://github.com/qbittorrent/search-plugins) - 全文搜索引擎和索引管理服务。 `MIT` `Docker`
- [Search4all](https://github.com/fatwang2/search4all) - 全文搜索引擎和索引管理服务。 `MIT` `Docker`
- [Searx](https://github.com/searx/searx) - 全文搜索引擎和索引管理服务。 `MIT` `Docker`
- [SearXNG](https://docs.searxng.org/) `⚠` - 互联网元搜索引擎，汇总来自各种搜索服务和数据库的结果（Searx 的分支）。 ([源代码](https://github.com/searxng/searxng/)) `AGPL-3.0` `Python/Docker`
- [Shelfmark](https://github.com/calibrain/shelfmark) - Shelfmark 是一个自托管的  应用。 `GPL-3.0` `Docker`
- [Sosse](https://sosse.readthedocs.io/en/stable/) - 基于 Selenium 的搜索引擎与爬虫，支持离线归档。 ([源代码](https://gitlab.com/biolds1/sosse)) `AGPL-3.0` `Python/Docker`
- [Typesense](https://typesense.org) - 高速、容错的开源搜索引擎，专为开发者的愉悦和易用性而优化。 ([源代码](https://github.com/typesense/typesense)) `GPL-3.0` `C++/Docker/K8S/deb`
- [Websurfx](https://github.com/neon-mmd/websurfx) `⚠` - 在保护隐私和安全的前提下，汇总其他搜索引擎的结果（元搜索引擎），无广告。它速度极快，提供高度可定制性（SearX的替代品）。 `AGPL-3.0` `Rust/Docker`
- [Whoogle](https://pypi.org/project/whoogle-search/) - 注重隐私的元搜索引擎，无追踪和广告。 ([源代码](https://github.com/benbusby/whoogle-search)) `GPL-3.0` `Docker`
- [Yacy](https://yacy.net/en/index.html) - 基于对等、去中心化的搜索引擎服务器。 ([源代码](https://github.com/yacy/yacy_search_server)) `GPL-2.0` `Java/Docker/K8S`
- [Yuindex](https://github.com/liyupi/yuindex) - 全文搜索引擎和索引管理服务。 `MIT` `Docker`


### 故障排查

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

故障排查工具。

- [grml](https://grml.org) - 含强大 CLI 工具的可启动 Debian Live CD。 ([源代码](https://github.com/grml/)) `GPL-3.0` `Shell`
- [mitmproxy](https://mitmproxy.org/) - 用于拦截、查看和修改网络流量的 Python 工具，排查网络问题非常有用。 ([源代码](https://github.com/mitmproxy/mitmproxy)) `MIT` `Python`
- [mtr](https://www.bitwizard.nl/mtr/) - 集合 traceroute 和 ping 的网络工具。 ([源代码](https://github.com/traviscross/mtr)) `GPL-2.0` `C`
- [Sysdig](https://www.sysdig.com/) - 捕获 Linux 实例的系统状态和活动，并进行保存、过滤和分析。 ([源代码](https://github.com/draios/sysdig)) `Apache-2.0` `Docker/Lua/C`
- [Wireshark](https://www.wireshark.org/) - 世界领先的网络协议分析器。 ([源代码](https://gitlab.com/wireshark/wireshark)) `GPL-2.0` `C`


### 数据库管理

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[数据库](https://en.wikipedia.org/wiki/Database)管理的Web界面。包括用于数据库分析和可视化的工具。

_相关: [分析](#分析), [自动化](#自动化)_

_另见: [dbdb.io - 数据库之数据库](https://dbdb.io/)_

- [Adminer](https://www.adminer.org/) - 在单个 PHP 文件中进行数据库管理。支持 MySQL、MariaDB、PostgreSQL、SQLite、MS SQL、Oracle、Elasticsearch、MongoDB 等。 ([源代码](https://github.com/vrana/adminer)) `Apache-2.0/GPL-2.0` `PHP`
- [App](https://github.com/WebDB-App/app) - 数据库管理和 Web 管理界面。 `MIT` `Docker`
- [Azimutt](https://azimutt.app) - 面向真实世界数据库（庞大且混乱）的可视化数据库探索工具。可以探索数据库模式以及数据，记录它们，扩展它们，甚至进行分析和指导。 ([演示](https://azimutt.app/gallery/gospeak), [源代码](https://github.com/azimuttapp/azimutt)) `MIT` `Elixir/Node.js/Docker`
- [Baserow](https://baserow.io/) - 在没有技术经验的情况下创建自己的数据库（与Airtable类似的替代品）。 ([源代码](https://gitlab.com/baserow/baserow)) `MIT` `Docker`
- [Bytebase](https://www.bytebase.com/) - 为 DevOps 团队提供安全的数据库模式更改和版本控制，支持 MySQL、PostgreSQL、TiDB、ClickHouse 和 Snowflake。 ([源代码](https://github.com/bytebase/bytebase)) `MIT` `Docker/K8S/Go`
- [Chartbrew](https://chartbrew.com) - 直接连接数据库和 API，并使用数据创建精美图表。 ([演示](https://app.chartbrew.com/live-demo), [源代码](https://github.com/chartbrew/chartbrew)) `MIT` `Node.js/Docker`
- [ChartDB](https://chartdb.io/) - 一个数据库图表编辑器，只需一条查询语句即可可视化和设计你的数据库。 ([演示](https://app.chartdb.io), [源代码](https://github.com/chartdb/chartdb)) `AGPL-3.0` `Node.js/Docker`
- [ClickHouse](https://clickhouse.com) - 开源实时分析型列式数据库管理系统。支持 SQL 查询、高压缩率和 PB 级数据分析。 ([源代码](https://github.com/ClickHouse/ClickHouse)) `Apache-2.0` `C++/Docker`
- [CloudBeaver](https://dbeaver.com/) - 管理数据库，支持 PostgreSQL、MySQL、SQLite 等。DBeaver 的 Web/托管版本。 ([源代码](https://github.com/dbeaver/cloudbeaver)) `Apache-2.0` `Docker`
- [d9](https://d9.webcapsule.io) - 通过直观管理界面将 SQL 数据库转为安全 API 的数据平台和无头 CMS（Directus 的分支）。 ([源代码](https://github.com/LaWebcapsule/d9)) `GPL-3.0` `Node.js`
- [Databunker](https://databunker.org/) - 网络化、自托管、符合 GDPR 标准的安全数据库，用于存储个人数据或 PII。 ([源代码](https://github.com/securitybunker/databunker)) `MIT` `Docker`
- [datannur](https://datannur.com) - 用于记录和探索结构化数据文件与数据库的轻量级数据目录。 ([演示](https://dev.datannur.com/), [源代码](https://github.com/datannur/datannur)) `MIT` `Python`
- [Datasette](https://datasette.io/) - 通过简单的导入导出和数据库管理，探索和发布数据。 ([源代码](https://github.com/simonw/datasette)) `Apache-2.0` `Python/Docker`
- [Dbackup](https://github.com/Skyfay/DBackup) - 数据库管理和 Web 管理界面。 `MIT` `Docker`
- [DbGate](https://www.dbgate.io) - 现代化数据库管理工具，支持 SQLite、MySQL、PostgreSQL 等。 ([源代码](https://github.com/dbgate/dbgate)) `GPL-3.0` `Docker`
- [Dbx](https://github.com/t8y2/dbx) - 数据库管理和 Web 管理界面。 `MIT` `Docker`
- [drawDB](https://www.drawdb.app) - 基于浏览器的可视化和 DBML 数据库图编辑器及 SQL 生成器，支持 MySQL、PostgreSQL、SQLite、MariaDB、MSSQL 和 Oracle。 ([演示](https://www.drawdb.app/editor), [源代码](https://github.com/drawdb-io/drawdb)) `AGPL-3.0` `Node.js/Docker`
- [Evidence](https://evidence.dev) - 基于代码的BI工具。使用SQL和Markdown编写报告，并以网站形式呈现。 ([源代码](https://github.com/evidence-dev/evidence)) `MIT` `Node.js`
- [Hoarder App](https://github.com/MohamedBassem/hoarder-app) - 数据库管理和 Web 管理界面。 `MIT` `Docker`
- [InfluxDB](https://influxdata.com) - 高性能时序数据库，专为指标、事件和实时分析场景设计。 ([源代码](https://github.com/influxdata/influxdb)) `GPL-3.0` `Docker`
- [LibreDB Studio](https://libredb.org) - 基于浏览器的 SQL IDE，支持 PostgreSQL、MySQL、Oracle、SQL Server、MongoDB、Redis、ClickHouse、DuckDB 等，具备 SSO、审计跟踪、ER 图和可选的自带模型密钥 AI 辅助（DataGrip、DBeaver、CloudBeaver 的替代品）。 ([源代码](https://github.com/libredb/libredb-studio)) `MIT` `Docker/K8S`
- [Limbas](https://www.limbas.com/en/) - 用于创建数据库驱动业务应用的数据库框架。作为图形化数据库前端，支持高效处理数据存量并灵活开发便捷的数据库应用。 ([源代码](https://github.com/limbas/limbas)) `GPL-2.0` `PHP`
- [MariaDB](https://mariadb.org) - MySQL 的社区分支关系型数据库，保持开源自由，广泛兼容并持续优化性能。 ([源代码](https://github.com/MariaDB/server)) `GPL-2.0` `Docker`
- [Mathesar](https://mathesar.org/) - 直观的协作数据管理界面，适合各技术水平的用户使用。基于 Postgres 构建，可连接现有数据库或新建数据库。 ([源代码](https://github.com/mathesar-foundation/mathesar)) `GPL-3.0` `Docker/Python`
- [NeoDB](https://neodb.net) - 数据库管理和查询工具。 网站统计和数据分析平台。 ([源代码](https://github.com/neodb-social/neodb)) `GPL-3.0` `Docker`
- [Nimtable](https://github.com/nimtable/nimtable) - 数据库管理和 Web 管理界面。 `Apache-2.0` `Docker`
- [OrcaQ](https://orca-q.com) - 现代数据库客户端和 IDE，可管理、查询和探索多种数据库，内置 AI 助手。 ([源代码](https://github.com/cin12211/orca-q)) `MIT` `Node.js/deb/Docker`
- [PG Back Web](https://github.com/eduardolat/pgbackweb) - 数据备份和恢复工具。 数据库管理和查询工具。 `Apache-2.0` `Docker`
- [pgAdmin](https://www.pgadmin.org) - 数据库管理和查询工具。 ([源代码](https://github.com/pgadmin-org/pgadmin4)) `GPL-3.0` `Docker`
- [pgweb](https://sosedoff.github.io/pgweb) - 基于 Web 的 PostgreSQL 数据库浏览器和管理界面。 ([源代码](https://github.com/sosedoff/pgweb)) `GPL-3.0` `Docker`
- [phpMyAdmin](https://www.phpmyadmin.net/) - 通过 Web 界面管理 MySQL 和 MariaDB 数据库的经典工具。 ([源代码](https://github.com/phpmyadmin/phpmyadmin)) `GPL-3.0` `Docker`
- [PostgreSQL](https://www.postgresql.org) - 先进的开源关系型数据库管理系统，支持 ACID 事务、扩展插件和丰富的数据类型。 ([源代码](https://github.com/postgres/postgres)) `PostgreSQL` `Docker`
- [Redis Commander](https://http://joeferner.github.io/redis-commander/) - 数据库管理和 Web 管理界面。 ([源代码](https://github.com/joeferner/redis-commander)) `Apache-2.0` `Docker`
- [Redis](https://redis.io) - 开源内存数据结构存储系统，用作数据库、缓存和消息代理，支持多种数据结构。 ([源代码](https://github.com/redis/redis)) `BSD-3-Clause` `Docker`
- [Redisinsight](https://github.com/RedisInsight/RedisInsight) - 数据库管理和 Web 管理界面。 `MIT` `Docker`
- [Sqlite Web](https://github.com/coleifer/sqlite-web) - 数据库管理和 Web 管理界面。 `MIT` `Docker`
- [Sqliteviz](https://github.com/lana-k/sqliteviz) - 数据库管理和 Web 管理界面。 `MIT` `Docker`
- [StackRender](https://stackrender.io/) - 数据库模式设计与 SQL 迁移生成器，支持 PostgreSQL、MySQL、MariaDB、SQLite、SQL Server 和 Oracle。 ([演示](https://app.stackrender.io/), [源代码](https://github.com/stackrender/stackrender)) `AGPL-3.0` `Node.js/Docker`
- [Supabase](https://supabase.com) - 开源 Firebase 替代品。提供 Postgres 数据库、认证、实时订阅、存储和 Edge Functions。 ([源代码](https://github.com/supabase/supabase)) `Apache-2.0` `TypeScript/Docker`
- [Teable](https://teable.ai) - 基于 PostgreSQL 的无代码数据库电子表格。 ([源代码](https://github.com/teableio/teable)) `GPL-3.0` `Docker`
- [Undb](https://github.com/undb-xyz/undb) - 数据库管理和 Web 管理界面。 `MIT` `Docker`
- [Valkey](https://valkey.io) - 开源内存键值数据库，兼容 Redis 协议。 ([源代码](https://github.com/valkey-io/valkey)) `GPL-3.0` `Docker`
- [WhoDB](https://whodb.com) - 支持多种数据库的统一 Web 管理界面。 ([源代码](https://github.com/clidey/whodb)) `GPL-3.0` `Docker`


### 文件传输 - 分布式文件系统

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

网络分布式文件系统。

**请访问 [awesome-sysadmin/分布式文件系统](https://github.com/awesome-foss/awesome-sysadmin#distributed-filesystems)**



### 文件传输 - 单击和拖放上传

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

用于分享一次性/短期/临时文件的简化文件服务器，提供单击或[拖放](https://en.wikipedia.org/wiki/Drag_and_drop)上传功能。

- [015](https://send.fudaoyuan.icu) - 一个临时文件分享平台。致力于提供一次性、临时文件和文本上传、处理和共享服务。 ([源代码](https://github.com/keven1024/015)) `AGPL-3.0` `Docker`
- [Chibisafe](https://chibisafe.app) - 文件上传服务，旨在易于使用和设置。它接受文件、照片、文档，任何您想要上传的内容，并为您生成可共享的链接，供您发送给他人使用。 ([源代码](https://github.com/chibisafe/chibisafe)) `MIT` `Docker/Node.js`
- [Digirecord](https://ladigitale.dev/digirecord/) - 录制并分享音频文件（文档为法语）。 ([源代码](https://codeberg.org/ladigitale/digirecord)) `AGPL-3.0` `Node.js/PHP`
- [Dufs](https://github.com/sigoden/dufs) - 静态文件服务器，支持上传、搜索和访问控制。 `GPL-3.0` `Docker`
- [elixire](https://gitlab.com/elixire/elixire) - 简单而先进的截图上传和链接缩短服务。 ([客户端](https://gitlab.com/elixire/elixiremanager)) `AGPL-3.0` `Python`
- [Files Sharing](https://github.com/axeloz/filesharing) - 基于唯一且临时链接的文件共享应用程序。 `GPL-3.0` `PHP/Docker`
- [Flare](https://github.com/FlintSH/Flare) - 一款非臃肿、现代且高度可配置的文件/截图存储服务器，支持 ShareX、Flameshot 和 Spectacle。提供 OCR 搜索等功能。 `MIT` `Docker/Node.js`
- [Gokapi](https://github.com/Forceu/gokapi) - 用于共享文件的轻量级服务器，文件在设定的下载次数或天数后过期。类似于已停用的Firefox Send，区别在于只允许管理员上传文件。 `GPL-3.0` `Go/Docker`
- [goploader](https://depado.github.io/goploader/) - 轻松的文件分享，支持服务器端加密，兼容 curl/httpie/wget。 ([源代码](https://github.com/Depado/goploader)) `MIT` `Go`
- [GoSƐ](https://codeberg.org/stv0g/gose) - 现代化的文件上传工具，专注于可扩展性和简洁性。仅依赖于 S3 存储后端，因此可以横向扩展，无需额外的数据库或缓存。 `Apache-2.0` `Go/Docker`
- [Jirafeau](https://gitlab.com/jirafeau/Jirafeau) - 一键文件共享项目。选择文件，上传，然后分享链接。就是这么简单。 `AGPL-3.0` `PHP/Docker`
- [OnionShare](https://github.com/onionshare/onionshare) - 安全匿名地共享任意大小的文件。 `GPL-3.0` `Python/deb`
- [PicoShare](https://codefloe.com/mtlynch/picoshare) - 极简、易于自行托管的图片及其他文件分享服务。 ([客户端](https://codefloe.com/mtlynch/picoshare#third-party-clients)) `AGPL-3.0` `Go/Docker`
- [PictShare](https://www.pictshare.net/) - 多语言图片托管服务，提供简洁的图片缩放与上传 API。 ([源代码](https://github.com/HaschekSolutions/pictshare)) `Apache-2.0` `PHP/Docker`
- [Pingvin Share X](https://github.com/smp46/pingvin-share-x) - 文件分享平台，支持登录、反向分享、分享有效期、S3 存储桶、高级认证和 ClamAV 安全扫描（Pingvin Share 的分支）。 `BSD-2-Clause` `Docker/Node.js`
- [Plik](https://github.com/root-gg/plik) - 可扩展且易用的临时文件上传系统。 ([演示](https://plik.root.gg/)) `MIT` `Go/Docker`
- [ProjectSend](https://www.projectsend.org/) - 上传文件并将其分配给您创建的特定客户端。向您的客户授予对这些文件的访问权限。 ([源代码](https://github.com/projectsend/projectsend)) `GPL-2.0` `PHP`
- [PsiTransfer](https://github.com/psi-4ward/psitransfer) - 简洁的文件共享方案，支持可靠的上传/下载断点续传与密码保护。 `BSD-2-Clause` `Node.js`
- [QuickShare](https://ihexxa.github.io/quickshare.site/) - 在不同设备间实现快速简便的文件共享。 ([源代码](https://github.com/ihexxa/quickshare)) `LGPL-3.0` `Docker/Go`
- [Safebucket](https://docs.safebucket.io/) - 可插拔基础设施的文件分享平台，上传和下载直接在客户端与 S3 兼容存储之间进行。 ([源代码](https://github.com/safebucket/safebucket)) `Apache-2.0` `Go/Docker`
- [sE2EEnd](https://github.com/sE2EEnd/sE2EEnd) - 端对端加密文件分享工具，支持密码保护、下载次数限制和自动过期，集成 Keycloak 进行身份认证。 `AGPL-3.0` `Docker`
- [Sharry](https://github.com/eikek/sharry) - 在经过身份验证和匿名用户之间轻松共享文件（双向共享），支持可恢复的上传和下载。 `GPL-3.0` `Scala/Java/deb/Docker`
- [Shifter](https://github.com/TobySuch/Shifter) - 简单的文件共享 Web 应用。 `MIT` `Docker`
- [Slink](https://docs.slinkapp.io/) - 一个旨在让用户完全掌控其媒体分享体验的图片分享平台。 ([源代码](https://github.com/andrii-kryvoviaz/slink)) `AGPL-3.0` `Docker`
- [snowshare](https://github.com/TuroYT/snowshare) - 文件和链接分享平台，支持 URL 缩短、代码片段分享和文件上传，具备可自定义的过期时间、隐私设置和二维码。 ([演示](https://s.romain-pinsolle.fr)) `CC0-1.0` `Node.js/Docker`
- [transfer.sh](https://github.com/dutchcoders/transfer.sh) - 通过命令行轻松共享文件。 `MIT` `Go`
- [Uguu](https://github.com/nokonoko/uguu) - 存储文件并在一定时间后删除。 `MIT` `PHP`
- [VERT](https://vert.sh) - 基于设备的文件格式转换工具。 ([源代码](https://github.com/VERT-sh/VERT)) `GPL-3.0` `Docker`
- [XBackBone](https://xbackbone.app/) - 简单、快速、轻量级的文件管理器，集成 ShareX 等即时分享工具。 ([源代码](https://github.com/SergiX44/XBackBone)) `AGPL-3.0` `PHP/Docker`
- [Zipline](https://github.com/diced/zipline) - 一个轻量级、快速且可靠的文件分享服务器，通常与ShareX一起使用，提供基于React的Web界面和快速的API。 `MIT` `Docker/Node.js`


### 文件传输 - 基于 Web 的文件管理器

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

基于 Web 的[文件管理器](https://en.wikipedia.org/wiki/File_manager)。

_相关: [协同办公](#协同办公)_

- [Apaxy](https://oupala.github.io/apaxy/) - 一款旨在提升浏览 Web 目录体验的主题，使用 mod_autoindex Apache 模块和一些 CSS 来覆盖目录列表的默认样式。 ([源代码](https://github.com/oupala/apaxy)) `GPL-3.0` `JavaScript`
- [ClyoCloud](https://clyo.cloud/) - 注重隐私、效率与美观的个人云存储和媒体管理应用。 ([源代码](https://code.weexnes.dev/ClyoCloud)) `AGPL-3.0` `Node.js`
- [copyparty](https://github.com/9001/copyparty) - 便携式文件服务器，支持加速可恢复上传、重复数据删除、WebDAV、FTP、zeroconf、媒体索引、视频缩略图、音频转码和只写文件夹，全部打包在一个文件中，无需强制性依赖。 ([演示](https://a.ocv.me/pub/demo/)) `MIT` `Python`
- [Directory Lister](https://www.directorylister.com/) - 简单的基于PHP的目录列表器，列出一个目录及其所有子目录，并允许您在其中导航。 ([源代码](https://github.com/DirectoryLister/DirectoryLister)) `MIT` `PHP/Docker`
- [FileBrowser Quantum](https://github.com/gtsteffaniak/filebrowser) - 基于 Web 的文件管理器，支持文件浏览和上传。 `GPL-3.0` `Docker`
- [FileGator](https://filegator.io/) - 强大的多用户文件管理器，具有单页面前端。 ([演示](https://demo.filegator.io), [源代码](https://github.com/filegator/filegator)) `MIT` `PHP/Docker`
- [FileRise](https://github.com/error311/FileRise) - 基于 Web 的文件管理器，支持上传、标签、分享链接、图库/表格视图以及内置编辑器。 ([演示](https://github.com/error311/FileRise?tab=readme-ov-file#live-demo)) `MIT` `Docker/PHP`
- [Filestash](https://www.filestash.app/) - Web 文件管理器，可让您在任何位置管理您的数据：FTP、SFTP、WebDAV、Git、S3、Minio、Dropbox 或 Google Drive。 ([演示](https://demo.filestash.app/), [源代码](https://github.com/mickael-kerjean/filestash)) `AGPL-3.0` `Docker`
- [IFM](https://github.com/misterunknown/ifm) - 单脚本文件管理器。 `MIT` `PHP`
- [mikochi](https://github.com/zer0tonin/Mikochi) - 浏览远程文件夹，上传文件，删除、重命名、下载并流式传输文件到 VLC/mpv。 `MIT` `Go/Docker/K8S`
- [miniserve](https://github.com/svenstaro/miniserve) - 用于通过 HTTP 提供文件和目录的命令行工具。 `MIT` `Rust`
- [ResourceSpace](https://www.resourcespace.com) - 简单、快速且免费的数字资产管理方式。 ([演示](https://www.resourcespace.com/trial), [源代码](https://www.resourcespace.com/svn)) `BSD-4-Clause` `PHP`
- [slcl](https://codeberg.org/xavidcr/slcl) - 简单轻量的 Web 云存储。 `AGPL-3.0` `C`
- [Surfer](https://git.cloudron.io/cloudron/surfer) - 带有 Web 用户界面的简单静态文件服务器，用于管理文件。 `MIT` `Node.js`
- [TagSpaces](https://www.tagspaces.org/) - 离线、跨平台的文件管理器和组织工具，也可作为笔记应用。其 WebDAV 版本可安装在 Nextcloud 或 ownCloud 等 WebDAV 服务器上。 ([演示](https://demo.tagspaces.com), [源代码](https://github.com/tagspaces/tagspaces)) `AGPL-3.0` `Node.js`
- [Tiny File Manager](https://tinyfilemanager.github.io) - PHP 编写的基于 Web 的文件管理器，简单、快速且体积小，只有一个文件。 ([演示](https://tinyfilemanager.github.io/demo/), [源代码](https://github.com/prasathmani/tinyfilemanager)) `GPL-3.0` `PHP`
- [Zerobyte](https://zerobyte.app) - 基于 Web 的文件分享和管理平台。 ([源代码](https://github.com/nicotsx/zerobyte)) `GPL-3.0` `Docker`


### 文件传输 - 对象存储和文件服务器

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[对象存储](https://en.wikipedia.org/wiki/Object_storage)是一种将数据管理为对象的计算机数据存储方式，与其他存储架构（如文件系统，将数据管理为文件层次结构，以及块存储，将数据管理为扇区和磁道内的块）相对立。

- [Aipan Netdisk Search](https://github.com/unilei/aipan-netdisk-search) - Aipan.me 可免费使用。 `MIT` `TypeScript`
- [AirPipe](https://airpipe.sanyamgarg.com) - 文件传输和共享工具。 AI 驱动的智能应用和智能体平台。 ([源代码](https://github.com/Sanyam-G/Airpipe)) `GPL-3.0` `Docker`
- [Alist](https://github.com/Xhofe/alist) - 支持多种存储后端的文件列表程序。 `MIT` `Docker`
- [Aliyunpan](https://github.com/tickstep/aliyunpan) - 阿里云盘命令行客户端，支持JavaScript插件，支持同步备份功能。 `MIT` `Go`
- [All In One](https://github.com/nextcloud/all-in-one) - 📦 The official Nextcloud 安装 method. Provides 简单 部署 and maintenance with most features included in this one Nextcloud instance. `MIT` `PHP/Docker`
- [Cloud Commander](https://cloudcmd.io) - ✨☁️📁✨ 云 Commander 文件 管理器 for the web with console and editor. ([源代码](https://github.com/coderaiser/cloudcmd)) `GPL-3.0` `JavaScript/Docker`
- [Cloud189](https://github.com/Aruelius/cloud189) - 天翼云盘 CLI Python。 `MIT` `Python`
- [Cloud189checkin](https://github.com/hetaoos/Cloud189Checkin) - 天翼云盘自动签到服务。 `MIT` `C#`
- [Cloudsaver](https://github.com/jiangrui1994/CloudSaver) - 一个基于 Vue 3 + Express 的网盘资源搜索与转存工具。 `MIT` `TypeScript`
- [Compose Craft](https://composecraft.com) - 容器化部署和管理工具。 ([源代码](https://github.com/composecraft/composecraft)) `Apache-2.0` `Docker`
- [Convert to it!](https://github.com/p2r3/convert) - Truly universal online 文件 converter。 `GPL-3.0` `TypeScript`
- [Dock-Dploy](https://docker-compose.hhf.technology) - 容器化部署和管理工具。 ([源代码](https://github.com/hhftechnology/Dock-Dploy)) `GPL-3.0` `Docker`
- [Dockman](https://dockman.radn.dev/) - 容器化部署和管理工具。 ([源代码](https://github.com/RA341/dockman)) `GPL-3.0` `Docker`
- [Dpanel](https://github.com/donknap/dpanel) - Dpanel 是一个自托管的  应用。 `MIT` `Docker`
- [Drivebase](https://drivebase.io) - Drivebase 是一个自托管的  应用。 ([源代码](https://github.com/drivebase/drivebase)) `GPL-3.0` `Docker`
- [Erugo](https://erugo.app) - Erugo 是一个自托管的  应用。 ([源代码](https://github.com/ErugoOSS/Erugo)) `GPL-3.0` `Docker`
- [FerriShare](https://github.com/TobiasMarschner/ferrishare) - FerriShare 是一个自托管的  应用。 `Apache-2.0` `Docker`
- [File Wizard](https://github.com/LoredCast/filewizard) - File Wizard 是一个自托管的  应用。 `Apache-2.0` `Docker`
- [Filecodebox](https://github.com/vastsa/FileCodeBox) - Filecodebox 是一个自托管的  应用。 `MIT` `Docker`
- [Fileflows](https://github.com/revenz/FileFlows) - Fileflows 是一个自托管的  应用。 `MIT` `Docker`
- [Filegogo](https://github.com/a-wing/filegogo) - Filegogo 是一个自托管的  应用。 `MIT` `Docker`
- [FileSync](https://filesync.app) - FileSync 是一个自托管的  应用。 ([源代码](https://github.com/polius/FileSync)) `GPL-3.0` `Docker`
- [FolderHost](https://folderhost.org) - FolderHost 是一个自托管的  应用。 ([源代码](https://github.com/MertJSX/folderhost)) `GPL-3.0` `Docker`
- [FTPGrab](https://crazymax.dev/ftpgrab/) - FTPGrab 是一个自托管的  应用。 ([源代码](https://github.com/crazy-max/ftpgrab)) `GPL-3.0` `Docker`
- [Garage](https://garagehq.deuxfleurs.fr) - 轻量级分布式对象存储。 ([源代码](https://github.com/deuxfleurs-org/garage)) `GPL-3.0` `Docker`
- [GarageHQ](https://garagehq.deuxfleurs.fr/) - 地理分布式、兼容 S3 的存储服务，可满足多种需求。 ([源代码](https://git.deuxfleurs.fr/Deuxfleurs/garage)) `AGPL-3.0` `Docker/Rust`
- [GhostFile](https://github.com/jon6fingrs/ghostfile) - GhostFile 是一个自托管的  应用。 `MIT` `Docker`
- [Go Drive](https://github.com/devld/go-drive) - Go Drive 是一个自托管的  应用。 `MIT` `Docker`
- [Harbor](https://goharbor.io/) - 云原生镜像仓库，存储、签名和扫描内容。 ([源代码](https://github.com/goharbor/harbor)) `Apache-2.0` `Docker/K8S`
- [Kasm Workspaces](https://kasmweb.com/) - 将容器化的应用程序和桌面流式传输给终端用户。示例包括在浏览器中运行的Ubuntu，或者仅运行Chrome、OpenOffice、Gimp、Filezilla等单个应用程序。 ([演示](https://www.kasmweb.com/#demo), [源代码](https://github.com/kasmtech)) `GPL-3.0` `Docker`
- [Kkfileview](https://github.com/kekingcn/kkFileView) - Universal 文件 Online Preview 项目 based on Spring-Boot。 `MIT` `Java`
- [Kodexplorer](https://github.com/kalcaddle/KodExplorer) - 私有云盘和文档管理系统。 `MIT` `Docker`
- [Kodiwebportal](https://github.com/yanncam/KodiWebPortal) - The Web Portal for Kodi to display, 搜索 and 下载 your personal multimedia content. `MIT` `PHP`
- [Lingarr](https://lingarr.com) - 自动翻译 Radarr 和 Sonarr 媒体库中的字幕文件，可使用 LibreTranslate、本地 AI 模型或 SaaS 翻译服务。 ([源代码](https://github.com/lingarr-translate/lingarr)) `AGPL-3.0` `Docker`
- [Litepan](https://github.com/Ponphil/LitePan) - LitePan - 多网盘聚合与管理工具，支持 WebDAV、STRM、媒体整理。 `MIT` `Python`
- [Lufin](https://github.com/VityaSchel/lufin) - Lufin 是一个自托管的  应用。 `Apache-2.0` `Docker`
- [Markopolis](https://markopolis.app) - Markopolis 是一个自托管的  应用。 ([源代码](https://github.com/rishikanthc/markopolis)) `MIT` `Docker`
- [Maxkb](https://github.com/1Panel-dev/MaxKB) - Maxkb 是一个自托管的  应用。 `MIT` `Docker`
- [myDrive](https://github.com/subnub/myDrive) - 自托管云存储和文件管理平台。 `MIT` `Docker`
- [Nextcloud Deck](https://apps.nextcloud.com/apps/deck) - 自托管私有云存储和协作平台，支持文件同步和共享。 ([源代码](https://github.com/nextcloud/deck)) `GPL-3.0` `Docker`
- [Nextcloud Forms](https://apps.nextcloud.com/apps/forms) - 自托管私有云存储和协作平台，支持文件同步和共享。 ([源代码](https://github.com/nextcloud/forms)) `GPL-3.0` `Docker`
- [Nextcloud Mail](https://apps.nextcloud.com/apps/mail) - Nextcloud Mail 是一个自托管的  应用。 ([源代码](https://github.com/nextcloud/mail)) `GPL-3.0` `Docker`
- [Nextcloud Notes](https://apps.nextcloud.com/apps/notes) - Nextcloud Notes 是一个自托管的  应用。 ([源代码](https://github.com/nextcloud/notes)) `GPL-3.0` `Docker`
- [Nextcloud Office](https://nextcloud.com/collaboraonline) - 自托管私有云存储和协作平台，支持文件同步和共享。 ([源代码](https://github.com/nextcloud/richdocuments)) `GPL-3.0` `Docker`
- [Nextcloud Social](https://apps.nextcloud.com/apps/social) - VPN 和网络安全连接工具。 ([源代码](https://github.com/nextcloud/social)) `GPL-3.0` `Docker`
- [Nextcloud Tables](https://apps.nextcloud.com/apps/tables) - 自托管私有云存储和协作平台，支持文件同步和共享。 ([源代码](https://github.com/nextcloud/tables)) `GPL-3.0` `Docker`
- [Nextcloud Talk](https://nextcloud.com/talk) - 即时通讯和社交平台。 ([源代码](https://github.com/nextcloud/spreed)) `GPL-3.0` `Docker`
- [Nextcloud Tasks](https://apps.nextcloud.com/apps/tasks) - 自托管私有云存储和协作平台，支持文件同步和共享。 ([源代码](https://github.com/nextcloud/tasks)) `GPL-3.0` `Docker`
- [NextExplorer](https://explorer.nxz.ai) - NextExplorer 是一个自托管的  应用。 ([源代码](https://github.com/nxzai/NextExplorer)) `GPL-3.0` `Docker`
- [OpenList](https://doc.oplist.org) - 支持多种存储后端的文件管理器。 ([源代码](https://github.com/OpenListTeam/OpenList)) `GPL-3.0` `Docker`
- [ownCloud Infinite Scale](https://doc.owncloud.com/ocis/) - 自托管文件同步和共享平台。 ([源代码](https://github.com/owncloud/ocis)) `GPL-3.0` `Docker`
- [OxiCloud](https://atalayalabs.github.io/OxiCloud/) - OxiCloud 是一个自托管的  应用。 ([源代码](https://github.com/AtalayaLabs/OxiCloud)) `GPL-3.0` `Docker`
- [Pancheck](https://github.com/Lampon/PanCheck) - Pancheck 是一个自托管的  应用。 `MIT` `Docker`
- [Panhub.shenzjd.com](https://github.com/wu529778790/panhub.shenzjd.com) - Panhub.shenzjd.com 是一个自托管的  应用。 `MIT` `Docker`
- [Panindex](https://github.com/libsgh/PanIndex) - Panindex 是一个自托管的  应用。 `MIT` `Docker`
- [Pansou](https://github.com/fish2018/pansou) - Pansou 是一个自托管的  应用。 `MIT` `Docker`
- [PlikShare](https://plikshare.com) - PlikShare 是一个自托管的  应用。 ([源代码](https://github.com/damian-krychowski/plikshare)) `GPL-3.0` `Docker`
- [Pluton](https://usepluton.com) - 数据备份和恢复工具。 ([源代码](https://github.com/plutonhq/pluton)) `GPL-3.0` `Docker`
- [Profilarr](https://dictionarry.dev) - Profilarr 是一个自托管的  应用。 ([源代码](https://github.com/Dictionarry-Hub/profilarr)) `GPL-3.0` `Docker`
- [QuickDrop](https://github.com/RoastSlav/quickdrop) - QuickDrop 是一个自托管的  应用。 `GPL-3.0` `Docker`
- [RustFS](https://github.com/rustfs/rustfs) - 高性能分布式对象存储系统。 `GPL-3.0` `Docker`
- [s3-orchestrator](https://s3-orchestrator.munchbox.cc) - 存储编排层，将多个云服务商呈现为单个 S3 端点，在其中保留 N 份副本并支持读取故障转移，可选按后端限制字节数、请求数、入站和出站流量，支持 zstd 压缩和信封加密。 ([源代码](https://github.com/afreidah/s3-orchestrator)) `MIT` `Go/Docker/deb/K8S`
- [SeaweedFS](https://github.com/seaweedfs/seaweedfs) - 支持 WebDAV、S3 API、FUSE 挂载、HDFS 等的分布式文件系统，针对大量小文件优化，易于扩展容量。 `Apache-2.0` `Go`
- [Sun Panel](https://github.com/hslr-s/sun-panel) - Sun Panel 是一个自托管的  应用。 `MIT` `Docker`
- [The One File](https://therecanonlybe.one/The-One-File/) - 地图和地理位置服务平台。 ([源代码](https://github.com/gelatinescreams/The-One-File)) `GPL-3.0` `Docker`
- [Tl Rtc File](https://github.com/tl-open-source/tl-rtc-file) - Tl Rtc File 是一个自托管的  应用。 `MIT` `Docker`
- [Transfer.zip](https://transfer.zip) - Transfer.zip 是一个自托管的  应用。 ([源代码](https://github.com/robinkarlberg/transfer.zip-web)) `GPL-3.0` `Docker`
- [Translations](https://github.com/filerun/translations) - Translations 是一个自托管的  应用。 `MIT` `Docker`
- [Transmute](https://transmute.sh) - 支持图片、视频、音频、JSON、Excel 等格式的文件转换工具，提供超过 2000 种转换方案。 ([源代码](https://github.com/transmute-app/transmute)) `MIT` `Docker`
- [URL-to-PNG](https://github.com/jasonraimondi/url-to-png) - 使用 Playwright 进行并行渲染的 URL 到 PNG 实用工具，支持通过本地、S3 或 CouchDB 进行存储缓存。 `MIT` `Node.js/Docker`
- [VersityGW](https://www.versity.com/products/versitygw/) - VersityGW 是一个自托管的  应用。 ([源代码](https://github.com/versity/versitygw)) `GPL-3.0` `Docker`
- [Webdav Aliyundriver](https://github.com/zxbu/webdav-aliyundriver) - Webdav Aliyundriver 是一个自托管的  应用。 `MIT` `Docker`
- [Xiaoya Alist](https://github.com/DDS-Derek/xiaoya-alist) - 支持多种存储后端的文件列表程序。 `MIT` `Docker`
- [Zenko CloudServer](https://www.zenko.io/cloudserver) - 在前端实现 Amazon S3 协议，并具备面向 Azure、Google 等多个云的后端存储能力。 ([源代码](https://github.com/scality/cloudserver)) `Apache-2.0` `Docker/Node.js`
- [Zfile](https://github.com/zhaojun1998/zfile) - 在线文件目录和云存储管理工具。 `MIT` `Docker`
- [ZOT OCI Registry](https://zotregistry.dev) - 一个生产就绪、厂商中立、OCI 原生的容器镜像仓库。 ([演示](https://zothub.io), [源代码](https://github.com/project-zot/zot)) `Apache-2.0` `Go/Docker`


### 文件传输 - 点对点文件共享

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[点对点文件共享](https://en.wikipedia.org/wiki/Peer-to-peer_file_sharing)是使用[点对点](https://en.wikipedia.org/wiki/Peer-to-peer)网络技术分发和[共享](https://en.wikipedia.org/wiki/File_sharing)数字媒体的过程。

- [bittorrent-tracker](https://webtorrent.io/) - 简单、强大的BitTorrent追踪器（客户端和服务器）实现。 ([源代码](https://github.com/webtorrent/bittorrent-tracker)) `MIT` `Node.js`
- [CheezyPizza](https://www.cheezypizza.in) - 使用 WebRTC 在浏览器之间直接传输文件。无需上传、无云存储、无中间人。快速、安全、点对点的文件共享。源自 file.pizza。 ([演示](https://www.cheezypizza.in), [源代码](https://github.com/hariharjeevan/cheezypizza)) `BSD-3-Clause` `Docker`
- [ClipCascade](https://github.com/Sathvik-Rao/ClipCascade) - 即时同步您的剪贴板到多个设备，无需任何按钮操作。支持 Windows、macOS、Linux 和 Android，提供无缝、安全的剪贴板共享，并且支持端到端数据加密。 `GPL-3.0` `Java/Docker`
- [DashBeam](https://dashbeam.net) - 基于点对点网络的文件传输工具，可传输任意大小的任意文件。 ([演示](https://app.dashbeam.net/), [源代码](https://github.com/tonyantony300/dashbeam)) `AGPL-3.0` `deb/Docker`
- [Deluge](https://deluge-torrent.org/) - 轻量级、跨平台的 BitTorrent 客户端。 ([源代码](https://git.deluge-torrent.org/deluge/tree/?h=develop)) `GPL-3.0` `Python/deb`
- [DumbDrop](https://github.com/DumbWareio/DumbDrop) - 点对点文件传输和共享工具。 `Apache-2.0` `Docker`
- [Fastsend](https://github.com/ShouChenICU/FastSend) - 点对点文件传输和共享工具。 `MIT` `Docker`
- [FilePizza](https://github.com/kern/filepizza) - 基于 WebRTC 的浏览器端点对点文件传输工具。 `GPL-3.0` `Docker`
- [Flood](https://flood.js.org) - 基于 Web 的 rTorrent 种子管理界面。 ([源代码](https://github.com/jesec/flood)) `GPL-3.0` `Docker`
- [Notifuse](https://www.notifuse.com) - 文件传输和共享工具。 AI 驱动的智能应用和智能体平台。 ([源代码](https://github.com/Notifuse/notifuse)) `GPL-3.0` `Docker`
- [NZBGet](https://nzbget.com) - 点对点文件传输和共享工具。 ([源代码](https://github.com/nzbgetcom/nzbget)) `GPL-3.0` `Docker`
- [PairDrop](https://pairdrop.net) - 基于浏览器的跨平台文件共享工具，灵感来自 AirDrop。 ([源代码](https://github.com/schlagmichdoch/PairDrop)) `GPL-3.0` `Docker`
- [PrivyDrop](https://www.privydrop.app) - 基于 WebRTC 的简洁易用点对点文本、图片与文件传输工具，支持断点续传。 ([源代码](https://github.com/david-bai00/PrivyDrop)) `MIT` `Docker/Node.js`
- [qBittorrent](https://www.qbittorrent.org/) - 免费的跨平台比特Torrent客户端，具有功能丰富的Web UI，可进行远程访问。 ([源代码](https://github.com/qbittorrent/qBittorrent)) `GPL-2.0` `C++`
- [Rackula](https://racku.la) - 点对点文件传输和共享工具。 ([源代码](https://github.com/RackulaLives/Rackula)) `GPL-3.0` `Docker`
- [slskd](https://github.com/slskd/slskd) `⚠` - 一个现代化的客户端-服务器应用程序，适用于Soulseek文件共享网络。 `AGPL-3.0` `Docker/C#`
- [Snapdrop](https://snapdrop.net) - 基于浏览器的局域网文件即时共享工具。 ([源代码](https://github.com/SnapDrop/snapdrop)) `MIT` `Docker`
- [torrra](https://torrra.readthedocs.io) - 点对点文件传输和共享工具。 ([源代码](https://github.com/stabldev/torrra)) `GPL-3.0` `Docker`
- [Transmission](https://transmissionbt.com/) - 快速、简便、免费的BitTorrent客户端。 ([源代码](https://github.com/transmission/transmission)) `GPL-3.0` `C++/deb`
- [VueTorrent](https://vuetorrent.github.io/demo) - 轻量级 qBittorrent Web 管理界面，基于 Vue.js。 ([源代码](https://github.com/VueTorrent/VueTorrent)) `GPL-3.0` `Docker`
- [Webtor](https://github.com/webtor-io/self-hosted) - 基于 Web 的种子客户端，支持即时音视频流播放。 ([演示](https://webtor.io)) `MIT` `Docker`


### 文件传输和同步

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[文件传输](https://en.wikipedia.org/wiki/File_transfer)、[共享](https://en.wikipedia.org/wiki/File_sharing)和[同步软件](https://en.wikipedia.org/wiki/File_synchronization)。

_相关: [协同办公](#协同办公)_

- [Atuin](https://atuin.sh) - 多设备文件同步和分发工具。 ([源代码](https://github.com/atuinsh/atuin)) `GPL-3.0` `Docker`
- [bewCloud](https://bewcloud.com) - 文件共享与同步、笔记和照片（Nextcloud 和 ownCloud 的 RSS 阅读器替代品）。 ([源代码](https://github.com/bewcloud/bewcloud), [客户端](https://github.com/bewcloud)) `AGPL-3.0` `Docker`
- [Cloudreve](https://cloudreve.org/) - 文件管理和共享系统，支持多个存储供应商。 ([演示](https://demo.cloudreve.org), [源代码](https://github.com/cloudreve/cloudreve)) `GPL-3.0` `Docker/Go`
- [Git Annex](https://git-annex.branchable.com/) - 在计算机、服务器和外部驱动器之间进行文件同步。 ([源代码](https://git.joeyh.name/index.cgi/git-annex.git/)) `GPL-3.0` `Haskell`
- [Kinto](https://kinto.readthedocs.org) - 极简 JSON 存储服务，支持同步与共享功能。 ([源代码](https://github.com/Kinto/kinto)) `Apache-2.0` `Python`
- [Nextcloud](https://nextcloud.com/) - 从任何设备按照您的方式访问和共享您的文件、日历、联系人、邮件以及[更多](https://apps.nextcloud.com/)。 ([演示](https://try.nextcloud.com/), [源代码](https://github.com/nextcloud/server), [客户端](https://apps.nextcloud.com)) `AGPL-3.0` `PHP/deb`
- [OpenCloud](https://docs.opencloud.eu/) - 文件共享与协作平台。 ([源代码](https://github.com/opencloud-eu/opencloud)) `Apache-2.0` `Docker/Go/Node.js`
- [OpenSSH SFTP server](https://www.openssh.com/) - 安全文件传输程序。 ([源代码](https://cvsweb.openbsd.org/src/usr.bin/ssh?sort=File)) `BSD-2-Clause` `C/deb`
- [Overr-Syncerr](https://github.com/gssariev/overr-syncerr) - 多设备文件同步和分发工具。 `Apache-2.0` `Docker`
- [ownCloud](https://owncloud.org/) - 一体化解决方案，用于保存、同步、查看、编辑和共享文件、日历、通讯录等。 ([源代码](https://github.com/owncloud/core), [客户端](https://github.com/owncloud/core/wiki/Apps)) `AGPL-3.0` `PHP/Docker/deb`
- [Peergos](https://peergos.org) - 安全而私密的在线空间，您可以在其中存储、共享和查看照片、视频、音乐和文档。还包括日历、新闻订阅、任务列表、聊天和电子邮件客户端。 ([源代码](https://github.com/Peergos/Peergos)) `AGPL-3.0` `Java`
- [Puter](https://puter.com/) - 旨在提供丰富功能、极快速度和高度可扩展性的基于 Web 的操作系统。 ([演示](https://puter.com/), [源代码](https://github.com/heyputer/puter)) `AGPL-3.0` `Node.js/Docker`
- [Pydio](https://pydio.com/) - 将任何Web服务器转变为强大的文件管理系统，并作为主流云存储提供商的替代品。 ([演示](https://pydio.com/en/demo), [源代码](https://github.com/pydio/cells)) `AGPL-3.0` `Go`
- [Samba](https://www.samba.org/) - 用于 Linux 和 Unix 的标准 Windows 互操作性程序套件。为所有使用 SMB/CIFS 协议的客户端提供安全、稳定、快速的文件和打印服务。 ([源代码](https://git.samba.org/samba.git/)) `GPL-3.0` `C`
- [Seafile](https://www.seafile.com/en/home/) - 主要面向团队和组织的文件托管和共享解决方案。 ([源代码](https://github.com/haiwen/seafile)) `GPL-2.0/GPL-3.0/AGPL-3.0/Apache-2.0` `C`
- [Self Hosted Livesync Server](https://github.com/vrtmrz/self-hosted-livesync-server) - 多设备文件同步和分发工具。 `MIT` `Docker`
- [Sync-in](https://sync-in.com) - 支持实时编辑、权限管理、桌面/命令行客户端的文件存储、同步、分享与协作平台。 ([演示](https://sync-in.com/docs/demo), [源代码](https://github.com/Sync-in/server), [客户端](https://github.com/Sync-in/desktop)) `AGPL-3.0` `Node.js/Docker`
- [Syncthing](https://syncthing.net/) - 点对点文件同步工具。 ([源代码](https://github.com/syncthing/syncthing)) `MPL-2.0` `Go/Docker/deb`
- [Unison](https://www.cis.upenn.edu/~bcpierce/unison/) - 面向 OSX、Unix 和 Windows 的文件同步工具。 ([源代码](https://github.com/bcpierce00/unison)) `GPL-3.0` `deb/OCaml`


### 文档管理

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[文档管理系统](https://en.wikipedia.org/wiki/Document_management_system)（DMS）是用于接收、跟踪、管理和存储文档以减少纸张使用的系统。

- [BentoPDF](https://bentopdf.com) `⚠` - 以隐私为优先的客户端 PDF 工具套件，支持在浏览器中直接合并、编辑和处理 PDF 文件。 ([演示](https://bentopdf.com), [源代码](https://github.com/alam00000/bentopdf)) `AGPL-3.0` `Node.js/Docker`
- [Bottle Rocket](https://bottle-rocket.app/) - 文档扫描与管理应用，兼容 Rocketbook 和 Scribzee 格式。 ([源代码](https://github.com/gman-au/bottle-rocket-server)) `MIT` `C#/Docker`
- [Docspell](https://docspell.org) - 自动标记文档组织和归档系统。 ([源代码](https://github.com/eikek/docspell)) `GPL-3.0` `Scala/Java/Docker`
- [Documenso](https://documenso.com) - 数字文件签署平台（DocuSign 替代方案）。 ([源代码](https://github.com/documenso/documenso)) `AGPL-3.0` `Node.js/Docker`
- [Docuseal](https://www.docuseal.co) - 创建、填写和签署数字文档（DocuSign 的替代品）。 ([演示](https://demo.docuseal.tech/), [源代码](https://github.com/docusealco/docuseal)) `AGPL-3.0` `Docker`
- [EventCatalog](https://eventcatalog.dev) - 事件驱动架构的文档和设计工具。 ([源代码](https://github.com/event-catalog/eventcatalog)) `GPL-3.0` `Docker`
- [EveryDocs](https://github.com/jonashellmann/everydocs-core) - 简单的文档管理系统，适用于个人使用，具备基本的数字化文档整理功能。 `GPL-3.0` `Docker/Ruby`
- [Gotenberg](https://gotenberg.dev) - 面向开发者的 API，可与强大的工具（如 Chromium 和 LibreOffice）交互，将多种文档格式（HTML、Markdown、Word、Excel 等）转换为 PDF 文件等。 ([源代码](https://github.com/gotenberg/gotenberg)) `MIT` `Docker`
- [I, Librarian](https://i-librarian.net) - 组织 PDF 论文和办公文档。它为学生以及工业和学术界的研究团队提供了许多额外功能。 ([演示](https://eu1.i-librarian.net/demo), [源代码](https://github.com/mkucej/i-librarian-free)) `GPL-3.0` `PHP`
- [Mayan EDMS](https://www.mayan-edms.com) - 电子文档管理系统，提供预览生成、OCR 识别和自动分类等功能。 ([源代码](https://gitlab.com/mayan-edms/mayan-edms)) `GPL-2.0` `Docker/K8S`
- [OmniTools](https://omnitools.app/) - 强大的基于 Web 的日常工具集合（编码、图像/视频处理、PDF 操作或数字运算等）。 ([源代码](https://github.com/iib0011/omni-tools)) `MIT` `Docker`
- [OpenSign](https://www.opensignlabs.com) `⚠` - 文档签署软件（DocuSign 的替代品）。 ([源代码](https://github.com/opensignlabs/opensign)) `AGPL-3.0` `Node.js/Docker`
- [Paperless-ngx](https://docs.paperless-ngx.com/) - 使用改进的界面扫描、索引和存档所有纸质文档（Paperless的分支）。 ([演示](https://demo.paperless-ngx.com/), [源代码](https://github.com/paperless-ngx/paperless-ngx)) `GPL-3.0` `Python/Docker`
- [Papermark](https://papermark.io) - 开源 DocSend 替代品。支持文档分享、访问跟踪、自定义域名和链接到期设置。 ([源代码](https://github.com/mfts/papermark)) `AGPL-3.0` `TypeScript/Docker`
- [Papermerge](https://papermerge.com) - 以扫描文档（电子档案）为中心的文档管理系统。具有类似于Dropbox/Google Drive的文件浏览功能。支持OCR、全文搜索、文本覆盖/选择。 ([源代码](https://github.com/papermerge/papermerge-core)) `Apache-2.0` `Docker/K8S`
- [Papra](https://papra.app) - 极简的文档存储、管理和归档平台，旨在简单易用，人人可用。 ([演示](https://demo.papra.app/), [源代码](https://github.com/papra-hq/papra/)) `AGPL-3.0` `Docker`
- [Pdf3md](https://github.com/murtaza-nasir/pdf3md) - 文档管理和自动化处理平台。 `MIT` `Docker`
- [PdfDing](https://www.pdfding.com) - PDF 管理器、查看器和编辑器，在多设备上提供流畅的用户体验。设计极简、快速，使用 Docker 即可轻松部署。 ([演示](https://demo.pdfding.com), [源代码](https://codeberg.org/mrmn/PdfDing)) `AGPL-3.0` `Docker/K8S`
- [Pdfmanager](https://github.com/G0rsthir/pdfmanager) - 文档管理和自动化处理平台。 `MIT` `Docker`
- [Scan To Paperless](https://github.com/sbrunner/scan-to-paperless) - 文档管理和自动化处理平台。 `MIT` `Docker`
- [SeedDMS](https://www.seeddms.org) - 具有工作流、访问权限、全文搜索等功能的文档管理系统。 ([演示](https://www.seeddms.org/about/), [源代码](https://sourceforge.net/p/seeddms/code/ci/master/tree/)) `GPL-2.0` `PHP`
- [Signature PDF](https://github.com/24eme/signaturepdf) - 支持协作、组织、压缩和元数据编辑的 PDF 签名与处理工具。 ([演示](https://pdf.24eme.fr/)) `AGPL-3.0` `PHP/deb/Docker`
- [SimpleDMS](https://simpledms.eu) - 面向小企业的易用元数据驱动型开源文档管理系统，可自动完成大部分文档分类工作。 ([源代码](https://github.com/simpledms/simpledms), [客户端](https://simpledms.eu/en/product/integrations)) `AGPL-3.0` `Docker`
- [Stirling-PDF](https://github.com/Stirling-Tools/Stirling-PDF) - 本地部署的 Web 应用，可对 PDF 文件进行多种操作，如合并、拆分、格式转换和 OCR。 `Apache-2.0` `Docker/Java`
- [Trwebocr](https://github.com/alisen39/TrWebOCR) - 文档管理和自动化处理平台。 `MIT` `Docker`


### 文档管理 - 图书馆自动化系统（ILS）

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[图书馆自动化系统](https://en.wikipedia.org/wiki/Integrated_library_system)是用于图书馆的企业资源规划系统，用于跟踪所拥有的物品、已下订单、已支付的账单以及借阅的读者。

_相关: [内容管理系统（CMS）](#内容管理系统（cms）), [档案和数字保存](#档案和数字保存)_

- [Evergreen](https://evergreen-ils.org) - 面向图书馆的高度可扩展软件，帮助图书馆用户查找图书馆材料，并帮助图书馆管理、编目和流通这些材料。 ([源代码](https://github.com/evergreen-library-system/Evergreen)) `GPL-2.0` `PL/pgSQL`
- [Koha](https://koha-community.org/) - 企业级图书馆管理系统，具有采购、流通、编目、标签打印、无网络访问时的脱机流通等模块。 ([演示](https://koha-community.org/demo/), [源代码](https://github.com/Koha-Community/Koha)) `GPL-3.0` `Perl`
- [RERO ILS](https://rero21.ch/) - 一款大规模的综合图书馆管理系统，可作为一个 consorital 特性的服务运行，主要用于图书馆网络。包括大多数标准模块（流通、采购、编目等）和基于 Web 的公共和专业界面。 ([演示](https://ils.test.rero.ch/), [源代码](https://github.com/rero/rero-ils)) `AGPL-3.0` `Python/Docker`


### 文档管理 - 机构知识库和数字图书馆

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[机构知识库](https://en.wikipedia.org/wiki/Institutional_repository)和[数字图书馆](https://en.wikipedia.org/wiki/Digital_library)管理软件。

- [DSpace](http://www.dspace.org/) - 一款即开即用的仓库应用，提供对数字资源的持久访问。 ([源代码](https://github.com/DSpace/DSpace)) `BSD-3-Clause` `Java`
- [EPrints](https://www.eprints.org/) - 数字文档管理系统，具有灵活的元数据和工作流模型，主要面向学术机构。 ([演示](http://tryme.demo.eprints-hosting.org/), [源代码](https://github.com/eprints/eprints3.4)) `GPL-3.0` `Perl`
- [Fedora Commons Repository](https://wiki.lyrasis.org/display/FF/Fedora+Repository+Home) - 用于管理和传播数字内容的强大而模块化的仓库系统，特别适用于数字图书馆和档案馆，既用于访问又用于保存。 ([源代码](https://github.com/fcrepo/fcrepo)) `Apache-2.0` `Java`
- [InvenioRDM](https://inveniordm.docs.cern.ch/) - 高度可扩展的一站式科研数据管理平台，拥有优美的用户体验。 ([演示](https://inveniordm.web.cern.ch/), [源代码](https://github.com/inveniosoftware/invenio-app-rdm), [客户端](https://inveniosoftware.org/products/rdm/)) `MIT` `Python`
- [Islandora](https://www.islandora.ca/) - 用于浏览和管理基于Fedora的数字存储库的Drupal模块。 ([演示](https://sandbox.islandora.ca/), [源代码](https://github.com/Islandora/islandora)) `GPL-3.0` `PHP`
- [Samvera Hyrax](https://samvera.org/) - Samvera 框架的前端，它本身是一个用于浏览和管理基于 Fedora 的数字仓库的 Ruby on Rails 应用程序。 ([源代码](https://github.com/samvera/hyrax)) `Apache-2.0` `Ruby`


### 文档管理 - 电子书

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[电子书](https://en.wikipedia.org/wiki/Ebook)图书馆管理软件。

- [Atsumeru](https://atsumeru.xyz) - 支持 Windows、Linux、macOS 和 Android 客户端的漫画/轻小说媒体服务器。 ([源代码](https://github.com/Atsumeru-xyz/Atsumeru), [客户端](https://atsumeru.xyz/guides/#how-does-it-work)) `MIT` `Java/Docker`
- [BiblioReads](https://biblioreads.eu.org) - An Alternative 私有 Goodreads Front-End. ([源代码](https://github.com/nesaku/BiblioReads)) `GPL-3.0` `JavaScript`
- [Bindery](https://github.com/jarynclouatre/bindery) - 监视文件夹的电子书和漫画转换工具。通过 kepubify 将 EPUB 转为 Kobo KEPUB、通过 Kindle Comic Converter 处理 CBZ/CBR/PDF，支持按设备配置、ComicInfo.xml 命名、章节合并为卷以及 Web 界面。 `MIT` `Docker`
- [BookHaven](https://github.com/HrBingR/BookHaven) - RSS 订阅和新闻阅读器。 电子书和阅读管理平台。 `Apache-2.0` `Docker`
- [BookHeaven](https://bookheaven.ggarrido.dev/) - BookHeaven 服务器 is a web app to 管理 your ebook 库. Compatible with OPDS, Koreader 同步 and a custom API for the BookHeaven Reader android app. ([源代码](https://github.com/BookHeaven/BookHeaven.Server)) `GPL-3.0` `HTML/Docker`
- [BookLogr](https://github.com/Mozzo1000/booklogr) - 轻松管理您的个人图书馆。 ([演示](https://demo.booklogr.app/)) `Apache-2.0` `Docker`
- [Bookmark Plugin](https://github.com/luchenqun/bookmark-plugin) - 电子书管理和阅读平台。 `MIT` `Docker`
- [Bookologia](https://github.com/blankresearch/Bookologia) - 电子书管理和阅读平台。 `MIT` `Docker`
- [BookOrbit](https://bookorbit.app) - BookOrbit: 个人图书管理与阅读空间。 ([源代码](https://github.com/bookorbit/bookorbit)) `GPL-3.0` `TypeScript/Docker`
- [Booksonic Air](https://github.com/popeen/Booksonic-Air) - 基于 Airsonic 的有声书服务器，支持流式播放和播客订阅。 `MIT` `Java`
- [Calibre Web Automated](https://github.com/crocodilestick/Calibre-Web-Automated) - 一体化解决方案，结合了 Calibre-Web 的现代轻量级网络界面和 Calibre 的强大、多功能的功能集（Calibre Web 的分支）。 `GPL-3.0` `Docker`
- [Calibre Web](https://github.com/janeczku/calibre-web) - 使用已有的 Calibre 数据库浏览、阅读和下载电子书。 `GPL-3.0` `Python`
- [Calibre](https://calibre-ebook.com/) - 电子书库管理器，可以查看、转换和编目大多数主要电子书格式的电子书，并提供用于远程客户端的内置Web服务器。 ([演示](https://calibre-ebook.com/demo), [源代码](https://github.com/kovidgoyal/calibre)) `GPL-3.0` `Python/deb`
- [Cashbook](https://github.com/DingDangDog/cashbook) - 电子书管理和阅读平台。 `MIT` `Docker`
- [Comic Library Utilities](https://clucomics.org) - Digital comic curation app to read, 管理, edit, and 更新 库 of any size. ([源代码](https://github.com/allaboutduncan/clu-comics)) `GPL-3.0` `Python`
- [Digiread](https://ladigitale.dev/digiread/) `⚠` - 使用 Mozilla 的 Readability 清理在线页面和文章（文档为法语）。 ([源代码](https://codeberg.org/ladigitale/digiread)) `AGPL-3.0` `Node.js/PHP`
- [Inkheart](https://gitlab.com/Nystik/inkheart) - 轻量级 PDF 库和阅读器。 `Apache-2.0` `Docker`
- [IronCalc](https://www.ironcalc.com) - IronCalc 生态的核心引擎。 ([源代码](https://github.com/ironcalc/IronCalc)) `GPL-3.0` `Rust`
- [Kapowarr](https://casvt.github.io/Kapowarr/) - 构建和管理漫画书库。按需下载、重命名、移动和转换卷期文件。 ([源代码](https://github.com/Casvt/Kapowarr)) `GPL-3.0` `Docker/Python`
- [Kavita](https://www.kavitareader.com/) - 跨平台的电子书/漫画/动漫/PDF服务器和Web阅读器，具有用户管理、评分和评论以及元数据支持。 ([演示](https://www.kavitareader.com/#demo), [源代码](https://github.com/Kareadita/Kavita)) `GPL-3.0` `.NET/Docker`
- [kiwix-serve](https://github.com/kiwix/kiwix-tools) - 用于从 ZIM 文件提供 Wiki 服务的 HTTP 守护进程。 `GPL-3.0` `C++`
- [Komga](https://komga.org) - 用于漫画/漫画书/BD的媒体服务器，具有API和OPDS支持，现代的Web界面可用于浏览库，以及Web阅读器。 ([源代码](https://github.com/gotson/komga)) `MIT` `Java/Docker`
- [Librum](https://librumreader.com) - RSS 订阅和新闻阅读器。 电子书和阅读管理平台。 ([源代码](https://github.com/Librum-Reader/Librum)) `MIT` `Docker`
- [LinguaCafe](https://simjanos-dev.github.io/LinguaCafeHome/) - LinguaCafe is a 自托管 software that helps language learners read foreign languages. ([源代码](https://github.com/simjanos-dev/LinguaCafe)) `MIT` `TypeScript`
- [lurker](https://github.com/oppiliappan/lurker) - lurker 是一个自托管的  应用。 `GPL-3.0` `Docker`
- [Lute](https://github.com/LuteOrg/lute-v3) - Lute 是一个自托管的  应用。 `GPL-3.0` `Docker`
- [MyBibliotheca](https://github.com/pickles4evaaaa/mybibliotheca) - 电子书和阅读管理平台。 物联网设备和智能家居管理平台。 `GPL-3.0` `Docker`
- [MyMangaDB](https://github.com/FabianRolfMatthiasNoll/MyMangaDB) `⚠` - 漫画收藏管理器，支持自动获取元数据、MyAnimeList 导入及详细的收藏统计。 `GPL-3.0` `Docker`
- [Obskurnee](https://github.com/zblesk/obskurnee) - Obskurnee 是一个自托管的  应用。 `Apache-2.0` `Docker`
- [Openreads](https://github.com/mateusz-bak/openreads) - 网站统计和数据分析平台。 电子书和阅读管理平台。 `Apache-2.0` `Docker`
- [Paperless AI](https://clusterzx.github.io/paperless-ai/) - 为 Paperless-ngx 提供 AI 自动分类和标签功能的插件。 ([源代码](https://github.com/clusterzx/paperless-ai)) `GPL-3.0` `Docker`
- [pyShelf](https://github.com/th3r00t/pyShelf) - pyShelf 是一个自托管的  应用。 `Apache-2.0` `Docker`
- [Storybook](https://storybook.js.org) - Storybook 是一个自托管的  应用。 ([源代码](https://github.com/storybookjs/storybook)) `GPL-3.0` `Docker`
- [Stump](https://www.stumpapp.dev) - 快速、支持 OPDS 的漫画、日漫和数字书籍服务器。 ([源代码](https://github.com/stumpapp/stump)) `MIT` `Rust`
- [Tome](https://tome.bndct.sh) - 电子书和漫画库服务器，带 Web 阅读器、OPDS 和元数据抓取。KOReader 插件会记录每次阅读会话并双向同步阅读位置，提供连续阅读、阅读速度、热力图和单书统计。 ([源代码](https://github.com/bndct-devops/tome), [客户端](https://github.com/bndct-devops/tome/blob/main/docs/koreader-plugin.md)) `AGPL-3.0` `Docker`


### 旅行规划与管理

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

记录预订、查看行程、规划活动并追踪费用的旅行组织软件。

_相关: [预约与日程管理](#预约与日程管理), [地图和全球定位系统（GPS）](#地图和全球定位系统（gps）)_



### 日历和联系人

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[CalDAV](https://en.wikipedia.org/wiki/CalDAV) 和 [CardDAV](https://en.wikipedia.org/wiki/CardDAV) 协议服务器及网页客户端/界面，用于[电子日历](https://en.wikipedia.org/wiki/Calendaring_software)、[地址簿](https://en.wikipedia.org/wiki/Address_book)和[联系人管理](https://en.wikipedia.org/wiki/Contact_manager)。

_相关: [协同办公](#协同办公)_

- [Agendav](https://github.com/agendav/agendav) - 日历、联系人和日程管理服务。 `MIT` `Docker`
- [Baïkal](https://sabre.io/baikal/) - 基于 sabre/dav 的轻量级 CalDAV 和 CardDAV 服务器。 ([源代码](https://github.com/sabre-io/Baikal)) `GPL-3.0` `PHP`
- [DAViCal](https://www.davical.org/) - 用于日历共享（CalDAV）的服务器，使用 PostgreSQL 数据库作为数据存储。 ([源代码](https://gitlab.com/davical-project/davical)) `GPL-2.0` `PHP/deb`
- [Davis](https://github.com/tchapi/davis) - 一个简单、可 Docker 化且完全可翻译的 sabre/dav 管理界面，基于 Symfony 5 和 Bootstrap 4，受 Baïkal 启发。 `MIT` `PHP`
- [FluidCalendar](https://github.com/dotnetfactory/fluid-calendar) - 日历和日程管理服务。 `GPL-3.0` `Docker`
- [Frigate-Notify](https://frigate-notify.0x2142.com/) - 日历、联系人和日程管理服务。 ([源代码](https://github.com/0x2142/frigate-notify)) `Apache-2.0` `Docker`
- [Infisical Community Edition](https://infisical.com/) - 平台用于管理机密、证书和特权访问。 ([源代码](https://github.com/Infisical/infisical)) `MIT` `Docker/K8S/deb`
- [Keeper.sh](https://keeper.sh/) - 日历同步工具，可通过 iCal/ICS 或 OAuth 在不同日历来源之间拉取和推送事件，支持匿名忙/闲状态。 ([源代码](https://github.com/ridafkih/keeper.sh)) `AGPL-3.0` `Docker`
- [Luna](https://github.com/Opisek/luna) - 日历和日程管理服务。 `GPL-3.0` `Docker`
- [Manage My Damn Life](https://intri.in/manage-my-damn-life/) - Manage my Damn Life（MMDL）是一个用于管理 CalDAV 任务和日历的自托管前端。 ([源代码](https://github.com/intri-in/manage-my-damn-life-nextjs)) `GPL-3.0` `Node.js/Docker`
- [Ontime](https://www.getontime.no) - 日历、联系人和日程管理服务。 ([源代码](https://github.com/cpvalente/ontime)) `GPL-3.0` `Docker`
- [Radicale](https://radicale.org/) - 简单的日历和联系人服务器，管理开销极低。 ([源代码](https://github.com/Kozea/Radicale)) `GPL-3.0` `Python/deb`
- [SabreDAV](https://sabre.io/) - 开源的 CardDAV、CalDAV 和 WebDAV 框架与服务器。 ([源代码](https://github.com/sabre-io/dav)) `MIT` `PHP`
- [Xandikos](https://github.com/jelmer/xandikos) - 开源的CardDAV和CalDAV服务器，具有最小的管理开销，支持Git存储后端。 `GPL-3.0` `Python/deb`
- [Zensical](https://zensical.org/docs/) - 跨平台日历和联系人同步服务。 ([源代码](https://github.com/zensical/zensical)) `GPL-3.0` `Docker`


### 日志管理

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

日志管理工具：收集、解析、可视化等。

- [AdventureLog](https://adventurelog.app) - 旅行追踪与行程规划工具。 ([演示](https://demo.adventurelog.app/signup), [源代码](https://github.com/seanmorley15/AdventureLog)) `GPL-3.0` `Docker`
- [BroadcastChannel](https://memo.miantiao.me) - 集中式日志采集、分析和可视化平台。 ([源代码](https://github.com/miantiao-me/BroadcastChannel)) `GPL-3.0` `Docker`
- [Cloudlog](https://magicbug.co.uk/cloudlog/) - 随时随地记录你的业余无线电联络。 ([源代码](https://github.com/magicbug/cloudlog)) `MIT` `PHP/Docker`
- [Dozzle](https://dozzle.dev/) - Docker 容器的实时日志查看器，轻量级 Web 界面。 ([源代码](https://github.com/amir20/dozzle)) `GPL-3.0` `Docker`
- [Emoncms](https://emoncms.org) - 集中式日志采集、分析和可视化平台。 ([源代码](https://github.com/emoncms/emoncms)) `GPL-3.0` `Docker`
- [Fail2Ban-Report](https://github.com/SubleXBle/Fail2Ban-Report) - Fail2Ban-Report 是一个自托管的  应用。 `Apache-2.0` `Docker`
- [Fluentd](https://www.fluentd.org/) - 统一日志层的数据收集器。 ([源代码](https://github.com/fluent/fluentd)) `Apache-2.0` `Ruby`
- [Flume](https://flume.apache.org/) - 高效收集、聚合和传输大量日志数据的分布式、可靠服务。 ([源代码](https://github.com/apache/flume)) `Apache-2.0` `Java`
- [Graylog](https://www.graylog.org) - 集中式日志管理平台，支持实时日志采集、搜索、分析和告警。 ([源代码](https://github.com/Graylog2/graylog2-server)) `GPL-3.0` `Docker`
- [Hollo](https://docs.hollo.social/) - 集中式日志采集、分析和可视化平台。 ([源代码](https://github.com/fedify-dev/hollo)) `GPL-3.0` `Docker`
- [Immich Drop](https://github.com/Nasogaa/immich-drop) - 身份认证和访问控制解决方案。 `GPL-3.0` `Docker`
- [jetlog](https://github.com/pbogre/jetlog) - 个人飞行跟踪器和查看器。 `GPL-2.0` `Docker`
- [Kubetail](https://www.kubetail.com) - 容器化部署和管理工具。 AI 驱动的智能应用和智能体平台。 ([源代码](https://github.com/kubetail-org/kubetail)) `GPL-3.0` `Docker`
- [Live Blog](https://www.sourcefabric.org/software/liveblog) - 集中式日志采集、分析和可视化平台。 ([源代码](https://github.com/liveblog/liveblog)) `GPL-3.0` `Docker`
- [Logchef](https://logchef.app/) - 轻量级, single-binary log 分析 界面 for ClickHouse, focused on 高性能 querying and 可视化。 ([源代码](https://github.com/mr-karan/logchef)) `GPL-3.0` `Go`
- [Logdy](https://logdy.dev) - 集中式日志采集、分析和可视化平台。 ([源代码](https://github.com/logdyhq/logdy-core)) `Apache-2.0` `Docker`
- [Loki](https://grafana.com/oss/loki/) - 日志聚合系统，设计用于存储和查询所有应用和基础设施的日志。 ([源代码](https://github.com/grafana/loki)) `AGPL-3.0` `Go`
- [LubeLogger](https://lubelogger.com) - 基于 Web 的车辆维护与燃油里程追踪工具。 ([演示](https://github.com/hargata/lubelog?tab=readme-ov-file#demo), [源代码](https://github.com/hargata/lubelog)) `MIT` `Docker/K8S/C#`
- [Mbin](https://joinmbin.org) - 集中式日志采集、分析和可视化平台。 ([源代码](https://github.com/MbinOrg/mbin)) `GPL-3.0` `Docker`
- [Openchangelog](https://openchangelog.com) - 集中式日志采集、分析和可视化平台。 ([源代码](https://github.com/JonasHiltl/openchangelog)) `GPL-3.0` `Docker`
- [Panora](https://panora.dev) - 集中式日志采集、分析和可视化平台。 ([源代码](https://github.com/panoratech/Panora)) `Apache-2.0` `Docker`
- [Parseable](https://parseable.com) - Parseable 是一个自托管的  应用。 ([源代码](https://github.com/parseablehq/parseable)) `GPL-3.0` `Docker`
- [reaction](https://reaction.ppom.me/) - 轻量级守护进程，扫描程序输出中的重复模式并自动采取相应措施。 ([源代码](https://framagit.org/ppom/reaction)) `AGPL-3.0` `Rust`
- [rsyslog](https://www.rsyslog.com/) - 超快的日志处理系统。 ([源代码](https://github.com/rsyslog/rsyslog)) `GPL-3.0` `C`
- [SmokePing](https://http://www.smokeping.org) - 服务器和服务的监控与告警平台。 ([源代码](https://github.com/oetiker/SmokePing)) `GPL-3.0` `Docker`
- [Synology Torrserver](https://github.com/vladlenas/Synology-TorrServer) - 集中式日志采集、分析和可视化平台。 `MIT` `Docker`
- [Tootik](https://github.com/dimkr/tootik) - 集中式日志采集、分析和可视化平台。 `GPL-3.0` `Docker`
- [Vector](https://vector.dev) - 高性能可观测性数据管道，采集、转换和转发日志和指标。 ([源代码](https://github.com/vectordotdev/vector)) `GPL-3.0` `Docker`
- [Wavelog](https://www.wavelog.org) - 针对业余无线电爱好者的基于 Web 的日志软件。提供增强的 QSO 日志记录、统计信息和地图功能。 ([演示](https://demo.wavelog.org), [源代码](https://github.com/wavelog/wavelog)) `MIT` `PHP/Docker`


### 时间服务器

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

时间同步服务器与客户端（NTP、PTP、Roughtime）

- [Chrony](https://chrony-project.org/) - 功能全面的网络时间协议（NTP）实现。 ([源代码](https://gitlab.com/chrony/chrony)) `GPL-2.0` `C`
- [NTPsec](https://www.ntpsec.org/) - 基于 NTP Classic 衍生的安全、加固且经过改进的网络时间协议实现。 ([源代码](https://gitlab.com/NTPsec/ntpsec)) `BSD-2-Clause` `C`
- [OpenNTPD](https://www.openntpd.org/) - 免费、易用的网络时间协议实现。 ([源代码](https://github.com/openntpd-portable/openntpd-openbsd/)) `ISC` `C`
- [Roughenough](https://github.com/int08h/roughenough) - Roughtime 安全时间同步客户端和服务器。 `MIT/Apache-2.0` `Rust`
- [Statime](https://github.com/pendulum-project/statime) - 用 Rust 实现的精确时间协议（PTP）。 `MIT/Apache-2.0` `Rust`


### 服务发现

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[服务发现](https://en.wikipedia.org/wiki/Service_discovery) 是指在计算机网络中自动检测设备和服务的过程。

- [Consul](https://www.consul.io/) - Consul 是一个用于服务发现、监控和配置的工具。 ([源代码](https://github.com/hashicorp/consul)) `MPL-2.0` `Go`
- [etcd](https://etcd.io/) - 分布式 K/V 存储，通过 SSL PKI 认证和 REST HTTP API 提供共享配置与服务发现。 ([源代码](https://github.com/etcd-io/etcd)) `Apache-2.0` `Go`
- [ZooKeeper](https://zookeeper.apache.org/) - ZooKeeper 是一个集中式服务，用于维护配置信息、命名、分布式同步和组服务。 ([源代码](https://github.com/apache/zookeeper)) `Apache-2.0` `Java/C++`


### 构建工具

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

构建和软件组织工具。

- [EasyBuild](https://easybuild.io/) - EasyBuild 以高效的方式为高性能计算（HPC）系统构建软件和模块文件。 ([源代码](https://github.com/easybuilders/easybuild-easyconfigs)) `GPL-2.0` `Python`
- [Environment Modules](https://modules.readthedocs.io/) - Environment Modules 通过 modulefiles 动态修改用户环境。 ([源代码](https://github.com/cea-hpc/modules)) `GPL-2.0` `Tcl`
- [Lmod](https://www.tacc.utexas.edu/research-development/tacc-projects/lmod) - 基于 Lua 的模块系统，轻松处理 MODULEPATH 层级问题。 ([源代码](https://github.com/TACC/Lmod)) `MIT` `Lua`
- [Spack](https://spack.io/) - 灵活的软件包管理器，支持多版本、多配置、多平台和多编译器。 ([源代码](https://github.com/spack/spack)) `MIT/Apache-2.0` `Python`


### 档案和数字保存

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

数字[存档](https://en.wikipedia.org/wiki/Archival_science)和[保存](https://en.wikipedia.org/wiki/Digital_preservation)软件。

_相关: [备份](#备份), [内容管理系统（CMS）](#内容管理系统（cms）)_

_另见: [awesome-web-archiving](https://github.com/iipc/awesome-web-archiving)_

- [ArchiveBox](https://archivebox.io/) - 从你的书签、浏览历史、RSS 源或其他来源创建网站的 HTML 和截图存档（Wayback Machine 的替代方案）。 ([源代码](https://github.com/ArchiveBox/ArchiveBox)) `MIT` `Python/Docker`
- [ArchivesSpace](https://archivesspace.org/) - 用于管理和提供对档案、手稿和数字对象的 Web 访问的档案信息管理应用程序。 ([演示](https://archivesspace.org/application/sandbox), [源代码](https://github.com/archivesspace/archivesspace)) `ECL-2.0` `Ruby`
- [Bichon](https://github.com/rustmailer/bichon) - 电子邮件归档服务器，可从 IMAP 账户同步邮件并建立全文搜索索引，提供 REST API，无需外部数据库，内置支持多账户的 WebUI。 `AGPL-3.0` `Rust/Docker`
- [bitmagnet](https://bitmagnet.io) - BitTorrent 索引器、DHT 爬虫、内容分类器和带有 Web UI、GraphQL API 及 Servarr 集成的种子搜索引擎。 ([源代码](https://github.com/bitmagnet-io/bitmagnet)) `MIT` `Go/Docker`
- [CKAN](https://ckan.org) - 构建开放数据网站。 ([源代码](https://github.com/ckan/ckan)) `AGPL-3.0` `Python`
- [Collective Access - Providence](https://collectiveaccess.org/) - 高度可配置的基于Web的框架，用于管理、描述和发现数字和物理收藏，支持各种元数据标准、数据类型和媒体格式。 ([源代码](https://github.com/collectiveaccess/providence)) `GPL-3.0` `PHP`
- [Eonvelope](https://dacid99.gitlab.io/eonvelope) - 一款电子邮件归档软件，可让您将邮件无限期保存。 ([源代码](https://gitlab.com/dacid99/eonvelope)) `AGPL-3.0` `K8S/Docker`
- [Ganymede](https://github.com/Zibbp/ganymede) `⚠` - Twitch VOD 和直播流归档平台。为每个归档包含渲染的聊天记录。 `GPL-3.0` `Docker`
- [mail-archiver](https://github.com/s1t5/mail-archiver) - 用于归档、搜索和导出多账户邮件的 Web 应用（支持 IMAP、M365 或导入方式）。提供文件夹同步、附件支持、邮箱迁移和仪表板功能。 `GPL-3.0` `Docker`
- [Omeka S](https://omeka.org/s/) - 面向希望将数字文化遗产馆藏与其他在线资源相连接的机构的下一代 Web 发布平台。 ([源代码](https://github.com/omeka/omeka-s)) `GPL-3.0` `Node.js`
- [Open Archiver](https://openarchiver.com/) - 具有全文搜索和电子发现搜索功能的电子邮件归档解决方案。 ([演示](https://github.com/LogicLabs-OU/OpenArchiver?tab=readme-ov-file#-live-demo), [源代码](https://github.com/LogicLabs-OU/OpenArchiver)) `AGPL-3.0` `Docker`
- [Piler](https://www.mailpiler.org/) - 功能丰富的电子邮件归档解决方案。 ([源代码](https://github.com/jsuto/piler/)) `GPL-3.0` `C/Docker/deb`
- [Wallabag](https://www.wallabag.org) - 将文章保存下来稍后阅读的 Web 应用（前身为 Poche），并提升可读性。 ([源代码](https://github.com/wallabag/wallabag)) `MIT` `PHP`
- [Wayback](https://github.com/wabarc/wayback) - 用于将网页存档到Internet Archive、archive.today、IPFS和本地文件系统的自托管工具包。 `GPL-3.0` `Go`


### 流媒体

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[流媒体](https://en.wikipedia.org/wiki/Streaming_media)是以连续的方式从源头传递和消费的多媒体，网络元素中几乎没有或没有中间存储。

**请访问 [流媒体 - 音频流媒体](#流媒体 - 音频流媒体), [流媒体 - 多媒体流媒体](#流媒体 - 多媒体流媒体), [流媒体 - 视频流媒体](#流媒体 - 视频流媒体), [媒体管理](#媒体管理)**

_另见: [流媒体系统列表 - Wikipedia](https://en.wikipedia.org/wiki/List_of_streaming_media_systems), [流媒体系统比较 - Wikipedia](https://en.wikipedia.org/wiki/Comparison_of_streaming_media_systems)_



### 流媒体 - 多媒体流媒体

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[多媒体](https://en.wikipedia.org/wiki/Multimedia)流媒体工具和软件。

_相关: [流媒体 - 视频流媒体](#流媒体---视频流媒体), [流媒体 - 音频流媒体](#流媒体---音频流媒体), [媒体管理](#媒体管理)_

- [ClipBucket](https://clipbucket.fr/) - 在几分钟内启动自己的视频分享网站（YouTube/Netflix 克隆）。 ([演示](https://demo.clipbucket.oxygenz.fr/), [源代码](https://github.com/MacWarrior/clipbucket-v5)) `AAL` `Docker/PHP`
- [cmyflix](https://github.com/farfalleflickan/cmyflix) - 简洁的 Plex/Jellyfin 替代品，用于视频流传输。 `AGPL-3.0` `C/deb`
- [Gerbera](https://gerbera.io/) - UPnP 媒体服务器，可让您在家庭网络中流式传输数字媒体，并在各种兼容 UPnP 的设备上收听/观看。 ([源代码](https://github.com/gerbera/gerbera)) `GPL-2.0` `Docker/deb/C++`
- [Icecast 2](https://icecast.org) - 流媒体音频/视频服务器，可用于创建互联网广播电台或私人运行的点唱机等多种应用。 ([源代码](https://gitlab.xiph.org/xiph/icecast-server), [客户端](https://icecast.org/apps/)) `GPL-2.0` `C`
- [Jellyfin](https://jellyfin.org) - 音频、视频、图书、漫画和照片的媒体服务器，具有时尚界面和强大的转码能力。几乎所有现代平台都有客户端，包括Roku、Android TV、iOS和Kodi。 ([演示](https://demo.jellyfin.org/stable), [源代码](https://github.com/jellyfin/jellyfin), [客户端](https://github.com/awesome-jellyfin/awesome-jellyfin)) `GPL-2.0` `C#/deb/Docker`
- [Karaoke Eternal](https://www.karaoke-eternal.com) - 举办令人惊叹的卡拉OK派对，每个人都可以轻松地从手机浏览器中查找并排队歌曲。播放器也完全基于浏览器，支持MP3+G、MP4和WebGL可视化。 ([源代码](https://github.com/bhj/KaraokeEternal)) `ISC` `Docker/Node.js`
- [Kodi](https://kodi.tv/) - 多媒体/娱乐中心，以前被称为 XBMC。适用于 Android、BSD、Linux、macOS、iOS 和 Windows。 ([源代码](https://github.com/xbmc/xbmc)) `GPL-2.0` `C++/deb`
- [Kyoo](https://github.com/zoriya/kyoo) - 创新的媒体浏览器，设计用于无缝流媒体播放动漫、系列和电影，提供动态转码、自动观看历史记录和智能元数据检索等高级功能。 ([演示](https://kyoo.zoriya.dev)) `GPL-3.0` `Docker`
- [MediaMTX](https://mediamtx.org) - 开箱即用、零依赖的实时媒体服务器与代理，支持通过 SRT、WebRTC、RTSP、RTMP、HLS、MPEG-TS、RTP 发布、读取、录制、回放和路由音视频流。 ([源代码](https://github.com/bluenviron/mediamtx), [客户端](https://mediamtx.org/docs/kickoff/introduction)) `MIT` `Go/Docker`
- [Meelo](https://github.com/Arthi-chaud/Meelo) - 面向收藏家和音乐狂热者的个人音乐服务器。 `GPL-3.0` `Docker`
- [MistServer](https://mistserver.org/) - 适用于任何设备和格式的公共领域流媒体服务器。 ([源代码](https://github.com/DDVTECH/mistserver)) `Unlicense` `C++`
- [NymphCast](http://nyanko.ws/nymphcast.php) - 将您选择的支持Linux的硬件转换为电视或音响的音频和视频源（替代品Chromecast）。 ([源代码](https://github.com/MayaPosch/NymphCast)) `BSD-3-Clause` `C++`
- [RelayTV](https://relaytv.app) - 将连接电视的 Linux 主机变成本地播放端点。可从手机发送链接、浏览 Jellyfin 或 Emby 媒体库、播放 IPTV 频道，并通过 Home Assistant 或 HTTP 控制播放（Chromecast 的替代品）。 ([源代码](https://github.com/mcgeezy/relaytv), [客户端](https://github.com/mcgeezy/relaytv-android)) `GPL-3.0` `Docker`
- [Rygel](https://gnome.pages.gitlab.gnome.org/rygel/) - UPnP AV 媒体服务器，可轻松共享音频、视频和图片。媒体播放器软件可通过 Rygel 变为 MediaRenderer，并可被 UPnP 或 DLNA 控制器远程控制。 ([源代码](https://gitlab.gnome.org/GNOME/rygel/)) `LGPL-2.1` `C`
- [Stash](https://stashapp.cc) - 一个基于Web的成人媒体库组织器和播放器，具有自动标记和元数据抓取支持。 ([源代码](https://github.com/stashapp/stash)) `AGPL-3.0` `Docker/Go`
- [µStreamer](https://github.com/pikvm/ustreamer) - 轻量级且非常快速的服务器，用于从任何V4L2设备向网络传输MJPEG视频。 `GPL-3.0` `C/deb`
- [üWave](https://u-wave.net/) `⚠` - 自托管的协作式听歌平台。用户轮流播放来自各种媒体源（如YouTube和SoundCloud）的媒体内容，包括歌曲、演讲、游戏视频或其他任何内容。 ([演示](https://wlk.yt/), [源代码](https://github.com/u-wave)) `MIT` `Node.js`


### 流媒体 - 视频流媒体

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[视频](https://en.wikipedia.org/wiki/Video)流媒体工具和软件。

_相关: [视频监控](#视频监控), [流媒体 - 多媒体流媒体](#流媒体---多媒体流媒体), [相册](#相册), [媒体管理](#媒体管理)_

- [Agregarr](https://github.com/agregarr/agregarr) - Agregarr is a Plex Collections 管理器 that keeps your Home and Recommended fresh by frequently updating it with collections from various sources。 `GPL-3.0` `TypeScript`
- [Aurral](https://aurral.org) - The best in 开源 音乐 discovery. ([源代码](https://github.com/lklynet/aurral)) `GPL-3.0` `JavaScript`
- [AuthPortal](https://github.com/modom-ofn/auth-portal) - 身份认证和访问控制解决方案。 HTTP 反向代理和流量管理工具。 `GPL-3.0` `Docker`
- [Bililiverecorder](https://github.com/BililiveRecorder/BililiveRecorder) - 录播姬 | mikufans 生放送录制。 `MIT` `C#`
- [Briefing](https://brie.fi/ng) - 即时通讯和社交平台。 ([源代码](https://github.com/holtwick/briefing)) `Apache-2.0` `Docker`
- [Cinephage](https://github.com/MoldyTaint/Cinephage) - The AIO solution to your 自托管 媒体 gathering needs。 `GPL-3.0` `TypeScript`
- [Cleanuparr](https://github.com/Cleanuparr/Cleanuparr) - Advanced 下载 管理器 for the Servarr ecosystem。 `GPL-3.0` `C#`
- [CouchTube](https://couchtube.fly.dev/) - 📺 A 自托管, YouTube based application that recreates the feel of a 电视剧 channel. CouchTube schedules YouTube 视频 playback dynamically from 用户-defined channel lists. 自定义, 分享, and submit JSON-based playlists to make CouchTube your own!。 ([源代码](https://github.com/ozencb/couchtube)) `GPL-3.0` `Go`
- [CyTube](https://github.com/calzoneman/sync) - 同步媒体、聊天等，支持任意数量的频道。 ([演示](https://cytu.be)) `MIT` `Node.js`
- [DeepSubX](https://github.com/garanda21/deepsubx) - DeepSubX 是一个自托管的  应用。 `GPL-3.0` `Docker`
- [Digicut](https://ladigitale.dev/digicut/) - 使用 FFMPEG.wasm 剪辑音频和视频文件（文档为法语）。 ([源代码](https://codeberg.org/ladigitale/digicut)) `AGPL-3.0` `Node.js`
- [Digimerge](https://ladigitale.dev/digimerge/) - 直接在浏览器中组装音频和视频文件（文档为法语）。 ([演示](https://ladigitale.dev/digimerge/), [源代码](https://codeberg.org/ladigitale/Digimerge)) `AGPL-3.0` `Node.js`
- [Digiview](https://ladigitale.dev/digiview/) `⚠` - 以无干扰的界面查看 YouTube 视频（法语文档）. ([演示](https://ladigitale.dev/digiview/), [源代码](https://codeberg.org/ladigitale/digiview)) `AGPL-3.0` `Node.js/PHP`
- [Dim](https://github.com/Dusk-Labs/dim) - Dim 是一个自托管的  应用。 `Apache-2.0` `Docker`
- [Dispatcharr](https://github.com/Dispatcharr/Dispatcharr) - Dispatcharr 是一个自托管的  应用。 `GPL-3.0` `Docker`
- [DVinyl](https://github.com/Kyonew/DVinyl) `⚠` - 面向实体介质（黑胶、CD、磁带、书籍、电影和电子游戏）的现代收藏管理工具。 `MIT` `Node.js/Docker`
- [Fireshare](https://fireshare.net) - 游戏服务器托管和管理平台。 ([源代码](https://github.com/ShaneIsrael/fireshare)) `GPL-3.0` `Docker`
- [Fladder](https://donutware.github.io/Fladder/) - Fladder 是一个自托管的  应用。 ([源代码](https://github.com/DonutWare/Fladder)) `GPL-3.0` `Docker`
- [Flox](https://simounet.github.io/flox/) - Flox 是一个自托管的  应用。 ([源代码](https://github.com/Simounet/flox)) `GPL-3.0` `Docker`
- [Frames](https://github.com/eleven-am/frames) - Frames 是一个自托管的  应用。 `MIT` `Docker`
- [Games on Whales](https://games-on-whales.github.io/wolf/stable/) - 容器化部署和管理工具。 游戏服务器托管和管理平台。 ([源代码](https://github.com/games-on-whales/wolf)) `GPL-3.0` `Docker`
- [Guardian](https://github.com/HydroshieldMKII/Guardian) - Guardian 是一个自托管的  应用。 `GPL-3.0` `Docker`
- [HomeTube](https://hometube.latentnoise.dev) `⚠` - 可将 1700 多个网站的视频和播放列表下载到 Plex 或 Jellyfin 媒体库的 Web 界面，支持质量选择、SponsorBlock 跳过赞助、字幕、片段裁剪和稳健的播放列表同步。 ([源代码](https://github.com/EgalitarianMonkey/hometube)) `AGPL-3.0` `Python/Docker`
- [Invidious](https://github.com/iv-org/invidious) `⚠` - 替代YouTube前端。 ([演示](https://docs.invidious.io/instances/)) `AGPL-3.0` `Docker/Crystal`
- [iSponsorBlockTV](https://github.com/dmunozv04/iSponsorBlockTV) `⚠` - 阻止和跳过赞助内容，同时在 YouTube 上静音和跳过广告。 `GPL-3.0` `Docker/Python`
- [Jellyfin Rewind](https://jellyfin-rewind.chaphasilor.xyz) - 开源媒体服务器。 ([源代码](https://github.com/Chaphasilor/jellyfin-rewind)) `GPL-3.0` `Docker`
- [Jellyswarrm](https://github.com/LLukas22/Jellyswarrm) - 将你的所有 Jellyfin 服务器汇聚在一起。 `GPL-3.0` `Rust`
- [Jellysweep](https://github.com/jon4hz/jellysweep) - 🧹 Jellysweep is a smart cleanup 工具 for your Jellyfin 媒体 服务器。 `GPL-3.0` `Go`
- [LANCommander](https://lancommander.app) - 游戏服务器托管和管理平台。 ([源代码](https://github.com/LANCommander/LANCommander)) `GPL-3.0` `Docker`
- [Livego](https://github.com/gwuhaolin/livego) - Live 视频 流媒体 服务器 in golang。 `MIT` `Go`
- [Loops](https://joinloops.org) - The federated short 视频 sharing platform. ([源代码](https://github.com/joinloops/loops-server)) `GPL-3.0` `PHP`
- [m3u-editor](https://github.com/m3ue/m3u-editor) - m3u-editor 是一个自托管的  应用。 `GPL-3.0` `Docker`
- [Maintainerr](https://maintainerr.info) - 基于规则的媒体库维护工具，为 Plex、Jellyfin 和 Emby 自动清理媒体。 ([源代码](https://github.com/Maintainerr/Maintainerr)) `MIT` `Docker/K8S`
- [Materialious](https://materialio.us) - Materialious 是一个自托管的  应用。 ([源代码](https://github.com/Materialious/Materialious)) `GPL-3.0` `Docker`
- [MediaCMS](https://mediacms.io) - 现代化、功能完善的开源视频与媒体 CMS，基于 Python/Django/React 开发，提供 REST API。 ([源代码](https://github.com/mediacms-io/mediacms)) `AGPL-3.0` `Python/Docker`
- [Medialytics](https://github.com/Drewpeifer/medialytics) - Medialytics 是一个自托管的  应用。 `GPL-3.0` `Docker`
- [MediaLyze](https://www.medialyze.app) - MediaLyze 是一个自托管的  应用。 ([源代码](https://github.com/frederikemmer/MediaLyze)) `GPL-3.0` `Docker`
- [MediaManager](https://github.com/maxdorninger/MediaManager) - MediaManager 是一个自托管的  应用。 `GPL-3.0` `Docker`
- [Meet](https://visio.numerique.gouv.fr) - 即时通讯和社交平台。 ([源代码](https://github.com/suitenumerique/meet)) `GPL-3.0` `Docker`
- [Mydia](https://github.com/getmydia/mydia) - Mydia 是一个自托管的  应用。 `GPL-3.0` `Docker`
- [nodecast-tv](https://github.com/technomancer702/nodecast-tv) - nodecast-tv 是一个自托管的  应用。 `GPL-3.0` `Docker`
- [Nzb DAV](https://github.com/nzbdav-dev/nzbdav) - Nzb DAV 是一个自托管的  应用。 `GPL-3.0` `Docker`
- [Omoide](https://github.com/EinAeffchen/Omoide) - AI 驱动的智能应用和智能体平台。 电子书和阅读管理平台。 `GPL-3.0` `Docker`
- [OpenCut](https://opencut.app) - OpenCut 是一个自托管的  应用。 ([源代码](https://github.com/OpenCut-app/OpenCut)) `GPL-3.0` `Docker`
- [OpenTogetherTube](https://opentogethertube.com) - OpenTogetherTube 是一个自托管的  应用。 ([源代码](https://github.com/dyc3/opentogethertube)) `GPL-3.0` `Docker`
- [OvenMediaEngine](https://github.com/OvenMediaLabs/OvenMediaEngine) - 具有亚秒级延迟的流媒体服务器。 ([演示](https://demo.ovenplayer.com)) `AGPL-3.0` `C++/Docker`
- [Owncast](https://owncast.online/) - 去中心化的单用户实时视频流和聊天服务器，用于运行类似于主流选项的自己的实时流。 ([源代码](https://github.com/owncast/owncast)) `MIT` `Go`
- [PASTA](https://www.pastatool.com) - PASTA 是一个自托管的  应用。 ([源代码](https://github.com/cglatot/pasta)) `GPL-3.0` `Docker`
- [PeerTube](https://joinpeertube.org/en/) - 使用P2P（BitTorrent）直接在Web浏览器中进行的分散式视频流平台。 ([源代码](https://github.com/Chocobozzz/PeerTube)) `AGPL-3.0` `Node.js`
- [Petio](https://petio.tv) - Petio 是一个自托管的  应用。 ([源代码](https://github.com/petio-team/petio)) `MIT` `Docker`
- [Piped](https://piped.video) - 注重隐私的 YouTube 前端，无广告和数据追踪。 ([源代码](https://github.com/TeamPiped/Piped)) `GPL-3.0` `Docker`
- [Pixelfin](https://github.com/nothing2obvi/pixelfin) - Pixelfin 是一个自托管的  应用。 `GPL-3.0` `Docker`
- [Plex Rewind](https://github.com/RaunoT/plex-rewind) - Plex Rewind 是一个自托管的  应用。 `GPL-3.0` `Docker`
- [Posteria](https://posteria.app) - Posteria 是一个自托管的  应用。 ([源代码](https://github.com/jeremehancock/Posteria)) `GPL-3.0` `Docker`
- [RadaRec](https://github.com/TheWicklowWolf/RadaRec) - RadaRec 是一个自托管的  应用。 `GPL-3.0` `Docker`
- [Rapidbay](https://github.com/hauxir/rapidbay/) - 支持在浏览器或 Chromecast/AppleTV/智能电视中搜索和播放种子视频的流媒体服务/种子客户端。 `MIT` `Python/Docker`
- [Reiverr](https://github.com/aleksilassila/reiverr) - 数据库管理和查询工具。 `MIT` `Docker`
- [Restreamer](https://datarhei.github.io/restreamer/) - 无需流媒体服务商，即可在你的网站上访问 H.264 实时视频流。 ([源代码](https://github.com/datarhei/restreamer)) `Apache-2.0` `Node.js/Docker`
- [Riven](https://riven.tv) - Riven 是一个自托管的  应用。 ([源代码](https://github.com/rivenmedia/riven)) `GPL-3.0` `Docker`
- [Seanime](https://seanime.app) - Seanime 是一个自托管的  应用。 ([源代码](https://github.com/5rahim/seanime)) `GPL-3.0` `Docker`
- [SeerrBridge](https://soluify.com) - SeerrBridge 是一个自托管的  应用。 ([源代码](https://github.com/Woahai321/SeerrBridge)) `Apache-2.0` `Docker`
- [SRS](https://ossrs.io/) - 一个简单、高效和实时的视频服务器，支持RTMP、WebRTC、HLS、HTTP-FLV和SRT。 ([源代码](https://github.com/ossrs/srs)) `MIT` `Docker/C++`
- [Streamystats](https://github.com/fredrikburmester/streamystats) - Streamystats 是一个自托管的  应用。 `GPL-3.0` `Docker`
- [Subatic](https://subatic.com) - Subatic 是一个自托管的  应用。 ([源代码](https://github.com/orthdron/subatic)) `GPL-3.0` `Docker`
- [SuggestArr](https://giuseppe99barchetta.github.io/SuggestArr/) - SuggestArr 是一个自托管的  应用。 ([源代码](https://github.com/giuseppe99barchetta/SuggestArr)) `GPL-3.0` `Docker`
- [SyncTube](https://github.com/RblSb/SyncTube) - 轻量级且非常简单设置的 CyTube 替代方案，用于与朋友一起观看视频和聊天。 `MIT` `Node.js/Haxe`
- [Tiramisu](https://github.com/MrRobotoGit/tiramisu) - 带 FUSE 虚拟文件系统的 BitTorrent 引擎，可将种子内容直接流式传输到 Plex/Jellyfin 而无需下载（Real-Debrid 的替代品）。 `GPL-2.0` `Go/Docker`
- [Tracearr](https://www.tracearr.com) - Tracearr 是一个自托管的  应用。 ([源代码](https://github.com/connorgallopo/Tracearr)) `GPL-3.0` `Docker`
- [Trackly](https://github.com/7eventy7/trackly) - Trackly 是一个自托管的  应用。 `GPL-3.0` `Docker`
- [Trailarr](https://nandyalu.github.io/trailarr/) - Trailarr 是一个自托管的  应用。 ([源代码](https://github.com/nandyalu/trailarr)) `GPL-3.0` `Docker`
- [Tube Archivist](https://tubearchivist.com/) `⚠` - 整理、搜索和享受您的YouTube收藏。通过元数据索引和用户友好的界面订阅、下载和跟踪已观看内容。 ([源代码](https://github.com/tubearchivist/tubearchivist), [客户端](https://docs.tubearchivist.com/faq/#how-do-i-import-my-videos-to-emby-plex-jellyfin-kodi)) `GPL-3.0` `Docker`
- [Tube](https://git.mills.io/prologic/tube) - 类似 Youtube（_无审查且不含您不需要的功能！_）的视频共享应用，使用 Go 编写，还支持自动转码为 MP4 H.265 AAC、多个合集和 RSS 订阅。 `MIT` `Go`
- [Tunarr](https://tunarr.com/) - Tunarr 是一个自托管的  应用。 ([源代码](https://github.com/chrisbenincasa/tunarr)) `GPL-3.0` `Docker`
- [TVHeadend](https://tvheadend.org) - TVHeadend 是一个自托管的  应用。 ([源代码](https://github.com/tvheadend/tvheadend)) `GPL-3.0` `Docker`
- [Unpackerr](https://unpackerr.zip) - Unpackerr 是一个自托管的  应用。 ([源代码](https://github.com/Unpackerr/unpackerr)) `GPL-3.0` `Docker`
- [VideoLAN Client (VLC)](https://www.videolan.org/) - 跨平台的多媒体播放器客户端和服务器，支持大多数多媒体文件以及DVD、音频CD、VCD和各种流媒体协议。 ([源代码](https://code.videolan.org/videolan/vlc)) `GPL-2.0` `C/deb`
- [ViniPlay](https://github.com/ardoviniandrea/ViniPlay) - ViniPlay 是一个自托管的  应用。 `Apache-2.0` `Docker`
- [WatchState](https://github.com/arabcoders/watchstate) - WatchState 是一个自托管的  应用。 `GPL-3.0` `Docker`
- [Youlag](https://github.com/civilblur/youlag) - RSS 订阅和新闻阅读器。 `GPL-3.0` `Docker`
- [YT-DLP Web Player](https://github.com/Matszwe02/ytdlp_web_player) - YT-DLP Web Player 是一个自托管的  应用。 `GPL-3.0` `Docker`


### 流媒体 - 音频流媒体

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[音频](https://en.wikipedia.org/wiki/Audio)流媒体工具和软件。

_相关: [媒体管理](#媒体管理)_

- [Airsonic Advanced](https://github.com/airsonic-advanced/airsonic-advanced) - 音乐流媒体服务器，兼容 Subsonic 客户端。 `MIT` `Docker`
- [Algermusicplayer](https://github.com/algerkong/AlgerMusicPlayer) - 一个第三方音乐播放器、本地服务、桌面歌词、音乐下载、远程控制。 `MIT` `TypeScript`
- [Ampache](https://ampache.org/) - Web 基础的音频/视频流应用。 ([演示](https://play.dogmazic.net/), [源代码](https://github.com/ampache/ampache)) `AGPL-3.0` `PHP`
- [Auddly Server](https://github.com/Wellenline/auddly-server) - 简单 自托管 音乐 流媒体 服务器。 `MIT` `TypeScript/Docker`
- [AudioBookRequest](https://github.com/markbeep/AudioBookRequest/wiki/) - Minimal and 轻量级 audiobook request 管理/wishlist for Plex/Audiobookshelf/Jellyfin。 ([源代码](https://github.com/markbeep/AudioBookRequest)) `GPL-3.0` `Python`
- [Audiobookshelf App](https://github.com/advplyr/audiobookshelf-app) - 自托管有声书和播客服务器。 `MIT` `Docker`
- [Audiobookshelf](https://www.audiobookshelf.org/) - 有声书和播客服务器。支持所有音频格式流式播放，跨设备同步进度。配有开源 Android 和 iOS 应用。 ([源代码](https://github.com/advplyr/audiobookshelf), [客户端](https://github.com/advplyr/audiobookshelf-app)) `GPL-3.0` `Docker/deb/Node.js`
- [Audioserve](https://github.com/izderadicka/audioserve) - 简单的个人服务器，用于从目录中提供音频文件（有声书、音乐、播客等）。专注于简单性，支持在客户端之间同步播放位置。 `MIT` `Rust`
- [AzuraCast](https://www.azuracast.com/) - 现代且易用的网络电台管理套件。 ([源代码](https://github.com/AzuraCast/AzuraCast)) `Apache-2.0` `Docker`
- [Beets](https://beets.io/) - 音乐库管理器和MusicBrainz标签编辑器（命令行和Web界面）。 ([源代码](https://github.com/beetbox/beets)) `MIT` `Python/deb`
- [Black Candy](https://github.com/blackcandy-org/blackcandy) - 音乐流媒体服务器。 `MIT` `Docker/Ruby`
- [BotWave](https://botwave.dpip.lol) - 基于服务端-客户端架构的 FM 广播系统，可远程管理多个树莓派发射器。 ([源代码](https://github.com/dpipstudio/botwave)) `GPL-3.0` `Python`
- [Diosic](https://github.com/Reknij/diosic) - Diosic 是一个自托管的  应用。 `MIT` `Docker`
- [DroppedNeedle](https://musicseerr.com/) - DroppedNeedle 是一个自托管的  应用。 ([源代码](https://github.com/DroppedNeedle/DroppedNeedle)) `GPL-3.0` `Docker`
- [Ersatztv](https://github.com/jasongdove/ErsatzTV) - Ersatztv 是一个自托管的  应用。 `MIT` `Docker`
- [Explo](https://github.com/LumePart/Explo) - Explo 是一个自托管的  应用。 `GPL-3.0` `Docker`
- [Fast Music Remover](https://github.com/omeryusufyagci/fast-music-remover) - Fast Music Remover 是一个自托管的  应用。 `MIT` `Docker`
- [Feishin](https://github.com/jeffvli/feishin) - Feishin 是一个自托管的  应用。 `MIT` `Docker`
- [Funkwhale](https://dev.funkwhale.audio/funkwhale) - 现代、基于Web、友好、多用户和免费的音乐服务器。 `BSD-3-Clause` `Python`
- [gonic](https://github.com/sentriz/gonic) - 轻量级音乐流媒体服务器。兼容Subsonic。 `GPL-3.0` `Go/Docker`
- [koel](https://koel.dev/) - 个人音乐流媒体服务器，运行良好。 ([演示](https://demo.koel.dev/), [源代码](https://github.com/koel/koel)) `MIT` `PHP`
- [Koito](https://koito.io) - Koito is a 现代化, themeable scrobbler that you can use with any program that scrobbles to a custom ListenBrainz URL。 ([源代码](https://github.com/gabehf/Koito)) `GPL-3.0` `Go/Docker`
- [LibreTime](https://libretime.org) - 网络广播流媒体电台（[Airtime](https://github.com/sourcefabric/Airtime) 的分支）。 ([源代码](https://github.com/LibreTime/libretime)) `AGPL-3.0` `Docker/PHP`
- [Listenarr](https://getlistenarr.com) - Listenarr automates audiobook collection 管理 similar to Sonarr or Radarr, but for audiobooks. It can 搜索, 下载, and organize your 库 automatically using metadata from Audible and other sources. ([源代码](https://github.com/Listenarrs/Listenarr)) `GPL-3.0` `C#`
- [LMS](https://github.com/epoupon/lms) - 通过 Web 界面访问自己的音乐。 `GPL-3.0` `Docker/deb/C++`
- [Lx Music Sync Server](https://github.com/lyswhut/lx-music-sync-server) - Lx Music Sync Server 是一个自托管的  应用。 `MIT` `Docker`
- [Lyrion Music Server](https://lyrion.org/) - 服务器软件，可控制各种 Squeezebox/Slim Devices 音频播放器及兼容硬件（前身为 Logitech Media Server）。 ([源代码](https://github.com/lms-community/slimserver), [客户端](https://lyrion.org/extensions/applications/)) `GPL-2.0` `deb/Docker/Perl`
- [Maloja](https://maloja.krateng.ch) - 数据库管理和查询工具。 ([源代码](https://github.com/krateng/maloja)) `MIT` `Docker`
- [Melody](https://github.com/foamzou/melody) - Melody 是一个自托管的  应用。 `MIT` `Docker`
- [Metadata Remote](https://github.com/wow-signal-dev/metadata-remote) - Metadata Remote 是一个自托管的  应用。 `Apache-2.0` `Docker`
- [MinusPod](https://github.com/ttlequals0/MinusPod) - MinusPod 是一个自托管的  应用。 `GPL-3.0` `Docker`
- [moOde Audio](https://moodeaudio.org/) - 高保真音乐播放，适用于出色的 Raspberry Pi 单板计算机系列。 ([源代码](https://github.com/moode-player/moode)) `GPL-3.0` `PHP`
- [Moodist](https://github.com/remvze/moodist) - Moodist 是一个自托管的  应用。 `GPL-3.0` `Docker`
- [Mopidy](https://docs.mopidy.com/) `⚠` - 可扩展的音乐服务器。提供 mpd API 的超集，以及与 Spotify、SoundCloud 等第三方服务的集成。 ([源代码](https://github.com/mopidy/mopidy)) `Apache-2.0` `Python/deb`
- [mpd](https://www.musicpd.org/) - 远程播放音乐、流式传输音乐、处理和组织播放列表的守护进程。有许多可用的客户端。 ([源代码](https://github.com/MusicPlayerDaemon/MPD), [客户端](https://www.musicpd.org/clients/)) `GPL-2.0` `C++`
- [mStream](https://mstream.io/) - 具有 GUI 管理工具的音乐流媒体服务器。支持 Mac、Windows 和 Linux。 ([源代码](https://github.com/IrosTheBeggar/mStream)) `GPL-3.0` `Node.js`
- [multi-scrobbler](https://foxxmd.github.io/multi-scrobbler) - 将多个来源的播放记录到多个 scrobbling 服务中。 ([源代码](https://github.com/FoxxMD/multi-scrobbler)) `MIT` `Node.js/Docker`
- [Music Assistant](https://music-assistant.io) - 统一管理和控制多个音乐库和播放设备的平台。 ([源代码](https://github.com/music-assistant/server)) `GPL-3.0` `Docker`
- [Music Tag Web](https://github.com/xhongc/music-tag-web) - Music Tag Web 是一个自托管的  应用。 `MIT` `Docker`
- [Music](https://github.com/Sherlockouo/music) - Music 是一个自托管的  应用。 `MIT` `Docker`
- [Musiccard](https://github.com/aidaox/MusicCard) - Musiccard 是一个自托管的  应用。 `MIT` `Docker`
- [Musicn](https://github.com/zonemeen/musicn) - Musicn 是一个自托管的  应用。 `MIT` `Docker`
- [musikcube](https://github.com/clangen/musikcube) - 具有 Linux/macOS/Windows/Android 客户端的音频流媒体服务器。 `BSD-3-Clause` `C++/deb`
- [Navidrome Music Server](https://www.navidrome.org) - 现代音乐服务器和流媒体服务器，兼容Subsonic/Airsonic。 ([演示](https://www.navidrome.org/demo), [源代码](https://github.com/navidrome/navidrome), [客户端](https://www.navidrome.org/docs/overview/#apps)) `GPL-3.0` `Docker/Go`
- [Navidrome](https://www.navidrome.org) - 现代音乐流媒体服务，兼容 Subsonic/Airsonic 客户端。支持多种音频格式、元数据管理和多用户。 ([源代码](https://github.com/navidrome/navidrome)) `GPL-3.0` `Go/Docker`
- [NextBeats](https://nextbeats.vercel.app) - NextBeats 是一个自托管的  应用。 ([源代码](https://github.com/btahir/next-beats)) `Apache-2.0` `Docker`
- [Octo-Fiesta](https://github.com/V1ck3s/octo-fiesta) - HTTP 反向代理和流量管理工具。 `GPL-3.0` `Docker`
- [One Api](https://github.com/songquanpeng/one-api) - One Api 是一个自托管的  应用。 `MIT` `Docker`
- [Pawtunes](https://github.com/Jackysi/PawTunes) - Pawtunes 是一个自托管的  应用。 `MIT` `Docker`
- [PigeonPod](https://pigeonpod.cloud) - 地图和地理位置服务平台。 ([源代码](https://github.com/aizhimou/pigeon-pod)) `GPL-3.0` `Docker`
- [Pinepods](https://www.pinepods.online/) - 支持多用户的播客管理系统。Pinepods 使用中央数据库，因此收听时长、主题等设置可在不同设备之间同步。 ([演示](https://try.pinepods.online), [源代码](https://github.com/madeofpendletonwool/PinePods)) `GPL-3.0` `Docker`
- [Podsync](https://github.com/mxpv/podsync) - RSS 订阅和新闻阅读器。 `GPL-3.0` `Docker`
- [Polaris](https://github.com/agersant/polaris) - 针对大型音乐收藏、易用性和高性能优化的音乐浏览和流媒体应用。 `MIT` `Rust/Docker`
- [Radishes](https://github.com/radishes-music/radishes) - Radishes 是一个自托管的  应用。 `MIT` `Docker`
- [ReadMeABook](https://github.com/kikootwo/ReadMeABook) - ReadMeABook 是一个自托管的  应用。 `GPL-3.0` `Docker`
- [Reverb](https://github.com/maxjb-xyz/reverb) - Reverb 是一个自托管的  应用。 `MIT` `Docker`
- [Scriberr](https://scriberr.app) - Scriberr 是一个自托管的  应用。 ([源代码](https://github.com/rishikanthc/Scriberr)) `GPL-3.0` `Docker`
- [Snapcast](https://github.com/snapcast/snapcast) - 同步多房间音频服务器。 `GPL-3.0` `C++/deb`
- [Soniqboom](https://github.com/SFCyris/SoniqBoom) - Soniqboom 是一个自托管的  应用。 `MIT` `Docker`
- [Soulbeet](https://github.com/terry90/soulbeet) - Soulbeet 是一个自托管的  应用。 `GPL-3.0` `Docker`
- [SoulSync](https://ssync.net/) - SoulSync 是一个自托管的  应用。 ([源代码](https://github.com/Nezreka/SoulSync)) `GPL-3.0` `Docker`
- [Stretto](https://github.com/benkaiser/stretto) `⚠` - 具有Youtube/Soundcloud导入和iTunes/Spotify发现功能的音乐播放器。 ([演示](https://next.kaiserapps.com), [客户端](https://github.com/benkaiser/stretto-mobile-next)) `MIT` `Node.js`
- [SUB/WAVE](https://www.getsubwave.com) - SUB/WAVE 是一个自托管的  应用。 ([源代码](https://github.com/perminder-klair/subwave)) `GPL-3.0` `Docker`
- [Supysonic](https://github.com/spl0k/supysonic) - Subsonic 服务器 API 的 Python 实现。 `AGPL-3.0` `Python/deb`
- [SwingMusic](https://swingmusic.vercel.app/) - 美观的音乐播放器和本地音频文件流媒体服务器。像更酷的 Spotify……但请自备音乐。 ([源代码](https://github.com/swingmx/swingmusic)) `MIT` `Python/Docker`
- [Unlock Music](https://github.com/ix64/unlock-music) - Unlock Music 是一个自托管的  应用。 `MIT` `Docker`
- [Vocard](https://vocard.xyz) - 即时通讯和社交平台。 ([源代码](https://github.com/ChocoMeow/Vocard)) `GPL-3.0` `Docker`
- [vod2pod-rss](https://github.com/madiele/vod2pod-rss) `⚠` - 将YouTube和Twitch频道转换为播客，无需存储。实时转码VoDs为MP3 192k，生成供播客客户端使用的RSS源。 `MIT` `Docker`
- [Yesplaymusic](https://github.com/qier222/YesPlayMusic) - Yesplaymusic 是一个自托管的  应用。 `MIT` `Docker`
- [yubal](https://github.com/guillevc/yubal) - yubal 是一个自托管的  应用。 `GPL-3.0` `Docker`
- [Yuvomi](https://yuvomi.cloud/) - Yuvomi 是一个自托管的  应用。 ([源代码](https://github.com/ulsklyc/yuvomi)) `GPL-3.0` `Docker`
- [ZipCaptions](https://zipcaptions.app) - ZipCaptions 是一个自托管的  应用。 ([源代码](https://github.com/jptrsn/zip-captions)) `GPL-3.0` `Docker`


### 消息队列

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[消息队列](https://en.wikipedia.org/wiki/Message_queue)和[消息中间件](https://en.wikipedia.org/wiki/Message_broker)软件，通常用于进程间通信（IPC）或同一进程内线程间通信。

- [ActiveMQ](https://activemq.apache.org/) - Java 消息中间件。 ([源代码](https://github.com/apache/activemq)) `Apache-2.0` `Java`
- [BeanstalkD](https://beanstalkd.github.io/) - 简单快速的工作队列。 ([源代码](https://github.com/beanstalkd/beanstalkd)) `MIT` `C`
- [Gearman](http://gearman.org/) - 快速多语言队列/作业处理平台。 ([源代码](https://github.com/gearman/gearmand)) `BSD-3-Clause` `C++`
- [NSQ](https://nsq.io/) - 实时分布式消息平台。 ([源代码](https://github.com/nsqio/nsq)) `MPL-2.0` `Go`
- [ZeroMQ](https://zeromq.org/) - 轻量级队列系统。 ([源代码](https://github.com/zeromq)) `GPL-3.0` `C++`


### 游戏

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

多人游戏服务器和[浏览器游戏](https://en.wikipedia.org/wiki/Browser_game)。

_相关: [游戏 - 管理工具和控制面板](#游戏---管理工具和控制面板)_

- [0 A.D.](https://play0ad.com/) - 跨平台的古代战争即时战略游戏。 ([源代码](https://gitea.wildfiregames.com/0ad/0ad)) `MIT/GPL-2.0/Zlib` `C++/C/deb`
- [A Dark Room](https://github.com/doublespeakgames/adarkroom) - 适用于浏览器的极简主义文本冒险游戏。 ([演示](https://adarkroom.doublespeakgames.com/)) `MPL-2.0` `JavaScript`
- [DDraceNetwork](https://ddnet.org/) - DDRace 的合作平台游戏版本，基于 Teeworlds 修改，具有独特的合作玩法。 ([源代码](https://github.com/ddnet/ddnet)) `Zlib` `C++`
- [Digibuzzer](https://digibuzzer.app/) - 在连接的蜂鸣器周围创建虚拟游戏房间（法语文档）。 ([演示](https://digibuzzer.app/), [源代码](https://codeberg.org/ladigitale/digibuzzer)) `AGPL-3.0` `Node.js`
- [Hypersomnia](https://github.com/TeamHypersomnia/Hypersomnia) - 竞技类俯视射击游戏，融合了反恐精英与迈阿密热线的玩法。可在 Linux、Windows、MacOS 及网页端运行。 ([演示](https://hypersomnia.io)) `AGPL-3.0` `C++/Docker`
- [Lila](https://lichess.org/) - 无广告的国际象棋服务器，为 lichess.org 提供支持，并提供官方 iOS 和 Android 客户端应用。 ([源代码](https://github.com/lichess-org/lila)) `AGPL-3.0` `Scala`
- [Lodestone](https://www.lodestone.cc/) - 游戏服务器托管和管理平台。 ([源代码](https://github.com/Lodestone-Team/lodestone)) `MIT` `Docker`
- [Luanti](https://www.luanti.org/) - 体素游戏引擎（前身为 Minetest）。畅玩多款游戏，按喜好修改游戏，创建自己的游戏，或加入多人服务器对战。 ([源代码](https://github.com/luanti-org/luanti)) `LGPL-2.1/MIT/Zlib` `C++/Lua/deb`
- [Mindustry](https://mindustrygame.github.io/) - 类似于 Factorio 的塔防游戏。建立生产链以获取更多资源，并构建复杂的设施。 ([源代码](https://github.com/Anuken/Mindustry)) `GPL-3.0` `Java`
- [MTA:SA](https://multitheftauto.com/) `⚠` - 为 Rockstar North 的《侠盗猎车手》系列游戏添加网络联机功能，这些游戏原本并不具备此功能。 ([源代码](https://github.com/multitheftauto/mtasa-blue)) `GPL-3.0` `C++`
- [Nakama](https://heroiclabs.com) - 为社交和实时游戏设计的可扩展后端服务。 ([源代码](https://github.com/heroiclabs/nakama)) `GPL-3.0` `Docker`
- [OpenTTD](https://www.openttd.org/) - 交通大亨模拟游戏。 ([源代码](https://github.com/OpenTTD/OpenTTD), [客户端](https://bananas.openttd.org/)) `GPL-2.0` `C++/Docker`
- [piqueserver](https://github.com/piqueserver/piqueserver) - OpenSpades 的服务器，OpenSpades 是一个第一人称射击游戏，背景是一个可破坏的体素世界。 ([客户端](https://github.com/yvt/openspades)) `GPL-3.0` `Python/C++`
- [Playedu](https://github.com/PlayEdu/PlayEdu) - 游戏服务器托管和管理工具。 `MIT` `Docker`
- [Playlistdl](https://github.com/TannerNelson16/playlistdl) - 游戏服务器托管和管理工具。 `MIT` `Docker`
- [Posio](https://github.com/abrenaut/posio) - 地理多人游戏。 `MIT` `Python`
- [Razzia](https://github.com/Ralex91/Razzia) - 专为小型自托管活动设计的测验游戏平台（Kahoot! 的替代品）。 `MIT` `Node.js/Docker`
- [Red Eclipse 2](https://www.redeclipse.net/) - 类似于《虚幻竞技场》的竞技场第一人称射击游戏。 ([源代码](https://github.com/redeclipse/base)) `Zlib/MIT/CC-BY-SA-4.0` `C/C++/deb`
- [RetroAssembly](https://retroassembly.com) - 游戏服务器托管和管理平台。 ([源代码](https://github.com/arianrhodsandlot/retroassembly)) `GPL-3.0` `Docker`
- [Scribble.rs](https://github.com/scribble-rs/scribble.rs) - 一个基于网络的你画我猜游戏。 ([演示](https://scribblers.fly.dev)) `BSD-3-Clause` `Go/Docker`
- [Squeezeplay](https://github.com/ralph-irving/squeezeplay) - 游戏服务器托管和管理工具。 `MIT` `Docker`
- [Steam Headless](https://github.com/Steam-Headless/docker-steam-headless) - 在 Docker 容器中运行 Steam 游戏平台。 `GPL-3.0` `Docker`
- [Suroi](https://suroi.io/) - 一款受 surviv.io 启发的开源二维大逃杀游戏。 ([演示](https://suroi.io/), [源代码](https://github.com/HasangerGames/suroi)) `GPL-3.0` `Node.js`
- [The Battle for Wesnoth](https://github.com/wesnoth/wesnoth) - 以高奇幻为主题的回合制战术策略游戏，提供单人和在线/热座多人对战。 `GPL-2.0` `C++/deb`
- [Veloren](https://veloren.net/) - 多人在线角色扮演游戏。灵感来自 Cube World、塞尔达传说、矮人要塞和 Minecraft。 ([源代码](https://gitlab.com/veloren/veloren)) `GPL-3.0` `Rust`
- [Zero-K](https://zero-k.info/) - 基于 Springrts 引擎的传统即时战略游戏，通过地形改造、物理和大量独特单位强调玩家创造力，同时保持平衡以支持竞技对战。 ([源代码](https://github.com/ZeroK-RTS/Zero-K)) `GPL-2.0` `Lua`
- [Zy Player](https://github.com/Hunlongyu/ZY-Player) - 游戏服务器托管和管理工具。 `MIT` `Docker`


### 游戏 - 管理工具和控制面板

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

用于管理游戏服务器和游戏库的实用工具。

_相关: [游戏](#游戏)_

- [Apollo](https://github.com/ClassicOldSong/Apollo) - 游戏串流服务器，Sunshine 的分支，支持以客户端设备原生分辨率进行串流。改进的虚拟显示和手柄支持。 `GPL-3.0` `C++/Docker`
- [auto-mcs](https://www.auto-mcs.com) - 跨平台的 Minecraft 服务器管理器。 ([源代码](https://github.com/macarooni-man/auto-mcs)) `AGPL-3.0` `Python`
- [Calagopus](https://calagopus.com) - 现代化游戏服务器管理面板，支持部署、监控和管理 Minecraft、Hytale 等游戏服务器。 ([源代码](https://github.com/calagopus/panel)) `MIT` `Rust/Docker/deb`
- [Crafty Controller](https://craftycontrol.com/) - 一个 Minecraft 启动器和管理器，允许用户通过用户友好的界面启动和管理 Minecraft 服务器。 ([源代码](https://gitlab.com/crafty-controller/crafty-4)) `GPL-3.0` `Docker/Python`
- [Drop](https://droposs.org) - 游戏发行平台，旨在高效地分发和共享无 DRM 的游戏（Steam、GameVault 的替代品）。 ([源代码](https://github.com/Drop-OSS/drop), [客户端](https://github.com/Drop-OSS/drop-app)) `AGPL-3.0` `Docker`
- [EasyWI](https://easy-wi.com) - 可管理游戏服务器等服务器守护进程的 Web 界面。此外还提供包含全自动游戏和语音服务器租赁服务的 CMS。 ([源代码](https://github.com/easy-wi/developer/)) `GPL-3.0` `PHP/Shell`
- [GameAP](https://gameap.com/) - 用于在 Linux 和 Windows 上管理游戏服务器的游戏管理面板。 ([演示](https://demo.gameap.com/), [源代码](https://github.com/gameap/gameap), [客户端](https://plugins.gameap.dev/)) `MIT` `Go/Docker`
- [Gameyfin](https://gameyfin.org) - 视频游戏库管理器，支持自动扫描、网页访问、下载和插件支持。 ([源代码](https://github.com/gameyfin/gameyfin)) `AGPL-3.0` `Docker`
- [Gaseous Server](https://github.com/gaseous-project/gaseous-server) `⚠` - 游戏 ROM 管理器，内置基于 Web 的模拟器，使用多个来源识别并提供元数据。 `AGPL-3.0` `Docker/.NET`
- [Gramps](https://gramps-project.org/) - 家族族谱研究和关系管理软件。 ([源代码](https://github.com/gramps-project/gramps)) `GPL-3.0` `Docker`
- [Lancache](https://lancache.net) `⚠` - 简化的局域网派对游戏缓存工具。 ([源代码](https://github.com/lancachenet/monolithic)) `MIT` `Docker/Shell`
- [LinuxGSM](https://linuxgsm.com/) - Linux下专用游戏服务器的部署和管理的命令行工具：支持超过120种游戏。 ([源代码](https://github.com/GameServerManagers/LinuxGSM)) `MIT` `Shell`
- [Minus Games](https://accessory.github.io/minus_games_user_guide) - 在多台设备间同步游戏和存档文件。 ([源代码](https://github.com/Accessory/minus_games)) `MIT` `Rust`
- [Ownfoil](https://github.com/a1ex4/ownfoil) - Nintendo Switch 媒体库管理器，支持自动化文件识别整理、缺失更新/DLC 检测，并可将媒体库共享给多个客户端。 `AGPL-3.0` `Docker/Python`
- [Pelican Panel](https://pelican.dev/) - 游戏服务器的管理Web应用，提供一个用户友好的界面用于部署、配置和管理服务器、服务器监控工具以及广泛的自定义选项（Pterodactyl的分支）。 ([源代码](https://github.com/pelican/panel)) `AGPL-3.0` `PHP/Docker`
- [PKVault](https://github.com/Chnapy/PKVault) - 集中式宝可梦存储管理与图鉴应用（Pokémon Home 的替代品）。 ([演示](https://pkvault-demo.chnapy.dev)) `GPL-3.0` `Docker`
- [Pterodactyl](https://pterodactyl.io/) - 用于游戏服务器的管理面板，具有直观的用户界面。 ([源代码](https://github.com/pterodactyl/panel)) `MIT` `PHP`
- [PufferPanel](https://www.pufferpanel.com/) - 面向小型网络和游戏服务器提供商设计的游戏服务器管理面板。 ([源代码](https://github.com/pufferpanel/pufferpanel)) `Apache-2.0` `Go`
- [RetroArr](https://retroarr.app) `⚠` - 面向 PC 和复古游戏机的游戏库管理器，具备元数据抓取、索引器搜索、下载自动化和基于浏览器的模拟功能（RomM 的替代品）。 ([源代码](https://github.com/RiDDiX/RetroArr)) `MIT` `Docker/.NET`
- [Retrom](https://github.com/JMBeresford/retrom) - 私有云游戏库分发服务器 + 前端/启动器。 `GPL-3.0` `Docker/Rust`
- [RomM](https://romm.app/) `⚠` - 适用于复古游戏的 ROM 管理器，可用于组织、丰富和游玩游戏，支持 400 多个平台。 ([演示](https://demo.romm.app/), [源代码](https://github.com/rommapp/romm)) `AGPL-3.0` `Docker`
- [SourceBans++](https://sbpp.github.io/) - 用于运行在Source引擎上的游戏的管理员、封禁和通信管理系统。 ([源代码](https://github.com/sbpp/sourcebans-pp)) `CC-BY-SA-4.0` `PHP`
- [Sunshine](https://app.lizardbyte.dev/Sunshine/) - 用于 Moonlight 的远程游戏流主机，支持高达每秒 120 帧和 4K 分辨率。 ([源代码](https://github.com/SunshineStream/Sunshine)) `GPL-3.0` `C++/deb/Docker`


### 版本控制

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

软件版本管理与修订控制。

- [9router](https://github.com/decolua/9router) - Unlimited FREE AI coding. 连接 Claude Code, Codex, Cursor, Cline, Copilot, Antigravity to FREE Claude/GPT/Gemini via 40+ providers. Auto-fallback, RTK -40% 令牌, never hit limits. `MIT` `JavaScript`
- [Android](https://github.com/gotify/android) - An app for creating push notifications for new messages posted to gotify/服务器. `MIT` `Java`
- [Anti Ad](https://github.com/privacy-protection-tools/anti-AD) - 致力于成为中文区命中率最高的广告过滤列表，实现精确的广告屏蔽和隐私保护。anti-AD 现已支持 AdGuardHome，dnsmasq，Surge，Pi-Hole，Clash, mihomo，smartdns，sing-box 等网络组件。完全兼容常见的广告过滤工具所支持的各种广告过滤列表格式。 `MIT` `Docker`
- [Apitable](https://github.com/apitable/apitable) - 🚀🎉📚 APITable, an API-oriented low-code platform for building 协作 apps and better than all other Airtable 开源 alternatives. `MIT` `TypeScript`
- [Apktool](https://github.com/iBotPeaches/Apktool) - A 工具 for reverse engineering Android apk 文件。 `MIT` `Java`
- [Arcall](https://github.com/anyRTC-UseCase/ARCall) - 一对一呼叫、邀请呼叫、音视频通话、多人通话，适合陌生人交友、在线教学、在线医疗、智能终端等场景；更能轻松实现腾讯会议，Zoom会议，钉钉课堂等多人音视频交互类场景。一对一音视频，一对多音视频。 `MIT` `JavaScript`
- [Astrbot](https://github.com/AstrBotDevs/AstrBot) - AI 智能体 Assistant & development 框架 that integrates lots of 即时通讯 platforms, LLMs, 插件 and AI feature, and can be your openclaw alternative. ✨。 `MIT` `Python/Docker`
- [Astro](https://github.com/igorsheg/astro) - An open, extensible, 仪表板 for all of your homelab services. `MIT` `TypeScript/Docker`
- [Astroluma](https://github.com/Sanjeet990/Astroluma) - 功能丰富的自托管仪表板。 `MIT` `Docker`
- [Aurora](https://github.com/aurora-develop/aurora) - 免费的 ChatGPT API。 `MIT` `Go`
- [Auto Bangumi](https://github.com/EstrellaXD/Auto_Bangumi) - AutoBangumi - 全自动追番工具。 `MIT` `Python/Docker`
- [Autoredact](https://github.com/karant-dev/AutoRedact) - 🛡️ 客户端-side, 隐私-first 图片 redaction 工具. Automatically detects and blurs PII (Emails, IPs, 密钥) using local OCR. No 服务器, no 数据 leaks. `MIT` `TypeScript`
- [Avataaars Generator](https://github.com/fangpenlin/avataaars-generator) - 简单 generator React app for avataaars。 `MIT` `TypeScript`
- [Banban](https://github.com/m0g/banban) - 自托管 Kanban board 工具。 `MIT` `TypeScript`
- [Bar Keep](https://github.com/nckslvrmn/bar_keep) - A 简单 inventory 管理器 for your home bar。 `MIT` `HTML/Docker`
- [Bark Server](https://github.com/Finb/bark-server) - Bark 的后端。 `MIT` `Go`
- [Bender](https://github.com/jez500/bender) - 可管理链接的仪表板。 `MIT` `Docker`
- [Bettafish](https://github.com/666ghj/BettaFish) - 微舆：人人可用的多Agent舆情分析助手，打破信息茧房，还原舆情原貌，预测未来走向，辅助决策！从0实现，不依赖任何框架。 `MIT` `Python`
- [Booklore](https://github.com/adityachandelgit/BookLore) - Booklore 是一个自托管的  应用。 `MIT` `Docker`
- [Bypy](https://github.com/houtianze/bypy) - Python 客户端 for Baidu Yun (Personal 云 存储) 百度云/百度网盘Python客户端。 `MIT` `Python`
- [Call Me](https://github.com/miroslavpejic85/call-me) - 🟢 WebRTC click-to-call platform for instant 实时 communication in a persistent shared room with unlimited participants where 用户 can join and call each other instantly. No signup or 设置 required. `MIT` `JavaScript/Docker`
- [Calmness](https://github.com/remvze/calmness) - 浏览器中的呼吸练习。 `MIT` `TypeScript`
- [Cat](https://github.com/celaraze/cat) - Sebastian is a LLM assistant with the ability to have permanent 记忆. `MIT` `PHP`
- [Chevereto Free](https://github.com/Chevereto/Chevereto-Free) - Chevereto Free 是一个自托管的  应用。 `MIT` `Docker`
- [Clipable](https://github.com/clipable/clipable) - A 简单, 自托管, alternative to Streamable。 `MIT` `Go`
- [Codexa](https://github.com/thehijacker/codexa) - A 自托管 EPUB web reader with multi-用户 支持, OPDS browsing, KOReader 同步, and a built-in dictionary lookup — all in a single 轻量级 Node.js container. `MIT` `JavaScript`
- [Cogito](https://github.com/Tukks/cogito) - 又一个第二大脑应用。 `MIT` `Java`
- [Compiler Explorer](https://github.com/compiler-explorer/compiler-explorer) - 在浏览器中交互式运行编译器，并与生成的汇编代码交互。 `MIT` `TypeScript`
- [Composing.studio](https://github.com/ekzhang/composing.studio) - 协作 音乐 composition for everyone. `MIT` `TypeScript`
- [Crawlab](https://github.com/crawlab-team/crawlab) - 分布式 web crawler 管理 platform for spiders 管理 regardless of languages and 框架. 分布式爬虫管理平台，支持任何语言和框架。 `MIT` `Go/Docker`
- [Daedalos](https://github.com/DustinBrett/daedalOS) - 桌面 environment in the browser。 `MIT` `JavaScript`
- [Darcs](https://darcs.net/) - 跨平台版本控制系统，类似 git、mercurial 或 svn，但采用完全不同的思路：关注变更而非快照。 ([源代码](https://darcs.net/releases/)) `GPL-2.0` `Haskell`
- [Dashwise Next](https://github.com/andreasmolnardev/dashwise-next) - Dashwise Next 是一个自托管的  应用。 `MIT` `Docker`
- [Deeptutor](https://github.com/HKUDS/DeepTutor) - Deeptutor 是一个自托管的  应用。 `MIT` `Docker`
- [Deskreen](https://github.com/pavlobu/deskreen) - Deskreen 是一个自托管的  应用。 `MIT` `Docker`
- [Digitranscode](https://ladigitale.dev/digitranscode) - 直接在浏览器中转换音频文件和视频（文档为法语）。 ([演示](https://ladigitale.dev/digitranscode), [源代码](https://codeberg.org/ladigitale/digitranscode)) `AGPL-3.0` `Node.js`
- [Django Mdict](https://github.com/jiangnianshun/django-mdict) - Django Mdict 是一个自托管的  应用。 `MIT` `Docker`
- [Dongguatv](https://github.com/EdNovas/dongguaTV) - Dongguatv 是一个自托管的  应用。 `MIT` `Docker`
- [Easy Countdown](https://github.com/Yooooomi/easy-countdown) - Easy Countdown 是一个自托管的  应用。 `MIT` `Docker`
- [Easy Gate](https://github.com/r7wx/easy-gate) - Easy Gate 是一个自托管的  应用。 `MIT` `Docker`
- [Easynode](https://github.com/chaos-zhu/easynode) - Easynode 是一个自托管的  应用。 `MIT` `Docker`
- [Edrys](https://github.com/edrys-org/edrys) - Edrys 是一个自托管的  应用。 `MIT` `Docker`
- [Eidos](https://github.com/mayneyao/eidos) - Eidos 是一个自托管的  应用。 `MIT` `Docker`
- [Elysian Extension](https://github.com/Aadityajoshi151/Elysian-Extension) - Elysian Extension 是一个自托管的  应用。 `MIT` `Docker`
- [Euserv Extend](https://github.com/CokeMine/EUserv_extend) - Euserv Extend 是一个自托管的  应用。 `MIT` `Docker`
- [Fast Poster](https://github.com/psoho/fast-poster) - Fast Poster 是一个自托管的  应用。 `MIT` `Docker`
- [Fasttrack](https://github.com/theqldcoalminer/fasttrack) - Fasttrack 是一个自托管的  应用。 `MIT` `Docker`
- [Flask Mdict](https://github.com/liuyug/flask-mdict) - Flask Mdict 是一个自托管的  应用。 `MIT` `Docker`
- [Flowsint](https://github.com/reconurge/flowsint) - Flowsint 是一个自托管的  应用。 `MIT` `Docker`
- [Font Ttf](https://github.com/Fangyh09/font-ttf) - Font Ttf 是一个自托管的  应用。 `MIT` `Docker`
- [Fossflow](https://github.com/stan-smith/FossFLOW) - Fossflow 是一个自托管的  应用。 `MIT` `Docker`
- [Freeaskinternet](https://github.com/nashsu/FreeAskInternet) - Freeaskinternet 是一个自托管的  应用。 `MIT` `Docker`
- [Frona](https://github.com/fronalabs/frona) - Frona 是一个自托管的  应用。 `MIT` `Docker`
- [Gcopy](https://github.com/llaoj/gcopy) - Gcopy 是一个自托管的  应用。 `MIT` `Docker`
- [Gemini Web2api](https://github.com/Sophomoresty/gemini-web2api) - Gemini Web2api 是一个自托管的  应用。 `MIT` `Docker`
- [Geminicli2api](https://github.com/gzzhongqi/geminicli2api) - Geminicli2api 是一个自托管的  应用。 `MIT` `Docker`
- [Getsomecats](https://github.com/getsomecat/GetSomeCats) - Getsomecats 是一个自托管的  应用。 `MIT` `Docker`
- [Gist](https://github.com/9bingyin/Gist) - Gist 是一个自托管的  应用。 `MIT` `Docker`
- [Git](https://git-scm.com/) - 分布式修订控制和源码管理（SCM），强调速度。 ([源代码](https://github.com/git/git)) `GPL-2.0` `C`
- [Glean](https://github.com/LeslieLeung/glean) - Glean 是一个自托管的  应用。 `MIT` `Docker`
- [Gobang](https://github.com/lihongxun945/gobang) - Gobang 是一个自托管的  应用。 `MIT` `Docker`
- [Gohttpserver](https://github.com/codeskyblue/gohttpserver) - Gohttpserver 是一个自托管的  应用。 `MIT` `Docker`
- [google-webfonts-helper](https://github.com/majodev/google-webfonts-helper) `⚠` - 无麻烦地自托管Google字体的方式。获取eot、ttf、svg、woff和woff2文件 + CSS片段。 ([演示](https://gwfh.mranftl.com/fonts)) `MIT` `Node.js`
- [Gopeed](https://github.com/GopeedLab/gopeed) - Gopeed 是一个自托管的  应用。 `MIT` `Docker`
- [Greaterwms](https://github.com/GreaterWMS/GreaterWMS) - Greaterwms 是一个自托管的  应用。 `MIT` `Docker`
- [Grimmory](https://grimmory.org/) - 电子书、漫画和有声书库，内置阅读器、元数据检索、多用户支持、OPDS 和 Kobo/KOReader 同步。 ([源代码](https://github.com/grimmory-tools/grimmory)) `AGPL-3.0` `Docker`
- [Hauk](https://github.com/bilde2910/Hauk) - Hauk 是一个自托管的  应用。 `MIT` `Docker`
- [Hertzbeat](https://github.com/dromara/hertzbeat) - Hertzbeat 是一个自托管的  应用。 `MIT` `Docker`
- [Holyclaude](https://github.com/CoderLuii/HolyClaude) - Holyclaude 是一个自托管的  应用。 `MIT` `Docker`
- [Instantbox](https://github.com/instantbox/instantbox) - Instantbox 是一个自托管的  应用。 `MIT` `Docker`
- [Iperf](https://github.com/esnet/iperf) - Iperf 是一个自托管的  应用。 `MIT` `Docker`
- [Ispy](https://github.com/ispysoftware/iSpy) - 开源 surveillance software。 `MIT` `C#`
- [IT-Tools by sharevb](https://github.com/sharevb/it-tools) - 开发者的实用在线工具集合（[it-tools](https://github.com/CorentinTh/it-tools) 的分支）。 ([演示](https://sharevb-it-tools.vercel.app/)) `GPL-3.0` `Docker`
- [Jellyseerr](https://github.com/Fallenbagel/jellyseerr) - Jellyseerr 是一个自托管的  应用。 `MIT` `Docker`
- [Jotsy](https://github.com/ohsayan/jotsy) - Jotsy is a 自托管, free and 开源 笔记 taking app with a goal of simplicity in mind。 `MIT` `Rust`
- [Jsoncrack.com](https://github.com/AykutSarac/jsoncrack.com) - ✨ Innovative and 开源 可视化 application that transforms various 数据 formats, such as JSON, YAML, XML and CSV into interactive 图表. `MIT` `TypeScript`
- [Jsonhero Web](https://github.com/triggerdotdev/jsonhero-web) - JSON Hero is an 开源, 美观 JSON explorer for the web that lets you browse, 搜索 and navigate your JSON 文件 at 速度. 🚀. Built with 💜 by the Trigger.开发 团队. `MIT` `TypeScript`
- [Jump](https://github.com/daledavies/jump) - Jump is a 自托管 startpage and 实时 status page for your 服务器 designed to be 简单, stylish, 快速 and 安全. `MIT` `PHP/Docker`
- [Kerkerker](https://github.com/unilei/kerkerker) - 🎬 这是壳儿 - 影视聚合平台 - 豆瓣集成/多源切换/智能匹配 | Next.js + TypeScript | Docker 部署 | Vercel 部署。 `MIT` `TypeScript`
- [Koillection](https://koillection.github.io/) - 允许用户管理各类收藏品的服务。 ([源代码](https://github.com/benjaminjonard/koillection)) `MIT` `Docker/PHP`
- [Kokoro Fastapi](https://github.com/remsky/Kokoro-FastAPI) - Dockerized FastAPI wrapper for Kokoro-82M text-to-speech 模型 w/multiplatform CPU, AMD, NVIDIA GPU PyTorch 支持, handling, and auto-stitching。 `MIT` `Python`
- [Kotaemon](https://github.com/Cinnamon/kotaemon) - An 开源 RAG-based 工具 for chatting with your documents. `MIT` `Python`
- [Labby](https://github.com/samuelloranger/labby) - 自托管家庭实验室仪表板。 `MIT` `Docker`
- [Landlord](https://github.com/dwg255/landlord) - 斗地主。 `MIT` `Go`
- [Lanlens](https://github.com/AlexRosbach/LanLens) - LanLens scans your local network, identifies devices by MAC/IP, and gives you a clean web UI to 文档, classify, and 连接 to them. `MIT` `Python/Docker`
- [Legado](https://github.com/gedoor/legado) - Legado 3.0 Book Reader with 强大 controls & full functions❤️阅读3.0, 阅读是一款可以自定义来源阅读网络内容的工具，为广大网络文学爱好者提供一种方便、快捷舒适的试读体验。 `MIT` `Java`
- [Librislog](https://github.com/codebude/librislog) - 简单的书籍追踪工具。 `MIT` `Python`
- [Libva](https://github.com/intel/libva) - Libva is an implementation for VA-API (视频 Acceleration API)。 `MIT` `C`
- [Lookscanned.io](https://github.com/rwv/lookscanned.io) - Lookscanned.io 是一个自托管的  应用。 `MIT` `Docker`
- [Lowcoder](https://www.lowcoder.cloud/) - 🔥 🔥 🔥 The 开源 Retool, Tooljet and Appsmith Alternative。 ([源代码](https://github.com/lowcoder-org/lowcoder)) `Apache-2.0` `HTML`
- [Lsky Pro](https://github.com/wisp-x/lsky-pro) - Lsky Pro 是一个自托管的  应用。 `MIT` `Docker`
- [Lunarr Go](https://github.com/lunarr-app/lunarr-go) - Lunarr Go 是一个自托管的  应用。 `MIT` `Docker`
- [Magicmirror](https://github.com/MichMich/MagicMirror) - 智能镜子平台，显示个性化信息。 `MIT` `Docker`
- [Mango Plugins](https://github.com/hkalexling/mango-plugins) - Mango Plugins 是一个自托管的  应用。 `MIT` `Docker`
- [Markdownxiaoshujiang](https://github.com/suziwen/markdownxiaoshujiang) - Markdownxiaoshujiang 是一个自托管的  应用。 `MIT` `Docker`
- [Markor](https://github.com/gsantner/markor) - Markor 是一个自托管的  应用。 `MIT` `Docker`
- [Masscode](https://github.com/massCodeIO/massCode) - Masscode 是一个自托管的  应用。 `MIT` `Docker`
- [Mcphub](https://github.com/samanhappy/mcphub) - Mcphub 是一个自托管的  应用。 `MIT` `Docker`
- [Md](https://github.com/doocs/md) - Md 是一个自托管的  应用。 `MIT` `Docker`
- [Mercurial](https://www.mercurial-scm.org/) - 分布式源码控制管理工具。 ([源代码](https://repo.mercurial-scm.org/hg/file/tip)) `GPL-2.0` `Python/C/Rust`
- [Mergeable](https://www.usemergeable.dev) - Mergeable 是一个自托管的  应用。 ([源代码](https://github.com/pvcnt/mergeable)) `MIT` `Docker`
- [Messense](https://github.com/messense/messense) - Messense 是一个自托管的  应用。 `MIT` `Docker`
- [Meta Rules Dat](https://github.com/MetaCubeX/meta-rules-dat) - Meta Rules Dat 是一个自托管的  应用。 `MIT` `Docker`
- [Metacubexd](https://github.com/MetaCubeX/metacubexd) - Metacubexd 是一个自托管的  应用。 `MIT` `Docker`
- [Miaomiaowu](https://github.com/iluobei/miaomiaowu) - Miaomiaowu 是一个自托管的  应用。 `MIT` `Docker`
- [Miku Spider](https://github.com/GobinFan/Miku_Spider) - Miku Spider 是一个自托管的  应用。 `MIT` `Docker`
- [Mini QR](https://github.com/lyqht/mini-qr) - Mini QR 是一个自托管的  应用。 `GPL-3.0` `Docker`
- [Mirofish](https://github.com/666ghj/MiroFish) - Mirofish 是一个自托管的  应用。 `MIT` `Docker`
- [Mobile Security Framework Mobsf](https://github.com/MobSF/Mobile-Security-Framework-MobSF) - Mobile Security Framework Mobsf 是一个自托管的  应用。 `MIT` `Docker`
- [Models](https://github.com/Sanster/models) - Models 是一个自托管的  应用。 `MIT` `Docker`
- [Moments](https://github.com/kingwrcy/moments) - Moments 是一个自托管的  应用。 `MIT` `Docker`
- [Mtab](https://github.com/tsxcw/mtab) - Mtab 是一个自托管的  应用。 `MIT` `Docker`
- [Mtranserver](https://github.com/xxnuo/MTranServer) - Mtranserver 是一个自托管的  应用。 `MIT` `Docker`
- [Nas Tools](https://github.com/jxxghp/nas-tools) - Nas Tools 是一个自托管的  应用。 `MIT` `Docker`
- [Nav](https://github.com/xjh22222228/nav) - Nav 是一个自托管的  应用。 `MIT` `Docker`
- [Neko Master](https://github.com/foru17/neko-master) - Neko Master 是一个自托管的  应用。 `MIT` `Docker`
- [Neno](https://github.com/openneno/neno) - Neno 是一个自托管的  应用。 `MIT` `Docker`
- [Netv](https://github.com/jvdillon/netv) - Netv 是一个自托管的  应用。 `MIT` `Docker`
- [New Api](https://github.com/Calcium-Ion/new-api) - New Api 是一个自托管的  应用。 `MIT` `Docker`
- [Next Terminal](https://github.com/dushixiang/next-terminal) - Next Terminal 是一个自托管的  应用。 `MIT` `Docker`
- [Nextflux](https://github.com/electh/nextflux) - Nextflux 是一个自托管的  应用。 `MIT` `Docker`
- [Nexus Terminal](https://github.com/Heavrnl/nexus-terminal) - Nexus Terminal 是一个自托管的  应用。 `MIT` `Docker`
- [Nginxconfig.io](https://github.com/digitalocean/nginxconfig.io) - Nginxconfig.io 是一个自托管的  应用。 `MIT` `Docker`
- [Noisedash](https://github.com/kaythomas0/noisedash) - Noisedash 是一个自托管的  应用。 `MIT` `Docker`
- [Novel Plus](https://github.com/201206030/novel-plus) - Novel Plus 是一个自托管的  应用。 `MIT` `Docker`
- [Ntfstool](https://github.com/ntfstool/ntfstool) - Ntfstool 是一个自托管的  应用。 `MIT` `Docker`
- [Ntrace Core](https://github.com/nxtrace/NTrace-core) - Ntrace Core 是一个自托管的  应用。 `MIT` `Docker`
- [Oikos](https://github.com/ulsklyc/oikos) - Oikos 是一个自托管的  应用。 `MIT` `Docker`
- [Oksskolten](https://github.com/babarot/oksskolten) - Oksskolten 是一个自托管的  应用。 `MIT` `Docker`
- [Onelist](https://github.com/msterzhang/onelist) - Onelist 是一个自托管的  应用。 `MIT` `Docker`
- [Open Resume](https://github.com/xitanggg/open-resume) - Open Resume 是一个自托管的  应用。 `MIT` `Docker`
- [Openblocks](https://github.com/openblocks-dev/openblocks) - Openblocks 是一个自托管的  应用。 `MIT` `Docker`
- [Openclinica](https://github.com/OpenClinica/OpenClinica) - Openclinica 是一个自托管的  应用。 `MIT` `Docker`
- [Opencode2api](https://github.com/TiaraBasori/opencode2api) - Opencode2api 是一个自托管的  应用。 `MIT` `Docker`
- [Oshi](https://github.com/oshi/oshi) - Oshi 是一个自托管的  应用。 `MIT` `Docker`
- [Page Assist](https://github.com/n4ze3m/page-assist) - Page Assist 是一个自托管的  应用。 `MIT` `Docker`
- [Palmr](https://github.com/kyantech/Palmr) - Palmr 是一个自托管的  应用。 `MIT` `Docker`
- [Paopao Ce](https://github.com/rocboss/paopao-ce) - Paopao Ce 是一个自托管的  应用。 `MIT` `Docker`
- [Pckd](https://github.com/Just-Moh-it/Pckd) - Pckd 是一个自托管的  应用。 `MIT` `Docker`
- [Perlite](https://github.com/secure-77/Perlite) - Perlite 是一个自托管的  应用。 `MIT` `Docker`
- [Php Dynamic Qr Code](https://github.com/giandonatoinverso/PHP-Dynamic-Qr-code) - Php Dynamic Qr Code 是一个自托管的  应用。 `MIT` `Docker`
- [Pinchtab](https://github.com/pinchtab/pinchtab) - Pinchtab 是一个自托管的  应用。 `MIT` `Docker`
- [Plant It](https://github.com/MDeLuise/plant-it) - Plant It 是一个自托管的  应用。 `MIT` `Docker`
- [Plantuml Server](https://github.com/plantuml/plantuml-server) - Plantuml Server 是一个自托管的  应用。 `MIT` `Docker`
- [Plume](https://github.com/Plume-org/Plume) - Plume 是一个自托管的  应用。 `MIT` `Docker`
- [Pptist](https://github.com/pipipi-pikachu/PPTist) - Pptist 是一个自托管的  应用。 `MIT` `Docker`
- [Pushdeer](https://github.com/easychen/pushdeer) - Pushdeer 是一个自托管的  应用。 `MIT` `Docker`
- [Pønskelisten](https://github.com/aunefyren/poenskelisten) - 分享愿望清单，并协作准备礼物与赠品。 `GPL-3.0` `Docker/Go`
- [Qdirstat](https://github.com/shundhammer/qdirstat) - Qdirstat 是一个自托管的  应用。 `MIT` `Docker`
- [Ralbum](https://github.com/ralbum/ralbum) - Ralbum 是一个自托管的  应用。 `MIT` `Docker`
- [Rawtherapee](https://github.com/Beep6581/RawTherapee) - Rawtherapee 是一个自托管的  应用。 `MIT` `Docker`
- [Reclip](https://github.com/averygan/reclip) - Reclip 是一个自托管的  应用。 `MIT` `Docker`
- [Rediary](https://github.com/aceberg/rediary) - Rediary 是一个自托管的  应用。 `MIT` `Docker`
- [Regex Vis](https://github.com/Bowen7/regex-vis) - Regex Vis 是一个自托管的  应用。 `MIT` `Docker`
- [Reubah](https://github.com/dendianugerah/reubah) - Reubah 是一个自托管的  应用。 `MIT` `Docker`
- [Rocker Versioned2](https://github.com/rocker-org/rocker-versioned2) - Rocker Versioned2 是一个自托管的  应用。 `MIT` `Docker`
- [RunsOn](https://runs-on.com) - RunsOn 是一个自托管的  应用。 ([源代码](https://github.com/runs-on/runs-on)) `GPL-3.0` `Docker`
- [Rustpad](https://rustpad.io) - Rustpad 是一个自托管的  应用。 ([源代码](https://github.com/ekzhang/rustpad)) `MIT` `Docker`
- [Rustscan](https://github.com/RustScan/RustScan) - Rustscan 是一个自托管的  应用。 `MIT` `Docker`
- [Scraperr](https://github.com/jaypyles/Scraperr) - Scraperr 是一个自托管的  应用。 `MIT` `Docker`
- [Screenlite](https://screenlite.org) - Screenlite 是一个自托管的  应用。 ([源代码](https://github.com/screenlite/screenlite)) `Apache-2.0` `Docker`
- [Serge](https://github.com/nsarrazin/serge) - Serge 是一个自托管的  应用。 `MIT` `Docker`
- [Servedash](https://github.com/DestinyJazz/servedash) - Servedash 是一个自托管的  应用。 `MIT` `Docker`
- [Server Bee Backend](https://github.com/ZingerLittleBee/server_bee-backend) - Server Bee Backend 是一个自托管的  应用。 `MIT` `Docker`
- [Servermmon](https://github.com/souying/serverMmon) - Servermmon 是一个自托管的  应用。 `MIT` `Docker`
- [Share Me](https://github.com/Dan6erbond/share-me) - Share Me 是一个自托管的  应用。 `MIT` `Docker`
- [Sharelist](https://github.com/reruin/sharelist) - 网盘挂载和分享工具。 `MIT` `Docker`
- [Sharex](https://github.com/ShareX/ShareX) - Sharex 是一个自托管的  应用。 `MIT` `Docker`
- [Sheetable](https://github.com/SheetAble/SheetAble) - Sheetable 是一个自托管的  应用。 `MIT` `Docker`
- [Sidequests](https://github.com/need4swede/SideQuests) - Sidequests 是一个自托管的  应用。 `MIT` `Docker`
- [Signal](https://github.com/ryohey/signal) - Signal 是一个自托管的  应用。 `MIT` `Docker`
- [Sillytavern](https://github.com/SillyTavern/SillyTavern) - Sillytavern 是一个自托管的  应用。 `MIT` `Docker`
- [Slidev](https://github.com/slidevjs/slidev) - Slidev 是一个自托管的  应用。 `MIT` `Docker`
- [Snapp](https://github.com/urania-dev/snapp) - Snapp 是一个自托管的  应用。 `MIT` `Docker`
- [Snippets Library](https://snippetslibrary.com/) - 代码片段和文本分享工具。 电子书和阅读管理平台。 ([源代码](https://github.com/cojocaru-david/snippetslibrary.com)) `Apache-2.0` `Docker`
- [Soft Serve](https://github.com/charmbracelet/soft-serve) - 基于终端的自托管 Git 服务器。 `GPL-3.0` `Docker`
- [Sokoban](https://github.com/ecyrbe/sokoban) - Sokoban 是一个自托管的  应用。 `MIT` `Docker`
- [Spider Flow](https://github.com/ssssssss-team/spider-flow) - Spider Flow 是一个自托管的  应用。 `MIT` `Docker`
- [Stackedit](https://github.com/benweet/stackedit) - Stackedit 是一个自托管的  应用。 `MIT` `Docker`
- [Stationarr](https://github.com/rroy676/Stationarr) - Stationarr 是一个自托管的  应用。 `MIT` `Docker`
- [Statping](https://github.com/statping/statping) - 自托管状态页面和监控平台。 `MIT` `Docker`
- [Sub Store](https://github.com/sub-store-org/Sub-Store) - Sub Store 是一个自托管的  应用。 `MIT` `Docker`
- [Subs Check Pro](https://github.com/sinspired/subs-check-pro) - Subs Check Pro 是一个自托管的  应用。 `MIT` `Docker`
- [Subs Check](https://github.com/beck-8/subs-check) - Subs Check 是一个自托管的  应用。 `MIT` `Docker`
- [Subversion](https://subversion.apache.org/) - 客户端-服务器修订控制系统。 ([源代码](https://svn.apache.org/repos/asf/subversion/trunk/)) `Apache-2.0` `C`
- [Synctrayzor](https://github.com/canton7/SyncTrayzor) - Synctrayzor 是一个自托管的  应用。 `MIT` `Docker`
- [Synctv](https://github.com/synctv-org/synctv) - Synctv 是一个自托管的  应用。 `MIT` `Docker`
- [Szurubooru](https://github.com/rr-/szurubooru) - Szurubooru 是一个自托管的  应用。 `MIT` `Docker`
- [Tachidesk Server](https://github.com/Suwayomi/Tachidesk-Server) - Tachidesk Server 是一个自托管的  应用。 `MIT` `Docker`
- [Talk](https://github.com/vasanthv/talk) - Talk 是一个自托管的  应用。 `MIT` `Docker`
- [Tdarr](https://github.com/HaveAGitGat/Tdarr) - Tdarr 是一个自托管的  应用。 `GPL-3.0` `Docker`
- [Teamide](https://github.com/team-ide/teamide) - Teamide 是一个自托管的  应用。 `MIT` `Docker`
- [Tellor](https://tellor.cc/) - 极简的单用户看板待办应用。简洁、紧凑的界面，可从 Trello 导入看板。 ([演示](https://tellor.cc/demo/?b=18486f63be6bb5f2), [源代码](https://github.com/Voldrix/Tellor)) `MIT` `PHP`
- [Tillywork](https://github.com/tillywork/tillywork) - Tillywork 是一个自托管的  应用。 `MIT` `Docker`
- [Tini](https://github.com/krallin/tini) - Tini 是一个自托管的  应用。 `MIT` `Docker`
- [Trendradar](https://github.com/sansan0/TrendRadar) - Trendradar 是一个自托管的  应用。 `MIT` `Docker`
- [Tubetube](https://github.com/MattBlackOnly/TubeTube) - Tubetube 是一个自托管的  应用。 `MIT` `Docker`
- [Tv](https://github.com/Guovin/TV) - Tv 是一个自托管的  应用。 `MIT` `Docker`
- [Twake](https://github.com/linagora/Twake) - Twake 是一个自托管的  应用。 `MIT` `Docker`
- [Veloera](https://github.com/Veloera/Veloera) - Veloera 是一个自托管的  应用。 `MIT` `Docker`
- [Vertd](https://github.com/VERT-sh/vertd) - Vertd 是一个自托管的  应用。 `MIT` `Docker`
- [Vrite](https://github.com/vriteio/vrite) - Vrite 是一个自托管的  应用。 `MIT` `Docker`
- [Vscode Drawio](https://github.com/hediet/vscode-drawio) - Vscode Drawio 是一个自托管的  应用。 `MIT` `Docker`
- [Vtracer](https://github.com/visioncortex/vtracer) - Vtracer 是一个自托管的  应用。 `MIT` `Docker`
- [Warracker](https://warracker.com) - 保修期追踪工具，可监控到期日、上传收据/文件，并在保修到期前提醒。 ([源代码](https://github.com/sassanix/Warracker)) `AGPL-3.0` `Docker`
- [Wealth Tracker](https://github.com/nicejade/wealth-tracker) - Wealth Tracker 是一个自托管的  应用。 `MIT` `Docker`
- [Web Clipper](https://github.com/webclipper/web-clipper) - Web Clipper 是一个自托管的  应用。 `MIT` `Docker`
- [Web Code Agent](https://github.com/oldjs/web-code-agent) - Web Code Agent 是一个自托管的  应用。 `MIT` `Docker`
- [Web Portal](https://github.com/enchant97/web-portal) - Web Portal 是一个自托管的  应用。 `MIT` `Docker`
- [Webamp](https://github.com/captbaritone/webamp) - Webamp 是一个自托管的  应用。 `MIT` `Docker`
- [Webos](https://github.com/fs185085781/webos) - Webos 是一个自托管的  应用。 `MIT` `Docker`
- [Webp Server Go](https://github.com/webp-sh/webp_server_go) - Webp Server Go 是一个自托管的  应用。 `MIT` `Docker`
- [Webp2jpg Online](https://github.com/renzhezhilu/webp2jpg-online) - Webp2jpg Online 是一个自托管的  应用。 `MIT` `Docker`
- [Webstack](https://github.com/helloxz/webstack) - Webstack 是一个自托管的  应用。 `MIT` `Docker`
- [Weddingshare](https://github.com/Cirx08/WeddingShare) - Weddingshare 是一个自托管的  应用。 `MIT` `Docker`
- [Weekly Report](https://github.com/guaguaguaxia/weekly_report) - Weekly Report 是一个自托管的  应用。 `MIT` `Docker`
- [Whynotwin11](https://github.com/rcmaehl/WhyNotWin11) - Whynotwin11 是一个自托管的  应用。 `MIT` `Docker`
- [Wikmd](https://github.com/Linbreux/wikmd) - Wikmd 是一个自托管的  应用。 `MIT` `Docker`
- [Wizard](https://github.com/mylxsw/wizard) - Wizard 是一个自托管的  应用。 `MIT` `Docker`
- [Wordscheck](https://github.com/bosnzt/wordscheck) - Wordscheck 是一个自托管的  应用。 `MIT` `Docker`
- [Xiaomi Dafang Hacks](https://github.com/EliasKotlyar/Xiaomi-Dafang-Hacks) - Xiaomi Dafang Hacks 是一个自托管的  应用。 `MIT` `Docker`
- [Xibo](https://xibosignage.com) - Xibo 是一个自托管的  应用。 ([源代码](https://github.com/xibosignage/xibo)) `GPL-3.0` `Docker`
- [YAMLResume](https://yamlresume.dev) - YAMLResume 是一个自托管的  应用。 ([源代码](https://github.com/yamlresume/yamlresume)) `GPL-3.0` `Docker`
- [Yt Dlp](https://github.com/yt-dlp/yt-dlp) - Yt Dlp 是一个自托管的  应用。 `MIT` `Docker`
- [Yulegeyu](https://github.com/liyupi/yulegeyu) - Yulegeyu 是一个自托管的  应用。 `MIT` `Docker`
- [Yyets Flutter](https://github.com/Vove7/yyets_flutter) - Yyets Flutter 是一个自托管的  应用。 `MIT` `Docker`
- [Yyetsbot](https://github.com/tgbot-collection/YYeTsBot) - Yyetsbot 是一个自托管的  应用。 `MIT` `Docker`
- [Zinc](https://github.com/zinclabs/zinc) - Zinc 是一个自托管的  应用。 `MIT` `Docker`
- [Zjson](https://github.com/CN-Tower/zjson) - Zjson 是一个自托管的  应用。 `MIT` `Docker`
- [Zublo](https://github.com/danielalves96/zublo) - Zublo 是一个自托管的  应用。 `MIT` `Docker`
- [Zusam](https://github.com/zusam/zusam) - Zusam 是一个自托管的  应用。 `MIT` `Docker`


### 物联网（IoT）

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[物联网](https://en.wikipedia.org/wiki/Internet_of_things)描述具有传感器、处理能力、软件和其他技术的物理对象，通过互联网与其他设备连接并交换数据。

_相关: [自动化](#自动化)_

- [Biblioteca](https://github.com/biblioverse/biblioteca) - 智能家居和物联网设备管理平台。 `MIT` `Docker`
- [BunkerM](https://github.com/bunkeriot/BunkerM) - 物联网设备和智能家居管理平台。 `GPL-3.0` `Docker`
- [diyHue](https://diyhue.org/) - 智能家居和物联网设备管理平台。 ([源代码](https://github.com/diyhue/diyHue)) `GPL-3.0` `Docker`
- [Domoticz](https://www.domoticz.com/) - 家庭自动化系统，可让您监视和配置各种设备，如：灯光、开关、各种传感器/仪表，如温度、雨量、风速、紫外线、电、气体、水等等。 ([源代码](https://github.com/domoticz/domoticz), [客户端](https://github.com/domoticz/domoticz-android)) `GPL-3.0` `C/C++/Docker/Shell`
- [EMQX](https://www.emqx.com/) - 可扩展的 MQTT 消息代理。单个集群可连接超过 1 亿物联网设备，以 1 毫秒延迟实现每秒 100 万条消息的实时数据传输与处理。 ([演示](https://www.emqx.com/en/mqtt/public-mqtt5-broker), [源代码](https://github.com/emqx/emqx)) `Apache-2.0` `Docker/Erlang`
- [ESPHome](https://esphome.io/) - 基于配置的 ESP32/ESP8266 设备控制系统。 ([源代码](https://github.com/esphome/esphome)) `GPL-3.0` `Docker`
- [evcc](https://evcc.io/) - 可扩展电动汽车充电控制器和家庭能源管理系统。 ([源代码](https://github.com/evcc-io/evcc)) `MIT` `deb/Docker/Go`
- [FHEM](https://fhem.de/fhem.html) - 自动化家庭中的常见任务，如切换灯光和加热。它还可以用于记录温度或功耗等事件。您可以通过网页或智能手机前端、telnet 或直接通过 TCP/IP 进行控制。 ([源代码](https://svn.fhem.de/trac)) `GPL-3.0` `Perl`
- [FlowForge](https://flowforge.com/) - 以可靠、可扩展和安全的方式部署 Node-RED 应用程序。FlowForge 平台为 Node-RED 开发团队提供 DevOps 能力。 ([源代码](https://github.com/FlowFuse/flowfuse)) `Apache-2.0` `Node.js/Docker/K8S`
- [FMD Server](https://fmd-foss.org) - 与 FMD（Find My Device）Android 应用程序通信的服务器，用于定位和控制您的设备。 ([源代码](https://gitlab.com/fmd-foss/fmd-server), [客户端](https://gitlab.com/fmd-foss/fmd-android)) `GPL-3.0` `Docker/Go`
- [Gladys](https://gladysassistant.com/) - 注重隐私的家庭助理。 ([源代码](https://github.com/GladysAssistant/Gladys)) `Apache-2.0` `Node.js/Docker`
- [HA Time Machine](https://github.com/saihgupr/HomeAssistantTimeMachine) - HA Time Machine 是一个自托管的  应用。 `GPL-3.0` `Docker`
- [Home Assistant](https://home-assistant.io/) - 家庭自动化平台。 ([演示](https://home-assistant.io/demo/), [源代码](https://github.com/home-assistant/core)) `Apache-2.0` `Python/Docker`
- [Homeassistant Components](https://github.com/yongman/homeassistant-components) - 开源智能家居自动化平台。 `MIT` `Docker`
- [Homebranch](https://github.com/Oghamark/homebranch) - 智能家居和物联网设备管理平台。 `MIT` `Docker`
- [Homechart](https://github.com/candiddev/homechart) - Homechart 是一个自托管的  应用。 `MIT` `Docker`
- [Homelists](https://github.com/aceberg/HomeLists) - Homelists 是一个自托管的  应用。 `MIT` `Docker`
- [ioBroker](https://www.iobroker.net/) - 面向物联网的集成平台，专注于建筑自动化、智能计量、环境辅助生活、过程自动化、可视化和数据记录。 ([源代码](https://github.com/ioBroker/ioBroker)) `MIT` `Node.js`
- [LHA](https://github.com/javalikescript/lha) - 轻量级家庭自动化应用，支持通过 Blockly、HTML 或 Lua 完全扩展，内置 ConBee、Philips Hue 和 Z-Wave JS 等扩展。 `MIT` `Lua`
- [Meshping](https://github.com/Svedrin/meshping) - 智能家居和物联网设备管理平台。 `GPL-3.0` `Docker`
- [Mosquitto](https://mosquitto.org) - 开源的 MQTT 消息代理实现，适用于物联网场景。 ([源代码](https://github.com/eclipse-mosquitto/mosquitto)) `GPL-3.0` `Docker`
- [MQTT Web Interface](https://github.com/terdia/mqttui) - 物联网设备和智能家居管理平台。 `GPL-3.0` `Docker`
- [Node RED](https://nodered.org/) - 基于浏览器的流程编辑器，帮助您将硬件设备、API和在线服务连接起来，创建物联网（IoT）解决方案。 ([源代码](https://github.com/node-red/node-red)) `Apache-2.0` `Node.js/Docker`
- [Onloc](https://onloc.app) - 实时位置追踪与共享工具，支持对丢失或被盗手机进行远程控制和锁定。 ([源代码](https://github.com/onloc-app/onloc-api), [客户端](https://github.com/onloc-app/onloc-android)) `AGPL-3.0` `Docker`
- [openHAB](https://www.openhab.org) - 面向家庭自动化的供应商和技术无关的开源软件。 ([源代码](https://github.com/openhab/openhab-core)) `EPL-2.0` `Java`
- [OpenRemote](https://openremote.io) - 物联网资产管理、流程规则和 WHEN-THEN 规则、数据可视化、边缘网关。 ([演示](https://demo.openremote.io/), [源代码](https://github.com/openremote/core)) `AGPL-3.0` `Java`
- [polluSensWeb](https://wespeakenglish.github.io/polluSensWeb/) - 基于 Web 的串口接口和图表工具，用于可视化和记录 UART 污染传感器（PM2.5、VOC 等）的数据。支持实时数据采集、动态图表、CSV 导出和 Webhook 集成。 ([演示](https://wespeakenglish.github.io/polluSensWeb/), [源代码](https://github.com/WeSpeakEnglish/polluSensWeb), [客户端](https://github.com/WeSpeakEnglish/polluSensWeb/releases)) `MIT` `JavaScript`
- [SIP Irrigation Control](https://dan-in-ca.github.io/SIP/) - 用于喷头/灌溉控制的开源软件。 ([源代码](https://github.com/Dan-in-CA/SIP)) `GPL-3.0` `Python`
- [SOLECTRUS](https://solectrus.de) - 光伏仪表盘，展示能量生产与消耗，并计算成本与节省。 ([演示](https://demo.solectrus.de), [源代码](https://github.com/solectrus/solectrus)) `AGPL-3.0` `Docker`
- [Tasmota](https://tasmota.com) - 用于ESP设备的开源固件。具备快速设置和更新的完全本地控制。支持MQTT、Web UI、HTTP或串口控制。可使用定时器、规则或脚本进行自动化。与家庭自动化解决方案集成。 ([源代码](https://github.com/arendst/Tasmota)) `GPL-3.0` `C/C++`
- [Thingsboard](https://thingsboard.io/) - 开源的物联网平台 - 设备管理、数据收集、处理和可视化。 ([演示](https://demo.thingsboard.io/signup), [源代码](https://github.com/thingsboard/thingsboard)) `Apache-2.0` `Java/Docker/K8S`
- [TypeType](https://typetype.video) - 智能家居和物联网设备管理平台。 ([源代码](https://github.com/TypeType-Video/TypeType)) `GPL-3.0` `Docker`
- [WebThings Gateway](https://webthings.io/gateway/) - Web of Things 的实现，包括 WebThings Gateway 和 WebThings Framework。 ([源代码](https://github.com/WebThingsIO/gateway)) `MPL-2.0` `Node.js`
- [Yaade](https://github.com/EsperoTech/yaade) - 智能家居和物联网设备管理平台。 `MIT` `Docker`
- [Zigbee2MQTT](https://www.zigbee2mqtt.io) - 将 Zigbee 设备接入 MQTT 的桥接服务。 ([源代码](https://github.com/Koenkk/zigbee2mqtt)) `GPL-3.0` `Docker`


### 生成式人工智能（GenAI）

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[生成式人工智能（GenAI）](https://en.wikipedia.org/wiki/Generative_artificial_intelligence) 是[人工智能](https://en.wikipedia.org/wiki/Artificial_intelligence)的一个子集，利用生成模型生成文本、图像、视频或其他形式的数据。

- [Agenta](https://agenta.ai/) - 用于提示词管理、大语言模型评估和可观测性的 LLMOps 平台。通过协作式提示词工程构建、评估和监控生产级大语言模型应用程序。 ([源代码](https://github.com/agenta-ai/agenta)) `MIT` `Docker`
- [Aiaw](https://github.com/NitroRCr/AIaW) - AI as Workspace - An elegant AI 聊天 客户端. Full-featured, 轻量级. 支持 multiple workspaces, 插件 system, 跨平台, local first + 实时 云 同步, Artifacts, MCP | 更好的 AI 客户端。 `MIT` `TypeScript/Docker`
- [Aiclient 2 Api](https://github.com/justlovemaki/AIClient-2-API) - Aiclient 2 Api 是一个自托管的  应用。 `MIT` `Docker`
- [Aingdesk](https://github.com/aingdesk/AingDesk) - AingDesk是一款简单好用的AI助手，支持知识库、模型API、分享、联网搜索、智能体，它还在飞快成长中。 AingDesk is a 简单 and 简单-to-use AI assistant that supports knowledge bases, 模型 APIs, sharing, internet 搜索, and intelligent 智能体. It is still growing rapidly. `MIT` `TypeScript`
- [Airstation](https://github.com/cheatsnake/airstation) - 🎵 自己的在线广播电台。 `MIT` `Go`
- [Amurex](https://api.amurex.ai) - This is the backend for the entire Amurex 项目. ([源代码](https://github.com/thepersonalaicompany/amurex-backend)) `MIT` `Python`
- [AnythingLLM](https://anythingllm.com/) - 一体化桌面和 Docker 人工智能应用程序，具有内置 RAG、AI 代理、无代码代理生成器、MCP 兼容性等。 ([源代码](https://github.com/Mintplex-Labs/anything-llm)) `MIT` `Node.js/Docker`
- [Baiduyun](https://github.com/syhyz1990/baiduyun) - 油猴脚本 - 一个免费开源的网盘下载助手。 `MIT` `JavaScript`
- [BirdNET-Analyzer](https://birdnet-team.github.io/BirdNET-Analyzer/) - BirdNET analyzer for scientific 音频 数据 processing. ([源代码](https://github.com/birdnet-team/BirdNET-Analyzer)) `GPL-3.0` `Python`
- [Cherry](https://github.com/haishanh/cherry) - Cherry 是一款可自托管的书签服务。 `MIT` `TypeScript`
- [Coai](https://github.com/coaidev/coai) - 🚀 Next Gen Multi-tenant AI One-Stop Solution. Builtin 管理 & 账单 System. 企业-Grade Unified LLM 网关 支持 for 200+ 模型 And 35+ Providers, Load Balacing w/ Priority-base 路由, Cost 管理, 聊天 分享, 云 同步, Credit/Subscription 账单, All 文件 Parsing, Web 搜索, Built-in 模型 缓存. `MIT` `TypeScript`
- [Copaw](https://github.com/agentscope-ai/CoPaw) - Copaw 是一个自托管的  应用。 `MIT` `Docker`
- [Db Gpt](https://github.com/eosphoros-ai/DB-GPT) - 开源 agentic AI 数据 assistant for the next generation of AI + 数据 products. `MIT` `Python`
- [Deepseek Free Api](https://github.com/LLM-Red-Team/deepseek-free-api) - Deepseek Free Api 是一个自托管的  应用。 `MIT` `Docker`
- [Domain Admin](https://github.com/dromara/domain-admin) - Domain Admin 是一个自托管的  应用。 `MIT` `Docker`
- [Domain Locker](https://domain-locker.com) - 域名投资组合管理和追踪器。 ([演示](https://demo.domain-locker.com), [源代码](https://github.com/lissy93/domain-locker)) `MIT` `Deno/Docker`
- [Dootask](https://github.com/kuaifan/dootask) - Dootask 是一个自托管的  应用。 `MIT` `Docker`
- [Drawnix](https://github.com/plait-board/drawnix) - Drawnix 是一个自托管的  应用。 `MIT` `Docker`
- [Fake115](https://github.com/kkHAIKE/fake115) - Fake115 是一个自托管的  应用。 `MIT` `Docker`
- [Fastgpt](https://github.com/labring/FastGPT) - Fastgpt 是一个自托管的  应用。 `MIT` `Docker`
- [Forsaken Mail](https://github.com/denghongcai/forsaken-mail) - Forsaken Mail 是一个自托管的  应用。 `MIT` `Docker`
- [Go Proxy Bingai](https://github.com/adams549659584/go-proxy-bingai) - Go Proxy Bingai 是一个自托管的  应用。 `MIT` `Docker`
- [Google Search](https://github.com/web-agent-master/google-search) - Google Search 是一个自托管的  应用。 `MIT` `Docker`
- [Gpt Load](https://github.com/tbphp/gpt-load) - Gpt Load 是一个自托管的  应用。 `MIT` `Docker`
- [Gpt4free](https://github.com/xtekky/gpt4free) - Gpt4free 是一个自托管的  应用。 `MIT` `Docker`
- [Jan](https://jan.ai) - 完全离线的开源 AI 聊天桌面应用（ChatGPT 替代品）。支持本地运行多种 LLM 模型。 ([源代码](https://github.com/janhq/jan)) `AGPL-3.0` `TypeScript/Docker`
- [Kanmail](https://github.com/Oxygem/Kanmail) - 📥 将收件箱变成看板。 `MIT` `TypeScript`
- [Khoj](https://khoj.dev/) - 你的 AI 第二大脑。从网络或本地文档中获取答案，构建自定义智能体，安排自动化任务，进行深度研究。将任意在线或本地 LLM 变成你的个人自主 AI。 ([演示](https://app.khoj.dev/), [源代码](https://github.com/khoj-ai/khoj)) `AGPL-3.0` `Python/Docker`
- [Langflow](https://github.com/langflow-ai/langflow) - Langflow is a 强大 工具 for building and deploying AI-powered 智能体 and 工作流. `MIT` `Python`
- [LibreChat](https://www.librechat.ai) `⚠` - 兼容 ChatGPT 的增强型 AI 聊天界面，支持多 AI 提供商、多用户认证、消息搜索和插件。 ([演示](https://chat.librechat.ai), [源代码](https://github.com/LibreChat-AI/LibreChat)) `MIT` `Node.js/Docker`
- [Link Ai](https://github.com/star7th/link-ai) - 保护每一次 AI 调用的隐私安全 — 面向企业和个人的大模型安全接入网关。 `MIT` `TypeScript`
- [Liquor Locker](https://github.com/nguyenjessev/liquor-locker) - A home bar 管理 app to track your bottles and ingredients, with 支持 for AI-powered cocktail recommendations。 `Apache-2.0` `TypeScript`
- [llamafile](https://docs.mozilla.ai/llamafile/) - 可移植的 C++ 工具，可将本地 LLM 打包为单文件可执行程序运行，并提供 Web 界面、兼容 OpenAI 的服务器和 CLI。 ([源代码](https://github.com/mozilla-ai/llamafile)) `Apache-2.0` `C++`
- [LLM Harbor](https://github.com/av/harbor) - 容器化 LLM 工具包。通过简洁的 CLI 运行 LLM 后端、API、前端及附加服务。 `Apache-2.0` `Docker/Shell`
- [LLMKube](https://llmkube.com) - 用于 LLM 推理的 Kubernetes operator，支持可插拔运行时（llama.cpp、vLLM、TGI、Ollama、vllm-swift）、多 GPU 分片、NVIDIA CUDA 与 Apple Silicon Metal，以及兼容 OpenAI 的 API。 ([源代码](https://github.com/defilantech/LLMKube)) `Apache-2.0` `Go/Docker/K8S`
- [Local Deep Research](https://github.com/LearningCircuit/local-deep-research) - AI 驱动的深度研究工具，支持多源搜索（arXiv、PubMed、网络）、PDF 文本提取和加密本地存储。 `MIT` `Docker/Python`
- [LocalAI](https://localai.io/) - 在本地运行 AI 模型并生成图像和音频（OpenAI 和 Claude 的替代品）。 ([源代码](https://github.com/mudler/LocalAI), [客户端](https://localai.io/gallery.html)) `MIT` `Docker/K8S`
- [Maigret](https://github.com/soxoj/maigret) - Maigret 是一个自托管的  应用。 `MIT` `Docker`
- [MedAssist](https://github.com/njic/medassist) - MedAssist 是一个自托管的  应用。 `MIT` `Docker`
- [Minipaint](https://github.com/viliusle/miniPaint) - Minipaint 是一个自托管的  应用。 `MIT` `Docker`
- [Mumuainovel](https://github.com/xiamuceer-j/MuMuAINovel) - Mumuainovel 是一个自托管的  应用。 `MIT` `Docker`
- [Next Ai Draw Io](https://github.com/DayuanJiang/next-ai-draw-io) - Next Ai Draw Io 是一个自托管的  应用。 `MIT` `Docker`
- [Ollama](https://ollama.com/) - 快速上手 Llama 3.3、DeepSeek-R1、Phi-4、Gemma 3 及其他大型语言模型。 ([源代码](https://github.com/ollama/ollama)) `MIT` `Docker/Python`
- [OmniPoly](https://github.com/kWeglinski/OmniPoly) - OmniPoly 是一个自托管的  应用。 `GPL-3.0` `Docker`
- [Onyx Community Edition](https://onyx.app) - 可与任何 LLM 配合使用的聊天界面。内置智能体、网页搜索、RAG、MCP、深度研究、40 多种知识源连接器等高级功能。 ([源代码](https://github.com/onyx-dot-app/onyx)) `MIT` `Docker/K8S`
- [Open-WebUI](https://openwebui.com) - 用户友好的 AI 界面，支持 Ollama、OpenAI API。 ([源代码](https://github.com/open-webui/open-webui)) `BSD-3-Clause` `Docker/Python`
- [Openai Gemini](https://github.com/PublicAffairs/openai-gemini) - Openai Gemini 是一个自托管的  应用。 `MIT` `Docker`
- [Paint Board](https://github.com/LHRUN/paint-board) - Paint Board 是一个自托管的  应用。 `MIT` `Docker`
- [Paperclip](https://github.com/paperclipai/paperclip) - Paperclip 是一个自托管的  应用。 `MIT` `Docker`
- [Pdfmathtranslate](https://github.com/Byaidu/PDFMathTranslate) - Pdfmathtranslate 是一个自托管的  应用。 `MIT` `Docker`
- [POMjs](https://password.oppetmoln.se/) - 随机密码生成器。 ([源代码](https://github.com/joho1968/POMjs)) `GPL-2.0` `JavaScript`
- [Reactive Resume](https://rxresu.me/) - 注重隐私的独特简历生成器。安全、可定制且便于携带。 ([演示](https://rxresu.me/), [源代码](https://github.com/reactive-resume/reactive-resume)) `MIT` `Docker/Node.js`
- [revealjs](https://revealjs.com) - 使用 HTML 轻松创建漂亮演示文稿的框架。 ([演示](https://revealjs.com/), [源代码](https://github.com/hakimel/reveal.js)) `MIT` `JavaScript`
- [Scrumboy](https://github.com/markrai/scrumboy) - Scrumboy 是一个自托管的  应用。 `MIT` `Docker`
- [SlopTotal](https://sloptotal.com) - 在自己硬件上运行 23 个开源检测器来识别 AI 生成的文本，并显示每个引擎的评分。 ([演示](https://sloptotal.com), [源代码](https://github.com/pablocaeg/sloptotal)) `MIT` `Python/Docker`
- [Smart Mermaid](https://github.com/liujuntao123/smart-mermaid) - Smart Mermaid 是一个自托管的  应用。 `MIT` `Docker`
- [Surmai](https://surmai.app/) - 协作式个人与家庭旅行组织工具。 ([演示](https://demo.surmai.app), [源代码](https://github.com/rohitkumbhar/surmai)) `MIT` `Docker`
- [Synology Tailscale](https://github.com/nirev/synology-tailscale) - Synology Tailscale 是一个自托管的  应用。 `MIT` `Docker`
- [Tailscale](https://github.com/tailscale/tailscale) - Tailscale 是一个自托管的  应用。 `MIT` `Docker`
- [Tradingagents Cn](https://github.com/hsliuping/TradingAgents-CN) - Tradingagents Cn 是一个自托管的  应用。 `MIT` `Docker`
- [Unraid Guardian](https://github.com/stephondoestech/unraid-config-guardian) - Unraid Guardian 是一个自托管的  应用。 `GPL-3.0` `Docker`
- [Vane](https://github.com/ItzCrazyKns/Vane) - AI 驱动的搜索引擎（Perplexity AI 替代品）。 `MIT` `Docker`
- [WhoRang](https://github.com/Beast12/who-rang) - WhoRang 是一个自托管的  应用。 `MIT` `Docker`
- [Willow](https://heywillow.io/) - Willow 是一个自托管的  应用。 ([源代码](https://github.com/HeyWillow/willow)) `GPL-3.0` `Docker`
- [Wuhan 2019 Ncov](https://github.com/canghailan/Wuhan-2019-nCoV) - Wuhan 2019 Ncov 是一个自托管的  应用。 `MIT` `Docker`


### 电子商务

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[电子商务](https://en.wikipedia.org/wiki/E-commerce)软件。

_相关: [社区支持农业（CSA）](#社区支持农业（csa）)_

- [Aimeos](https://aimeos.org/) - 用于构建自定义网店、市场和复杂 B2B 应用的电子商务框架，可与 Laravel 集成并扩展到数十亿商品。 ([演示](https://demo.aimeos.org/), [源代码](https://github.com/aimeos/aimeos)) `LGPL-3.0/MIT` `PHP`
- [Bagisto](https://bagisto.com/en/) - 领先的 Laravel 开源电子商务框架，具备多库存来源、税收、本地化、Dropshipping 等令人兴奋的功能。 ([演示](https://demo.bagisto.com/), [源代码](https://github.com/bagisto/bagisto)) `MIT` `PHP`
- [CoreShop](https://www.coreshop.org) - Pimcore 的电子商务插件。 ([源代码](https://github.com/coreshop/CoreShop)) `GPL-3.0` `PHP`
- [Drupal Commerce](https://drupalcommerce.org) - Drupal CMS 的流行电子商务模块，支持数十种支付、配送和购物相关模块。 ([源代码](https://git.drupalcode.org/project/commerce)) `GPL-2.0` `PHP`
- [EverShop](https://evershop.io/) `⚠` - 具备基本商业功能的电子商务平台。模块化架构，可完全定制。 ([演示](https://demo.evershop.io/), [源代码](https://github.com/evershopcommerce/evershop)) `GPL-3.0` `Docker/Node.js`
- [Koffan](https://github.com/PanSalut/Koffan) - 电子商务和在线商店平台。 `GPL-3.0` `Docker`
- [Magento Open Source](https://business.adobe.com/products/magento/magento-commerce.html) - 领先的开放式全渠道创新解决方案提供商。 ([源代码](https://github.com/magento/magento2)) `OSL-3.0` `PHP`
- [MedusaJs](https://medusajs.com/) - 无头商务引擎，帮助开发者构建出色的数字商务体验。 ([演示](https://next.medusajs.com/), [源代码](https://github.com/medusajs/medusa)) `MIT` `Node.js`
- [myCart](https://github.com/shurco/mycart) `⚠` - 单文件购物车（支持银行卡或加密货币支付）。 `MIT` `Go/Docker`
- [Open Source POS](https://github.com/opensourcepos/opensourcepos) - 基于 Web 的销售点系统。 `MIT` `PHP`
- [OpenCart](https://www.opencart.com) - 购物车解决方案。 ([源代码](https://github.com/opencart/opencart)) `GPL-3.0` `PHP`
- [PrestaShop](https://www.prestashop.com/) - 完全可扩展的电子商务解决方案。 ([演示](https://demo.prestashop.com/), [源代码](https://github.com/PrestaShop/PrestaShop)) `OSL-3.0` `PHP`
- [Pretix](https://pretix.eu/) - 活动票务销售平台。 ([源代码](https://github.com/pretix/pretix)) `AGPL-3.0` `Python/Docker`
- [s-cart](https://s-cart.org/) - 基于 Laravel 框架构建的个人和企业电子商务网站。 ([演示](https://demo.s-cart.org/), [源代码](https://github.com/gp247-official/s-cart)) `MIT` `PHP`
- [Saleor](https://saleor.io) - 原生 GraphQL、纯 API 的可扩展组合式电子商务店面平台。 ([演示](https://demo.saleor.io/), [源代码](https://github.com/saleor/saleor)) `BSD-3-Clause` `Docker/Python`
- [Shopware Community Edition](https://www.shopware.com/en/community/community-edition/) - 包含店面、商品目录、结账和管理后台的电子商务平台，可通过插件、应用、主题和 API 扩展。 ([演示](https://www.shopware.com/en/test-demo/), [源代码](https://github.com/shopware/shopware)) `MIT` `PHP`
- [Solidus](https://solidus.io/) - 一个免费的、开源的电子商务平台，为您的商店提供完全控制。 ([源代码](https://github.com/solidusio/solidus)) `BSD-3-Clause` `Ruby/Docker`
- [Spree Commerce](https://spreecommerce.org) - 面向 Ruby on Rails 的完整、模块化且 API 驱动的电子商务解决方案。 ([演示](https://demo.spreecommerce.org/), [源代码](https://github.com/spree/spree)) `BSD-3-Clause` `Ruby`
- [Sylius](https://sylius.com) - 基于 Symfony2 的开源全栈电子商务平台。 ([演示](https://sylius.com/try/), [源代码](https://github.com/Sylius/Sylius)) `MIT` `PHP`
- [Thelia](https://thelia.net/) - 灵活的电子商务解决方案。 ([演示](https://demo.thelia.net/), [源代码](https://github.com/thelia/thelia)) `LGPL-3.0` `PHP`
- [Vendure](https://www.vendure.io) - 一个无界面的商业框架。 ([演示](https://demo.vendure.io), [源代码](https://github.com/vendurehq/vendure)) `MIT` `Node.js`
- [WooCommerce](https://woocommerce.com/) - 基于WordPress的电子商务解决方案。 ([源代码](https://github.com/woocommerce/woocommerce)) `GPL-3.0` `PHP`


### 监控和状态页面

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

用于[监控](https://en.wikipedia.org/wiki/Monitoring#Computing)系统、网络、应用程序和网站的软件。

_相关: [个人仪表板](#个人仪表板)_

- [Adagios](http://adagios.org/) - 基于 Web 的 Nagios 配置与监控界面（替代标准界面），并提供 REST 接口。 ([源代码](https://github.com/opinkerfi/adagios)) `AGPL-3.0` `Docker/Python`
- [Alerta](https://alerta.io/) - 分布式、可扩展且灵活的监控系统。 ([源代码](https://github.com/alerta/alerta)) `Apache-2.0` `Python`
- [Anubis](https://anubis.techaro.lol/) - 网络人工智能防火墙实用程序，保护上游资源免受爬虫机器人的侵害。 ([源代码](https://github.com/TecharoHQ/anubis)) `MIT` `Docker/deb/Go`
- [Argus](https://release-argus.io) - 服务器和服务的监控与告警平台。 ([源代码](https://github.com/release-argus/Argus)) `GPL-3.0` `Docker`
- [Atlas](https://github.com/karam-ajaj/atlas) - 服务器和服务的监控与告警平台。 VPN 和网络安全连接工具。 `GPL-3.0` `Docker`
- [Beszel](https://beszel.dev/) - 轻量级服务器监控平台，支持 Docker 统计、历史数据和告警功能。 ([源代码](https://github.com/henrygd/beszel)) `MIT` `Go`
- [Cachet](https://cachethq.io) - 开源服务状态页面系统。可展示各服务的运行状态，支持组件分组、自动更新和通知订阅。 ([源代码](https://github.com/cachethq/cachet)) `BSD-3-Clause` `PHP/Docker`
- [Cacti](https://www.cacti.net) - 基于 Web 的网络监控与绘图工具。 ([源代码](https://github.com/Cacti/cacti)) `GPL-2.0` `PHP`
- [cadvisor](https://github.com/google/cadvisor) - 分析运行中容器的资源使用和性能特征。 `Apache-2.0` `Go`
- [CheckCle](https://checkcle.io) - 对全栈系统、应用程序和基础设施进行无缝实时监控。 ([源代码](https://github.com/operacle/checkcle)) `MIT` `Docker`
- [Checkmate](https://checkmate.so/) - 开源服务器监控工具，支持多服务状态检测。 ([源代码](https://github.com/bluewave-labs/Checkmate)) `GPL-3.0` `Docker`
- [checkmk](https://checkmk.com/) - 应用、服务器和网络的综合监控解决方案。 ([源代码](https://github.com/Checkmk/checkmk)) `GPL-2.0` `Python/PHP`
- [ClamAV](https://www.clamav.net/) - 开源防病毒引擎，支持文件扫描、恶意软件检测和实时监控。 ([源代码](https://github.com/Cisco-Talos/clamav)) `GPL-3.0` `Docker`
- [Coolmonitor](https://github.com/star7th/coolmonitor) - 监控系统。 `MIT` `Docker`
- [CoreControl](https://github.com/crocofied/CoreObs) - 服务器和服务的实时监控与状态检测平台。 `GPL-3.0` `Docker`
- [Coroot](https://coroot.com) - 基于 eBPF 的零插桩可观测性平台。集成指标、日志、链路追踪和 AI 根因分析。 ([源代码](https://github.com/coroot/coroot)) `Apache-2.0` `Go/Docker`
- [CrossWatch](https://wiki.crosswatch.app) - 服务器和服务的实时监控与状态检测平台。 ([源代码](https://github.com/cenodude/CrossWatch)) `GPL-3.0` `Docker`
- [CrowdSec Manager](https://crowdsec-manager.hhf.technology/) - 服务器和服务的实时监控与状态检测平台。 ([源代码](https://github.com/hhftechnology/crowdsec_manager)) `GPL-3.0` `Docker`
- [CrowdSec](https://crowdsec.net) - 基于社区协作的 IP 信誉和入侵防护系统。 ([源代码](https://github.com/crowdsecurity/crowdsec)) `GPL-3.0` `Docker`
- [cState](https://github.com/cstate/cstate) - 基于 Hugo 的静态状态页面，设计简洁、JS 极少、HTML/CSS 极轻量，支持高度自定义、可选管理面板、只读 API，兼容 IE8+。 ([演示](https://cstate.mnts.lt/)) `MIT` `HTML`
- [dashdot](https://github.com/MauriceNino/dashdot) - 面向小型私有服务器的简单现代服务器仪表盘。 ([演示](https://dash.mauz.dev/)) `MIT` `Node.js/Docker`
- [Dashwise](https://dashwise-next.vercel.app/) - Dashwise, an all-in-one homelab 仪表板。 ([源代码](https://github.com/andreasmolnardev/dashwise)) `GPL-3.0` `TypeScript`
- [Diun](https://crazymax.dev/diun/) - Docker 镜像更新自动检测和通知工具。 ([源代码](https://github.com/crazy-max/diun)) `GPL-3.0` `Docker`
- [docker-php-startpage](https://github.com/loganmarchione/docker-php-startpage) - 服务器和服务的监控与告警平台。 容器化部署和管理工具。 `GPL-3.0` `Docker`
- [Domain Watchdog](https://domainwatchdog.eu) - 服务器和服务的监控与告警平台。 AI 驱动的智能应用和智能体平台。 DNS 管理和域名解析工具。 ([源代码](https://github.com/maelgangloff/domain-watchdog)) `GPL-3.0` `Docker`
- [DynamoDB Dashboard](https://github.com/kritish-dhaubanjar/dynamodb-dashboard) - 数据库管理和查询工具。 `GPL-3.0` `Docker`
- [ExcaliDash](https://github.com/ZimengXiong/ExcaliDash) - ExcaliDash 是一个自托管的  应用。 `GPL-3.0` `Docker`
- [eZ Server Monitor](https://www.ezservermonitor.com) - 轻量级简单的 Linux 仪表盘监控，提供 Web 和 Bash 应用。 ([源代码](https://github.com/shevabam/ezservermonitor-web)) `GPL-3.0` `PHP/Shell`
- [Fail2Ban](https://http://www.fail2ban.org) - 入侵防御软件，自动封禁多次认证失败的恶意 IP 地址。 ([源代码](https://github.com/fail2ban/fail2ban)) `GPL-3.0` `Docker`
- [Fitbit Health Dashboard](https://github.com/arpanghosh8453/fitbit-grafana) - 健康和健身追踪管理工具。 `GPL-3.0` `Docker`
- [Gatus](https://gatus.io) - 自动化服务健康状态仪表盘。 ([演示](https://status.twin.sh), [源代码](https://github.com/TwiN/gatus)) `Apache-2.0` `Docker/K8S`
- [glances](https://nicolargo.github.io/glances/) - 开源、跨平台的实时监控工具，支持 CLI 和 Web 仪表盘，多种导出选项。 ([源代码](https://github.com/nicolargo/glances)) `GPL-3.0` `Python`
- [Healthchecks](https://healthchecks.io/) - 针对定时任务、后台服务和计划任务的监控。 ([源代码](https://github.com/healthchecks/healthchecks)) `BSD-3-Clause` `Python/Docker`
- [Highlight](https://www.highlight.io) - 开源全栈监控平台。集成会话回放、错误追踪、日志管理和性能监控。 ([源代码](https://github.com/highlight/highlight)) `Apache-2.0` `TypeScript/Go/Docker`
- [Homelab Monitor](https://github.com/SikamikanikoBG/homelab-monitor) - 服务器和服务的实时监控与状态检测平台。 `MIT` `Docker`
- [Icinga](https://www.icinga.com/) - Nagios 分支，功能已超越原版，支持集群监控。 ([源代码](https://github.com/Icinga/icinga2)) `GPL-2.0` `C++`
- [Iso](https://iso.tim.cv) - 服务器和服务的实时监控与状态检测平台。 ([源代码](https://github.com/Coyenn/iso)) `Apache-2.0` `Docker`
- [Karakeep HomeDash](https://github.com/CodeJawn/karakeep-homedash) - Karakeep HomeDash 是一个自托管的 JavaScript 应用。 `MIT` `JavaScript`
- [Kener](https://kener.ing/) - 带有事件管理功能的状态页面，易于使用和自定义。 ([源代码](https://github.com/rajnandan1/kener)) `MIT` `Node.js/Docker`
- [Kite](https://github.com/kite-org/kite) - 容器化部署和管理工具。 `GPL-3.0` `Docker`
- [Kuma Mieru](https://github.com/Alice39s/kuma-mieru) - 自托管的在线状态监控工具。 `MIT` `Docker`
- [KuvaszUptime](https://kuvasz-uptime.dev) - 高性能、稳定的可用性与 SSL 监控服务，支持可品牌化状态页面、IAC、Prometheus 集成及完整的 REST API。 ([演示](https://kuvasz-uptime.dev/demo/), [源代码](https://github.com/kuvasz-uptime/kuvasz)) `Apache-2.0` `Docker`
- [Lab Dash](https://github.com/AnthonyGress/lab-dash) - An 开源 仪表板 designed to 管理 your 服务器/homelab applications and services. `GPL-3.0` `TypeScript/Docker`
- [LibreNMS](https://www.librenms.org) - 功能丰富的网络监控系统，支持多种设备。 ([源代码](https://github.com/librenms/librenms)) `GPL-3.0` `PHP`
- [LibreSpeed](https://librespeed.org) - 自托管的网络速度测试工具，无需 JavaScript。 ([源代码](https://github.com/librespeed/speedtest)) `GPL-3.0` `Docker`
- [LogForge](https://www.logforge.dev/) - 服务器和服务的监控与告警平台。 容器化部署和管理工具。 AI 驱动的智能应用和智能体平台。 ([源代码](https://github.com/log-forge/logforge)) `GPL-3.0` `Docker`
- [Lunalytics](https://lunalytics.xyz) - 服务器和服务的监控与告警平台。 ([源代码](https://github.com/KSJaay/Lunalytics)) `GPL-3.0` `Docker`
- [Maintenant](https://maintenant.dev) - 服务器和服务的监控与告警平台。 容器化部署和管理工具。 AI 驱动的智能应用和智能体平台。 ([源代码](https://github.com/kOlapsis/maintenant)) `GPL-3.0` `Docker`
- [Mantium](https://github.com/diogovalentte/mantium) - Mantium 是一个自托管的  应用。 `GPL-3.0` `Docker`
- [Monit](https://mmonit.com/monit/#home) - 管理和监控 Unix 系统的小工具。 ([源代码](https://bitbucket.org/tildeslash/monit/src/master/)) `AGPL-3.0` `C`
- [Monitarr](https://github.com/nickshanks347/monitarr) - 服务器和服务的监控与告警平台。 `GPL-3.0` `Docker`
- [mosparo](https://mosparo.io/) - 现代的垃圾邮件保护工具。用简单易用的垃圾邮件保护解决方案替代其他验证码方法。 ([源代码](https://github.com/mosparo/mosparo)) `MIT` `PHP`
- [Munin](https://munin-monitoring.org/) - 网络资源监控工具。 ([源代码](https://github.com/munin-monitoring/munin)) `GPL-2.0` `Perl/Shell`
- [Music Service](https://thijstakken.github.io/MusicService/) - 服务器和服务的监控与告警平台。 ([源代码](https://github.com/thijstakken/MusicService)) `GPL-3.0` `Docker`
- [Naemon](https://www.naemon.org/) - 基于 Nagios 4 内核的网络监控工具，性能增强并有新特性。 ([源代码](https://github.com/naemon/naemon-core)) `GPL-2.0` `C`
- [Nagios](https://www.nagios.org/) - 计算机系统、网络和基础设施监控软件。 ([源代码](https://github.com/NagiosEnterprises/nagioscore)) `GPL-2.0` `C`
- [Netdata](https://www.netdata.cloud) - 实时基础设施监控平台。支持数百种指标的自动检测、可视化和告警。 ([源代码](https://github.com/netdata/netdata)) `GPL-3.0` `C/Go/Docker`
- [NetXMS](https://www.netxms.org/) - 开源网络与基础设施监控和管理。 ([源代码](https://github.com/netxms/netxms)) `LGPL-3.0/GPL-3.0` `Java/C++/C`
- [Nezha](https://nezha.wiki/en_US/) - 轻量级服务器与网站监控及运维工具。 ([源代码](https://github.com/nezhahq/nezha)) `Apache-2.0` `Go/Shell`
- [Nightingale](https://n9e.github.io) - 开源告警监控平台，兼容 Prometheus、VictoriaMetrics、Elasticsearch 等数据源。支持告警管理和可视化。 ([源代码](https://github.com/ccfos/nightingale)) `Apache-2.0` `Go/Docker`
- [Notifiarr](https://notifiarr.wiki) - 服务器和服务的监控与告警平台。 即时通讯和社交平台。 ([源代码](https://github.com/Notifiarr/notifiarr)) `GPL-3.0` `Docker`
- [Nutify](https://github.com/DartSteven/Nutify) - 服务器和服务的监控与告警平台。 `GPL-3.0` `Docker`
- [Observium Community Edition](http://www.observium.org/) - 网络监控与管理平台，提供实时网络健康与性能洞察。 ([源代码](https://github.com/DanielleHuisman/observium-community-edition)) `QPL-1.0` `PHP`
- [OneUptime](https://oneuptime.com) - 用于监控和管理在线服务的综合解决方案。 ([源代码](https://github.com/oneuptime/oneuptime)) `Apache-2.0` `Docker`
- [Open DroneLog](https://www.opendronelog.com) - 服务器和服务的实时监控与状态检测平台。 ([源代码](https://github.com/arpanghosh8453/open-dronelog)) `GPL-3.0` `Docker`
- [openITCOCKPIT Community Edition](https://openitcockpit.io/) - 监控套件，支持与 Naemon、Checkmk、Grafana 等无缝集成。 ([演示](https://demo.openitcockpit.io/), [源代码](https://github.com/it-novum/openITCOCKPIT)) `GPL-3.0` `deb/Docker`
- [OpenReplay](https://openreplay.com) - 开源会话回放和产品分析平台（FullStory 替代品）。支持用户行为追踪、错误监控和性能分析。 ([源代码](https://github.com/openreplay/openreplay)) `AGPL-3.0` `TypeScript/Docker`
- [Operational.co](https://operational.co) - 在实时时间线中接收来自您产品的警报。 ([演示](https://app.operational.co/?signinas=kevin), [源代码](https://github.com/operational-co/operational.co)) `AGPL-3.0` `Node.js/Docker`
- [PatchMon](https://patchmon.net) - 服务器和服务的监控与告警平台。 ([源代码](https://github.com/PatchMon/PatchMon)) `GPL-3.0` `Docker`
- [PeaNUT](https://github.com/Brandawg93/PeaNUT) - VPN 和网络安全连接工具。 `GPL-3.0` `Docker`
- [Peekaping](https://github.com/0xfurai/peekaping) - 服务器和服务的监控与告警平台。 `GPL-3.0` `Docker`
- [Perfice](https://perfice.adoe.dev) - Perfice 是一个自托管的  应用。 ([源代码](https://github.com/p0lloc/perfice)) `GPL-3.0` `Docker`
- [Performance Co-Pilot](http://pcp.io) - 轻量级、分布式系统性能分析框架。 ([源代码](https://github.com/performancecopilot/pcp)) `LGPL-2.1/GPL-2.0` `C`
- [Perses](https://perses.dev) - 服务器和服务的监控与告警平台。 ([源代码](https://github.com/perses/perses)) `GPL-3.0` `Docker`
- [PHP Server Monitor](https://www.phpservermonitor.org/) - 开源服务器和网站监控工具。 ([源代码](https://github.com/phpservermon/phpservermon)) `GPL-3.0` `PHP`
- [PhpSysInfo](https://phpsysinfo.github.io/phpsysinfo/) - 可自定义的 PHP 脚本，优雅展示系统信息。 ([源代码](https://github.com/phpsysinfo/phpsysinfo)) `GPL-2.0` `PHP`
- [Pi.alert](https://github.com/jokob-sk/Pi.Alert) - 服务器和服务的实时监控与状态检测平台。 `MIT` `Docker`
- [PoeticMetric](https://poeticmetric.com) - PoeticMetric 是一个自托管的  应用。 ([源代码](https://github.com/th0th/poeticmetric)) `GPL-3.0` `Docker`
- [PortChecker](https://portchecker.io) - 端口检查工具。 ([源代码](https://github.com/dsgnr/portchecker.io)) `GPL-3.0` `Docker`
- [portracker](https://github.com/mostafa-wahied/portracker) - 服务器和服务的监控与告警平台。 `GPL-3.0` `Docker`
- [Prometheus](https://prometheus.io/) - 服务监控系统与时序数据库。 ([源代码](https://github.com/prometheus/prometheus)) `Apache-2.0` `Go`
- [Pulsarr](https://jamcalli.github.io/Pulsarr/) - 服务器和服务的监控与告警平台。 ([源代码](https://github.com/jamcalli/Pulsarr)) `GPL-3.0` `Docker`
- [Pulse](https://pulserelay.pro) - 服务器性能监控和告警平台。 ([源代码](https://github.com/rcourtman/Pulse)) `GPL-3.0` `Docker`
- [Riemann](https://riemann.io/) - 灵活快速的事件处理器，支持复杂事件/指标分析。 ([源代码](https://github.com/riemann/riemann)) `EPL-1.0` `Java`
- [rtop](https://github.com/rapidloop/rtop) - 基于 SSH 的交互式远程系统监控工具。 `MIT` `Go`
- [ruptime](https://github.com/alexmyczko/ruptime) - 经典系统状态服务器。 `AGPL-3.0` `Shell`
- [Scanopy](https://scanopy.net) - Web 应用安全扫描平台。 ([源代码](https://github.com/scanopy/scanopy)) `GPL-3.0` `Docker`
- [Scrutiny](https://github.com/AnalogJ/scrutiny) - 硬盘 S.M.A.R.T 监控 Web UI，支持历史趋势与真实故障阈值。 `MIT` `Go`
- [Self-Hosted Metrics](https://self-hosted-metrics.com) - 服务器和服务的实时监控与状态检测平台。 ([源代码](https://github.com/kOlapsis/shm)) `GPL-3.0` `Docker`
- [selfh.st/icons](https://selfh.st/icons) - 服务器和服务的实时监控与状态检测平台。 ([源代码](https://github.com/selfhst/icons)) `GPL-3.0` `Docker`
- [Sensu](https://sensu.io/) - 针对弹性基础设施和分布式应用的监控工具。 ([源代码](https://github.com/sensu/sensu-go)) `MIT` `Go`
- [SigNoz](https://signoz.io) - 开源应用可观测性平台（DataDog/NewRelic 替代品）。支持分布式追踪、指标和日志管理。 ([源代码](https://github.com/SigNoz/signoz)) `MIT` `TypeScript/Go/Docker`
- [SoFE](https://github.com/chkpwd/sofe) - 服务器和服务的监控与告警平台。 `GPL-3.0` `Docker`
- [Speedtest Cli](https://github.com/sivel/speedtest-cli) - 自托管网络速度测试工具。 `MIT` `Docker`
- [Statping-ng](https://statping-ng.github.io) - 自托管状态页面和监控平台。 ([源代码](https://github.com/statping-ng/statping-ng)) `MIT` `Docker`
- [Status](https://github.com/dani3l0/Status) - 适合小型家庭服务器的简单轻量系统监控工具，带美观 Web 界面。 ([演示](https://status.enshittification.social/)) `MIT` `Python`
- [Synology Monitoring](https://github.com/kernelkaribou/synology-monitoring) - 服务器和服务的实时监控与状态检测平台。 `MIT` `Docker`
- [TestFlight Watcher](https://github.com/MaximilianGT500/testflight-watcher) - 服务器和服务的监控与告警平台。 AI 驱动的智能应用和智能体平台。 `MIT` `Docker`
- [Thruk](https://www.thruk.org/) - 多后端监控 Web 界面，支持 Naemon、Nagios、Icinga 和 Shinken。 ([源代码](https://github.com/sni/Thruk)) `GPL-1.0` `Perl`
- [Tianji](https://tianji.dev) - 一体化的网站分析、在线监控和服务状态面板（Umami + Uptime Kuma 的结合替代品）。 ([源代码](https://github.com/msgbyte/tianji)) `Apache-2.0` `TypeScript/Docker`
- [tirreno](https://www.tirreno.com/) - 应用层安全工具，保护应用程序免受威胁、欺诈和滥用。 ([演示](https://play.tirreno.com/), [源代码](https://github.com/tirrenotechnologies/tirreno)) `AGPL-3.0` `PHP/Docker`
- [Traefik Log Dashboard](https://github.com/hhftechnology/traefik-log-dashboard) - 现代化反向代理和负载均衡器。 `GPL-3.0` `Docker`
- [TraLa](https://www.trala.fyi/) - 服务器和服务的实时监控与状态检测平台。 ([源代码](https://github.com/dannybouwers/trala)) `GPL-3.0` `Docker`
- [Unblink](https://github.com/zapdos-labs/unblink) - 服务器和服务的监控与告警平台。 AI 驱动的智能应用和智能体平台。 `GPL-3.0` `Docker`
- [Uptime Kuma](https://uptime.kuma.pet/) - 现代化自托管监控工具，界面简洁，支持丰富的通知方式。 ([源代码](https://github.com/louislam/uptime-kuma)) `MIT` `Node.js`
- [Vigil](https://github.com/pineappledr/vigil) - 轻量级服务器和硬盘监控系统。 `MIT` `Docker`
- [Watchyourports](https://github.com/aceberg/WatchYourPorts) - 端口监控工具。 `MIT` `Docker`
- [Wazuh](https://wazuh.com/) - 统一 XDR 与 SIEM，保护终端和云工作负载。 ([源代码](https://github.com/wazuh/wazuh)) `GPL-2.0` `C`
- [Webmonitor](https://github.com/LogicJake/WebMonitor) - 服务器和服务的实时监控与状态检测平台。 `MIT` `Docker`
- [WGDashboard](https://github.com/WGDashboard/WGDashboard) - WGDashboard 是一个自托管的  应用。 `GPL-3.0` `Docker`
- [World Monitor](https://github.com/koala73/worldmonitor) - 实时全球情报监控仪表板，聚合多源信息。 `GPL-3.0` `Docker`
- [Zabbix](https://www.zabbix.com/) - 企业级网络与应用监控软件。 ([源代码](https://git.zabbix.com/projects/ZBX/repos/zabbix/browse)) `GPL-2.0` `C`


### 相册

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

“[相册软件](https://en.wikipedia.org/wiki/Gallery_Software) 是帮助用户发布或分享照片、图片、视频或其他数字媒体的软件。”

_相关: [静态网站生成器](#静态网站生成器), [流媒体 - 视频流媒体](#流媒体---视频流媒体), [内容管理系统（CMS）](#内容管理系统（cms）)_

- [Bibliotheca](https://github.com/pickles4evaaaa/bibliotheca) - 照片管理和相册展示平台。 `MIT` `Docker`
- [Chevereto](https://chevereto.com/) - 终极图片分享软件。在短短几分钟内创建您自己的个人图像托管网站。 ([源代码](https://github.com/chevereto/chevereto)) `AGPL-3.0` `PHP/Docker`
- [ChronoFrame](https://chronoframe.bh8.ga/) - 个人图库应用程序，具有在线照片管理功能，支持动态/实时照片和探索地图。 ([演示](https://lens.bh8.ga/), [源代码](https://github.com/HoshinoSuzumi/chronoframe)) `MIT` `Node.js/Docker`
- [Cupdate](https://alexgustafsson.github.io/cupdate/) - 容器化部署和管理工具。 AI 驱动的智能应用和智能体平台。 ([源代码](https://github.com/AlexGustafsson/cupdate)) `GPL-3.0` `Docker`
- [Damselfly](https://damselfly.info) - 针对大量图像集合的快速服务器端照片管理系统。包括人脸检测、人脸和物体识别、强大的搜索和 EXIF 关键字标记。支持 Linux、MacOS 和 Windows。 ([源代码](https://github.com/webreaper/damselfly)) `GPL-3.0` `Docker/C#/.NET`
- [Digiface](https://ladigitale.dev/digiface/) - 使用 Avataaars 库创建头像（法语文档）。 ([演示](https://ladigitale.dev/digiface/), [源代码](https://codeberg.org/ladigitale/digiface)) `AGPL-3.0` `Node.js`
- [docker-staticmaps](https://dietrichmax.github.io/docker-staticmaps/) - 容器化部署和管理工具。 地图和地理位置服务平台。 ([源代码](https://github.com/dietrichmax/docker-staticmaps)) `GPL-3.0` `Docker`
- [Ente](https://ente.com/) - 一个端到端加密的照片分享平台（Google Photos 和 Apple Photos 的替代品）。 ([源代码](https://github.com/ente/ente)) `AGPL-3.0` `Docker/Node.js/Go`
- [Flyimg](https://flyimg.io) - 实时调整和裁剪图像。使用ImageMagick、高效的缓存系统，获得经过MozJPEG、WebP或PNG优化的图像。 ([演示](https://demo.flyimg.io), [源代码](https://github.com/flyimg/flyimg)) `MIT` `Docker`
- [Foldergram](https://foldergram.github.io) - 照片管理和相册展示平台。 ([源代码](https://github.com/foldergram/foldergram)) `GPL-3.0` `Docker`
- [Hivisionidphotos](https://github.com/Zeyi-Lin/HivisionIDPhotos) - 照片管理和相册展示平台。 `MIT` `Docker`
- [HomeGallery](https://home-gallery.org) - 浏览个人照片和视频，支持标签、移动端友好和 AI 驱动的图片发现。 ([演示](https://demo.home-gallery.org), [源代码](https://github.com/xemle/home-gallery)) `MIT` `Node.js/Docker`
- [Imagor Studio](https://imagor.net) - 照片管理和相册展示平台。 ([源代码](https://github.com/cshum/imagor-studio)) `GPL-3.0` `Docker`
- [Immich-Frame](https://github.com/immichFrame/ImmichFrame) - 高性能自托管照片和视频备份方案，支持 AI 识别。 `GPL-3.0` `Docker`
- [Immich Kiosk](https://github.com/damongolding/immich-kiosk) - 轻量级幻灯片放映工具，可在自助终端设备和浏览器上运行，并使用 Immich 作为数据源。 ([客户端](https://github.com/immich-app/immich)) `GPL-3.0` `Docker/Go`
- [Immich Power Tools](https://immich-power-tools.featureos.app/) - 高性能自托管照片和视频备份方案，支持 AI 识别。 ([源代码](https://github.com/immich-power-tools/immich-power-tools)) `GPL-3.0` `Docker`
- [Immich](https://immich.app/) - 直接从您的手机备份照片和视频的解决方案（Google Photos 的替代品）。 ([演示](https://github.com/immich-app/immich#demo), [源代码](https://github.com/immich-app/immich)) `AGPL-3.0` `Docker`
- [Kriti Images](https://kritiimages.com) - 照片管理和相册展示平台。 ([源代码](https://github.com/kritihq/kriti-images)) `Apache-2.0` `Docker`
- [LibrePhotos](https://github.com/LibrePhotos/librephotos) - 照片管理服务，注重酷炫的图表展示（Google Photos 的替代品）。 ([客户端](https://docs.librephotos.com/docs/user-guide/mobile/)) `MIT` `Python/Docker`
- [Lychee](https://lycheeorg.github.io/) - 基于网格与相册的照片管理系统。 ([源代码](https://github.com/LycheeOrg/Lychee)) `MIT` `PHP/Docker`
- [Mazanoke](https://MAZANOKE.com) - 照片管理和相册展示平台。 ([源代码](https://github.com/civilblur/mazanoke)) `GPL-3.0` `Docker`
- [Mediagoblin](https://mediagoblin.org) - 任何人都可以搭建的媒体发布平台（Flickr、YouTube、SoundCloud 的替代品）。 ([源代码](https://git.savannah.gnu.org/cgit/mediagoblin.git/tree/)) `AGPL-3.0` `Python`
- [Memtly](https://docs.memtly.com/) - 活动照片分享平台与图库，带有幻灯片功能，宾客可通过二维码浏览和分享回忆。 ([演示](https://demo.memtly.com/), [源代码](https://github.com/Memtly/Memtly.Community)) `GPL-3.0` `C#/Docker`
- [Morss](https://github.com/pictuga/morss) - 照片管理和相册展示平台。 `MIT` `Docker`
- [Nextcloud Memories](https://memories.gallery/) - 快速、现代化和先进的照片管理套件。作为Nextcloud应用运行。 ([演示](https://demo.memories.gallery/apps/memories/), [源代码](https://github.com/pulsejet/memories)) `AGPL-3.0` `PHP`
- [Photofield](https://github.com/SmilyOrg/photofield) - 实验性的快速照片查看器。 `MIT` `Docker/Go`
- [Photonix](https://github.com/photonixapp/photonix) - 照片管理和相册展示平台。 `MIT` `Docker`
- [Photopea](https://github.com/photopea/photopea) - 照片管理和相册展示平台。 `MIT` `Docker`
- [PhotoPrism](https://photoprism.org) - 由Go和Google TensorFlow支持的个人照片管理。浏览、组织和共享您的个人照片集，使用最新技术自动标记和查找图片。 ([演示](https://demo.photoprism.app/library/browse), [源代码](https://github.com/photoprism/photoprism)) `AGPL-3.0` `Go/Docker`
- [Photoshow](https://github.com/thibaud-rohmer/PhotoShow) - 照片管理和相册展示平台。 `MIT` `Docker`
- [Photoview](https://photoview.github.io/) - 面向个人服务器的简洁且用户友好的照片图库。它专为摄影师打造，旨在提供一种轻松、快速的目录浏览方式，即使面对成千上万张高分辨率照片也能流畅使用。 ([演示](https://photoview.github.io/), [源代码](https://github.com/photoview/photoview)) `GPL-3.0` `Go/Docker`
- [Pichome](https://github.com/zyx0814/Pichome) - 照片管理和相册展示平台。 `MIT` `Docker`
- [Picx](https://github.com/XPoet/picx) - 照片管理和相册展示平台。 `MIT` `Docker`
- [PiGallery 2](https://bpatrik.github.io/pigallery2/) - 以目录为核心的照片图库网站，界面丰富，并针对低资源服务器运行进行了优化。 ([源代码](https://github.com/bpatrik/pigallery2)) `MIT` `Docker/Node.js`
- [Piwigo](https://piwigo.org/) - 用于 web 的相册软件，由积极的用户和开发人员社区构建。 ([源代码](https://github.com/Piwigo/Piwigo)) `GPL-2.0` `PHP`
- [PruneMate](https://prunemate.org) - 容器化部署和管理工具。 ([源代码](https://github.com/anoniemerd/PruneMate)) `GPL-3.0` `Docker`
- [Rgallery](https://github.com/robbymilo/rgallery) - 照片管理和相册展示平台。 `MIT` `Docker`
- [ShotShare](https://github.com/mdshack/shotshare) - 照片管理和相册展示平台。 `MIT` `Docker`
- [SnapOtter](https://snapotter.com) - 200 多种用于转换和编辑图片、视频、音频和 PDF 的 Web 工具套件，包含基于图层的图像编辑器、OCR、转录、背景移除和批处理管道（SmallPDF、iLovePDF、CloudConvert 的替代品）。 ([演示](https://demo.snapotter.com), [源代码](https://github.com/snapotter-hq/SnapOtter)) `AGPL-3.0` `Docker`
- [SPIS](https://github.com/gbbirkisson/spis) - 一个简单、轻量且快速的媒体服务器，具有良好的移动支持。 `GPL-3.0` `Docker/Rust`
- [This week in past](https://github.com/RouHim/this-week-in-past) - 聚合了来自以往年份的本周拍摄的图片，并在网页上以简单的幻灯片形式呈现。 `MIT` `Docker/Rust`
- [Thumbor](http://thumbor.org/) - 一项智能图像服务，支持按需裁剪、调整大小、应用滤镜和优化图像。 ([源代码](https://github.com/thumbor/thumbor)) `MIT` `Python/Docker`
- [Unregistry](https://github.com/psviderski/unregistry) - 容器化部署和管理工具。 AI 驱动的智能应用和智能体平台。 `GPL-3.0` `Docker`
- [withoutbg](https://github.com/withoutbg/withoutbg-inference) - withoutbg 是一个自托管的  应用。 `GPL-3.0` `Docker`
- [WoLi WebGUI](https://github.com/RemyFV/WoLi-webgui) - 文件传输和共享工具。 `MIT` `Docker`
- [WUD](https://getwud.github.io/wud/) - 容器化部署和管理工具。 ([源代码](https://github.com/getwud/wud)) `GPL-3.0` `Docker`
- [Zenphoto](https://www.zenphoto.org/) - 开源图库和CMS项目。 ([源代码](https://github.com/zenphoto/zenphoto)) `GPL-2.0` `PHP`


### 知识管理

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[知识管理](https://en.wikipedia.org/wiki/Knowledge_management)是有关创造、共享、使用和管理知识和信息的方法的集合。

_相关: [笔记工具](#笔记工具), [维基](#维基), [数据库管理](#数据库管理)_

- [Ackify](https://ackify.eu) - 🔏 Proof of Read. 合规 made 简单. ([源代码](https://github.com/kOlapsis/ackify)) `GPL-3.0` `Go`
- [Alexandrie](https://alexandrie-hub.fr) - 📚 The 开源, offline-first Notion, Obsidian & Confluence alternative. Advanced Markdown, multi-tenant 团队, OIDC/SSO, and local S3 backups. 部署 in one command. ([源代码](https://github.com/Smaug6739/Alexandrie)) `GPL-3.0` `TypeScript/Docker`
- [Anchor](https://github.com/ZhFahim/anchor) - Offline first, self hostable 笔记 taking application。 `GPL-3.0` `TypeScript`
- [Atlantis](https://github.com/Fantastic-Computing-Machine/atlantis) - 知识库和文档管理平台。 `MIT` `Docker`
- [Atomic Server](https://atomicserver.eu/) - 具有文档（类似于 Notion）、表格、搜索和强大的关联数据 API 的知识图数据库。轻量级、非常快速，且无运行时依赖。 ([演示](https://atomicdata.dev/), [源代码](https://github.com/ontola/atomic-server)) `MIT` `Docker/Rust`
- [Cryptgeon](https://cryptgeon.org/) - 知识管理和文档协作平台。 地图和地理位置服务平台。 ([源代码](https://github.com/cupcakearmy/cryptgeon)) `GPL-3.0` `Docker`
- [Digimindmap](https://ladigitale.dev/digimindmap/#/) - 创建简单的思维导图（法语文档）。 ([演示](https://ladigitale.dev/digimindmap/#/), [源代码](https://codeberg.org/ladigitale/digimindmap)) `AGPL-3.0` `Node.js/PHP`
- [Docusaurus](https://docusaurus.io) - Docusaurus 是一个自托管的  应用。 ([源代码](https://github.com/facebook/docusaurus)) `GPL-3.0` `Docker`
- [DumbPad](https://github.com/DumbWareio/DumbPad) - DumbPad 是一个自托管的  应用。 `Apache-2.0` `Docker`
- [EteSync](https://www.etesync.com) - 知识管理和文档协作平台。 日历和日程管理服务。 ([源代码](https://github.com/etesync/server)) `MIT` `Docker`
- [eziwiki](https://github.com/i3months/eziwiki) - eziwiki 是一个自托管的  应用。 `Apache-2.0` `Docker`
- [Glass Keep](https://github.com/nikunjsingh93/react-glass-keep) - Glass Keep 是一个自托管的  应用。 `Apache-2.0` `Docker`
- [Haptic](https://haptic.md) - Haptic 是一个自托管的  应用。 ([源代码](https://github.com/chroxify/haptic)) `Apache-2.0` `Docker`
- [LibreKB](https://librekb.com/) - 基于 Web 的知识库解决方案。简单的 Web 应用，可在几乎所有支持 PHP 和 MySQL 的 Web 服务器或托管提供商上运行。 ([源代码](https://github.com/michaelstaake/LibreKB/)) `GPL-3.0` `PHP`
- [Marmot](https://marmotdata.io) - 数据目录，用于发现和整理技术栈中的数据库、API、消息队列和管道等数据资产。 ([演示](https://demo.marmotdata.io), [源代码](https://github.com/marmotdata/marmot)) `MIT` `Docker`
- [memEx](https://memex-app.shibao.dev) - 受 Zettelkasten 和 org-mode 启发的结构化个人知识库。 ([源代码](https://gitlab.com/shibaobun/memex)) `AGPL-3.0` `Docker`
- [Minne](https://github.com/perstarkse/minne) - 知识管理和文档协作平台。 电子书和阅读管理平台。 `GPL-3.0` `Docker`
- [MkDocs](https://www.mkdocs.org) - 基于 Markdown 的项目文档生成器，简洁快速。 ([源代码](https://github.com/mkdocs/mkdocs)) `Apache-2.0` `Docker`
- [Nanote](https://github.com/omarmir/nanote) - Nanote 是一个自托管的  应用。 `GPL-3.0` `Docker`
- [NoteDiscovery](https://www.notediscovery.com/) - 采用纯文件存储的 Markdown 笔记应用，带图谱视图和 MCP 集成（Obsidian、Notion 的替代品）。 ([演示](https://gamosoft-notediscovery-demo.hf.space), [源代码](https://github.com/gamosoft/NoteDiscovery)) `MIT` `Docker/Python`
- [Owlistic](https://owlistic-notes.github.io/owlistic/) - Owlistic 是一个自托管的  应用。 ([源代码](https://github.com/owlistic-notes/owlistic)) `MIT` `Docker`
- [Pepperminty Wiki](https://peppermint.mooncarrot.space/) - 知识管理和文档协作平台。 AI 驱动的智能应用和智能体平台。 ([源代码](https://github.com/sbrl/Pepperminty-Wiki)) `GPL-3.0` `Docker`
- [PortNote](https://github.com/crocofied/PortNote) - 知识管理和文档协作平台。 网站统计和数据分析平台。 `MIT` `Docker`
- [Poznote](https://poznote.com) - Poznote 是一个自托管的  应用。 ([源代码](https://github.com/timothepoznanski/poznote)) `GPL-3.0` `Docker`
- [Project N.O.M.A.D.](https://github.com/Crosstalk-Solutions/project-nomad) - Project N.O.M.A.D. 是一个自托管的  应用。 `GPL-3.0` `Docker`
- [ProperDocs](https://properdocs.org/) - 知识库和文档管理平台。 ([源代码](https://github.com/ProperDocs/properdocs)) `GPL-3.0` `Docker`
- [Silicon Notes](https://github.com/cu/silicon) - Silicon Notes 是一个自托管的  应用。 `GPL-3.0` `Docker`
- [SiYuan](https://b3log.org/siyuan/) - 一个隐私优先的个人知识管理软件，使用typescript和golang编写。 ([源代码](https://github.com/siyuan-note/siyuan)) `AGPL-3.0` `Docker/Go`
- [SkySend](https://skysend.app) - 知识管理和文档协作平台。 文件传输和共享工具。 ([源代码](https://github.com/Skyfay/SkySend)) `GPL-3.0` `Docker`
- [Speakr](https://github.com/murtaza-nasir/speakr) - Speakr 是一个自托管的  应用。 `GPL-3.0` `Docker`
- [Sticky](https://www.sticky.today) - Sticky 是一个自托管的  应用。 ([源代码](https://github.com/hamzasaleem2/sticky)) `GPL-3.0` `Docker`
- [TeamMapper](https://github.com/b310-digital/teammapper) - 托管并创建自己的思维导图。与团队共享思维导图会话，并在思维导图上进行实时协作。 ([演示](https://map.kits.blog)) `MIT` `Docker/Node.js`
- [Zen Notes](https://www.sheshbabu.com/zen/) - Zen Notes 是一个自托管的  应用。 ([源代码](https://github.com/sheshbabu/zen)) `GPL-3.0` `Docker`
- [ZenNotes](https://zennotes.org) - ZenNotes 是一个自托管的  应用。 ([源代码](https://github.com/ZenNotes/zennotes)) `GPL-3.0` `Docker`


### 社区支持农业（CSA）

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

用于社区支持的农业和食品合作社的管理和行政工具。

_相关: [电子商务](#电子商务)_

- [ACP Admin](https://acp-admin.ch/) - CSA 管理。管理成员、订阅、交付、投放地点、成员参与、发票和电子邮件（文档以法语提供）。 ([源代码](https://github.com/csa-admin-org/csa-admin)) `MIT` `Ruby`
- [FoodCoopShop](https://www.foodcoopshop.com/) - 面向食品合作社的用户友好型软件。 ([源代码](https://github.com/foodcoopshop/foodcoopshop)) `AGPL-3.0` `PHP/Docker`
- [Foodsoft](https://foodcoops.net/) - 管理非营利食品合作社（产品目录、订购、会计、工作安排）。 ([源代码](https://github.com/foodcoops/foodsoft)) `AGPL-3.0` `Docker/Ruby`
- [Hive-Pal](https://hivepal.app) - 移动优先的养蜂管理应用，用于跟踪蜂箱、检查、蜂王记录和设备，优化了现场使用的数据输入流程。 ([演示](https://hivepal.app), [源代码](https://github.com/martinhrvn/hive-pal)) `MIT` `Node.js/Docker`
- [juntagrico](https://juntagrico.org/) - 社区花园和蔬菜合作社的管理平台。 ([源代码](https://github.com/juntagrico/juntagrico)) `LGPL-3.0` `Python`
- [Open Food Network](https://www.openfoodnetwork.org/) - 本地食品的在线市场。它支持一系列独立的在线食品商店，将农民和食品中心与个人和本地企业连接起来。 ([源代码](https://github.com/openfoodfoundation/openfoodnetwork)) `AGPL-3.0` `Ruby`
- [OpenOlitor](https://openolitor.org/) - OpenOlitor是一个社区支持农业团体的管理平台。 ([源代码](https://github.com/OpenOlitor/openolitor-server)) `AGPL-3.0` `Scala`
- [teikei](https://github.com/teikei/teikei) - 一款基于众包数据的社区支持农业地图的网络应用。 ([演示](https://ernte-teilen.org/karte/#/)) `AGPL-3.0` `Node.js`


### 笔记工具

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[笔记编辑](https://en.wikipedia.org/wiki/Note-taking)器。

_相关: [维基](#维基)_

- [AFFiNE](https://affine.pro) - 下一代知识库，融合文档、白板和数据库，Notion 和 Miro 的开源替代品。 ([源代码](https://github.com/toeverything/AFFiNE)) `MIT` `TypeScript/Docker`
- [Audiodock](https://github.com/NasDock/AudioDock) - 声仓（AudioDock）一款音乐和有声书一体的本地化播放器，支持多端同步。 `MIT` `TypeScript/Docker`
- [Benotes](https://github.com/fr0tt/benotes) - An 开源 自托管 笔记 and bookmarks taking web app. `MIT` `PHP/Docker`
- [Blinko](https://blinko.space/) - 一款带有 AI 功能的个人笔记工具。 ([源代码](https://github.com/blinkospace/blinko)) `AGPL-3.0` `Docker`
- [Codex.docs](https://github.com/codex-team/codex.docs) - Free 文档 app powered by Editor.js ecosystem。 `MIT` `TypeScript`
- [Crumbs](https://github.com/bretzel-app/crumbs) - Crumbs by Bretzel - a 自托管, 隐私-first Google Keep alternative. Capture your thoughts, ideas and 笔记. Built with SvelteKit. `MIT` `TypeScript`
- [Dailynotes](https://github.com/m0ngr31/DailyNotes) - Dailynotes 是一个自托管的  应用。 `MIT` `Docker`
- [DailyTxT](https://github.com/PhiTux/DailyTxT) - 加密日记Web应用，可保存每天的个人记忆。包括搜索功能和加密文件上传。 ([演示](https://dailytxt.phitux.de)) `MIT` `Docker`
- [Dnote](https://github.com/dnote/dnote) - Dnote 是一个自托管的  应用。 `MIT` `Docker`
- [Dockdash](https://github.com/dougmaitelli/DockDash) - Dockdash 是一个自托管的  应用。 `MIT` `Docker`
- [Docling](https://github.com/docling-project/docling) - Docling 是一个自托管的  应用。 `MIT` `Docker`
- [Docs Scraper](https://github.com/meilisearch/docs-scraper) - Docs Scraper 是一个自托管的  应用。 `MIT` `Docker`
- [Docs](https://docs.numerique.gouv.fr/) - 可扩展的协作式笔记、维基和文档平台。 ([源代码](https://github.com/suitenumerique/docs)) `MIT` `K8S`
- [draw.io](https://draw.io) - 用于制作流程图、流程图、组织图、UML、ER和网络图的图表软件。 ([源代码](https://github.com/jgraph/drawio)) `Apache-2.0` `JavaScript/Docker`
- [Drydock](https://github.com/CodesWhat/drydock) - Drydock 是一个自托管的  应用。 `MIT` `Docker`
- [Fast Note Sync](https://github.com/haierkeys/obsidian-fast-note-sync) - 可私有化部署的 Obsidian 多端实时笔记同步插件，支持自动备份、版本历史和在线协作。需配合独立服务端使用。 `Apache-2.0` `TypeScript/Node.js`
- [flatnotes](https://github.com/dullage/flatnotes) - 一个无数据库的笔记网页应用，使用扁平文件夹中的 Markdown 文件进行存储。 ([演示](https://demo.flatnotes.io)) `MIT` `Docker`
- [Gitnote Extensions](https://github.com/zhaopengme/gitnote-extensions) - Gitnote Extensions 是一个自托管的  应用。 `MIT` `Docker`
- [HedgeDoc](https://hedgedoc.org/) - 跨所有平台的实时协作Markdown笔记，以前被称为CodiMD和HackMD CE。 ([演示](https://demo.hedgedoc.org/), [源代码](https://github.com/hedgedoc/hedgedoc)) `AGPL-3.0` `Docker/Node.js`
- [Ignis](https://github.com/Nystik-gh/ignis) - 将 Obsidian 以自托管 Web 应用方式运行，通过 Obsidian 本地插件桥接，实现浏览器端访问。 `AGPL-3.0` `Node.js/Docker`
- [Joplin](https://joplinapp.org/) - 具备 Markdown 编辑器和加密支持的笔记应用，适用于移动和桌面平台。在客户端运行，并通过自建 Nextcloud 实例或类似服务同步（Evernote 的替代品）。 ([源代码](https://github.com/laurent22/joplin)) `MIT` `Node.js`
- [Jotty](https://jotty.page) - 轻量但功能强大的个人文件管理、笔记和清单替代方案。 ([源代码](https://github.com/fccview/jotty)) `AGPL-3.0` `Docker`
- [Livebook](https://livebook.dev) - 实时协作的基于Markdown的笔记本应用，支持运行Elixir代码片段、TeX和Mermaid图表。可通过Docker或Elixir轻松部署。 ([源代码](https://github.com/livebook-dev/livebook)) `Apache-2.0` `Elixir/Docker`
- [Many Notes](https://github.com/brufdev/many-notes) - 以简洁为设计理念的 Markdown 笔记 Web 应用。 `MIT` `Docker`
- [Memos](https://usememos.com/) - 基于 SQLite 数据库文件运行的知识库。 ([演示](https://demo.usememos.com/explore), [源代码](https://github.com/usememos/memos)) `MIT` `Docker/Go`
- [Mindoc](https://github.com/mindoc-org/mindoc) - Mindoc 是一个自托管的  应用。 `MIT` `Docker`
- [Mindwtr](https://mindwtr.app) - Mindwtr 是一个自托管的  应用。 ([源代码](https://github.com/dongdongbh/Mindwtr)) `GPL-3.0` `Docker`
- [Minimamemosa](https://github.com/niteenautade/minimamemosa) - Minimamemosa 是一个自托管的  应用。 `MIT` `Docker`
- [Moredoc](https://github.com/mnt-ltd/moredoc) - Moredoc 是一个自托管的  应用。 `MIT` `Docker`
- [Neverkin](https://neverkin.com/) - 协作写作、世界观构建和 D&D 战役规划应用，提供整理笔记和故事的工具。 ([演示](https://app.neverkin.com/guest-login), [源代码](https://github.com/Tenebrie/neverkin/)) `GPL-3.0` `Node.js/Docker`
- [Note Mark](https://notemark.docs.enchantedcode.co.uk/) - 极简的基于 Web 的 Markdown 笔记应用。 ([源代码](https://github.com/enchant97/note-mark)) `AGPL-3.0` `Docker`
- [Notea](https://github.com/notea-org/notea) - Notea 是一个自托管的  应用。 `MIT` `Docker`
- [Noteflow](https://github.com/Xafloc/NoteFlow) - Noteflow 是一个自托管的  应用。 `MIT` `Docker`
- [Notepad](https://github.com/Athlon1600/notepad) - Notepad 是一个自托管的  应用。 `MIT` `Docker`
- [Notes](https://github.com/TriliumNext/Notes) - Notes 是一个自托管的  应用。 `MIT` `Docker`
- [Notesnook](https://notesnook.com) - 开源端到端加密笔记应用（Evernote 替代品）。支持 Markdown、标签、组织和跨平台同步。 ([源代码](https://github.com/streetwriters/notesnook)) `GPL-3.0` `TypeScript/Docker`
- [Nowen Note](https://github.com/cropflre/nowen-note) - Nowen Note 是一个自托管的  应用。 `MIT` `Docker`
- [Obsidian LiveSync](https://github.com/vrtmrz/obsidian-livesync) - Obsidian 笔记的社区同步插件，支持自托管。 `GPL-3.0` `Docker`
- [Obsidian Releases](https://github.com/obsidianmd/obsidian-releases) - 本地优先的笔记和知识管理平台。 `MIT` `Docker`
- [Obsidian](https://github.com/Jackiexiao/obsidian) - 本地优先的笔记和知识管理平台。 `MIT` `Docker`
- [Onenvr](https://github.com/cyb3rdoc/onenvr) - Onenvr 是一个自托管的  应用。 `MIT` `Docker`
- [Open Notebook](https://github.com/lfnovo/open-notebook) - Open Notebook 是一个自托管的  应用。 `MIT` `Docker`
- [Overleaf](https://www.overleaf.com/) - 基于Web的协作LaTeX编辑器。 ([源代码](https://github.com/overleaf/overleaf)) `AGPL-3.0` `Ruby`
- [Pandawiki](https://github.com/chaitin/PandaWiki) - Pandawiki 是一个自托管的  应用。 `MIT` `Docker`
- [Plainpad](https://plainpad.org) - 面向云端的现代笔记应用，充分利用了渐进式 Web 应用技术的优势特性。 ([演示](https://demo.plainpad.org), [源代码](https://github.com/alextselegidis/plainpad)) `GPL-3.0` `PHP`
- [plumio](https://plumio.app/) - 支持实时预览、文档加密、多用户和多组织的 Markdown 笔记应用。 ([演示](https://demo.plumio.app/homepage), [源代码](https://github.com/albertasaftei/plumio)) `AGPL-3.0` `Node.js/Docker`
- [Showdoc](https://github.com/star7th/showdoc) - Showdoc 是一个自托管的  应用。 `MIT` `Docker`
- [SilverBullet](https://silverbullet.md/) - 为黑客思维人群优化的笔记应用程序。 ([演示](https://play.silverbullet.md/), [源代码](https://github.com/silverbulletmd/silverbullet), [客户端](https://silverbullet.md/Libraries)) `MIT` `Docker/Deno`
- [Standalone](https://github.com/standardnotes/standalone) - Standalone 是一个自托管的  应用。 `MIT` `Docker`
- [Standard Notes](https://docs.standardnotes.com/self-hosting/getting-started) - 简单而私密的笔记应用。在完成更多工作的同时保护您的隐私。这就是Standard Notes。 ([演示](https://app.standardnotes.com/), [源代码](https://github.com/standardnotes/app)) `GPL-3.0` `Ruby`
- [Streamdock](https://github.com/limmer55/streamdock) - Streamdock 是一个自托管的  应用。 `MIT` `Docker`
- [Tiddlywiki5](https://github.com/Jermolene/TiddlyWiki5) - Tiddlywiki5 是一个自托管的  应用。 `MIT` `Docker`
- [Tolaria](https://github.com/refactoringhq/tolaria) - Tolaria 是一个自托管的  应用。 `MIT` `Docker`
- [Trilium](https://github.com/zadam/trilium) - Trilium 是一个自托管的  应用。 `MIT` `Docker`
- [TriliumNext Notes](https://github.com/TriliumNext/Trilium) - 跨平台分层笔记应用，专注于构建大型个人知识库（Trilium Notes 的分支）。 `AGPL-3.0` `Node.js/Docker/K8S`
- [Turtl](https://turtl.it/) - 完全私密的个人数据库和笔记应用。 ([源代码](https://github.com/turtl)) `GPL-3.0` `CommonLisp`
- [Vscode Memo](https://github.com/svsool/vscode-memo) - Vscode Memo 是一个自托管的  应用。 `MIT` `Docker`
- [Writing](https://josephernest.github.io/writing/) - 轻量级无干扰文本编辑器，基于浏览器（支持Markdown和LaTeX）。写作时无延迟。 ([源代码](https://github.com/josephernest/writing)) `MIT` `JavaScript`
- [Wxpusher Docs](https://github.com/wxpusher/wxpusher-docs) - Wxpusher Docs 是一个自托管的  应用。 `MIT` `Docker`
- [Xnote](https://github.com/xupingmao/xnote) - Xnote 是一个自托管的  应用。 `MIT` `Docker`


### 维基

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[维基](https://en.wikipedia.org/wiki/Wiki) 是一种由其观众直接使用 Web 浏览器协作编辑和管理的出版物。

_相关: [笔记工具](#笔记工具), [静态网站生成器](#静态网站生成器), [知识管理](#知识管理)_

_另见: [Wikimatrix](https://www.wikimatrix.org/), [wiki软件清单 - Wikipedia](https://en.wikipedia.org/wiki/List_of_wiki_software), [wiki软件比较 - Wikipedia](https://en.wikipedia.org/wiki/Comparison_of_wiki_software)_

- [AmuseWiki](https://amusewiki.org/) - Amusewiki 基于 Emacs Muse 标记语言，基本上与原始实现保持兼容。它可以作为只读站点、作为经过审核的维基，或者作为完全开放的维基，甚至作为私有站点使用。 ([源代码](https://github.com/melmothx/amusewiki)) `GPL-1.0` `Perl/Docker`
- [BookStack](https://www.bookstackapp.com/) - 组织和存储信息。以类似书籍的方式存储文档。 ([演示](https://www.bookstackapp.com/#demo), [源代码](https://codeberg.org/bookstack/bookstack)) `MIT` `PHP/Docker`
- [django-wiki](https://github.com/django-wiki/django-wiki) - 拥有复杂功能的维基系统，可简单集成且具有出色的界面。以风格存储您的知识：使用Django模型。 ([演示](https://demo.django-wiki.org/)) `GPL-3.0` `Python`
- [DOCAT](https://github.com/docat-org/docat) - 托管您的文档。简单。有版本。时尚。 `MIT` `Python/Docker`
- [docmost Community Edition](https://docmost.com/) - 协作型 Wiki 和文档软件（Confluence、Notion 的替代品）。 ([源代码](https://github.com/docmost/docmost)) `AGPL-3.0` `Docker/Node.js`
- [Docmost](https://docmost.com) - 开源协作维基和文档平台，Notion 和 Confluence 的替代品，支持实时协作和 Markdown。 ([源代码](https://github.com/docmost/docmost)) `AGPL-3.0` `TypeScript/Docker`
- [Documize](https://documize.com) - 现代文档和Wiki软件，内置工作流，单个二进制可执行文件，只需带上 MySQL/Percona。 ([源代码](https://github.com/documize/community)) `AGPL-3.0` `Go`
- [Dokuwiki](https://www.dokuwiki.org/DokuWiki) - 易于使用、轻量级、符合标准的维基引擎，具有简单的语法，允许在维基之外阅读数据。所有数据都存储在纯文本文件中，因此不需要数据库。 ([源代码](https://github.com/dokuwiki/dokuwiki)) `GPL-2.0` `PHP`
- [Feather Wiki](https://feather.wiki) - 一个极速且无限扩展的工具，用于创建个人非线性笔记本、数据库和维基，完全自包含，运行在您的浏览器中，仅大小为58千字节。 ([演示](https://feather.wiki/?page=gallery#wikis), [源代码](https://codeberg.org/Alamantus/FeatherWiki), [客户端](https://feather.wiki/?page=gallery#extensions)) `AGPL-3.0` `JavaScript`
- [Gitit](https://github.com/jgm/gitit) - 存储页面和上传文件于Git存储库的维基程序，可以使用VCS命令行工具或维基的Web界面进行修改。 `GPL-2.0` `Haskell`
- [LeafWiki](https://github.com/perber/leafwiki) - 以文件夹为中心的快速 Wiki，支持快速编辑、树形导航和基于磁盘的 Markdown 存储。 ([演示](https://demo.leafwiki.com)) `MIT` `Docker/Go`
- [Mediawiki](https://www.mediawiki.org/wiki/MediaWiki) - 为维基百科及所有维基媒体项目提供支持的维基软件，每月服务数亿用户。 ([演示](https://en.wikipedia.org/wiki/Main_Page), [源代码](https://phabricator.wikimedia.org/source/mediawiki/)) `GPL-2.0` `PHP`
- [Otter Wiki](https://otterwiki.com/) - 使用Markdown的简单易用的Wiki软件。 ([源代码](https://github.com/redimp/otterwiki)) `MIT` `Docker`
- [PmWiki](https://www.pmwiki.org) - 基于Wiki的系统，用于协同创建和维护网站。 `GPL-3.0` `PHP`
- [Raneto](https://raneto.com/) - 使用静态 Markdown 文件的知识库平台。 ([源代码](https://github.com/ryanlelek/Raneto)) `MIT` `Node.js`
- [TiddlyWiki](https://tiddlywiki.com/) - 可重复使用的非线性个人 Web 笔记本。 ([源代码](https://github.com/TiddlyWiki/TiddlyWiki5)) `BSD-3-Clause` `Node.js`
- [Tiki](https://tiki.org/HomePage) - 具有最多内置功能的 Wiki CMS Groupware。 ([演示](https://tiki.org/Try-Tiki), [源代码](https://gitlab.com/tikiwiki/tiki)) `LGPL-2.1` `PHP`
- [W](https://w.club1.fr) - 轻量级、多用户、平面文件数据库的 Wiki 引擎。快速创建页面并使用 Markdown/HTML/CSS/JS 在浏览器中编辑。与其他 Wiki 的主要区别在于，鼓励您单独自定义每个页面的样式。 ([源代码](https://github.com/vincent-peugnet/wcms)) `AGPL-3.0` `PHP`
- [WackoWiki](https://wackowiki.org/) - 轻量且易于安装的多语言 Wiki 引擎。 ([源代码](https://github.com/WackoWiki/wackowiki)) `BSD-3-Clause` `PHP`
- [Wiki-Go](https://leomoon.com/downloads/web-apps/wiki-go/) - 现代、功能丰富、无需数据库的扁平文件 Wiki 平台。 ([演示](https://wikigo.leomoon.com), [源代码](https://github.com/leomoon-studios/wiki-go)) `GPL-3.0` `Go/Docker`
- [Wiki.js](https://js.wiki/) - 使用Git和Markdown的现代、轻量且功能强大的Wiki应用程序。 ([演示](https://docs.requarks.io), [源代码](https://github.com/Requarks/wiki)) `AGPL-3.0` `Node.js/Docker/K8S`
- [WikiDocs](https://www.wikidocs.app/) - 一个无数据库的 Markdown 纯文本 wiki 引擎。 ([源代码](https://github.com/Zavy86/WikiDocs)) `MIT` `PHP/Docker`
- [WiKiss](https://wikiss.tuxfamily.org/) - Wiki，简单易用且易于安装。 `GPL-2.0` `PHP`
- [XWiki](https://www.xwiki.org) - 第二代维基，允许用户通过强大的基于扩展的架构扩展其功能。 ([演示](https://www.xwikiplayground.org/xwiki/bin/view/Main/), [源代码](https://github.com/xwiki/xwiki-platform)) `LGPL-2.1` `Java/Docker/deb`
- [Zim](https://zim-wiki.org/) - 用于维护wiki页面集合的图形文本编辑器。每个页面可以包含到其他页面的链接、简单格式和图片。 ([源代码](https://github.com/zim-desktop-wiki/zim-desktop-wiki)) `GPL-2.0` `Python/deb`


### 网络工具

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

网络工具是帮助管理、监控和排查计算机网络故障的工具和软件。

_另见: [awesome-sysadmin/Monitoring](https://github.com/awesome-foss/awesome-sysadmin#monitoring)_

- [beelzebub](https://beelzebub-honeypot.com/) `⚠` - 一个蜜罐框架，旨在提供高度安全的环境，用于检测和分析网络攻击。 ([源代码](https://github.com/beelzebub-labs/beelzebub)) `MIT` `Docker/K8S/Go`
- [Canary Tokens](https://canarytokens.org) - 生成轻量级的嵌入式蜜罐触发器（称为金丝雀令牌）以检测未授权的访问。 ([源代码](https://github.com/thinkst/opencanary)) `BSD-3-Clause` `Docker/Python`
- [DumbWhoIs](https://dumbwhois.dumbware.io/) - 域名 WHOIS 信息查询工具。 ([源代码](https://github.com/DumbWareio/DumbWhoIs)) `GPL-3.0` `Docker`
- [MyIP](https://ipcheck.ing) `⚠` - 全功能 IP 工具箱。轻松检查您的 IP 地址、IP 地理位置、DNS 泄漏检查、WebRTC 连接检查、速度测试、ping 测试、MTR 测试、检查网站可用性等。 ([演示](https://ipcheck.ing), [源代码](https://github.com/jason5ng32/MyIP)) `MIT` `Node.js/Docker`
- [MySpeed](https://myspeed.dev/) - 速度测试分析软件，可显示您长达30天的互联网速度。 ([源代码](https://github.com/gnmyt/myspeed)) `MIT` `Docker/Node.js`
- [NetAlertX](https://netalertx.com/) - 网络入侵和存在检测器。扫描连接到您网络的设备，并在发现新的未知设备时发出警报。 ([源代码](https://github.com/netalertx/NetAlertX)) `GPL-3.0` `Docker`
- [PlugNPiN](https://deepspace2.github.io/PlugNPiN) - 自动抓取带有特定标签的容器，并在 Pi-Hole/AdGuard Home 中创建本地 DNS/CNAME 记录、在 Nginx Proxy Manager 中创建代理主机。 ([源代码](https://github.com/deepspace2/plugnpin)) `GPL-3.0` `Docker`
- [Speed Test by OpenSpeedTest™](https://openspeedtest.com/) - 免费且开源的HTML5网络性能估算工具。 ([源代码](https://github.com/openspeedtest/Speed-Test)) `MIT` `Docker`
- [Speedtest Tracker](https://docs.speedtest-tracker.dev/) - 监控你的互联网连接的性能和在线时间。 ([源代码](https://github.com/alexjustesen/speedtest-tracker)) `MIT` `Docker/K8S`
- [Upsnap](https://github.com/seriousm4x/UpSnap) - 一款简单的远程唤醒（Wake on LAN，WOL）仪表板应用。唤醒网络中的设备并查看当前状态。 `MIT` `Go/Docker`
- [Wakupator](https://github.com/Gibus21250/Wakupator) - 基于网络流量的局域网唤醒机器管理器。 `MIT` `C`
- [Web-Check](https://web-check.xyz) - 全面的网站情报分析工具，一键获取网站信息。 ([源代码](https://github.com/lissy93/web-check)) `GPL-3.0` `Docker`
- [whois](https://github.com/KincaidYang/whois) - 用于域名、IP 地址、CIDR 前缀和 ASN 的 WHOIS/RDAP 查询 API，提供统一的 JSON 输出、缓存、API 密钥认证、批量查询和面向 AI 助手的 MCP 支持。 ([演示](https://whois.ddnsip.cn/example.com)) `MIT` `Go/Docker`


### 网络配置管理

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

网络配置管理工具。

- [GNS3](https://www.gns3.com/) - 图形化网络模拟器，支持多种虚拟设备。 ([源代码](https://github.com/GNS3/gns3-gui/)) `GPL-3.0` `Python`
- [OpenWISP](https://openwisp.org/) - 基于 OpenWRT 路由器和接入点的开源网络管理系统。 ([演示](https://openwisp.org/demo.html), [源代码](https://github.com/openwisp)) `GPL-3.0` `Python`
- [Oxidized](https://github.com/ytti/oxidized) - 网络设备配置备份工具。 `Apache-2.0` `Ruby`
- [phpIPAM](https://phpipam.net/) - 开源 IP 地址管理，支持 PowerDNS 集成。 ([源代码](https://github.com/phpipam/phpipam)) `GPL-3.0` `PHP`
- [RANCID](https://www.shrubbery.net/rancid/) - 监控网络设备配置并维护变更历史。 ([源代码](https://github.com/haussli/rancid)) `BSD-3-Clause` `Perl/Shell`
- [rConfig](https://www.rconfig.com/) - 网络设备配置管理工具。 ([源代码](https://github.com/rconfig/rconfig)) `GPL-3.0` `PHP`


### 联邦身份和认证

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[联邦身份](https://en.wikipedia.org/wiki/Federated_identity)和[认证](https://en.wikipedia.org/wiki/Electronic_authentication)软件。

**请访问 [awesome-sysadmin/身份管理](https://github.com/awesome-foss/awesome-sysadmin#identity-management)**



### 自动化

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[自动化](https://en.wikipedia.org/wiki/Automation)软件，旨在减少人类在流程中的干预。

_相关: [物联网（IoT）](#物联网（iot）), [软件开发 - 持续集成和部署](#软件开发---持续集成和部署), [媒体管理](#媒体管理)_

- [Activepieces](https://www.activepieces.com) - 无代码业务自动化工具，类似于 Zapier 或 Tray。例如，您可以为每个新的 Trello 卡片发送 Slack 通知。 ([源代码](https://github.com/activepieces/activepieces)) `MIT` `Docker`
- [AI-Git-Bot](https://gitbot.eu) `⚠` - 面向 Git 仓库的 AI 工作流自动化——PR 审查、测试生成、问题细化、编码智能体、文档与翻译同步，支持 Gitea、GitHub、GitLab、Bitbucket 和 Azure DevOps。 ([源代码](https://github.com/tmseidel/ai-git-bot/)) `MIT` `Java/Docker`
- [Apache Airflow](https://airflow.apache.org/) - 用于以编程方式编写、调度和监控工作流的平台。 ([源代码](https://github.com/apache/airflow/)) `Apache-2.0` `Python/Docker`
- [Apache Ant](https://ant.apache.org/) - 自动化构建工具，类似于 make，是一个库和命令行工具，其任务是驱动在构建文件中描述的目标和扩展点，这些目标和扩展点彼此依赖。 ([源代码](https://github.com/apache/ant)) `Apache-2.0` `Java`
- [Apache Maven](https://maven.apache.org/) - 主要用于 Java 的构建自动化工具。一个软件项目管理和理解工具。基于项目对象模型（POM）的概念，Maven 可以从一处信息管理项目的构建、报告和文档。 ([源代码](https://github.com/apache/maven)) `Apache-2.0` `Java`
- [asciinema](https://asciinema.org/) - 用于托管 asciicasts 的 Web 应用程序。 ([演示](https://asciinema.org/explore), [源代码](https://github.com/asciinema/asciinema-server)) `Apache-2.0` `Elixir/Docker`
- [autobrr](https://autobrr.com/introduction) - IRC 频道自动监控和种子下载工具。 ([源代码](https://github.com/autobrr/autobrr)) `GPL-3.0` `Docker`
- [Automatisch](https://automatisch.io) - 业务自动化工具，可连接不同的服务，如Twitter、Slack等，以自动化业务流程（类似于Zapier的替代品）。 ([源代码](https://github.com/automatisch/automatisch)) `AGPL-3.0` `Docker`
- [Bazel](https://www.bazel.io/) - 一个快速、可扩展、多语言且可扩展的构建系统。由 Google 使用。 ([源代码](https://github.com/bazelbuild/bazel/)) `Apache-2.0` `Java`
- [BookBounty](https://github.com/TheWicklowWolf/BookBounty) `⚠` - 从 Library Genesis 检索缺失的 Readarr 书籍。 `MPL-2.0` `Docker`
- [Boxarr](https://github.com/iongpt/boxarr) - Boxarr is an automated box office tracking application that integrates with Radarr to 监控, add, and 管理 the latest theatrical 发布. It provides a 美观 仪表板 showing the current box office top 10, their status in your Radarr 库, and allows 质量 个人资料 管理. `GPL-3.0` `Python`
- [Canine](https://canine.sh) - 容器化部署和管理工具。 ([源代码](https://github.com/CanineHQ/canine)) `GPL-3.0` `Docker`
- [changedetection.io](https://changedetection.io/) - 随时了解网站内容的变化。 ([源代码](https://github.com/dgtlmoon/changedetection.io)) `Apache-2.0` `Python/Docker`
- [ChiefOnboarding](https://chiefonboarding.com) - 员工入职平台，允许您分配用户帐户并创建包含待办事项、资源、文本/电子邮件/Slack消息等的序列！可作为Web门户和Slack机器人使用。 ([源代码](https://github.com/chiefonboarding/ChiefOnboarding)) `AGPL-3.0` `Docker`
- [Convoy](https://getconvoy.io) - Webhook 网关和事件通知转发服务。 ([源代码](https://github.com/frain-dev/convoy)) `GPL-3.0` `Docker`
- [Cronicle](https://cronicle.net/) - 简单的分布式任务调度程序和运行程序，具有基于网络的用户界面。 ([源代码](https://github.com/jhuckaby/Cronicle)) `MIT` `Node.js`
- [Cronmaster](https://github.com/fccview/cronmaster) - Cronjob 管理用户界面，具有易读的语法、实时日志和您的 cronjob 的日志历史记录。 `AGPL-3.0` `Docker`
- [Dagu](https://docs.dagu.cloud/) - 功能强大的 Cron 替代品，具有 Web UI。它允许您以声明性的 YAML 格式将命令之间的依赖关系定义为有向无环图（DAG）。 ([源代码](https://github.com/dagucloud/dagu)) `GPL-3.0` `Go/Docker`
- [Decypharr](https://github.com/sirrobot01/decypharr) - Decypharr 是一个自托管的  应用。 `GPL-3.0` `Docker`
- [Deployrr](https://www.deployrr.app) - 容器化部署和管理工具。 ([源代码](https://github.com/SimpleHomelab/Deployrr)) `GPL-3.0` `Docker`
- [Discount Bandit](https://discount-bandit.cybrarist.com/) `⚠` - 跟踪多家商店（如 Amazon、Ebay、Walmart 等）的产品价格和库存状态。 ([源代码](https://github.com/Cybrarist/Discount-Bandit)) `GPL-3.0` `PHP/Docker`
- [Dittofeed](https://www.dittofeed.com) - 全渠道客户互动和消息自动化平台（Braze、Customer.io、Iterable 的替代品）。 ([演示](https://demo.dittofeed.com/dashboard/journeys), [源代码](https://github.com/dittofeed/dittofeed)) `MIT` `Docker`
- [Doco-CD](https://github.com/kimdre/doco-cd) - 容器化部署和管理工具。 `GPL-3.0` `Docker`
- [Dynacat](https://dynacat.artur.zone/) - Dynacat 是一个自托管的  应用。 ([源代码](https://github.com/Panonim/dynacat)) `GPL-3.0` `Docker`
- [Figranium](https://figranium.dev) - Figranium 是一个自托管的  应用。 ([源代码](https://github.com/figranium/figranium)) `GPL-3.0` `Docker`
- [Flow-Like](https://flow-like.com) - Flow-Like 是一个自托管的  应用。 ([源代码](https://github.com/Rheosoph/flow-like)) `GPL-3.0` `Docker`
- [flowctl](https://flowctl.net) - 支持审批、远程执行和调度的自助式工作流执行平台。 ([演示](https://demo.flowctl.net), [源代码](https://github.com/cvhariharan/flowctl)) `Apache-2.0` `Go/Docker`
- [Fredy](https://fredy.orange-coding.net/) `⚠` - 在德国的平台如 ImmoScout24、Immowelt 等上搜索新的公寓、房屋和套房，并通过 Slack、Telegram 等即时将结果发送给您。 ([演示](https://fredy-demo.orange-coding.net), [源代码](https://github.com/orangecoding/fredy)) `Apache-2.0` `Node.js/Docker`
- [Gisia](https://gisia.dev) - 自托管的个人 DevOps 平台，集成项目管理、CI/CD 和环境部署。 ([源代码](https://github.com/gisiahq/gisia)) `AGPL-3.0` `Ruby/Docker`
- [GNU Make](https://www.gnu.org/software/make/) - 最流行的自动化构建工具之一，适用于多种用途。make 控制从源文件生成可执行文件和其他非源文件。 ([源代码](https://git.savannah.gnu.org/cgit/make.git)) `GPL-3.0` `C`
- [gocron](https://github.com/flohoss/gocron) - 任务调度器，允许用户通过简单的 YAML 配置文件指定定期任务。 `MIT` `Docker`
- [Gradle](https://gradle.org/) - 另一种构建自动化系统。 ([源代码](https://github.com/gradle/gradle)) `Apache-2.0` `Groovy/Java`
- [GrowChief](https://growchief.com) - GrowChief 是一个自托管的  应用。 ([源代码](https://github.com/growchief/growchief)) `Apache-2.0` `Docker`
- [Habitat](https://gethabitat.org/) - 面向本地社区的平台。 ([源代码](https://github.com/carlnewton/habitat)) `AGPL-3.0` `Docker`
- [HabitSync](https://github.com/jofoerster/habitsync) - HabitSync 是一个自托管的  应用。 `GPL-3.0` `Docker`
- [HandBrake Web](https://github.com/TheNickOfTime/handbrake-web) - 通过 Web 界面在无头设备上使用一个或多个 HandBrake 视频转码器实例。 `AGPL-3.0` `Docker`
- [Huginn](https://github.com/huginn/huginn) - 构建可以为你监控和行动的代理程序。 `MIT` `Ruby`
- [Invio](https://invio.dev) - Invio 是一个自托管的  应用。 ([源代码](https://github.com/kittendevv/Invio)) `GPL-3.0` `Docker`
- [Invoicerr](https://docs.invoicerr.app/) - Invoicerr 是一个自托管的  应用。 ([源代码](https://github.com/invoicerr-app/invoicerr)) `GPL-3.0` `Docker`
- [Kestra](https://kestra.io) - 基于事件驱动的、与语言无关的平台，用于创建、调度和监视工作流。通过代码协调数据管道和任务，如ETL和ELT。 ([源代码](https://github.com/kestra-io/kestra)) `Apache-2.0` `Docker`
- [Kibitzr](https://kibitzr.github.io) - 轻量级个人网络助手，具有强大的集成功能。 ([源代码](https://github.com/kibitzr/kibitzr)) `MIT` `Python`
- [LazyLibrarian](https://gitlab.com/LazyLibrarian/LazyLibrarian) `⚠` - 关注作者并获取所有数字阅读需求的元数据。综合使用 Goodreads、Librarything 以及可选的 GoogleBooks 作为作者和书籍信息来源。 `GPL-3.0` `Python`
- [Leon](https://getleon.ai) - 可部署在自己服务器上的个人助手。 ([源代码](https://github.com/leon-ai/leon)) `MIT` `Node.js`
- [Matchering](https://github.com/sergree/matchering) - 自动化音乐母带处理工具（LANDR、eMastered 和 MajorDecibel 的替代品）。 `GPL-3.0` `Docker`
- [Maxun](https://maxun.dev) - 开源无代码网页抓取平台。支持可视化创建爬虫、数据提取和定时采集任务。 ([源代码](https://github.com/getmaxun/maxun)) `AGPL-3.0` `TypeScript/Docker`
- [Mylar3](https://mylar.nerdfirehurricane.com/) - 自动漫画书(cbr/cbz)下载程序，用于NZB和种子下载。 ([源代码](https://github.com/MylarComics/mylar3)) `GPL-3.0` `Python/Docker`
- [Nixopus](https://nixopus.com) - Nixopus 是一个自托管的  应用。 ([源代码](https://github.com/nixopus/nixopus)) `GPL-3.0` `Docker`
- [Norish](https://github.com/norish-recipes/norish) - 食谱管理和餐食规划平台。 `GPL-3.0` `Docker`
- [OliveTin](https://www.olivetin.app/) - 用于运行 Linux Shell 命令的 Web 界面。 ([源代码](https://github.com/OliveTin/OliveTin)) `AGPL-3.0` `Go`
- [OpenBolt](https://voxpupuli.org/openvox/) - 编排工具，用于运行编排工作流或一次性任务/脚本，以自动化节点的配置和管理。是最后一个开源版本的 [Puppet Bolt](https://help.puppet.com/bolt/current/topics/bolt.htm) 的社区分支。 ([源代码](https://github.com/OpenVoxProject/openbolt)) `Apache-2.0` `Ruby`
- [pyLoad](https://pyload.net/) - 一款轻量、可定制且可远程管理的下载器，用于支持1-click-hosting网站，如rapidshare.com或uploaded.to。 ([源代码](https://github.com/pyload/pyload)) `AGPL-3.0` `Python`
- [Rachoon](https://github.com/ad-on-is/rachoon) - Rachoon 是一个自托管的  应用。 `GPL-3.0` `Docker`
- [Rake](https://ruby.github.io/rake/) - 类似于 Make 的构建自动化工具，用 Ruby 编写并可扩展。 ([源代码](https://github.com/ruby/rake)) `MIT` `Ruby`
- [Rangarr](https://github.com/JudoChinX/rangarr) - Rangarr 是一个自托管的  应用。 `GPL-3.0` `Docker`
- [Rundeck](https://http://rundeck.org) - 跨多服务器的作业调度和自动化运维平台。 ([源代码](https://github.com/rundeck/rundeck)) `GPL-3.0` `Docker`
- [Scraparr](https://github.com/thecfu/scraparr) - Scraparr 是一个自托管的  应用。 `GPL-3.0` `Docker`
- [seelf](https://yuukanoo.github.io/seelf/) - seelf 是一个自托管的  应用。 ([源代码](https://github.com/YuukanOO/seelf)) `MIT` `Docker`
- [Shared Moments](https://github.com/tech-kev/SharedMoments) - Shared Moments 是一个自托管的  应用。 `GPL-3.0` `Docker`
- [Sonobarr](https://github.com/Dodelidoo-Labs/sonobarr) - Sonobarr 是一个自托管的  应用。 `GPL-3.0` `Docker`
- [Sortarr](https://github.com/Jaredharper1/Sortarr) - Sortarr 是一个自托管的  应用。 `GPL-3.0` `Docker`
- [StackStorm](https://stackstorm.com) - StackStorm（又名_Ops的IFTTT_）是面向事件的自动化解决方案，用于自动修复、安全响应、故障排除、部署等。包括规则引擎、工作流、160个集成包，具有6000多个操作和ChatOps。 ([源代码](https://github.com/StackStorm/st2)) `Apache-2.0` `Python`
- [StencilBox](https://jamesread.github.io/StencilBox/) - StencilBox 是一个自托管的  应用。 ([源代码](https://github.com/jamesread/StencilBox)) `GPL-3.0` `Docker`
- [Temporal](https://temporal.io) - 持久化工作流引擎，用于编排微服务和分布式任务。支持故障恢复、超时重试和工作流追踪。 ([源代码](https://github.com/temporalio/temporal)) `MIT` `Go/Docker`
- [traefik-kop](https://github.com/jittering/traefik-kop) - 容器化部署和管理工具。 `GPL-3.0` `Docker`
- [Trigger.dev](https://trigger.dev) - 开源后台任务和 AI Agent 编排平台。支持定时任务、Webhook 触发和长时间运行的工作流。 ([源代码](https://github.com/triggerdotdev/trigger.dev)) `Apache-2.0` `TypeScript/Node.js/Docker`
- [Vito](https://vitodeploy.com) - Vito 是一个自托管的  应用。 ([源代码](https://github.com/vitodeploy/vito)) `GPL-3.0` `Docker`
- [WagmiOS](https://http://wiki.wagmilabs.fun/) - 容器化部署和管理工具。 AI 驱动的智能应用和智能体平台。 ([源代码](https://github.com/mentholmike/wagmios)) `GPL-3.0` `Docker`
- [Webhook](https://github.com/adnanh/webhook) - 轻量级 Webhook 服务器，通过 HTTP 请求触发 Shell 命令。 `GPL-3.0` `Docker`
- [Windmill](https://www.windmill.dev) - 开源开发者平台，可将脚本转换为工作流和 UI。支持低代码应用构建和定时任务调度。 ([源代码](https://github.com/windmill-labs/windmill)) `AGPL-3.0` `Rust/TypeScript/Docker`
- [wol](https://github.com/Trugamr/wol) - wol 是一个自托管的  应用。 `GPL-3.0` `Docker`
- [xyOps](https://github.com/pixlcore/xyops) - 服务器和服务的监控与告警平台。 `GPL-3.0` `Docker`
- [ytdl-sub](https://ytdl-sub.readthedocs.io) - 自动订阅和下载 YouTube 等平台的视频和音频。 ([源代码](https://github.com/jmbannon/ytdl-sub)) `GPL-3.0` `Docker`
- [ZaneOps](https://zaneops.dev) - 数据库管理和查询工具。 ([源代码](https://github.com/zane-ops/zane-ops)) `GPL-3.0` `Docker`
- [µTask](https://github.com/ovh/utask) - 一个建模和执行以yaml声明的业务流程的自动化引擎。 `BSD-3-Clause` `Go/Docker`


### 自托管解决方案

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

用于轻松安装、管理和配置自托管服务和应用程序的软件。

- [DietPi](https://dietpi.com/) - Minimal Debian 操作系统，专为单板计算机优化，可轻松安装和管理多个用于在家自行托管的服务。 ([源代码](https://github.com/MichaIng/DietPi)) `GPL-2.0` `Shell`
- [DockSTARTer](https://dockstarter.com/) - DockSTARTer 帮助您开始在 Docker 中运行的家庭服务器应用。 ([源代码](https://github.com/GhostWriters/DockSTARTer)) `MIT` `Shell`
- [Dropserver](https://dropserver.org) - 个人 Web 服务的应用平台。 ([源代码](https://github.com/teleclimber/Dropserver/)) `Apache-2.0` `Go/Deno`
- [FreedomBox](https://freedombox.org/) - 社区项目，旨在开发、设计和推广运行免费软件的个人服务器，用于私人、个人通信。 ([源代码](https://salsa.debian.org/freedombox-team/freedombox)) `AGPL-3.0` `Python/deb`
- [HomeButler](https://homebutler.dev) - 通过 Docker Compose 安装和管理精选应用目录，映射容器和暴露端口，验证备份可恢复，并通过 CLI、JSON、Web 和 MCP 接口报告自上次运行以来的变更。 ([源代码](https://github.com/Higangssh/homebutler)) `MIT` `Docker/Go`
- [HomelabOS](https://homelabos.com) - 离线、注重隐私的数据中心。只需几条命令即可部署 100 多个服务。 ([源代码](https://gitlab.com/NickBusey/HomelabOS)) `MIT` `Docker`
- [HomeServerHQ](https://www.homeserverhq.com/) - 一体化家庭服务器基础设施与安装器。即使在 CGNAT 环境下，也能在一小时内完成邮件服务器、VPN 和公共网站的全自动配置。 ([源代码](https://github.com/homeserverhq/hshq)) `GPL-3.0` `Shell`
- [Honey](https://demos-honey.djank.me/) - 自托管的 Web 应用和服务平台。 ([源代码](https://github.com/dani3l0/honey)) `GPL-3.0` `Docker`
- [LibreServer](https://libreserver.org/) - 基于Debian的家庭服务器配置。 ([源代码](https://github.com/bashrc2/libreserver)) `AGPL-3.0` `Shell`
- [Mother-of-All-Self-Hosting](https://github.com/mother-of-all-self-hosting/mash-playbook) - Ansible 剧本，帮助你在自己的服务器上以 Docker 容器方式托管各类服务。 `AGPL-3.0` `Ansible/Docker`
- [MyGround](https://myground.online) - 自托管平台，用一条命令在自己的硬件上安装和管理应用，处理 Docker 编排、Tailscale/Cloudflare 网络、加密备份和 GPU 直通。 ([源代码](https://github.com/backmeupplz/myground)) `MIT` `Rust/deb`
- [NextCloudPi](https://github.com/nextcloud/nextcloudpi) - 预安装和预配置的Nextcloud，带有文本和Web管理界面以及自托管私人数据所需的所有工具。提供Raspberry Pi、Odroid、Rock64、Docker的安装映像，以及用于Armbian/Debian的curl安装程序。 `GPL-2.0` `Shell/PHP`
- [Nirvati](https://nirvati.org) - 通过便捷的 Web 界面轻松一键部署热门的自托管应用。 ([源代码](https://gitlab.com/nirvati-ug/nirvati/backend)) `AGPL-3.0` `Rust/K8S`
- [OpenMediaVault](https://www.openmediavault.org/) - 基于 Debian Linux 的网络附加存储 (NAS) 解决方案。包含 SSH、(S)FTP、SMB/CIFS、DAAP 媒体服务器、RSync、BitTorrent 客户端等众多服务。 ([源代码](https://github.com/openmediavault/openmediavault)) `GPL-3.0` `PHP`
- [Runtipi](https://runtipi.io) - 家庭服务器面板，支持一键安装管理各类自托管应用。提供简洁的 Web 界面。 ([源代码](https://github.com/runtipi/runtipi)) `GPL-3.0` `TypeScript/Docker`
- [Sandstorm](https://sandstorm.io/) - 可轻松、安全地在自有硬件上运行应用的个人服务器。 ([演示](https://demo.sandstorm.io/), [源代码](https://github.com/sandstorm-org/sandstorm)) `Apache-2.0` `C++/Shell`
- [Self Host Blocks](https://github.com/ibizaman/selfhostblocks) `⚠` - 基于NixOS模块并专注于最佳实践的模块化服务器管理。 `AGPL-3.0` `Nix`
- [StartOS](https://start9.com) - 基于浏览器的图形操作系统（OS），使运行个人服务器变得像运行个人电脑一样简单。 ([源代码](https://github.com/Start9Labs/start-technologies)) `MIT` `Rust`
- [Syncloud](https://syncloud.org/) - 带应用商店和自动更新的操作系统，可运行 Nextcloud、Jellyfin、Bitwarden、Paperless 等应用，包含 HTTPS、域名以及无需公网 IP 的远程访问。 ([源代码](https://github.com/syncloud/platform)) `GPL-3.0` `Go/Shell`
- [Tipi](https://runtipi.io/) - 家庭服务器管理器。一条命令完成部署，一键安装喜爱的家庭服务器应用。 ([源代码](https://github.com/runtipi/runtipi)) `GPL-3.0` `Shell`
- [UBOS](https://ubos.net/) - 运行在独立盒子上的Linux发行版（个人服务器和物联网设备）。单一命令安装和管理应用程序 - Jenkins、Mediawiki、Owncloud、WordPress等，以及其他功能。 `GPL-3.0` `Perl`
- [Websoft9](https://www.websoft9.com) `⚠` - 基于 GitOps 的多应用托管，适用于云服务器和家庭服务器，一键部署 200 多个开源应用。 ([演示](https://www.websoft9.com/demo), [源代码](https://github.com/websoft9/websoft9), [客户端](https://www.websoft9.com/apps)) `LGPL-3.0` `Shell/Python`
- [WikiSuite](https://wikisuite.org) - 最全面和集成的自由/开源企业软件套件。 ([源代码](https://wikisuite.org/Source-Code)) `GPL-3.0/LGPL-2.1/Apache-2.0/MPL-2.0/MPL-1.1/MIT/AGPL-3.0` `Shell/Perl/deb`
- [xsrv](https://xsrv.readthedocs.io/) - 在您自己的服务器上安装和管理自托管的服务/应用程序。 ([源代码](https://github.com/nodiscc/xsrv)) `GPL-3.0` `Ansible/Shell`
- [YunoHost](https://yunohost.org/) - 服务器操作系统，旨在使自托管对每个人都更容易访问。 ([演示](https://yunohost.org/#/try), [源代码](https://github.com/YunoHost)) `AGPL-3.0` `Python/Shell`


### 虚拟专用网络（VPN）

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[虚拟专用网络（VPN）](https://en.wikipedia.org/wiki/Virtual_private_network)将私人网络扩展到公共网络，并使用户能够在共享或公共网络上发送和接收数据，就像他们的计算设备直接连接到私人网络一样。

_另见: [Awesome-Tunneling](https://github.com/anderspitman/awesome-tunneling)_

- [Amnezia](https://amnezia.org) - 开源 VPN 协议封装工具，支持自托管部署。 ([源代码](https://github.com/amnezia-vpn/amnezia-client)) `GPL-3.0` `Docker`
- [Atria](https://atria.gg) - VPN 和网络安全连接工具。 ([源代码](https://github.com/thesubtleties/atria)) `Apache-2.0` `Docker`
- [DefGuard](https://defguard.net/) - 真正的企业级 WireGuard，支持 MFA/2FA 和 SSO。 ([源代码](https://github.com/DefGuard)) `Apache-2.0` `Rust`
- [DockFlare](https://dockflare.app) - VPN 和网络安全连接工具。 ([源代码](https://github.com/ChrispyBacon-dev/DockFlare)) `GPL-3.0` `Docker`
- [Dockovpn](https://dockovpn.io) - 即开即用的无状态 Docker 化 OpenVPN 服务器，启动时间小于 2 秒。 ([源代码](https://github.com/dockovpn/dockovpn)) `GPL-2.0` `Docker`
- [Dsm Reverse Proxy Websocket](https://github.com/orobardet/dsm-reverse-proxy-websocket) - VPN 连接和网络安全隧道工具。 `MIT` `Docker`
- [Firezone](https://www.firezone.dev/) - 安全的远程访问网关，支持 WireGuard 协议。提供 Web 图形界面、一键安装脚本、多因素认证（MFA）和单点登录（SSO）。 ([源代码](https://github.com/firezone/firezone)) `Apache-2.0` `Elixir/Docker`
- [Frp](https://github.com/fatedier/frp) - VPN 连接和网络安全隧道工具。 `MIT` `Docker`
- [Gluetun VPN client](https://github.com/qdm12/gluetun) - 多 VPN 提供商的 Docker VPN 客户端，支持 OpenVPN/WireGuard、DNS over TLS，内置代理。 `MIT` `Docker`
- [Goaccess For Nginxproxymanager](https://github.com/xavier-hernandez/goaccess-for-nginxproxymanager) - VPN 连接和网络安全隧道工具。 `MIT` `Docker`
- [Headscale](https://github.com/juanfont/headscale) - [Tailscale](https://tailscale.com) 的自托管分支，跨平台客户端，易用，内置（实验性）监控工具。 `BSD-3-Clause` `Go`
- [Nebula](https://github.com/slackhq/nebula) - 注重性能、简洁和安全的可扩展 P2P VPN。 `MIT` `Go`
- [Netbird](https://netbird.io) - 基于 WireGuard 的零信任网络组网平台。支持 SSO、MFA 和自动密钥轮换。 ([源代码](https://github.com/netbirdio/netbird)) `BSD-3-Clause` `Go/Docker`
- [Nps](https://github.com/cnlh/nps) - VPN 连接和网络安全隧道工具。 `MIT` `Docker`
- [ocserv](https://www.infradead.org/ocserv/) - 兼容 Cisco AnyConnect 的 VPN 服务器。 ([源代码](https://gitlab.com/ocserv/ocserv)) `GPL-2.0` `C`
- [OpenVPN](https://community.openvpn.net) - 使用 SSL/TLS 进行密钥交换的自定义安全协议。 ([源代码](https://github.com/OpenVPN/openvpn)) `GPL-2.0` `C`
- [OpenZiti](https://openziti.io/) - 功能齐全的零信任全网格覆盖网络。内置双因素认证支持，提供所有主流桌面/移动操作系统的客户端。 ([源代码](https://github.com/openziti/ziti)) `Apache-2.0` `Go`
- [SANE Network Scanning](http://sane-project.org/) - 允许远程客户端访问本地主机上可用的图像采集设备（扫描仪）。 ([源代码](http://www.sane-project.org/cvs.html)) `GPL-2.0` `C`
- [SoftEther](https://www.softether.org/) - 多协议软件 VPN，功能强大。 ([源代码](https://github.com/SoftEtherVPN/SoftEtherVPN/)) `Apache-2.0` `C`
- [sshuttle](https://github.com/sshuttle/sshuttle) - 透明代理服务器,可作为穷人版的 VPN 使用。通过 ssh 进行转发。无需管理员权限。支持 Linux 和 MacOS。支持 DNS 隧道。 `LGPL-2.1` `Python`
- [Streamshield Proxy](https://github.com/pppyyyccc/streamshield-proxy) - VPN 连接和网络安全隧道工具。 `MIT` `Docker`
- [strongSwan](https://www.strongswan.org/) - Linux 下完整的 IPsec 实现。 ([源代码](https://github.com/strongswan/strongswan)) `GPL-2.0` `C`
- [TapMap](https://olalie.github.io/tapmap/) - VPN 和网络安全连接工具。 地图和地理位置服务平台。 ([源代码](https://github.com/olalie/tapmap)) `GPL-3.0` `Docker`
- [UniFi Voucher Site](https://github.com/glenndehaan/unifi-voucher-site) - VPN 和网络安全连接工具。 `GPL-3.0` `Docker`
- [wg-easy](https://wg-easy.github.io/wg-easy/latest/) - 带 Web 管理界面的 WireGuard VPN 一键部署方案。 ([源代码](https://github.com/wg-easy/wg-easy)) `GPL-3.0` `Docker`
- [Wiredoor](https://www.wiredoor.net) - VPN 和网络安全连接工具。 ([源代码](https://github.com/wiredoor/wiredoor)) `GPL-3.0` `Docker`
- [WireGuard](https://www.wireguard.com/) - 基于椭圆曲线和公钥加密的高速 VPN。 ([源代码](https://www.wireguard.com/repositories/)) `GPL-2.0` `C`
- [ZTNET](https://ztnet.network) - VPN 和网络安全连接工具。 ([源代码](https://github.com/sinamics/ztnet)) `GPL-3.0` `Docker`


### 虚拟化

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

虚拟化软件。

- [Ganeti](https://www.ganeti.org/) - 基于 KVM 和 Xen 的集群虚拟服务器管理工具。 ([源代码](https://github.com/ganeti/ganeti)) `BSD-2-Clause` `Python/Haskell`
- [KVM](https://www.linux-kvm.org) - Linux 内核虚拟化基础设施。 ([源代码](https://git.kernel.org/pub/scm/virt/kvm/kvm.git/)) `GPL-2.0/LGPL-2.0` `C`
- [OpenNebula](https://opennebula.org/) - 构建和管理企业云，支持虚拟化服务、容器化应用和无服务器计算。 ([源代码](https://github.com/OpenNebula/one)) `Apache-2.0` `C++`
- [oVirt](https://www.ovirt.org/) - 管理虚拟机、存储和虚拟网络。 ([源代码](https://github.com/oVirt)) `Apache-2.0` `Java`
- [Packer](https://www.packer.io/) - 从单一源配置为多平台创建一致的机器镜像的工具。 ([源代码](https://github.com/hashicorp/packer)) `MPL-2.0` `Go`
- [Proxmox VE](https://www.proxmox.com/proxmox-ve) - 虚拟化管理解决方案。 ([源代码](https://git.proxmox.com/)) `GPL-2.0` `Perl/Shell`
- [QEMU](https://www.qemu.org/) - 通用机器模拟器和虚拟化器。 ([源代码](https://gitlab.com/qemu-project/qemu)) `LGPL-2.1` `C`
- [VirtualBox](https://www.virtualbox.org/) - Oracle 公司出品的虚拟化产品。 ([源代码](https://www.virtualbox.org/browser/vbox)) `GPL-3.0/CDDL-1.0` `C++`
- [XCP-ng](https://www.xcp-ng.org/) - 基于 Xen Source 和 Citrix® Hypervisor（前 XenServer）的虚拟化平台。 ([源代码](https://github.com/xcp-ng)) `GPL-2.0` `C`
- [Xen](https://www.xenproject.org/) - 适用于 32/64 位 Intel / AMD（IA 64）和 PowerPC 970 架构的虚拟机监控器。 ([源代码](https://xenbits.xenproject.org/gitweb/?p=xen.git;a=tree;hb=HEAD)) `GPL-2.0` `C`


### 视频监控

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

视频监控，也称为[闭路电视（CCTV）](https://en.wikipedia.org/wiki/Closed-circuit_television)，是在需要额外安全性或持续监视的区域使用视频摄像机进行监控的技术。

_相关: [流媒体 - 视频流媒体](#流媒体---视频流媒体)_

- [Bluecherry](https://github.com/bluecherrydvr/bluecherry-apps) - 支持IP和模拟摄像机的闭路电视（CCTV）软件应用程序。 `GPL-2.0` `PHP`
- [Frigate](https://frigate.video/) - 使用本地处理的人工智能监控您的安全摄像头。 ([源代码](https://github.com/blakeblackshear/frigate)) `MIT` `Docker/Python/Node.js`
- [motionEye](https://github.com/motioneye-project/motioneye) - Motion 软件的在线界面，Motion 是一款具备运动检测功能的视频监控程序。 `GPL-3.0` `Python/Docker`
- [Scrypted](https://scrypted.app) - IP 摄像头视频管理平台，支持 HomeKit 和多种协议。 ([源代码](https://github.com/koush/scrypted)) `GPL-3.0` `Docker`
- [Secluso](https://secluso.com) - 基于树莓派的私人 DIY 家庭安防摄像系统，提供端对端加密远程访问和支持实时视频、警报及录像回放的移动应用。 ([源代码](https://github.com/secluso/core)) `GPL-3.0` `Rust`
- [SentryShot](https://codeberg.org/SentryShot/sentryshot) - 视频监控管理系统。 `GPL-2.0` `Docker/Rust`
- [Shinobi](https://shinobi.video) - 开源视频管理系统，支持 6000+ 款 IP 和 USB 摄像头，提供录像、异常检测和 Web 界面管理。 ([源代码](https://github.com/ShinobiCCTV/Shinobi)) `GPL-3.0` `Node.js/Docker`
- [Strix](https://github.com/eduard256/Strix) - 自动发现 IP 摄像头的可用流地址，并生成即用型 Frigate 和 go2rtc 配置文件。 `MIT` `Go/Docker`
- [Viseron](https://viseron.netlify.app/) - 自托管、仅限本地的 NVR 和 AI 计算机视觉软件。具有物体检测、动作检测、面部识别等功能，让您能够监控家中、办公室或其他任何想监视的地方。 ([源代码](https://github.com/roflcoopter/viseron)) `MIT` `Docker`
- [Zoneminder](https://www.zoneminder.com/) - 支持IP、USB和模拟摄像头的闭路电视（CCTV）软件应用程序。 ([源代码](https://github.com/ZoneMinder/ZoneMinder)) `GPL-2.0` `PHP/deb`


### 财务与预算管理

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[资金管理](https://en.wikipedia.org/wiki/Money_management)和预算软件。

_相关: [库存管理](#库存管理), [企业资源规划（ERP）](#企业资源规划（erp）)_

- [Actual](https://actualbudget.org) - 本地优先的个人理财工具，基于零基预算，支持多设备同步、自定义规则、手动导入交易（支持 QIF、OFX 和 QFX 文件），并可选与多家银行自动同步。 ([源代码](https://github.com/actualbudget/actual)) `MIT` `Node.js/Docker`
- [Beancount Gs](https://github.com/BaoXuebin/beancount-gs) - 个人或企业财务与预算管理工具。 `MIT` `Docker`
- [Bigcapital](https://bigcapital.app/) - 面向中小企业的财务会计和库存管理软件。 ([源代码](https://github.com/bigcapitalhq/bigcapital)) `AGPL-3.0` `Docker`
- [Bitcart](https://bitcart.ai) - 加密货币支付处理器和开发平台。 ([演示](https://admin.bitcart.ai), [源代码](https://github.com/bitcart/bitcart)) `MIT` `Docker/Python/Node.js`
- [BTCPay Server](https://btcpayserver.org/) - 比特币及其他加密货币的支付处理器。 ([演示](https://mainnet.demo.btcpayserver.org/), [源代码](https://github.com/btcpayserver/btcpayserver)) `MIT` `C#`
- [Budget Board](https://budgetboard.net/) - 用于追踪月度支出并实现财务目标的简单应用。 ([源代码](https://github.com/teelur/budget-board)) `GPL-3.0` `Docker`
- [BudgetBee](https://budgetbee.github.io/budgetbee/) - 个人或企业财务管理和预算工具。 ([源代码](https://github.com/budgetbee/budgetbee)) `GPL-3.0` `Docker`
- [DePay](https://depay.com) - 直接将 Web3 支付接入您的钱包。点对点、免费、自托管和开源。 ([演示](https://depay.com/products/payments), [源代码](https://github.com/depayfi/widgets)) `MIT` `Node.js`
- [DumbBudget](https://github.com/DumbWareio/DumbBudget) - 个人或企业财务管理和预算工具。 `Apache-2.0` `Docker`
- [Econumo](https://econumo.com) - 个人和家庭财务管理的预算应用程序，支持多种货币、联合账户和预算。 ([演示](https://demo.econumo.com), [源代码](https://github.com/econumo/econumo)) `MIT` `Docker`
- [Expensave](https://github.com/algirdasc/expensave) - 面向个人和家庭预算管理的记账工具。可在共享日历上记录支出、导入银行账单，并通过报表监控财务状况。 `GPL-3.0` `Docker`
- [ezbookkeeping](https://ezbookkeeping.mayswind.net/) - 一个轻量级的个人记账应用，您可以自行托管。 ([演示](https://ezbookkeeping-demo.mayswind.net/), [源代码](https://github.com/mayswind/ezbookkeeping)) `MIT` `Go/Docker`
- [Family Accounting Tool](https://github.com/nymanjens/facto) - 面向部分共享费用的伴侣的基于Web的财务管理工具。 `Apache-2.0` `Scala`
- [Fava](https://beancount.github.io/fava/) - Beancount 的 Web 前端，是一个基于文本的复式记账系统。 ([演示](https://fava.pythonanywhere.com/example-with-budgets/income_statement/), [源代码](https://github.com/beancount/fava)) `MIT` `Python`
- [Firefly III](https://firefly-iii.org/) - 现代财务管理软件。帮助追踪资金并进行预算预测，支持信用卡，具备先进的规则引擎，并可从多家银行导入数据。 ([演示](https://demo.firefly-iii.org/), [源代码](https://github.com/firefly-iii/firefly-iii)) `AGPL-3.0` `PHP/Docker`
- [Firefly Ios Shortcuts](https://github.com/tmytro/firefly-ios-shortcuts) - 个人或企业财务与预算管理工具。 `MIT` `Docker`
- [FOSSBilling](https://fossbilling.org/) - 托管和账单自动化。集成 WHM、CWP、cPanel 和 HestiaCP。提供完整 API，易于扩展。 ([演示](https://fossbilling.org/demo), [源代码](https://github.com/FOSSBilling/FOSSBilling)) `Apache-2.0` `PHP/Docker`
- [Galette](https://galette.eu/) - 面向非营利组织的会员管理Web应用程序。 ([源代码](https://github.com/galette/galette)) `GPL-3.0` `PHP`
- [Ghostfolio](https://ghostfol.io/) - 财富管理软件，用于跟踪股票、ETF和加密货币。 ([源代码](https://github.com/ghostfolio/ghostfolio)) `AGPL-3.0` `Docker/Node.js`
- [GRR](https://grr.devome.com/?lang=en) - 面向小型/中型公司的资产管理和预订系统。 ([源代码](https://github.com/JeromeDevome/GRR)) `GPL-2.0` `PHP`
- [HyperSwitch](https://hyperswitch.io/) `⚠` - 支付切换平台，让支付变得快速、可靠且实惠。通过单一 API 集成，轻松连接多个支付处理器并实现流量路由。 ([源代码](https://github.com/juspay/hyperswitch)) `Apache-2.0` `Docker/Rust`
- [Ignidash](https://ignidash.com) - 个人或企业财务管理和预算工具。 ([源代码](https://github.com/schelskedevco/ignidash)) `GPL-3.0` `Docker`
- [IHateMoney](https://ihatemoney.org/) - 轻松管理您的共享费用。 ([演示](https://ihatemoney.org/demo/), [源代码](https://github.com/spiral-project/ihatemoney)) `BSD-3-Clause` `Docker/Python`
- [Invoice Builder](https://github.com/piratuks/invoice-builder) - 个人或企业财务与预算管理工具。 `GPL-3.0` `Docker`
- [InvoicePlane](https://www.invoiceplane.com/) - 为您的小型企业管理报价、发票、付款和客户。 ([源代码](https://github.com/InvoicePlane/InvoicePlane)) `MIT` `PHP`
- [InvoiceShelf](https://invoiceshelf.com/) - 跟踪支出、付款并创建专业发票和报价单（Crater 的分支）。 ([源代码](https://github.com/InvoiceShelf/InvoiceShelf)) `AGPL-3.0` `PHP/Docker`
- [Kill Bill](https://killbill.io/) - 订阅计费与支付平台，提供实时分析和财务报表访问。 ([源代码](https://github.com/killbill/killbill)) `Apache-2.0` `Java/Docker`
- [Kresus](https://kresus.org/) - 个人财务管理工具。 ([演示](https://kresus.org/en/demo.html), [源代码](https://github.com/kresusapp/kresus)) `AGPL-3.0` `Node.js/Docker`
- [Lago](https://www.getlago.com/) - 计量与基于用量的计费平台。 ([源代码](https://github.com/getlago/lago)) `AGPL-3.0` `Docker`
- [Mybucks.online](https://mybucks.online) - 安全的、基于浏览器的、仅需密码的自托管加密货币钱包。 ([演示](https://app.mybucks.online), [源代码](https://github.com/mybucks-online/app)) `MIT` `Node.js`
- [MyFin Budget](https://myfinbudget.com) - 个人财务平台（Web + REST API + Android），帮助您预算、跟踪收入/支出并预测财务未来。 ([演示](https://github.com/afaneca/myfin?tab=readme-ov-file#demo-account---try-it-for-yourself), [源代码](https://github.com/afaneca/myfin), [客户端](https://github.com/afaneca/myfin-api)) `GPL-3.0` `Node.js/Docker`
- [OctoBot](https://www.octobot.cloud/) - 加密货币交易机器人。 ([源代码](https://github.com/Drakkar-Software/OctoBot)) `GPL-3.0` `Python/Docker`
- [Ocular](https://simonwep.github.io/ocular/) - 简约直接的预算管理应用，可跟踪您跨月份和年份的预算。 ([演示](https://simonwep.github.io/ocular/demo/#demo), [源代码](https://github.com/simonwep/ocular)) `MIT` `Docker`
- [OpenBudgeteer](https://github.com/TheAxelander/OpenBudgeteer) - 基于桶式预算原则的预算管理应用。 `AGPL-3.0` `Docker/C#`
- [Piglet](https://github.com/k3nd0x/piglet) - 个人或企业财务管理和预算工具。 `MIT` `Docker`
- [Receipt Wrangler](https://receiptwrangler.io) `⚠` - 易用的发票管理器，AI 驱动。用户可轻松快速创建发票、分类等。 ([演示](https://demo.receiptwrangler.io), [源代码](https://github.com/Receipt-Wrangler/receipt-wrangler)) `AGPL-3.0` `Docker`
- [REI3](https://rei3.de/home_en/) - 在企业内部管理任务、时间、资产等多种事务。 ([演示](https://rei3.de/demo_en/), [源代码](https://github.com/r3-team/r3)) `MIT` `Go`
- [SHKeeper](https://shkeeper.io/) - 加密货币支付处理器，具有网关和商家的独特组合，允许您在没有费用和中介的情况下接受多种加密货币付款。 ([演示](https://github.com/vsys-host/shkeeper.io?tab=readme-ov-file#11-demo), [源代码](https://github.com/vsys-host/shkeeper.io)) `GPL-3.0` `Python`
- [SolidInvoice](https://solidinvoice.co) - 开源的发票和报价应用程序。 ([源代码](https://github.com/SolidInvoice/SolidInvoice)) `MIT` `PHP`
- [SparkyBudget](https://github.com/CodeWithCJ/SparkyBudget) - 个人或企业财务管理和预算工具。 `GPL-3.0` `Docker`
- [Spliit](https://spliit.app) - 朋友间的费用分摊和账单管理工具。 ([源代码](https://github.com/spliit-app/spliit)) `Apache-2.0` `Docker`
- [Subscription Manager](https://github.com/dh1011/subscription-manager) - 个人或企业财务与预算管理工具。 `GPL-3.0` `Docker`
- [Subtrackr](https://subtrackr.xyz/) - 个人或企业财务与预算管理工具。 ([源代码](https://github.com/bscott/subtrackr)) `GPL-3.0` `Docker`
- [Sure](https://github.com/we-promise/sure) - 面向所有人的个人财务应用（Maybe 的分支）。 `AGPL-3.0` `Docker`
- [TaxHacker](https://taxhacker.app) - 个人所得税计算和规划工具。 ([源代码](https://github.com/vas3k/TaxHacker)) `GPL-3.0` `Docker`
- [VoucherVault](https://github.com/l4rm4nd/VoucherVault) - 数字化存储和管理代金券、优惠券、会员卡和礼品卡。支持到期通知、交易历史、文件上传和OIDC单点登录。 `GPL-3.0` `Docker`
- [Wallos](https://wallosapp.com) - 轻量级个人订阅跟踪器，带有统计功能和可选通知。 ([演示](https://github.com/ellite/wallos?tab=readme-ov-file#demo), [源代码](https://github.com/ellite/wallos)) `GPL-3.0` `PHP/Docker`
- [WYGIWYH](https://github.com/eitchtee/WYGIWYH) - 简单而强大的财务跟踪器。 ([演示](https://wygiwyh-demo.herculino.com/)) `AGPL-3.0` `Docker/Python`
- [YAFFA](https://www.yaffa.cc) - 个人财务网络应用，可用于跟踪您的资金、支出、预算和投资。它还帮助进行长期财务规划。 ([演示](https://sandbox.yaffa.cc), [源代码](https://github.com/kantorge/yaffa)) `MIT` `PHP`


### 路由器

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

用于管理[路由器](https://en.wikipedia.org/wiki/Router_(computing))硬件的软件。

- [DD-WRT](https://dd-wrt.com/) - 基于 Linux 的无线路由器和接入点固件，最初为 Linksys WRT54G 设计。 ([源代码](https://svn.dd-wrt.com/)) `GPL-2.0` `C`
- [IPFire](https://www.ipfire.org/) - 免费的网络防火墙发行版，基于 Linux 操作系统，提供易于使用的 Web 管理控制台。 ([源代码](https://github.com/ipfire/ipfire-2.x)) `GPL-2.0` `Shell/PHP/Other`
- [OpenWrt](https://openwrt.org/) - 基于 Linux 的路由器，支持 Mesh 网络、Snort IPS、AQM 等多种功能。 ([源代码](https://github.com/openwrt/openwrt)) `GPL-2.0` `C`
- [OPNsense](https://opnsense.org/) - 基于 FreeBSD 的开源防火墙和路由器，支持流量整形、负载均衡和 VPN。 ([源代码](https://github.com/opnsense)) `BSD-2-Clause` `C/PHP`
- [pfSense CE](https://www.pfsense.org/) - 基于 FreeBSD 的免费网络防火墙发行版，内核定制并集成第三方自由软件包。 ([源代码](https://github.com/pfsense/pfsense)) `Apache-2.0` `Shell/PHP/Other`


### 身份管理 - LDAP

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[轻量级目录访问协议（LDAP）](https://en.wikipedia.org/wiki/Lightweight_Directory_Access_Protocol) 是一种开放、中立、行业标准的应用协议，用于通过 IP 网络访问和维护分布式目录信息服务。

- [389 Directory Server](https://www.port389.org/) - 企业级开源 LDAP 服务器，适用于 Linux。 ([源代码](https://github.com/389ds/389-ds-base)) `GPL-3.0` `C`
- [Apache Directory Server](https://directory.apache.org/apacheds/) - 可扩展、可嵌入的目录服务器，兼容 LDAPv3，支持 Kerberos 5、变更密码协议、触发器、存储过程、队列和视图。 ([源代码](https://github.com/apache/directory-server)) `Apache-2.0` `Java`
- [FreeIPA](https://www.freeipa.org/) - 集成安全信息管理解决方案，结合 Linux（Fedora）、389 Directory Server、Kerberos、NTP、DNS 和 Dogtag 证书系统（Web 界面和命令行管理工具）。 ([源代码](https://pagure.io/freeipa)) `GPL-3.0` `Python/C/JavaScript`
- [FreeRADIUS](https://freeradius.org/) - 多协议策略服务器（radiusd），实现 RADIUS、DHCP、BFD 和 ARP 及相关客户端/PAM 库/Apache 模块。 ([源代码](https://github.com/FreeRADIUS/freeradius-server)) `GPL-2.0` `C`
- [GLAuth](https://github.com/glauth/glauth) - 轻量级 LDAP 认证服务器，支持多种后端。 `GPL-3.0` `Docker`
- [lldap](https://github.com/lldap/lldap) - 轻量级（简化版）LDAP 实现，带有简单直观的 Web 界面和 GraphQL 支持。 `GPL-3.0` `Rust`
- [LTB Self-Service Password](https://www.ltb-project.org/documentation/self-service-password.html) - 用于修改和重置 LDAP 密码的 Web 界面。 ([源代码](https://github.com/ltb-project/self-service-password)) `GPL-3.0` `PHP`
- [OpenLDAP](https://www.openldap.org/) - 轻量级目录访问协议的开源实现（服务器、库和客户端）。 ([源代码](https://git.openldap.org/openldap/openldap)) `OLDAP-2.8` `C`


### 身份管理 - 单点登录（SSO）

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[单点登录（SSO）](https://en.wikipedia.org/wiki/Single_sign-on) 是一种认证方案，允许用户使用单一身份登录多个相关但独立的软件系统。

- [8mb.local](https://8mb.campuscal.tech/) - 身份认证和访问控制解决方案。 ([源代码](https://github.com/JMS1717/8mb.local)) `GPL-3.0` `Docker`
- [Authelia](https://www.authelia.com/) - Web 应用的单点登录多因素门户。 ([源代码](https://github.com/authelia/authelia)) `Apache-2.0` `Go`
- [Authentik](https://goauthentik.io/) - 灵活的身份提供者，支持多种协议（OAuth 2.0、SAML、LDAP 和 Radius）。 ([源代码](https://github.com/goauthentik/authentik)) `MIT` `Python`
- [Authgear](https://www.authgear.com) - 身份认证和访问控制解决方案。 ([源代码](https://github.com/authgear/authgear-server)) `GPL-3.0` `Docker`
- [Blossom](https://github.com/blossom-editor/blossom) - 集中式身份认证和单点登录平台。 `MIT` `Docker`
- [Casdoor](https://casdoor.org) - 开源身份和访问管理（IAM）平台。支持 OAuth 2.0、OIDC、SAML、WebAuthn 和 MFA。 ([源代码](https://github.com/casdoor/casdoor)) `Apache-2.0` `Go/Docker`
- [Cerbos](https://cerbos.dev) - 基于策略的声明式访问控制引擎。 ([源代码](https://github.com/cerbos/cerbos)) `GPL-3.0` `Docker`
- [Hanko](https://www.hanko.io) - 开源身份认证平台（Auth0 替代品）。支持 Passkey、WebAuthn、OAuth 2.0、SAML 和 MFA。 ([源代码](https://github.com/teamhanko/hanko)) `AGPL-3.0` `Go/Docker`
- [Kanidm](https://kanidm.com) - 开源身份管理平台，支持 OAuth 2.0、WebAuthn 和 LDAP。 ([源代码](https://github.com/kanidm/kanidm)) `GPL-3.0` `Docker`
- [KeyCloak](https://www.keycloak.org) - 开源身份与访问管理。 ([源代码](https://github.com/keycloak/keycloak)) `Apache-2.0` `Java`
- [Logto](https://logto.io) - 开源身份认证平台（Auth0 替代品）。支持 OIDC、OAuth 2.1、SSO、多租户和 RBAC。 ([源代码](https://github.com/logto-io/logto)) `MPL-2.0` `TypeScript/Node.js/Docker`
- [Melody Auth](https://auth.valuemelody.com/) - 身份认证和访问控制解决方案。 ([源代码](https://github.com/ValueMelody/melody-auth)) `GPL-3.0` `Docker`
- [nforwardauth](https://github.com/nosduco/nforwardauth) - 身份认证和访问控制解决方案。 `GPL-3.0` `Docker`
- [Ory Kratos](https://www.ory.sh/kratos) - 开源身份和用户管理服务器。支持自助注册、登录、MFA、账户恢复和 SSO。 ([源代码](https://github.com/ory/kratos)) `Apache-2.0` `Go/Docker`
- [Pocket ID](https://pocket-id.org) - 基于 Passkeys 的轻量 OAuth 2.0 和 OpenID Connect 提供商，告别密码，用通行密钥登录所有服务。 ([源代码](https://github.com/pocket-id/pocket-id)) `BSD-2-Clause` `Go/Docker`
- [Rauthy](https://sebadob.github.io/rauthy/) - 身份认证和访问控制解决方案。 ([源代码](https://github.com/sebadob/rauthy)) `GPL-3.0` `Docker`
- [SuperTokens](https://supertokens.com) - 开源身份认证引擎（Auth0/Cognito 替代品）。支持会话管理、MFA、社交登录和无密码认证。 ([源代码](https://github.com/supertokens/supertokens-core)) `Apache-2.0` `Java/Docker`
- [Tinyauth](https://tinyauth.app) - 基于通行密钥的轻量级身份验证中间件。 ([源代码](https://github.com/tinyauthapp/tinyauth)) `GPL-3.0` `Docker`
- [VoidAuth](https://http://voidauth.app) - 身份认证和访问控制解决方案。 ([源代码](https://github.com/voidauth/voidauth)) `GPL-3.0` `Docker`


### 身份管理 - 工具和 Web 界面

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

身份管理系统的各种工具和 Web 界面。

- [BounCA](https://bounca.org/) - 个人 SSL 密钥/证书颁发机构 Web 工具，用于创建自签名证书。 ([源代码](https://gitlab.com/bounca/bounca/)) `Apache-2.0` `Python`
- [easy-rsa](https://github.com/OpenVPN/easy-rsa) - 用于构建和管理 PKI CA 的 Bash 脚本。 `GPL-2.0` `Shell`
- [Fusion Directory](https://www.fusiondirectory.org) - 基于 OpenLDAP 的企业目录和服务管理。 ([源代码](https://github.com/fusiondirectory/fusiondirectory)) `GPL-2.0` `PHP`
- [LDAP Account Manager (LAM)](https://www.ldap-account-manager.org/lamcms/) - 用于管理 LDAP 目录中条目（如用户、组、DHCP 设置）的 Web 前端。 ([源代码](https://github.com/LDAPAccountManager/lam/)) `GPL-3.0` `PHP`
- [Libravatar](https://www.libravatar.org/) - 向其他网站分发头像（个人资料图片）的服务。 ([源代码](https://git.linux-kernel.at/oliver/ivatar/)) `AGPL-3.0` `Python`
- [Private Captcha](https://privatecaptcha.com) - 身份管理系统的工具和 Web 界面。 ([源代码](https://github.com/PrivateCaptcha/PrivateCaptcha)) `GPL-3.0` `Docker`
- [Smallstep Certificates](https://smallstep.com/certificates/) - 私有证书颁发机构（X.509 & SSH）及相关自动化证书管理工具。 ([源代码](https://github.com/smallstep/certificates)) `Apache-2.0` `Go`
- [ZITADEL](https://zitadel.com/) - 云原生身份与访问管理解决方案，提供安全认证、授权和身份管理平台。 ([源代码](https://github.com/zitadel/zitadel)) `Apache-2.0` `Go/Docker/K8S`


### 软件开发

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[软件开发](https://en.wikipedia.org/wiki/Software_development)是涉及构思、规范、设计、编程、文档编制、测试和修复错误的过程，用于创建和维护应用程序、框架或其他软件组件。

**请访问 [软件开发 - API 管理](#软件开发 - API 管理), [软件开发 - 持续集成与部署](#软件开发 - 持续集成与部署), [软件开发 - FaaS 和无服务器](#软件开发 - FaaS 和无服务器), [软件开发 - IDE 和工具](#软件开发 - IDE 和工具), [软件开发 - 本地化](#软件开发 - 本地化), [软件开发 - 低代码](#软件开发 - 低代码), [软件开发 - 项目管理](#软件开发 - 项目管理), [软件开发 - 测试](#软件开发 - 测试), [软件开发 - 功能开关](#软件开发 - 功能开关)**



### 软件开发 - API 管理

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[API管理](https://en.wikipedia.org/wiki/API_management)是创建和发布[应用程序编程接口（API）](https://en.wikipedia.org/wiki/API)、强制执行其使用政策、控制访问、培养订阅者社区、收集和分析使用统计数据，并报告性能的过程。

- [Aastro](https://capricont.github.io/aastro-docs/) - 用 Go 编写的可扩展 API 网关。 ([源代码](https://github.com/capricont/aastro)) `Apache-2.0` `Go/Docker`
- [DreamFactory](https://www.dreamfactory.com/) - 将任何 SQL/NoSQL/结构化数据转换为 Restful API。 ([源代码](https://github.com/dreamfactorysoftware/dreamfactory)) `Apache-2.0` `PHP/Docker/K8S`
- [Fusio](https://www.fusio-project.org/) - 开源的API管理平台，帮助构建和管理REST API。 ([演示](https://fusio-project.org/demo), [源代码](https://github.com/apioo/fusio)) `AGPL-3.0` `PHP/Docker`
- [Graphweaver](https://graphweaver.com/) - 将多个数据源转换为单一的GraphQL API。 ([源代码](https://github.com/exogee-technology/graphweaver)) `MIT` `Node.js`
- [Hasura](https://hasura.io) - 在Postgres上快速、即时的实时GraphQL API，具有细粒度的访问控制，还可在数据库事件上触发Webhooks。 ([源代码](https://github.com/hasura/graphql-engine)) `Apache-2.0` `Haskell/Docker/K8S`
- [Hoppscotch Community Edition](https://hoppscotch.io) - 快速且美观的 API 请求构建器。 ([源代码](https://github.com/hoppscotch/hoppscotch)) `MIT` `Node.js/Docker`
- [Kong](https://konghq.com/kong/) - 微服务 API 网关与平台。 ([源代码](https://github.com/Kong/kong)) `Apache-2.0` `Lua/Docker/K8S/deb`
- [Libre Translate](https://libretranslate.com/) - 机器翻译 API。 ([源代码](https://github.com/LibreTranslate/LibreTranslate)) `AGPL-3.0` `Docker/Python`
- [Lura](https://luraproject.org/) - 高性能 API 网关。 ([源代码](https://github.com/luraproject/lura)) `Apache-2.0` `Go`
- [Open-Meteo](https://open-meteo.com/) - 提供来自各主要国家气象服务机构的开放数据预报、历史数据和气候数据的天气 API。 ([演示](https://open-meteo.com/en/docs), [源代码](https://github.com/open-meteo/open-meteo)) `AGPL-3.0` `Docker`
- [Opik](https://www.comet.com/site/products/opik/) `⚠` - 通过一套可观察性工具评估、测试和发布LLM应用，帮助在开发和生产生命周期中校准语言模型输出。 ([源代码](https://github.com/comet-ml/opik)) `Apache-2.0` `Docker/Python`
- [Para](https://paraio.org) - 灵活且模块化的后端框架/服务器，用于对象持久化、API开发和身份验证。 ([源代码](https://github.com/erudika/para)) `Apache-2.0` `Java/Docker`
- [Svix](https://svix.com) - 作为服务的开源 Webhooks，使 API 提供商轻松发送 Webhooks。 ([源代码](https://github.com/svix/svix-webhooks)) `MIT` `Docker/Rust`
- [Tyk](https://tyk.io) - 快速而可扩展的开源API网关。Tyk提供了一个API管理平台，其中包括API网关、API分析、开发者门户和API管理仪表板。 ([源代码](https://github.com/TykTechnologies/tyk)) `MPL-2.0` `Go/Docker/K8S`


### 软件开发 - FaaS 和无服务器

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[无服务器计算](https://en.wikipedia.org/wiki/Serverless_computing)，[函数即服务 (FaaS)](https://en.wikipedia.org/wiki/Function_as_a_service) 和 [平台即服务 (PaaS)](https://en.wikipedia.org/wiki/Platform_as_a_service) 管理软件。

**请访问 [awesome-sysadmin/PaaS](https://github.com/awesome-foss/awesome-sysadmin#paas)**



### 软件开发 - IDE 和工具

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[集成开发环境 (IDE)](https://en.wikipedia.org/wiki/Integrated_development_environment) 是一种为计算机程序员提供全面开发工具的软件应用程序。

_相关: [软件开发 - 低代码](#软件开发---低代码)_

- [Atheos](https://www.atheos.io) - 一个基于Web的 IDE 框架，占用空间小、要求最低，是 Codiad 的延续。 ([源代码](https://github.com/Atheos/Atheos)) `MIT` `PHP/Docker`
- [code-server](https://github.com/coder/code-server) - 在浏览器中运行的VS Code，托管在远程服务器上。 `MIT` `Node.js/Docker`
- [Coder](https://coder.com/) - 在您自己的基础设施上进行远程开发机器。 ([源代码](https://github.com/coder/coder)) `AGPL-3.0` `Go/Docker/K8S/deb`
- [Crontab Guru](https://github.com/cronitorio/cronitor-cli) - 在线 Cron 表达式生成和验证工具。 `GPL-3.0` `Docker`
- [Deep Code](https://deepcode.vegamo.cn/) - 专为 deepseek-v4 模型优化的终端 AI 编码助手，支持深度思考、推理强度控制、Agent Skills 以及 MCP 集成。 ([源代码](https://github.com/lessweb/deepcode-cli)) `MIT` `TypeScript/Node.js`
- [Eclipse Che](https://www.eclipse.org/che/) - 开源工作空间服务器和云IDE。 ([源代码](https://github.com/eclipse-che/che)) `EPL-1.0` `Docker/Java`
- [GiftManager](https://github.com/icbestCA/giftmanager) - 礼物管理和赠送规划工具。 `GPL-3.0` `Docker`
- [Herdr](https://herdr.dev) - 在终端中运行和管理多个AI编码代理的终端多路复用器。每个代理拥有独立终端窗口，支持持久化会话、SSH远程连接和工作区管理。 ([源代码](https://github.com/ogulcancelik/herdr)) `AGPL-3.0` `Rust`
- [Hopp](https://gethopp.app) - 支持低延迟 4K 屏幕共享、绘图和远程控制的远程结对编程应用，提供 macOS 和 Windows 客户端（Tuple、Pop、Drovio 的替代品）。 ([源代码](https://github.com/gethopp/hopp)) `AGPL-3.0` `Docker`
- [IT Tools](https://it-tools.tech) - 面向开发者的实用工具集合，所有操作在浏览器本地完成，无需后端服务。 ([源代码](https://github.com/CorentinTh/it-tools)) `GPL-3.0` `Node.js/Docker`
- [Judge0 CE](https://judge0.com) - 用于编译和运行源代码的 API。 ([源代码](https://github.com/judge0/judge0)) `GPL-3.0` `Docker`
- [JupyterLab](https://jupyterlab.readthedocs.io/en/stable/) - 基于Web的交互式和可重现计算环境。 ([演示](https://mybinder.org/v2/gh/jupyterlab/jupyterlab-demo/try.jupyter.org?urlpath=lab), [源代码](https://github.com/jupyterlab/jupyterlab/)) `BSD-3-Clause` `Python/Docker`
- [Langfuse](https://langfuse.com) - LLM 工程平台，用于模型追踪、提示管理和应用评估。Langfuse 帮助团队协作调试、分析和迭代他们的 LLM 应用，如聊天机器人或 AI 代理。 ([演示](https://langfuse.com/docs/demo), [源代码](https://github.com/langfuse/langfuse), [客户端](https://langfuse.com/docs/integrations/overview)) `MIT` `Docker`
- [LiveCodes](https://livecodes.io/docs/features/self-hosting) `⚠` - 功能丰富的客户端代码演练场，支持 React、Vue、Svelte、Solid、TypeScript、Python、Go、Ruby、PHP 及 90+ 种其他语言。 ([演示](https://livecodes.io), [源代码](https://github.com/live-codes/livecodes)) `MIT` `Node.js`
- [Lowdefy](https://www.lowdefy.com/) - 使用 YAML / JSON 在几分钟内构建内部工具、BI 仪表板、管理面板、CRUD 应用和工作流。 ([源代码](https://github.com/lowdefy/lowdefy)) `Apache-2.0` `Node.js/Docker`
- [MiMo Code](https://mimo.xiaomi.com/coder) - 小米推出的终端 AI 编程助手（OpenCode 分支）。支持无限上下文、持久记忆、多代理协作和 Compose 开发模式。 ([源代码](https://github.com/XiaomiMiMo/MiMo-Code)) `MIT` `TypeScript/Node.js`
- [OpenCode](https://opencode.ai) - 终端、IDE 和桌面端的开源 AI 编程代理。支持多会话并行、多种 LLM 提供商，内置 LSP 和文件编辑能力。 ([源代码](https://github.com/anomalyco/opencode)) `MIT` `TypeScript/Node.js/Docker`
- [Plandex](https://plandex.ai) - 面向大型项目和实际任务的终端 AI 编程代理，支持多文件编辑和上下文管理。 ([源代码](https://github.com/plandex-ai/plandex)) `MIT` `Go/Docker`
- [RapidForge](https://rapidforge.io/) - 轻量级平台，用于构建 Webhook、定时任务和页面。可用 Bash 或 Lua 实现自定义逻辑。 ([源代码](https://github.com/rapidforge-io/rapidforge)) `Apache-2.0` `Go/Node.js`
- [Reasonix](https://reasonix.io) - 面向 DeepSeek 模型优化的 AI 编程代理，基于 prefix-cache 稳定性设计。支持长会话缓存命中 90%+，提供终端和浏览器 UI。 ([源代码](https://github.com/esengine/deepseek-reasonix)) `MIT` `Go/TypeScript`
- [RStudio Server](https://www.rstudio.com/products/rstudio/#Server) - 基于 Web 浏览器的 R 语言集成开发环境（IDE）。 ([源代码](https://github.com/rstudio/rstudio)) `AGPL-3.0` `Java/C++`
- [Stormkit](https://app.stormkit.io) - 应用部署和基础设施管理平台。 ([源代码](https://github.com/stormkit-io/app-stormkit-io)) `Apache-2.0` `Docker`
- [string.is](https://string.is/) - 面向开发者的在线字符串工具包。 ([源代码](https://github.com/recurser/string-is)) `AGPL-3.0` `Node.js`
- [Tabby](https://tabby.tabbyml.com) - 自托管的 AI 编程助手，提供代码补全和对话功能。支持多种 LLM 后端本地部署。 ([源代码](https://github.com/TabbyML/tabby)) `Apache-2.0` `Rust/Docker`


### 软件开发 - 低代码

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[低代码](https://en.wikipedia.org/wiki/Low-code_development_platform) 开发平台 (LCDP) 提供一个通过图形用户界面创建应用软件的开发环境。

_相关: [软件开发 - IDE 和工具](#软件开发---ide-和工具)_

- [Appsmith](https://www.appsmith.com/) - 构建管理面板、CRUD 应用和工作流。以 10 倍速度构建所需的一切。 ([源代码](https://github.com/appsmithorg/appsmith)) `Apache-2.0` `Java/Docker/K8S`
- [Appwrite](https://appwrite.io) - 为 Web、本地和移动开发人员提供的端到端后端服务器 🚀。 ([源代码](https://github.com/appwrite/appwrite)) `BSD-3-Clause` `Docker`
- [Halo](https://www.halo.run) - 一款功能强大且易于使用的网站构建工具（文档为中文）。 ([演示](https://docs.halo.run/#%E5%9C%A8%E7%BA%BF%E4%BD%93%E9%AA%8C), [源代码](https://github.com/halo-dev/halo), [客户端](https://github.com/halo-sigs/awesome-halo)) `GPL-3.0` `Java/Docker`
- [Illa Builder](https://illacloud.com) - 开源低代码开发平台（Retool 替代品）。支持拖拽式应用构建、数据库连接和 JavaScript 扩展。 ([源代码](https://github.com/illacloud/illa-builder)) `Apache-2.0` `TypeScript/Docker`
- [Manifest](https://manifest.build) - 仅需一个 YAML 文件即可完成的完整后端。 ([演示](https://manifest.new), [源代码](https://github.com/mnfst/llm-gateway)) `MIT` `Node.js`
- [NocoBase](https://www.nocobase.com) - 开源无代码开发平台，支持可视化搭建企业级业务系统、数据管理和自动化工作流。 ([源代码](https://github.com/nocobase/nocobase)) `AGPL-3.0` `TypeScript/Docker`
- [PocketBase](https://pocketbase.io/) - 将下一款 SaaS 和移动应用所需后端整合在单个文件中的解决方案。 ([源代码](https://ganigeorgiev.com/pocketbase/pocketbase)) `MIT` `Go/Docker`
- [Saltcorn](https://saltcorn.com/) - 无代码数据库应用构建器，适用于 Web 和移动应用。集成用户界面、数据后端、持久化工作流、邮件、PDF 生成和 AI 应用于一体的平台。 ([源代码](https://github.com/saltcorn/saltcorn)) `MIT` `Docker/Node.js`
- [SQLPage](https://sql-page.com) - 仅支持SQL的动态网站构建工具。 ([源代码](https://github.com/sqlpage/SQLPage)) `MIT` `Rust/Docker`
- [ToolJet](https://tooljet.io/) - 低代码框架，极少工程投入即可构建和部署内部工具（Retool 和 Mendix 的替代品）。 ([源代码](https://github.com/ToolJet/ToolJet)) `GPL-3.0` `Node.js/Docker/K8S`
- [TrailBase](https://trailbase.io/) - 开放、亚毫秒级、单可执行文件的 FireBase 替代品，带有类型安全的 REST 和实时 API，内置 JS/TS 运行时、认证及管理界面。 ([演示](https://demo.trailbase.io), [源代码](https://github.com/trailbaseio/trailbase)) `OSL-3.0` `Rust/Docker`


### 软件开发 - 功能开关

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

软件开发中的[功能开关](https://en.wikipedia.org/wiki/Feature_toggle)为维护源代码中多个功能分支提供了一种替代方案。

_相关: [软件开发 - IDE 和工具](#软件开发---ide-和工具)_

- [Featbit](https://www.featbit.co/) - 企业级功能开关平台，支持自托管。 ([源代码](https://github.com/featbit/featbit)) `MIT` `Docker/K8S`
- [Flagsmith](https://flagsmith.com) - 用于为你的应用程序添加功能开关的仪表盘、API 和 SDK（LaunchDarkly 的替代方案）。 ([源代码](https://github.com/flagsmith/flagsmith)) `BSD-3-Clause` `Docker/K8S`
- [Flipt](https://flipt.io) - 具有多个数据后端支持的功能标志解决方案（与 LaunchDarkly 的替代方案）。 ([源代码](https://github.com/flipt-io/flipt)) `GPL-3.0` `Docker/K8S/Go`
- [GO Feature Flag](https://gofeatureflag.org) - 简单、完整且轻量级的功能标志解决方案（与LaunchDarkly的替代品）。 ([源代码](https://github.com/thomaspoignant/go-feature-flag)) `MIT` `Go`
- [Nona](https://nonaconfig.com) - 远程配置和功能开关服务，提供统一的 REST API、多环境以及官方 JavaScript 和 .NET 客户端（Firebase Remote Config 的替代品）。 ([源代码](https://github.com/Ryware/nona-config)) `Apache-2.0` `Docker`


### 软件开发 - 持续集成和部署

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[持续集成](https://en.wikipedia.org/wiki/Continuous_integration)和[持续部署](https://en.wikipedia.org/wiki/Continuous_deployment)的软件和工具。

**请访问 [awesome-sysadmin/持续集成和部署](https://github.com/awesome-foss/awesome-sysadmin#continuous-integration--continuous-deployment)**

_相关: [自动化](#自动化)_



### 软件开发 - 本地化

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[本地化](https://en.wikipedia.org/wiki/Internationalization_and_localization) 是将代码和软件适应其他语言的过程。

- [Accent](https://www.accent.reviews/) - 面向开发者的翻译工具。 ([源代码](https://github.com/mirego/accent)) `BSD-3-Clause` `Elixir/Docker`
- [Tolgee](https://tolgee.io) - 面向开发者和翻译人员的友好的基于Web的本地化平台，使用户能够直接在其开发的应用程序中进行翻译。 ([源代码](https://github.com/tolgee/tolgee-platform)) `Apache-2.0` `Docker/Java`
- [Traduora](https://traduora.co) - 面向团队的翻译管理平台。 ([源代码](https://github.com/ever-co/traduora)) `AGPL-3.0` `Docker/K8S/Node.js`
- [Weblate](https://weblate.org) - 基于Web的翻译工具，与版本控制紧密集成。 ([源代码](https://github.com/WeblateOrg/weblate)) `GPL-3.0` `Python/Docker/K8S`


### 软件开发 - 测试

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

用于[软件测试](https://en.wikipedia.org/wiki/Software_testing)的工具和软件。

- [Bencher](https://bencher.dev/) - 一套持续基准测试工具套件，旨在在持续集成中捕捉性能回退。 ([源代码](https://github.com/bencherdev/bencher)) `MIT/Apache-2.0` `Rust`
- [DOMJudge](https://www.domjudge.org/) - 用于举办编程竞赛的系统，如 ICPC 区域赛和世界总决赛等。 ([演示](https://www.domjudge.org/demo), [源代码](https://github.com/DOMjudge/domjudge)) `GPL-2.0/BSD-3-Clause/MIT` `PHP`
- [Request Inbox](https://request-inbox.com/) - 用于测试和调试的 HTTP 请求收集与检查工具，支持创建收件箱、捕获请求详情和配置自定义响应。 ([演示](https://request-inbox.com/), [源代码](https://github.com/jesusnoseq/request-inbox)) `Apache-2.0` `Docker`
- [SonarQube](https://http://www.sonarqube.org) - 持续代码质量检查和安全性分析的自动化平台。 ([源代码](https://github.com/SonarSource/sonarqube)) `GPL-3.0` `Docker`
- [WebHook Tester](https://github.com/tarampampam/webhook-tester) - 用于测试 WebHook 等的强大工具。 `MIT` `Docker/Go/deb/K8S`


### 软件开发 - 项目管理

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

用于[软件项目管理](https://en.wikipedia.org/wiki/Software_project_management)的工具和软件。

_相关: [工单](#工单), [任务管理和待办清单](#任务管理和待办清单)_

- [Cgit](https://git.zx2c4.com/cgit/about/) - 用于 Git 仓库的快速轻量级 Web 界面。 ([源代码](https://git.zx2c4.com/cgit/tree/)) `GPL-2.0` `C`
- [Chocolatey](https://chocolatey.org/) - Windows 的包管理器。 ([源代码](https://github.com/chocolatey/choco)) `Apache-2.0` `C#/PowerShell`
- [F-Droid](https://f-droid.org) - 用于维护F-Droid存储库系统的服务器工具。 ([源代码](https://gitlab.com/fdroid/fdroidserver)) `AGPL-3.0` `Python/Docker/deb`
- [Forgejo](https://forgejo.org) - 一款专注于扩展、联邦和隐私的轻量级软件锻造工具（基于 Gitea 的分支）。 ([演示](https://next.forgejo.org), [源代码](https://codeberg.org/forgejo/forgejo/), [客户端](https://codeberg.org/forgejo-contrib/delightful-forgejo)) `MIT` `Docker/Go`
- [Fossil](https://www.fossil-scm.org/index.html/doc/trunk/www/index.wiki) - 分布式版本控制系统，具有维基和缺陷跟踪器功能。 `BSD-2-Clause-FreeBSD` `C`
- [Gerrit](https://www.gerritcodereview.com/) - 基于 Git 的代码审查和项目管理工具。 ([源代码](https://github.com/GerritCodeReview/gerrit)) `Apache-2.0` `Java/Docker`
- [gitbucket](https://gitbucket.github.io/) - 具有易于安装、高度可扩展性和 GitHub API 兼容性的 Git 平台（GitHub 的替代方案）。 ([源代码](https://github.com/gitbucket/gitbucket)) `Apache-2.0` `Scala/Java`
- [Gitea](https://gitea.com) - 由社区管理的轻量级代码托管解决方案（Gogs的分支）。 ([演示](https://gitea.com/explore/repos), [源代码](https://github.com/go-gitea/gitea)) `MIT` `Go/Docker/K8S`
- [GitLab](https://about.gitlab.com) - 自托管的Git仓库管理、代码审查、问题追踪、活动订阅和维基工具。 ([演示](https://gitlab.com/), [源代码](https://gitlab.com/gitlab-org/gitlab-foss)) `MIT` `Ruby/deb/Docker/K8S`
- [Gogs](https://gogs.io/) - 用Go编写的轻松自托管的Git服务。 ([源代码](https://github.com/gogs/gogs)) `MIT` `Go`
- [Huly](https://huly.io) - 一体化项目管理平台（Linear、Jira、Slack 的替代品）。 ([演示](https://app.huly.io), [源代码](https://github.com/hcengineering/platform)) `EPL-2.0` `Docker/K8S/Node.js`
- [Ideon](https://www.theideon.com) - 基于无限画布的项目工作区，可嵌入 GitHub、GitLab、Gitea 和 Forgejo 仓库，并支持笔记、链接、任务和实时协作。 ([源代码](https://github.com/3xpyth0n/ideon)) `AGPL-3.0` `Docker`
- [Kaneo](https://kaneo.app/) - 注重简洁与高效的项目管理平台。 ([演示](https://demo.kaneo.app/), [源代码](https://github.com/usekaneo/kaneo)) `MIT` `K8S/Docker`
- [Leantime](https://leantime.io) - 面向小型团队和初创企业的精益项目管理系统，助力从创意构思到交付落地的全程项目管理。 ([源代码](https://github.com/leantime/leantime)) `AGPL-3.0` `PHP/Docker`
- [Mindwendel](https://www.mindwendel.com/) - 在团队内部进行头脑风暴，并投票支持想法和思考。 ([演示](https://www.mindwendel.com), [源代码](https://github.com/b310-digital/mindwendel)) `AGPL-3.0` `Docker/Elixir`
- [minimal-git-server](https://github.com/mcarbonne/minimal-git-server) - 轻量级 Git 服务器，提供基础 CLI 管理仓库，支持多账户并可在容器中运行。 `MIT` `Docker`
- [Octobox](https://octobox.io/) `⚠` - 重新掌控您的GitHub通知。 ([源代码](https://github.com/octobox/octobox)) `AGPL-3.0` `Ruby/Docker`
- [OneDev](https://onedev.io/) - 一体化的DevOps平台，包括Git管理、问题追踪和CI/CD。简单而强大。 ([源代码](https://github.com/theonedev/onedev)) `MIT` `Java/Docker/K8S`
- [OpenProject](https://www.openproject.org) - 管理您的项目、任务和目标。通过工作包进行协作，并将其链接到 GitHub 上的拉取请求。 ([源代码](https://github.com/opf/openproject)) `GPL-3.0` `Ruby/deb/Docker`
- [Paca](https://paca-ai.org) - AI 原生项目管理平台，AI 智能体和人类在同一看板和冲刺中像 Scrum 队友一样协作。可通过配置文件和 WASM 插件配置（Jira、Trello、ClickUp 的替代品）。 ([源代码](https://github.com/Paca-AI/paca)) `Apache-2.0` `Docker/K8S`
- [Pagure](https://forge.fedoraproject.org/apps/pagure) - 轻量、强大且灵活的以 Git 为中心的代码托管平台，其功能为联邦化和去中心化开发奠定了基础。 ([演示](https://pagure.io/)) `GPL-2.0` `Docker/Python/deb`
- [Phorge](https://we.phorge.it/) - 社区驱动的软件开发项目协作、管理、组织与审查平台。 ([源代码](https://we.phorge.it/source/phorge/)) `Apache-2.0` `PHP`
- [Plane](https://plane.so) - 以尽可能简单的方式跟踪问题、史诗任务和产品路线图（JIRA、Linear 和 Height 的替代方案）。 ([演示](https://app.plane.so), [源代码](https://github.com/makeplane/plane)) `AGPL-3.0` `Docker`
- [ProjeQtOr](https://www.projeqtor.org/) - 完整、成熟的多用户项目管理系统，为项目各阶段提供广泛功能。 ([演示](https://demo.projeqtor.org/), [源代码](https://sourceforge.net/p/projectorria/code/HEAD/tree/branches/)) `AGPL-3.0` `PHP`
- [Redmine](https://www.redmine.org/) - 灵活的项目管理 Web 应用。 ([源代码](https://svn.redmine.org/redmine/)) `GPL-2.0` `Ruby`
- [Review Board](https://www.reviewboard.org/) - 适用于各种规模的项目和公司的可扩展且用户友好的代码审查工具。 ([演示](https://demo.reviewboard.org/), [源代码](https://github.com/reviewboard/reviewboard)) `MIT` `Python/Docker`
- [RhodeCode](https://rhodecode.com/) - 统一并简化 Git、Subversion 和 Mercurial 的仓库管理。 ([源代码](https://code.rhodecode.com/)) `AGPL-3.0` `Python`
- [Rukovoditel](https://www.rukovoditel.net/) - 可配置的开源项目管理，基于 Web 的应用程序。 ([源代码](https://www.rukovoditel.net/download.php)) `GPL-2.0` `PHP`
- [SCM Manager](https://www.scm-manager.org/) - 通过 http 最简单的方式共享和管理 Git、Mercurial 和 Subversion 仓库。 ([源代码](https://github.com/scm-manager/scm-manager)) `BSD-3-Clause` `Java/deb/Docker/K8S`
- [Smederee](https://smeder.ee) - 一个节俭的平台，致力于帮助人们一起构建出色的软件，充分发挥Darcs版本控制系统的力量。 ([源代码](https://smeder.ee/~jan0sch/smederee)) `AGPL-3.0` `Scala`
- [Sourcehut](https://sourcehut.org/) - 一个完整的无JavaScript Web Git界面。 ([演示](https://sr.ht/), [源代码](https://git.sr.ht/~sircmpwn/git.sr.ht/tree)) `GPL-2.0` `Go`
- [Taiga](https://www.taiga.io/) - 基于看板和 Scrum 方法的敏捷项目管理工具。 ([源代码](https://github.com/kaleidos-ventures)) `MPL-2.0` `Docker/Python/Node.js`
- [Titra](https://titra.io/) - 为自由职业者和小团队提供的时间跟踪解决方案。 ([源代码](https://github.com/titraio/titra)) `GPL-3.0` `JavaScript/Docker`
- [Trac](https://trac.edgewall.org/) - 面向软件开发项目的增强型维基和问题跟踪系统。 `BSD-3-Clause` `Python/deb`
- [Traq](https://traq.io/) - 使用PHP编写的项目管理和问题跟踪系统。 ([源代码](https://github.com/nirix/traq)) `GPL-3.0` `PHP/Node.js`
- [Tuleap](https://www.tuleap.org/) - 用于软件项目的规划、跟踪、编码和协作的自由套件。 ([源代码](https://tuleap.net/plugins/git/tuleap/tuleap/stable?p=tuleap%2Fstable.git&a=tree)) `GPL-2.0` `PHP`
- [Worklenz](https://worklenz.com) - 团队项目管理和任务协作平台。 ([源代码](https://github.com/Worklenz/worklenz)) `GPL-3.0` `Docker`
- [ZenTao](https://www.zentao.pm/) - 敏捷（Scrum）项目管理系统/工具。 ([源代码](https://github.com/easysoft/zentaopms)) `AGPL-3.0` `PHP`


### 远程桌面客户端

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[远程桌面](https://en.wikipedia.org/wiki/Remote_desktop_software)客户端软件。

- [Remmina](https://www.remmina.org/) - 功能丰富的 Linux 及类 Unix 远程桌面应用。 ([源代码](https://gitlab.com/Remmina/Remmina)) `GPL-2.0` `C`
- [Tiger VNC](https://tigervnc.org/) - 高性能多平台 VNC 客户端和服务器。 ([源代码](https://github.com/TigerVNC/tigervnc)) `GPL-2.0` `C++`
- [X2go](https://wiki.x2go.org/doku.php) - 基于 NoMachine/NX 协议的 Linux 远程桌面软件。 ([源代码](https://code.x2go.org/gitweb)) `GPL-2.0` `Perl`


### 远程访问

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[远程桌面](https://en.wikipedia.org/wiki/Remote_desktop_software)和[SSH](https://en.wikipedia.org/wiki/Secure_Shell)服务器以及用于远程管理计算机系统的Web界面。

- [Cardea](https://github.com/hectorm/cardea) - 支持访问控制、会话录制和可选 TPM 密钥保护的 SSH 跳板服务器。 `EUPL-1.2` `Go/Docker`
- [Engity's Bifröst](https://bifroest.engity.org/) - 高度可定制的 SSH 服务器，提供多种用户授权方式，并可选择如何以及在哪里执行用户会话。 ([源代码](https://github.com/engity-com/bifroest)) `Apache-2.0` `Go/Docker`
- [Guacamole](https://guacamole.apache.org) - 支持标准协议（如 VNC 和 RDP）的无客户端远程桌面网关。 ([源代码](https://github.com/apache/guacamole-server)) `Apache-2.0` `Java/C`
- [Intellissh](https://github.com/clusterzx/intellissh) - 远程桌面和服务器访问工具。 `MIT` `Docker`
- [MeshCentral](https://meshcentral.com/) - 运行自己的 Web 服务器，远程管理和控制本地网络或互联网上的任意计算机。 ([源代码](https://github.com/Ylianst/MeshCentral)) `Apache-2.0` `Node.js`
- [Nexterm](https://nexterm.dev) - 远程桌面和服务器访问工具。 ([源代码](https://github.com/gnmyt/Nexterm)) `GPL-3.0` `Docker`
- [RustDesk](https://rustdesk.com) - 开源远程桌面软件（TeamViewer 替代品）。支持自建中继服务器、端到端加密和多平台客户端。 ([源代码](https://github.com/rustdesk/rustdesk)) `AGPL-3.0` `Rust/Docker`
- [ShellHub](https://www.shellhub.io) - 现代化 SSH 服务器，可通过命令行（任意 SSH 客户端）或基于 Web 的界面远程访问 Linux 设备（sshd 的替代方案）。 ([源代码](https://github.com/shellhub-io/shellhub)) `Apache-2.0` `Docker`
- [Sshwifty](https://github.com/nirui/sshwifty) - 为 Web 打造的 SSH 和 Telnet 连接器。 ([演示](https://sshwifty-demo.nirui.org)) `AGPL-3.0` `Go/Docker`
- [Termix](https://docs.termix.site/) - 无需客户端的 Web 服务器管理平台，支持 SSH 终端、隧道和文件编辑。 ([源代码](https://github.com/Termix-SSH/Termix)) `Apache-2.0` `Docker`
- [Warpgate](https://github.com/warp-tech/warpgate) - 全透明的SSH、HTTPS、Kubernetes、MySQL和Postgres堡垒/PAM，无需额外的客户端软件。 `Apache-2.0` `Rust/Docker`
- [WeTTY](https://butlerx.github.io/wetty/#/) - 通过http/https在浏览器中使用的终端。 ([源代码](https://github.com/butlerx/wetty)) `MIT` `Docker/Node.js`
- [XPipe](https://xpipe.io) - 远程桌面和服务器访问工具。 ([源代码](https://github.com/xpipe-io/xpipe)) `GPL-3.0` `Docker`


### 通信 - IRC

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[IRC](https://en.wikipedia.org/wiki/Internet_Relay_Chat)通信软件。

- [Ergo](https://ergo.chat/) - 用Go编写的现代IRCv3服务器，结合了ircd、服务框架和弹幕的功能。 ([源代码](https://github.com/ergochat/ergo)) `MIT` `Go/Docker`
- [Glowing Bear](https://github.com/glowing-bear/glowing-bear) - WeeChat的Web前端。 ([演示](https://www.glowing-bear.org)) `GPL-3.0` `Node.js`
- [InspIRCd](https://www.inspircd.org/) - 用于Linux、BSD、Windows和macOS的用C++编写的模块化IRC服务器。 ([源代码](https://github.com/inspircd/inspircd)) `GPL-2.0` `C++/Docker`
- [Kiwi IRC](https://kiwiirc.com/) - 支持主题的响应式 Web IRC 客户端。 ([演示](https://kiwiirc.com/nextclient/), [源代码](https://github.com/kiwiirc/kiwiirc)) `Apache-2.0` `Node.js`
- [ngircd](https://ngircd.barton.de/) - 适用于小型或私有网络的便携轻量级互联网中继聊天 (IRC) 服务器。 ([源代码](https://github.com/ngircd/ngircd)) `GPL-2.0` `C/deb`
- [Quassel IRC](https://quassel-irc.org/) - 分布式IRC客户端，意味着一个（或多个）客户端可以连接到和从一个中央核心分离。 ([源代码](https://github.com/quassel/quassel)) `GPL-2.0` `C++`
- [Robust IRC](https://robustirc.net/) - 无网络分裂的 IRC。基于 RobustSession 协议的分布式 IRC 服务器。 ([源代码](https://github.com/robustirc/robustirc)) `BSD-3-Clause` `Go`
- [The Lounge](https://thelounge.chat/) - 自托管的 Web IRC 客户端。 ([演示](https://demo.thelounge.chat/), [源代码](https://github.com/thelounge/thelounge)) `MIT` `Node.js/Docker`
- [UnrealIRCd](https://www.unrealircd.org/) - 一款模块化、先进且高度可配置的用C语言编写的IRC服务器，适用于Linux、BSD、Windows和macOS。 ([源代码](https://github.com/unrealircd/unrealircd)) `GPL-2.0` `C`
- [Weechat](https://weechat.org/) - 快速、轻量且可扩展的聊天客户端。 ([源代码](https://github.com/weechat/weechat)) `GPL-3.0` `C/Docker/deb`
- [ZNC](https://wiki.znc.in/ZNC) - 先进的IRC代理服务器。 ([源代码](https://github.com/znc/znc)) `Apache-2.0` `C++/deb`


### 通信 - SIP

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[SIP](https://en.wikipedia.org/wiki/Session_Initiation_Protocol)/[IPBX](https://en.wikipedia.org/wiki/IP_PBX)电话软件。

- [Asterisk](https://www.asterisk.org/) - 易于使用但先进的 IP PBX 系统、VoIP 网关和会议服务器。 ([源代码](https://github.com/asterisk/asterisk)) `GPL-2.0` `C/deb`
- [Flexisip](https://www.linphone.org/en/flexisip-sip-server/) - 完整、模块化且可扩展的 SIP 服务器，包含推送网关，可在需要推送通知以便在应用未处于前台时接收信息的移动设备平台上，传递 SIP 来电或文本消息。 ([源代码](https://github.com/BelledonneCommunications/flexisip)) `AGPL-3.0` `C/Docker`
- [Freepbx](https://www.freepbx.org) - 基于Web的开源图形用户界面，用于控制和管理Asterisk。 ([源代码](https://git.freepbx.org/projects/FREEPBX)) `GPL-2.0` `PHP`
- [FreeSWITCH](https://freeswitch.org/) - 可扩展的开源跨平台电话平台。 ([源代码](https://github.com/signalwire/freeswitch)) `MPL-2.0` `C`
- [FusionPBX](https://www.fusionpbx.com/) - 基于Web的多平台语音交换机 FreeSWITCH 的管理界面。 ([源代码](https://github.com/fusionpbx/fusionpbx)) `MPL-1.1` `PHP`
- [Kamailio](https://www.kamailio.org/w/) - 模块化的SIP服务器（注册/代理/路由器等）。 ([源代码](https://github.com/kamailio/kamailio)) `GPL-2.0` `C/deb`
- [openSIPS](https://opensips.org/) - 用于语音、视频、即时消息、在线状态及其他 SIP 扩展的 SIP 代理/服务器。 ([源代码](https://github.com/OpenSIPS/opensips)) `GPL-2.0` `C`
- [Routr](https://routr.io) - 轻量级 SIP 代理、位置服务器和注册器，适用于可靠且可扩展的 SIP 基础设施。 ([源代码](https://github.com/fonoster/routr)) `MIT` `Docker/K8S`
- [SIP3](https://sip3.io/) - VoIP故障排除和监控平台。 ([演示](https://demo.sip3.io), [源代码](https://github.com/sip3io/)) `Apache-2.0` `Java`
- [SIPCAPTURE Homer](https://www.sipcapture.org/) - 用于故障排除和监控VoIP通话的工具。 ([源代码](https://github.com/sipcapture/homer)) `AGPL-3.0` `Node.js/Go/Docker`
- [Wazo](https://wazo-platform.org/) - 在Asterisk之上构建的功能齐全的IPBX解决方案，具有集成的Web管理界面和RESTful API。 ([源代码](https://github.com/wazo-platform)) `GPL-3.0` `Python`
- [Yeti-Switch](https://yeti-switch.org/) - 集成计费和路由引擎以及REST API的中继类4软交换（SBC）。 ([演示](https://demo.yeti-switch.org/), [源代码](https://github.com/yeti-switch)) `GPL-2.0` `C++/Ruby`


### 通信 - XMPP - Web 客户端

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[可扩展消息和出席协议](https://en.wikipedia.org/wiki/XMPP) Web客户端/界面。

- [Converse.js](https://conversejs.org/) - 在浏览器中的 XMPP 聊天客户端。 ([源代码](https://github.com/conversejs/converse.js)) `MPL-2.0` `JavaScript`
- [Libervia](https://repos.goffi.org/libervia-web) - Salut à Toi的Web前端。 `AGPL-3.0` `Python`
- [Salut à Toi](https://www.salut-a-toi.org/) - 多用途、多前端、自由且分散的通讯工具。 ([源代码](https://repos.goffi.org/libervia-backend)) `AGPL-3.0` `Python`


### 通信 - XMPP - 服务器

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[可扩展消息和出席协议](https://en.wikipedia.org/wiki/XMPP)服务器。

- [ejabberd](https://www.ejabberd.im/) - XMPP即时消息服务器。 ([源代码](https://github.com/processone/ejabberd)) `GPL-2.0` `Erlang/Docker`
- [MongooseIM](https://www.erlang-solutions.com/products/mongooseim.html) - 移动消息平台，注重性能和可扩展性。 ([源代码](https://github.com/esl/MongooseIM)) `GPL-2.0` `Erlang/Docker/K8S`
- [Openfire](https://www.igniterealtime.org/projects/openfire/) - 实时协作（RTC）服务器。 ([源代码](https://github.com/igniterealtime/Openfire)) `Apache-2.0` `Java`
- [Prosody IM](https://prosody.im/) - 功能丰富且易于配置的XMPP服务器。 ([源代码](https://hg.prosody.im/)) `MIT` `Lua`
- [Snikket](https://snikket.org/) - 一体化的Docker化简易XMPP解决方案，包括Web管理和客户端。 ([源代码](https://github.com/snikket-im/snikket-server), [客户端](https://snikket.org/app/)) `Apache-2.0` `Docker`
- [Tigase](https://tigase.net/xmpp-server) - Java 中的 XMPP 服务器实现。 ([源代码](https://github.com/tigase/tigase-server)) `GPL-3.0` `Java`


### 通信 - 定制通信系统

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[通信软件](https://en.wikipedia.org/wiki/Communication_software) 用于提供对系统的远程访问，以及在不同计算机或用户之间以文本、音频和/或视频格式交换文件和消息，使用其自定义协议。

- [AnyCable](https://anycable.io/) - 实时服务器，支持通过 WebSockets、服务器推送事件（Server-sent events）等实现可靠的双向通信。 ([演示](https://demo.anycable.io), [源代码](https://github.com/anycable/anycable)) `MIT` `Go/Docker`
- [Apprise](https://github.com/caronc/apprise) - Apprise 允许您向几乎所有我们今天可以使用的最流行的通知服务发送通知，如：Telegram、Discord、Slack、Amazon SNS、Gotify 等。 `MIT` `Python/Docker/deb`
- [Centrifugo](https://centrifugal.dev/) - 语言无关的实时消息（Websocket或SockJS）服务器。 ([演示](https://github.com/centrifugal/centrifugo#demo), [源代码](https://github.com/centrifugal/centrifugo)) `MIT` `Go/Docker/K8S`
- [Chitchatter](https://chitchatter.im/) - 一个点对点的聊天应用，无需服务器，去中心化且消息短暂。 ([源代码](https://github.com/jeremyckahn/chitchatter)) `GPL-2.0` `Node.js`
- [Conduit](https://conduit.rs/) - 由Matrix支持的简单、快速且可靠的聊天服务器。 ([源代码](https://gitlab.com/famedly/conduit)) `Apache-2.0` `Rust`
- [Continuwuity](https://continuwuity.org/) - 社区驱动的 Matrix 家庭服务器，专注于用户体验和新功能（conduwuit 的延续，Conduit 的分支）。 ([源代码](https://forgejo.ellis.link/continuwuation/continuwuity)) `Apache-2.0` `Rust/Docker/K8S/deb`
- [Databag](https://github.com/balzack/databag) - 面向 Web、iOS 和 Android 的联合、端到端加密的消息服务，支持文本、照片、视频以及 WebRTC 视频和音频通话。 `Apache-2.0` `Docker`
- [Element](https://element.io) - 用于Web、iOS和Android的功能齐全的Matrix客户端。 ([源代码](https://github.com/element-hq/element-web)) `Apache-2.0` `Node.js`
- [Fizzy](https://fizzy.do) - 轻量级即时通讯平台。 ([源代码](https://github.com/basecamp/fizzy)) `GPL-3.0` `Docker`
- [Fluxer](https://fluxer.com) - 面向好友、群组和社区的即时通讯与 VoIP 平台（Discord 的替代品）。 ([演示](https://fluxer.com), [源代码](https://github.com/fluxerapp/fluxer), [客户端](https://github.com/awesome-fluxer/awesome-fluxer)) `AGPL-3.0` `Docker`
- [GlobaLeaks](https://www.globaleaks.org/) - 一个举报软件，使任何人都能轻松设置和维护一个安全的报告平台。 ([演示](https://demo.globaleaks.org), [源代码](https://github.com/globaleaks/globaleaks-whistleblowing-software)) `AGPL-3.0` `Python/deb/Docker`
- [GNUnet](https://gnunet.org/) - 用于去中心化、点对点网络的软件框架。 ([源代码](https://gnunet.org/git/)) `GPL-3.0` `C`
- [Gotify](https://gotify.net/) - 带有 Android 和 CLI 客户端的通知服务器（PushBullet 的替代品）。 ([源代码](https://github.com/gotify/server), [客户端](https://github.com/gotify/android)) `MIT` `Go/Docker`
- [Hyphanet](https://hyphanet.org/) - 匿名分享文件，浏览和发布_freesites_（仅通过Hyphanet访问的网站）并在论坛上聊天。 ([源代码](https://github.com/hyphanet/fred)) `GPL-2.0` `Java`
- [Jami](https://jami.net/) - 通用通信平台，保护用户的隐私和自由。 ([源代码](https://git.jami.net/savoirfairelinux?sort=latest_activity_desc&filter=jami)) `GPL-3.0` `C++`
- [Live Helper Chat](https://livehelperchat.com/) - 用于网站的实时支持聊天。 ([源代码](https://github.com/LiveHelperChat/livehelperchat)) `Apache-2.0` `PHP`
- [Mumble](https://wiki.mumble.info/wiki/Main_Page) - 低延迟、高质量的语音/文本聊天软件。 ([源代码](https://github.com/mumble-voip/mumble), [客户端](https://wiki.mumble.info/wiki/3rd_Party_Applications)) `BSD-3-Clause` `C++/deb`
- [Notifo](https://github.com/notifo-io/notifo) - 多通道通知服务器，支持电子邮件、移动推送、Web推送、短信、消息和JavaScript插件。 `MIT` `C#`
- [Novu](https://novu.co/) - 面向开发者的通知基础设施。 ([源代码](https://github.com/novuhq/novu/)) `MIT` `Docker/Node.js`
- [ntfy](https://ntfy.sh/) - 使用HTTP PUT/POST向手机或桌面推送通知，具有Android应用程序、命令行界面和Web应用程序，类似于Pushover和Gotify。 ([演示](https://ntfy.sh/app), [源代码](https://github.com/binwiederhier/ntfy), [客户端](https://github.com/binwiederhier/ntfy-android)) `Apache-2.0/GPL-2.0` `Go/Docker/K8S`
- [One Time Secret](https://docs.onetimesecret.com) - 通过仅可查看一次的自毁链接安全地分享敏感信息。 ([演示](https://onetimesecret.com), [源代码](https://github.com/onetimesecret/onetimesecret)) `MIT` `Docker/Ruby/Node.js`
- [OpenWA](https://www.open-wa.org) `⚠` - 将消息收发暴露为 REST 端点的 WhatsApp API 网关，带 Web 仪表板、多账号会话和 Webhook 事件（WhatsApp Business API 服务商的替代品）。 ([源代码](https://github.com/rmyndharis/OpenWA), [客户端](https://github.com/rmyndharis/OpenWA-plugins)) `MIT` `Docker`
- [OTS](https://ots.fyi/) - 一次性秘密分享平台，使用浏览器中的对称256位AES加密。 ([源代码](https://github.com/Luzifer/ots)) `Apache-2.0` `Go`
- [PushBits](https://github.com/pushbits/server) - 用于通过 Matrix 转发推送通知的通知服务器，类似于 PushBullet 和 Gotify。 `ISC` `Go`
- [RetroShare](https://retroshare.cc) - 安全而去中心化的通信系统。提供去中心化聊天、论坛、消息传递、文件传输等功能。 ([源代码](https://github.com/RetroShare/RetroShare)) `GPL-2.0` `C++`
- [Rocket.Chat](https://rocket.chat/) - 以数据保护为首要的通信平台（Gitter.im 和 Slack 的替代方案）。 ([源代码](https://github.com/RocketChat/Rocket.Chat)) `MIT` `Node.js/Docker/K8S`
- [SAMA](https://samacloud.io) - 面向 Web 和移动应用的聊天服务器，内置集群和推送通知。 ([演示](https://app.samacloud.io/demo), [源代码](https://github.com/SAMA-Communications/sama-server), [客户端](https://github.com/SAMA-Communications/sama-client)) `GPL-3.0` `Node.js/Docker`
- [Screego](https://screego.net) - 通过 Web 浏览器快速与一人或多人共享屏幕的简单工具。 ([演示](https://app.screego.net/), [源代码](https://github.com/screego/server)) `GPL-3.0` `Docker/Go`
- [Shhh](https://github.com/smallwat3r/shhh) - 将秘密信息从电子邮件或聊天记录中保密，使用带有密码和过期日期的安全链接进行共享。 `MIT` `Python`
- [SimpleX Chat](https://github.com/simplex-chat/simplex-chat) - 最私密和安全的聊天和应用程序平台 - 现在支持双向棘轮端对端加密。 `AGPL-3.0` `Haskell`
- [Spectrum 2](https://spectrum.im/) - 即时通讯传输工具。允许用户即使使用不同的即时通讯网络也能一起聊天。 ([源代码](https://github.com/SpectrumIM/spectrum2)) `GPL-3.0` `C++`
- [Stoat](https://stoat.chat/) - 采用现代 Web 技术构建、以用户为中心的聊天平台。 ([源代码](https://github.com/stoatchat/self-hosted)) `AGPL-3.0/MIT` `Rust`
- [Synapse](https://element-hq.github.io/synapse/latest/index.html) - 用于 [Matrix](https://matrix.org/) 的服务器，Matrix 是一种用于分散式持久通信的开放标准。 ([源代码](https://github.com/element-hq/synapse)) `Apache-2.0` `Python/deb`
- [Tiledesk](https://tiledesk.com) - 从潜在客户获取到售后、从 WhatsApp 到网站的一体化客户互动平台。具备全渠道实时客服和 AI 聊天机器人（Intercom、Zendesk、Tawk.to 的替代品）。 ([源代码](https://github.com/Tiledesk/tiledesk)) `MIT` `Docker/K8S`
- [Tinode](https://github.com/tinode) - 即时通讯平台。后端使用 Go 编写。客户端包括：Swift iOS、Java Android、JS Web 应用、可脚本化命令行；还包括聊天机器人。 ([演示](https://sandbox.tinode.co/), [源代码](https://github.com/tinode/chat), [客户端](https://github.com/tinode/webapp)) `GPL-3.0` `Go`
- [Tox](https://tox.chat/) - 分布式、安全的即时通讯应用，具备音频和视频聊天功能。 ([源代码](https://github.com/TokTok/c-toxcore)) `GPL-3.0` `C`
- [Tuwunel](https://tuwunel.chat) - 高性能、功能丰富的 Matrix 聊天服务器，是 conduwuit 的继任者（Conduit 的分支）。 ([演示](https://try.tuwunel.chat/), [源代码](https://github.com/matrix-construct/tuwunel)) `Apache-2.0` `deb/Docker/Nix/Rust`
- [Typebot](https://typebot.io) - 对话式应用构建器（Typeform 和 Landbot 的替代品）。 ([源代码](https://github.com/baptisteArno/typebot.io)) `AGPL-3.0` `Docker`
- [WBO](https://github.com/lovasoa/whitebophir) - 实时协作的Web白板，可用于图表、绘图和笔记。 ([演示](https://wbo.ophir.dev/)) `AGPL-3.0` `Node.js/Docker`
- [Zulip](https://zulip.org) - 强大的群组聊天应用。 ([源代码](https://github.com/zulip/zulip)) `Apache-2.0` `Python`


### 通信 - 电子邮件 - Web 邮件客户端

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[Webmail](https://en.wikipedia.org/wiki/Webmail)客户端。

- [Cypht](https://cypht.org) - 用于您的电子邮件帐户的Feed阅读器。 ([源代码](https://github.com/cypht-org/cypht)) `LGPL-2.1` `PHP`
- [Roundcube](https://roundcube.net) - 具有类似应用程序界面的基于浏览器的 IMAP 客户端。 ([源代码](https://github.com/roundcube/roundcubemail)) `GPL-3.0` `PHP/deb`
- [SnappyMail](https://github.com/the-djmaze/snappymail) - 简单、现代、轻量且快速的基于Web的电子邮件客户端（RainLoop的分支）。 `AGPL-3.0` `PHP`
- [SquirrelMail](https://squirrelmail.org) - 另一个基于浏览器的IMAP客户端。 ([源代码](https://sourceforge.net/p/squirrelmail/code/HEAD/tree/)) `GPL-2.0` `PHP`


### 通信 - 电子邮件 - 完整解决方案

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

简化[电子邮件](https://en.wikipedia.org/wiki/Email)服务器的部署，例如适用于经验不足或急躁的管理员。

- [AnonAddy](https://anonaddy.com) - 用于创建别名的电子邮件转发服务。 ([源代码](https://github.com/anonaddy/anonaddy)) `MIT` `PHP/Docker`
- [b1gMail](https://www.b1gmail.eu) - 完整的电子邮件解决方案，可在任何具有 PHP 和 MariaDB 的网络空间上运行。它支持 POP3 通配符邮箱，并且如果您运行自己的服务器，还可以与 Postfix 或 b1gMailServer 集成。 ([源代码](https://codeberg.org/b1gMail/b1gMail), [客户端](https://www.b1gmail.eu/en/start/addon-b1gmailserver/)) `GPL-2.0` `PHP`
- [BBYEN](https://github.com/MarcelRobitaille/bbyen) - Bring Back YouTube Email Notifications! YouTube 上传 email 通知 replacement。 `MIT` `TypeScript`
- [Bulwark](https://bulwarkmail.org) - JMAP Webmail built for the 21st Century. A 现代化, 自托管 email 客户端 for Stalwart Mail 服务器 powered by the JMAP protocol. Email, 日历, contacts and 文件. 快速, 私有, and 开源. ([源代码](https://github.com/bulwarkmail/webmail)) `GPL-3.0` `TypeScript`
- [DadaMail](https://dadamailproject.com/) - 用 Perl 编写的邮件列表管理器。 ([源代码](https://sourceforge.net/projects/dadamail/files/)) `GPL-2.0` `Perl`
- [DebOps](https://docs.debops.org/) - 将基于 Debian 的数据中心装在一个盒子里。一组通用的 Ansible 角色，可用于管理 Debian 或 Ubuntu 主机。 ([源代码](https://github.com/debops/debops)) `GPL-3.0` `Ansible/Python`
- [docker-mailserver](https://docker-mailserver.github.io/docker-mailserver/edge/) - 在容器中运行的生产就绪的全栈但简单的邮件服务器（SMTP、IMAP、LDAP、Antispam、Antivirus等）。仅配置文件，没有 SQL 数据库。 ([源代码](https://github.com/docker-mailserver/docker-mailserver)) `MIT` `Docker`
- [Gmail Cleaner](https://gururagavendra.github.io/gmail-cleaner/) - Gmail Cleaner 是一个自托管的  应用。 ([源代码](https://github.com/Gururagavendra/gmail-cleaner)) `GPL-3.0` `Docker`
- [Hyvor Relay](https://relay.hyvor.com) - Hyvor Relay 是一个自托管的  应用。 ([源代码](https://github.com/hyvor/relay)) `GPL-3.0` `Docker`
- [Inboxen](https://inboxen.org) - 让你拥有无限数量的唯一收件箱。 ([源代码](https://codeberg.org/Inboxen/Inboxen)) `GPL-3.0` `Python`
- [iRedMail](https://www.iredmail.org/) - 基于Postfix和Dovecot的功能齐全的邮件服务器解决方案。 ([源代码](https://github.com/iredmail/iRedMail)) `GPL-3.0` `Shell`
- [Maddy Mail Server](https://maddy.email/) - 一体化邮件服务器，实现了 SMTP（MTA 和 MX）与 IMAP 协议。用单一守护进程替代 Postfix、Dovecot、OpenDKIM、OpenSPF 和 OpenDMARC。 ([源代码](https://github.com/foxcpp/maddy)) `GPL-3.0` `Go`
- [Mail-in-a-Box](https://mailinabox.email/) - 通过一个命令将任何Ubuntu服务器转变为功能齐全的邮件服务器。 ([源代码](https://github.com/mail-in-a-box/mailinabox)) `CC0-1.0` `Shell`
- [Mailcow](https://mailcow.email/) - 基于Dovecot、Postfix和其他开源软件的邮件服务器套件，提供现代化的Web界面进行管理。 ([源代码](https://github.com/mailcow/mailcow-dockerized)) `GPL-3.0` `Docker/PHP`
- [MailFlow](https://mailflow.sh) - MailFlow 是一个自托管的  应用。 ([源代码](https://github.com/maathimself/mailflow)) `GPL-3.0` `Docker`
- [Mailpit](https://mailpit.axllent.org) - 面向开发者的电子邮件测试和调试工具。 ([源代码](https://github.com/axllent/mailpit)) `GPL-3.0` `Docker`
- [Mailu](https://mailu.io/) - 简洁而功能完备的邮件服务器，以一组 Docker 镜像形式提供。 ([源代码](https://github.com/Mailu/Mailu)) `MIT` `Docker/Python`
- [Modoboa](https://modoboa.org/en/) - 邮件托管与管理平台，提供现代简洁的 Web 用户界面。 ([源代码](https://github.com/modoboa/modoboa)) `ISC` `Python`
- [Mox](https://www.xmox.nl/) - 完整的电子邮件解决方案，支持IMAP4、SMTP、SPF、DKIM、DMARC、MTA-STS、DANE和DNSSEC，基于声誉和内容的垃圾邮件过滤，国际化（IDNA），通过ACME和Let's Encrypt自动TLS，帐户自动配置和Webmail。 ([源代码](https://github.com/mjl-/mox)) `MIT` `Go`
- [Nortix Mail](https://github.com/Zhoros/NortixMail) - Nortix Mail 是一个自托管的  应用。 `GPL-3.0` `Docker`
- [Postal](https://docs.postalserver.io/) - 面向网站和 Web 服务器的完整且功能齐全的邮件服务器。 ([源代码](https://github.com/postalserver/postal)) `MIT` `Docker/Ruby`
- [Simple NixOS Mailserver](https://gitlab.com/simple-nixos-mailserver/nixos-mailserver) - 利用 Nix 生态系统的完整邮件服务器解决方案。 `GPL-3.0` `Nix`
- [SimpleLogin](https://simplelogin.io) - 开源电子邮件别名解决方案，用于保护您的电子邮件地址。附带浏览器扩展和移动应用程序。 ([源代码](https://github.com/simple-login/app)) `MIT` `Docker/Python`
- [Stalwart Mail Server](https://stalw.art) - 支持 JMAP、IMAP4 和 SMTP，具备丰富现代功能的一体化邮件服务器。 ([源代码](https://github.com/stalwartlabs/stalwart)) `AGPL-3.0` `Rust/Docker`
- [wildduck](https://wildduck.email/) - 可伸缩的无单点故障IMAP/POP3邮件服务器。 ([源代码](https://github.com/zone-eu/wildduck)) `EUPL-1.2` `Node.js/Docker`


### 通信 - 电子邮件 - 邮件传输代理

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[邮件传输代理](https://en.wikipedia.org/wiki/Message_transfer_agent)（MTA） - [SMTP](https://en.wikipedia.org/wiki/Simple_Mail_Transfer_Protocol)服务器。

- [chasquid](https://blitiri.com.ar/p/chasquid/) - 专注于简单性、安全性和易操作性的SMTP（电子邮件）服务器。 ([源代码](https://blitiri.com.ar/git/r/chasquid/)) `Apache-2.0` `Go`
- [Courier MTA](https://www.courier-mta.org/) - 快速、可扩展的企业邮件/协作服务器，提供ESMTP、IMAP、POP3、Webmail、邮件列表、基本的基于Web的日历和调度服务。 ([源代码](https://www.courier-mta.org/repo.html)) `GPL-3.0` `C/deb`
- [DragonFly](https://github.com/corecode/dma) - 适用于家庭和办公室使用的小型MTA。适用于Linux和FreeBSD。 `BSD-3-Clause` `C`
- [EmailRelay](https://emailrelay.sourceforge.net/) - 一个小巧且易于配置的Windows和Linux SMTP和POP3服务器。 ([源代码](https://sourceforge.net/p/emailrelay/code/HEAD/tree/)) `GPL-3.0` `C++`
- [Exim](https://www.exim.org/) - 在剑桥大学开发的消息传输代理（MTA）。 ([源代码](https://git.exim.org/exim.git)) `GPL-3.0` `C/deb`
- [Haraka](https://haraka.github.io/) - 快速、高度可扩展且事件驱动的 SMTP 服务器。 ([源代码](https://github.com/haraka/Haraka)) `MIT` `Node.js`
- [OpenSMTPD](https://opensmtpd.org/) - 来自OpenBSD项目的安全SMTP服务器实现。 ([源代码](https://github.com/OpenSMTPD/OpenSMTPD/)) `ISC` `C/deb`
- [Postfix](http://www.postfix.org/) - 快速、易于管理且安全的Sendmail替代品。 `IPL-1.0` `C/deb`
- [Sendmail](https://www.proofpoint.com/us/products/email-protection/open-source-email-solution) - 消息传输代理（MTA）。 `Sendmail` `C/deb`


### 通信 - 电子邮件 - 邮件列表和通讯

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[邮件列表](https://en.wikipedia.org/wiki/Mailing_list)服务器和群发邮件软件 - 一条消息发送给多个接收者。

_相关: [客户关系管理（CRM）](#客户关系管理（crm）)_

- [HyperKitty](https://wiki.list.org/HyperKitty) - 访问 GNU Mailman v3 存档。 ([演示](https://lists.mailman3.org/), [源代码](https://gitlab.com/mailman/hyperkitty)) `GPL-3.0` `Python`
- [Keila](https://www.keila.io) - 可靠且易于使用的新闻通讯工具（Mailchimp 和 Sendinblue 的替代品）。 ([演示](https://app.keila.io), [源代码](https://github.com/pentacent/keila)) `AGPL-3.0` `Docker`
- [Listmonk](https://listmonk.app/) - 高性能的自托管通讯和邮件列表管理器，带有现代化的仪表板。 ([演示](https://demo.listmonk.app/), [源代码](https://github.com/knadh/listmonk)) `AGPL-3.0` `Go/Docker`
- [Mailman](https://www.list.org/) - 管理电子邮件讨论组和电子通讯订阅列表。 ([源代码](https://gitlab.com/mailman/)) `GPL-3.0` `Python`
- [Mautic](https://www.mautic.org/) - 营销自动化软件（支持电子邮件、社交媒体等渠道）。 ([源代码](https://github.com/mautic/mautic)) `GPL-3.0` `PHP`
- [mlmmj](https://mlmmj.org/) - 轻松愉快的邮件列表管理工具。 ([源代码](https://codeberg.org/mlmmj/mlmmj)) `MIT` `C`
- [phpList](https://www.phplist.org) - 具有高级订阅者、退信和插件管理功能的新闻通讯和电子邮件营销工具。 ([源代码](https://github.com/phpList/phplist3)) `AGPL-3.0` `PHP`
- [Postorius](https://docs.mailman3.org/projects/postorius/en/latest/) - 用于访问GNU Mailman的Web用户界面。 ([源代码](https://gitlab.com/mailman/postorius/)) `GPL-3.0` `Python`
- [Schleuder](https://schleuder.nadir.org/) - 具有转发功能的 GPG 启用的邮件列表管理器。 ([源代码](https://0xacab.org/schleuder/schleuder/tree/master)) `GPL-3.0` `Ruby`
- [Sympa](https://www.sympa.community/) - 邮件列表管理器。 ([源代码](https://github.com/sympa-community/sympa)) `GPL-2.0` `Perl`


### 通信 - 电子邮件 - 邮件投递代理

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[邮件传送代理](https://en.wikipedia.org/wiki/Message_delivery_agent)（MDA） - [IMAP](https://en.wikipedia.org/wiki/Internet_Message_Access_Protocol)/[POP3](https://en.wikipedia.org/wiki/Post_Office_Protocol)服务器软件。

- [Cyrus IMAP](https://www.cyrusimap.org/) - 电子邮件（IMAP/POP3）、联系人和日历服务器。 ([源代码](https://github.com/cyrusimap/cyrus-imapd)) `BSD-3-Clause-Attribution` `C`
- [DavMail](https://davmail.sourceforge.net/) `⚠` - POP/IMAP/SMTP/Caldav/Carddav/LDAP 交换网关，允许用户通过 Outlook Web Access 使用任何邮件或日历客户端连接 Exchange 服务器，无论是在互联网还是防火墙之后。 ([源代码](https://github.com/mguessan/davmail)) `GPL-2.0` `Java`
- [Dovecot](https://www.dovecot.org/) - 主要以安全性为重点编写的IMAP和POP3服务器。 ([源代码](https://github.com/dovecot/core)) `MIT/LGPL-2.1` `C/deb`


### 通信 - 社交网络和论坛

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[社交网络](https://en.wikipedia.org/wiki/Social_networking_service)和[论坛](https://en.wikipedia.org/wiki/Internet_forum)软件。

- [Akkoma](https://akkoma.social/) - 基于 Mastodon、GNU social 和 ActivityPub 兼容性的联邦微博服务器。 ([源代码](https://akkoma.dev/AkkomaGang/akkoma)) `AGPL-3.0` `Elixir/Docker`
- [Answer](https://answer.apache.org) - 基于知识的社区软件。您可以用它快速搭建产品技术支持、客户支持、用户交流等问答社区。 ([源代码](https://github.com/apache/answer)) `Apache-2.0` `Docker/Go`
- [Artalk](https://artalk.js.org/) - 用 Golang 构建的评论系统，为您的网站提供轻量且高度可定制的评论解决方案。 ([源代码](https://github.com/ArtalkJS/Artalk)) `MIT` `Go/Docker`
- [AsmBB](https://board.asm32.info) - 快速的、基于 SQLite 的论坛引擎，使用汇编语言编写。 ([源代码](https://asm32.info/fossil/asmbb/index)) `EUPL-1.2` `Assembly`
- [BuddyPress](https://buddypress.org/about/) - 强大的插件，通过用户配置文件、活动流、用户组等社交网络功能，将您的 WordPress.org 强大的站点超越博客。 ([源代码](https://github.com/buddypress/BuddyPress)) `GPL-2.0` `PHP`
- [Chat Ollama](https://github.com/sugarforever/chat-ollama) - ChatOllama is an 开源 AI chatbot that brings cutting-edge language 模型 to your fingertips while keeping your 数据 私有 and 安全. `MIT` `TypeScript`
- [Chatbot Ui](https://github.com/mckaywrigley/chatbot-ui) - AI 聊天 for any 模型. `MIT` `TypeScript`
- [Chatgpt Next Web](https://github.com/ChatGPTNextWeb/ChatGPT-Next-Web) - Chatgpt Next Web 是一个自托管的  应用。 `MIT` `Docker`
- [Chatgpt Shortcut](https://github.com/rockbenben/ChatGPT-Shortcut) - 🚀💪Maximize your 效率 and 生产力. The ultimate hub to 管理, 自定义, and 分享 提示. (English/中文/Español/العربية). 让生产力加倍的 AI 快捷指令。更高效地管理提示词，在分享社区中发现适用于不同场景的灵感。 `MIT` `TypeScript`
- [Chatto](https://chatto.run) - 即时通讯和社交平台。 ([源代码](https://github.com/chattocorp/chatto)) `GPL-3.0` `Docker`
- [Cially](https://cially.org) - 即时通讯和社交平台。 网站统计和数据分析平台。 ([源代码](https://github.com/cially/cially)) `GPL-3.0` `Docker`
- [circled.me](https://circled.me) - 即时通讯和社交平台。 ([源代码](https://github.com/circled-me/server)) `GPL-3.0` `Docker`
- [Convos](https://http://convos.chat) - 即时通讯和社交平台。 ([源代码](https://github.com/convos-chat/convos)) `GPL-3.0` `Docker`
- [Coral](https://coralproject.net/) - Vox Media提供的更好的评论体验。 ([源代码](https://github.com/coralproject/talk)) `Apache-2.0` `Docker/Node.js`
- [Crproxy](https://github.com/wzshiming/crproxy) - Crproxy 是一个自托管的  应用。 `MIT` `Docker`
- [Dailyhot](https://github.com/imsyy/DailyHot) - DailyHot 今日热榜前端页面 | API：https://GitHub.com/imsyy/DailyHotApi。 `MIT` `TypeScript`
- [diaspora*](https://diasporafoundation.org/) - 分布式社交网络服务器。 ([源代码](https://github.com/diaspora/diaspora)) `AGPL-3.0` `Ruby`
- [Digiboard](https://digiboard.app/) - 创建协作式白板（文档以法语提供）。 ([源代码](https://codeberg.org/ladigitale/digiboard)) `AGPL-3.0` `Node.js`
- [Discourse](https://www.discourse.org/) - 基于Ruby和JS的高级论坛/社区解决方案。 ([演示](https://try.discourse.org/), [源代码](https://github.com/discourse/discourse)) `GPL-2.0` `Docker`
- [Dribdat](https://dribdat.cc) - Dribdat 是一个自托管的  应用。 ([源代码](https://github.com/dribdat/dribdat)) `GPL-3.0` `Docker`
- [Easyimages2.0](https://github.com/icret/EasyImages2.0) - Easyimages2.0 是一个自托管的  应用。 `MIT` `Docker`
- [Element Web](https://github.com/vector-im/element-web) - Element Web 是一个自托管的  应用。 `MIT` `Docker`
- [Elgg](https://elgg.org/) - 强大的开源社交网络引擎。 ([源代码](https://github.com/Elgg/Elgg)) `GPL-2.0` `PHP`
- [Enigma 1/2 BBS](https://nuskooler.github.io/enigma-bbs/) - 现代的跨平台 BBS 引擎，支持无限数量的“呼叫者”以及对传统 DOS 外挂游戏的支持。 ([源代码](https://github.com/NuSkooler/enigma-bbs)) `BSD-2-Clause` `Shell/Docker/Node.js`
- [Flarum](https://flarum.org) - 愉悦简单的论坛。让在线讨论再次变得有趣的下一代论坛软件。 ([源代码](https://github.com/flarum/flarum)) `MIT` `PHP`
- [Focalboard](https://github.com/mattermost/focalboard) - Focalboard 是一个自托管的  应用。 `MIT` `Docker`
- [Foxel](https://github.com/DrizzleTime/Foxel) - Foxel 是一个自托管的  应用。 `MIT` `Docker`
- [Friendica](https://friendi.ca/) - 社交通讯服务器。 ([源代码](https://github.com/friendica/friendica)) `AGPL-3.0` `PHP`
- [Full Text Rss](https://github.com/timothytylee/full-text-rss) - Full Text Rss 是一个自托管的  应用。 `MIT` `Docker`
- [Gaga](https://github.com/duckchat/gaga) - Gaga 是一个自托管的  应用。 `MIT` `Docker`
- [Gemini Next Chat](https://github.com/u14app/gemini-next-chat) - Gemini Next Chat 是一个自托管的  应用。 `MIT` `Docker`
- [Glimpse](https://github.com/jeremehancock/Glimpse) - Glimpse 是一个自托管的  应用。 `MIT` `Docker`
- [GoToSocial](https://docs.gotosocial.org/en/latest/) - 基于 ActivityPub 协议的联邦社交网络服务器，实现了 Mastodon 客户端 API。 ([源代码](https://codeberg.org/superseriousbusiness/gotosocial)) `AGPL-3.0` `Docker/Go`
- [Hatsu](https://hatsu.cli.rs/) - 为您的静态站点代表与 Fediverse 交互的桥梁。 ([源代码](https://github.com/importantimport/hatsu)) `AGPL-3.0` `Docker/Rust`
- [Heimdallr](https://github.com/AMEST/Heimdallr) - 应用仪表板和起始页。 `MIT` `Docker`
- [Hivechat](https://github.com/HiveNexus/HiveChat) - Hivechat 是一个自托管的  应用。 `MIT` `Docker`
- [Hubzilla](https://hubzilla.org) - 分布式身份、隐私、发布、共享、云存储和通讯/社交平台。 ([源代码](https://framagit.org/hubzilla/core)) `MIT` `PHP`
- [HumHub](https://www.humhub.org/) - 用于私人社交网络的灵活工具包。 ([源代码](https://github.com/humhub/humhub)) `AGPL-3.0` `PHP`
- [Iceshrimp.NET](https://iceshrimp.net) - 基于 ActivityPub 协议通信的联邦式微博客服务器。 ([源代码](https://iceshrimp.dev/iceshrimp/iceshrimp.net)) `EUPL-1.2` `.NET/C#/Docker`
- [Iptv Checker](https://github.com/zhimin-dev/iptv-checker) - IPTV checker 工具 for Docker && CMD, check your playlist is available。 `MIT` `TypeScript`
- [Isso](https://isso-comments.de/) - 用Python和JavaScript编写的轻量级评论服务器。旨在成为Disqus的即插即用替代方案。 ([源代码](https://github.com/isso-comments/isso)) `MIT` `Python/Docker`
- [Kimi Free Api](https://github.com/LLM-Red-Team/kimi-free-api) - 社交网络和论坛社区平台。 `MIT` `Docker`
- [Ktistec](https://github.com/toddsundsted/ktistec) - ActivityPub (https://www.w3.org/TR/activitypub/) 服务器 for individual 用户 and small groups. `GPL-3.0` `Crystal`
- [LanguageTool](https://languagetool.org/) - 适用于20多种语言的校对工具。它能发现许多简单拼写检查器无法检测到的错误。 ([源代码](https://github.com/languagetool-org/languagetool), [客户端](https://languagetool.org/insights/post/product-windows-app/)) `LGPL-2.1` `Java/Docker`
- [Lemmy](https://join-lemmy.org/) - 联邦宇宙的链接聚合器（Reddit 的替代品）。 ([源代码](https://github.com/LemmyNet/lemmy)) `AGPL-3.0` `Docker/Rust`
- [Lobe Chat](https://github.com/lobehub/lobe-chat) - Lobe Chat 是一个自托管的  应用。 `MIT` `Docker`
- [Loomio](https://www.loomio.org/) - 协作决策工具，让每个人都能轻松参与与自己相关的决策。 ([源代码](https://github.com/loomio/loomio)) `AGPL-3.0` `Docker`
- [Mastodon](https://joinmastodon.org/) - 联合式微博服务。 ([源代码](https://github.com/mastodon/mastodon), [客户端](https://github.com/hyperupcall/awesome-mastodon)) `AGPL-3.0` `Ruby`
- [Mattermost Mobile](https://github.com/mattermost/mattermost-mobile) - Mattermost Mobile 是一个自托管的  应用。 `MIT` `Docker`
- [Mimo Proxy](https://github.com/myflavor/mimo-proxy) - Mimo Proxy 是一个自托管的  应用。 `MIT` `Docker`
- [Miniboard](https://github.com/aceberg/miniboard) - Miniboard 是一个自托管的  应用。 `MIT` `Docker`
- [Misago](https://misago-project.org/) - 功能完备的现代论坛应用，快速、可扩展且响应灵敏。 ([源代码](https://github.com/rafalp/Misago)) `GPL-2.0` `Docker`
- [Misskey](https://misskey.io/) - 去中心化的类应用微博服务器/社交网络服务，适用于 Fediverse，使用 ActivityPub 协议，类似于 GNU social 和 Mastodon。 ([源代码](https://github.com/misskey-dev/misskey)) `AGPL-3.0` `Node.js/Docker`
- [Mixpost](https://mixpost.app) - 社交媒体内容排期和发布管理平台。 ([源代码](https://github.com/inovector/mixpost)) `GPL-3.0` `Docker`
- [Moltbot](https://github.com/moltbot/moltbot) - Moltbot 是一个自托管的  应用。 `MIT` `Docker`
- [Moltis](https://github.com/moltis-org/moltis) - Moltis 是一个自托管的  应用。 `MIT` `Docker`
- [Movim](https://movim.eu/) - 现代化的联邦社交网络，基于 XMPP，具有完整的群聊、订阅和微博功能。 ([源代码](https://github.com/movim/movim)) `AGPL-3.0` `PHP/Docker`
- [Muximux](https://github.com/mescon/Muximux) - Muximux 是一个自托管的  应用。 `MIT` `Docker`
- [MyBB](https://mybb.com/) - 免费、可扩展的论坛软件包。 ([源代码](https://github.com/mybb/mybb)) `LGPL-3.0` `PHP`
- [NodeBB](https://nodebb.org/) - 面向现代网络构建的论坛软件。 ([演示](https://try.nodebb.org/), [源代码](https://github.com/NodeBB/NodeBB)) `GPL-3.0` `Node.js/Docker`
- [Oasis](https://github.com/machengim/oasis) - Oasis 是一个自托管的  应用。 `MIT` `Docker`
- [Oriontv](https://github.com/zimplexing/OrionTV) - Oriontv 是一个自托管的  应用。 `MIT` `Docker`
- [OSSN](https://www.opensource-socialnetwork.org/) - 社交网络软件，允许您创建社交网络网站，帮助成员与拥有相似职业或个人兴趣的人建立社交关系。 ([源代码](https://github.com/opensource-socialnetwork/opensource-socialnetwork)) `CAL-1.0` `PHP`
- [pad.ws](https://github.com/coderamp-labs/pad.ws) - pad.ws 是一个自托管的  应用。 `MIT` `Docker`
- [phpBB](https://www.phpbb.com/) - 一款平面论坛公告板软件解决方案，可用于与一群人保持联系，也可以为整个网站提供支持。 ([源代码](https://github.com/phpbb/phpbb)) `GPL-2.0` `PHP`
- [Picgo Plugin Cloudimgs Uploader](https://github.com/qazzxxx/picgo-plugin-cloudimgs-uploader) - Picgo Plugin Cloudimgs Uploader 是一个自托管的  应用。 `MIT` `Docker`
- [PieFed](https://join.piefed.social) - 联邦宇宙的链接聚合器/Reddit 克隆（Reddit 的替代品）。 ([演示](https://piefed.social), [源代码](https://codeberg.org/rimu/pyfedi)) `AGPL-3.0` `Python/Docker`
- [PixelFed](https://pixelfed.social) - 由 ActivityPub 联邦协议驱动的伦理化照片分享平台（Instagram 的替代方案）。 ([源代码](https://github.com/pixelfed/pixelfed)) `AGPL-3.0` `PHP`
- [Pleroma](https://pleroma.social) - 联合式的微博服务器，兼容 Mastodon、GNU social 和 ActivityPub。 ([源代码](https://git.pleroma.social/pleroma/pleroma)) `AGPL-3.0` `Elixir`
- [positive-intentions Chat](https://github.com/positive-intentions/chat) - 即时通讯和社交平台。 `GPL-3.0` `Docker`
- [Priviblur](https://github.com/syeopite/priviblur) - Priviblur 是一个自托管的  应用。 `Apache-2.0` `Docker`
- [Prompt Optimizer](https://github.com/linshenkx/prompt-optimizer) - Prompt Optimizer 是一个自托管的  应用。 `MIT` `Docker`
- [Prompts.chat](https://github.com/f/prompts.chat) - Prompts.chat 是一个自托管的  应用。 `MIT` `Docker`
- [Qm Music](https://github.com/chenqimiao/qm-music) - Qm Music 是一个自托管的  应用。 `MIT` `Docker`
- [qpixel](https://codidact.com/) - 基于问答的社区知识共享软件。 ([源代码](https://github.com/codidact/qpixel)) `AGPL-3.0` `Ruby`
- [Quetre](https://quetre.iket.me) - Quetre 是一个自托管的  应用。 ([源代码](https://github.com/zyachel/quetre)) `Apache-2.0` `Docker`
- [Redlib](https://github.com/redlib-org/redlib) `⚠` - Reddit 的私密替代前端，源自 Libreddit。 `AGPL-3.0` `Rust`
- [remark42](https://remark42.com/) - 轻量且简洁的评论引擎，不追踪用户。可嵌入博客、文章或任何需要读者评论的地方。 ([演示](https://remark42.com/demo/), [源代码](https://github.com/umputun/remark42)) `MIT` `Docker/Go`
- [Revive Adserver](https://www.revive-adserver.com/) - 广告投放系统，前身为 OpenX Adserver 和 phpAdsNew。 ([源代码](https://github.com/revive-adserver/revive-adserver)) `GPL-2.0` `PHP`
- [Rocket.chat.reactnative](https://github.com/RocketChat/Rocket.Chat.ReactNative) - Rocket.chat.reactnative 是一个自托管的  应用。 `MIT` `Docker`
- [Scoold](https://scoold.com) - 一个 JAR 中的 Stack Overflow。一款具备全文搜索、SAML、LDAP 集成和社交登录支持的企业级问答平台。 ([演示](https://live.scoold.com), [源代码](https://github.com/Erudika/scoold)) `Apache-2.0` `Java/Docker/K8S`
- [Self Hosted](https://github.com/revoltchat/self-hosted) - Self Hosted 是一个自托管的  应用。 `MIT` `Docker`
- [Shoebox](https://github.com/slackspace-io/shoebox) - Shoebox 是一个自托管的  应用。 `MIT` `Docker`
- [Simple Machines Forum](https://www.simplemachines.org/) - 免费、专业级的软件包，可让您在几分钟内建立自己的在线社区。 ([源代码](https://github.com/SimpleMachines/SMF)) `BSD-3-Clause` `PHP`
- [Simpledash](https://github.com/securemindorg/SimpleDash) - Simpledash 是一个自托管的  应用。 `MIT` `Docker`
- [Socialhome](https://socialhome.network) - 分布式和去中心化的个人资料构建器和社交网络引擎。 ([演示](https://socialhome.network/), [源代码](https://github.com/jaywink/socialhome)) `AGPL-3.0` `Docker/Python`
- [Spacebar](https://spacebar.chat) - 自托管的 Discord 兼容聊天平台。 ([源代码](https://github.com/spacebarchat/spacebarchat)) `GPL-3.0` `Docker`
- [Splayer](https://github.com/imsyy/SPlayer) - Splayer 是一个自托管的  应用。 `MIT` `Docker`
- [Sqlchat](https://github.com/sqlchat/sqlchat) - Sqlchat 是一个自托管的  应用。 `MIT` `Docker`
- [Storyden](https://www.storyden.org/) - Storyden 是一个自托管的  应用。 ([源代码](https://github.com/Southclaws/storyden)) `GPL-3.0` `Docker`
- [Talkyard](https://www.talkyard.io/) - 创建一个社区，让您的用户提出想法并得到问题的解答。并进行友好的开放式讨论和聊天（类似 Slack/StackOverflow/Discourse/Reddit/Disqus 的混合体）。 ([演示](https://www.talkyard.io/forum/latest), [源代码](https://github.com/debiki/talkyard)) `AGPL-3.0` `Docker/Scala`
- [Touitomamout](https://github.com/louisgrasset/touitomamout) - Touitomamout 是一个自托管的  应用。 `MIT` `Docker`
- [Twikoo](https://twikoo.js.org) - 简洁、安全、免费的静态网站评论系统，支持云函数和自托管部署。 ([源代码](https://github.com/twikoojs/twikoo)) `MIT` `Node.js/Docker`
- [Uniboard](https://github.com/Coooolfan/UniBoard) - Uniboard 是一个自托管的  应用。 `MIT` `Docker`
- [VerneMQ](https://vernemq.com) - 即时通讯和社交平台。 物联网设备和智能家居管理平台。 ([源代码](https://github.com/vernemq/vernemq)) `GPL-3.0` `Docker`
- [Vue Salt Rim](https://github.com/karlomikus/vue-salt-rim) - Vue Salt Rim 是一个自托管的  应用。 `MIT` `Docker`
- [wanderer](https://github.com/open-wanderer/wanderer) - 自托管的户外徒步路线数据库。上传 GPX、规划路线、分享轨迹，支持 ActivityPub 联邦。 ([演示](https://demo.wanderer.to)) `AGPL-3.0` `Docker/Go/Node.js`
- [Web Llm Chat](https://github.com/mlc-ai/web-llm-chat) - Web Llm Chat 是一个自托管的  应用。 `MIT` `Docker`
- [Wechat Article Exporter](https://github.com/wechat-article/wechat-article-exporter) - Wechat Article Exporter 是一个自托管的  应用。 `MIT` `Docker`
- [Wechattweak Macos](https://github.com/Sunnyyoung/WeChatTweak-macOS) - Wechattweak Macos 是一个自托管的  应用。 `MIT` `Docker`
- [Yal](https://github.com/timo-reymann/yal) - Yal 是一个自托管的  应用。 `MIT` `Docker`
- [yarn.social](https://yarn.social) - 自托管、类似Twitter™的分布式微日志平台。无广告、无追踪，您的内容，您的数据。 ([源代码](https://git.mills.io/yarnsocial/yarn)) `MIT` `Go`


### 通信 - 视频会议

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[视频/网络会议](https://en.wikipedia.org/wiki/Web_conferencing)工具和软件。

_相关: [会议管理](#会议管理)_

- [BigBlueButton](https://bigbluebutton.org/) - 支持实时共享音频、视频、幻灯片（带有白板控制）、聊天和屏幕。教师可以通过投票、表情符号和分组房间与远程学生互动。 ([源代码](https://github.com/bigbluebutton/bigbluebutton)) `LGPL-3.0` `Java`
- [Galene](https://galene.org/) - 易于部署且对服务器资源要求适中的视频会议服务器。 ([源代码](https://github.com/jech/galene)) `MIT` `Go`
- [Janus](https://janus.conf.meetecho.com/) - 通用、轻量级、极简的WebRTC服务器。 ([演示](https://janus.conf.meetecho.com/demos/), [源代码](https://github.com/meetecho/janus-gateway)) `GPL-3.0` `C`
- [Jitsi Meet](https://jitsi.org/Projects/JitsiMeet) - 使用 Jitsi Videobridge 提供高质量、可扩展视频会议的 WebRTC 应用程序。 ([演示](https://meet.jit.si), [源代码](https://github.com/jitsi/jitsi-meet)) `Apache-2.0` `Node.js/Docker/deb`
- [Jitsi Video Bridge](https://jitsi.org/Projects/JitsiVideobridge) - 兼容WebRTC的选择性转发单元（SFU），允许多用户视频通信。 ([源代码](https://github.com/jitsi/jitsi-videobridge)) `Apache-2.0` `Java/deb`
- [Lib Jitsi Meet](https://github.com/jitsi/lib-jitsi-meet) - 视频会议和远程协作平台。 `MIT` `Docker`
- [MiroTalk C2C](https://c2c.mirotalk.com) - 实时点对点视频通话和屏幕共享，端到端加密，可嵌入任何网站的简单 iframe 中。 ([源代码](https://github.com/miroslavpejic85/mirotalkc2c)) `AGPL-3.0` `Node.js/Docker`
- [MiroTalk P2P](https://p2p.mirotalk.com) - 简单、安全、快速的实时视频会议，支持高达 4K 和 60fps，兼容所有浏览器和平台。 ([演示](https://p2p.mirotalk.com/newcall), [源代码](https://github.com/miroslavpejic85/mirotalk)) `AGPL-3.0` `Node.js/Docker`
- [MiroTalk SFU](https://sfu.mirotalk.com) - 简单、安全、可扩展的实时视频会议，支持高达 4K，兼容所有浏览器和平台。 ([演示](https://sfu.mirotalk.com/newroom), [源代码](https://github.com/miroslavpejic85/mirotalksfu)) `AGPL-3.0` `Node.js/Docker`
- [Nettu Meet](https://github.com/fmeringdal/nettu-meet) - 视频会议和远程协作平台。 `MIT` `Docker`
- [plugNmeet](https://www.plugnmeet.org/) - 可扩展且高性能的网络会议系统。 ([演示](https://demo.plugnmeet.com/login.html), [源代码](https://github.com/mynaparrot/plugNmeet-server)) `MIT` `Docker/Go`
- [Spacepad](https://spacepad.io) - 视频会议和远程协作平台。 ([源代码](https://github.com/magweter/spacepad)) `GPL-3.0` `Docker`


### 邮件客户端

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[邮件客户端](https://en.wikipedia.org/wiki/Email_client)，又称邮件阅读器或消息用户代理（MUA），是用于访问和管理用户电子邮件的计算机程序。

- [aerc](https://aerc-mail.org/) - 以纯文本和开发者功能为重点的终端邮件客户端。 ([源代码](https://git.sr.ht/~rjarry/aerc)) `MIT` `Go`
- [Claws Mail](http://www.claws-mail.org/) - 基于 GTK+ 的老牌邮件客户端（及新闻阅读器）。 ([源代码](https://git.claws-mail.org/?p=claws.git;a=tree)) `GPL-3.0` `C`
- [ImapSync](http://imapsync.lamiral.info/) - 简单的 IMAP 邮箱迁移工具，可将邮箱复制到其他服务器。 ([源代码](https://github.com/imapsync/imapsync)) `NLPL` `Perl`
- [Mutt](http://www.mutt.org/) - 小巧但功能强大的文本邮件客户端。 ([源代码](https://gitlab.com/muttmua/mutt)) `GPL-2.0` `C`
- [Sylpheed](https://sylpheed.sraoss.jp/en/) - Claws Mail 的前身，仍在开发的轻量级邮件客户端。 ([源代码](https://github.com/sylpheed-mail/sylpheed)) `GPL-2.0` `C`
- [Thunderbird](https://www.thunderbird.net/) - 免费、易于设置和自定义的邮件应用。 ([源代码](https://hg.mozilla.org/comm-central/file)) `MPL-2.0` `C/C++`


### 部署自动化

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

支持服务器部署的工具和脚本。

- [Capistrano](https://capistranorb.com/) - 通过 SSH（基于 rake）同时、顺序或滚动方式将应用部署到任意数量的机器。 ([源代码](https://github.com/capistrano/capistrano)) `MIT` `Ruby`
- [CloudSlang](https://www.cloudslang.io/) - 基于流程的编排工具，用于管理已部署应用，支持 Docker。 ([源代码](https://github.com/CloudSlang/score)) `Apache-2.0` `Java`
- [CloudStack](https://cloudstack.apache.org/) - 用于创建、管理和部署基础设施云服务的云计算软件。 ([源代码](https://github.com/apache/cloudstack)) `Apache-2.0` `Java/Python`
- [Cobbler](https://cobbler.github.io/) - Linux 安装服务器，可快速搭建网络安装环境。 ([源代码](https://github.com/cobbler/cobbler)) `GPL-2.0` `Python`
- [Dockge](https://dockge.kuma.pet) - 精美、易用的 Docker Compose 堆栈管理面板，支持创建、编辑、部署和监控 compose 文件。 ([源代码](https://github.com/louislam/dockge)) `MIT` `TypeScript/Docker`
- [Fabric](https://www.fabfile.org/) - 用于简化通过 SSH 部署应用或系统管理任务的 Python 库和 CLI 工具。 ([源代码](https://github.com/fabric/fabric)) `BSD-2-Clause` `Python`
- [FaynoSync](https://faynosync.com) - 自托管动态更新服务器，支持统计功能和多种更新器，提供灵活的应用更新与数据洞察功能。 ([源代码](https://github.com/ku9nov/faynoSync)) `Apache-2.0` `Docker/Go`
- [Genesis](https://github.com/genesis-community/genesis) - 多环境 BOSH 部署的模板框架。 `MIT` `Perl`
- [munki](https://www.munki.org/munki/) - 基于 Web 服务器的软件包及元数据仓库，便于 macOS 管理员管理软件安装。 ([源代码](https://github.com/munki/munki)) `Apache-2.0` `Python`
- [Nametag](https://github.com/mattogodoy/nametag) - 域名管理和 DNS 记录工具。 `GPL-3.0` `Docker`
- [Overcast](https://andrewchilds.github.io/overcast/) - 跨云服务商部署虚拟机，并通过 SSH 并行运行命令和脚本。 ([源代码](https://github.com/andrewchilds/overcast)) `MIT` `Node.js`
- [Relaticle](https://relaticle.com) - 带 MCP 服务器、需人工确认更改的 AI 助手、REST API、自定义字段和看板的 CRM。 ([源代码](https://github.com/relaticle/relaticle)) `AGPL-3.0` `PHP/Docker`
- [Semaphore](https://semaphoreui.com) - Ansible、Terraform 和 Shell 脚本的现代化 Web UI。支持运行任务、环境管理和访问控制。 ([源代码](https://github.com/semaphoreui/semaphore)) `MIT` `Go/Docker`


### 配置管理

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[配置管理（CM）](https://en.wikipedia.org/wiki/Configuration_management) 是一种系统工程流程，用于在产品整个生命周期内建立和维护其性能、功能和物理属性与其需求、设计和操作信息的一致性。

- [Ansible](https://www.ansible.com/) - 提供配置管理、应用部署等功能的自动化工具。 ([源代码](https://github.com/ansible/ansible)) `GPL-3.0` `Python`
- [CFEngine](https://cfengine.com/) - 用于大规模计算机系统自动配置和维护的配置管理系统。 ([源代码](https://github.com/cfengine/core)) `GPL-3.0` `C`
- [CINC](https://cinc.sh/) - Chef 的免费发行版，一款配置管理工具，使用纯 Ruby 领域特定语言（DSL）来编写系统配置"食谱"（recipes）。 ([源代码](https://gitlab.com/cinc-project/upstream/chef)) `Apache-2.0` `Ruby`
- [cloud-init](https://cloud-init.io/) - 自动化配置虚拟机、云实例或网络中机器的初始化工具。 ([源代码](https://github.com/canonical/cloud-init)) `GPL-3.0/Apache-2.0` `Python`
- [CUPS](https://www.cups.org/) - CUPS（Common Unix Print System）使用Internet Printing Protocol（IPP）支持打印到本地和网络打印机。 ([源代码](https://github.com/OpenPrinting/cups)) `GPL-2.0` `C`
- [CyberChef](https://github.com/gchq/CyberChef) - 在Web浏览器中执行各种操作，如AES、DES和Blowfish加密和解密，创建十六进制转储，计算哈希等等。 ([演示](https://gchq.github.io/CyberChef)) `Apache-2.0` `JavaScript`
- [OpenVox](https://voxpupuli.org/openvox/) - Puppet 最后一个开源版本的社区分支，一款软件配置管理工具，内置专属的声明式语言用于描述系统配置。 ([源代码](https://github.com/OpenVoxProject/openvox)) `Apache-2.0` `Ruby/C`
- [Rudder](https://www.rudder.io/) - 基于 CFEngine 的可扩展动态配置管理系统，支持补丁、安全与合规。 ([源代码](https://github.com/Normation/rudder)) `GPL-3.0` `Scala`
- [Salt](https://docs.saltproject.io/) - 事件驱动的 IT 自动化、远程任务执行和配置管理软件。 ([源代码](https://github.com/saltstack/salt)) `Apache-2.0` `Python`


### 配置管理数据库

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

配置管理数据库（CMDB）软件。

- [Collins](https://tumblr.github.io/collins/) - Tumblr 的基础设施事实与知识源。 ([源代码](https://github.com/tumblr/collins)) `Apache-2.0` `Docker/Scala`
- [iTop](https://www.combodo.com/itop) - 完整的 ITIL Web 服务管理工具。 ([源代码](https://sourceforge.net/projects/itop/files/)) `AGPL-3.0` `PHP`
- [netbox](https://netbox.dev/) - IP 地址管理（IPAM）和数据中心基础设施管理（DCIM）工具。 ([演示](https://demo.netbox.dev/), [源代码](https://github.com/netbox-community/netbox)) `Apache-2.0` `Python`


### 静态网站生成器

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

[静态网站生成器](https://en.wikipedia.org/wiki/Web_template_system#Static_site_generators)根据原始数据、纯文本文件和一组模板生成完整的静态 HTML 网站。

**请访问 [staticsitegenerators.bevry.me](https://staticsitegenerators.bevry.me), [staticgen.com](https://www.staticgen.com)**

_相关: [博客平台](#博客平台), [相册](#相册), [内容管理系统（CMS）](#内容管理系统（cms）)_



### 预约与日程管理

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

活动调度、预订和会议管理软件。

_相关: [投票和活动](#投票和活动), [协同办公](#协同办公)_

- [Alf.io](https://alf.io/) - 门票预订系统。 ([演示](https://demo.alf.io/authentication), [源代码](https://github.com/alfio-event/alf.io)) `GPL-3.0` `Java`
- [Cal.diy](https://cal.diy/) - 在线预约调度系统。 ([源代码](https://github.com/calcom/cal.diy)) `MIT` `Node.js`
- [Chobble Tickets](https://tickets.chobble.com) - 带二维码签到和加密参与者记录的活动票务系统。完整产品采用 AGPL-3.0，无开源核心限制、无品牌要求，可作为边缘脚本运行而无需常驻服务器（Eventbrite 的替代品）。 ([演示](https://tickets.crumpsallfolkclub.co.uk), [源代码](https://github.com/chobbledotcom/tickets)) `AGPL-3.0` `Deno/Docker`
- [Easy!Appointments](https://easyappointments.org/) - 允许您的客户通过网络与您预约。 ([演示](https://demo.easyappointments.org/), [源代码](https://github.com/alextselegidis/easyappointments)) `GPL-3.0` `PHP`
- [Hi.Events](https://hi.events) - 用于会议、音乐会等活动管理和票务的平台。提供可自定义的活动页面和可嵌入的票务小部件。 ([演示](https://demo.hi.events/event/1/dog-conf-2030), [源代码](https://github.com/HiEventsDev/hi.events)) `AGPL-3.0` `Docker`
- [LibreBooking](https://librebooking.readthedocs.io/) - 资源调度解决方案，为组织提供灵活、移动友好且可扩展的资源预订管理界面。 ([演示](https://librebooking-demo.fly.dev/), [源代码](https://github.com/LibreBooking/librebooking)) `GPL-3.0` `PHP/Docker`
- [QloApps](https://qloapps.com/) - 可定制且直观的基于 Web 的酒店预订系统和预订引擎。 ([演示](https://demo.qloapps.com/), [源代码](https://github.com/Qloapps/QloApps)) `OSL-3.0` `PHP/Node.js`
- [Rallly](https://rallly.co) - 创建投票以选择日期和时间（Doodle的替代品）。 ([演示](https://app.rallly.co), [源代码](https://github.com/lukevella/rallly)) `AGPL-3.0` `Node.js/Docker`
- [Seatsurfing](https://seatsurfing.app/) - 基于 Web 的应用程序，用于预订办公室的座位、桌子和房间。 ([源代码](https://github.com/seatsurfing/seatsurfing)) `GPL-3.0` `Docker`


### 食谱管理

**[`^        返回顶部        ^`](#Awesome-Selfhosted)**

用于管理[食谱](https://en.wikipedia.org/wiki/Recipe)的软件和工具。

- [Bar Assistant](https://barassistant.app/) - 管理您的家庭酒吧，添加原料、搜索鸡尾酒并创建自定义鸡尾酒配方。 ([演示](https://demo.barassistant.app/), [源代码](https://github.com/karlomikus/bar-assistant)) `MIT` `PHP/Docker`
- [Cook](https://github.com/YunYouJun/cook) - 食谱管理和餐食规划工具。 `MIT` `Docker`
- [CookCLI](https://cooklang.org) - 用于使用 Cooklang 食谱自动化膳食计划和购物的命令行工具，可编写 UNIX 工作流脚本，包括网络服务器。 ([源代码](https://github.com/cooklang/CookCLI)) `MIT` `Rust`
- [Fork Recipes](https://mikebgrep.github.io/forkapi/latest/clients/) - 用简单的方式管理你的美食菜谱。 ([源代码](https://github.com/mikebgrep/fork.recipes)) `BSD-3-Clause` `Docker`
- [KitchenOwl](https://kitchenowl.org/) - 家庭食谱管理和餐食规划工具。 ([源代码](https://github.com/TomBursch/kitchenowl)) `GPL-3.0` `Docker`
- [ManageMeals](https://managemeals.com/) - 管理食谱，通过URL导入食谱并整理它们，没有广告或不必要的文字。 ([源代码](https://github.com/managemeals/manage-meals-web)) `GPL-3.0` `Docker`
- [Mealie](https://nightly.mealie.io/) - 受Material Design启发的食谱管理器，具有分类和标签管理、购物清单、餐饮计划和站点定制功能。Mealie专注于简单的用户交互，以确保整个家庭都能使用该应用程序。 ([演示](https://demo.mealie.io), [源代码](https://github.com/mealie-recipes/mealie)) `MIT` `Python`
- [Moocup](https://github.com/jellydeck/moocup) - 食谱管理和餐食规划工具。 `GPL-3.0` `Docker`
- [RecipeSage](https://github.com/julianpoy/recipesage) - 一个食谱保存器、餐饮计划组织者和购物清单管理器，可以直接从任何URL导入食谱。 ([演示](https://recipesage.com)) `AGPL-3.0` `Node.js`
- [Recipya](https://recipes.musicavis.ca) - 干净、简洁且强大的菜谱管理器，全家都能乐在其中。 ([演示](https://recipes.musicavis.ca/guide/login), [源代码](https://github.com/reaper47/recipya)) `GPL-3.0` `Docker/Go`
- [Tamari](https://tamariapp.com) - 食谱管理网络应用，内置食谱集合。按收藏和类别组织，创建购物清单并规划膳食。 ([演示](https://app.tamariapp.com), [源代码](https://github.com/alexbates/Tamari)) `GPL-3.0` `Docker/Python`
- [Vanilla Cookbook](https://vanilla-cookbook.readthedocs.io/en/) - 以极简体验为目标、底层设计复杂的食谱管理器。 ([源代码](https://github.com/jt196/vanilla-cookbook)) `GPL-3.0` `Docker/Node.js`
- [What To Cook?](https://github.com/kassner/whattocook) - 根据您家中现有的食材，获取今天要烹饪的食谱。 `AGPL-3.0` `Docker`


--------------------

## List of Licenses

**[`^        back to top        ^`](#Awesome-Selfhosted)**

- `0BSD` - [BSD Zero-Clause Licence](https://spdx.org/licenses/0BSD.html)
- `AAL` - [Attribution Assurance License](https://spdx.org/licenses/AAL.html)
- `AGPL-3.0` - [GNU Affero General Public License 3.0](https://spdx.org/licenses/AGPL-3.0.html)
- `Apache-2.0` - [Apache, Version 2.0](https://spdx.org/licenses/Apache-2.0.html)
- `APSL-2.0` - [Apple Public Source License, Version 2.0](https://spdx.org/licenses/APSL-2.0.html)
- `Artistic-2.0` - [Artistic License Version 2.0](https://spdx.org/licenses/Artistic-2.0.html)
- `Beerware` - [Beerware License](https://spdx.org/licenses/Beerware.html)
- `BSD-2-Clause` - [BSD 2-clause "Simplified"](https://spdx.org/licenses/BSD-2-Clause.html)
- `BSD-2-Clause-FreeBSD` - [BSD 2-Clause FreeBSD License](https://spdx.org/licenses/BSD-2-Clause-FreeBSD.html)
- `BSD-3-Clause` - [BSD 3-Clause "New" or "Revised"](https://spdx.org/licenses/BSD-3-Clause.html)
- `BSD-3-Clause-Attribution` - [BSD with attribution](https://spdx.org/licenses/BSD-3-Clause-Attribution.html)
- `BSD-4-Clause` - [BSD 4-clause "Original"](https://spdx.org/licenses/BSD-4-Clause.html)
- `CAL-1.0` - [Cryptographic Autonomy License 1.0](https://spdx.org/licenses/CAL-1.0.html)
- `CC-BY-SA-3.0` - [Creative Commons Attribution-ShareAlike 3.0 License](https://spdx.org/licenses/CC-BY-SA-3.0.html)
- `CC-BY-SA-4.0` - [Creative Commons Attribution-ShareAlike 4.0 License](https://spdx.org/licenses/CC-BY-SA-4.0.html)
- `CC0-1.0` - [Public Domain/Creative Common Zero 1.0](https://spdx.org/licenses/CC0-1.0.html)
- `CDDL-1.0` - [Common Development and Distribution License](https://spdx.org/licenses/CDDL-1.0.html)
- `CECILL-B` - [CEA CNRS INRIA Logiciel Libre](https://spdx.org/licenses/CECILL-B.html)
- `CPAL-1.0` - [Common Public Attribution License Version 1.0](https://spdx.org/licenses/CPAL-1.0.html)
- `ECL-2.0` - [Educational Community License, Version 2.0](https://spdx.org/licenses/ECL-2.0.html)
- `EPL-1.0` - [Eclipse Public License, Version 1.0](https://spdx.org/licenses/EPL-1.0.html)
- `EPL-2.0` - [Eclipse Public License, Version 2.0](https://spdx.org/licenses/EPL-2.0.html)
- `EUPL-1.2` - [European Union Public License 1.2](https://spdx.org/licenses/EUPL-1.2.html)
- `GPL-1.0` - [GNU General Public License 1.0](https://spdx.org/licenses/GPL-1.0.html)
- `GPL-2.0` - [GNU General Public License 2.0](https://spdx.org/licenses/GPL-2.0.html)
- `GPL-3.0` - [GNU General Public License 3.0](https://spdx.org/licenses/GPL-3.0.html)
- `IPL-1.0` - [IBM Public License](https://spdx.org/licenses/IPL-1.0.html)
- `ISC` - [Internet Systems Consortium License](https://spdx.org/licenses/ISC.html)
- `LGPL-2.1` - [Lesser General Public License 2.1](https://spdx.org/licenses/LGPL-2.1.html)
- `LGPL-3.0` - [Lesser General Public License 3.0](https://spdx.org/licenses/LGPL-3.0.html)
- `MIT` - [MIT License](https://spdx.org/licenses/MIT.html)
- `MPL-1.1` - [Mozilla Public License Version 1.1](https://spdx.org/licenses/MPL-1.1.html)
- `MPL-2.0` - [Mozilla Public License](https://spdx.org/licenses/MPL-2.0.html)
- `OSL-3.0` - [Open Software License 3.0](https://spdx.org/licenses/OSL-3.0.html)
- `Sendmail` - [Sendmail License](https://spdx.org/licenses/Sendmail.html)
- `Ruby` - [Ruby License](https://spdx.org/licenses/Ruby.html)
- `Unlicense` - [The Unlicense](https://spdx.org/licenses/Unlicense.html)
- `WTFPL` - [Do What the Fuck You Want to Public License](https://spdx.org/licenses/WTFPL.html)
- `Zlib` - [Zlib/libpng License](https://spdx.org/licenses/Zlib.html)
- `ZPL-2.0` - [Zope Public License 2.0](https://spdx.org/licenses/ZPL-2.0.html)
- `NLPL` - [No Limit Public License](https://spdx.org/licenses/NLPL.html)
- `GFDL-1.2` - [GNU Free Documentation License 1.2](https://spdx.org/licenses/GFDL-1.2.html)
- `LGPL-2.0` - [GNU Lesser General Public License v2](https://spdx.org/licenses/LGPL-2.0.html)
- `PL-1.0` - [Q Public License 1.0](https://spdx.org/licenses/QPL-1.0.html)
- `OLDAP-2.8` - [Open LDAP Public License v2.8](https://spdx.org/licenses/OLDAP-2.8.html)
- `QPL-1.0` - [Q Public License 1.0](https://spdx.org/licenses/QPL-1.0.html)
- `Vim` - [Vim License](https://spdx.org/licenses/Vim.html)
- `PostgreSQL` - [PostgreSQL License](https://spdx.org/licenses/PostgreSQL.html)


--------------------

## 反特性

- `⚠` - 依赖于用户无法控制的专有服务

--------------------

## 外部链接

**[`^        返回顶部        ^`](#id1)**


- 发现/过滤 awesome-selfhosted 应用的替代前端/门户：[awweso.me](https://awweso.me/), [awesome-web.theravenhub](https://awesome-web.theravenhub.com/browse.html), [awesomehub.web.app](https://awesomehub.js.org/list/selfhosted)
- [Awesome Sysadmin](https://github.com/awesome-foss/awesome-sysadmin) - 精心策划的开源系统管理员资源清单。
- 以隐私和去中心化形式为目的的软件列表：[PRISM Break](https://prism-break.org/en/), [privacytools.io](https://www.privacytools.io/), [Alternative Internet](https://redecentralize.github.io/alternative-internet/), [Libre Projects](https://libreprojects.net/), [Easy Indie App](https://easyindie.app)
- 其他 Awesome 清单：[Awesome Big Data](https://github.com/0xnr/awesome-bigdata), [Awesome Public Datasets](https://github.com/awesomedata/awesome-public-datasets)
- 动态域名服务：[Afraid.org](https://freedns.afraid.org/domain/registry/), [Pagekite](https://pagekite.net/)
- 社区/论坛：[lemmy.world 上的 /c/selfhosted](https://lemmy.world/c/selfhosted), [lemmy.ml 上的 /c/selfhost](https://lemmy.ml/c/selfhost), [Reddit 上的 /r/selfhosted](https://old.reddit.com/r/selfhosted/), [/r/selfhosted Matrix 频道](https://matrix.to/#/#selfhosted:selfhosted.chat), [Reddit 上的 /r/homelab](https://old.reddit.com/r/homelab/), [IndieWeb](https://indieweb.org/)
- [theme.park](https://theme-park.dev/) - 50 个自托管应用的主题/皮肤集合！（[源代码](https://github.com/GilbN/theme.park/)） `MIT` `CSS`


--------------------

## 贡献

贡献指南可在[此处](https://github.com/zituoguan/zituoguan-data/blob/master/CONTRIBUTING.md)找到。

## 许可证

此清单采用 [Creative Commons Attribution-ShareAlike 3.0 Unported](https://github.com/awesome-selfhosted/awesome-selfhosted/blob/master/LICENSE) 许可。许可条款摘要可在[此处](https://creativecommons.org/licenses/by-sa/3.0/)查看。
作者列表可在 [AUTHORS](https://github.com/zituoguan/zituoguan-data/blob/master/AUTHORS) 文件中找到。
