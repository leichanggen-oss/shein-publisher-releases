# 发品配图助手 · 公开更新频道

本仓库用于发布发品配图助手的 Windows x64 和 macOS 通用安装包。正式版本见 [Releases](https://github.com/leichanggen-oss/shein-publisher-releases/releases)。

- **Windows x64**：从[最新正式版](https://github.com/leichanggen-oss/shein-publisher-releases/releases/latest)下载 Windows ZIP，完整解压后运行 `安装.cmd`。
- **Mac**：安装包支持 Apple 芯片和 Intel 芯片。首次安装可下载 DMG，随后运行 `安装Mac版.command`。已有 Python 3.14 的 Mac 也可以解压 Mac ZIP 后运行同名安装脚本。
- **软件内更新**：新版默认使用此仓库。旧版在「检查更新」中把更新地址设为 `https://github.com/leichanggen-oss/shein-publisher-releases`，点击「保存更新设置」后再检查更新。
- **后续发布**：在同一个正式 Release 中上传两种系统的 ZIP，并分别提供 Windows 的 `latest.json` 和 Mac 的 `latest-macos.json`。软件会读取当前系统对应的清单。
