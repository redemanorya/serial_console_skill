# serial console 串口调试 Skill

`emserial-debug` 让本机 Agent 读取串口日志、查询会话并发送已确认的测试命令。serial console 的 GUI 打开 COM 口，Agent 通过配套 CLI 与 GUI 建立本机 IPC。

## 安装串口工具

- **安装版**默认安装到 `%LOCALAPPDATA%\Programs\serial_console`，首次安装可自选目录。安装完成后，从开始菜单打开 **serial console**。
- **便携版**可解压到任意目录。将 `serial-monitor.exe`、`serial-monitor-cli.exe` 和随包运行库保留在原来的目录结构中，再打开 GUI。

两种发行包均包含所需的 Qt 运行库。 [串口工具发布页](https://github.com/redemanorya/serial_console/releases)

## 接入 Agent

1. 在 Agent 的 Skill 目录下创建 `emserial-debug` 文件夹，将 `SKILL.md` 放进去。 [SKILL.md](SKILL.md)
2. 在同一台 Windows 电脑、同一用户会话下打开 GUI 并连接目标串口。Skill 会从安装记录读取默认或自定义安装目录。使用便携版时，可以在 Agent 的本机 PowerShell 环境里显式指定 CLI。

   ```powershell
   $env:SERIAL_MONITOR_CLI = 'D:\Tools\serial_console\serial-monitor-cli.exe'
   ```

3. 对 Agent 说「请使用 `emserial-debug` 读取 GUI 中 COM9 的最近 50 条日志」，将 COM9 换成实际端口号。

## 确认连通

GUI 打开后，从本机 PowerShell 调用实际路径下的 CLI。命令能返回会话列表，就说明 CLI 与 GUI 的 IPC 可以通信。

```powershell
& "$env:LOCALAPPDATA\Programs\serial_console\serial-monitor-cli.exe" --list-tabs --json
```

如果自选了安装目录，用实际 CLI 路径替换示例。Agent 需要具备运行本机 CLI 和访问 IPC 的权限。
