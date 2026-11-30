# 串口调试平台 Skill

`emserial-debug` 让 AI Agent 通过 CLI 读取串口调试平台 GUI 中的日志。

## 安装

1. 从[串口调试平台的发布页](https://github.com/redemanorya/serial_console/releases)下载 Windows x64 便携 ZIP。解压后按下面的目录放置便携版，并确认 GUI 和 CLI 都在该目录中。

   ```text
   D:\serial_console\dist\SerialDebugPlatform-v2.0.0-rc1-Windows-x64-LogColor\
   ├── serial-monitor.exe
   └── serial-monitor-cli.exe
   ```

2. 在 AI Agent 的技能目录下创建 `emserial-debug` 文件夹，将本仓库的 [SKILL.md](SKILL.md) 放进去。
3. 让 AI Agent 读取 `emserial-debug`，确认它能够找到并载入这份技能。

## 使用

运行 `serial-monitor.exe`，在 GUI 中连接目标 COM 口，然后对 AI Agent 说「你现在可以读取一下串口日志了」。

GUI 负责打开 COM 口。CLI 通过本机 IPC 获取 GUI 转发的日志，同一个 COM 口只需在 GUI 中打开一次。
