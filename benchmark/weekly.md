# 哆啦A梦（MacTool）周度开源对标简报

> 落点说明：本文件是云端定时任务每周扫描公开开源对标项目的原始简报；Mac 本地《产品对标台账》想法池定期从这里并入值得借鉴的点。所有借鉴点均标【待确认】，不自动开工。
> 口径：事实（仓库名 / 链接 / stars / 更新时间 / 官方描述）来自 GitHub 连接器；借鉴点为模型判断，未逐一回官网 / README 交叉验证，属线索级。

## 2026-12-23（v0.1 基线）

扫描范围：本地优先 AI 桌面工作台 / 多 Agent 聚合 / 本地记忆 MCP / 文档素材 workspace；按最近更新与 stars 过滤，未做 Trending 榜单交叉核对。

### 值得跟踪

| 项目 | 链接 | Stars | 事实（定位 / 近期状态） | 可借鉴点（判断，【待确认】） |
|---|---|---|---|---|
| NanmiCoder/cc-haha | https://github.com/NanmiCoder/cc-haha | 15.9k | TypeScript/Electron 本地优先多 Agent 桌面工作台；多 Agent、Git Worktree、diff、技能市场、多模型、Computer Use、桌面宠物、微信/飞书/钉钉/H5 远程访问。近 7 天提交集中在：会话转录末轮丢失修复、孤儿 sidecar 进程与端口占用清理、移动端同步已删会话、活动流分段等待态去重 | 远程/移动端会话同步、sidecar 进程与端口治理（对照 MacTool 进程与端口治理）、活动流分段呈现；编码 Agent 定位不照搬 |
| openbot-hub/openbot | https://github.com/openbot-hub/openbot | 18.9k | 本地优先桌面，在一个 workspace 内聚合 Codex、Claude Code、Gemini、Grok 多个 Agent，Electron/SolidJS | 多 Agent 聚合入口形态；观察其任务交接与队列设计 |
| avibe-bot/avibe | https://github.com/avibe-bot/avibe | 662 | 本地优先 Agent OS：Mac/Windows 桌面 + iPhone App + Linux CLI，内置长期记忆，可并排跑 Claude Code / Codex / OpenCode | 多端形态（对照移动回执 C8）、长期记忆落地（对照本地记忆 C5）；体量小，先观察 |
| liliu-z/stashbase | https://github.com/liliu-z/stashbase | 1.56k | 本地桌面 workspace，让 Agent 检索本地 PDF / Office 文档 / Markdown，Electron/MCP/OCR | 本地文档与素材检索（对照 OfficeCenter 与创作者素材箱） |
| aoci-spec/aoci-code | https://github.com/aoci-spec/aoci-code | 3.4k | Go MCP server + CLI，Git 版本化的代码库 / 模式知识地图，供 Agent 长期上下文与记忆 | 本地知识索引 + 版本化记忆（对照 C5/C7）；代码域为主，不直接套用到个人文档 |
| vastsa/PI-Desktop | https://github.com/vastsa/PI-Desktop | 8.7k | Electron + Rust 宿主核心 + 可安装插件的本地 coding agent 桌面 | 插件 / 技能安装机制（对照 C7）；观察宿主进程隔离方式 |
| shaneholloman/mcp-knowledge-graph | https://github.com/shaneholloman/mcp-knowledge-graph | 887 | 本地知识图谱 MCP，Claude 持久记忆（本地开发向 fork） | 知识图谱 vs Markdown+JSON 检索的取舍，待 C5 评估 |
| ai4s-research/open-science | https://github.com/ai4s-research/open-science | 2.16k | Tauri + MCP + agent skills 的本地优先研究工作台，跨 macOS/Windows/Linux | Tauri 技术栈与 skills 组织方式；研究域，不照搬 |

### 本周观察（判断）
- 方向高度集中在「本地优先桌面 + 多 Agent 聚合 + MCP 接入 + 移动端远程」，与台账 C1/C6/C7/C8 判断一致；纯云端订阅套件不是个人单机工具的对标重点。
- 近期活跃提交多为稳定性修复（会话不丢、端口/进程不冲突、移动端同步一致性），说明桌面 Agent 的工程复杂度主要在进程生命周期与状态一致性，而非新功能堆叠。

### 待核实
- 上述项目的最新 release / 版本号、团队与商业化情况未在本轮逐一核对；下轮补充。
- 检索关键词覆盖不足（启动器方向本轮 GitHub 搜索返回空），下轮调整 query 语法。
