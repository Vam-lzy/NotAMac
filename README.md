# NotAMac

![NotAMac Logo](assets/app-icon.jpg)

![NotAMac 应用界面](assets/app-interface.jpg)

把 Android 平板/手机变成 Mac 的镜像屏或扩展屏（USB 连接，支持触摸回传）。

@Vam-lzy

## 功能

- 镜像 / 扩展双模式，扩展屏位置支持左、右、上、下自由调整（默认左侧）
- USB 投屏 + 触摸回传
- Mac 与 Android 通过 USB 连接后自动推送安装平板端 APK
- 自包含 Mac 应用：内置 universal host、adb 与 Android 安装包，解压即用

## 使用

1. 下载 `NotAMac-v0.1.zip` 并解压
2. 打开 `NotAMac.app`，按提示授予「屏幕录制」「辅助功能」权限（应用签名变化后需重新授权）
3. 用 USB 连接 Android 设备并开启 USB 调试，首次运行会自动推送安装 `NotAMac.apk`
4. 在界面选择镜像/扩展模式与屏幕位置，点击启动

## 说明

- 仅支持 macOS + Android，通过 USB 连接
- 停止按钮会清理 host 进程、端口、虚拟屏与平板端会话

## 后续计划

- Windows 端
- 无线投屏

## 致谢

本项目基于 [parag/macextend](https://github.com/parag/macextend)（MIT License，Copyright © 2026 Parag Arora）二次开发，原版权声明与许可条款见 [LICENSE](LICENSE)。

## 下载

当前测试包保存在 [NotAMac-v0.1.zip](NotAMac-v0.1.zip)。上图为连接方式示意图。

## 参与贡献

欢迎提交 Issue 和 Pull Request。可以 Fork 本仓库，在自己的分支修改并向 main 提交 PR。直接推送本仓库需要维护者授予协作者权限。详见 [贡献指南](CONTRIBUTING.md)。

## 项目状态

当前仓库提供打包应用。完整源码的整理与构建说明仍待补充。
