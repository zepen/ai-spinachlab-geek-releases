# AI Spinach Geek MCP

本地 MCP 服务：统一数据取数、序列建模、异步训练、预测与回测。支持彩票、股票、加密货币和本地自定义序列数据。用户在 Agent 工具中添加一次配置并提供 Geek API Key，之后启动/更新自动完成。

> 快速上手、可视化与常见问题

## 给用户的快速上手

不知道从哪开始，直接对 Agent 说：**“用 Geek 帮我快速上手”**。Agent 会调用 `geek_status` / `geek_guide`，按状态给出下一步提示。

第一次用只需三步：

1. **看状态**：说“帮我检查 Geek 状态” → `geek_status`（确认连接、订阅与可用数据源）
2. **训练模型**：说“用双色球最近 300 期训练一个 fast 模型” → `geek_train` 立即返回 `jobId`
3. **拿结果**：说“训练好了吗？然后预测并回测” → `geek_job` 轮询到 `status=succeeded` 拿 `modelId` → `geek_predict` → `geek_backtest(compact=true)`

常用说法：

| 我想…… | 可以直接对 Agent 说 | 底层工具 |
| --- | --- | --- |
| 了解能做什么 / 不会用 | 用 Geek 帮我快速上手 | `geek_guide` / `geek_status` |
| 训练并预测彩票 | 用双色球最近 300 期训练一个 fast 模型，完成后预测并回测 | `geek_train` → `geek_job` → `geek_predict` → `geek_backtest` |
| 预测体育赛程 | 用 sports_nba 训练一个快速模型，并预测接下来的 NBA 赛程 | `geek_train` → `geek_predict` |
| 分析股票 / 加密货币 | 分析苹果股票 AAPL 最近 5 年走势并预测未来 1 天 | `geek_data` → `geek_train` → `geek_predict` |
| 用本地数据 | 帮我导入这个 CSV 并训练预测 | `geek_data(import_dataset)` → `geek_train` → `geek_predict` |
| 找回之前的模型 | 列出我本机已训练的模型，用最新的预测一次 | `geek_models` → `geek_predict` |
| 可视化预测 / 回测结果 | 把最新模型回测最近 100 期并生成可视化报告 | `geek_report` |
| 报错/不会看日志 | 运行 Geek 诊断 | `geek_diagnose` |

提示：
- 训练/预测/回测可以异步执行：`geek_train` 返回 `jobId`，`geek_job` 轮询；返回结果里带 `nextStep` 指引下一步该调什么。
- 先用 `preset="fast"` 跑通流程，再按需换 `standard` / `deep`。
- 所有模型保存在本机 `~/.geek`，可用 `geek_models` 查看或删除。
- 支持 MCP Prompt 的客户端会额外提供 `geek-quickstart`、`geek-train-predict`、`geek-analyze-market`、`geek-visualize` 模板。

## 可视化与报告

预测/回测结果支持两种可视化方式：

1. **离线 HTML 报告（推荐）**
   ```text
   把最新模型回测最近 100 期并生成可视化报告
   ```
   Agent 会调用 `geek_report(model_id=..., kind="backtest")`（或 `kind="predict"`），在
   `~/.geek/reports/` 生成一个自包含 HTML 报告（纯内联 SVG/CSS，无需联网），返回
   `reportPath` / `reportUrl`、KPI 摘要和图表标题；在浏览器打开即可查看趋势图、命中分布、
   混淆矩阵、校准曲线、明细表等。传 `open_report=true` 可尝试自动打开浏览器。

2. **在对话里直接画图**
   在 `geek_predict` / `geek_backtest` 传 `include_visualization=true`（可与 `compact=true` 同用），
   返回的 `visualization` 字段包含：
   - `charts`：`line` / `bar` / `heatmap` 图表数据（`labels`、`series`、`matrix`）
   - `summary`：关键指标卡片
   - `text`：纯文本摘要（含 Unicode 走势/柱状图，适合纯文本客户端）
   Agent 可据此用 markdown、inline SVG 或 HTML artifact 展示图表。

也可以直接说“把结果可视化”，或使用 MCP Prompt `geek-visualize`；`geek_guide(topic="visualization")` 提供完整引导。

## 运行方式

```bash
npx -y @ai-spinachlab/geek-mcp
```

首次运行会：

1. 用 `GEEK_API_KEY` 向 `https://www.ai-spinachlab.com/api/geek/license` 换取短期 License；
2. 读取 GitHub Release 的稳定清单（`releases/latest/download/manifest.json`），按平台下载核心二进制到 `~/.geek/bin`（校验 sha256）；
3. 生成并缓存设备号到 `~/.geek/device_id`，License 缓存到 `~/.geek/license.json`；
4. 核心在首次业务工具调用时会向 `/api/geek/license/verify` 做二次校验（签名、设备、订阅、有效期），通过后缓存 30 分钟。

> 使用 Codex 等对启动超时敏感的客户端时，可先运行 `npx -y @ai-spinachlab/geek-mcp --prepare` 预下载核心，再接入 MCP，启动会快很多。

环境变量：

| 变量 | 必填 | 说明 |
| --- | --- | --- |
| `GEEK_API_KEY` | 是 | 用户中心 → Geek 生成，格式 `gk_live_...` |
| `GEEK_BASE_URL` | 否 | 默认 `https://www.ai-spinachlab.com` |
| `GEEK_GPU` | 否 | 设为 `cuda` 时优先下载 CUDA 核心；清单没有 CUDA 版本时回退 CPU 并提示 |
| `GEEK_DEVICE` | 否 | 强制计算设备：`cpu` / `cuda` / `mps`（默认自动选择；请求不可用设备时回退 CPU） |
| `GEEK_FORCE_CPU` | 否 | 设为 `1` 时等价于强制 `cpu`（优先于 `GEEK_DEVICE`） |
| `GEEK_DISABLE_MPS` | 否 | 设为 `1` 时不使用 MPS（连同进程内 MPS 失败自动回退一并关闭） |
| `GEEK_DISABLE_MKLDNN` | 否 | 设为 `1` 时关闭 CPU MKLDNN；设为 `0` 可在 Apple Silicon 上强制开启（默认 Apple Silicon 自动关闭） |
| `GEEK_DIAGNOSE` | 否 | 设为 `1` 时等同传 `--diagnose`（跳过 License 校验运行自检） |
| `GEEK_REPORTS_DIR` | 否 | 覆盖 `geek_report` 离线 HTML 报告输出目录（默认 `~/.geek/reports`） |
| `GEEK_LITE` | 否 | 设为 `1` 时优先下载轻量包（无训练/预测，仅状态与取数） |

## 问题诊断

遇到训练/预测报错（例如 Apple Silicon 上的 `could not create a primitive`）时，可运行自检并把输出发给技术支持：

```bash
# 无需 GEEK_API_KEY，诊断模式跳过 License 校验
npx -y @ai-spinachlab/geek-mcp --diagnose
```

输出包含操作系统/芯片、Python 与 torch/NumPy 版本、NumPy 互操作（`environment.numpy.interopOk`）、
MPS/MKLDNN 可用性，以及最小 LSTM 用例在 `mps`、`cpu`、关闭 MKLDNN、batch=2 与安全路径下的通过/失败结果。
也可在 Agent 中调用 `geek_diagnose` 工具获取同样的结构化结果（结果按进程缓存，传 `fresh=true` 可重新检测）。

> Intel Mac 旧版本（0.3.4 及以下）核心包内置 PyTorch 2.2.2 与 NumPy 2.x 不兼容，训练可能报
> `RuntimeError: Numpy is not available`。升级到 Geek 0.3.5+ 即可修复；诊断结果会通过 `hint` 字段提示，
> 无需反复重试训练或调整参数。

## 客户端配置

### Claude Desktop

编辑 Claude Desktop 配置文件，保存后**完全退出并重启 Claude Desktop**：

- macOS：`~/Library/Application Support/Claude/claude_desktop_config.json`
- Windows：`%APPDATA%\Claude\claude_desktop_config.json`

```json
{
  "mcpServers": {
    "ai-spinach-geek": {
      "command": "npx",
      "args": ["-y", "@ai-spinachlab/geek-mcp"],
      "env": {
        "GEEK_API_KEY": "gk_live_xxx",
        "GEEK_BASE_URL": "https://www.ai-spinachlab.com"
      }
    }
  }
}
```

Windows 版 Claude Desktop 如果找不到 `npx`，使用：

```json
{
  "mcpServers": {
    "ai-spinach-geek": {
      "command": "cmd",
      "args": ["/c", "npx", "-y", "@ai-spinachlab/geek-mcp"],
      "env": {
        "GEEK_API_KEY": "gk_live_xxx",
        "GEEK_BASE_URL": "https://www.ai-spinachlab.com"
      }
    }
  }
}
```

完整示例见 `configs/claude-desktop.json`。

### Codex CLI

编辑 `~/.codex/config.toml`：

```toml
[mcp_servers.ai_spinach_geek]
command = "npx"
args = ["-y", "@ai-spinachlab/geek-mcp"]
env = { GEEK_API_KEY = "你的key" }
# 或者从环境变量继承（推荐，避免把 Key 写进文件）：
# env_vars = ["GEEK_API_KEY"]

# 首次启动需下载并校验核心，给足启动时间
startup_timeout_sec = 300
# 训练/回测耗时较长，给足工具调用时间
tool_timeout_sec = 1800
```

建议先预热一次核心，让 Codex 后续启动更快：

```bash
npx -y @ai-spinachlab/geek-mcp --prepare
```

完整示例见 `configs/codex.config.toml`。

### WorkBuddy

安装 `connectors/workbuddy` connector，在 token 表单里填入 Geek API Key 即可。

### Claude Code

```bash
claude mcp add ai-spinach-geek \
  -e GEEK_API_KEY=你的key \
  -e GEEK_BASE_URL=https://www.ai-spinachlab.com \
  -- npx -y @ai-spinachlab/geek-mcp
```

或项目根目录 `.mcp.json`：

```json
{
  "mcpServers": {
    "ai-spinach-geek": {
      "command": "npx",
      "args": ["-y", "@ai-spinachlab/geek-mcp"],
      "env": { "GEEK_API_KEY": "你的key" }
    }
  }
}
```

### DeepSeek Harness

参考 `configs/deepseek-harness.mcp.yml`，在 MCP 配置中加入：

```yaml
- id: mcp-ai-spinach-geek
  name: '@deepseek-ai/dsh-mcp-client'
  config:
    serverName: ai_spinach_geek
    transport: stdio
    command: npx
    args:
      - '-y'
      - '@ai-spinachlab/geek-mcp'
    env:
      GEEK_API_KEY: !!js process.env.GEEK_API_KEY
      GEEK_BASE_URL: !!js process.env.GEEK_BASE_URL || 'https://www.ai-spinachlab.com'
    toolCallTimeoutMs: 1800000
```

`toolCallTimeoutMs` 建议保持 `1800000`，避免回测/首次下载数据时客户端提前超时。

## 工具

共 10 个：

| 工具 | 说明 |
| --- | --- |
| `geek_status` | 连接、Key、License、数据源、模型与任务状态（`activeJobs` / `recentJobs`，含心跳与队列位置），并返回 `onboarding` 下一步提示 |
| `geek_guide` | 新手引导（免鉴权）：工作流、可复制说法、数据源、预设与 FAQ |
| `geek_diagnose` | 环境与推理自检（OS/芯片、torch、NumPy 互操作、MPS/MKLDNN、最小 LSTM 用例） |
| `geek_data` | 统一数据工具：`sources` / `search` / `fetch` / `fixtures` / `list_datasets` / `import_dataset` / `delete_dataset` |
| `geek_train` | 异步启动训练，立即返回 `jobId`；支持 `preset=fast|standard|deep` |
| `geek_job` | 查询进度/结果/日志，或取消任务；成功时返回 `nextStep`；`wait_seconds` 上限 30 秒 |
| `geek_predict` | 用模型预测（自动适配彩票 / 连续序列 / 足球 / 篮球）；支持策略/池参数、`async_job` 与 `include_visualization` |
| `geek_backtest` | 回测（自动适配彩票 / 连续序列 / 足球 / 篮球）；支持策略/池参数、期号区间、`async_job` 与 `include_visualization` |
| `geek_report` | 生成离线 HTML 可视化报告（`kind=backtest|predict`），返回 `reportPath` / `reportUrl`；`open_report=true` 为非阻塞尝试 |
| `geek_models` | 列出 / 查看 / 删除本地模型 |

### 数据源

- 彩票内置 42 种：中国 8 种 + 美国（Powerball / Mega Millions）+ 香港、英国/欧洲、日本、澳大利亚、新加坡、台湾、巴西、俄罗斯，以及新增的加拿大、欧洲 EuroJackpot、日本 Loto 6 / Mini Loto、韩国、澳大利亚 TattsLotto / Oz Lotto / Set for Life、新西兰、菲律宾、马来西亚、荷兰、波兰、瑞士、英国 Lotto / Thunderball、越南、阿联酋等。
- 足球：`sports_epl`、`sports_laliga`、`sports_seriea`、`sports_bundesliga`、`sports_ligue1`（可用 `football:sports_epl` 形式）
- 篮球：`sports_nba`（可用 `basketball:sports_nba` 形式）
- 股票：`stock:<market>:<symbol>`，例如 `stock:cn:600519`、`stock:us:AAPL`（先用 `geek_data(action="search", kind="stock", query="...")` 查标的）
- 加密货币：`crypto:<symbol>`，例如 `crypto:BTCUSDT`
- 自定义：先用 `geek_data(action="import_dataset", path="...")` 导入本地 CSV/JSON，再用返回的 `custom:<id>`；网页端上传的数据仍只保存在浏览器本地。
- 足球/篮球未来赛程：`geek_data(action="fixtures", source="sports_epl")` / `geek_data(action="fixtures", source="sports_nba")`

`geek_data(action="fetch")` 默认返回紧凑摘要；需要完整数据时传 `include_data=true`。历史数据会写入本地缓存：彩票 6 小时、足球/篮球 12 小时、股票/加密货币 6 小时、赛程 15 分钟；过期后自动尝试刷新，网络失败时回退旧缓存，传 `refresh=true` 可强制刷新。

### 本地 GPU / Apple Silicon

`geek_status` 返回的 `compute.requested` 显示请求的计算设备（`auto` / `cpu` / `cuda` / `mps`），不会加载 torch 或初始化 GPU；实际使用的设备以 `geek_train` / `geek_predict` 返回的 `device` 字段为准。

- **macOS Apple Silicon**：发布的标准 macOS 核心自带 MPS 支持，`get_device()` 会自动选择 `mps`，一般无需额外配置；也可以在 MCP env 里设置 `GEEK_DEVICE=mps`。训练/预测结果中的 `device` 会显示实际设备。
- **NVIDIA Linux / Windows**：官方提供的 CPU 核心不包含 CUDA。如需使用 NVIDIA GPU：
  - 在 MCP env 中设置 `GEEK_DEVICE=cuda`（强制模型在 CUDA 上训练/推理，不可用时自动回退 CPU）；
  - 若已有 CUDA 核心，可设置 `GEEK_CORE_BIN=/path/to/geek-core-cuda` 直接指定，或设置 `GEEK_GPU=cuda` 让启动器尝试选择已发布的 CUDA 核心（没有对应资产时会回退 CPU 并提示）。
- 注意 CUDA 核心体积较大；没有 NVIDIA GPU 或未配置 CUDA 核心时保持默认即可使用 CPU。

### 性能与异步任务

`geek_backtest` / `geek_predict` 默认同步返回结果；长区间或大模型应传 `async_job=true`，立即返回 `jobId`，再用 `geek_job(job_id=...)` 轮询结果。所有 `wait_seconds` 均有 30 秒上限，避免单次 MCP 调用长时间阻塞。号码池 inclusion 采样次数可通过 `pool_samples` 调整（默认 400，范围 50~5000，越大越稳定但更慢；可用 `geek_predict` / `geek_backtest` 传参）。`geek_backtest` 可传 `compact=true` 省略逐期明细和最后一个 `output`，并用 `max_periods_returned` 控制明细数量，适合 Agent 节省上下文。

### 训练与异步任务

`geek_train` 会立即返回 `jobId`，后台 worker 在独立进程中执行训练，并把进度写入 `~/.geek/jobs/<jobId>.json`。Agent 应使用 `geek_job(job_id=...)` 轮询，而不是让单次工具调用等待训练结束。默认最多同时运行 1 个训练任务（可用 `GEEK_MAX_TRAIN_JOBS` 调整），其余任务处于 `queued` 并返回 `queuePosition`，前一个完成后自动启动；worker 定期写心跳，进程退出或心跳超时会在轮询时自动标记失败并附日志尾部。

- `preset`：`fast` / `standard` / `deep`（控制默认轮次、隐藏层大小、数据量等）
- 彩票训练自动进入离散序列模型；股票 / 加密货币 / 自定义时间序列进入连续序列模型
- 连续序列支持 `mode=regression|direction`、`horizon>=1`、`target=<channel>`、`window_size`
- 高级参数通过可选 `options` 传入（如 `hidden_size`、`layers`、`dropout`、`red_head`、`red_arch`）
- `geek_train(..., wait_seconds=...)` 可在最多 30 秒内等待，适合快速测试；长训练请直接返回 `jobId` 后轮询

示例：

```text
用双色球最近 300 期训练一个快速模型，然后回测最近 100 期。
用 stock:us:AAPL 最近 5 年数据训练一个多步预测模型。
```

## 数据接口（Geek 鉴权）

统一数据接口为 `GET /api/geek/data`（旧的 `/api/geek/lottery` 仍保留），需携带 Geek API Key：

```bash
curl -H "Authorization: Bearer gk_live_xxx" \
  "https://www.ai-spinachlab.com/api/geek/data?type=lottery&source=ssq&limit=5"
```

参数示例：
- 彩票：`type=lottery&source=ssq&limit=5`（所有 42 个内置玩法）
- 股票搜索：`type=stock&action=search&q=茅台`
- 股票历史：`type=stock&action=history&market=cn&symbol=600519&range=5y`
- 加密货币搜索：`type=crypto&action=search&q=BTC`
- 加密货币历史：`type=crypto&action=history&symbol=BTCUSDT&range=5y`

彩票返回 `{ success: true, type: "lottery", source, total, currentNumber, data }`（最新在前）；市场数据返回 `rows`（旧→新）。

错误码：`INVALID_KEY` / `KEY_EXPIRED` / `GEEK_INACTIVE` / `UNSUPPORTED_SOURCE` / `FETCH_FAILED`。

## 验证接入是否成功

按顺序验证：

1. `geek_status` → 返回连接、License、数据源、模型与任务概况，例如：

```json
{
  "connected": true,
  "version": "0.3.6",
  "plan": "geek",
  "keyValid": true,
  "subscriptionActive": true,
  "licenseExpiresAt": "2026-12-03T12:00:00+00:00",
  "deviceId": "...",
  "baseUrl": "https://www.ai-spinachlab.com"
}
```

2. 自检统一数据接口（需真实 Key）：
   ```bash
   curl -H "Authorization: Bearer gk_live_xxx" \
     "https://www.ai-spinachlab.com/api/geek/data?type=lottery&source=ssq&limit=5"
   ```
   返回 `success: true` 即数据链路正常。

3. 调用 `geek_data(action="fetch", source="ssq", limit=20)` → 返回期数/样本，确认 MCP 侧取数正常。

4. 调用 `geek_train(data_source="ssq", preset="fast")` → 立即返回 `jobId`；再用 `geek_job(job_id=...)` 轮询直到 `succeeded`。

5. 用返回的 `modelId` 调用 `geek_predict` / `geek_backtest`，确认全链路打通。

## 常见错误

| code | 含义 |
| --- | --- |
| `INVALID_KEY` | API Key 无效 |
| `KEY_EXPIRED` | API Key 已过期 |
| `GEEK_INACTIVE` | Geek 订阅未开通/已过期 |
| `DEVICE_LIMIT` | 设备数已达上限（3 台） |
| `DEVICE_REVOKED` | 当前设备已被撤销 |
| `UNSUPPORTED_SOURCE` | 数据接口不支持该 `dataSource` |
| `FETCH_FAILED` | 上游数据源抓取失败 |
| `INVALID_LICENSE` | License 签名或内容无效 |
| `LICENSE_EXPIRED` | License 已过期 |
| `DEVICE_MISMATCH` | token 与设备号不一致 |
| `DEVICE_UNKNOWN` | 设备未注册 |

启动器失败时会把 `[geek-mcp] ...` 错误输出到 stderr，Agent 工具会显示 MCP 启动失败。
