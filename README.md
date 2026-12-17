# Codex 桌面端连接失败排查与修复记录（Windows）

> 记录时间：2026-12-17
> 适用症状：Web 端访问 ChatGPT 正常，但 Codex 桌面端「模型提供商与网关」中 OpenAI 内置提供商测试连接显示 `timeout` /「推理测试失败。请检查端点、模型、凭据和区域，然后重试。」

## 一、问题现象

- 浏览器访问 `chatgpt.com` 正常。
- Codex 桌面端（OpenAI.Codex 26.1212.5555.0，`ChatGPT.exe` + `codex.exe`）中：
  - 提供商：OpenAI 内置提供商
  - 状态：未成功
  - 报错：`timeout`
  - 提示：`推理测试失败。请检查端点、模型、凭据和区域，然后重试。`

## 二、环境信息

| 项目 | 值 |
| --- | --- |
| 系统 | Windows（PowerShell 5） |
| Codex 配置目录 | `%USERPROFILE%\.codex\` |
| Codex 主配置 | `%USERPROFILE%\.codex\config.toml` |
| Codex 日志库 | `%USERPROFILE%\.codex\logs_2.sqlite` |
| Codex 登录态 | `%USERPROFILE%\.codex\auth.json`（ChatGPT OAuth 登录） |
| cc-switch 数据 | `%USERPROFILE%\.cc-switch\cc-switch.db` |
| 本地代理 | v2rayN + sing-box，混合端口 `127.0.0.1:10808`（系统代理已开启） |

## 三、根因

1. `config.toml` 当前生效的是内置提供商：

   ```toml
   model_provider = "openai"
   model = "gpt-6.3-astra"
   ```

   内置 OpenAI 提供商需要访问 `chatgpt.com` / `api.openai.com`。

2. 本机直连 OpenAI 域名不通（DNS 被污染，TCP 443 直连超时）：

   - `api.openai.com` → 解析到 `23.234.30.58`（污染 IP）
   - `chatgpt.com` → 解析到 `108.160.161.83`（污染 IP）
   - 直连 443：`TcpTestSucceeded=False`，curl 直连 `Connection timed out`

3. 浏览器能访问 ChatGPT，是因为浏览器走了 Windows 系统代理 `127.0.0.1:10808`；而 Codex 桌面端进程启动时没有代理环境变量，也不会自动走系统代理，日志中反复出现：

   ```text
   failed to connect ... wss://chatgpt.com/backend-api/wham/remote/control/server
   IO error: ... (os error 10060)  # 连接超时
   IO error: ... (os error 10061)  # 连接被拒绝
   ```

4. 附带发现（与本次超时无直接关系，但切换中转时会踩坑）：
   - cc-switch 当前 Codex 提供商为 `xinghe`（星河 API，`https://xinghe.xin/v1`，模型 `gpt-5.5`），与 `config.toml` 中的 `openai` 不一致。
   - cc-switch 中保存的星河 Key 以及 `config.toml` `[shell_environment_policy]` 中明文写死的 Key，请求 `https://xinghe.xin/v1` 均返回 `401 Invalid token`，说明中转 Key 已失效。

## 四、修复方案：给 Codex 配置用户级代理环境变量

在 PowerShell 中执行（端口按本机 v2rayN 实际端口替换）：

```powershell
$proxy = 'http://127.0.0.1:10808'   # v2rayN 本地混合端口
$noProxy = 'localhost,127.0.0.1,::1'

foreach ($n in @('HTTP_PROXY','HTTPS_PROXY','ALL_PROXY')) {
  [Environment]::SetEnvironmentVariable($n, $proxy, 'User')
}
[Environment]::SetEnvironmentVariable('NO_PROXY', $noProxy, 'User')
```

随后**完全退出 Codex（包含托盘及 `ChatGPT.exe` / `codex.exe` 相关进程）并重新启动**，新进程才会继承新的环境变量。

## 五、验证结果

- `Get-NetTCPConnection` 可见新的 Codex 进程与 `127.0.0.1:10808` 建立大量 `Established` 连接。
- 日志出现：

  ```text
  successfully connected to Responses WebSocket status=101
  Request completed method=POST url=https://chatgpt.com/backend-api/... status=200 OK
  ```

- 在 Codex 对话中发送测试消息「连接测试：请只回复两个字 收到」，模型正常回复「收到」。
- Codex 设置页「模型提供商与网关」中 OpenAI 内置提供商显示绿色「已连接」。

## 六、下次无法访问时的复盘排查步骤

### 1. 检查代理进程和端口

```powershell
Get-Process sing-box -ErrorAction SilentlyContinue | Select-Object Id,Path
Test-NetConnection 127.0.0.1 -Port 10808 -InformationLevel Quiet
```

### 2. 检查环境变量和系统代理端口

```powershell
Get-ItemProperty 'HKCU:\Environment' | Select-Object HTTP_PROXY,HTTPS_PROXY,ALL_PROXY,NO_PROXY
(Get-ItemProperty 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Internet Settings').ProxyServer
```

### 3. 对比直连与经代理访问

```powershell
curl.exe -s -o NUL -w "direct => http=%{http_code} err=%{errormsg}`n" --max-time 8 https://chatgpt.com/
curl.exe -s -o NUL -w "proxy  => http=%{http_code} err=%{errormsg}`n" --max-time 10 -x http://127.0.0.1:10808 https://chatgpt.com/
```

- 直连超时、经代理返回 200：代理正常，问题在 Codex 没有走代理（检查环境变量 + 是否重启 Codex）。
- 经代理也超时：v2rayN 节点异常，切换节点或检查订阅。

### 4. 查看 Codex 日志最近的网络错误

```powershell
$sqlite = "$env:LOCALAPPDATA\ApiCodexOneClick\tmp\tools\sqlite3.exe"   # 任意 sqlite3 CLI 均可
$db = "$env:USERPROFILE\.codex\logs_2.sqlite"
& $sqlite $db "SELECT datetime(ts,'unixepoch','+8 hours') AS t, level, target, substr(feedback_log_body,1,300) FROM logs WHERE level IN ('ERROR','WARN') ORDER BY id DESC LIMIT 15;"
```

重点看是否出现 `os error 10060` / `10061`、`timed out`、`failed to connect`。

### 5. v2rayN 端口变更时更新环境变量

只需改 3 个（`NO_PROXY` 不含端口，无需修改）：

```powershell
$proxy = 'http://127.0.0.1:新端口'
foreach ($n in @('HTTP_PROXY','HTTPS_PROXY','ALL_PROXY')) {
  [Environment]::SetEnvironmentVariable($n, $proxy, 'User')
}
```

然后完全退出并重启 Codex，用第 3 步的 curl 命令验证新端口返回 200。

图形界面路径：`Win + R` → `sysdm.cpl` → 高级 → 环境变量 → 用户变量，修改 `HTTP_PROXY`、`HTTPS_PROXY`、`ALL_PROXY`。

### 6. 若想改回第三方中转（星河 API 等）

1. 先确认中转服务可用、Key 有效：

   ```powershell
   curl.exe -s -o NUL -w "http=%{http_code}`n" --max-time 15 -H "Authorization: Bearer <KEY>" https://xinghe.xin/v1/models
   ```

   正常不应返回 `401 Invalid token`。
2. 在 Codex 桌面端或 cc-switch 中切回对应提供商（`config.toml` 中 `model_provider` 与 `[model_providers.*]` 要一致，模型名也要匹配）。
3. `xinghe.xin` 直连 443 可通，走中转不需要代理；但内置 OpenAI 提供商仍然需要代理。

## 七、回退方式

```powershell
foreach ($n in @('HTTP_PROXY','HTTPS_PROXY','ALL_PROXY','NO_PROXY')) {
  [Environment]::SetEnvironmentVariable($n, $null, 'User')
}
```

回退后重启 Codex，会恢复直连状态（即重新出现 timeout）。

## 八、风险与注意事项

1. 用户级代理环境变量是全局的，`git`、`pip`、`npm` 等 CLI 也会读取；**v2rayN 未启动时这些工具可能连不上网**。`NO_PROXY` 已排除本机地址。
2. v2rayN 端口变更后必须同步更新 3 个环境变量并重启 Codex。
3. `config.toml` 的 `[shell_environment_policy]` 中曾明文存放 API Key（已失效），建议改用环境变量或 auth command 读取；**不要把含 Key 的配置文件提交到 Git**。
4. 日志中若仍有远端插件目录同步 451、模型列表刷新偶发超时，不影响对话与推理；主线 WebSocket 推理正常即可。
5. 本记录不含任何真实 API Key，仓库中的命令请按本机实际路径与端口调整。
