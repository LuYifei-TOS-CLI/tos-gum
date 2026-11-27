# gum for TerraMaster TOS

在终端使用 gum 为 Shell 脚本添加提示、菜单和格式化输出。上游开发者为 Charmbracelet and the Gum contributors，TOS 包由 Lu Yifei 维护。

## 安装与使用

适用于 TOS 7。下载与 TNAS 架构对应的 Deb（`amd64` 对应 x86_64，`arm64` 对应 aarch64）及 SHA256SUMS。核对摘要后，在应用中心手动安装。 [TOS 包 Releases](https://github.com/LuYifei-TOS-CLI/tos-gum/releases)

在交互终端提供两个可选项。方向键移动，回车确认，所选值会输出到标准输出，便于 Shell 脚本读取。

```sh
gum choose '查看状态' '退出'
```

## 隐私与来源

示例在 TNAS 终端本地处理选项。包含敏感输入的脚本应避免把输入和选择结果写入公开的日志。

可以通过应用中心卸载命令。TOS 安装包按 soarpkgs 版本清单校验上游 Linux 可执行文件的 SHA-256，并随包提供许可证。 [上游项目](https://github.com/charmbracelet/gum) · [对应版本源码](https://github.com/charmbracelet/gum/tree/v2.0.2)
