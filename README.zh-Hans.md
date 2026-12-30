# AgentTick

[English](README.md) · [官网](https://qingtan-labs.github.io/AgentTick/) · [所有版本](https://github.com/qingtan-labs/AgentTick/releases)

在 Mac 菜单栏或 Windows 系统托盘查看 Codex、Claude 和 Antigravity 的剩余额度与重置时间。

## Windows 0.1.9 · x64 预览版

**[MSI](https://github.com/qingtan-labs/AgentTick/releases/download/windows-v0.1.9/AgentTick-0.1.9-win-x64-UserSetup.msi)** · [ZIP](https://github.com/qingtan-labs/AgentTick/releases/download/windows-v0.1.9/AgentTick-0.1.9-win-x64-Portable.zip) · [MSIX](https://github.com/qingtan-labs/AgentTick/releases/download/windows-v0.1.9/AgentTick-0.1.9-win-x64-Widgets.msix) · [SHA-256](https://github.com/qingtan-labs/AgentTick/releases/download/windows-v0.1.9/SHA256SUMS.txt)

0.1.8 及更早版本请先退出应用，手动升级一次。安装版默认每 6 小时检查并在空闲时自动安装。便携版和小组件版默认仅检查。可在「设置 → 更新」调整。三个包均未签名，选一种安装即可。[查看升级说明](https://github.com/qingtan-labs/AgentTick/releases/tag/windows-v0.1.9)

## 下载 Mac 版 2.1.11

**[下载通用版 DMG](https://github.com/qingtan-labs/AgentTick/releases/download/v2.1.11/AgentTick-2.1.11-Universal.dmg)** · [ZIP 压缩包](https://github.com/qingtan-labs/AgentTick/releases/download/v2.1.11/AgentTick-2.1.11-Universal.zip) · [SHA-256 校验值](https://github.com/qingtan-labs/AgentTick/releases/download/v2.1.11/SHA256SUMS)

支持 Apple 芯片和 Intel Mac，需要 macOS 12 或更高版本。原生桌面组件需要 macOS 14 或更高版本。

**2.1.11 更新**　下拉菜单中的倒计时与圆环对齐，桌面组件与菜单的百分比显示一致。「每日 Token」区分暂无记录和真实的零用量。修复刷新按钮提前恢复、启动时漏提醒，以及 Antigravity 切换数据源后重复提醒的问题。

**自动更新**　默认每 6 小时检查一次。在 AgentTick 空闲时自动下载、校验、安装并重启应用。可在「设置 → 更新与关于 → 更新方式」改为「仅检查更新」或「手动更新」。之前已关闭自动检查的用户仍使用手动模式。

**Antigravity 双组显示**　`AG 84/0%` 表示 Gemini 最低剩余 84%，Claude / GPT 已有一个周期用尽。两组各自显示进度条。在「设置 → 通用 → Antigravity 模型组」可同时勾选两组，也可只看 Gemini 或 Claude / GPT。此设置仅影响菜单栏。

菜单栏进度条与下拉菜单同色。CX 为青绿色，CL 为橙红色，AG 为蓝色。剩余 20% 及以下时显示橙色，10% 及以下显示红色。点击刷新或按 ⌘R 会检查所有已启用的服务。

**可选安装 CLI**　在「设置 → 服务 → Antigravity → 管理」选择「一键安装 Antigravity CLI」。AgentTick 从 Google 下载并验证安装包，将程序装到 `~/.local/bin/agy`，保留已有安装和终端配置。首次使用如需登录，在终端运行 `~/.local/bin/agy login`，登录 Google 后刷新。

**不装 CLI 查看 Antigravity 额度**　打开 Antigravity 的「设置 → 用量」（简体中文或英文），保持该页可见。在 AgentTick 菜单中点击刷新，选择「前往授权」，按 macOS 提示允许 AgentTick 访问辅助功能。选过「稍后」可点击「连接 Antigravity 客户端」。授权后重新打开菜单或点击刷新。

如果开关已开，菜单仍显示「检查 Antigravity 授权」，点击该项，再选「定位应用并打开设置」。检查访达中选中的应用。若旧授权未生效，仅移除辅助功能中原来的 AgentTick 条目，再拖入当前安装的应用并开启权限。后台同步不会弹窗。

两分钟内完成授权会自动刷新，之后可重新打开菜单或手动刷新。没有安装 CLI 且用量页仍在加载时，请保持页面可见，AgentTick 会自动重试，最多 3 次。「≈」表示估算的倒计时。用量页不可用时，会尝试已登录的官方 CLI，再按保留期限显示旧数据。仅使用 CLI 无需开启辅助功能。建议两端使用同一账号。

下拉菜单和大号组件按 Gemini、Claude / GPT 分组展示 Antigravity 的 5 小时和 7 天额度。Google 提供重置时间时，每个周期会单独显示倒计时。下拉菜单和中、大号组件还会显示已识别的套餐，例如 Google AI Pro。

**升级到 2.1.11**　已在 2.1.10 开启自动安装的用户可等待下次自动更新。使用 2.1.1 至 2.1.9 的用户，请在「设置 → 更新与关于」检查更新并确认安装一次。2.1.0 及更早版本请退出旧版，下载 DMG，将 AgentTick 拖入「应用程序」并替换旧版。

本版采用临时签名，尚未经过 Apple 公证。首次打开前请核对下载来源和校验值。

本仓库只提供产品说明和下载。请使用上方的 DMG 或 ZIP 安装。GitHub 自动生成的「Source code」压缩包只包含说明文档。

[更新记录](CHANGELOG.md) · [隐私说明](PRIVACY.md) · [许可与声明](NOTICE.md)
