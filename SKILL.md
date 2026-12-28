---
name: emserial-debug
description: >
  Use serial console on Windows to inspect serial sessions, read embedded UART
  firmware logs, and send serial test commands through the running GUI.
---

# serial console 串口调试

## 何时调用此 Skill

- 读取 serial console 的串口日志，分析启动、复位或固件运行状态。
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

> **原则**: GUI 是给人看的，CLI 是给 AI/脚本用的。所有自动化操作必须走 CLI。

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
    $registeredDir = Get-ItemPropertyValue -LiteralPath $uninstallKey -Name InstallLocation -ErrorAction SilentlyContinue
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

1. 从开始菜单打开 **serial console**，便携版可直接打开定位到的 `serial-monitor.exe`。
2. 列出会话确认 IPC 已连接，然后按需要查询目标串口。把示例中的 `COM7` 换成实际端口。

```powershell
& $CLI --list-tabs --json
& $CLI --get-status -p COM7 --json
```

出现 IPC 权限错误时，先确认 GUI 和 Agent 在同一台电脑及同一 Windows 用户会话下运行，再检查 Agent 是否有权限运行本机 CLI 和访问 IPC。云端执行环境需要本机代理才能访问这个 IPC。

---

## 选择日志读取方式

- 用户只说“读一下日志”时，先读取目标串口当前缓存的最近记录。用 `& $CLI --get-logs 100 -p $port --json` 可一次读取最近 100 条，单次最多 500 条。先将 `$port` 设为已确认的串口。
- 用户要求持续观察时，说明采样时长或停止条件。单独使用 `& $CLI -p $port --json` 会持续监听。需要对照蓝牙解析结果时，分批读取缓存并检查窗口重叠，保留原始顺序，对缺口单独说明。
- 等待特定事件时使用下一节的等待命令。只读任务保持现有连接与显示设置，不清空日志、不发指令、不切换 DTR 或 RTS。

## 按事件等待新数据（v2.0.2 起）

先核对同目录 GUI 和 CLI 的版本与端口。用 `& $CLI --help` 检查是否支持 `--wait-for`。等待时保持当前 CLI 进程运行，给外层命令预留比 `--timeout` 更长的执行时间。只有等待命令运行期间才会监听，没有后台唤醒 Agent 的服务。

```powershell
$port = 'COM5'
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
| `& $CLI --get-status` | 显示当前连接状态（含 Tab 索引、类型、RX/TX 统计） |
| `& $CLI --get-logs N` | 获取最近 N 条日志，单次最多 500 条，建议指定 -p PORT |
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
| `& $CLI --clear` | 清空 GUI 日志缓冲区（需配合 `-p PORT`） |
| `& $CLI --pause` | 暂停日志输出（日志继续缓冲但不刷新到 GUI） |
| `& $CLI --resume` | 恢复日志输出 |
| `& $CLI -p PORT -f "KEYWORD"` | 实时监听 + 过滤关键词 |
| `& $CLI -p PORT --hex` | HEX 显示模式（原始字节可视化） |
| `& $CLI -p PORT --json` | JSON 输出模式（每行一个 JSON 对象，供 AI 解析） |
| `& $CLI -p PORT -o FILE` | 监听并同时保存日志到文件 |
| `& $CLI -p PORT --no-timestamp` | 不显示时间戳 |

### 终端管理

| 命令 | 说明 |
|------|------|
| `& $CLI --create-terminal [SHELL]` | 创建本地终端 Tab（默认 cmd.exe），返回 tab_index |
| `& $CLI --create-ssh TARGET` | 创建 SSH 终端（`user@host` 格式） |
| `& $CLI --ssh-host HOST --ssh-user USER` | SSH 连接参数（替代 `--create-ssh TARGET`） |
| `& $CLI --ssh-port PORT` | SSH 端口（默认 22） |
| `& $CLI --terminal-input TEXT --tab-index N` | 向终端 Tab N 发送文本（自动追加 `\r\n`） |
| `& $CLI --subscribe-tab INDEX` | 订阅终端 Tab 输出 → 进入终端交互模式 |
| `& $CLI --subscribe-tab INDEX --raw-output` | 终端交互 + 原始字节模式（完整 ANSI 体验） |

---

## 交互模式

### 串口交互模式 (`--cli`)

```powershell
& $CLI -p COM7 --cli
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
# 确认 GUI 已连接目标串口
& $CLI --get-status

# 如未连接，通过 CLI 连接（串口需要确认实际串口，这里以 `COM5` 为例，并且支持自定义波特率）
& $CLI --connect COM5 --baudrate 115200
```

### 2. 抓取并分析启动日志

```powershell
# 设备启动后读取目标端口的日志
# 若启动标志即将出现，先运行上面的等待命令。已经启动则直接读取缓存。

# 获取启动日志
& $CLI --get-logs 80 -p COM5
```

**日志分析关注点**（通用，也可以根据开发者具体说明进行判断）：

| 检查项 | 判断方法 |
|--------|---------|
| 是否反复复位 | 相同启动日志周期性出现 |
| 复位原因 | 查找复位标志寄存器打印（如 `Reset Flag = 0x...`） |
| 系统时钟是否正确 | 查找 `SystemCoreClock` 或时钟配置日志 |
| 外设初始化是否完成 | 查找各模块 init / power-on 日志 |
| 是否有 HardFault / assert | 查找异常、错误关键字 |

> **经验**: 如果启动日志有规律地中断并重复，说明存在看门狗或其他周期性复位。
> 中断点之后到复位之间的代码即为阻塞/崩溃位置。

### 3. 添加定位日志

如果启动日志不足以定位问题，在可疑代码路径中添加调试打印：

```c
// 嵌入式调试打印示例 (根据实际平台调整 printf / SEGGER_RTT / UART)
printf("[TRACE] function_name: checkpoint N\n");
```

重新编译烧录后回到步骤 2，根据新增日志缩小问题范围。

### 4. 发送测试命令

> ⚠️ **执行到本步骤时，核对以下信息，缺少必要参数时再询问用户**：
>
> 1. **通信协议格式** — 帧头、长度、命令字、校验方式？（以Hex发送还是ASCII形式发送）
> 2. **当前可用的 COM 口号和波特率** — 使用 `& $CLI --list` 确认
> 3. **需要测试的具体命令列表** — 按优先级排列
> 4. **每发一条命令后的等待时间** — 设备处理命令需要多久？
> 5. **预期的正常响应格式** — 返回值范围、状态码含义？

**发送并等待响应**

仅在已获授权且已核对协议时使用。将 `$confirmedFrame` 和 `$expectedReply` 分别设为确认过的请求及响应 HEX 字节。用同一条命令等待响应，避免发完再启动监听时错过快速回复。文本命令使用 `--send` 时自动追加 CRLF。

```powershell
$port = 'COM5'
& $CLI -p $port --send-hex $confirmedFrame --wait-hex $expectedReply --timeout 5 --json
```

批量测试逐条核验后再发送下一条。未确认预期响应时，保留请求前的收发计数，发送一次后对照新增日志和计数。若用户要求分步反馈，每步等待确认。

### 5. 验证响应

在返回的日志中确认：
- 命令是否被正确解析（查找命令名/ID 对应的日志）
- 响应帧是否返回（二进制响应可能在日志中显示为乱码，这是正常的——`FF 55` 在文本模式下显示为 `�U`）
- 业务逻辑是否正确执行（查找对应的功能模块日志）

---

## 高级功能

### 自定义波特率

新建会话或更改配置时，可用「自定义…」输入 1–2147483647 的整数，或用「管理波特率…」添加、删除、升序排列并选择回填。实际支持范围取决于设备和驱动。

CLI 也可指定驱动支持的波特率。

```powershell
& $CLI --connect COM7 --baudrate 500000   # 自定义波特率
& $CLI --connect COM7 --baudrate 2000000   # 高速波特率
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

先用 `& $CLI --help` 确认含有 `--get-hci`，并使用同一套 GUI 和 CLI。以下示例的 COM9 需换为已确认的目标串口。

```powershell
& $CLI --get-hci 120 -p COM9 --json
```

- 这是只读 IPC 查询，无需打开 GUI 的解析开关。单独调用，必须传 `-p PORT`。N 为最近 1–500 条缓存记录，结果不受暂停和显示筛选影响。
- 先检查 `success`，再看 `data.port`、`data.scanned_count`、`data.frame_count` 和 `data.frames[]`。没有可识别帧时返回空数组。旧版 GUI 不支持该命令时回退到 `--get-logs N -p PORT --json`。
- 每帧含 `row`（当前窗口内从 0 开始的首行）、`line_count`、`timestamp`、`protocol`、`type`、`direction`、`source`、`raw`、`complete`、`title` 和 `fields`。按帧类型读取 `opcode`、`event_code`、`handle`、`status`、`link_quality`、`rssi`、`cid` 等可选字段。链路质量是无符号值，与带符号 RSSI 分开处理。
- `source=text` 时 `direction` 来自设备打印的方向标签，可能为空。电脑收到的日志（`serial_level=RX`）可以描述设备的 TX。不要据此推断电脑发送了命令。`raw` 是提取的协议字节，核对原串口内容请读取 `--get-logs` 的 `raw_hex`。
- `complete=false` 表示字节不足，核对 `size` 和 `expected_size`，等待后续日志再查询。若窗口切掉了帧头，增大 N 重读。不要自行补字节或自动重发。
- `header_incomplete=true` 时，`expected_size` 仅表示帧头长度。遇到 `mixed_log=true` 或 `validation=invalid`，对照原文报告 `warnings`。把 `context_hint` 和 `candidate_raw` 作为推测单独列出，不覆盖 `raw`，也不把候选计作完整帧。

### 日志导出格式

GUI 设置 → 日志导出 → 可选 JSON 或纯文本格式。切换后无需重启 GUI 即可生效。

---

## JSON 输出模式

`--json` 标志使 CLI 输出机器可解析的 JSON，适合 AI Agent 消费：

```powershell
# 获取日志的 JSON 格式
& $CLI --json --get-logs 5
```

### 日志条目结构

```json
{
  "timestamp": "17:51:12.366",
  "level": "INFO",
  "text": "TAS5751M: PowerOn done",
  "raw_hex": "54 41 53 35 37 35 31 4D 3A 20 ...",
  "port": "COM7"
}
```

### 状态查询结构

```json
{
  "success": true,
  "data": {
    "port": "COM7",
    "connected": true,
    "tab_index": 0,
    "type": "serial",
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
| `--get-status` 返回 `GUI 服务未运行` | GUI 未启动 | 启动 `serial-monitor.exe` |
| `--get-status` 返回无连接 | 串口未连接 | GUI 中右键会话 → 连接，或 `& $CLI --connect COMX` |
| `--send-hex` 成功但无响应 | 设备未运行或协议不匹配 | 检查日志是否有周期性复位，确认协议帧格式 |
| `--send-hex` 成功但无响应 | 波特率不匹配 | 检查设备实际波特率，使用 `--baudrate` 指定正确值 |
| 日志出现 `�U` 等乱码 | HEX 未开启时的二进制数据 | 正常现象，加 `--hex` 查看原始字节 |
| CLI 提示 IPC 访问被拒绝 | Agent 的本机执行环境缺少 IPC 访问权限 | 使用同一 Windows 用户，并通过 Agent 的权限机制授权本机 CLI/IPC |
| `--subscribe-tab` 退出后 GUI 打印乱码 | 终端输出被重定向 | 使用 `:quit` 正常退出，而非 `Ctrl+C` |

---

## AI 自动化流程参考

### 烧录后验证启动日志

根据实际硬件使用确认过的复位方式，然后抓取指定串口的启动日志。下面的例子假定 `$confirmedResetFrame` 已填入设备协议定义的复位帧。

```powershell
$port = 'COM7'
& $CLI --get-status -p $port --json
& $CLI --send-hex $confirmedResetFrame -p $port
# 若启动标志即将出现，先运行上面的等待命令。已经启动则直接读取缓存。
& $CLI --json --get-logs 100 -p $port
```

### 本地终端会话

创建终端、发送命令后，使用 `--subscribe-tab` 查看对应输出。订阅会进入交互模式，退出后仍可通过 Tab ID 继续操作。

```powershell
$terminal = & $CLI --json --create-terminal cmd.exe | ConvertFrom-Json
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
