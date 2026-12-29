# Claude Code + DeepSeek 官方 API 安装配置指南

面向个人的 macOS / Linux / Windows 电脑：不登录 Anthropic 账号、不依赖 Anthropic 服务，让 **Claude Code** 通过 **DeepSeek 官方 API** 正常工作。

> 更新日期：2026-12-29  
> 适用版本：Claude Code 2.1.x；配置项以 DeepSeek 官方文档为准。

## 目录

- [1. 原理概览](#1-原理概览)
- [2. 前置准备](#2-前置准备)
- [3. 安装 Claude Code](#3-安装-claude-code)
- [4. 获取 DeepSeek API Key](#4-获取-deepseek-api-key)
- [5. 配置](#5-配置)
- [6. 验证是否生效](#6-验证是否生效)
- [7. 可选：减少非必要流量 / 关闭自动更新](#7-可选减少非必要流量--关闭自动更新)
- [8. 中国大陆网络说明](#8-中国大陆网络说明)
- [9. 常见问题排查](#9-常见问题排查)
- [10. 安全与合规注意事项](#10-安全与合规注意事项)
- [11. 模型选择与费用](#11-模型选择与费用)
- [12. 升级与卸载](#12-升级与卸载)
- [13. 参考链接](#13-参考链接)

---

## 1. 原理概览

Claude Code 默认把对话请求发往 Anthropic 官方 API。通过两个环境变量即可改变链路：

| 配置 | 作用 |
| --- | --- |
| `ANTHROPIC_BASE_URL=https://api.deepseek.com/anthropic` | 把请求地址指向 DeepSeek 的 Anthropic 兼容端点 |
| `ANTHROPIC_AUTH_TOKEN=<DeepSeek API Key>` | 用 DeepSeek 的 API Key 认证 |

配置完成后：

- 所有模型对话请求都发往 `api.deepseek.com`，**不经过 Anthropic 服务器**；
- 不需要 Anthropic 账号，不需要登录 Anthropic；
- 不会触发 Anthropic 对中国大陆 IP / 账号的地区封禁；
- DeepSeek 官方 API 本身在国内可直连使用。

Claude Code 客户端自身仍可能尝试访问 Anthropic / GitHub 域名做自动更新、遥测、错误上报、插件市场等（见第 7 节），这些不影响核心对话，可以选择关闭。

---

## 2. 前置准备

- 操作系统：macOS / Linux / Windows 10+（Windows 需要先安装 Git for Windows）
- Node.js **18+** 与 npm
- DeepSeek 账号，已充值 / 有余额，并创建一个 API Key
- 网络：能访问 `api.deepseek.com`（国内可直连）；安装和升级 Claude Code 需能访问 npm 仓库

检查本机环境：

```bash
node -v    # 需要 >= v18
npm -v
```

---

## 3. 安装 Claude Code

### 3.1 macOS / Linux

```bash
npm install -g @anthropic-ai/claude-code
claude --version
```

看到版本号即表示安装成功。

如果遇到 `EACCES` 全局安装权限错误，**不要用 sudo**，建议用 nvm 管理 Node，或把 npm 全局目录改到用户目录：

```bash
npm config set prefix "$HOME/.npm-global"
export PATH="$HOME/.npm-global/bin:$PATH"   # 写入 ~/.zshrc 或 ~/.bashrc
npm install -g @anthropic-ai/claude-code
```

### 3.2 Windows

1. 安装 [Node.js 18+](https://nodejs.org/en/download/)，或 `winget install OpenJS.NodeJS.LTS`；
2. 安装 [Git for Windows](https://git-scm.com/download/win)（Claude Code 依赖它）；
3. 在 PowerShell 中执行：

```powershell
npm install -g @anthropic-ai/claude-code
claude --version
```

如果提示 `claude` 不是可识别的命令，重开一个终端；仍不行就检查 npm 全局 bin 目录是否在 `PATH` 中（`npm prefix -g` 可查看）。

### 3.3 可选：npm 国内镜像（安装慢时使用）

```bash
npm install -g @anthropic-ai/claude-code --registry=https://registry.npmmirror.com
```

或者临时设置、用完恢复：

```bash
npm config set registry https://registry.npmmirror.com
# 恢复：
npm config set registry https://registry.npmjs.org
```

镜像站可能滞后于官方版本，升级时注意版本号。

### 3.4 安装阶段需要网络（npm 源）

`npm install -g @anthropic-ai/claude-code` 这一步**需要访问 npm 仓库**：

- 默认源是境外的 `https://registry.npmjs.org/`，会下载小体积的包装包 `@anthropic-ai/claude-code`，以及对应平台的原生二进制包（如 `@anthropic-ai/claude-code-linux-x64`，约 300 MB+）；
- 国内一般能访问 npmjs，但可能较慢；慢就换国内镜像（见 3.3）；
- 这一步和模型对话无关：安装完成后、配置正确时，对话只访问 `api.deepseek.com`，**不需要** Anthropic 的网络。

如果目标机器完全不能上网，可以在**相同操作系统 / CPU 架构**的联网机器上准备好再离线搬运：

1. 在联网机器上正常执行 `npm install -g @anthropic-ai/claude-code`；
2. 把整个已安装目录（`.../lib/node_modules/@anthropic-ai/claude-code`）拷到目标机；其中 `bin/claude.exe` 是原生独立二进制，也可以单独拷出来放到 `PATH` 中（如 `~/.local/bin/claude`，并 `chmod +x`）；
3. 在目标机执行 `claude --version` 确认可运行。

> 运行时不一定需要 Node，但用 npm 安装 / 升级包时需要 Node 和 npm 环境。

---

## 4. 获取 DeepSeek API Key

1. 打开 [DeepSeek 开放平台](https://platform.deepseek.com/) 注册 / 登录；
2. 在 [用量与充值](https://platform.deepseek.com/) 确认账户有余额（按 token 计费）；
3. 打开 [API Keys 页面](https://platform.deepseek.com/api_keys) 创建 Key，复制保存（通常只完整显示一次），形如 `sk-xxxxxxxx`；
4. 建议按用途命名 Key，一旦泄露立即删除并重建。

---

## 5. 配置

### 5.1 推荐方式：写入 `~/.claude/settings.json`

这种方式只对 Claude Code 生效，不污染 shell 环境，macOS / Linux / Windows 通用。

先创建目录：

```bash
mkdir -p ~/.claude
```

写入 `~/.claude/settings.json`（Windows 为 `%USERPROFILE%\.claude\settings.json`）：

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://api.deepseek.com/anthropic",
    "ANTHROPIC_AUTH_TOKEN": "sk-替换成你的DeepSeekKey",
    "ANTHROPIC_MODEL": "deepseek-flash[1m]",
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "deepseek-flash[1m]",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "deepseek-flash[1m]",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "deepseek-flash",
    "CLAUDE_CODE_SUBAGENT_MODEL": "deepseek-flash",
    "CLAUDE_CODE_EFFORT_LEVEL": "max",
    "CLAUDE_CODE_AUTO_COMPACT_WINDOW": "786432"
  }
}
```

要点：

- `env` 里所有值都必须是**字符串**（包括数字）；
- 如果 `settings.json` 已存在（比如已有 hooks、plugins 配置），请**合并** `env` 字段，不要覆盖原文件；
- JSON 不允许尾随逗号和注释，注意格式；
- 不要设置 `ANTHROPIC_API_KEY` 为 Anthropic 的 Key；如果环境里有旧的 Anthropic 相关变量，建议先清理；
- Linux / macOS 建议收紧权限，因为文件里有明文 Key：

```bash
chmod 700 ~/.claude
chmod 600 ~/.claude/settings.json
```

### 5.2 备选方式：Shell 环境变量

#### macOS / Linux

写入 `~/.zshrc`（或 `~/.bashrc`）后执行 `source ~/.zshrc`：

```bash
export ANTHROPIC_BASE_URL=https://api.deepseek.com/anthropic
export ANTHROPIC_AUTH_TOKEN='sk-替换成你的DeepSeekKey'
export ANTHROPIC_MODEL='deepseek-flash[1m]'
export ANTHROPIC_DEFAULT_OPUS_MODEL='deepseek-flash[1m]'
export ANTHROPIC_DEFAULT_SONNET_MODEL='deepseek-flash[1m]'
export ANTHROPIC_DEFAULT_HAIKU_MODEL='deepseek-flash'
export CLAUDE_CODE_SUBAGENT_MODEL='deepseek-flash'
export CLAUDE_CODE_EFFORT_LEVEL=max
export CLAUDE_CODE_AUTO_COMPACT_WINDOW=786432
```

> 带 `[1m]` 的值加单引号，避免 shell 把 `[1m]` 当通配符展开。

#### Windows PowerShell

只对当前会话生效：

```powershell
$env:ANTHROPIC_BASE_URL="https://api.deepseek.com/anthropic"
$env:ANTHROPIC_AUTH_TOKEN="sk-替换成你的DeepSeekKey"
$env:ANTHROPIC_MODEL="deepseek-flash[1m]"
$env:ANTHROPIC_DEFAULT_OPUS_MODEL="deepseek-flash[1m]"
$env:ANTHROPIC_DEFAULT_SONNET_MODEL="deepseek-flash[1m]"
$env:ANTHROPIC_DEFAULT_HAIKU_MODEL="deepseek-flash"
$env:CLAUDE_CODE_SUBAGENT_MODEL="deepseek-flash"
$env:CLAUDE_CODE_EFFORT_LEVEL="max"
$env:CLAUDE_CODE_AUTO_COMPACT_WINDOW="786432"
```

持久化到当前用户（新开终端生效）：

```powershell
[Environment]::SetEnvironmentVariable("ANTHROPIC_BASE_URL","https://api.deepseek.com/anthropic","User")
[Environment]::SetEnvironmentVariable("ANTHROPIC_AUTH_TOKEN","sk-替换成你的DeepSeekKey","User")
# 其余变量同理
```

也可以直接用 5.1 的 `settings.json` 方式，更省事。

### 5.3 环境变量一览

| 变量 | 值 | 说明 |
| --- | --- | --- |
| `ANTHROPIC_BASE_URL` | `https://api.deepseek.com/anthropic` | DeepSeek 的 Anthropic 兼容端点 |
| `ANTHROPIC_AUTH_TOKEN` | 你的 DeepSeek API Key | 发送为认证头 |
| `ANTHROPIC_MODEL` | `deepseek-flash[1m]` | 主模型（`[1m]` 表示启用 1M 上下文窗口） |
| `ANTHROPIC_DEFAULT_OPUS_MODEL` | `deepseek-flash[1m]` | `opus` 档位映射到的模型 |
| `ANTHROPIC_DEFAULT_SONNET_MODEL` | `deepseek-flash[1m]` | `sonnet` 档位映射到的模型 |
| `ANTHROPIC_DEFAULT_HAIKU_MODEL` | `deepseek-flash` | `haiku` 小模型档位 |
| `CLAUDE_CODE_SUBAGENT_MODEL` | `deepseek-flash` | 子代理使用的模型 |
| `CLAUDE_CODE_EFFORT_LEVEL` | `max` | 推理强度 |
| `CLAUDE_CODE_AUTO_COMPACT_WINDOW` | `786432` | 自动压缩上下文的窗口（768K） |

### 5.4 使用更强模型（可选）

DeepSeek 的 Anthropic 兼容层会按 Claude 模型名做映射：

- 以 `claude-opus` 开头 → `deepseek-v4-pro`
- 以 `claude-haiku` / `claude-sonnet` 开头 → `deepseek-flash`

上面的推荐配置把全部档位都显式指向 `deepseek-flash`，避免产生 V4 Pro 的更高费用。如果你想要更强的主模型，可以改成：

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://api.deepseek.com/anthropic",
    "ANTHROPIC_AUTH_TOKEN": "sk-替换成你的DeepSeekKey",
    "ANTHROPIC_MODEL": "deepseek-v4-pro",
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "deepseek-v4-pro",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "deepseek-v4-pro",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "deepseek-flash",
    "CLAUDE_CODE_SUBAGENT_MODEL": "deepseek-flash"
  }
}
```

注意：`deepseek-v4-pro` 按 V4 Pro 价格计费，请以[官方价格页](https://api-docs.deepseek.com/quick_start/pricing)为准。`[1m]` 后缀如遇模型参数报错，去掉后缀，只写 `deepseek-flash` 即可。

---

## 6. 验证是否生效

1. 重新打开一个终端，确认环境变量已加载（如果用 shell 方式配置）：

   ```bash
   echo "$ANTHROPIC_BASE_URL"
   ```

2. 进入任意项目目录：

   ```bash
   cd /path/to/your-project
   claude
   ```

   - 首次启动会显示引导 / 选择主题，正常走完即可；
   - **如果要求登录 Anthropic 账号**，说明配置没有生效，见第 9 节。

3. 在 Claude Code 里执行 `/status`，确认 base URL 指向 DeepSeek、模型为 `deepseek-flash`。

4. 对话测试：随便问一句，例如“只回复 OK”。

5. 非交互测试：

   ```bash
   claude -p "只回复 OK"
   ```

---

## 7. 可选：减少非必要流量 / 关闭自动更新

Claude Code 客户端自身还可能访问 Anthropic / GitHub 域名用于自动更新、遥测、错误上报、功能开关、插件市场等。这些请求被阻断时通常**不影响对话**，只是日志可能有报错。如果想尽量安静，可以在 `settings.json` 的 `env` 中增加：

```json
"CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC": "1",
"DISABLE_AUTOUPDATER": "1",
"DISABLE_ERROR_REPORTING": "1"
```

之后需要升级时手动执行：

```bash
npm install -g @anthropic-ai/claude-code@latest
```

插件市场（从 GitHub 拉取）在无代理网络下可能失败，属于预期现象，不影响基础对话。

---

## 8. 中国大陆网络说明

- **模型请求**：发往 `https://api.deepseek.com`，国内可直接访问，无需 VPN/代理；不经过 Anthropic，因此不存在 Anthropic 的地区封禁。
- **安装 / 升级**：走 npm 仓库，国内一般可访问但可能较慢，慢可换镜像（见 3.3）。
- **插件市场 / 部分客户端功能**：可能访问 GitHub 或 Anthropic 域名，无代理时可能超时，不影响使用。
- 如确实需要代理访问 GitHub，可设置 `HTTPS_PROXY` / `HTTP_PROXY`；请确保 `api.deepseek.com` 仍能直连（必要时加入 `NO_PROXY`）。
- 首次启动如果变慢，大多是客户端在尝试访问非必要域名，可按第 7 节关闭这些流量。

> 关于“地区封禁”：本方案使用 DeepSeek 的服务和 Key，对话请求不经过 Anthropic，所以不会触发 Anthropic 对大陆的限制。Claude Code 客户端本身是 Anthropic 发布的软件，仍受其许可协议约束；无法绝对保证 Anthropic 未来不在客户端层加入地区检测或限制第三方 endpoint，但截至本文写作时，这套接入是 DeepSeek 官方文档明确支持的方式。

---

## 9. 常见问题排查

| 现象 | 可能原因 | 解决 |
| --- | --- | --- |
| 仍然弹出 Anthropic 登录 / 要求 `/login` | `settings.json` 位置不对、JSON 语法错误、环境变量未生效；或残留旧登录态 | 检查文件路径 `~/.claude/settings.json` 与 JSON 格式；确认 `ANTHROPIC_AUTH_TOKEN` 已设置；确认 `ANTHROPIC_API_KEY` 没有指向 Anthropic；在 Claude Code 中 `/logout` 后重开；换新终端再试 |
| `400` / 模型不存在 | 模型名不对，或当前客户端不认 `[1m]` 后缀 | 去掉 `[1m]`，只写 `deepseek-flash`；确认没有用 `claude-*` 以外未映射的模型名 |
| `401` / 认证失败 | Key 复制错误、多余空格/换行、Key 被删 | 重新从平台复制；重新生成 Key 并更新配置 |
| `402` / 余额不足、`429` 限流 | 账户余额不足或超过速率限制 | 去 DeepSeek 平台充值；降低并发/频率，查看限流说明 |
| `npm install -g` 报 `EACCES` | 全局目录无写权限 | 不要用 sudo；改用 nvm 或 `npm config set prefix ~/.npm-global` 并把其 `bin` 加入 `PATH` |
| npm 安装超时 / 失败 | 访问 npmjs 慢 | 使用 `--registry=https://registry.npmmirror.com` 或配置代理 |
| 自动更新失败 | 非必要流量被阻断，或网络受限 | 不影响使用；手动 `npm install -g @anthropic-ai/claude-code@latest`；或按第 7 节关闭自动更新 |
| 连接 `api.deepseek.com` 失败 | DNS / 网络 / 代理问题 | `curl -I https://api.deepseek.com` 测试；检查代理与 `NO_PROXY` |
| Windows 提示找不到 `claude` | 新装的全局 bin 不在当前 `PATH` | 重开终端；用 `npm prefix -g` 找到路径并加入 `PATH` |
| 首次启动很慢 | 客户端在拉取非必要配置/遥测超时 | 等待，或按第 7 节设 `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1` |
| `/status` 显示的仍是 Anthropic | `ANTHROPIC_BASE_URL` 没生效 | 检查变量是否被其他 shell 配置覆盖；`settings.json` 是否在正确家目录 |

---

## 10. 安全与合规注意事项

- **不要把带 Key 的 `settings.json` 提交到 Git**，也不要发给别人；`chmod 600` 保护文件权限。
- Key 一旦泄露，立刻去 DeepSeek 平台删除并重新生成。
- **不要把自己在单位内网网关用的 Key 填到个人电脑或公开仓库**：内网地址在外部不可用，公司 Key 属于公司资产，存在泄露与吊销风险。
- 本文只适用于个人开发/学习；使用 DeepSeek 服务时请遵守其用户协议及当地法律法规。
- Claude Code 客户端为 Anthropic 软件，受其许可协议约束。本文只通过公开环境变量接入第三方兼容 API；如对客户端归属有顾虑，也可以选择完全开源的客户端（如 DeepSeek Harness、OpenCode、Codex CLI 等）接入 DeepSeek API。

---

## 11. 模型选择与费用

- DeepSeek API 按 token 计费（输入、输出、缓存命中价格不同），详见[官方价格页](https://api-docs.deepseek.com/quick_start/pricing)。
- 官方接入文档默认使用 `deepseek-flash`；`claude-opus*` 名会映射到 `deepseek-v4-pro`，按 V4 Pro 价格计费。
- 想省钱：保持第 5.1 节配置，把主模型和 opus/sonnet 都设为 `deepseek-flash`。
- 想要更强模型：把主模型 / opus 设为 `deepseek-v4-pro`。
- **Web Search**：DeepSeek 的 Anthropic 兼容 API 原生支持 Claude Code 的联网搜索；搜索请求本身不收费，但汇总搜索结果会额外消耗模型 token。
- 上下文缓存（KV Cache）可降低重复上下文的费用，长会话中更明显。

---

## 12. 升级与卸载

### 升级

```bash
npm install -g @anthropic-ai/claude-code@latest
claude --version
```

或在 Claude Code 内使用内置更新（如未关闭自动更新）。

### 卸载

```bash
npm uninstall -g @anthropic-ai/claude-code
```

如需同时清理个人配置（会删除会话历史、插件、MCP 配置，请先备份）：

```bash
rm -rf ~/.claude ~/.claude.json
```

Windows 下删除 `%USERPROFILE%\.claude` 和 `%USERPROFILE%\.claude.json`。

---

## 13. 参考链接

- [DeepSeek 官方：Integrate with Claude Code](https://api-docs.deepseek.com/quick_start/agent_integrations/claude_code/)
- [DeepSeek 官方：Using the Anthropic API](https://api-docs.deepseek.com/guides/anthropic_api/)
- [DeepSeek 开放平台](https://platform.deepseek.com/) / [API Keys](https://platform.deepseek.com/api_keys)
- [DeepSeek 模型与价格](https://api-docs.deepseek.com/quick_start/pricing)
- [Claude Code 官方文档：Settings](https://code.claude.com/docs/en/settings)

---

> 本文基于 DeepSeek 官方文档整理，配置值（模型名、环境变量）可能随版本更新，请留意官方文档的变更。
