# 微信多开

**简体中文** | [English](README.en.md)

macOS 微信多开工具，支持中文 / English，可按总开数创建 `WeChat2.app` 至 `WeChat9.app`，并自动为每个副本换上不同颜色的图标。提供命令行与原生图形界面（GUI）两种用法。

## 适用平台

- **仅适用于 macOS**，不适用于 Windows、Linux、iOS 或 Android。
- 原版微信需安装在 `/Applications/WeChat.app`，当前账户需有“应用程序”目录的写入权限。
- **已验证微信版本：Mac 微信 4.2.1（build 270690，v1.3.1）**。测试环境为 macOS 26.7.3 / Apple Silicon。

## 使用方法

### 方法一：一行命令

```sh
zsh -c "$(curl -fsSL https://raw.githubusercontent.com/Sizisa/wechat-multi-launch/main/WeChat-Multi-Launch.command)"
```

粘贴到“终端”里按回车，按命令行提示操作即可。

### 方法二：使用图形界面（GUI）

请在[本仓库的发布页](https://github.com/Sizisa/wechat-multi-launch/releases)查看是否有 DMG。若暂无安装包，请下载[本仓库源码](https://github.com/Sizisa/wechat-multi-launch/archive/refs/heads/main.zip)，解压后在项目根目录运行 `zsh gui/build-app.sh`，然后打开 `gui/build/WeChat Multi Launch.app`。构建需要 Apple Silicon 和 Swift 编译器。

![微信多开 GUI](docs/gui.png)

## 更新与数据安全说明

- 原版升级后，重新运行脚本即可重建副本。
- 脚本不删除聊天数据；每个副本使用 `~/Library/Containers/com.tencent.xinWeChatN` 数据目录（`N` 为副本编号）。输入较小总开数不会删除编号更高的已有副本。
- 废纸篓中的旧副本只是应用备份，不是聊天记录备份。重建前请备份重要聊天记录，确认使用正常后再清理旧副本。
