# Finder 浏览器 (`finder-explorer`)

一个零外部依赖的 **跨平台 Antigravity MCP App 插件**（支持 **Windows**、**macOS** 与 **Linux**），让你可以在 Antigravity 的**聊天消息流**和**侧边栏**中直接双击文件，调用系统文件管理器（Windows 资源管理器 `explorer.exe /select,` / macOS 访达 `open -R` / Linux `xdg-open`）弹出并高亮定位到具体文件。

---

## 一、它解决了什么问题？

在 Windows / macOS 上使用 Antigravity（反重力）时，常见 4 个文件定位痛点：

1. **聊天消息里的文件胶囊双击没用**：Antigravity 对话气泡里的 `file://` 胶囊由客户端原生渲染，双击只会触发选中复制（`Copy`）或应用内预览，无法直接弹出资源管理器 / 访达，且插件接口不允许覆盖原生消息文本的点击事件。
2. **产出目录（`.gemini`）查找不便**：Antigravity 的 Artifact / 对话产物默认存放在 `~/.gemini/antigravity/brain/<会话ID>/` 下，手动翻找路径非常麻烦。
3. **文件关联或中文路径不便**：`.md` 等文档双击常提示缺少默认应用，或者带中文/空格/特殊字符的路径在链接跳转时容易出错。
4. **缺少一站式“看产出 + 定位文件”入口**：需要在终端和文件管理器之间反复复制路径手动定位。

**本插件的解法**：
* 用 **MCP App 内嵌卡片（`show_files_inline`）** 把交互式文件列表直接放进对话消息流；
* 用 **MCP App 侧边栏浏览器（`open_finder_browser`）** 提供工作区、近期项目与 `~/.gemini/antigravity/brain` 的统一浏览视图；
* 在卡片/面板内**双击任意文件**，由后端 MCP Server 按当前操作系统安全调用对应命令：
  * **Windows**：`explorer.exe /select, <targetPath>`（默认程序打开使用 `PowerShell Start-Process -LiteralPath`）
  * **macOS**：`open -R <targetPath>`
  * **Linux**：`xdg-open <parentDir>`

---

## 二、卡片的工作原理

整个卡片基于 **MCP（Model Context Protocol）+ MCP Apps（SEP-1865）** 协议运行，分为三层：

```mermaid
flowchart LR
  Agent["Agent / 规则触发<br/>调用 show_files_inline"] -->|"stdio JSON-RPC"| Server["MCP Server<br/>(server/index.mjs)"]
  Server -->|"1. 返回 structuredContent"| Host["Antigravity 宿主"]
  Server -->|"2. resources/read<br/>ui://finder-explorer/inline.html"| Host
  Host -->|"渲染隔离 iframe"| Card["消息内嵌卡片<br/>(dist/inline.html)"]
  Card -->|"用户双击文件<br/>postMessage tools/call"| Host
  Host -->|"转发 reveal_in_finder"| Server
  Server -->|"Windows: explorer /select<br/>macOS: open -R"| FM["系统文件管理器高亮选中"]
```

1. **后端服务层（`server/index.mjs`）**：
   * 纯 Node.js 实现的零依赖 stdio MCP Server，通过 `mcp_config.json` 直接由 `node` 启动，跨平台无需 `bash`。
   * 提供 `show_files_inline`（内嵌卡片，无 `aux_pane` entrypoint，因此直接渲染在消息流中）和 `open_finder_browser`（带 `aux_pane` 与 `global` entrypoint，可在侧边栏/全局打开）。
   * 使用参数数组传递路径（非 shell 字符串拼接），天然免疫中文路径、空格和 `&` 等特殊字符问题；同时兼容 Windows 盘符面包屑与 `file:///C:/...` 路径解析。
2. **前端 UI 层（`dist/inline.html` / `dist/app.html`）**：
   * 满足 MCP App 的默认 CSP 要求，打包为**单文件自包含 HTML**（MIME 为 `text/html;profile=mcp-app`）。
   * 自动根据操作系统切换界面文案（Windows 显示「资源管理器 / 定位」，macOS 显示「访达」），兼容 `\` 与 `/` 路径分隔符。
   * 监听行元素的 `dblclick` 事件（以及右侧定位按钮），通过 `tools/call` 调用同一 MCP Server 上的 `reveal_in_finder`。

---

## 三、它是如何自动生效的？

1. **插件自动发现**：
   Antigravity 会自动扫描 `~/.gemini/config/plugins/<name>/` 下的 `plugin.json` 与 `mcp_config.json`，无需额外注册命令即可启动 `finder-explorer_finder` MCP 服务。
2. **规则驱动自动出卡（`Always On`）**：
   * **全局插件规则**：[rules/AGENTS.md](rules/AGENTS.md) 随插件启用自动生效；
   * **项目级规则模板**：[examples/.agents/rules/finder-inline-card.md](examples/.agents/rules/finder-inline-card.md) 可放入任意项目的 `.agents/rules/`（`trigger: always_on`），即使新开干净上下文窗口，Agent 也会在产出交付物后自动调用 `show_files_inline`。
3. **跨会话持久化**：
   通过 `${PLUGIN_DATA}` 参数将用户的收藏目录、隐藏文件开关与双击文件夹偏好保存到 `state.json`。

---

## 四、目录结构

```text
finder-explorer/
├── plugin.json                         # 插件清单（名称、描述、图标、推荐提示词）
├── mcp_config.json                     # 跨平台 MCP 服务注册配置（直接由 node 启动）
├── bin/finder-server                   # 可选的 macOS/Linux 启动脚本
├── server/index.mjs                    # 零依赖跨平台 Node.js MCP Server（tools + resources）
├── dist/
│   ├── inline.html                     # 消息流内嵌文件卡片（单文件自包含）
│   └── app.html                        # 侧边栏/全局文件浏览器（单文件自包含）
├── rules/AGENTS.md                     # 插件内置全局规则：产出后自动展示卡片
├── assets/logo.svg                     # 插件图标
└── examples/.agents/rules/
    └── finder-inline-card.md           # 可复用的工作区 .agents 规则模板
```

---

## 五、安装与使用

### 前置要求
* Windows / macOS / Linux
* Node.js（建议 v18+，并确保 `node` 在系统 `PATH` 中）

### 一键安装

直接将仓库克隆到 Antigravity 的全局插件目录：

**Windows (PowerShell)**：
```powershell
git clone https://github.com/Ueky2000/finder-explorer.git "$env:USERPROFILE\.gemini\config\plugins\finder-explorer"
```

**macOS / Linux**：
```bash
git clone https://github.com/Ueky2000/finder-explorer.git ~/.gemini/config/plugins/finder-explorer
```

安装完成后，Antigravity 会自动发现并加载 `finder-explorer`（也可在插件管理页启用/停用，或在工作区 `.agents/rules/` 中复制 `examples/.agents/rules/finder-inline-card.md`）。

### 使用方式
* **消息流内嵌卡片**：正常让 Antigravity 生成文档、脚本、报告或产物，回复末尾会自动附上文件卡片，**双击任意文件**即可在资源管理器 / 访达中定位；也可以直接让它“用卡片展示当前目录文件”。
* **侧边栏文件浏览器**：在右侧辅助栏点击 `+` → **Finder 浏览器**（或左侧边栏 **Finder 浏览器**），可切换 **目录浏览** 与 **最近产出**（自动扫描 `~/.gemini/antigravity/brain`），支持路径直达（`Ctrl/Cmd + L`）、收藏目录与关键字过滤。

---

## 六、License

[MIT](LICENSE)
