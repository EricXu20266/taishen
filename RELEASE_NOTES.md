## 🚀 泰深 v1.9.1 正式发布

内置浏览器 Agent 安全加固。

### 核心功能
- DeepSeek V4 全模型支持（V4-Pro / V4-Flash / V4-Flash-vision），前缀缓存命中率 ~99% + 系统提示词瘦身，长会话成本恒定
- 主动弹窗引导 — 不会写 Prompt 也能用，AI 主动确认需求
- Commander 形态 — AI 自主规划、调度、验证一条龙
- 泰案画布系统 — 十三种流式画布（写作/代码/HTML/终端/数据分析/调色/设计/PPT/拼豆/股票/桌面/生图/命理），双向编辑，历史版本追踪
- HTML 高级预览器 + 内置浏览器独立窗口 — 所见即所得，多标签、收藏夹、Chrome 扩展
- 内置截图工具 — 泰深自我截图，配合 Myeyes 全自动识图标注
- 经验封装系统 — AI 自主创造 Skill、工具与子代理；重复的流程会被察觉并封装成能力，封不封装由你拍板，好习惯固化成资产
- 他化自在法（DSH 插件迁移）— 其他工具积累的插件能力整体平移进泰深，无需重写
- 视觉代理 Myeyes — 模型不支持多模态也能"看图"，IM 渠道全面打通
- FlexDog 动态模型引擎 — 对话中随时切换模型
- 多供应商支持（DeepSeek / OpenAI / Mimo 等自由切换），上下文窗口 per-model 细调
- SubAgent 子代理并行调度（v3.1 架构，独立 Skill/Memory/MCP），分身并行处理
- Skill 自定义安装与扩展（agentskills.io 开放标准，group/subgroup 二级分组）
- MCP 服务接入（Streamable HTTP / SSE / stdio）+ 按需加载，工具说明不挤占提示词空间，会话内自主一键启用，热加载即时生效
- 外部 Agent 会话迁移 — 17+ 种外部 Agent（Claude Code/Cowork、Codex、Cursor、ChatGPT、Gemini、Qoder、Kimi、WorkBuddy、DSH 等）会话读取迁移，继承续聊
- IM 远程接入（飞书 / QQ / 微信 / Slack），全面支持图片与文件发送
- 四层安全防线 — PathGuard → 沙箱 → 网络守卫 → 门控防重试
- AI 自诊断 — 分级分类结构化日志，AI 自己查错、自己修复
- 定时任务调度器 + 全局会话搜索 + 回收站系统
- macOS 双架构正式支持（x64 + arm64）

###v1.9.1

- 增加了内置浏览器 Agent 安全加固。
  - Agent 操控浏览器期间，页面请求摄像头、麦克风、全屏、指针锁定等权限会被直接拒绝，不再弹给用户确认。
  - 拦截访问云元数据地址与内网地址的请求，Agent 打开的页面不能借道访问本机或内网服务。
  - 弹窗改为限频限并发，Agent 反复触发弹窗时只保留前两个标签。
  - Agent 期间下载一律走系统保存对话框，不再静默落盘。
  - browser_evaluate 新增 isolated 参数，可在独立注入世界执行脚本，与页面自身脚本互不干扰。

- 移除了设置页 Google 订阅 Provider 的前台入口。
  - 已配置的 Google 订阅仍可继续运行，存量会话不受影响。
  - 新建会话不再默认选中该 Provider。

- 修复了 Skill 数量较多时子面板顶部被裁剪的问题。

**VS Code 智能体**

- 增加了 VS Code 会话的编辑重发。
  - 在 VS Code 里编辑已发送的消息并重发时，宿主会截断该轮之后的消息再重新生成，行为与桌面端一致。

- 修复了 auto 权限模式下工具内部审批不生效、审批卡一直等待的问题。
  - 设置页切换权限模式后立即推送到运行中的主机，无需重启。
  - 主机超时或取消时审批卡正常收回。

- Added Agent security hardening for the built-in browser.
  - While the Agent controls the browser, page requests for camera, microphone, fullscreen, pointer lock and similar permissions are denied outright instead of prompting you.
  - Requests to cloud metadata endpoints and private network addresses are blocked, so pages opened by the Agent cannot reach the local machine or intranet services.
  - Popups are rate- and concurrency-limited; when the Agent triggers popups repeatedly, only the first two tabs are kept.
  - Downloads during Agent control always go through the system save dialog instead of being saved silently.
  - browser_evaluate gains an isolated parameter to run scripts in an isolated world without interfering with the page's own scripts.

- Removed the front-end entry for the Google subscription Provider in Settings.
  - A configured Google subscription keeps working; existing sessions are unaffected.
  - New sessions no longer select this Provider by default.

- Fixed the Skill sub-panel being clipped at the top when there are many skills.

**VS Code Agent**

- Added edit-and-resend for VS Code sessions.
  - Editing a sent message and resending in VS Code truncates the messages after that turn and regenerates, matching the desktop behavior.

- Fixed tool-internal approvals not taking effect under auto permission mode, and approval cards waiting forever.
  - Switching the permission mode in Settings is pushed to the running host immediately, no restart needed.
  - Approval cards are withdrawn correctly when the host times out or cancels.

###v1.9.0

- 重大更新，泰深接入 VS Code。现在可以直接在编辑器里使用泰深智能体完成编码任务，不必打开桌面窗口。
  - 提供两种接入方式：VS Code 官方 Agents 窗口（需 VS Code 1.145 及以上），或泰深自建侧栏扩展（需 VS Code 1.101 及以上）。
  - 侧栏扩展为独立扩展（taishen-vscode 0.1.0），在 VS Code 扩展市场搜索 taishen 安装；本机需已安装泰深 1.9.0 或更新版本，并启动过一次。
  - 会话能力沿用桌面端：每轮可选模型、可中途停止、可附带选中代码、当前文件诊断和 @ 文件，工具调用、diff 与审批都在编辑器内完成。
  - 同一 workspace 只启动一个主机进程，侧栏与官方窗口可同时连接同一台主机。
  - 主机重启后自动复用上次的端口与令牌，VS Code 里的历史会话直接回来，不用重新配置。

- 增加了「VS Code 智能体」设置页。
  - 位置：设置 → 扩展与连接 → VS Code 智能体。
  - 可查看主机运行状态、端口、版本、工作区与接入地址，支持启动、停止、复制地址、一键写入 VS Code 配置。
  - 新增「随泰深自动启动」开关，默认关闭，下次启动泰深时生效。
  - 新增权限模式三档：normal（按安全等级弹审批，默认）、auto（不弹审批直接执行）、strict（每一步都要求审批）。

- 增加了桌面端「VSCode 会话」视图。
  - 入口在「最近会话」行的图标按钮左侧，可在泰深本地会话与 VS Code 会话之间切换。
  - 会话内容为只读浏览，不改动原会话。
  - 支持全选与批量操作、删除到回收站、从回收站恢复；列表每页 20 条，滚动到底部加载更多。

- 增加了把 VS Code 会话带回泰深继续的能力。
  - 会话详情页底部点「在泰深里继续」，把会话摘要和最近若干轮预填到泰深新会话草稿，补充需求后再发送，不会自动发出。
  - 浏览会话时选中文字，可用选区工具条的「转发给泰深继续」把选中片段作为草稿引用。
  - 新增内置工具 read_idea_session，泰深可按会话 ID 直接读取 VS Code 会话内容。

- 优化了 VS Code 会话里的完成通知。
  - 更新前：后台任务或子代理跑完后，侧栏要等你下一次发言才刷新。
  - 更新后：完成即主动推送到侧栏，唤醒轮不会产生伪造的用户消息。

- Major: Taishen now connects to VS Code. You can use the Taishen agent to complete coding tasks directly in the editor without opening the desktop window.
  - Two ways to connect: the official VS Code Agents window (VS Code 1.145 or newer), or the Taishen sidebar extension (VS Code 1.101 or newer).
  - The sidebar extension is a separate extension (taishen-vscode 0.1.0), installed from the VS Code Marketplace by searching for taishen. Taishen 1.9.0 or newer must be installed locally and launched at least once.
  - Session capabilities match the desktop app: pick the model per message, stop mid-turn, attach the current selection, active file diagnostics and @-file references; tool calls, diffs and approvals all happen inside the editor.
  - One host process per workspace; the sidebar and the official window can connect to the same host at the same time.
  - After a host restart, the previous port and token are reused, so existing sessions in VS Code come back without reconfiguration.

- Added a "VS Code Agent" settings page.
  - Location: Settings → Extensions & Connections → VS Code Agent.
  - Shows host status, port, version, workspace and connection address; supports start, stop, copy address and one-click write of the VS Code config.
  - New "Start with Taishen" toggle, off by default, takes effect on the next Taishen launch.
  - New three permission modes: normal (approve by safety level, default), auto (no approval prompts), strict (approve every step).

- Added a "VSCode sessions" view on the desktop.
  - The entry sits to the left of the icon buttons in the Recent Sessions row; switch between local Taishen sessions and VS Code sessions.
  - Session content is read-only and does not change the original session.
  - Supports select-all and batch actions, move to trash, restore from trash; 20 sessions per page with load-more on scroll.

- Added the ability to bring a VS Code session back into Taishen.
  - Click "Continue in Taishen" at the bottom of a session to prefill a new Taishen chat draft with the session summary and recent turns; nothing is sent automatically.
  - Selecting text while browsing a session shows "Forward to Taishen" in the selection toolbar, which adds the selection as a quoted draft.
  - New built-in tool read_idea_session lets Taishen read a VS Code session by session ID.

- Improved completion notices in VS Code sessions.
  - Before: after a background task or subagent finished, the sidebar only refreshed on your next message.
  - Now: completion is pushed to the sidebar immediately, and wake-up turns do not create fake user messages.

###v1.8.9

- 重大更新，Google AI plan 订阅的接入方式改为通过 Antigravity CLI（agy）走 ACP 通道驱动，取代原先在泰深内直连 Google 订阅的做法。
  - 更新前：每轮回复都重启一次 agy 进程，上下文全量重发，模型与强度只能在启动时传参，工具与权限依赖全局配置文件。
  - 更新后：同一会话复用一条 agy 进程，连续追问不必每轮重启；模型与推理强度切换即时生效；本机工具按会话注册。
  - 权限改为逐次裁决：只读工具按白名单自动放行，写入与执行类默认拒绝，需要你在泰深侧确认。
  - 使用前提三条：① 已安装 Antigravity CLI（Google 官方产品，可让泰深为你安装）；② 具备 Antigravity 使用权限的 Google AI plan 订阅账号；③ 稳定可用的网络节点。
  - 注意：Provider 列表中的「Google 订阅 (Gemini / Claude / GPT)」直连不再作为推荐选项，下个版本将退役，建议尽快切换到「Antigravity 订阅 (agy)」。

- 增加了 Antigravity 订阅的模型目录与推理强度对齐。
  - 27 个模型折叠为 11 个家族，聊天框先选家族再选强度。
  - 推理强度支持四档（low / medium / high / xhigh），原先的 max 档收敛为 xhigh。
  - 每档按模型真实支持范围收敛：Claude 系最多到 high，选 xhigh 会自动降到 high，不会替你升档多花订阅额度。
  - 设置页的 Antigravity 选区新增家族选择器与对应图标。

- 增加了额度卡片中的账号信息。
  - 卡片显示当前 agy 登录的邮箱，悬停可看完整地址。
  - 额度查询改走官方 agy /usage 命令，替代已失效的旧接口。

- 优化了子代理回执的成本可见性。
  - 回执显示本次子代理的上下文体积，以及当前会话子代理累计花费。
  - 子代理花费跨 10 元、50 元档时提醒一次，仅提示不阻断。

- 修复了手动 /compact 显示已压缩但上下文并未真正压缩的问题。
  - 更新前：界面提示压缩完成，下一轮请求仍发送全量历史，直到自动压缩才真正变小。
  - 更新后：压缩后会话立即重建，下一轮的注入轮数真实下降。
  - /restore-history 的同类漏点一并修复。

- 修复了等待你答复期间，系统提醒会打断当前轮次的问题。现在提问后静默等待。

- 修复了 Antigravity 删除内置模型不记入隐藏清单、自定义模型合并读不到的问题。

- Major: Google AI plan subscriptions now connect through the Antigravity CLI (agy) over the ACP channel, replacing the previous direct Google subscription connection inside Taishen.
  - Before: every reply restarted an agy process, the full context was resent each turn, the model and effort could only be passed at startup, and tools and permissions relied on a global config file.
  - Now: one agy process is reused across the session, so follow-up questions no longer restart it; model and effort switches take effect immediately; local tools are registered per session.
  - Permissions are decided per call: read-only tools are auto-approved from a whitelist, while write and execute tools are denied by default and need your confirmation in Taishen.
  - Three prerequisites: (1) Antigravity CLI installed (an official Google product; Taishen can install it for you); (2) a Google AI plan subscription account with Antigravity access; (3) a stable network node.
  - Note: the "Google 订阅 (Gemini / Claude / GPT)" direct-connection provider is no longer the recommended option and will be retired in the next version. Please switch to "Antigravity 订阅 (agy)" as soon as possible.

- Added model catalog and effort alignment for the Antigravity subscription.
  - 27 models are folded into 11 families; pick a family in the chat box, then an effort.
  - Four effort levels (low / medium / high / xhigh); the former max level now maps to xhigh.
  - Each level is clamped to what the model actually supports: Claude tops out at high, so choosing xhigh silently drops to high instead of spending more subscription quota.
  - The Antigravity section in Settings now has a family selector and its own icon.

- Added account info to the quota card.
  - The card shows the email currently logged in to agy; hover to see the full address.
  - Quota lookup now uses the official agy /usage command instead of the deprecated endpoint.

- Improved cost visibility in subagent receipts.
  - The receipt shows the context size of this subagent and the session's cumulative subagent spend.
  - A one-time notice is shown when subagent spend crosses 10 or 50 CNY; it only informs and never blocks.

- Fixed manual /compact reporting success without actually compacting.
  - Before: the UI said compaction was done, but the next request still sent the full history until automatic compaction kicked in.
  - Now: the session is rebuilt right after compaction and the injected round count actually drops.
  - Fixed the same gap in /restore-history.

- Fixed system reminders interrupting the current turn while waiting for your answer. Taishen now waits silently after asking.

- Fixed Antigravity deleting a built-in model without recording it in the hidden list, and custom model merging reading the wrong field.

###v1.8.8

- 增加了代理自动降级，代理不可用时不再整机断网
  - 更新前：勾选「启用代理」并填入代理地址后，若关闭代理软件或系统代理，模型请求、搜索、内置浏览器、MCP 会全部失败，且没有任何提示
  - 更新后：代理无法连接时自动按「用户代理 → 系统代理 → 直连」逐级降级，每次降级记录原因
  - 未启用代理时也会跟随系统代理，不再固定直连
  - 代理地址留空且开启代理时，自动使用系统代理
  - 设置 - 网络安全 页面显示当前实际生效的代理来源；发生降级时用黄色标注，严格模式失败时用红色标注
  - 启动时先用已有配置生效，完成连通性探测后再纠正，避免窗口打开时网络未就绪

- 增加了轮次性能徽标中的思考轮次与操作轮次统计
  - 每条回复下方的性能徽标，在首字延迟与生成速率之后增加「思考 N · 操作 N」
  - 思考轮次为本轮思考块的数量，操作轮次为本轮工具执行次数；两者都为 0 时不显示
  - 历史轮次同样显示，旧记录没有该数据时保持原样

- 优化了密钥输入框，统一为同一控件
  - 覆盖 Provider API Key、MCP 密钥、Bing Key、Google 语音密钥、IM 密钥与首启向导
  - 默认掩码显示，右侧眼睛图标可切换明文；粘贴后明文显示 3 秒便于核对
  - 修复了假遮罩问题：此前 Provider 与语音密钥框内显示「••••••••」，直接输入会把遮罩字符写进密钥；Bing Key 改为空输入框加「已保存」提示

- 修复了 A 股画布的涨停池与全景数据写入字段错位问题
  - 更新前：相关数据写入后画布一直显示空状态
  - 更新后：数据正常渲染

- 修复了手动输入 /compact 命令时因父 Agent 未注册而静默失败的问题

- 优化了 A 股任务的数据源提醒
  - 无同花顺 Key 的用户完成 A 股任务后，一次性提示可接入同花顺免费数据源
  - 提醒判定改为「同花顺 MCP 是否可用」，未配置与未生效分开说明

- Added automatic proxy fallback, so an unavailable proxy no longer cuts off all network access
  - Before: after enabling the proxy and filling in a proxy address, turning off the proxy software or the system proxy made model requests, search, the built-in browser and MCP all fail, with no notice
  - Now: when the proxy is unreachable, it falls back step by step — user proxy → system proxy → direct connection — and records the reason for each fallback
  - When the proxy is not enabled, the system proxy is followed instead of always connecting directly
  - When the proxy is enabled with an empty address, the system proxy is used automatically
  - Settings - Network Security shows the proxy source actually in effect; fallbacks are marked in amber and strict-mode failures in red
  - At startup the existing configuration takes effect first, then connectivity probing corrects it, so the network is ready when the window opens

- Added thinking rounds and action rounds to the turn performance badge
  - Each reply's performance badge now shows "Thinking N · Actions N" after first-token latency and generation speed
  - Thinking rounds are the number of thinking blocks in the turn; action rounds are the number of tool executions; neither is shown when both are 0
  - Historical turns show the same data; older records without it remain unchanged

- Improved secret inputs by unifying them into a single control
  - Covers Provider API keys, MCP secrets, Bing key, Google voice key, IM secrets and the first-run wizard
  - Masked by default, with an eye icon on the right to reveal the text; pasted content stays visible for 3 seconds for verification
  - Fixed the fake mask issue: Provider and voice key fields used to show "••••••••", and typing directly wrote the mask characters into the key; the Bing key now uses an empty field with a "saved" hint

- Fixed a field mapping mismatch when writing limit-up pool and panorama data in the A-Stocks canvas
  - Before: the canvas stayed empty after the data was written
  - Now: data renders correctly

- Fixed the manual /compact command failing silently when the parent Agent was not registered

- Improved A-Stocks data source reminders
  - Users without a Tonghuashun key are reminded once, after completing an A-Stocks task, that a free Tonghuashun data source is available
  - The reminder is now decided by whether the Tonghuashun MCP is available, separating "not configured" from "not taking effect"

###v1.8.7

- 重大更新，新增后台任务管理：长耗时命令自动转后台，会话页顶栏可查看和停止
  - 更新前：安装依赖、下载、远程连接这类命令同步等待，跑满超时会被强杀
  - 更新后：命中规则时自动转入后台执行，不再阻塞对话
  - 转入前仍有 3 秒等待窗口，窗口内完成的任务直接返回完整结果
  - 后台任务超过 10 分钟无输出，或运行超过 2 小时，会被看门狗自动终止
  - 终止原因写入任务记录，完成通知里能看到
  - 会话页顶栏新增后台任务入口，显示运行中的数量
  - 点开可看命令、状态、耗时，运行中的任务可直接停止
  - 任务结束后保留 1 分钟便于查看结果，随后自动隐藏
- 新增 Google 订阅的 Gemini 4 Argon 模型
  - 思考强度三档：低（1000）、中（4000）、高（不限），默认中
  - 支持图片输入，上下文窗口 1M
- 优化了设计画布的属性面板与演示模式
  - 属性面板的按钮和表单项不再折行、不再撑破卡片
  - 单边描边开关简化为上、右、下、左四项
  - 演示模式下点击文字或图标也能触发按钮跳转
  - 演示态按下有缩放反馈，悬停显示手型光标
- 优化了多行标题的换行排布，各行的字数会自动均衡

- Major update: added background task management — long-running commands move to the background automatically, and the session header lets you view and stop them
  - Before: commands such as dependency installs, downloads and remote connections waited synchronously and were killed once they hit the timeout
  - Now: matching commands move to the background automatically and no longer block the conversation
  - There is still a 3-second waiting window before the move, and a task that finishes inside it returns its full result directly
  - A background task with no output for over 10 minutes, or running longer than 2 hours, is terminated by a watchdog
  - The termination reason is recorded on the task and shown in the completion notice
  - The session header now has a background task entry showing the running count
  - Open it to see the command, status and elapsed time, and stop a running task directly
  - Finished tasks stay visible for 1 minute before hiding automatically
- Added the Gemini 4 Argon model for Google subscriptions
  - Three thinking levels: low (1000), medium (4000), high (unlimited), defaulting to medium
  - Supports image input, with a 1M context window
- Improved the design canvas property panel and presentation mode
  - Buttons and form fields in the property panel no longer wrap or break out of their cards
  - The single-side border switch is simplified to top, right, bottom and left
  - In presentation mode, clicking text or icons also triggers button navigation
  - Pressing in presentation mode gives a scale feedback, and hovering shows a pointer cursor
- Improved line wrapping for multi-line headings, so lines are balanced automatically

###v1.8.6

- 新增思考过程折叠条的实时摘要
  - 更新前：思考折叠后只显示内容开头的 80 字，流式过程中这一句不变，看不出 AI 当前在想什么
  - 更新后：流式进行中随换行更新为最近一段已完成的内容，结束后显示开头摘要
  - 摘要会剥掉 Markdown 符号，条带上不再出现裸反引号与星号
- 新增应用内右键菜单与画布文字复制
  - 更新前：聊天、写作、PPT 区域选中文字后右键没有任何菜单；design 与 PPT 画布由 canvas 绘制，文字无法选中复制
  - 更新后：DOM 区域右键提供复制、剪切、粘贴、全选，链接可「在默认浏览器中打开」
  - design 画布右键「复制文字」，Ctrl/Cmd+C 复制选中节点（含子树）文字
  - PPT 画布右键「复制该元素文字 / 复制本页文字」，选中单个文本元素后 Ctrl/Cmd+C 直接复制
- 优化了流式回复的自动跟随滚动
  - 更新前：滚动容器有底部内边距，判定贴底的口径偏差，只要发生过一次滚动，跟随就永久关闭；只有思考块没有正文时页面不再滚动；切换会话后「一键到底」按钮残留
  - 更新后：向上滚动超过一段才停止跟随，回到底部自动恢复；只有思考块时也会跟随
  - 确认框与问答弹窗打开时暂停跟随，向上滚动立即停止，不会被自动跟随拉回去
  - 「一键到底」改为强制生效；切换会话复位滚动状态
  - 顺带修复消息行在窗口或侧栏宽度变化后错位十几像素
- 优化了会话标题
  - 更新前：标题容易写成句子、带标点，超长直接截断
  - 更新后：AI 只生成名词短语，中文 12 字、英文 6 词以内，不带标点序号与 emoji
  - AI 生成失败时取首句兜底，剥掉「请」「帮我」「我想」等开头，长句先在逗号处收口
  - 历史遗留的兜底标题会被识别并自动升级
- 修复了展开右侧预览面板后聊天输入草稿丢失
- 修复了跨项目会话的提示词串项目
  - 更新前：在项目 A 的窗口里运行项目 B 的会话时，系统提示词会带入 A 的项目宪法，重启后又变回来
  - 更新后：按会话自身的项目加载宪法与项目约定，定时任务的临时工作区按实际目录解析
- 修复了 AI 正忙时发送的引导消息
  - 更新前：多条引导串行排队，前一条触发的任务没结束前，后面的十几秒没有任何反馈
  - 更新后：引导的等待只覆盖投递阶段，后续不再互相阻塞
  - 排队期间取消会话，消息不再被丢弃

- Added a live summary to the collapsed thinking bar
  - Before: when collapsed, it showed only the first 80 characters of the thinking content, and that line stayed the same while streaming, so you could not tell what the AI was thinking
  - Now: while streaming it updates to the latest completed passage as new lines arrive, and shows the opening summary after the round ends
  - The summary strips Markdown symbols, so bare backticks and asterisks no longer appear on the bar
- Added in-app context menus and canvas text copying
  - Before: right-clicking selected text in the chat, writing or PPT areas produced no menu; the design and PPT canvases are drawn on canvas, so their text could not be selected or copied
  - Now: DOM areas offer copy, cut, paste and select all on right-click, and links can be opened in the default browser
  - On the design canvas, right-click "Copy text", or press Ctrl/Cmd+C to copy the text of the selected node including its subtree
  - On the PPT canvas, right-click "Copy this element's text / Copy this page's text"; with a single text element selected, Ctrl/Cmd+C copies it directly
- Improved auto-follow scrolling during streaming replies
  - Before: the scroll container has bottom padding and the at-bottom check was off, so a single scroll event turned following off for good; when only thinking blocks were present with no body text, the page stopped scrolling; the scroll-to-bottom button lingered after switching sessions
  - Now: following stops only after you scroll up past a threshold and resumes when you return to the bottom; it also follows when only thinking blocks are present
  - Following pauses while a dialog or Q&A popup is open, and scrolling up stops it immediately instead of being pulled back
  - "Scroll to bottom" now always takes effect, and switching sessions resets the scroll state
  - Also fixed message rows being offset by a dozen pixels after the window or sidebar width changed
- Improved session titles
  - Before: titles tended to read like sentences, carry punctuation, and get cut off when too long
  - Now: the AI produces noun phrases only, within 12 Chinese characters or 6 English words, with no punctuation, numbering or emoji
  - When AI title generation fails, it falls back to the first sentence, dropping openings such as "请", "帮我" and "我想", and cutting a long sentence at a comma
  - Legacy fallback titles are recognized and upgraded
- Fixed chat input drafts being lost after opening the right-hand preview panel
- Fixed cross-project sessions pulling in the wrong project's prompt
  - Before: running a session for project B inside project A's window injected project A's constitution into the system prompt, and it reverted to a different form after a restart
  - Now: the constitution and project conventions load from the session's own project, and scheduled tasks resolve their working directory the same way
- Fixed guidance messages sent while the AI is busy
  - Before: multiple guidance messages queued in series, and until the task triggered by the previous one finished, the next had no feedback for over ten seconds
  - Now: guidance only waits during delivery and no longer blocks the following ones
  - Cancelling a session while a message is queued no longer drops it

###v1.8.4

- 新增「DSH 插件检索」页，左侧栏进入
  - 列出 DSH 生态里可迁移的插件，每个标注是否真插件、可迁移分级（高度可迁移、可部分迁移、迁移价值低、不可移植）与安全预检结论（安全、需复核、高风险）
  - 支持 8 类分类筛选、中文关键词搜索（如「记忆」「通知」）与「只看真插件」；未完成判定的条目沉底标注「判定中」
  - 卡片可「交给 AI 评估迁移」，把仓库信息、预检摘要与可移植度一并带入对话
  - 可生成迁移施工图：先给出落点与工具、SKILL 草稿骨架，默认只预览，确认后才写入并自动登记
  - 已迁移的插件显示徽章，上游有新提交时提示有更新
  - 全页只做浏览与评估，不提供一键安装，也不出现「安装」字样
- 新增每轮回复的性能指标
  - 每轮回复末尾显示首字延迟与生成速率，历史轮次同样显示；速率只计算纯流式活跃时长，工具执行与停顿不计入
- 新增生图「OpenAI 兼容」协议通道
  - 更新前：生图只支持 Google 与 Codex 两条订阅通道
  - 更新后：设置-生图专员可选「OpenAI 兼容」，填服务商、模型、端点与 Key，任何兼容 `/images/generations` 的服务都能接入
  - 支持负向词、seed、步数、引导系数，以及厂商私有参数透传
  - 同一服务商并发生图改为排队，第二张不再直接失败
  - 内容安全拦截与 Key 失效分开提示，不再笼统报鉴权失败
- 新增单会话生图额度，设置-生图专员可改，默认 20 张，0 为不限制
- 新增 MCP 工具调用确认策略
  - MCP 详情页「工具确认」可设三档：不确认（默认）、每个工具首次调用确认一次、每次调用都确认
- 新增拒绝理由回填
  - 在 L1 权限等需要你手动批准的确认场景下，拒绝时可填理由（最多 300 字），理由回传给 AI，AI 据此换方案
  - 更新前：拒绝后 AI 不知道为什么，容易重复提出同样的操作
  - 无人值守场景下，需要人工确认的操作直接拒绝，不会静默放行
- 新增代码语法高亮与流式分段渲染
  - 代码块、diff 行与右侧文件预览统一高亮，代码块进入视口才计算，长回复不卡
  - 长回复按段渲染并平滑揭示，不再整屏重排
- 新增子代理工作区隔离
  - 多个子代理同时改同一批文件时，可让它们在独立副本里改，改动不落主工作区
  - 结束后无改动自动清理；有改动保留并给出路径与分支，便于查看后再决定是否合并
- 优化了冷启动与切换会话，泰深的响应变快了
- 修复了卡片坞靠屏幕底部时右键菜单被截断
- 修复了内置 MCP 配置修改后不生效、需要重启的问题
- 修复了会话删除后 MCP 覆盖状态残留

- Added a "DSH Plugin Search" page, opened from the left sidebar
  - Lists plugins in the DSH ecosystem that can be ported, marking for each whether it is a real plugin, its portability grade (highly portable, partially portable, low migration value, not portable) and its safety pre-check result (safe, needs review, high risk)
  - Supports filtering by 8 categories, Chinese keyword search (such as "记忆" and "通知") and "real plugins only"; entries not yet judged sink to the bottom with a "judging" label
  - Cards offer "Ask AI to assess migration", bringing the repository info, pre-check summary and portability into the conversation
  - Can generate a migration plan: it first gives the target location plus tool and SKILL draft skeletons, preview-only by default, and writes them with automatic registration only after confirmation
  - Migrated plugins show a badge, and prompt when upstream has new commits
  - The page is for browsing and assessment only; there is no one-click install and the word "install" does not appear
- Added per-round response performance metrics
  - Shows first-token latency and generation speed at the end of each round, and for historical rounds as well; speed counts only pure streaming active time, excluding tool execution and pauses
- Added an "OpenAI compatible" image generation protocol channel
  - Before: image generation only supported the Google and Codex subscription channels
  - Now: Settings - Image Specialist offers "OpenAI compatible"; fill in provider, model, endpoint and key, and any service compatible with `/images/generations` can be used
  - Supports negative prompt, seed, steps, guidance scale, and arbitrary vendor-specific parameter passthrough
  - Concurrent image generation on the same provider is queued, so the second image no longer fails directly
  - Content safety blocks and invalid keys are reported separately instead of a generic auth failure
- Added a per-session image generation quota, editable in Settings - Image Specialist; default 20, 0 means unlimited
- Added an MCP tool confirmation policy
  - The "Tool confirmation" field on the MCP detail page offers three levels: no confirmation (default), confirm once per tool, and confirm every call
- Added a denial reason field
  - In confirmations that require your manual approval, such as L1 permissions, you can enter a reason when denying (up to 300 characters); the reason is passed back to the AI, which adjusts its plan accordingly
  - Before: after a denial the AI did not know why and tended to repeat the same operation
  - In unattended scenarios, operations that need human confirmation are denied directly instead of being silently approved
- Added syntax highlighting and segmented streaming rendering
  - Code blocks, diff lines and the file preview on the right share one highlighting scheme; code blocks are highlighted only when scrolled into view, so long replies stay responsive
  - Long replies render by segment with a smooth reveal instead of reflowing the whole screen
- Added subagent workspace isolation
  - When several subagents edit the same set of files, each can work in its own copy, keeping changes out of the main workspace
  - Copies with no changes are cleaned up automatically; copies with changes are kept and their path and branch reported, so you can review before merging
- Improved cold start and session switching, so Taishen responds faster
- Fixed the card dock context menu being cut off near the bottom of the screen
- Fixed changes to built-in MCP configuration not taking effect until a restart
- Fixed MCP override state lingering after a session was deleted

###v1.8.3

- 增加了四柱八字神煞，从 7 项扩充到 25 项
  - 每条神煞带起例、出处与经典标记；原文没有直接起例的标为另参，并写明分歧
  - 原局、大运、流年都显示神煞，悬停封签可看出处
- 增加了四柱八字的旺相休囚死、人元司令与自坐
  - 旺相休囚死按当令者旺、令生者相、生令者休、克令者囚、令克者死五格显示
  - 人元司令按月支三十日分三段定位，悬停显示所在段与已过天数
- 增加了紫微斗数的流月斗君月限
  - 断盘结果页提供 12 个月网格，点选可看斗君落宫、该宫原文断语、宫性与月干四化
  - 月序按农历标注；宫性与月柱四化属另参，界面与脚注都标了来源
- 增加了断法导航：AI 排盘后随盘面回执拿到应读的断法章节与红线，按手册对应章节断，不再凭印象
- 优化了紫微生辰录入：公历与农历各三段并排一行，点任意一段弹出同一个日历弹层，农历保留闰月勾选
- 优化了八字三合缺一的判定：含旺神的两支称半合，缺旺神的称拱合，并注明力弱一档
- 修复了紫微 2D 模式下六步推演页文字与宫格看不清的问题
- 修复了画布物化或快照写盘失败时整窗闪退的问题，失败时回落到用户数据目录

- Added Bazi shensha, expanded from 7 to 25 entries
  - Each entry carries its rule, source and classic flag; those without a direct rule in the classics are marked as supplementary with the discrepancy noted
  - Shensha are shown for the natal chart, luck cycles and annual cycles; hover a tag to see its source
- Added wang-xiang-xiu-qiu-si, renyuan siling and self-seat to the Four Pillars
  - Wang-xiang-xiu-qiu-si is shown in five categories: the seasonal commander is wang, what it generates is xiang, what generates it is xiu, what controls it is qiu, what it controls is si
  - Renyuan siling is located across the three ten-day segments of the month branch; hover to see the segment and the days elapsed
- Added monthly doujun limits to Zi Wei Dou Shu
  - The result page provides a 12-month grid; select a month to see the doujun palace, that palace's original verdict, palace nature and monthly-stem four transformations
  - Month order is labeled by lunar month; palace nature and monthly-stem four transformations are supplementary, with sources marked in both the UI and footnotes
- Added verdict navigation: after casting, the AI receives the verdict chapters and red lines to follow along with the chart payload, and reads the manual instead of relying on memory
- Improved Ziwei birth input: solar and lunar dates are each shown as three fields in one row; clicking any field opens the same calendar popover, with leap-month selection kept for lunar
- Improved Bazi three-combination handling when one branch is missing: two branches containing the dominant branch are called half-combination, those without it are called arch-combination and noted as one level weaker
- Fixed unreadable text and palace cells on the six-step derivation page in Ziwei 2D mode
- Fixed the whole window crashing when canvas materialization or snapshot writing failed; it now falls back to the user data directory

###v1.8.2

- 重大更新，新增第 13 种泰案画布「命理画布」，四门术数在同一画布内起课、推演、断课与落档。
  - 六爻：京房纳甲、八宫世应、六亲六神、动爻变卦、互错综、伏神；月建日辰旺衰、卦级六冲六合、三合局、归魂游魂、用神取舍与应期。
  - 大六壬：天地盘、四课、九宗门、三传、课体与神煞，盘面关系网；提供 2D 经典神阁盘与 3D 浑天栻盘仪两种形态，舞台内可随时切换。
  - 紫微斗数：十二宫安星、十四主星、四化、大限与流年，另有 3D 仰观星穹。
  - 四柱八字：四柱藏干十神、纳音、十二长生、大运顺逆与起运；含全盘关系图谱（刑冲合害破）、流年推演、大运画像、从格专旺与调候用神。
  - 亲手起卦演法：大衍筮法 3D 案上蓍草推演（五十蓍十八变，支持键盘操作、自动推演与进度提示），火珠林 3D 案上掷钱起卦。
  - 聊天入口全流程编排：说「算个卦」「排个八字」即可起课，泰深负责打开画布、代填参数、推进演法；盘面由画布引擎确定性生成，泰深只做断语。
  - 每门流派统一走「录入 → 仪轨 → 六步推演 → 断课」，断语与盘面双视图，落档导出 A4 竖版 PDF，卷末附免责声明。
  - 三档主题（玄天 / 青碧 / 素壁），默认青碧，选择本地持久化。
- 新增 DeepSeek Search / Fetch 按次计费登记与消费统计。
  - 预算面板新增「按次调用」细分行，设置页可按次编辑单价表。
- 新增文件预览的原生打印，PDF / HTML / Markdown 均可唤起系统打印对话框。
- 新增代码变更预览与 HTML 预览的关键词搜索，支持高亮与上下跳，Ctrl+F 唤出。
- 优化了泰案画布的启动速度：画布与面板改为按需加载，首屏模块从 234 降到 29。
- 优化了画布窗口的默认尺寸：改为 1600×900，并按屏幕工作区 88% 自适应居中。
- 优化了设计画布元素库，新增 8 个范式元素。
- 修复了设置页侧边栏版本号固定显示 v1.7 的问题。
- 修复了文本画布重启恢复后停在空屏的问题。
- 修复了对话中发送引导时长时间无响应的问题。
- 修复了内置浏览器与画布窗口截图空白的问题。
- 修复了网页获取失败时仍返回正文的问题。

- Major update: added the 13th Tai An canvas, the "Metaphysics canvas", bringing four divination systems into one canvas for casting, deriving, reading and archiving.
  - Six Lines (Liu Yao): Jing Fang na-jia, eight-palace generation and response, six relations and six spirits, moving lines and changed hexagram, mutual and opposite hexagrams, hidden spirits; strength by month and day, hexagram-level six clashes and six harmonies, three-harmony formations, returning-soul and wandering-soul hexagrams, useful spirit selection and timing.
  - Da Liu Ren: heaven and earth plates, four lessons, nine gates, three transmissions, lesson bodies and deities, plus relations on the board; provides a 2D classic shen-ge board and a 3D armillary board, switchable inside the stage at any time.
  - Zi Wei Dou Shu: twelve palaces with star placement, fourteen major stars, four transformations, major limits and annual cycles, plus a 3D star dome view.
  - Four Pillars (Ba Zi): four pillars with hidden stems and ten gods, na-yin, twelve life stages, forward and reverse major cycles with starting age; includes a full-chart relation map (clash, punishment, harmony, harm, break), annual-cycle derivation, major-cycle profile, dominant-pattern charts and climate-balancing useful gods.
  - Hands-on casting: the Great Evolution yarrow-stalk method rendered in 3D on a desk (fifty stalks, eighteen changes, with keyboard control, automatic derivation and progress prompts), and the Huo Zhu Lin coin method cast in 3D on a desk.
  - Full workflow from the chat entry: say "cast a hexagram" or "read my Ba Zi" to start; Taishen opens the canvas, fills in the parameters and advances the derivation, while the board is generated deterministically by the canvas engine and Taishen only provides the reading.
  - Every system follows the same steps "enter data to ritual to six-step derivation to reading", with dual views for the reading and the board, export to A4 portrait PDF, and a disclaimer at the end of the reading.
  - Three themes (Xuantian, Qingbi, Subi) with Qingbi as the default; the choice is persisted locally.
- Added per-call billing registration and cost tracking for DeepSeek Search / Fetch.
  - The budget panel gains a "per-call" breakdown line, and the unit price table is editable in Settings.
- Added native printing in the file preview; PDF, HTML and Markdown can all invoke the system print dialog.
- Added keyword search to the code-change preview and HTML preview, with highlighting, jump to the previous or next match and Ctrl+F.
- Improved Tai An canvas startup speed: canvases and panels now load on demand, cutting first-screen modules from 234 to 29.
- Improved the default canvas window size: now 1600x900, centered and scaled to 88% of the screen work area.
- Improved the Design canvas element library with 8 new paradigm elements.
- Fixed the Settings sidebar version label being stuck at v1.7.
- Fixed text canvases being stuck on a blank screen after a restore on restart.
- Fixed long unresponsiveness when sending guidance during a conversation.
- Fixed blank screenshots of the built-in browser and canvas windows.
- Fixed web fetch returning body content for failed requests.
###v1.8.1

- 重大更新，新增内置浏览器受限站点登录态导入与「认证中枢」。
  - 更新前：Google、Microsoft 等网站判定内置浏览器不安全，直接拒绝登录，页面无法使用。
  - 更新后：受限站点地址栏常驻「导入 Cookie 登录」按钮，点击即呼叫泰深协助导入；剪贴板已有 Cookie 时会自动附带。泰深也可从本机 Chrome 直接提取登录态完成导入，无需多轮对话。
  - 导入的登录态经系统加密存入凭据保险箱，再次访问同站点自动恢复；失效时自动检测并呼叫泰深重新导入。
  - 设置页新增「认证中枢」Tab，可查看已导入站点台账，支持只清除记录或连同 Cookie 一并注销。
  - 跨浏览器复制登录态会触发 Google 的会话复制检测，导入时已自动过滤对应签名字段；本机 Chrome 存在多个配置且默认配置被占用时，会请求用户确认，不再静默改用其他账号的登录态。
- 新增「界面动效与物理质感」设置。
  - 弹窗（洞察卡片、提问弹窗）加入物理阻尼过冲与 3D 微视差；待办清单完成态加入路径勾勒与辉光；会话列表加入悬停平移与点击下陷；首页背景加入随鼠标移动的点阵微光。
  - 开关位置：设置 - 通用设置 -「界面动效与物理质感」，三档可选「完整物理质感 / 柔和减弱 / 完全关闭」，默认完整物理质感；系统开启「减弱动态效果」时自动降档。
- 新增生图参考图支持。
  - 生图可附带 1-5 张参考图，用于锁定人物形象与场景风格；超出 5 张会被拒绝并在提示中说明原因。
  - 用法：让泰深生图时提供参考图路径，或由「生图专员」按配置通道生成。
- 升级了 AI 视频前期筹备能力。
  - 分镜阶段按景别自动挑选参考图（特写 / 中近景 / 双人 / 道具 / 群像），并强制 5 张配额上限。
  - 生成提示词自动消歧，避免多角色参考图互相串用。
  - 支持导出 Visual DNA 交付包（含清单与 SHA-256 校验），可交付后续视频生成环节。
- 新增用户工具安全防护。
  - 创建用户工具时若使用同步子进程调用（execSync / execFileSync / spawnSync），创建会被拦截并给出异步改法，可强制跳过。
  - 启动时体检已有用户工具，命中同一份内容只提示一次。
- 优化了记忆搜索对中文查询的召回。
  - 更新前：中文自然语句查询（如「为什么我提交代码把别人的改动带进去了」）按整串匹配，基本搜不到；短关键词也常漏召回。
  - 更新后：中文查询补充降权切分兜底，并单独提取查询中的英文与数字词。实测 40 条真实查询首位命中从 17 条提升到 26 条，自然语句从 0/20 提升到 7/20。
  - 另为超长查询增加词元上界，避免长文本查询变慢。
- 优化了设计画布主题面板的 Token 引用展示，去掉多余的前缀符号。
- 修复了部分功能执行时界面假死的问题。
  - 更新前：Visio 绘图、性能监控、隧道管理、MCP、语音等功能的同步调用会锁死主进程，实测最长 400 秒界面无响应，且 30 秒超时兜底同时失效。
  - 更新后：上述调用全部改为异步，长任务执行期间界面保持可操作。
- 修复了 Google 额度看板分组缺失的问题。
  - 更新前：额度汇总走 daily 沙盒端点，该端点已下线 Gemini 分组，看板只能显示部分数据。
  - 更新后：改走生产端点，恢复 Gemini 与第三方完整两组数据；远端偶发缺组时自动用本地保留窗口补齐，不再闪烁或清空。

- Major update: added sign-in state import for restricted sites in the built-in browser, plus an "Auth Hub".
  - Before: Sites such as Google and Microsoft flagged the built-in browser as insecure and refused sign-in, leaving the page unusable.
  - Now: A persistent "Import Cookies to sign in" button appears in the address bar on restricted sites; clicking it asks Taishen to import the sign-in state, and cookies already on the clipboard are attached automatically. Taishen can also extract the sign-in state directly from your local Chrome, without extra conversation.
  - Imported sessions are encrypted and stored in the credential vault, and are restored automatically on the next visit to the same site; when they expire, verification runs automatically and Taishen is called to re-import.
  - A new "Auth Hub" tab in Settings lists imported sites, and supports clearing only the record or logging out along with the cookies.
  - Copying sessions across browsers triggers Google's session-copy detection; the related signature field is filtered out automatically on import. When multiple Chrome profiles exist and the default profile is in use, Taishen asks for confirmation instead of silently switching to another account's session.
- Added "UI Motion & Dynamics" settings.
  - Popups (insight cards, question dialogs) gain spring damping overshoot and subtle 3D parallax; the todo list gains stroke drawing and a glow on completion; the session list gains hover shift and press-down; the home background gains a dot-grid glow that follows the mouse.
  - Location: Settings - General - "UI Motion & Dynamics", with three levels "Full physics / Reduced / Off", defaulting to Full physics; it steps down automatically when the system enables "reduce motion".
- Added reference image support for image generation.
  - Generation accepts 1-5 reference images to lock a character's look and scene style; more than 5 is rejected with the reason stated.
  - Usage: provide reference image paths when asking Taishen to generate, or let the image specialist generate through its configured channel.
- Upgraded AI video pre-production.
  - The storyboard stage selects reference images automatically by shot type (close-up / medium close-up / two-shot / prop / crowd), enforcing a hard limit of 5.
  - Prompts are disambiguated automatically so that reference images of multiple characters are not mixed up.
  - Supports exporting a Visual DNA delivery package (with manifest and SHA-256 verification) for downstream video generation.
- Added safety checks for user tools.
  - Creating a user tool that uses synchronous subprocess calls (execSync / execFileSync / spawnSync) is blocked with an async alternative, and can be forced through.
  - Existing user tools are checked at startup, and each unique finding is reported only once.
- Improved memory search recall for Chinese queries.
  - Before: Chinese natural-language queries (for example, "why did my commit include someone else's changes") were matched as a whole string and almost never returned results; short keywords were frequently missed as well.
  - Now: Chinese queries fall back to weighted term splitting and separately extract English and numeric words. In a test of 40 real queries, top-1 hits rose from 17 to 26, and natural-language queries from 0/20 to 7/20.
  - An upper bound on query terms was added to keep very long queries fast.
- Improved the Token reference display in the Design canvas theme panel by removing redundant prefix symbols.
- Fixed UI freezes while some features were running.
  - Before: Synchronous calls in Visio drawing, performance monitoring, tunnel management, MCP and voice features locked the main process, leaving the UI unresponsive for up to 400 seconds in testing, while the 30-second timeout fallback also stopped working.
  - Now: All those calls run asynchronously, and the UI stays responsive while long tasks execute.
- Fixed missing groups in the Google quota dashboard.
  - Before: Quota summaries used the daily sandbox endpoint, which has retired the Gemini group, so the dashboard showed only part of the data.
  - Now: It uses the production endpoint and restores both the Gemini and third-party groups; when the remote side temporarily misses a group, locally retained windows fill in, so the dashboard no longer flickers or goes blank.

###v1.8.0

- 升级了泰案设计画布的工作台架构与组件表现力。
  - 重构为三栏工作台布局（左侧整合图层与资产库、中间画布舞台、右侧属性面板），优化顶部操作菜单，画板默认自适应匹配设备外框与质感边框。
  - 新增动效卡片与现代交互组件资产系统，内置极光流光、微光呼吸、3D 视差等 8 款高保真现代动效卡片，支持真机扫码预览与动效参数可视化微调。
- 修复了旧版本数据库升级后历史会话可能报错的问题。
- 修复了会话搜索全文索引重建偶发中断导致搜索结果不全的问题。

- Upgraded the workspace architecture and component expressiveness of the Tai An Design canvas.
  - Restructured into a three-column studio layout (layers and asset library integrated on the left, canvas stage in the center, properties inspector on the right), optimized the top action menu, and made boards adaptively match device frames and styled borders by default.
  - Added an animated card and modern interactive component asset system with 8 high-fidelity animated cards (aurora glow, subtle shimmer breathing, 3D parallax, etc.), supporting mobile QR scan preview and visual fine-tuning of motion parameters.
- Fixed an issue where historical sessions could encounter errors after upgrading from legacy database versions.
- Fixed an issue where occasional interruptions during full-text search index rebuilds caused incomplete search results.

###v1.7.9

- 新增设计画布「手机预览」。
  - 更新前：设计画布原型只能在桌面窗口内查看，无法还原手机触屏的点按与滑动体验。
  - 更新后：点击顶部操作栏「手机预览」生成二维码，手机连接同一 Wi-Fi 扫码即可打开原型，支持页面跳转、弹层与转场动画；预览服务仅监听局域网地址，非内网来源请求直接拒绝。
  - 入口位于设计画布顶部操作栏。
- 新增内置浏览器下载能力与保存位置设置。
  - 更新前：网页下载缺少统一的保存流程与位置控制。
  - 更新后：下载接入系统原生保存对话框，默认指向系统下载目录，文件名自动清洗，不自动打开或执行下载文件；浏览器工具栏新增下载设置按钮，可选择「每次询问 / 上次保存位置 / 指定文件夹」，设置跨重启保留。
  - 首次默认每次询问；浏览器面板与画布窗口共用同一份配置。
- 优化了设计画布素材库。
  - 更新前：保存的素材与模板不携带 Design Tokens 依赖，跨文档复用会丢失主题级联；整页模板不记录设备外框。
  - 更新后：保存时自动收集并打包引用的语义 Tokens 与设备预设/外框，复用后主题切换与设备外壳还原保持完整；用户素材在面板内置顶展示，并支持重命名。
- 优化了上下文压缩机制。
  - 更新前：/compact 以轮数作为门槛，工具调用密集的少轮会话即使已塞满上下文也会被拒绝压缩；设置页的压缩水位滑块不生效。
  - 更新后：压缩判据改为按 token 水位判断，压缩触发线、字节线与阈值全部随当前模型的上下文窗口派生；设置页「全量压缩水位」滑块恢复生效，并移除了三项从不被读取的压缩参数控件。
- 修复了泰深安装目录无法读写的问题。
  - 更新前：安装目录下的内置技能、模板与资源被访问拦截，无法查看或落盘自定义内容。
  - 更新后：安装目录读写整体放行；安装到 Program Files 时仍受系统写权限限制。

- Added "Mobile Preview" to Design Studio.
  - Before: Design prototypes could only be viewed within desktop windows, failing to replicate touch-screen tap and swipe experiences on mobile devices.
  - Now: Click "Mobile Preview" on the top action bar to generate a QR code, connect your phone to the same Wi-Fi, and scan to open the prototype, supporting page transitions, overlays, and animations; the preview server listens only on local network addresses and rejects non-LAN requests.
  - Located on the top action bar of Design Canvas.
- Added native browser download handling and save location settings.
  - Before: Web downloads lacked a unified save flow and location controls.
  - Now: Downloads connect to the system native save dialog, defaulting to the system Downloads folder with sanitized filenames; does not automatically open or execute downloaded files; the browser toolbar adds a download settings menu with three modes: "Ask every time / Last used location / Specified folder", persisting across restarts.
  - Defaults to "Ask every time" initially; browser panels and canvas windows share the same configuration.
- Improved the Design Studio asset library.
  - Before: Saved assets and templates did not package Design Tokens dependencies, losing theme cascades across documents; page templates did not preserve device frames.
  - Now: Automatically collects and packages referenced semantic tokens and device presets/frames upon saving, keeping theme switching and device shells intact; user-created assets are pinned to the top of the panel and support renaming.
- Improved the context compaction mechanism.
  - Before: /compact used conversation round count as a prerequisite, rejecting compaction even when tool-heavy sessions filled the context window; the compaction watermark slider in settings had no effect.
  - Now: Compaction decisions are based on token watermarks, with triggers, byte limits, and thresholds derived dynamically from the current model's context window; the "Full compaction watermark" slider in settings is functional again, and three unused compaction controls have been removed.
- Fixed an issue where Taishen's installation directory could not be read or written.
  - Before: Built-in skills, templates, and resources under the installation directory were intercepted by access guards, preventing users from viewing or persisting custom content.
  - Now: Both read and write operations in Taishen's installation directory are allowed; installations in Program Files remain subject to operating system write permissions.

###v1.7.8

- 重大更新，泰案画布家族迎来自主升维的 Design 设计画布 V2（Design Studio V2）。
  - 更新前：设计画布主要偏向轻量线框生成，缺少专业矢量图形表现力、布尔运算与工程交付能力。
  - 更新后：全面升级为专业级矢量设计工作台。新增遮罩与蒙版系统、背景磨砂玻璃、内阴影与单边描边；支持矢量布尔运算（并集/减去/交集/排除）、智能参考线与 Alt 间距测距；引入三层类型化 Design Tokens 设计系统；支持导出真实矢量 SVG、Tailwind CSS 与 React JSX 代码，以及 Play Mode 原型交互演示；打通视口截帧多模态审美自检、原位主体一键抠图与截图逆向转译设计稿。
  - 入口位于泰案画布「新建-设计画布」，交互与样式面板随画布默认启用。
- 优化了记忆系统的配额管理与索引注入机制。
  - 更新前：记忆索引缺少类型配额约束，条目增多后易被次要记录挤占，长索引偶发截断残缺。
  - 更新后：记忆注入采用类型配额制，优先保障用户约定与核心身份信息，全面打通用户偏好（preference）注入链路；大幅放宽索引视图容量上限，彻底解决长索引截断；优化了中文分词与记忆检索排序。
- 优化了用户自建工具的签名校验与防护。
  - 更新前：用户自建工具若误用单参数签名，调用 ID 会被误认成参数，导致入参静默丢失且无报错。
  - 更新后：加载工具时增加严格的签名校验，发现不合规的单参写法主动拦截并提示标准格式，消除静默失效隐患。
- 优化了底层网络请求的长连接保活机制。
  - 网络请求保活超时从 4 秒提升至 60 秒，显著降低高频请求与长任务交互时的重复建连开销。

- Major update: Tai An canvas family welcomes the upgraded Design Studio V2.
  - Before: The Design canvas focused primarily on lightweight wireframe generation, lacking professional vector graphic styling, boolean operations, and production code delivery.
  - Now: Fully upgraded to a professional vector design studio. Added mask and clip path systems, background backdrop blur, inner shadow, and individual single-side strokes; supports vector boolean operations (union/subtract/intersect/exclude), smart guides, and Alt-distance measurement; introduces a three-tier typed Design Tokens system; supports exporting real vector SVG, Tailwind CSS, and React JSX code, alongside Play Mode prototype interaction previews; integrates viewport capture multimodal visual inspection, in-place subject matting, and vision-to-design screenshot reverse translation.
  - Located in Tai An Canvas → New → Design Canvas; interaction and property panels are enabled by default with the canvas.
- Improved quota management and index injection in the memory system.
  - Before: Memory index injection lacked type quota constraints, easily becoming crowded by secondary records as items grew, with occasional truncation on long indexes.
  - Now: Memory injection adopts a type quota system, prioritizing user conventions and core identity facts while fully connecting the user preference injection pipeline; significantly expands the index view capacity limit, resolving long index truncation; optimizes Chinese word segmentation and memory retrieval ranking.
- Improved signature validation and protection for custom user tools.
  - Before: If a custom tool mistakenly used a single-parameter signature, the runtime treated the tool call ID as the parameters object, causing arguments to be silently lost without errors.
  - Now: Enforces strict signature validation when loading tools, actively intercepting non-compliant single-parameter signatures and displaying standard format hints to prevent silent parameter loss.
- Improved keep-alive timeout for underlying network requests.
  - Network request keep-alive timeout increased from 4 seconds to 60 seconds, significantly reducing connection handshake overhead and network jitter during high-frequency calls and long-running tasks.

###v1.7.7

- 重大更新，Google 订阅支持多账号管理与一键切换。
  - 更新前：Google 订阅只能保持单个账号登录，额度用尽或切换账号需要先退出再重新登录。
  - 更新后：支持多账号凭据存档与一键切换，切号即时生效无需重启；设置页提供卡片化账号列表，展示各账号的额度快照与批次进度，并支持单个账号移除。
  - 入口位于「设置-模型配置-Google 订阅」。
- 重大更新，泰案画布家族新增 Image Studio 图像创作工作台。
  - 更新前：AI 生图主要依赖对话流中的文字与图片卡片交互，缺乏专门的生图操作与版本管理界面。
  - 更新后：提供集参数配置、生成画布、参考图输入、历史版本对比于一体的三栏工作台；支持文生图与图生图参考图输入，生图任务全生命周期打通，结果跨重启持久化保存。
  - 入口位于泰案画布「新建-生图画布」。
- 重大更新，系统提示词与工具结构实施全量手册化减重。
  - 更新前：大量工具使用规范与画布操作说明常驻在系统提示词与工具说明中，挤占上下文并增加每轮 Token 消耗。
  - 更新后：建立核心工作手册体系，15 个领域专有工具与系统工具说明全面精简，转为精细化手册索引；首轮冷启动及后续每轮对话净节省约 15,000 tokens，提升了模型聚焦度与响应效率。
- 新增内置技能「ai-video-preproduction」（AI 视频视听前期筹备）。
  - 为 AI 视频与短片创作提供前期工作流底座，支持剧本节拍拆解、六层分镜设计、空间调度、资产审阅返修以及可重现的视听筹备包导出。
- 优化了调色画布本地视觉模型的下载与管理。
  - 模型管理浮层新增「打开模型目录」入口与离线放置说明，模型清单接入 GitHub Release 第三级镜像兜底源；重构了下载超时与任务排队保护，避免首次大模型下载被误杀中断。
- 优化了部分界面主题的视觉质感。
  - 调整了护眼绿（eyecare）与深海（deepsea）等主题的层级色彩，优化了亮色主题的高饱和度表现，提升长时间阅读舒适度。
- 修复了第三方模型在工具调用返回后偶发中断停住（空 turn 假死）的问题。
- 修复了 Windows 平台下文件搜索（glob）路径模式偶尔失效的问题。
- 修复了冷启动与历史继承会话中偶发出现伪造工具调用格式文本的问题。
- 修复了后台任务监控（monitor）在 Windows 环境下工作目录绑定异常的问题。

- Major update: Google subscription now supports multi-account management with one-click switching.
  - Before: Google subscription only allowed a single account sign-in; switching accounts or running out of quota required signing out and signing back in.
  - Now: supports multi-account credential archiving and instant one-click switching without restarting; the settings page provides a card-based account list showing quota snapshots and batch progress, along with individual account removal.
  - Located in Settings → Model Configuration → Google.
- Major update: Tai An canvas welcomes a new member — Image Studio creative workspace.
  - Before: AI image generation relied mainly on text and image cards in chat streams, lacking a dedicated creation and version management workspace.
  - Now: provides a three-column workspace integrating parameter setup, generation canvas, reference image input, and version comparison; supports text-to-image and image-to-image reference routing with persistent cross-restart storage.
  - Located in Tai An Canvas → New → Image Studio Canvas.
- Major update: system prompt and tool schema slimming via comprehensive manual architecture.
  - Before: extensive tool usage rules and canvas guidelines resided continuously in the system prompt and tool schemas, consuming context budget and increasing per-turn token usage.
  - Now: established a core workspace manual system, condensing 15 domain and system tool schemas into fine-grained manual indexes; saves ~15,000 tokens across cold start and subsequent conversation turns, improving model focus and responsiveness.
- Added built-in skill "ai-video-preproduction" (AI Video Audiovisual Pre-production).
  - Provides a pre-production workflow foundation for AI video and short film creation, covering screenplay beat breakdown, six-layer storyboard design, spatial staging, asset review/repair, and reproducible audiovisual pre-production package export.
- Improved local vision model downloading and management in the Color canvas.
  - The model management modal adds an "Open model directory" button and offline placement guide, with model manifests connected to a third-tier GitHub Release mirror fallback; reworked download timeout and queue protection to prevent first-time large model downloads from being killed prematurely.
- Improved visual quality across UI themes.
  - Tuned hierarchical contrast for eyecare and deepsea themes, and smoothed high-saturation colors in light themes for enhanced long-term reading comfort.
- Fixed an issue where third-party models occasionally stalled after tool calls (empty turn freeze).
- Fixed an issue where file search (glob) path patterns occasionally failed on Windows.
- Fixed occasional format poisoning of pseudo tool-call syntax during cold start and session inheritance.
- Fixed working directory binding anomalies for background task monitoring (monitor) on Windows.

###v1.7.6

- 重大更新，调色画布升级到 V3 版本。
  - 图层体系：更新前调整是一条全局链加若干区域批注，区域之间不能独立成层，也不能单独开关或调顺序；更新后采用图层栈，每层可有自己的调整链、曲线、蒙版、不透明度与混合模式，层可启用/停用、可调顺序，原图成为最底层可直接调色。
  - 图层蒙版：用矩形、椭圆、套索等形状建立，支持多部件加/减/交运算、反选、形状手柄拖动与旋转；层行显示蒙版缩略图，选中层可编辑蒙版形状、羽化或移除。
  - 本地视觉模型：新增提示分割（框选或点选目标出候选）、天空/水体/人像分割、相对深度分层、人脸检测与人脸关键点；模型输出的选区可直接转为图层蒙版。
  - 模型按需下载：模型不随安装包分发，首次使用按需下载，支持多源镜像、断点续传与字节级进度；下载后离线可用，图片不出本机。
  - 智能选取面板：在图上框选或点选 → 出候选（带缩略图与「没圈住」评分）→ 选定后建蒙版。
  - 旧文档升级：v1/v2 文档可一键升级到 v3，原有调整链与区域批注迁移为对应图层；关闭画布后可从 outputs 目录的 .color.json 重新打开。
  - 泰深侧同步打通：读写都走 v3 图层语义，区域调色改为新建带蒙版的层。

- 重大更新，新增 AI 生图能力与图片消息链路。
  - 新增 img_creator 生图子代理与 generate_image 工具，泰深可直接按描述出图。
  - 生成结果落盘到会话 outputs，在会话流里以缩略图展示，点击可在右侧面板全屏放大。
  - 支持两条订阅通道：Google（gemini-3.1-flash-image）与 Codex（gpt-image-2），都走订阅额度，不需要额外 API Key。
  - 设置页新增「生图专员」配置：选择 provider 会自动联动预设协议与模型。
  - 图片跨重启保留。

- 新增 Google 订阅 Provider，用 Google 账号订阅额度直连。
  - 该通道使用 Antigravity 的鉴权与额度接口，订阅账号需先通过 Antigravity 验证才能使用。
  - 泰深自持 OAuth 登录 Google 账号，不用 API Key；登录可取消、可重试。
  - 模型按账号可用清单展示，Gemini 系与 Claude 系分别显示图标，只提供实际存在的强度档位。
  - 额度卡显示 5 小时与 7 天两个池子的用量，临近阈值提醒。

- 新增内置浏览器登录态导入，并修复登录被拒问题。
  - 新增 browser_import_cookies：把系统浏览器的 cookie 导入内置浏览器，绕开嵌入式浏览器登录被站点拒绝的问题；支持多种导出格式自动归一化，可先 dry-run 确认。
  - 修复内置浏览器被 Google 判定为「不安全浏览器」而无法登录（补齐 UA-CH 品牌与 window.chrome 对象）。
  - 内置浏览器增加主路径广告拦截。
  - 新增内置技能 browser-login-fallback，登录被拒时给出处置路径。

- 优化了设置页的界面布局与视觉细节（表单行排版重排、控件宽度收敛、关闭入口统一为 X 与 ESC）。

- 优化了会话页的工具执行提示（执行中显示具体动作，如「阅读文件中：xxx」）。

- 优化了 Fork 子代理的上下文接力（携带完整历史与占位工具结果，避免提示词前缀缓存断裂；修正用量统计虚高）。

- 修复了以下问题。
  - Claude 通道工具调用返回 400。
  - 设置页定价与悬浮时钟的 provider 不一致。
  - 调色画布换图时若扩展名相同不刷新（v2 文档同样存在）。
  - 调色画布反选后无法取消，只能撤销。
  - 自建工具产出的文件没被收录进会话文件卡片。
  - 跨会话写文件落到错误目录。

- Major update: the color canvas is upgraded to V3.
  - Layer system: previously adjustments were one global chain plus several region annotations — regions could not be layers of their own, and could not be toggled or reordered individually. Now it uses a layer stack: each layer has its own adjustment chain, curves, mask, opacity and blend mode; layers can be enabled/disabled and reordered, and the source image is the bottom layer that can be adjusted directly.
  - Layer masks: built from rectangle, ellipse, lasso and other shapes, supporting multi-part add/subtract/intersect operations, inversion, and shape-handle dragging and rotation; the layer row shows a mask thumbnail, and the selected layer lets you edit the mask shape, feather or remove it.
  - Local vision models: added prompt segmentation (box or point on a target to get candidates), sky/water/person segmentation, relative depth layering, face detection and face landmarks; model output selections can be turned into layer masks directly.
  - On-demand model download: models are not shipped in the installer, they download on first use with multi-source mirrors, resumable transfer and byte-level progress; after download they work offline and images never leave the machine.
  - Smart selection panel: box or click on the image → candidates (with thumbnails and a "not captured" score) → pick one to create a mask.
  - Document upgrade: v1/v2 documents upgrade to v3 in one click, with existing adjustment chains and region annotations migrated into layers; after closing the canvas you can reopen the .color.json from the outputs folder.
  - Taishen side wired up: reads and writes both go through v3 layer semantics, and region color grading becomes creating a layer with a mask.

- Major update: added AI image generation and the image message pipeline.
  - Added the img_creator image-generation subagent and the generate_image tool — Taishen can generate images directly from a description.
  - Results are saved to the session outputs and shown as thumbnails in the session stream; click to view full screen in the right panel.
  - Two subscription channels are supported: Google (gemini-3.1-flash-image) and Codex (gpt-image-2), both using subscription quota with no extra API key.
  - The settings page has a new "image creator" configuration: picking a provider automatically syncs the preset protocol and model.
  - Images persist across restarts.

- Added a Google subscription provider that connects directly with a Google account's subscription quota.
  - This channel uses Antigravity's authentication and quota APIs; the subscription account must pass Antigravity verification first.
  - Taishen runs its own OAuth login for the Google account, no API key needed; login can be cancelled and retried.
  - Models are listed per what the account actually has available, with separate icons for the Gemini and Claude families, showing only the effort levels that really exist.
  - The quota card shows both the 5-hour and 7-day pools, with near-threshold reminders.

- Added browser login-state import for the built-in browser, and fixed login rejections.
  - New browser_import_cookies: import cookies from your system browser into the built-in browser, working around sign-in rejection in the embedded browser; multiple export formats are normalized automatically, with a dry run available first.
  - Fixed the built-in browser being flagged by Google as an "unsupported browser" that could not sign in (added UA-CH brands and the window.chrome object).
  - Added main-path ad blocking to the built-in browser.
  - Added the built-in browser-login-fallback skill, which lays out the diagnosis and handling path when sign-in is rejected.

- Improved the settings page layout and visual details (reworked form row layout, tightened control widths, unified the close entry as X and ESC).

- Improved tool execution hints on the session page (in-progress actions now show the specific operation, e.g. "Reading file: xxx").

- Improved context hand-off for Fork subagents (carries full history plus placeholder tool results to avoid prompt prefix cache breaks; fixed inflated usage stats).

- Fixed the following issues.
  - Tool calls on the Claude channel returned 400.
  - The provider shown in settings-page pricing and the floating clock did not match.
  - The color canvas did not refresh when swapping to an image with the same file extension (same in v2 documents).
  - Inversion in the color canvas could not be turned back off — only undo worked.
  - Files produced by custom tools were not collected into the session file card.
  - Files written across sessions landed in the wrong directory.

###v1.7.4

- 增加了调色画布的图层混合模式与曲线端点自由拖动。
  - 混合模式：全局调整与每个区域调整都能单独设置，可选 正常 / 柔光 / 叠加 / 正片叠底 / 滤色 / 强光；侧栏下拉选择，效果强度滑杆对混合模式同样生效；区域之间互不影响；导出 PSD 时保留混合模式，可在 Photoshop 里继续调整。
  - 曲线端点：黑白场端点支持横纵拖动、方向键微调与输入/输出数值编辑；图表留白保证四角端点完整可见，端点拖出输入范围时保持对应输出值、不外推。
  - 泰深侧同步打通：可通过 set-blend 设置全局或区域混合模式。

- 增加了 PPT 画布三套能力展示型内置模板（打开即改、导出沿用自身骨架）。
  - motion-keynote.pptx：25 条原生元素动画 + 8 个转场，覆盖位移 / 淡入 / 擦除 / 旋转 / 缩放与路径位移。
  - data-narrative.pptx：5 张原生图表——柱 + 折线次坐标轴组合图、堆积柱、雷达、散点、气泡。
  - visual-lab.pptx：178 形状取样、三维格式与柔化边缘、完整轮廓、渐变与图案填充、39 种艺术字取样、图片圆形 / 六边形裁剪。

- 增加了会话页对自建工具文件改动的 diff 展示。
  - 更新前：只有内置的 write_file / edit_file 会在会话页显示 diff，自建工具改了文件看不到变化。
  - 更新后：编辑类自建工具也会显示 diff 块；超大的 diff 有展示防线，不阻塞会话。

- Added layer blend modes and free-draggable curve endpoints to the color canvas.
  - Blend modes: global adjustments and each region adjustment can set their own mode — normal / soft light / overlay / multiply / screen / hard light; picked from a dropdown in the sidebar, the effect-strength slider applies to blend modes as well, regions do not affect each other, and the mode is preserved on PSD export so it can be adjusted further in Photoshop.
  - Curve endpoints: the black and white point endpoints support horizontal and vertical dragging, arrow-key nudging, and input/output value editing; chart padding keeps all four corner endpoints fully visible, and an endpoint dragged outside the input range holds the matching output value instead of extrapolating.
  - The Taishen side is wired up too: blend modes for global or region scope can be set via set-blend.

- Added three capability-showcase built-in templates to the PPT canvas (open and edit directly; export keeps the template’s own skeleton).
  - motion-keynote.pptx: 25 native element animations + 8 transitions, covering motion, fade, wipe, spin, scale and path movement.
  - data-narrative.pptx: 5 native charts — bar + line combo with a secondary axis, stacked bar, radar, scatter and bubble.
  - visual-lab.pptx: 178 shape samples, 3D format and soft edges, full outlines, gradients and pattern fills, 39 WordArt samples, and circular / hexagonal picture cropping.

- Added diff display for file changes made by custom tools on the session page.
  - Before: only the built-in write_file / edit_file showed diffs on the session page, so file changes made by custom tools were invisible.
  - Now: editing-type custom tools show diff blocks as well; oversized diffs have a display guard so they do not block the session.

###v1.7.3

- 重大更新，PPT 画布支持原生转场与动画，同时补齐了一大批形状、效果与图表能力。
  - 转场与动画：打开已有的 PPT，转场和动画会被原样识别，可在画布上编辑并跟着导出。右侧新增动画面板，转场与元素动画按页列出，可增删、调顺序、改时长与触发方式；支持预览放映（含进入页转场、失焦自动暂停、自动换页与点击换页开关）。
    - 更新前：动画是看不见也改不了的盲区，动过内容的页面导出后效果可能丢失。
    - 更新后：导出按「保持 / 补丁 / 重写」分别处理，无法保真的页面会明确提示，而不是静默丢弃。
    - 支持范围：转场 cut / cover / pull、遮罩族（blinds / checker / comb / diamond / split / wheel）、几何变换（zoom / doors）、window / conveyor；元素动画支持路径位移、缩放、颜色 / 字体 / 字号与复合。逐字逐段构建与 Morph 未开放。
  - 形状与文本效果：预设形状开放面从 30 种扩到 178 种；新增三维格式（旋转与厚度）、柔化边缘、完整轮廓（虚线 / 端点 / 连接 / 箭头）；渐变支持变体与路径族（线性 / 径向 / 矩形 / 形状），新增 54 种图案填充，图片支持拉伸 / 平铺两种填充方式。
  - 艺术字：39 种文字包络预设，属性面板逐项标注「可预览 / 近似 / 需导出后查看」，不隐藏也不误导。图片艺术效果链（模糊 / 纹理化等）能读取并在面板展示，改效果链仍需在 PowerPoint 完成。
  - 图表：可插入类型扩到 13 种（雷达 / 散点 / 气泡 / 曲面 / 组合图 + 次坐标轴等），多系列图可在面板直接「加系列」；改动数据后导出保持原生图表（可在 PowerPoint 里继续改数据），不再降级成图片；支持瀑布图 / 漏斗图（chartEx）的解析、渲染与回写。
  - 编辑交互：连接线端点可拖拽吸附到形状连接点（拖到空白处解绑）、对象对齐分布工具条、元素级与文本级超链接、多级段落编号与缩进、把本页图片一键设为页面背景。

- 重大更新，调色画布升级到 v2 蒙版引擎——区域选区从单一形状变成可组合的复合蒙版，并新增曲线调色。
  - 更新前：一个区域批注只能是一种形状，想做「框选后挖掉一角」没有入口。
  - 更新后：一个区域可叠加多个形状（并集 / 相减 / 相交），画布上按住 Alt 拖动即可挖空；侧栏可查看每个形状、单独改羽化；叠加预览支持黑白灰度与过渡带轮廓两种显示。
  - 新增曲线调色：全局曲线 + 每个区域的独立曲线，控制点拖动实时预览。
  - 新增全局效果强度滑杆与「原图比例」叠加对比（第 4 种对比模式）。
  - 新建调色文档直接产出 v2，旧文档可在画布内一键升级，升级失败会给出具体原因。
  - GPU 加速覆盖组合蒙版 / 曲线 / 局部光；GPU 不可用时自动回落 CPU 并在界面说明。
  - 泰深侧通道同步补齐：可自建 / 删除选区、撤销与重做、导入图片、导出 PNG / PSD；批量调色也支持全局曲线。

- 增加了 A-Stocks 市场全景页的实时消息区。
  - 更新前：市场消息要靠对话里主动拉取，盘中即时性丢失。
  - 更新后：全景页内嵌消息流，60 分钟窗口持续滚动，重复消息按指纹去重，条目可点击「问 AI」。
  - 采集源为财联社 / 东财 / 腾讯三路；泰深可自行启停采集，并写入关心的订阅条件。

- 增加了泰深内置的 Python 与 uv 运行时——打包版自带，开箱即可跑 Python 系 MCP。
  - 更新前：uvx 托管的 MCP 和 Python 脚本依赖用户自己装环境，没装就用不了。
  - 更新后：安装包自带 uv 与 Python 3.12，MCP 的 uv / uvx / python 命令自动改写为内置绝对路径，首次冷启动有超时预算与提示。
  - 用户自己的环境优先，内置只作兜底：不写 PATH、不设环境变量，终端画布零注入。

- 增加了定时任务的批量管理与泰深自主清理。
  - 定时任务页新增「进行中 / 全部 / 已完成」三个页签，一次性任务执行完自动归档；批量模式可多选删除。
  - 泰深可通过 purge 清理已完成的定时任务，支持先预演清单再删除。

- 增加了 Google Gemini 原生协议支持（直接走 Gemini API，修复工具调用回喂 400）。

- 增加了 AI 约定文件的用户级全局来源：除项目根目录外，`~/.claude` 与 `~/.codex` 下的约定文件也会作为最低优先级上下文注入。

- 优化了图片载荷：超大图片进入对话前先压缩，超出预算的会话图片会被裁剪，遇到 413 按会话恢复而不是整轮失败。
- 优化了悬浮时钟的高峰 / 低谷判断，改为跟随设置里的配置，周末不再算作高峰。

- 修复了界面里 70 处占位符原样显示的问题（回收站时间 / 条数等）。
- 修复了 monitor 在 Windows 下带引号的命令可能失败或静默错执行。
- 修复了设置页删除模型后聊天框里仍显示的问题。
- 修复了经验封装任务每轮重复生成、后台唤醒完成通知重复推送。
- 修复了定时任务页「已完成」页签恒空、MCP 详情页禁用状态显示原始占位符。
- 修复了调色画布 GPU 开关关闭再打开后永久退回 CPU。
- 修复了滚动条鼠标靠近变粗时的内容重排抖动。

- Major update: the PPT canvas now supports native transitions and animations, along with a large batch of new shape, effect and chart capabilities.
  - Transitions and animations: transitions and animations in existing decks are recognized as-is, editable on the canvas, and preserved on export. A new animation panel on the right lists transitions and per-slide element animations, where you can add, remove, reorder, and change duration and trigger; preview playback is supported (including the entry transition, auto-pause on focus loss, and auto-advance / click-to-advance toggles).
    - Before: animations were an invisible, uneditable blind spot, and pages whose content you edited could lose their effects on export.
    - Now: export handles each page as keep / patch / rewrite, and pages that cannot be preserved faithfully are reported explicitly instead of being silently dropped.
    - Supported: transitions cut / cover / pull, mask family (blinds / checker / comb / diamond / split / wheel), geometric transforms (zoom / doors), window / conveyor; element animations include path motion, scaling, color / font / font-size, and combinations. Per-character / per-paragraph build and Morph are not open.
  - Shapes and text effects: the open set of preset shapes grew from 30 to 178; added 3D format (rotation and depth), soft edges, and full outlines (dash / caps / joins / arrowheads); gradients support variants and path families (linear / radial / rectangular / shape), 54 pattern fills are available, and pictures support both stretch and tile fills.
  - WordArt: 39 text-warp presets, each labeled in the properties panel as "previewable / approximate / visible after export" — nothing hidden and nothing misleading. Picture artistic-effect chains (blur / texturize and others) can be read and shown in the panel; editing the chain still happens in PowerPoint.
  - Charts: insertable chart types expanded to 13 (radar / scatter / bubble / surface / combo with secondary axis, and more), and multi-series charts can add a series directly in the panel; after editing data the export stays a native chart (still editable in PowerPoint) instead of degrading to an image; waterfall and funnel (chartEx) are parsed, rendered and written back.
  - Editing: connection lines can be dragged to snap onto shape connection sites (drag to empty space to unbind), an align-and-distribute toolbar, element-level and text-level hyperlinks, multi-level paragraph numbering and indentation, and one-click "set this page's picture as the page background".

- Major update: the color canvas moves to a v2 mask engine — a region goes from a single shape to a composable composite mask — and adds curve grading.
  - Before: a region annotation could only be one shape, and there was no way to "select an area and carve a corner out of it".
  - Now: one region can stack multiple shapes (union / subtract / intersect); hold Alt and drag on the canvas to carve a hole; the sidebar lists each shape and lets you adjust its feather individually; the mask overlay previews in monochrome grayscale or transition contours.
  - New curve grading: a global curve plus an independent curve per region, with live preview while dragging control points.
  - New global effect-strength slider and an "original opacity" overlay compare (the 4th compare mode).
  - New color documents are created as v2 directly; existing documents can be upgraded in one click inside the canvas, and a failed upgrade states the specific reason.
  - GPU acceleration now covers composite masks / curves / local light; when the GPU is unavailable it falls back to CPU and says so in the UI.
  - The Taishen-side channels are filled in as well: create / delete selections, undo and redo, import an image, export PNG / PSD; batch color also supports global curves.

- Added a live news feed to the A-Stocks market panorama page.
  - Before: market news had to be pulled on demand from the conversation, losing intraday immediacy.
  - Now: the panorama page embeds a message stream with a rolling 60-minute window, duplicates removed by fingerprint, and entries clickable to "ask AI".
  - Sources are CLS / Eastmoney / Tencent; Taishen can start and stop collection on its own and record the conditions you care about.

- Added bundled Python and uv runtimes — the packaged app ships with them, so Python-based MCP servers work out of the box.
  - Before: uvx-hosted MCP servers and Python scripts depended on your own environment; without one they simply did not run.
  - Now: the installer bundles uv and Python 3.12; the uv / uvx / python commands used by MCP are rewritten to the bundled absolute paths, with a timeout budget and a notice on the first cold start.
  - Your own environment takes priority and the bundled one is only a fallback: no PATH writes, no environment variables, and zero injection in the terminal canvas.

- Added batch management and self-cleanup for scheduled tasks.
  - The scheduled-tasks page now has "Active / All / Completed" tabs, one-off tasks are archived automatically after they run, and batch mode lets you delete several at once.
  - Taishen can clean up completed scheduled tasks through purge, with a dry-run listing before deletion.

- Added native Google Gemini protocol support (calling the Gemini API directly, fixing the 400 error when tool results are fed back).

- Added a user-level global source for AI convention files: besides the project root, convention files under `~/.claude` and `~/.codex` are injected as the lowest-priority context.

- Improved image payloads: oversized images are compressed before entering a conversation, images beyond the session budget are cropped, and a 413 is recovered per session instead of failing the whole turn.
- Improved the floating clock's peak / off-peak judgement to follow the settings, and weekends no longer count as peak.

- Fixed 70 places in the UI where raw placeholders were displayed instead of values (recycle-bin times, counts, and more).
- Fixed monitor commands with quotes possibly failing or being silently mis-executed on Windows.
- Fixed models deleted on the settings page still showing up in the chat box.
- Fixed experience-encapsulation tasks being regenerated every round, and duplicate wake-up completion notices.
- Fixed the scheduled-tasks "Completed" tab always being empty, and the MCP details page showing raw placeholders for disabled states.
- Fixed the color canvas permanently falling back to CPU after turning the GPU toggle off and on again.
- Fixed content reflow jitter when the scrollbar thickens as the mouse approaches.

###v1.7.2

- 增加了 Google Gemini（Antigravity）订阅的接入，可以用 Google AI Pro / Ultra 订阅额度跑泰深会话。此功能目前为实验性。
  - 与 Codex 不同：泰深是通过调用 antigravity CLI（agy）实现的，使用前需要你先自行安装好 AGY CLI 并完成登录。
  - 订阅验证完全走 AGY CLI 自己的流程（即 Google 的验证服务），泰深不接触你的登录凭证；请自备网络环境。
  - 设置页新增一处开关：开启后泰深强制 agy 遵循泰深约束、使用泰深工具箱（推理走订阅额度，历史、落盘、工具执行都留在泰深这一侧）；关闭则完全还原 agy 原状。实测 agy 仍会自主使用自己的工具或命令——thinking 与工具调用执行可能是黑箱。
  - agy 的工具动作会显示在会话页（工具卡片 + 改动 diff；agy 只给路径、不给正文，所以 diff 呈全文新增）。
  - 模型列表按族折叠：同一模型的低 / 中 / 高推理强度合成一条，推理强度在聊天框选择。
  - 给 agy 发图片时，泰深会把图片落盘到工作目录并告知路径，由 agy 自己读取。
  - 备注：此实验性功能使用有一丢丢技术经验要求，非专业人士建议谨慎尝试。
- 增加了 Codex 额度预警与停手交接。
  - 更新前：订阅额度耗尽直接撞墙，跑一半的长任务就断在那里。
  - 更新后：额度接近用尽时给泰深一条软提示——可以继续推进当前任务，但不要开新的长链条，并优先把进度写成交接（写进回复正文或落成文件）。
  - 两级提醒（预警 / 紧急），设置页 Codex 模型行可开关、调阈值、恢复默认。
  - 这是软提示不是硬刹车，泰深不会被强制中断。
- 优化了冷启动首轮开销：系统提示词里三处随运行状态漂移的内容（MCP 连接状态段、记忆索引的时间戳行、经验封装待办队列）移出或删除，重启后第一次请求不再整段重算。
- 优化了仪表盘时钟的渲染开销：拖尾分档批量绘制，空闲时不挂动画帧。
- 修复了 /status 显示全局默认模型而不是当前会话模型，顺带修掉表头乱码。
- 修复了通知重复投递：monitor 通知统一为「队列正文 + 敲门」，后台子代理失败通知去重，完成通知的去重粒度从「会话终身」收回到「一轮」。
- 修复了内置浏览器在单页应用站点内跳转后，地址栏 URL 停在旧地址。

- Added Google Gemini (Antigravity) subscription support: Taishen sessions can run on your Google AI Pro / Ultra subscription. This feature is experimental for now.
  - Unlike Codex, Taishen drives it by calling the antigravity CLI (agy), so you need to install AGY CLI and sign in yourself first.
  - The subscription verification runs entirely through AGY CLI's own flow (that is, Google's verification service), and Taishen never touches your credentials. Please prepare your own network environment.
  - A new toggle on the settings page: when it is on, Taishen requires agy to follow Taishen's constraints and use Taishen's toolbox (inference runs on the subscription while history, file writes and tool execution stay on Taishen's side); when it is off, agy is fully restored to its previous behavior. In practice agy still uses its own tools or commands at times — its thinking and tool execution can be a black box.
  - agy's tool actions are shown on the session page (tool cards plus change diffs; agy only provides paths, not content, so a diff appears as an all-new file).
  - Models are folded by family: the low / medium / high reasoning variants of the same model become one entry, and the level is picked in the chat box.
  - When you send an image to agy, Taishen saves it to the working directory and tells agy the path, so agy can read it itself.
  - Note: this experimental feature takes a bit of technical experience; non-technical users are advised to proceed with caution.
- Added quota warnings and hand-off for Codex.
  - Before: running out of subscription quota hit a hard wall, and a long task died halfway.
  - Now: when the quota gets low, Taishen receives a soft nudge — it may keep pushing the current task, but should not start new long chains, and should hand off progress first (in the reply or as a file).
  - Two levels of alerts (warning / urgent); the Codex model row on the settings page has a toggle, thresholds, and a reset to defaults.
  - It is a soft reminder, not a hard brake — Taishen is never force-stopped.
- Improved the first-request cost after a cold start: three pieces of system-prompt content that drifted with runtime state (the MCP connection-status section, the timestamp line of the memory index, and the pending experience-encapsulation queue) were moved out or removed, so the first request after a restart no longer recomputes the whole prefix.
- Improved the rendering cost of the dashboard clock: batched trail drawing by grade, and no animation frame is scheduled while idle.
- Fixed /status showing the global default model instead of the session model, along with garbled table headers.
- Fixed duplicate notifications: monitor notices now go through "queue body + knock", failed background-subagent notices are deduplicated, and the dedup window for completion notices was narrowed from "lifetime of the session" back to "one round".
- Fixed the built-in browser's address bar keeping a stale URL after in-page navigation on single-page sites.

###v1.7.1

- 增加了 Codex 的「Fast 加速」开关，开启后泰深按 priority 档位请求。
  - 设置页按模型配置默认值，聊天框的开关只覆盖当前会话；仅 Codex 模型显示。
  - 开关亮起代表「已请求 Fast」，不代表服务端已经采纳。
- 增加了 Codex 订阅额度卡片，显示剩余额度窗口和重置时间。
  - 仅在 Codex 会话显示，此时隐藏本地会话预算卡。
  - 取数失败安静降级，不阻塞对话、不弹窗。
- 「设计」画布的外框升级为可加载的外框库。
  - 更新前：外框是内置封闭的几种，只能在那几个里选。
  - 更新后：外框可保存、套用、删除，支持参数化、节点树、SVG 素材三种做法。
  - 支持导入导出分享文件，同名不覆盖已有；泰深也能直接调用。
- 优化了会话页性能：输入不再触发整页重渲染，历史消息不再每秒重渲染，会话状态上限从 50 提到 150。
- 优化了后台任务与子代理的通知：完成通知改走队列，不再多一轮；子代理结果不再返回两次；重启后遗留任务改为被动入队。
- 校正了「上下文窗口 256K」档位为 262144（256×1024），存量配置自动归一化。
- 修复了推理强度不跟随模型的问题：换模型时按目标模型的配置重取，全局偏好不再压住设置页配置。
- 修复了「设计」画布 SVG 外框不渲染的问题，外框面板打开时会刷新库。
- 修复了 PPT 图表改数据后导出被降级成图片、文本框被强制裁切的问题。
- 修复了命令工具中后台任务状态查询静默失效的问题。

- Added a "Fast" toggle for Codex; when on, Taishen requests the priority service tier.
  - The settings page sets the default per model, while the toggle in the chat box only overrides the current session; shown for Codex models only.
  - A lit toggle means the request was sent as Fast — it does not mean the server accepted it.
- Added a Codex subscription quota card showing the remaining quota windows and their reset times.
  - Shown only in Codex sessions, where the local session budget card is hidden instead.
  - If the fetch fails it degrades quietly, without blocking the conversation or popping an error.
- Upgraded the design canvas frame from a few built-in shapes to a loadable frame library.
  - Before: frames were a closed built-in set, and you could only pick among those.
  - Now: frames can be saved, applied and deleted, in three forms — parametric, node tree, and SVG asset.
  - Import and export are supported through a shareable file; same-name frames do not overwrite existing ones, and Taishen can call the same import/export directly.
- Improved session page performance: typing no longer re-renders the whole page, history rows no longer re-render every second, and the session state limit went from 50 to 150.
- Improved background task and subagent notifications: completion notices now go through a queue without an extra round, subagent results are no longer returned twice, and leftover tasks after a restart are enqueued passively.
- Corrected the "256K context window" preset to 262144 (256×1024), with existing settings normalized automatically.
- Fixed the reasoning effort not following the model: switching models now re-reads the setting from the target model, and the global preference no longer overrides the settings page.
- Fixed the design canvas not rendering SVG frames, and the frame panel now refreshes the library when opened.
- Fixed PPT charts being downgraded to images on export after editing their data, and text boxes being force-clipped.
- Fixed a silent failure in background task status queries in the command tool.

###v1.7.0

- 重大更新，增加了「桌面自动化」——泰深可以看你的屏幕，并在你授权的范围里操作其他应用，此项暂时属于实验性更新。
  - 更新前：泰深只能在自己的窗口和文件里活动。要在微信、浏览器这类软件里做的事，它只能一步步告诉你点哪。
  - 更新后：在泰案里打开「桌面画布」，选中一个窗口后泰深可以持续观察它；画面有变化时自动醒来分析，也可以按你的要求写草稿、滚动、切换会话。
  - 三层授权彼此独立：监控区（泰深能看哪一块）、上传授权（哪些画面可以交给模型）、操作授权（能落在哪里）。没有授权的区域，泰深既看不到也动不了。
  - 入口：泰案 → 桌面画布。首次使用需选窗口、框出监控区、在授权面板圈出输入框/列表/内容区并保存权限。
  - 桌面画布的区域管理：
    - 预览上的区域框带序号，授权面板按同一套序号授权，两边口径一致。
    - 按应用记住监控范围：对同一个应用再次启动观察时直接套用上次的区域，仍可随时调整。
    - 窗口缩放或移动后，监控区与授权区自动跟随（保持四周边距），不再失效重画。
    - 区域可单独暂停/恢复，暂停中的区域在框内显示徽标，期间不产生画面事件。
  - 「AI 提议区域」：泰深取一张窗口画面，给出建议的监控区与授权区，由你在画布上确认后生效。
   - 取帧每分钟最多 3 次，且需要你在画布上先开启「AI 提议取帧」许可（默认关闭）。
  - 桌面动作扩展为六种：写草稿、发送消息、滚动、切换会话、关闭弹层、请求用户介入。
    - 多个动作可以在一次调用里串起来执行（如「滚动找到某人 → 切过去 → 写草稿」）。
    - 发送消息属于提交类动作，默认逐次确认；未获批准时泰深不会写入任何输入。
  - 桌面操作的安全护栏：
    - 每个动作都要带上它依据的那一帧画面与区域；画面或窗口几何在之后变化过，动作直接被拒并要求重新观察。
    - 授权区域与规则由你确认后才生效，泰深不能给自己授权。
    - 画布上有紧急停止入口；动作进行中你在目标窗口使用键鼠，观察会自动暂停。
    - 出站文本先过本地敏感信息扫描：私钥、凭据类直接拒绝，账号密码、卡号类强制回到人工确认。
- 泰深系统提示词的行为引导再次加强。
 - 增加了「上下文校准」：泰深在长任务中会根据对话内容自我校准方向，减少越走越偏。
 - 加固了「编排」概念：处理复杂需求前，泰深会先做一次自我编排（形态、处境、编排、风险、验收），方向性选择仍会弹窗和你确认。
- 优化了 MCP 连接：改为并行建连，消除会话冷启动时约 8 秒的前台无响应。
- 优化了长命令的等待与超时：
  - timeout 参数此前未真正生效，现在生效；静默超时会明确终止并给出可操作的参数建议。
  - 后台等待改为事件驱动（此前「最多等 N 秒」被实现成「固定等满 N 秒」）。
  - 失败回显补上命令输出，退出码语义修正。
  - 后台任务支持跨重启恢复。
- 优化了项目地图的注入容量：单次上限从 1850 字符提升到 3000，并按「整节装入 → 节内截断 → 整节丢弃」三级降级，大型项目也能完整装入。
- 修复了交互式弹窗与浮层的位置：现在锚定会话区，折叠侧栏后不再相对聊天框偏右，遮罩圆角跟随会话卡片。
- 修复了子代理报告的读取：报告预算放宽到 20000 token，完整的报告不再被误判为「疑似截断」而让泰深多读一轮。
- 修复了数据库查询与 MCP 的稳定性问题：查询守卫加固（避免全表聚合冻结界面）、MCP 连接重入保护。
- 修复了带桌面观察来源标记的内容进入长期记忆的问题——这类内容不再写入长期记忆。

- Major update: added "desktop automation" — Taishen can see your screen and operate other applications within the scope you authorize. This feature is currently experimental.
  - Before: Taishen could only move within its own windows and files. For anything that had to be done in apps like WeChat or a browser, it could only tell you, step by step, where to click.
  - Now: open the "desktop canvas" in Tai An and pick a window, and Taishen watches it continuously; when the picture changes it wakes up on its own to analyze it, and it can also write drafts, scroll and switch chats on your request.
  - The three authorizations are independent of each other: monitoring area (which part Taishen can see), upload authorization (which areas may be handed to the model), and operation authorization (where it may land). Without authorization, Taishen can neither see nor touch an area.
  - Entry: Tai An → desktop canvas. On first use, pick a window, frame the monitoring area, circle the input box / list / content area in the authorization panel, and save the permissions.
  - Area management on the desktop canvas:
    - Area boxes on the preview carry numbers, and the authorization panel grants by the same numbers — one consistent numbering on both sides.
    - Monitoring ranges are remembered per application: starting observation on the same app again applies the previous areas directly, and you can still adjust them at any time.
    - When a window is resized or moved, the monitoring and authorization areas follow automatically (keeping their margins), instead of going invalid and having to be redrawn.
    - Areas can be paused / resumed individually; a paused area shows a badge inside its box and produces no screen events while paused.
  - "AI-proposed areas": Taishen takes one picture of the window and proposes a monitoring area and authorization areas, which take effect only after you confirm them on the canvas.
   - Capturing a frame is limited to 3 times per minute, and requires that you first turn on the "AI proposal capture" permission on the canvas (off by default).
  - Desktop actions expanded to six: write draft, send message, scroll, switch chat, dismiss overlay, and request user help.
    - Several actions can be chained within a single call (for example, "scroll to find someone → switch to them → write a draft").
    - Sending a message counts as a submitting action and is confirmed each time by default; until it is approved, Taishen writes no input at all.
  - Safety guardrails for desktop operations:
    - Every action must carry the frame and area it is based on; if the picture or the window geometry changed afterwards, the action is rejected outright and observation has to be redone.
    - Authorization areas and rules take effect only after you confirm them — Taishen cannot authorize itself.
    - The canvas has an emergency stop entry; if you use the keyboard or mouse in the target window while an action is running, observation pauses automatically.
    - Outbound text is first scanned locally for sensitive information: private keys and credentials are rejected outright, while passwords and card numbers force a return to manual confirmation.
- Taishen's system-prompt behavioral guidance has been strengthened again.
 - Added "context calibration": during long tasks, Taishen calibrates its own direction from the conversation, so it drifts off course less often.
 - Reinforced the "orchestration" concept: before handling a complex request, Taishen first runs a self-orchestration pass (form, situation, orchestration, risk, acceptance), while directional choices still come to you as a confirmation dialog.
- Improved MCP connections: they are now established in parallel, removing about 8 seconds of unresponsive foreground during session cold start.
- Improved waiting and timeouts for long commands:
  - The timeout parameter did not actually take effect before and now does; a silent timeout is terminated explicitly with actionable parameter suggestions.
  - Background waiting is now event-driven (it used to implement "wait at most N seconds" as "wait the full N seconds").
  - Failure output now includes the command's output, and the exit-code semantics were corrected.
  - Background tasks now survive a restart.
- Improved the injection capacity of the project map: the per-turn limit went from 1850 to 3000 characters, with a three-level fallback (whole section → truncate within section → drop the section), so maps of large projects fit in completely.
- Fixed the position of interactive dialogs and floating layers: they now anchor to the session area, no longer sit to the right of the chat box after the sidebar is collapsed, and their mask corners follow the session card.
- Fixed reading of subagent reports: the report budget was raised to 20,000 tokens, so a complete report is no longer misjudged as "possibly truncated" and read an extra round.
- Fixed stability issues in database queries and MCP: the query guard was hardened (so a full-table aggregate no longer freezes the UI) and a re-entry guard was added for MCP connectAll.
- Fixed content carrying a desktop-observation source marker entering long-term memory — such content is no longer written to long-term memory.

###v1.6.9

- 增加了泰案设计画布的「元素库」，内置 62 项预制物料。
  - 更新前：画布上的图形、按钮、卡片、导航栏都要从零手搭，或者由泰深逐条写出来。
  - 更新后：画布左侧新增资源轨道，点开是分类元素库——7 项基础图形、8 项表单控件、12 项界面组件、32 个图标、3 套整页模板。点一下即可插入画布，也可以直接拖进去；拖动时会实时高亮落点容器、显示插入位置，靠近对齐位置自动吸附。
  - 元素样式是自包含的：插入后可在右侧属性面板直接改圆角、阴影、内边距、配色，泰深也能读到并修改这些属性。
- 增加了「设备预览框」——把设计稿放进真实设备外框里预览。
  - 覆盖 3 个平台共 8 种机型（手机 / 平板 / 显示器）。选定设备后画板按该机型尺寸生成，超出屏幕范围的元素会被自动裁断。
  - 导出新增弹窗：可选「含设备外框」（默认含）和「含设备名标签」（默认不含），弹窗内给出成品尺寸预览。
  - 拖拽新增对齐辅助线：画板三线、其他根级元素三线、设备机身三线都能吸附，按住 Ctrl 可临时关闭。
  - 泰深也获得了导出能力，可以直接把设计稿导出为 PNG / SVG / JSON / HTML 文件。
- 增加了设计画布的视图控制：打开、切页、套用模板或改变窗口大小时自动适应并居中（小画板保持 1:1 不放大）；滚轮以光标为锚点缩放（0.05–8 倍）；空格加左键或中键拖动平移；工具栏新增「适应视图」按钮。
- 增加了素材库「我的元素」——把调好的元素组合或当前整页版式保存成素材，之后可拖入任何新稿复用，配色变量自动适配。
  - 保存入口在画布工具栏，元素库面板的「我的元素」分组内可右键删除。
- 增加了「项目地图」——泰深为每个项目自动生成一张地图，记录目录结构、技术栈、关键入口和常用命令。
  - 更新前：每次新会话泰深都要重新探索一遍项目文件，开局几轮都在重复找路。
  - 更新后：新会话直接读地图定位，只重探有变化的部分；项目详情页可查看或删除这张地图。
- 优化了设计画布的拖拽手感：吸附对齐线时改为柔和飘入 / 飘回，不再硬跳；不吸附时保持像素级跟手。
- Windows 托盘图标支持左键单击直接唤起主窗口（右键仍弹出菜单）。
- 修复了语音输入的粘字问题。
  - 更新前：语音按静音分段转写，段尾没有标点时两段文字直接粘连（「你好今天天气不错」）。
  - 更新后：段尾自动补标点（中文补句号，英文补句点），已有标点不重复补，中英混说也不再粘连。
- 修复了后台任务完成通知可能重复投递的问题，避免泰深对已经处理过的通知再查一次。
- 修复了自学技能命名不规范的问题（此前会出现 patch-0e770635 这类无意义名字），现在按功能语义命名，并统一归入「泰深自学」合集。
  - 此点修复不会覆盖历史的 patch-xxx 命名技能，终端用户需要泰深做下自我检查更新。
- 修复了画布工具栏「存为我的元素 / 存为我的模板」两个按钮不显示图标、直接显示英文名称的问题。
- 优化了设备预览框机身在暗色主题下的辨识度。
  - 更新前：机身固定用一个深色，暗色主题（默认 / 深海）下与画布背景糊在一起看不清边界；而且切换主题后机身颜色不会更新，要重开画布才生效。
  - 更新后：机身颜色跟随主题（暗色主题用浅灰机身、浅色主题保持深色机身）并加了描边勾勒轮廓，切换主题即时生效。

- Added an element library to the Tai An design canvas, with 62 built-in assets.
  - Before: every shape, button, card and navbar on the canvas had to be built by hand, or written out by Taishen one by one.
  - Now: a resource rail on the left of the canvas opens a categorized library — 7 basic shapes, 8 form controls, 12 UI components, 32 icons and 3 full-page templates. Click to insert, or drag it in; while dragging, the target container is highlighted, the insertion position is shown, and nearby alignment positions snap automatically.
  - Element styles are self-contained: once inserted, you can edit radius, shadow, padding and colors directly in the right-hand property panel, and Taishen can read and modify them too.
- Added a "device preview frame" — preview your design inside a real device frame.
  - Covers 3 platforms and 8 device models (phone / tablet / monitor). After picking a device, the board takes that model's dimensions, and elements outside the screen are clipped automatically.
  - Export now opens a dialog: choose "include device frame" (on by default) and "include device name label" (off by default), with a preview of the output size.
  - Dragging now shows alignment guides: the board's three lines, those of other root-level elements and the device frame's three lines all snap; hold Ctrl to turn snapping off temporarily.
  - Taishen also gained export: it can export a design as PNG / SVG / JSON / HTML files on its own.
- Added view controls to the design canvas: opening, switching pages, applying a template or resizing the window fits and centers automatically (small boards stay at 1:1 instead of zooming in); the scroll wheel zooms anchored at the cursor (0.05–8x); space plus left button, or the middle button, pans; a "fit view" button was added to the toolbar.
- Added "My Elements" to the asset library — save a tuned element group or the current page as an asset, then drag it into any new draft; color variables adapt automatically.
  - The save entry sits in the canvas toolbar, and entries can be deleted by right-clicking inside the "My Elements" group of the library panel.
- Added the "project map" — Taishen generates a map for each project, covering directory structure, tech stack, key entry points and common commands.
  - Before: every new session re-explored the project files, spending its first few turns finding its way again.
  - Now: a new session reads the map to locate things and only re-explores what changed; the project details page lets you view or delete the map.
- Improved drag feel on the design canvas: snapping to an alignment line now eases in and out smoothly instead of jumping, while staying pixel-accurate under the cursor when not snapping.
- The Windows tray icon now opens the main window on a left click (right click still shows the menu).
- Fixed word sticking in voice input.
  - Before: voice was transcribed in silence-separated segments, and when a segment ended without punctuation the two texts ran together (e.g. "hello" + "how are you" came out as "hellohow are you").
  - Now: a missing punctuation mark is added at the end of each segment (a period in Chinese, a period in English); existing punctuation is not duplicated, and mixed Chinese/English no longer sticks together.
- Fixed background task completion notices possibly being delivered twice, so Taishen no longer re-checks a notice it has already handled.
- Fixed self-learned skills being named without meaning (names like patch-0e770635 used to show up); they are now named by what they do and grouped under "Taishen Self-Learning".
  - This fix does not rename skills already created with patch-xxx names; end users will need to have Taishen run a self-check update.
- Fixed the two canvas toolbar buttons "save as my element" / "save as my template" showing their English names instead of icons.
- Improved how visible the device preview frame's body is in dark themes.
  - Before: the body used one fixed dark color, so in dark themes (default / deep sea) it blended into the canvas background and its outline was hard to see; switching themes also did not update the body color until the canvas was reopened.
  - Now: the body color follows the theme (a light gray body in dark themes, a dark body in light themes) with an outline stroke, and it updates instantly when you switch themes.
###v1.6.8

- 增加了泰案画布对泰深的透明度，现在画布上所有的用户UI的操作，泰深均能完成。
- 添加了超长工具输出的「观测存档」。
  - 更新前泰深是按照默认设置3000tken（可调节和自定义工具）来进行输入截断，超出部分默认抛弃。
  - 更新后，超长输出会落盘到会话目录，保存成可召回的句柄，AI 要细节时按游标翻页取回。
  - 此项功能可以在设置-通用设置进行开启\关闭，默认是开启状态。
- 添加了Action Fusion功能，用于抵抗AI输出的一步一停。
  - 此功能目前应用于edit和write file两个最常用工具，可以让泰深在编辑后直接进行后续命令运行，例如edit file-typecheck-biome-testing-commit，这一整套连贯动作，泰深可以利用此功能在一轮修改自动执行，以抵抗一步一停。
  - 当前功能使用的是内置提示词引导，属于软约束，当前泰深会根据记忆里的用户习惯进行任务触发，用户也可以在全局宪法或是项目宪法里配置符合自我使用习惯的连贯步骤，来让泰深自我匹配。
  - 此项功能可以在设置-通用设置进行开启\关闭，默认是开启状态。
- 提示队列排队时长可观测了——「AI 正忙」时到底排了多久，≥1 秒记 info、≥30 秒记 warn，事后有账可查。
- 优化了用户将文件拖进泰案画布时的分析引导提示词，按画布分派，并统一走弹窗确认。
- IM 远程会话里，工具执行状态会镜像到聊天回复，手机上看得到进度。
- 修复子代理在后台运行时，可能无法激活主会话的BUG。
- 修复了备份设置无法正常起作用的bug。
  - 现在会正确的按照前台设置页的备份文件夹来存储备份，以及依照备份保持时间来清理存储。
  - 为此bug特地添加了一个备份迁移工具，在你设置了新的备份文件夹后，可以使用此工具一键将历史备份迁移

- Tai An canvases are now transparent to Taishen: every UI action you can perform on a canvas, Taishen can now perform too.
- Added an "observation archive" for oversized tool output.
  - Before: Taishen truncated input at a default of 3000 tokens (adjustable, and configurable per tool) and discarded everything beyond that.
  - Now: oversized output is written to the session directory behind a recallable handle, and the AI pages through it by cursor whenever it needs the details.
  - You can turn it on or off in Settings → General; it is on by default.
- Added Action Fusion, built to fight the AI's "one step at a time" habit.
  - It currently applies to the two most-used tools, edit_file and write_file: Taishen can run follow-up commands right after an edit — a chain like edit_file → typecheck → biome → test → commit can now run continuously within a single turn, instead of tick-tock, tick-tock.
  - It works through built-in prompt guidance, i.e. a soft constraint: Taishen triggers it based on your remembered habits, and you can lay out your own preferred command chains in the global or project constitution for Taishen to match.
  - You can turn it on or off in Settings → General; it is on by default.
- Prompt queue wait time is now observable — when the AI is busy, how long you waited is recorded (info at 1s or more, warn at 30s or more).
- Improved the analysis guidance prompt for files dragged into a Tai An canvas: it now routes by canvas type and consistently confirms through a dialog.
- In remote IM sessions, tool execution status is mirrored into the chat reply so you can follow progress on your phone.
- Fixed a bug where a subagent running in the background might fail to wake the main session.
- Fixed a bug where backup settings did not actually take effect.
  - Taishen now correctly stores backups in the backup folder set in Settings, and prunes them according to your retention setting.
  - A backup migration tool was added specifically for this bug: once you point Taishen at a new backup folder, one click moves your existing backups over.

###v1.6.7

- PPT 画布从「改得动」升级到「改得好看」——文字渐变、发光、描边、倒影、高亮，形状与页面的渐变填充，还有主题色引用，整套效果器从解码到导出全链打通。改完导回 PowerPoint，还是能继续编辑的原生效果，不是烧成一张图。
  - 渐变：形状和文字都能上渐变（线性 / 径向 / 矩形，多停靠点 + 角度），页面背景也能渐变。顺带修掉「渐变背景页一改就褪成纯色」的老毛病。
  - 文字效果：发光（元素级 + 文本级，半径 / 颜色 / 强度可调）、轮廓描边、倒影。
  - 文字高亮修好一个 round-trip 破口：以前打开带高亮的 deck，高亮会整类消失；现在读得回、改得动、导得出。
  - 字符级修饰补齐：斜体 / 下划线 / 删除线 / 字间距，面板直接调，AI 读元素摘要时也能看到。
  - 主题色联动：色板可引用主题色槽位，改主题会把引用它的地方一起带走；导出的 XML 里是真正的主题色引用，不是写死的色值。
- PPT 有了「设计说明书 + 教科书模板」，AI 动手前先想清楚要做什么：内置模板库除了一份 7 页的设计基准 deck，这次又添三套通用风格模板——商务报告、编辑故事、技术分享，打开即用；《PPT 设计基准》把画布基准、版式网格、字号阶梯、配色、八种页面范式、元素能力边界逐条对齐到代码；AI 打开材料先判断你给的是哪种（旧 PPT 配新数据 / 参考稿配新主题 / 只有材料 / 只有一句话），对应不同做法，而不是拿到文件就一通乱改。
- PPT 打开更准：页面级自定义背景不再丢（深色章节页不会褪成白底白字看不见）；XML 实体不再被二次转义；占位符的垂直居中正确继承（以前画布上顶对齐、PowerPoint 里居中）。
- 针对deepseek v4.1 flash的发散思考，优化了系统提示词。当然此次优化并不能抗衡LLM的底层逻辑，测试中可以一定程度的做到：act more,decide less。
- 修复会话内图片解析的两个bug。
- 修复了一个剪贴板无法使用的bug。
- 修复了1.64版本内因为内置模型名称变化导致历史会话会提示会话内模型不可用的bug。
- 为泰深设置也内配置网络代理做了兜底，同时提醒如果需要使用泰深连接GPT模型（使用codex账号验证）必须为泰深配置代理。
- 修复了一个可能引起QA弹窗无法弹出的bug。
- 修复了edit_file工具编辑文件时丢弃 UTF-8 BOM的bug
- 日志系统再做了一轮降噪：泰深自查日志时不再被心跳噪音淹没——读取侧默认只看异常、内建心跳黑名单、支持时间窗与按模式聚合下钻；写入侧把纯心跳降到 debug，异常照旧留痕。这是泰深给自己看的账本，现在干净多了。

- The PPT canvas levels up from "editable" to "good-looking" — text gradients, glow, outline, reflection, highlight, gradient fills for shapes and slides, and theme-color references. The whole effect stack is wired end-to-end from decoding to export, and what you get back is still native, editable PowerPoint content — not a flattened image.
  - Gradients: shapes and text can take linear / radial / rectangular gradients with multiple stops and an angle; slide backgrounds too. Also fixed "a gradient background page fades to a solid color the moment you edit it".
  - Text effects: glow (element-level and text-level, with radius / color / strength), outline stroke, and reflection.
  - Text highlight: fixed a round-trip hole where opening a deck with highlights dropped them all; they now read back, edit and export correctly.
  - Character-level decor: italic / underline / strikethrough / letter spacing, adjustable from the panel and visible to the AI in element summaries.
  - Theme colors: the palette can reference theme slots — change the theme and every reference follows; the exported XML carries real theme references instead of baked-in values.
- The PPT canvas now ships a design guide plus textbook templates, so the AI thinks before it edits: beyond the 7-page baseline deck, the built-in template library adds three general-purpose styles — business report, editorial story and tech sharing, ready to use; the new "PPT Design Baseline" lines up canvas metrics, layout grid, type scale, palette, eight page archetypes and element capability boundaries against the code; and on opening your material the AI first figures out which case it is (old deck + new data / reference deck + new topic / only material / only one sentence) instead of blindly rewriting.
- More accurate PPT opening: slide-level custom backgrounds are no longer lost (dark section pages no longer fade to white-on-white); XML entities are no longer double-escaped; placeholder vertical centering is inherited correctly (it used to render top-aligned on canvas but centered in PowerPoint).
- Tuned the system prompt against DeepSeek v4.1 Flash's tendency to over-deliberate. Honestly, no prompt can out-argue a model's own nature — but in testing this nudges it one step closer to: act more, decide less.
- Fixed two bugs in in-session image parsing.
- Fixed a bug where the clipboard could stop working.
- Fixed a bug introduced in 1.6.4 where renamed built-in models made past sessions report their model as unavailable.
- Added a fallback for configuring a network proxy in Taishen's settings, with a clear reminder: to use GPT models via a Codex account, you must configure a proxy for Taishen.
- Fixed a bug that could prevent the Q&A pop-up from appearing.
- Fixed edit_file dropping the UTF-8 BOM when editing files.
- The logging system got another noise-reduction pass: Taishen's self-diagnosis no longer drowns in heartbeat spam — the read side defaults to warnings only, ships a heartbeat blacklist, and supports time windows plus grouped drill-down; the write side drops pure heartbeats to debug while real anomalies are still recorded. It is the ledger Taishen keeps for itself, and it is finally clean.

###v1.6.4

- 重大更新，PPT 画布正式出道——泰深现在能把你的 .pptx 直接打开、看懂、改好、再还给你。注意，这里说的是原生不是截图式的「预览」，是真的逐元素解析：文字、形状、图片、表格、图表、组合、母版主题……都能在画布上还原，改完导出回标准 .pptx，PowerPoint 打开原样可编辑。
  - 打开即全解析：文本样式（字号/字色/字重/行距/段距/项目符号/悬挂缩进）、形状几何与渐变、图片裁剪与阴影、表格真表、原生图表、组合嵌套、深色主题——按官方渲染逐项对齐，连「渐变背景页一旦重写就褪成纯色」这种暗坑都补了。
  - 改起来是所见即所得：拖拽/缩放/旋转元素，双击改文字，表格单元格直接编辑（行列/底色/四向边框/文字样式），图表改数据改配色（系列色/单点色/图例/网格线/数据标签/堆积），右侧面板调外观与文字（行距/段间距/斜体/下划线/删除线/字间距）；撤销链按字节精确比对，拉伸一下也撤得回来。
  - 从零造一页：插入菜单不再只是占位——形状、表格、图表都能插了，插入即可编辑；新建的图表还能导出成 PowerPoint 里可继续改数据的原生图表。
  - 让 AI 看懂你的 PPT：AI 打开 deck 先拿到「版式地图」（有几种版式、各含哪些页、代表页是哪几页）和页级标签（封面/目录/章节/图表页……），不用逐页通读；需要看画面时，一键把代表页渲染成 PNG 交给它对照真实设计（配色/字体/logo 位置），AI 还能自己翻到指定页对着看。
  - 导出更靠谱：缺图不再打断导出（占位 + 降级清单如实告知），导出前先校验源包与媒体完整性，未改动的页面保持原样不动——只重写你真正改过的那几页。
- 拼豆画布从「格子填色」进化成「纸上做作品」——九种材质 + 四种豆形 + 六种入场编排，图纸和成品终于不再长得像一回事了。
  - 豆子有形状：方形 / 圆角 / 圆形 / 平行四边形「斜片」，倾斜度和圆角都能单独调。
  - 豆子有材质（九种）：浮纸、瓷片、原生拼豆（能看到中心孔）、糖衣豆，加上树脂、磨砂玻璃、珐琅、织物、像素积木——统一光源、真实高光与接触阴影，切换材质会自动推荐搭配的形状和动作。
  - 有动效了：斜推 / 逐行 / 随机 / 中心扩散 / 轮廓入内 / 分色成形六种编排，配轻落、翻面、浮浪、微倾、浮雕五种单颗动作，强度三档可调；换色是淡出淡入、删格是退场，改图不再「啪」一下跳变。
  - 导出分两路：「图纸」保留网格/分片/水印用来照着拼，「作品」按材质重绘成成品图可以直接晒；颜色清单点一行就高亮该颜色的所有豆子。
- ChatGPT 订阅额度直接接入——用你的 ChatGPT 订阅来跑泰深，不必再单独烧 API 额度；登录一次、token 自动刷新，接入前有两道风险提示（非官方通道、可能失效），说清楚了再决定。
  - 此项登录使用Codex鉴权，你需要先使用Codex登录验证过
  - 在泰深设置-大模型配置页面，点击codex provider页面，选择登录GPT。
- 调色画布补上「按颜色换色」和「批量调色」：色桶算子能在不碰其他颜色的前提下把红裙换成蓝裙（跨色相 1:1 换色）；批量调色工具一次处理整批图，三种模式（统一调整链 / 逐图自适应校偏 / 按文件名或主色条件分组），输出带前后数值对照的清单。
- 子代理现在跨协议工作：Codex / OpenAI Responses 协议的子代理能正常跑、正确压缩、正确恢复；一批「恢复执行后工具全失效」「并发配额串了会话」「压缩摘要为空」的暗病一并清掉。
- 模型设置更可信：模型偏好按 Provider 记忆（会话级优先、全局兜底，重启不丢）；Provider 图标换成官方图并适配明暗主题；GPT 系支持用量统计与推理强度档位；协议下拉多了 OpenAI Responses 选项。
- 适配了deepseek v4.1 flash，包含内置价格更新，默认视觉能力。
- 长会话更稳：压缩触发改看 token 水位（不再把轮数当唯一闸门），压缩模型恒定跟随当前会话；空响应与上游 HTTP 错误不再被静默吞掉；会话恢复不再重复投递同一条消息。
- 安全与网络加固：会话级授权补上会话维度（堵住跨会话越权窗口）、SSRF 校验补齐 IPv6 字面量写法、代理开启后 LLM 与语音链路都走得通。
- Windows 命令环境：反引号雷区检测 + 引导改写文件执行，node 运行时统一解析——AI 少踩 PowerShell 语法坑，你少看几次莫名其妙的失败。
- 修复一批：代理开启后语音识别恒 400、CSP 缺 blob: 导致音频处理加载失败、代理探测失败导致启动白屏、glob 扫不到文件夹、macOS 左上角红绿灯与按钮重叠、Provider 按钮描边与暗色图标显示、内置模型删不掉、重启后不恢复上次模型……
- 一堆零零散散的小修复。

- Major Update: The PPT canvas officially debuts — Taishen can now open your .pptx directly, understand it, edit it, and hand it back. Note that this is native parsing, not a screenshot-style "preview": text, shapes, pictures, tables, charts, groups and master themes are all parsed element by element and rendered on canvas — and the result exports back to a standard .pptx that PowerPoint opens and edits as usual.
  - Full-fidelity decoding: text styling (size / color / weight / line & paragraph spacing / bullets / hanging indent), shape geometry and gradients, picture cropping and shadows, real tables, native charts, nested groups and dark themes are all aligned to the official rendering — down to fixing traps like "a gradient background fading to a solid color after a page rewrite".
  - WYSIWYG editing: drag / resize / rotate elements, double-click to edit text, edit table cells directly (rows & columns, fill, four-way borders, text style), edit chart data and colors (series colors, per-point colors, legend, gridlines, data labels, stacking), and tune appearance & text from the right panel (line spacing, paragraph spacing, italic, underline, strikethrough, letter spacing). Undo is byte-exact — even after a resize.
  - Build a slide from scratch: the insert menu is no longer a placeholder — shapes, tables and charts can all be inserted and immediately edited; newly created charts even export as native, data-editable PowerPoint charts.
  - Let the AI read your deck: on open, the AI first gets a "layout map" (how many layouts, which slides belong to each, which slides are the representatives) plus per-slide semantic tags (cover / agenda / section / chart …) instead of reading every page; when it needs the visuals, one call renders representative slides to PNG (colors, typeface, logo placement), and it can jump to any slide to inspect it.
  - Reliable export: missing images no longer block the export (placeholder + an honest degradation list); source package and media integrity are checked beforehand; untouched slides stay untouched — only the pages you actually edited get rewritten.
- The Beads canvas evolves from "coloring cells" to "crafting a piece" — nine materials, four bead shapes and six entry choreographies, so a pattern and a finished piece no longer look like the same thing.
  - Shaped beads: square / rounded / circle / parallelogram "paper slivers", with independent tilt and corner radius.
  - Nine materials: paper, porcelain tile, native perler (center hole visible), candy-coat, plus resin, frosted glass, enamel, fabric and pixel-brick — one light source, real highlights and contact shadows; switching material recommends a matching shape and motion.
  - Motion: six choreographies (diagonal sweep / row by row / random / center-out / outline-in / color-formed) with five per-bead actions (drop, flip, wave, tilt, emboss) and three intensity levels; recoloring fades out-in and deletions exit gracefully instead of snapping.
  - Two export flavors: "pattern" keeps the grid / tiles / watermark for actually building it; "artwork" re-renders with materials into a shareable piece — and clicking a row in the color list highlights every bead of that color.
- ChatGPT subscription quota is now supported — drive Taishen with your ChatGPT subscription instead of burning a separate API budget. Sign in once, tokens refresh automatically, and two risk notices appear beforehand (unofficial channel, may break) so you decide with eyes open.
  - This sign-in uses Codex authentication — you need to have signed in with Codex first.
  - In Taishen Settings → Model Configuration, open the Codex provider page and click "Sign in with GPT".
- The Color canvas gains "change a color, keep everything else" plus batch grading: the hue-bucket operator turns a red dress blue without touching other hues (1:1 cross-hue swap); the batch tool processes a whole folder in three modes (one chain for all / per-image auto white balance / rule-based routing by filename or dominant hue), and reports a before/after numeric manifest.
- Subagents now work across protocols: Codex / OpenAI Responses subagents run, compact and resume correctly; a batch of latent issues (tools failing after resume, quota buckets crossing sessions, empty compaction summaries) got cleaned up.
- More trustworthy model settings: model preference is remembered per Provider (session-level first, global fallback — survives a restart); official Provider icons with light/dark adaptation; the GPT family gains usage stats and reasoning-effort levels; OpenAI Responses joins the protocol dropdown.
- DeepSeek v4.1 Flash is now supported — built-in pricing updated and vision enabled by default.
- Long sessions are steadier: compaction is now driven by token level (turn count is no longer the sole gate) and always follows the current session's model; empty responses and upstream HTTP errors are no longer silently swallowed; session resume no longer double-delivers a message.
- Security & network hardening: session-level authorization now carries a session dimension (closing a cross-session privilege window), SSRF checks cover IPv6 literals, and both LLM and voice paths work with a proxy enabled.
- Windows shell: backtick landmine detection + guidance to write a script file instead, unified node runtime resolution — fewer PowerShell syntax traps for the AI, fewer inexplicable failures for you.
- Fixes: voice recognition always returning 400 with a proxy on, CSP missing blob: breaking audio processing, blank screen on startup when proxy probing failed, glob failing to match folders, macOS traffic lights overlapping the buttons, Provider button borders and dark-theme icons, built-in models that could not be deleted, model selection not restored after restart…
- A bunch of miscellaneous small fixes.

###v1.6.3

- 重大更新，调色画布（Color）正式出道——泰深内置的图片调色工具：一个「AI 使用的弱化版 Lightroom」，主要用于图片调色。不给你堆满专业按钮，而是让 AI 直接听懂你的话、动手调色。它本质上是为 AI 使用而设计的工具（AI-First）——AI 是调色师，你是导演。
  - 怎么调（AI-First 概念）：你不用自己拖滑块，两种驱动方式任选——
    - ① 会话内对话：直接说「这张图太灰了不通透」「帮我把天空调蓝、山别动」「脸上发黄救一下」，泰深把话翻译成专业调整链执行；
    - ② 画布批注：在画布上圈选区域（矩形/圆形/梯形/套索）或吸管点色，附一句说明，泰深收到批注即动手。
    - 无论哪种方式，泰深都会先给照片做一次数值「体检」（直方图、通道、白平衡，绝不空口说"看到了"），再按专业顺序——先白平衡、再影调、后色彩——开方调整，边调边告诉你改了什么、为什么。
  - 调什么：人像肤色、山水风光、夜景霓虹、阴天废片都能上手——你说的「通透点 / 太灰 / 偏蓝 / 调肤色」，背后是 21 个专业算子（白平衡 / 影调 / 对比 / 清晰度 / 去雾 / 分区色调等）+ 各场景套路配方 + 「去灰 / 胶片 / 清冷」等风格预设。
  - 区域精修（蒙版级局部调色）：只调天空不动山、只调肤色不动背景？圈个空间选区、或吸管点一下同色区域，AI 挂局部调整链——区外原样保护、自带羽化过渡；框都不想画，AI 还能调用视觉识别能力自动认出画面主体，分区分着调。
  - 交付：一键导出成品图（PNG）；还能导出蒙版分层 PSD——每个调整区域独立成层、自带蒙版，丢进 Photoshop 还能接着精修。
  - 顺手的地方：撤销/重做（含区域级）、选区自由变换手柄（PS 语义）、前后对比视图、实时直方图与刷新；GPU 渲染加速，六千像素宽的航拍大图调整缩放不卡顿。
- 调色画布细节打磨：自定义风格库保存/套用、Lightroom 预设（XMP）一键导入、连续圈选多区域统一调整、批量多图导入分页、区域序号角标（"区域 2 调亮"按号报位）……几十处交互修复，把它从「能用」磨到「顺手」。
- 子代理大升级（攒了一整轮）：后台派活真正异步，不再卡住主对话；任务超 3 分钟自动转后台，随时查进度、继续等或主动叫停；跑偏了能优雅按停，结果落盘不再丢。
- Windows 细节修复：任务栏右键菜单、固定图标、通知气泡不再空图标；开始菜单快捷方式改为按需创建，更少被安全软件误报。
- 安全与稳定性：历史消息里的毒 JSON 不再诱发会话死锁；粘贴附件预览与右键粘贴恢复正常；DeepSeek 内置定价表同步 9 月最新价，成本估算更准。
- 泰案画布家族统一工程收尾：工具栏、图标、面板、快捷键全面对齐，多画布操作手感一致。
- 一堆零零散散的小修复。

- Major Update: The Color Grading canvas officially debuts — Taishen's built-in photo grading tool, best described as an "AI-driven lite Lightroom" for picture color grading. Instead of burying you in pro buttons, it lets the AI understand your words and do the grading for you. It's built AI-First — a tool designed for the AI to use: the AI is the colorist, you're the director.
  - How it works (AI-First concept): no slider-dragging needed. Two ways to drive it —
    - ① Chat in the session: just say "this photo is too gray and dull", "make the sky bluer without touching the mountains", "fix the yellowish skin" — Taishen translates your words into a professional adjustment chain and executes it.
    - ② Annotate on canvas: circle a region (rect / ellipse / trapezoid / lasso) or eyedrop a color, add a note, and Taishen acts on the annotation.
    - Either way, Taishen first runs a numerical "checkup" on the photo (histogram, channels, white balance — it never pretends to "see" things), then follows the pro order — white balance first, then tone, then color — explaining what it changed and why.
  - What it grades: portraits & skin tones, landscapes, neon nights, and overcast "discarded" photos — your plain words like "more clarity", "too gray", "too blue", "fix skin tone" map to 21 pro-grade operators (white balance / tone / contrast / clarity / dehaze / split-toning, etc.) plus scene recipes and presets such as "de-haze", "film" and "cool tone".
  - Region-level (masked) grading: want only the sky bluer or only the skin retouched? Select a spatial region, or eyedrop a color range, and the AI applies a local adjustment chain — everything outside stays protected, with feathered transitions. Don't want to draw at all? The AI can invoke vision recognition to identify the subjects and split regions for you.
  - Delivery: one-click export of the finished image (PNG), plus layered PSD export — each adjustment region becomes its own layer with a mask, ready for further refinement in Photoshop.
  - Nice touches: undo/redo (region-level too), free-transform selection handles (Photoshop semantics), before/after comparison, live histogram and refresh; GPU-accelerated rendering keeps 6000px-wide aerial shots fluid while adjusting and zooming.
- Detail polish on the Color canvas: custom style library save/apply, one-click Lightroom XMP preset import, continuous multi-region selection with batch adjustment, multi-image import across tabs, region number badges ("make region 2 brighter" by number)... dozens of interaction fixes that took it from "usable" to "pleasant".
- Subagent overhaul (a full round of upgrades): background spawns are truly async and no longer block the session; tasks running past 3 minutes auto-convert to background — check progress, keep waiting, or actively stop them anytime; graceful cancellation with reliable result persistence.
- Windows detail fixes: taskbar right-click / pinned icons / notification toasts no longer show blank icons; Start menu shortcuts are now created on demand, reducing false positives from security software.
- Security & stability: poisoned JSON in message history can no longer deadlock the session; paste-attachment preview and right-click paste fixed; the built-in DeepSeek pricing table is synced to the latest September rates for more accurate cost estimates.
- Tai'an canvas family unification wrapped up: toolbars, icons, panels and shortcuts are now consistent across all canvases.
- A bunch of miscellaneous small fixes.

###v1.4.9

- 峰谷定价时钟支持「周一~周五」生效日，周末全天谷价，匹配deepseek最新价格策略。
- 修复了起始页，右侧卡片坞错误弹出的bug。
- 修复了会话文件面板可能会漏收文件的 bug。

- The peak/valley pricing clock now supports "Monday–Friday" effective days, with valley pricing all weekend — aligned with DeepSeek's latest pricing strategy.
- Fixed a bug where the home page's right-side card dock popped out incorrectly.
- Fixed a bug where the session file panel could miss some files.

###v1.4.8

- 泰深工具调用进化。
- 做了匹配DeepSeek Vision 新模型的系统提示词更新。
- 修复切换设定页、定时任务时，详细会话页聊天框预输入内容丢失的bug。
- 修复 QA 问答卡片偶发丢失：流式没写完先存着，冷启动也能回显。
- 修复 / 命令候选列表混入无关命令的问题。

- Taishen's tool calling has evolved.
- System prompt updated to match the new DeepSeek Vision model.
- Fixed a bug where draft input in the detailed session page was lost when switching to the settings or scheduled-task pages.
- Fixed occasional QA card loss: streaming content is staged until finalized, and cold-start echo now works.
- Fixed unrelated commands leaking into the "/" command candidate list.

###v1.4.7

- 定时任务全面进化：任务可以指定 Provider，不同模型各干各的活；支持工作区挂载、会话轮换、自定义命名，执行全程计费/置顶/标题推送，工具调用和进度卡片实时生效——定时任务从"闷头干活"升级成"全程直播"。
- 修复 Windows 通知中心把泰深显示成 electron.app.Electron。
- 泰案html画布和内置html预览器新增外部编辑冲突检测：文件在外部被改过不再闷声覆盖，先弹确认再处理，批注锚点也会校验是否还指得准。
- 修复了命令执行回显无法正常显示的bug。

- Scheduled tasks have fully evolved: tasks can now specify a Provider, letting different models do their own jobs. Supports workspace mounting, session rotation, and custom naming. Full billing / pin-to-top / title notifications throughout execution, with tool calls and progress cards taking effect in real time — scheduled tasks have upgraded from "working silently in the dark" to "live broadcasting."
- Fixed the issue where Windows Notification Center displayed Taishen as "electron.app.Electron".
- The Tai An HTML canvas and the built-in HTML previewer now detect external edit conflicts: files modified outside the app are no longer silently overwritten — a confirmation prompt appears first, and annotation anchors are validated to make sure they still point to the right place.
- Fixed a bug where command execution echo could not display correctly.

###v1.4.6

- 现在网络设置面板内代理是全局代理了，覆盖LLM API连接、MCP、内置浏览器、plugin。
- MCP工具参数现在在系统题词里是结构化传递。
- 为数据查询工具添加了一些额外参数。
- Stream 空闲超时配置上限从 10 分钟上调到 60 分钟，长任务更从容。
- 稍微优化了泰案-A-Stocks 股票画布，打开画布默认加载自选股行情，省去手动推送。
- 修复了长任务被误杀的隐蔽 bug：模型持续流式输出（一直思考/写正文、不调工具）超过 25 分钟会被墙钟硬超时误杀，现在按输出活动自动续期。
- 修复了会话继承的摘要歧义的问题

- The proxy in the network settings panel is now a global proxy, covering LLM API connections, MCP, the built-in browser, and plugins.
- MCP tool parameters are now passed in structured form in the system prompt.
- Added some extra parameters to the data query tools.
- The Stream idle timeout cap was raised from 10 minutes to 60 minutes — long tasks now have more breathing room.
- Slightly optimized the Taishen A-Stocks canvas — it now auto-loads your watchlist quotes on open, no manual push needed.
- Fixed a hidden bug that killed long tasks: when a model kept streaming output (thinking/writing without calling tools) for over 25 minutes, it was killed by a wall-clock hard timeout. It now auto-renews based on output activity.
- Fixed an ambiguity issue with inherited session summaries.

###v1.4.5

- 重大更新，泰案-A-Stocks 股票画布全面上线：
  - 内置行情数据管线，一键获取市场全景、自选股票分时\K线\5档买卖、涨停版等基础行情信息。
  - L1使用腾讯财经、百度、东财等免费源；
  - L2使用用户配置的TDX、东财、富途、同花顺等收费MCP接口（需要用户批准使用）；
  - L3为自定义混合使用，泰深会根据用户需求自主编写模板来获取数据，无需借助外部代码语言环境，内置Node.js直接使用。
  - 鉴于股(jiu)民(cai)们都会有看盘软件，所以股票画布更侧重于股票策略系统的构建。
    - 你现在可以将你的经验或是策略，直接告诉泰深，agent将会在画布上，根据你的自然语言形成条件式策略。
    - 内置条件引擎 + 策略执行器 + 决策时间轴，策略触发自动唤醒 AI 深度分析，整体形成了智能盯盘体系。
    - 可以配置多套策略，泰深会默认会执行混合策略模式，并会结合验证信息，可以将任意成功的策略固化。
    - 总体而言，整套策略系统是泰深经验封装体系在股票画布的呈现，将你的经验以自然语言告诉泰深，形成公式化条件化的可执行策略。
  - AI画线功能：在单股深度页面，泰深可以根据K线/分时图进行五种线型标注（趋势线、水平线、箱体等）。
- 重大更新：现在泰深配置了几个超级好用的内置 MCP 开箱即用。
  - anysearch、firecrawl两大搜索类MCP，其中anysearch支持匿名模式，firecrawl需要你输入 api key。
  - 通达信mcp，经典股票API接口，此MCP需要收费api key，如果需使用需要在通达信注册，并购买额度。
  - codegraph，代码explore mcp，这个我就不多介绍了。
  - chrome-devtools，配合playwright CLI，可以让agent控制浏览器。
  - 以上内置MCP不会挤占用户级别的配置，如果用户自己配置了相同的MCP，以用户侧配置为准。
- 为定时任务添加了会话绑定选项，现在定时任务可以绑定已有会话执行，泰深可以在你指定的会话里定时工作。
- 修复了主页聊天框右键菜单误弹时钟菜单的 bug。
- 做了些小的安全加固。

**Major update — Taishen A-Stocks canvas is now fully live:**
- Built-in market data pipeline — one-click access to market panorama, watchlist intraday/K-line charts, 5-level order book, limit-up board, and other basic market data.
- L1 uses free sources: Tencent Finance, Baidu, Eastmoney, etc.
- L2 uses user-configured paid MCP interfaces (TDX, Eastmoney, Futu, Tonghuashun, etc.) — requires user approval.
- L3 is custom hybrid mode — Taishen autonomously writes data-fetching templates based on your needs, powered by the built-in Node.js runtime, no external code environment required.
- Since every investor already has their own charting software, the stock canvas focuses on **strategy construction**.
  - Tell Taishen your experience or strategies in plain language, and the agent will turn them into conditional strategies right on the canvas.
  - Built-in condition engine + strategy executor + decision timeline — when a strategy triggers, the AI is auto-woken for deep analysis, forming an intelligent monitoring system.
  - Configure multiple strategies; Taishen runs a mixed-strategy mode by default and, combined with verification results, can solidify any successful strategy.
  - In short, the whole system is Taishen's experience-encapsulation framework shown on the stock canvas — your experience in natural language becomes formulaic, conditional, executable strategies.
- AI chart drawing: on the single-stock deep-dive page, Taishen can annotate K-line/intraday charts with five line styles (trendline, horizontal line, box, etc.).

**Major update — Several super-useful built-in MCPs, ready out of the box:**
- anysearch & firecrawl — two search-class MCPs. anysearch supports anonymous mode; firecrawl requires an API key.
- TDX (Tongdaxin) MCP — the classic stock API. This one requires a paid API key; register on Tongdaxin and purchase quota to use it.
- codegraph — code exploration MCP, you know the drill.
- chrome-devtools — pairs with Playwright CLI to let the agent control a browser.
- The built-in MCPs never conflict with user-level configuration — if you configure the same MCP yourself, your side takes precedence.

- Scheduled tasks now support session binding — tasks can execute in an existing session, so Taishen can work on a schedule in the session you specify.
- Fixed a bug where the right-click context menu on the home page chat input mistakenly popped up the clock menu.
- Minor security hardening.

###v1.4.4

- 针对MCP更新，泰深现在内置了node，以后mcp的调用会优先使用内置node，确保mcp调用稳定。
- 内置浏览器换上了标准 Chrome UA，现在是一个真实的浏览器。
- 修复了上下文压缩的一个隐蔽 Bug：虚拟截断后 token 水位统计没对齐，导致连续触发压缩。
- 数据库搜索索引旧定义自愈重建。
- 做了些程序稳定的加固，并且现在程序崩溃后会进行完整性校验。

- MCP updates — Taishen now ships with a built-in Node.js runtime. MCP calls will prioritize the bundled Node, ensuring stable MCP connections.
- The built-in browser now uses the standard Chrome UA — it's now a real browser.
- Fixed a subtle context compaction bug: token watermark stats were misaligned after virtual truncation, causing repeated compaction.
- Database search index now self-heals and rebuilds stale definitions automatically.
- General stability hardening across the app — and integrity verification now runs automatically after a crash.


### v1.4.3

- 新增 Slack IM 接入，支持私聊与群聊 @ 机器人、图片下载、富文本解析、@here/@channel 提及检测，IM 远程控制新增第四种渠道。
- 新增模型级提示词模式开关（promptMode: auto/full/compact），不同模型可各自微调提示词完整度。
- 模型配置「系统提示词完整度」选项添加 hover 解释并中文化，UI 更直观。

- Added Slack IM integration — the fourth remote IM channel, supporting private chats, group @-mentions, image downloads, rich-text parsing, and @here/@channel mention detection. 
- Added a model-level prompt mode switch (promptMode: auto/full/compact) for per-model tuning of prompt verbosity. 
- The "System Prompt Completeness" option in model config now shows hover explanations with localized labels.

### v1.4.2

- 为初始化引导页添加了中英文切换按钮，国际用户首次体验更友好。

> 🇬🇧 Added a language toggle button (Chinese/English) to the onboarding guide — making the first-run experience welcoming for international users.



### 安装
- **taishen_setup_1.9.1.exe** — Windows 安装包（推荐）
- **taishen_1.9.1.zip** — 解压即用免安装版
- **taishen_1.9.1_macOS_arm64.dmg** — macOS Apple Silicon (M1-M4) 安装包

### 文件校验（SHA256）
| 文件 | SHA256 |
|------|--------|
| taishen_setup_1.9.1.exe | `C5DDF859C5F77369DF63A1DC2D82C58A06714512A67D58E3B45F695FB809FA99` |
| taishen_1.9.1.zip | `0CB864D3A5D82D08FB1496FB7DF7F05CBC17BE91CDBE0BD3CC28591261E011C3` |
| taishen_1.9.1_macOS_arm64.dmg | `7D8F85E10F3721BECBDF3CC784315510730DE6211F5153F721993AE67B89CA62` |

---

📖 深入了解泰深的设计哲学与技术架构，请阅读[白皮书](WHITEPAPER.md)。
