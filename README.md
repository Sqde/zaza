# Zāza

用手机或桌面浏览器接着做 Mac 上的工作。Zāza Host 连接你已安装并登录的 Codex 或 DeepSeek Harness（DSH），让你打开原对话、处理审批、查看回复和文件。

## 下载安装

适用于配备 Apple 芯片的 Mac。在 [GitHub Releases](https://github.com/Sqde/zaza/releases) 选择 **v0.2.15**，从同一页下载 [Zaza-0.2.15-macos-arm64.zip](https://github.com/Sqde/zaza/releases/download/v0.2.15/Zaza-0.2.15-macos-arm64.zip) 和 [SHA256SUMS](https://github.com/Sqde/zaza/releases/download/v0.2.15/SHA256SUMS)。

在下载目录运行以下命令，逐字比对输出与清单中安装包对应的一行。若不一致，请停止安装。同一发布页的 `THIRD_PARTY_LICENSES.txt` 列出该版本的第三方许可证。

```sh
shasum -a 256 Zaza-0.2.15-macos-arm64.zip
```

- **首次使用**　解压后将 Zāza.app 移入「应用程序」，打开「概览」启动服务。按[使用说明](docs/usage.md)登录并绑定浏览器。
- **已有安装**　请先读[更新与回退说明](docs/usage.md#update-host)。从试用版 138 升级后，一旦确认启动新服务，就不能直接换回 138。
- **手机访问**　使用 Mac 显示的可达 HTTPS 地址。首次设置需要在 Mac 上核对登录和设备绑定。

[Quick start in English](docs/usage.md#quick-start) · [更新说明与限制](RELEASE_NOTES.md) · [反馈问题](docs/feedback.md)
