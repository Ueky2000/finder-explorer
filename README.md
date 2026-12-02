# Finder Explorer (`finder-explorer`)

一个零外部依赖的 **跨平台 Antigravity MCP App 插件**（支持 **Windows**、**macOS** 与 **Linux**）。

在 Antigravity 对话中创建、修改、导出或引用本地文件时，自动在消息流中附带一张精简的文件卡片——支持**直接打开文件**、**一键打开所在目录并高亮定位**，或直接**双击行**唤起系统文件管理器（Windows 资源管理器 / macOS 访达）。

> 本项目基于 [jinxingtaire/finder-explorer](https://github.com/jinxingtaire/finder-explorer) 改造，新增完整 Windows / Linux 跨平台支持并精简了卡片交互与侧边栏入口。

---

## 核心功能

### 1. 消息流内嵌文件卡片（`show_files_inline`）
- **自动附带**：内置全局规则（[rules/AGENTS.md](rules/AGENTS.md)），凡是本轮创建、修改、导出或在回复中引用了本地文件，Agent 会在回复末尾自动汇总附带一张可交互卡片。
- **极简两按钮**：
  - **`打开`**：使用系统默认程序直接打开文件；
  - **`所在目录`**（macOS 显示 `访达`）：打开系统文件管理器并高亮选中该文件（同时支持直接**双击行**触发）。
- **干净无干扰**：无多余提示胶囊与成功弹窗，仅在出错时提示。

### 2. 侧边栏文件浏览器（`open_finder_browser`）
- 可从 Antigravity 右侧辅助栏 `+` → **Finder 浏览器** 打开（默认不占用左侧边栏全局「插件」区）。
- **目录浏览**：支持 Windows 盘符与 Unix 根目录面包屑、快捷目录（当前工作区、桌面、下载、文稿、收藏夹）、`Ctrl/Cmd + L` 路径直达、关键字过滤与排序。
- **最近产出**：自动扫描 `~/.gemini/antigravity/brain`，按时间汇总最近会话的 Artifact 与产出文件，双击直接定位。

### 3. 直接定位工具（`reveal_in_finder`）
- 对话中可直接让 Agent“在资源管理器/访达中定位某某文件”，立即弹出系统文件管理器并高亮选中目标。

---

## 为什么采用内嵌卡片，而不是给原生链接加右键菜单？

Antigravity 对话气泡里的蓝色 `file://` 链接及右键「复制」菜单由客户端原生渲染，目前插件 API **不支持**扩展原生右键菜单或拦截原生链接点击事件。因此本插件通过 **MCP Apps（SEP-1865）** 在消息流中渲染独立交互卡片来实现一键打开与目录定位。

---

## 跨平台实现细节

| 能力 | Windows | macOS | Linux |
| :--- | :--- | :--- | :--- |
| **MCP 启动方式** | `node server/index.mjs`（无需 Bash） | `node server/index.mjs` | `node server/index.mjs` |
| **定位并高亮文件** | `explorer.exe /select,"<path>"`（verbatim 参数 + detached） | `open -R <path>` | `xdg-open <parentDir>` |
| **系统默认打开** | PowerShell `Start-Process -FilePath`（兼容 PS 5.1 & 7+） | `open <path>` | `xdg-open <path>` |
| **路径解析** | 支持 `C:\...`、`file:///C:/...`、`~\...` 与中文/空格路径 | 支持 `/...`、`file:///...`、`~/...` | 支持 `/...`、`file:///...`、`~/...` |

---

## 安装与使用

### 前置要求
- **Windows / macOS / Linux**
- **Node.js v18+**（确保 `node` 已加入系统 `PATH`）

### 一键安装

将仓库克隆到 Antigravity 的全局插件目录即可：

**Windows (PowerShell)**：
```powershell
git clone https://github.com/Ueky2000/finder-explorer.git "$env:USERPROFILE\.gemini\config\plugins\finder-explorer"
```

**macOS / Linux**：
```bash
git clone https://github.com/Ueky2000/finder-explorer.git ~/.gemini/config/plugins/finder-explorer
```

克隆完成后，重启 Antigravity 或在插件管理页刷新并启用 **Finder 浏览器** 即可生效。

### 更新插件

**Windows (PowerShell)**：
```powershell
git -C "$env:USERPROFILE\.gemini\config\plugins\finder-explorer" pull
```

**macOS / Linux**：
```bash
git -C ~/.gemini/config/plugins/finder-explorer pull
```

---

## 目录结构

```text
finder-explorer/
├── plugin.json                         # 插件清单（名称、版本、图标、推荐提示词）
├── mcp_config.json                     # 跨平台 MCP 启动配置（直接调用 node）
├── server/index.mjs                    # 零依赖跨平台 stdio MCP Server（tools + resources）
├── dist/
│   ├── inline.html                     # 消息流内嵌文件卡片（单文件自包含）
│   └── app.html                        # 右侧辅助栏文件浏览器（单文件自包含）
├── rules/AGENTS.md                     # 插件内置全局规则：涉及本地文件时自动附带卡片
├── assets/logo.svg                     # 插件图标
└── examples/.agents/rules/
    └── finder-inline-card.md           # 可选的工作区级 .agents 规则模板
```

---

## License

[MIT](LICENSE)
