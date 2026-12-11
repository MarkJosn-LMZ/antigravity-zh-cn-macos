# Antigravity for Mac 简体中文版

这是基于 Antigravity App 2.39.0 macOS 安装包制作的非官方简体中文版本，仅供汉化学习与交流。应用及商标归原权利人所有。

[下载 2.39.0 简体中文 DMG](https://github.com/MarkJosn-LMZ/antigravity-zh-cn-macos/releases/download/v2.39.0-zh.1/Antigravity-2.39.0-zh-CN-arm64.dmg) · [版本说明](https://github.com/MarkJosn-LMZ/antigravity-zh-cn-macos/releases/tag/v2.39.0-zh.1) · [Google 官方下载](https://antigravity.google/download)

## 改了什么

本次修改仅以汉化界面为目的，覆盖 macOS 菜单、聊天主页和设置页。菜单操作、聊天发送、账号登录、模型调用及计费沿用原应用的实现。部分由服务端或插件提供的文案仍可能显示英文。

| 位置 | 已汉化的内容举例 |
| --- | --- |
| macOS 菜单 | 文件、编辑、视图、窗口，以及新建窗口、缩放、检查更新等操作 |
| 聊天主页 | 新对话、侧边栏、问候语、输入提示、项目选择器和部分推荐操作 |
| 设置页 | 通用、外观、快捷键、浏览器、应用、模型与账号等页面的选项和说明 |

为使译文生效，制作时修改了应用内的界面资源和显示代码，更新了 Electron 资源完整性校验，重新签署了应用及内嵌组件，并生成了新的 DMG。因此，文件哈希和签名均与 Google 官方包不同。

## 安装

适用于搭载 Apple 芯片（M 系列）、运行 macOS 13 或更高版本的 Mac。

1. 下载上方的 DMG 安装包。
2. 如已打开原版 Antigravity，先退出应用。
3. 打开 DMG，将「Antigravity 简体中文版」拖入「应用程序」，再从「应用程序」中打开。

此版本使用 Apple Development 开发证书签名，未经 Apple 公证。制作时已在一台 Apple 芯片 Mac 上从最终 DMG 启动，检查了菜单、聊天主页及多个设置页。其他 Mac 首次启动时可能被 Gatekeeper 拦截。需要官方签名版本时，请使用上方 Google 官方下载入口。[Apple 关于安全打开 Mac App 的说明](https://support.apple.com/zh-cn/102445)

## 校验下载文件

在终端进入 DMG 所在文件夹，运行以下命令，比对 SHA-256。

```sh
shasum -a 256 Antigravity-2.39.0-zh-CN-arm64.dmg
```

```text
3ebbe45a66b41b4df1625d6dfdb4bb6c85cfa535bc46edf0cd17f5e97128bcb9
```
