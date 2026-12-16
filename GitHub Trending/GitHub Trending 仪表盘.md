---
tags:
  - github-trending
  - moc
---

# GitHub Trending 仪表盘

> GitHub 每日热门项目的分类管理中心（MOC）。
> 原则：**每个仓库只建一页**，重复上榜只更新原页；每日榜单是快照，项目页是档案。

## 目录结构

```
GitHub Trending/
├── GitHub Trending 仪表盘.md   ← 本页：总入口
├── 项目/                       ← 每个仓库一页（唯一，去重关键）
├── 榜单/                       ← 每日榜单快照 YYYY-MM-DD.md
├── 模板/                       ← 项目模板 + 榜单模板
└── 项目.base                   ← 数据库视图（需 Obsidian 1.9+）
```

## 每日更新流程

> [!check] 三步走（约 5 分钟）
> 1. **抓榜**：打开 [github.com/trending](https://github.com/trending)，用模板「榜单模板」新建 `榜单/YYYY-MM-DD`
> 2. **建新**：榜单里的新仓库 → 用模板「项目模板」在 `项目/` 建页（文件名 = 仓库名，撞名时用 `owner-仓库名`）
> 3. **更新旧**：已存在的项目页 → 更新 `stars / stars_today / last_seen`，`days_on_trending` +1，「上榜记录」追加一行；不建新页

> [!example] 判断重复
> 搜索 `path:"GitHub Trending/项目"` 或在 `项目/` 下看文件名（= 仓库名）。唯一键是 frontmatter 的 `repo`（owner/repo 全名）。

## 最近榜单

- [[GitHub Trending/榜单/2026-12-16|2026-12-16]]（11 个项目）
- [[GitHub Trending/榜单/2026-12-15|2026-12-15]]（13 个项目）
- [[GitHub Trending/榜单/2026-12-14|2026-12-14]]（12 个项目）

## 按分类浏览

### AI 工程

- [[GitHub Trending/项目/hindsight|hindsight]] — 会学习的 Agent 记忆系统（Agent Memory That Learns…（69,932⭐）
- [[GitHub Trending/项目/context-mode|context-mode]] — 本地插件：把工具输出挡在编码 Agent 的上下文窗口之外（沙箱 + SQLit…（41,188⭐）
- [[GitHub Trending/项目/hermes-agent|hermes-agent]] — Nous Research 的『与你一起成长的 Agent』框架。…（273,028⭐）
- [[GitHub Trending/项目/sf-skills|sf-skills]] — Salesforce 官方精选的 Agent Skills 集合，为 Agent…（1,411⭐）
- [[GitHub Trending/项目/ponytail|ponytail]] — 让 AI 编码助手像最懒的资深开发者一样写最少代码…（212,002⭐）
- [[GitHub Trending/项目/PraisonAI|PraisonAI]] — 可完全离线运行的私有 AI Agent 框架…（10,293⭐）
- [[GitHub Trending/项目/skills|skills]] — OpenAI 官方 Codex Agent Skills 目录…（29,852⭐）
- [[GitHub Trending/项目/free-claude-code|free-claude-code]] — 免费使用 Claude Code、Codex、OpenCode 等 10 余种 Agent 的多模型工具…（80,010⭐）
- [[GitHub Trending/项目/openai-cookbook|openai-cookbook]] — OpenAI API 示例与指南…（78,118⭐）
- [[GitHub Trending/项目/superpowers|superpowers]] — 面向编码 Agent 的开发方法论：可组合 skills 驱动「先对齐规格再写…（338,516⭐）
- [[GitHub Trending/项目/mattpocock-skills|mattpocock-skills]] — 工程师向 Agent Skills 合集：小而可组合、模型无关…（348,295⭐）
- [[GitHub Trending/项目/plugins|plugins]] — OpenAI 官方 Codex 插件示例合集…（9,207⭐）

### 本地推理

- [[GitHub Trending/项目/magnitude|magnitude]] — 开源推理引擎，把模型分散到 GPU、内存和 SSD 上运行，让普通 Mac/PC…（16,878⭐）
- [[GitHub Trending/项目/locally-uncensored|locally-uncensored]] — 桌面端一体化本地 AI 工作室：聊天、图像/视频生成、编码 Agent 三合一，…（7,668⭐）
- [[GitHub Trending/项目/llmfit|llmfit]] — 一条命令查清硬件能跑哪些模型…（40,750⭐）

### AI 应用

- [[GitHub Trending/项目/ai-money-maker-handbook|ai-money-maker-handbook]] — AI 副业赚钱项目合集指南，教你用 AI 做副业赚取额外收益。…（11,488⭐）
- [[GitHub Trending/项目/LangBot|LangBot]] — 让 AI 在聊天里干活：Workflow、Agent、知识库编排、插件系统，接入…（22,311⭐）
- [[GitHub Trending/项目/worldmonitor|worldmonitor]] — 开源实时全球情报仪表盘 + REST API + MCP 服务器：地缘政治、冲突…（94,186⭐）
- [[GitHub Trending/项目/minimax-code|minimax-code]] — MiniMax Code：在成本与注意力约束下交付智能。…（3,126⭐）
- [[GitHub Trending/项目/hyperframes|hyperframes]] — 开源 AI 视频编辑器：HTML 写脚本、渲染 MP4，可用 Claude Code / Codex 或免费 Studio 应用重剪任意视频。…（106,755⭐）

### 开发框架

- [[GitHub Trending/项目/gpui|gpui]] — Zed 团队开源的 GPU 加速 Rust UI 框架，结合立即模式与保留模式。…（4,869⭐）

### 基础设施

- [[GitHub Trending/项目/elasticsearch|elasticsearch]] — 免费开源、分布式的 RESTful 搜索引擎。…（79,467⭐）
- [[GitHub Trending/项目/libredesk|libredesk]] — 单二进制自托管客服台，Intercom / Zendesk / Chatwoot 轻量替代…（4,963⭐）
- [[GitHub Trending/项目/qBittorrent|qBittorrent]] — 开源 BitTorrent 客户端…（42,597⭐）

### 安全

- [[GitHub Trending/项目/security-audit-skill|security-audit-skill]] — Cloudflare 多阶段安全审计 Agent Skill，产出可独立验证的机器可读发现…（87,049⭐）
- [[GitHub Trending/项目/shannon|shannon]] — AI 渗透测试员：读源码找攻击路径并跑真实漏洞利用…（54,061⭐）
- [[GitHub Trending/项目/blackbird|blackbird]] — OSINT：按用户名或邮箱反查社交账号…（10,881⭐）
- [[GitHub Trending/项目/Decepticon|Decepticon]] — 自主红队 Agent：LLM 规划攻击链并执行真实漏洞利用…（16,072⭐）

### 基础模型

- [[GitHub Trending/项目/Kronos|Kronos]] — 面向『金融市场的语言』的基座模型…（49,453⭐）

### 内容聚合

- [[GitHub Trending/项目/Hentai-Park|Hentai-Park]] — 跨平台成人内容聚合客户端…（17,301⭐）

### 游戏

- [[GitHub Trending/项目/horizon|horizon]] — 用 Rust 重写的 Minecraft 26.3。…（14,002⭐）

### 工具

- [[GitHub Trending/项目/scrcpy|scrcpy]] — 在电脑上显示并控制 Android 设备。…（157,790⭐）
- [[GitHub Trending/项目/rusty-teams|rusty-teams]] — Rust + GPUI 写的原生 Microsoft Teams 客户端…（1,876⭐）

## 数据视图

- [[GitHub Trending/项目.base|🗃️ 项目数据库（Bases）]] — 按 star / 分类 / 上榜天数浏览

已装 Dataview 插件的话，也可用：

```dataview
TABLE category AS 分类, language AS 语言, stars AS "总⭐", stars_today AS "今日⭐", days_on_trending AS 上榜天数
FROM "GitHub Trending/项目"
SORT stars_today DESC
```
