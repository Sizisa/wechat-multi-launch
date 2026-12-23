# WeChat Multi Launch

[简体中文](README.md) | **English**

A macOS tool to create or rebuild multiple copies from `WeChat2.app` through `WeChat9.app`, with Chinese and English prompts and an automatic alternate icon for every copy. Available as a command-line script or a native graphical app (GUI).

## Platform

- **macOS only.** Not for Windows, Linux, iOS or Android.
- Install the original app at `/Applications/WeChat.app`. Your account needs write access to Applications.
- **Verified version: WeChat for Mac 4.2.1 (build 270690) with v1.3.1**. Tested on macOS 26.7.3 / Apple Silicon.

## Usage

### Option 1: one command

```sh
zsh -c "$(curl -fsSL https://raw.githubusercontent.com/Sizisa/wechat-multi-launch/main/WeChat-Multi-Launch.command)"
```

Paste it into Terminal and follow the on-screen prompts.

### Option 2: use the GUI

Check [this fork’s releases](https://github.com/Sizisa/wechat-multi-launch/releases) for a DMG. If none is available, extract [this fork’s source](https://github.com/Sizisa/wechat-multi-launch/archive/refs/heads/main.zip), run `zsh gui/build-app.sh` from the project root, and open `gui/build/WeChat Multi Launch.app`. Building requires Apple Silicon and the Swift compiler.

![WeChat Multi Launch GUI](docs/gui.png)

## Updates and data safety

- Run the script again after updating the original app to rebuild the copy.
- The script does not delete chat data. Each copy uses `~/Library/Containers/com.tencent.xinWeChatN`, where `N` is its number. Choosing a smaller total does not remove existing higher-numbered copies.
- The old copy in Trash is an application backup, not a chat backup. Back up important chats before rebuilding and check that everything works before removing the old copy.
