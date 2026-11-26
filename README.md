# Antigravity Usage & Daily Analytics (`usage-tracker`)

仿照 OpenAI Codex (`/status`、`/usage` 与 Codex Usage 控制台) 为 **Google Antigravity** 打造的本地每日用量明细、Token 分析、滚动配额监控与会话下钻插件。

- 支持 **5 小时滚动窗口**、**今日用量**、**7 日滚动窗口** 与 **全历史统计**
- 自动读取 Antigravity 本地会话日志与标题注解，无需手动配置 API Key 或联网上传
- 提供对话内 / 侧边栏交互式 **Usage 仪表盘**（柱状图、90 天热力图、模型与工具占比、每日对话下钻、预算设置、CSV/JSON 导出）

---

## 核心功能

| 模块 | 对标 Codex 功能 | 说明 |
| --- | --- | --- |
| **5h / 今日 / 7d / 累计 KPI** | `/status` & 用量进度条 | 显示 Active Token (`Input + Output`)、Total Token (`含 Cache Read`)、缓存命中率、5h 最早过期重置倒计时 (`resets in Xh Ym`) |
| **每日用量柱状图** | Codex Usage 每日明细图 | 支持切换 `7D / 30D / 90D / All` 与 `Active / All` 口径；点击任意柱子立即联动当日明细 |
| **90 天活跃热力图** | `/usage` Streak & Heatmap | 统计 Active Days、Current Streak、Longest Streak 与 Peak Day |
| **每日明细表 & 24h 时段分布** | Daily Log & Session Breakdown | 展示每日 Sessions / Turns / Calls / Input / Cache Read / Output / Active / 估算费用 / 主力模型，并可查看当天每个对话的标题、工作区与工具调用数 |
| **模型 & 工具分布** | Model & Tool Analytics | 统计 `gemini-4-*` 等各模型调用占比，以及高频工具（如 `read_file`、`run_command`、`edit_file`）调用次数 |
| **预算配置 & 报表导出** | Configurable Budgets & Export | 可在面板 **Budgets** 抽屉自定义 5h / Daily / Weekly 预算及 API 等价费用开关；支持导出带 UTF-8 BOM 的 CSV 或 JSON |

---

## 系统要求

- **Google Antigravity**（Windows / macOS / Linux）
- **Node.js `>= 18`**（需可在终端运行 `node -v`）
- 终端用户**无需运行 `npm install`**：发布包（Release ZIP）中已包含打包后的 `dist/server.mjs`、`dist/hook.mjs` 与单文件界面 `dist/app.html`。

---

## 安装方式

### 方式一：下载 Release 压缩包一键安装（推荐）

1. 下载并解压 `antigravity-usage-tracker-v0.1.0.zip`（解压后进入包含 `install.ps1` / `install.sh` 的 `usage-tracker` 目录）。
2. 运行对应系统的安装脚本：

**Windows (PowerShell)：**

```powershell
# 全局安装到 %USERPROFILE%\.gemini\config\plugins\usage-tracker（所有项目生效，推荐）
powershell -ExecutionPolicy Bypass -File .\install.ps1 -Scope Global

# 或仅安装到当前工作区 .agents\plugins\usage-tracker
powershell -ExecutionPolicy Bypass -File .\install.ps1 -Scope Workspace -WorkspacePath "D:\你的项目路径"
```

**macOS / Linux (Bash)：**

```bash
chmod +x ./install.sh
# 全局安装到 ~/.gemini/config/plugins/usage-tracker
./install.sh --scope global

# 或工作区安装
./install.sh --scope workspace --workspace /path/to/your/project
```

3. 如果 Antigravity 正在运行，请在客户端的 **Plugins Manager** 中刷新或重开一次窗口使其加载新插件及 MCP Server（`usage-tracker_analytics`）。

### 方式二：使用 Antigravity CLI 安装

```bash
agy plugin install /path/to/usage-tracker
```

---

## 快速使用

安装完成后，可以通过以下三种方式查看用量：

1. **直接对话提问**（已内置 `rules/AGENTS.md` 与 `skills/usage-tracker/SKILL.md`，AI 会自动调用工具）：
   - `"打开 Antigravity 用量面板"` / `"查看每日用量详情"` -> 调用 `usage_dashboard` 渲染交互式 HTML 面板
   - `"类似 Codex /status 看看我现在的用量"` -> 调用 `usage_status`
   - `"看看最近 14 天每天用了多少 token，并展开今天每个对话明细"` -> 调用 `usage_daily`
   - `"导出最近 30 天的每日用量 CSV"` -> 调用 `usage_export`
2. **侧边栏 / 全局入口**：
   - 在 Antigravity 界面中点击 **`Usage`** 侧边栏/全局入口即可直接打开仪表盘，无需占用对话上下文。
3. **内置工具说明**：
   - `usage_dashboard` (`rangeDays`, `selectedDate`, `modelFilter`)
   - `usage_status` (`modelFilter`)
   - `usage_daily` (`days`, `date`, `modelFilter`)
   - `usage_export` (`format`, `rangeDays`, `outputPath`)

---

## 数据来源、Active vs Cache 说明与隐私

1. **纯本地读取，无任何外部上报**：
   - Token 与调用明细直接从本机 `~/.gemini/antigravity/brain/<conversationId>/.system_generated/logs/transcript.jsonl` 解析，会话标题从 `~/.gemini/antigravity/annotations/<conversationId>.pbtxt` 读取。
   - 内置轻量 Hook（`SessionStart` / `PostInvocation`）仅将当前对话的工作区路径与模型名称缓存至插件数据目录的 `workspace-map.json`。
   - 为加速大日志扫描，解析结果会按文件 `mtime` 与大小做增量缓存（`usage-cache.json`）。
2. **为什么默认区分 `Active Tokens` 和 `Cache Read`？**
   - Antigravity 每次多轮上下文请求会命中大量 Prompt Cache（`cache_read_tokens` 通常比未缓存输入 `input_tokens` 与生成输出 `output_tokens` 总和大 10–25 倍）。
   - 如果将缓存命中全部混入主柱状图，单日增量趋势会被掩盖。因此仪表盘默认以 **`Active = Input + Output`** 展示主力曲线与预算进度，同时在表格和指标卡中单独展示 **`Cache Read` 与缓存命中率**，你也可以随时点击顶部的 **`All (incl. Cache)`** 切换为全量视图。
3. **关于预算与估算费用**：
   - Antigravity 桌面端本地日志不记录云端账号剩余配额的实时官方数值，因此 5 小时 / 今日 / 7 日进度条以你在仪表盘 **Budgets** 抽屉中设定的本地预算为基准；美元费用为按模型费率表计算的 API 等价参考值（可在 **Budgets** 中关闭显示）。

---

## 卸载

**Windows (PowerShell)：**

```powershell
# 仅卸载插件文件（保留导出的 CSV/配置）
powershell -ExecutionPolicy Bypass -File .\uninstall.ps1 -Scope Global

# 连同缓存、配置与导出目录一起清理
powershell -ExecutionPolicy Bypass -File .\uninstall.ps1 -Scope Global -PurgeData
```

---

## 从源码构建与测试（开发者）

```bash
npm install
npm run build      # 使用 esbuild 打包 dist/server.mjs, dist/hook.mjs, dist/app.html
npm test           # 运行自动化测试（Hook、日志解析、5h 窗口、Stdio MCP 协议与工具调用）
npm run package    # 完整构建、测试并生成 release/antigravity-usage-tracker-v<version>.zip
```
