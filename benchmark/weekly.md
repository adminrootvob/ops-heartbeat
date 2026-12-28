# 哆啦A梦（MacTool）周度开源对标简报

> 落点说明：本文件是云端定时任务每周扫描公开开源对标项目的原始简报；Mac 本地《产品对标台账》想法池定期从这里并入值得借鉴的点。所有借鉴点均标【待确认】，不自动开工。
> 口径：事实（仓库名 / 链接 / stars / 更新时间 / 官方描述）来自 GitHub 连接器；借鉴点为模型判断，未逐一回官网 / README 交叉验证，属线索级。

## 2026-12-28（周扫描）

扫描窗口：2026-12-21 至 2026-12-28（近 7 天，Asia/Shanghai）；方向：本地优先 AI 桌面工作台 / 多 Agent 聚合 / 启动器与效率入口 / 本地记忆 MCP / 本地文档素材 workspace。按 stars 与最近更新过滤，未做 Trending 榜单交叉核对。

### 值得跟踪

| 项目 | 链接 | Stars | 事实（定位 / 近期状态） | 可借鉴点（判断，【待确认】） |
|---|---|---|---|---|
| LodyAI/Lody | https://github.com/LodyAI/Lody | 2.2k | TypeScript 本地优先多 Agent 桌面 + 移动客户端；并行 Git worktree、本地优先同步、团队会话共享、E2EE。近 7 天提交：iOS 主屏小组件（会话进度 / token / 限额）、E2EE 配对与密钥轮换修复、桌面桥接 RPC 减负 / ACK 帧 / BUSY 退避重试、连接器卡片按客户端语言本地化 | 移动端小组件回执、E2EE 多设备配对与密钥轮换、桌面-桥接 RPC 背压与重试治理；编码 Agent 定位不照搬 |
| fastrepl/anarlog | https://github.com/fastrepl/anarlog | 14.9k | Rust/GPUI 本地优先 AI 笔记，本地 SQLite、BYOK、MCP、Whisper，无 Bot；定位会议记录。近 7 天：桌面文件夹菜单无障碍、Windows 会议自动停止计时、建议编辑先认领再保存防冲突、数据驻留文档更新 | 本地 SQLite + BYOK 隐私优先笔记结构；编辑决策先认领再保存的防冲突交互 |
| kenn-io/agentsview | https://github.com/kenn-io/agentsview | 6.8k | Go 本地优先会话检索 / 分析 / 洞察 / token 用量统计，支持 Claude Code、Codex 等 50+ Agent。近 7 天：会话转录指令折叠、会话按请求自动命名、归档剔除本地设置与 shell 快照、Postgres 迁移清理 | 历史会话检索 + 用量台账分析；归档只留会话、剔除本地配置与环境快照 |
| coulsontl/ai-toolbox | https://github.com/coulsontl/ai-toolbox | 1.8k | Rust 跨平台多 Agent 管理器 + 本地代理网关，支持 Magpie 插件；12-27 发布 v1.2.8。近 7 天：插件 Turnstile 改为被动触发并持久化 cf_clearance（24h TTL）、多账号插件额度汇总、弹窗层级修复 | 本地代理网关 + 插件 / 技能体系；多账号额度汇总视图 |
| KettuAI/Kettu | https://github.com/KettuAI/Kettu | 2.9k | TypeScript 桌面端，40+ 编码 Agent 同窗并排，macOS/Windows/Linux，ACP/MCP；12-28 发布 v0.1.112。近期版本：孤岛显示模式、权限模式选择图标、Bot 独立分区、MCP 懒加载、会话切换与空闲内存回收、远程桌面查看器、新增 Doubao CLI / GitLab Duo 等 Agent 接入 | 多 Agent 并排窗口与侧栏 Bot 管理；空闲内存回收与会话切换性能优化 |
| ClickHouse/loom | https://github.com/ClickHouse/loom | 405 | Python 自托管编码 Agent 上下文平面：记忆 / 代码 / 文档联动，经验随代码变更回标，提供 MCP。近 7 天：记忆记录检索按 schema / key 收窄、墓碑与移除证据闸门、内容操作普查 | 记忆-代码-文档联动、变更时回标旧经验；按 schema/key 收窄记忆检索范围 |
| Evvvvvvvan/MemoDock | https://github.com/Evvvvvvvan/MemoDock | 111 | Go/Viva 本地 AI 对话管理工具，跨平台检索对话 / 附件 / 笔记，问答可迁入 11 种客户端，MCP 让多 Agent 复用已确认经验，macOS/Windows。近 7 天：0.0.26 设备页与统一导航、0.0.25 自托管多设备同步与加密备份、Windows WAL 归档回归测试 | 本地对话 / 附件 / 笔记统一检索；MCP 复用已确认经验；自托管多设备同步与加密备份 |
| loopx-project/loopx | https://github.com/loopx-project/loopx | 6.9k | Python 常驻 Agent（24/7）控制面，长周期目标跨 Codex / Claude Code 等运行，本地 SQLite 起步可扩到团队规模。近 7 天：配额快照被拒时保留已选任务、续跑提议统一刷新、空位预提交重试对账、嵌套配额重试复用已提交 Turn 进度 | 常驻 Agent 长任务进度保留与配额重试续跑；离线 SQLite 起步的控制面形态 |
| OpenTodoApp/OpenTodo | https://github.com/OpenTodoApp/OpenTodo | 2.1k | 本地优先自托管任务管理器，E2EE、离线优先、SQLite、MCP、CalDAV / Kanban / GTD。近期提交：笔记 Sheets 墙、People 空间（人脉-任务关联、加密、MCP 工具按开关授权）、日历同步校验 | 本地优先任务与人脉-任务关联；MCP 工具按用户开关授权的隐私边界 |

### 本周观察（判断）
- 多 Agent 桌面工作台仍在密集迭代，近期提交集中在：多端同步与配对一致性、桥接 / 进程生命周期与背压治理、空闲内存回收、会话检索与用量台账——与基线判断一致，工程复杂度主要在状态一致性与资源治理，而非新功能堆叠。
- 「本地记忆 / 经验复用」出现两条路径：一类是会话-附件-笔记统一检索（agentsview、MemoDock），一类是记忆-代码-文档联动回标（loom）；后者偏 coding 域，个人文档适配需再评估。
- 隐私边界做法趋同：BYOK、本地 SQLite、E2EE、MCP 工具按开关授权；与台账「AI 调用归豆包侧、不在应用内自建模型接入」的偏好方向一致。

### 待核实
- 各项目最新 release 版本号、下载量、团队与商业化情况本轮未逐一核对（版本号来自提交 / release 记录，stars 为检索时返回值）。
- anarlog 偏会议记录专业笔记、loom / loopx 偏编码 Agent 后端，与个人单机工作台的直接相关性待评估。
- OpenTodo 近期提交偏向 notes / people，与其任务管理器定位需再复核。
- 启动器 / 命令面板方向本轮检索仍偏噪声，下轮继续调整 query 语法与 stars 门槛。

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
