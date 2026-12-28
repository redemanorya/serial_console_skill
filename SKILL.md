---
name: emserial-debug
description: >
  Use serial console on Windows to inspect serial sessions, read embedded UART
  firmware logs, and send serial test commands through the running GUI.
---

# serial console 串口调试（Windows 通用版）

## 何时调用此 Skill

- 读取串口日志，验证烧录后的启动顺序，排查反复复位、卡死、HardFault、断言和外设初始化失败。
- 对照设备协议、日志打印点和可用的固件源码，分析 HCI、ACL/L2CAP、LMP 帧及混行告警。
- 通过已确认的 COM 口和设备协议发送测试帧，再检查响应。
- 查询 GUI 已打开的会话或导出串口日志。

## GUI / CLI 分工原则

| 职责 | GUI | CLI |
|------|:---:|:---:|
| 创建/配置串口会话 | ✅ 主 | ✅ 辅助 |
| 实时查看日志 | ✅ 主 | ✅ 辅助 |
| 自动化测试 | ❌ | ✅ 主 |
| 批量发送命令 | ❌ | ✅ 主 |
| 日志导出 | ✅ | ✅ |
| 终端交互（SSH/CMD） | ✅ | ✅ |
| AI Agent 调用 | ❌ | ✅ 唯一 |

> GUI 持有串口，自动化通过配套 CLI 和本机 IPC 进行。IPC 失败时先查 GUI、用户会话和权限，不用 pySerial 绕过 GUI 抢占串口。
>
> **只读任务**保留现有连接和显示设置。不发送、不复位、不清空或暂停日志、不重连、不切换 DTR/RTS。仅在用户已授权相应操作且目标明确时执行写入或变更。下文的命令按需选用，勿整篇顺序执行。

## 定位本机 CLI

Windows 安装包和便携版都包含 `serial-monitor.exe`、`serial-monitor-cli.exe` 及 Qt 运行库。在同一台 Windows 电脑、同一个用户会话中启动 GUI，并用本机 PowerShell 调用配套的 CLI。GUI 持有 COM 口，CLI 通过本机 IPC 与 GUI 交互。

以下代码依次查找显式指定的 CLI、Windows 安装记录、默认安装目录，以及 `EMBER_TOOL\dist` 根目录中的便携版。将 `EMBER_TOOL` 设为项目根目录即可启用便携版查找。旧版放在 `dist\version` 下。手动解压到其他目录，或需要使用特定版本时，将 `SERIAL_MONITOR_CLI` 设为配套 CLI 的完整路径。

```powershell
# 可选，显式指定便携包或自定义安装目录中的 CLI
# $env:SERIAL_MONITOR_CLI = 'D:\Tools\serial console\serial-monitor-cli.exe'

if ($env:SERIAL_MONITOR_CLI) {
    $CLI = $env:SERIAL_MONITOR_CLI
} else {
    $uninstallKey = 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Uninstall\{B8F7A3D2-9C4E-4A1B-8F6D-3E2C5A7B9D1F}_is1'
    $registeredDir = $null
    try {
        $registeredDir = Get-ItemPropertyValue -LiteralPath $uninstallKey -Name InstallLocation -ErrorAction Stop
    } catch {
        # 未安装、安装信息不完整或无法读取注册表时，继续查找默认目录和便携包。
    }
    $directories = @($registeredDir, (Join-Path $env:LOCALAPPDATA 'Programs\serial_console'))
    if ($env:EMBER_TOOL) {
        $dist = Join-Path $env:EMBER_TOOL 'dist'
        $packagePattern = '^SerialDebugPlatform-v(?<version>\d+\.\d+\.\d+)(?:-rc(?<rc>[1-9]\d*))?-Windows-x64(?:-LogColor)?$'
        $portable = foreach ($folder in (Get-ChildItem -LiteralPath $dist -Directory -ErrorAction SilentlyContinue)) {
            if ($folder.Name -match $packagePattern -and
                (Test-Path -LiteralPath (Join-Path $folder.FullName 'serial-monitor.exe') -PathType Leaf)) {
                [pscustomobject]@{
                    Directory = $folder.FullName
                    Version = [version]$Matches['version']
                    ReleaseOrder = if ($Matches['rc']) { [long]$Matches['rc'] } else { [long]::MaxValue }
                }
            }
        }
        foreach ($package in ($portable | Sort-Object -Property Version, ReleaseOrder -Descending)) {
            $directories += $package.Directory
        }
    }

    $CLI = foreach ($directory in $directories) {
        if ($directory) {
            $candidate = Join-Path $directory 'serial-monitor-cli.exe'
            if (Test-Path -LiteralPath $candidate -PathType Leaf) {
                $candidate
                break
            }
        }
    }
}

if (-not $CLI -or -not (Test-Path -LiteralPath $CLI -PathType Leaf)) {
    throw '找不到 serial-monitor-cli.exe，请检查安装路径或设置 SERIAL_MONITOR_CLI。'
}
$CLI = (Get-Item -LiteralPath $CLI).FullName
$GUI = Join-Path (Split-Path -LiteralPath $CLI) 'serial-monitor.exe'
```

命令示例使用 `& $CLI`，可正确处理带空格的路径。如果执行工具为每条命令开启新 Shell，在同一次调用中定位 CLI 并执行，或使用已定位的完整路径。使用 Git Bash 时，可在定位后通过 `cygpath -u` 转换路径，再用 `"$CLI"` 调用。

## 检查 GUI 和 IPC

1. 确认同目录 GUI 已运行，在关于界面核对版本。需要用户启动时，安装版从开始菜单打开，便携版打开定位到的 `serial-monitor.exe`。
2. 查询设备、会话和目标端口。将下方 `COM7` 换成实际端口，后续示例沿用 `$port`。

```powershell
& $CLI --version
& $CLI --help
& $CLI --list
& $CLI --list-tabs --json
$port = 'COM7'
& $CLI --get-status -p $port --json
```

核对 `success=true`、`data.port` 与目标一致、`data.tab_type=serial`。实时监听、等待和发送还要求 `data.connected=true`。断开时若仍能读到缓存，注明是历史记录。

`--list` 只列出可用设备。会话列表的类型在 `data.tabs[].type`，指定串口的状态查询用 `data.tab_type`。找不到目标时先核对端口和会话，不自动改用当前 Tab。

出现 IPC 权限错误时，先确认 GUI 和 Agent 在同一台电脑及同一 Windows 用户会话下运行，再检查 Agent 是否有权限运行本机 CLI 和访问 IPC。云端执行环境需要本机代理才能访问这个 IPC。

---

## 选择日志读取方式

- **查看当前日志**。用户只说“读一下日志”时，执行 `& $CLI --get-logs 100 -p $port --json`，一次读取最近 100 条缓存后结束。按需调整条数，单次最多返回 500 条。说明缓存覆盖的时间范围。
- **持续采样**。用户要求持续观察时，先明确时长或停止条件。用 `& $CLI -p $port --json` 监听新日志，满足条件后结束该 CLI。只解析有效的 JSON 行，按端口和字段区分日志、连接状态与启停提示。
- **跟踪蓝牙解析**。分批查询 `--get-hci` 和 `--get-logs`，按时间戳、方向、原始字节及相邻记录顺序匹配重叠区。窗口内的 `row` 会变化，重复帧也可能真实存在。没有可靠重叠时标明可能的缺口，不直接累加每批的帧数。
- **等待特定事件**。只关心下一次出现的文本或字节时，使用下一节的等待命令。已发生的事件查缓存。

## 按事件等待新数据（v2.0.2 起）

先核对同目录 GUI 和 CLI 的版本与端口。用 `& $CLI --help` 检查是否支持 `--wait-for`。等待时保持当前 CLI 进程运行，给外层命令预留比 `--timeout` 更长的执行时间。只有等待命令运行期间才会监听，没有后台唤醒 Agent 的服务。

```powershell
& $CLI -p $port --get-status --json
& $CLI -p $port --wait-for "LineIn Play Init" --timeout 15 --json
& $CLI -p $port --wait-hex "04 0E 04 01 03 0C 00" --timeout 5 --json
```

以上为独立示例，按实际目标选择。等待在 GUI 确认接收边界后开始，仅匹配该串口新收到的字节，可跨多次读取。文本为区分大小写的 UTF-8 字面量，HEX 必须为完整字节。超时按秒指定，默认 5，范围 1–3600。匹配即返回，无须等足超时时间。已有日志使用 `--get-logs N -p PORT --json` 回看，单次最多 500 条。

等待结果 JSON 的 `success`、`port`、`sent_bytes`、`elapsed_ms` 在顶层。匹配时另有 `raw_hex`、`match_offset`、`match_bytes`、`timestamp`。偏移按字节计，返回的匹配窗口可能只含部分帧。按实际协议核验长度、ID、状态及 CRC。匹配到帧头不能判定命令成功。

退出码 0 表示匹配，1 表示参数有误，2 表示 IPC 异常，4 表示端口、版本或写入错误，5 表示超时。异常时先查连接、收发计数和原始日志，禁止因等待失败直接重复发包。旧版 GUI 或 CLI 使用原有的状态查询、实时监听或日志回读流程。

## CLI 命令速查

### 状态与信息

| 命令 | 说明 |
|------|------|
| `& $CLI --list` | 列出可用串口设备 |
| `& $CLI --get-status -p PORT --json` | 查询指定串口的连接状态、Tab 索引、类型和 RX/TX 统计 |
| `& $CLI --get-logs N -p PORT --json` | 读取指定串口最近 N 条日志，单次最多 500 条 |
| `& $CLI --get-hci N -p PORT --json` | 从最近 N 条记录读取 HCI、ACL/L2CAP、LMP 解析结果 |
| `& $CLI --list-tabs` | 列出所有 Tab（串口/终端/SSH） |

### 连接管理

| 命令 | 说明 |
|------|------|
| `& $CLI --connect PORT` | 通过 GUI 连接指定串口 |
| `& $CLI --connect PORT --baudrate RATE` | 连接并指定波特率（支持自定义值如 `500000`） |
| `& $CLI --switch-tab INDEX` | 切换到指定 Tab |
| `& $CLI --close-tab INDEX` | 关闭指定 Tab |
| `& $CLI --activate-window` | 激活（前置）GUI 窗口 |

### 数据发送

| 命令 | 说明 |
|------|------|
| `& $CLI --send "text" -p PORT` | 发送文本（自动追加 CRLF） |
| `& $CLI --send-hex "AA BB CC" -p PORT` | 发送 HEX 数据（空格分隔，大小写不敏感） |
| `& $CLI --send-file FILE -p PORT` | 发送二进制文件（Base64 编码传输） |

### 日志控制

| 命令 | 说明 |
|------|------|
| `& $CLI --clear -p PORT` | 清空指定串口的 GUI 日志 |
| `& $CLI --pause -p PORT` | 暂停指定会话的日志显示，接收数据仍进缓冲 |
| `& $CLI --resume -p PORT` | 恢复指定会话的日志显示 |
| `& $CLI -p PORT -f "KEYWORD"` | 实时监听 + 过滤关键词 |
| `& $CLI -p PORT --hex` | HEX 显示模式（原始字节可视化） |
| `& $CLI -p PORT --json` | 持续监听，逐行识别日志 JSON 和状态通知 |
| `& $CLI -p PORT -o FILE` | 监听并同时保存日志到文件 |
| `& $CLI -p PORT --no-timestamp` | 不显示时间戳 |

### 终端管理

| 命令 | 说明 |
|------|------|
| `& $CLI --create-terminal cmd.exe` | 创建本地终端 Tab，返回 `tab_index` |
| `& $CLI --create-ssh user@host --ssh-port 22` | 创建指定主机和端口的 SSH 终端 |
| `& $CLI --create-ssh HOST --ssh-user USER` | 创建 SSH 终端并分别传入主机、用户名 |
| `& $CLI --terminal-input TEXT --tab-index N` | 向终端 Tab N 发送文本（自动追加 `\r\n`） |
| `& $CLI --subscribe-tab INDEX` | 订阅终端 Tab 输出 → 进入终端交互模式 |
| `& $CLI --subscribe-tab INDEX --raw-output` | 终端交互 + 原始字节模式（完整 ANSI 体验） |

创建 SSH 会话必须使用 `--create-ssh`。`--ssh-host`、`--ssh-user` 和 `--ssh-port` 只提供参数，单独使用不会创建会话。默认端口为 22。

---

## 交互模式

### 串口交互模式 (`--cli`)

```powershell
& $CLI -p $port --cli
```

进入后可用命令：

| 命令 | 说明 |
|------|------|
| `help` / `h` / `?` | 显示帮助 |
| `connect PORT [BAUD]` | 连接串口 |
| `disconnect` / `disc` | 断开串口 |
| `status` / `s` | 查看连接状态 |
| `list` / `ls` | 列出可用串口 |
| `tabs` | 列出所有 Tab |
| `tab N` | 切换活动 Tab |
| `close N` | 关闭 Tab N |
| `send TEXT` | 发送文本（自动追加 CRLF） |
| `sendhex HEX` | 发送 HEX 数据 |
| `sendfile FILE` | 发送二进制文件 |
| `clear` / `c` | 清空日志 |
| `filter KW` | 设置过滤关键词 |
| `hex` / `text` | 切换 HEX/文本显示模式 |
| `timestamp` / `ts` | 切换时间戳显示 |
| `export FILE` | 导出日志为 JSON |
| `term [SHELL]` | 创建本地终端 Tab |
| `ssh USER@HOST [PORT]` | 创建 SSH 终端 Tab |
| `sub N` | 订阅终端 Tab → 切换到终端交互模式 |
| `input TEXT` | 向当前终端发送文本 |
| `quit` / `q` | 退出 CLI（GUI 继续运行） |
| *直接输入任意文本* | 自动作为串口数据发送 |

### 终端交互模式 (`--subscribe-tab`)

```powershell
& $CLI --subscribe-tab 0
```

进入后，直接输入即可向终端发送命令。特殊命令以 `:` 开头：

| 命令 | 说明 |
|------|------|
| `:help` / `:h` | 显示帮助 |
| `:tabs` | 列出所有 Tab |
| `:tab N` | 切换并订阅 Tab N |
| `:close N` | 关闭 Tab N |
| `:sub N` | 订阅 Tab N 输出 |
| `:unsub` | 取消订阅 |
| `:raw` | 切换原始字节输出模式 |
| `:quit` / `:q` | 退出（仅 `:q`，`q` 会发送到终端） |
| *直接输入任意文本* | 自动发送到终端（自动追加 `\r\n`） |

---

## 调试工作流

### 1. 建立连接

```powershell
& $CLI --get-status -p $port --json
# 仅在已授权连接且端口和波特率已确认时使用，随后重新查询状态。
# & $CLI --connect $port --baudrate 115200
```

### 2. 抓取并分析启动日志

设备已启动时读取缓存。若启动标志即将出现，先启动等待命令。

```powershell
& $CLI --get-logs 80 -p $port --json
```

**日志分析关注点**（通用，也可以根据开发者具体说明进行判断）：

| 检查项 | 判断方法 |
|--------|---------|
| 是否反复复位 | 相同启动日志周期性出现 |
| 复位原因 | 查找复位标志寄存器打印（如 `Reset Flag = 0x...`） |
| 系统时钟是否正确 | 查找 `SystemCoreClock` 或时钟配置日志 |
| 外设初始化是否完成 | 查找各模块 init / power-on 日志 |
| 是否有 HardFault / assert | 查找异常、错误关键字 |

> 启动日志周期性中断时，记录重复周期、最后一条稳定日志和缺失的下一步。结合复位标志、看门狗配置及对应源码验证原因。缓存截断或日志未刷出也可能造成缺行，不能仅凭最后一行确定崩溃点。

### 3. 添加定位日志

若现有日志不足且任务允许修改固件，在可疑路径前后增加带编号的调试打印。

```c
// 嵌入式调试打印示例 (根据实际平台调整 printf / SEGGER_RTT / UART)
printf("[TRACE] function_name: checkpoint N\n");
```

获得烧录授权并核对目标板后再重新编译烧录。回到步骤 2，对比新增检查点。

### 4. 发送测试命令

> 发送前核对以下信息。沿用已确认的值，只询问缺失且会影响发送或判定的内容。
>
> 1. **通信协议格式** — 帧头、长度、命令字、校验方式？（以Hex发送还是ASCII形式发送）
> 2. **目标串口和波特率** — 用 `--get-status -p PORT --json` 核对连接，从 GUI 配置或固件确认波特率。
> 3. **需要测试的具体命令列表** — 按优先级排列
> 4. **每发一条命令后的等待时间** — 设备处理命令需要多久？
> 5. **预期的正常响应格式** — 返回值范围、状态码含义？

**发送并等待响应**

仅在已获授权且已核对协议时使用。将 `$confirmedFrame` 和 `$expectedReply` 分别设为确认过的请求及响应 HEX 字节。用同一条命令等待响应，避免发完再启动监听时错过快速回复。文本命令使用 `--send` 时自动追加 CRLF。

```powershell
& $CLI -p $port --send-hex $confirmedFrame --wait-hex $expectedReply --timeout 5 --json
```

批量测试逐条核验后再发送下一条。未确认预期响应时，保留请求前的收发计数，发送一次后对照新增日志和计数。若用户要求分步反馈，每步等待确认。

### 5. 验证响应

在返回的日志中确认：
- 命令是否被正确解析（查找命令名/ID 对应的日志）
- 响应帧是否返回。用 `--get-logs` 的 `data.entries[].raw_hex` 核对原始字节。只按接收顺序拼接同一端口、同一响应的连续 RX 片段，排除 TX 回显，核验帧边界、长度、命令 ID、状态和协议规定的校验字段。
- 业务逻辑是否正确执行（查找对应的功能模块日志）

---

## 高级功能

### 自定义波特率

新建会话或更改配置时，可用「自定义…」输入 1–2147483647 的整数，或用「管理波特率…」添加、删除、升序排列并选择回填。实际支持范围取决于设备和驱动。

确认已授权建立连接后，按设备和驱动支持的波特率选择一条命令。

```powershell
& $CLI --connect $port --baudrate 500000   # 自定义波特率
& $CLI --connect $port --baudrate 2000000   # 高速波特率
```

### 更改串口配置 (无需重建会话)

使用串口栏齿轮或「更改配置」。确认保存后按新的端口、波特率、数据位、校验位、停止位和流控重连。取消不应用修改。

### GUI 专用功能

- 独立的原始 H4 串口选择「HCI (H4)」，点击帧查看字段。普通日志串口保留自动、文本或 HEX。空闲间隔、固定长度、HEX 分隔符仅改变接收分包展示。CLI 等待基于原始 RX。
- 混合日志保留「自动」或「文本」，在对应串口栏点击「HCI 解析」即可为已缓存和后续日志添加可展开的注释。选中文字后右键「解析选中数据」可单独解析。右键「清除解析结果」只关闭注释，复制、搜索、导出继续使用原文。
- 「信号」控制 DTR 和 RTS，硬件流控接管 RTS。这些操作可能复位设备，先确认接线及用户意图。「定时」立即首发，断线停止，不会自动恢复。测试前排除正在运行的重复发送。
- 日志区域点击切换当前栏。Ctrl+滚轮对选中栏临时缩放，Ctrl+0 复原。设置中的 10–36 px 默认字号、日志及时间戳颜色可持久化。
- Windows 在线更新重启时会中断 CLI 和会话。用户确认升级完成后，重新核对同目录 CLI 版本和端口状态。

### 读取蓝牙结构化日志（v2.0.2）

先用 `& $CLI --help` 确认含有 `--get-hci`，并使用同一套 GUI 和 CLI。

```powershell
& $CLI --get-hci 120 -p $port --json
```

- 这是只读 IPC 查询，无需打开 GUI 的解析开关。单独调用，必须传 `-p PORT`。N 为最近 1–500 条缓存记录，结果不受暂停和显示筛选影响。
- 先检查 `success`，再看 `data.port`、`data.scanned_count`、`data.frame_count` 和 `data.frames[]`。没有可识别帧时返回空数组。旧版 GUI 不支持该命令时回退到 `--get-logs N -p PORT --json`。
- 每帧含 `row`（当前窗口内从 0 开始的首行）、`line_count`、`timestamp`、`protocol`、`type`、`direction`、`source`、`raw`、`complete`、`title` 和 `fields`。按帧类型读取 `opcode`、`event_code`、`handle`、`status`、`link_quality`、`rssi`、`cid` 等可选字段。链路质量是无符号值，与带符号 RSSI 分开处理。
- `source=text` 时 `direction` 来自设备打印的方向标签，可能为空。电脑收到的日志（`serial_level=RX`）可以描述设备的 TX。不要据此推断电脑发送了命令。`raw` 是提取的协议字节，核对原串口内容请读取 `--get-logs` 的 `raw_hex`。
- `complete` 只说明结构是否完整。若为 `false`，对照 `size` 与 `expected_size`。当 `header_incomplete=true` 时，后者仅表示帧头长度。窗口截断时扩大 N 重查，缺少后续字节时等新日志，不补字节或重发。
- 分开报告 `validation` 和 `warnings`。已检查的参数通过校验为 `valid`，违规为 `invalid`，未覆盖为 `unchecked`，结构不全为 `incomplete`。对 SET_AFH、CHANNEL_CLASSIFICATION 等帧列出具体参数告警。
- 发现 `mixed_log=true` 时，保留原文和 `raw`，列出混行告警。将 `context_hint` 和 `candidate_raw` 单列为推测，不能覆盖原始字节或计作额外的完整帧。`data.frame_count` 包含解析出的异常和不完整记录。
- 例如 `LMTX:20 15` 按原始字节解析时 Key_Size 为 21，超出 7–16 字节范围。即使同链路前有 `FE 1F 01`（升功率）或 `FE 1F 00`（降功率），也只按 `context_hint` 报告疑似缺少 FE，不能直接认定收到了功率控制回复。

### 日志导出格式

GUI 设置 → 日志导出 → 可选 JSON 或纯文本格式。切换后无需重启 GUI 即可生效。

---

## JSON 输出模式

`--get-logs`、`--get-status` 和 `--get-hci` 的 JSON 响应包含 `success` 和 `data`。先检查退出码和 `success`，再读取相应字段。事件等待的匹配字段在顶层，持续监听按行处理。

```powershell
$logs = & $CLI --get-logs 20 -p $port --json | ConvertFrom-Json
if ($LASTEXITCODE -ne 0 -or -not $logs.success) { throw '读取日志失败' }
$logs.data.entries | Select-Object timestamp, port, level, raw_hex
```

### 日志条目结构（`data.entries[]`）

```json
{
  "timestamp": "17:51:12.366",
  "level": "RX",
  "text": "Ready",
  "raw_hex": "52 65 61 64 79",
  "port": "COM7"
}
```

### 指定串口的状态查询结构（`--get-status -p PORT --json`）

```json
{
  "success": true,
  "data": {
    "port": "COM7",
    "connected": true,
    "tab_index": 0,
    "tab_type": "serial",
    "buffer_size": 5234,
    "rx_bytes": 12345,
    "tx_bytes": 678
  }
}
```

---

## 常见问题排查

| 现象 | 可能原因 | 排查方法 |
|------|---------|---------|
| CLI 提示缺少 DLL 或 Qt 插件 | 发行包文件不齐 | 从同一安装包或完整解压的便携包中调用 CLI |
| CLI 提示 GUI 未运行 | GUI 未启动 | 启动 `serial-monitor.exe` |
| 指定端口未找到或未连接 | 会话不存在或已断开 | 核对 `--list-tabs` 和目标端口，只读任务报告当前状态，连接需有授权 |
| `--send-hex` 成功但无响应 | 设备未运行或协议不匹配 | 检查日志是否有周期性复位，确认协议帧格式 |
| `--send-hex` 成功但无响应 | 波特率不匹配 | 检查设备实际波特率，使用 `--baudrate` 指定正确值 |
| 文本日志中有不可解码的字符 | 设备返回二进制数据 | 使用 `--hex` 或 JSON 中的 `.data.entries[].raw_hex` 查看原始字节 |
| CLI 提示 IPC 访问被拒绝 | Agent 的本机执行环境缺少 IPC 访问权限 | 使用同一 Windows 用户，并通过 Agent 的权限机制授权本机 CLI/IPC |
| `--subscribe-tab` 退出后 GUI 打印乱码 | 终端输出被重定向 | 使用 `:quit` 正常退出，而非 `Ctrl+C` |

---

## AI 自动化流程参考

### 烧录后验证启动日志

默认只读，先核对状态，再检查缓存中的启动顺序和异常。若任务明确要求复位且已确认复位帧和启动标志，可用一次 `--send-hex` 配合 `--wait-for`，避免遗漏快速启动日志。

```powershell
& $CLI --get-status -p $port --json
# 核对目标端口后再读取
& $CLI --get-logs 100 -p $port --json
```

### 本地终端会话（需已授权）

创建终端、发送命令后，使用 `--subscribe-tab` 查看对应输出。订阅会进入交互模式，退出后仍可通过 Tab ID 继续操作。

```powershell
$terminal = & $CLI --json --create-terminal cmd.exe | ConvertFrom-Json
if ($LASTEXITCODE -ne 0 -or -not $terminal.success -or $null -eq $terminal.data.tab_index) { throw '终端创建失败' }
$tabIndex = $terminal.data.tab_index
& $CLI --terminal-input 'dir' --tab-index $tabIndex
& $CLI --subscribe-tab $tabIndex
```

---

## 版本信息

| 项目 | 值 |
|------|-----|
| 工具名称 | serial console |
| 版本 | 以安装包或便携包为准 |
| 平台 | Windows 10 x64+ |
| 运行时 | Windows 发行包随附的 Qt 运行库 |
| IPC 名称 | `serial_monitor_ipc` |
