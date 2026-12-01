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

以下代码按顺序查找显式指定的 CLI、Windows 安装记录、默认安装目录及已配置的旧版便携目录。自定义安装路径会从安装记录读取。手动解压到其他目录的便携包，可以把 `SERIAL_MONITOR_CLI` 设为其中 CLI 的完整路径。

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
        $directories += Join-Path $env:EMBER_TOOL 'dist\SerialDebugPlatform-v2.0.0-rc1-Windows-x64-LogColor'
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

## CLI 命令速查

### 状态与信息

| 命令 | 说明 |
|------|------|
| `& $CLI --list` | 列出可用串口设备 |
| `& $CLI --get-status` | 显示当前连接状态（含 Tab 索引、类型、RX/TX 统计） |
| `& $CLI --get-logs N` | 获取最近 N 条日志（缓冲区上限 10000 行） |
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
Start-Sleep -Seconds 3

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

**通用发送模板**

将 `$confirmedFrame` 设为按实际协议构造并校验过的 HEX 帧。先记录当前日志或收发计数，再发送和读取新增响应。

```powershell
$port = 'COM5'
& $CLI --send-hex $confirmedFrame -p $port
Start-Sleep -Seconds 2
& $CLI --get-logs 20 -p $port
```

**批量测试模板**

将已确认的完整 HEX 帧按测试顺序填入 `$confirmedFrames`，并按设备响应时间调整等待时长。

```powershell
$port = 'COM5'
foreach ($frame in $confirmedFrames) {
    & $CLI --send-hex $frame -p $port
    Start-Sleep -Seconds 1
    & $CLI --get-logs 8 -p $port
}
```

### 5. 验证响应

在返回的日志中确认：
- 命令是否被正确解析（查找命令名/ID 对应的日志）
- 响应帧是否返回（二进制响应可能在日志中显示为乱码，这是正常的——`FF 55` 在文本模式下显示为 `�U`）
- 业务逻辑是否正确执行（查找对应的功能模块日志）

---

## 高级功能

### 自定义波特率

创建会话或更改配置时，波特率下拉框末尾有"自定义..."选项。选中后可手动输入任意波特率值（1 ~ 2^31-1），无上限限制。

CLI 也支持任意波特率：

```powershell
& $CLI --connect COM7 --baudrate 500000   # 自定义波特率
& $CLI --connect COM7 --baudrate 2000000   # 高速波特率
```

### 更改串口配置 (无需重建会话)

右键 Tab 标签 → **"更改配置"** → 断开串口 → 弹出配置窗口（可修改串口号/波特率/数据位/校验位/停止位）→ 保存后自动重连，日志中插入 `--- 已重连 @ 波特率 数据位校验位停止位 ---` 分隔线。取消则用旧参数重连。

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
Start-Sleep -Seconds 3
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
