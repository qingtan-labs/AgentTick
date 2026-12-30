# Changelog

## [Windows x64 预览版 · 0.1.9](https://github.com/qingtan-labs/AgentTick/releases/tag/windows-v0.1.9)

**0.1.8 及更早版本需手动升级一次。** 先从系统托盘退出 AgentTick，再下载与当前安装类型相同的包。三种包均包含桌面应用，选一种即可。

| 下载 | 升级方式 |
| --- | --- |
| [安装版 MSI](https://github.com/qingtan-labs/AgentTick/releases/download/windows-v0.1.9/AgentTick-0.1.9-win-x64-UserSetup.msi) | 推荐。双击覆盖当前用户的安装。以后默认每 6 小时检查，空闲时自动安装。 |
| [便携版 ZIP](https://github.com/qingtan-labs/AgentTick/releases/download/windows-v0.1.9/AgentTick-0.1.9-win-x64-Portable.zip) | 解压替换原目录。以后默认仅检查，下载后手动替换文件。 |
| [Win + W 小组件 MSIX](https://github.com/qingtan-labs/AgentTick/releases/download/windows-v0.1.9/AgentTick-0.1.9-win-x64-Widgets.msix) | 适用于 Windows 11 22H2 及以上，需 Windows Web Experience Pack 及 x64 Windows App Runtime 1.8。默认仅检查，按系统要求手动安装。 |

三个包均未签名。安装前请对照 [SHA-256 校验值](https://github.com/qingtan-labs/AgentTick/releases/download/windows-v0.1.9/SHA256SUMS.txt) 核对下载。未签名 MSIX 需要管理员权限，可能影响其他用户，请先阅读[微软安装说明](https://learn.microsoft.com/windows/msix/package/unsigned-package)。

### 在哪里检查更新

- 打开「设置 → 更新」或右键托盘图标，选择「检查更新」。Windows 独立判断版本，不会提示安装 Mac 版。
- 安装版支持「自动安装」「仅检查」「手动」。自动安装会等待面板和菜单收起、手动额度草稿处理完毕，再核对下载和安装包信息。安装结束后重启应用。手动检查时由你确认安装。
- 断网或限流后会推迟检查。安装失败会暂停同一版本的自动安装，仍可手动重试。未保存的手动额度可在编辑页放弃修改。

[Windows 使用说明](https://qingtan-labs.github.io/AgentTick/?platform=windows#windows-updates) · [隐私说明](https://github.com/qingtan-labs/AgentTick/blob/windows-v0.1.9/PRIVACY.md)

### Windows x64 preview

Users on 0.1.8 or earlier need to exit AgentTick and upgrade manually once using the same package type. From 0.1.9, open **设置 → 更新** or right-click the tray icon to check for updates. The per-user MSI checks every six hours and installs when idle by default. Manual checks require confirmation. Portable ZIP and widget MSIX builds check for new versions but leave installation to you. The UI is in Simplified Chinese. All three packages are unsigned. Verify the SHA-256 checksums before installation.

## [AgentTick 2.1.11](https://github.com/qingtan-labs/AgentTick/releases/tag/v2.1.11)

[下载通用版 DMG](https://github.com/qingtan-labs/AgentTick/releases/download/v2.1.11/AgentTick-2.1.11-Universal.dmg) · [ZIP](https://github.com/qingtan-labs/AgentTick/releases/download/v2.1.11/AgentTick-2.1.11-Universal.zip) · [SHA-256](https://github.com/qingtan-labs/AgentTick/releases/download/v2.1.11/SHA256SUMS)

### macOS 额度显示、刷新与提醒改进

**如何升级**　2.1.10 已开启「自动更新并安装」的用户，保持 AgentTick 运行即可。默认每 6 小时检查一次，发现新版后，关闭菜单和设置、趋势等窗口即可自动安装并重启 AgentTick。悬浮卡片可以保留。

使用「仅检查更新」「手动更新」或 2.1.1 至 2.1.9 的用户，请在「设置 → 更新与关于」检查更新并确认安装。2.1.0 及更早版本请手动下载并替换应用。升级保留 2.1.10 的更新方式。更早版本若已关闭自动检查，仍保持手动更新，否则默认自动安装。

- 5 小时和 7 天额度的倒计时、重置日期分别对齐各自的圆环。空卡片和服务设置更紧凑，保留已有的圆环或进度条选择。
- 「每日 Token」区分正在加载、暂无数据和真实的 0。数值提示贴近对应柱子。在「趋势与用量」按 ⌘R 刷新，聚焦图表后用左右方向键查看数值。
- 刷新按钮会等所有已启用的额度来源完成后再恢复。修复启动时可能漏发低额度提醒，以及 Antigravity 在客户端与 CLI 之间切换时重复提醒、趋势断开的问题。
- 桌面组件与菜单统一百分比取整方式。无数据时不再显示「旧数据」，小号组件减少重复的倒计时刷新。
- 自动安装后，下次成功检查更新时会重新显示检查时间表。若安装回滚，即使手动重试也失败，AgentTick 也会暂停自动安装这一构建。

构建 84 支持 macOS 12 及以上的 Apple 芯片和 Intel Mac。原生桌面组件需要 macOS 14 及以上。AgentTick 使用临时签名，未经 Apple 公证，首次打开前请核对来源和校验值。

### Clearer quotas and more reliable refreshes and alerts on macOS

**Getting this update**　If automatic installation is enabled on 2.1.10, keep AgentTick running. It checks every six hours by default. Once an update is available, close the menu and any open AgentTick windows to let it install and restart. Floating cards can stay visible.

If you use check-only or manual mode, or have 2.1.1–2.1.9, check for updates in Settings → Updates & About and confirm installation. On 2.1.0 or earlier, download and replace the app manually. Your 2.1.10 update mode carries over. Earlier versions switch to automatic installation unless you disabled automatic checks.

- Each five-hour and weekly quota ring now has its own aligned countdown and reset date. Empty cards and service settings take up less space. Your choice of rings or bars is preserved.
- Daily Tokens distinguishes loading, missing data and reported zeros. Values appear beside their bars. Press ⌘R to refresh Trends & Usage, or focus the chart and use the arrow keys to inspect values.
- The refresh button stays busy until all enabled quota sources finish. Fixed missed low-quota alerts at startup and duplicate alerts or gaps in trends when Antigravity switches between the desktop app and CLI.
- Widgets round percentages consistently with the menu. Empty quotas no longer show a stale label, and small widgets skip redundant countdown refreshes.
- The next successful check after automatic installation shows the update schedule again. After a rollback, AgentTick skips automatic installation of the same build even if a manual retry fails.

Build 84 runs on Apple silicon and Intel Macs with macOS 12 or later. Native widgets require macOS 14 or later. AgentTick is ad-hoc signed and has not been notarized by Apple. Verify the source and checksum before opening.

[Privacy](https://github.com/qingtan-labs/AgentTick/blob/v2.1.11/PRIVACY.md) · [Notices](https://github.com/qingtan-labs/AgentTick/blob/v2.1.11/NOTICE.md) · [All releases](https://github.com/qingtan-labs/AgentTick/releases)

## [AgentTick 2.1.10](https://github.com/qingtan-labs/AgentTick/releases/tag/v2.1.10)

[下载通用版 DMG](https://github.com/qingtan-labs/AgentTick/releases/download/v2.1.10/AgentTick-2.1.10-Universal.dmg) · [ZIP](https://github.com/qingtan-labs/AgentTick/releases/download/v2.1.10/AgentTick-2.1.10-Universal.zip) · [SHA-256](https://github.com/qingtan-labs/AgentTick/releases/download/v2.1.10/SHA256SUMS)

### macOS 默认自动更新并安装

**这次如何升级**　使用 2.1.1 至 2.1.9 的用户，请在「设置 → 更新与关于」检查更新并确认安装一次。2.1.0 及更早版本请手动下载并替换应用。原先关闭自动检查的用户仍使用手动模式。

- 升级后，AgentTick 运行时默认每 6 小时检查一次。发现新版后，等你关闭菜单和设置、趋势等窗口，再下载、校验、安装并重启 AgentTick。悬浮额度卡片可以保持显示。
- 可在「设置 → 更新与关于 → 更新方式」改选「仅检查更新」或「手动更新」。主动点击检查时，下载前仍会请你确认。
- 设置页显示上次检查和预计下次检查时间。网络失败后，重试间隔逐步延长至 15 分钟、1 小时和 6 小时。遇到服务器限流时可能稍晚重试。
- 更新前核对发布清单、文件校验值和应用签名完整性。替换或启动失败时尝试恢复旧版。回滚后，同一构建不会再自动安装。

构建 83 支持 macOS 12 及以上的 Apple 芯片和 Intel Mac。原生桌面组件需要 macOS 14 及以上。AgentTick 使用临时签名，未经 Apple 公证，首次打开前请核对来源和校验值。

### Automatic installation by default on macOS

**Getting this update**　On 2.1.1–2.1.9, check for updates in Settings → Updates & About and approve this installation once. On 2.1.0 or earlier, download and replace the app manually. If you disabled automatic checks, manual mode stays on.

- After upgrading, AgentTick checks every six hours by default while running. When its menus and windows close, it downloads, verifies and installs the update, then restarts itself. Floating quota cards can stay visible.
- Choose check-only or manual updates in Settings → Updates & About → Update mode. Checks you start yourself always ask before downloading.
- Settings shows the last check and the next scheduled check or retry. Network retries back off from 15 minutes to one hour, then six hours. Server rate limits can delay a retry.
- AgentTick verifies the release manifest, checksums and signature integrity before installing. If replacement or launch fails, it tries to restore the previous app. A rolled-back build requires manual confirmation.

Build 83 runs on Apple silicon and Intel Macs with macOS 12 or later. Native widgets require macOS 14 or later. AgentTick is ad-hoc signed and has not been notarized by Apple. Verify the source and checksum before opening.

[Privacy](https://github.com/qingtan-labs/AgentTick/blob/v2.1.10/PRIVACY.md) · [Notices](https://github.com/qingtan-labs/AgentTick/blob/v2.1.10/NOTICE.md) · [All releases](https://github.com/qingtan-labs/AgentTick/releases)

## [AgentTick 2.1.9](https://github.com/qingtan-labs/AgentTick/releases/tag/v2.1.9)

[下载通用版 DMG](https://github.com/qingtan-labs/AgentTick/releases/download/v2.1.9/AgentTick-2.1.9-Universal.dmg) · [ZIP](https://github.com/qingtan-labs/AgentTick/releases/download/v2.1.9/AgentTick-2.1.9-Universal.zip) · [SHA-256](https://github.com/qingtan-labs/AgentTick/releases/download/v2.1.9/SHA256SUMS)

### 减少后台刷新时的 CPU 和内存占用

- 收起菜单后，AgentTick 暂停排版额度卡片。菜单栏数字照常更新，展开时会显示最新读数。
- 多项自动查询同时到期时，命令行工具依次运行，减少瞬时内存占用。排在后面的查询可能稍晚完成。手动刷新和读取 Antigravity 用量页仍可立即发起。
- 桌面组件跳过内容相同的倒计时画面，保留额度重置、数据过期和跨天更新。旁白会连续读出每个周期的余量和重置信息。

**升级**　2.1.1 及以上版本可在「设置 → 更新与关于」检查更新。2.1.0 或更早版本请先手动下载替换一次。原有偏好设置会保留。

构建 82 支持 macOS 12 及以上的 Apple 芯片和 Intel Mac。原生桌面组件需要 macOS 14 及以上。AgentTick 使用临时签名，未经 Apple 公证，首次打开前请核对来源和校验值。

### Lower CPU and memory use during background updates

- AgentTick lays out the quota cards when you open the menu. The menu bar keeps updating while the menu is closed.
- Scheduled command-line queries run one at a time to reduce peak memory use. A later query may finish a little later. Manual refresh requests and checks of the Antigravity Usage pane can still start immediately.
- Desktop widgets skip duplicate countdown frames while keeping reset times, stale readings, retention deadlines and day changes up to date. VoiceOver reads the quota and reset details together for each period.

**Upgrading**　Check for updates in Settings on 2.1.1 or later. On 2.1.0 or earlier, manually replace your existing copy once. Your settings carry over.

Build 82 runs on Apple silicon and Intel Macs with macOS 12 or later. Native widgets require macOS 14 or later. AgentTick is ad-hoc signed and has not been notarized by Apple. Verify the source and checksum before opening.

[Privacy](https://github.com/qingtan-labs/AgentTick/blob/v2.1.9/PRIVACY.md) · [Notices](https://github.com/qingtan-labs/AgentTick/blob/v2.1.9/NOTICE.md) · [All releases](https://github.com/qingtan-labs/AgentTick/releases)

## [AgentTick 2.1.8](https://github.com/qingtan-labs/AgentTick/releases/tag/v2.1.8)

[下载通用版 DMG](https://github.com/qingtan-labs/AgentTick/releases/download/v2.1.8/AgentTick-2.1.8-Universal.dmg) · [ZIP](https://github.com/qingtan-labs/AgentTick/releases/download/v2.1.8/AgentTick-2.1.8-Universal.zip) · [SHA-256](https://github.com/qingtan-labs/AgentTick/releases/download/v2.1.8/SHA256SUMS)

### 在菜单栏分开查看 Antigravity 两组额度

- `AG 84/0%` 表示左侧 Gemini 最低剩余 84%，右侧 Claude / GPT 已有一个周期用尽。每组分别取各自周期中最低的余量，进度条独立显示。
- 默认同时显示两组。打开「设置 → 通用 → Antigravity 模型组」，取消勾选 Claude / GPT 即可只看 Gemini。也可只选 Claude / GPT。选择立即生效，重启后保留。
- 只有一组可用时，菜单栏自动收窄为一个百分比。单选时不会用另一组的额度替代。下拉菜单、桌面组件、低额度提醒和趋势仍保留完整数据。

**升级**　2.1.1 及以上版本可在「设置 → 更新与关于」检查更新。2.1.0 或更早版本请先手动下载替换一次。原有偏好设置会保留。

构建 81 支持 macOS 12 及以上的 Apple 芯片和 Intel Mac。原生桌面组件需要 macOS 14 及以上。AgentTick 使用临时签名，未经 Apple 公证，首次打开前请核对来源和校验值。

### Separate Antigravity quotas in the menu bar

- In `AG 84/0%`, Gemini has 84% left and Claude / GPT has exhausted one of its limits. Each side shows the lowest remaining percentage across that group's quota periods, with its own progress bar.
- Both groups appear by default. In Settings → General → Antigravity model groups, uncheck Claude / GPT to show only Gemini, or keep just Claude / GPT. The change applies immediately and persists after restart.
- When only one group is available, the item shrinks to a single percentage. A pinned group never falls back to a different one. The dropdown, widgets, alerts and trends keep all groups.

**Upgrading**　Check for updates in Settings on 2.1.1 or later. On 2.1.0 or earlier, manually replace your existing copy once. Your settings carry over.

Build 81 runs on Apple silicon and Intel Macs with macOS 12 or later. Native widgets require macOS 14 or later. AgentTick is ad-hoc signed and has not been notarized by Apple. Verify the source and checksum before opening.

[Privacy](https://github.com/qingtan-labs/AgentTick/blob/v2.1.8/PRIVACY.md) · [Notices](https://github.com/qingtan-labs/AgentTick/blob/v2.1.8/NOTICE.md) · [All releases](https://github.com/qingtan-labs/AgentTick/releases)

## [AgentTick 2.1.7](https://github.com/qingtan-labs/AgentTick/releases/tag/v2.1.7)

[下载通用版 DMG](https://github.com/qingtan-labs/AgentTick/releases/download/v2.1.7/AgentTick-2.1.7-Universal.dmg) · [ZIP](https://github.com/qingtan-labs/AgentTick/releases/download/v2.1.7/AgentTick-2.1.7-Universal.zip) · [SHA-256](https://github.com/qingtan-labs/AgentTick/releases/download/v2.1.7/SHA256SUMS)

### Antigravity 一键安装与额度同步

- 在「设置 → 服务 → Antigravity → 管理」中可一键安装 Google 官方 CLI。AgentTick 会校验安装包及 Google 签名，保留已有安装和终端配置。首次使用如需登录，在终端运行 `~/.local/bin/agy login`。
- 关闭 Antigravity 用量页后，点击刷新即可通过已登录的 CLI 查询，无需辅助功能权限。Google 返回具体重置时间时，菜单和组件会显示日期与时刻。没有提供时间的周期会标明「暂无重置时间」。
- 修复部分客户端已授权且已打开「设置 → 用量」仍读不到额度的问题。用量页可读时仍优先使用该页面，「≈」表示页面给出的倒计时是估算值。优化了 CLI 启动较慢时的套餐识别。

**升级**　2.1.1 及以上版本可在「设置 → 更新与关于」检查更新。2.1.0 或更早版本请先手动下载替换一次。原有偏好设置会保留。

构建 80 支持 macOS 12 及以上的 Apple 芯片和 Intel Mac。原生桌面组件需要 macOS 14 及以上。AgentTick 使用临时签名，未经 Apple 公证，首次打开前请核对来源和校验值。

### Antigravity setup and quota refresh

- Install the official Google CLI from Settings → Services → Antigravity → Manage. AgentTick verifies the package and Google signature and preserves existing installations and shell settings. If you need to sign in, run `~/.local/bin/agy login` in Terminal.
- Close Usage in Antigravity and refresh AgentTick to use the signed-in CLI without Accessibility permission. The menu and widgets show each exact reset time Google returns and identify missing times.
- Fixed an issue reading an authorized Usage panel in some client versions. An open, readable panel still takes priority. Its rounded countdowns are marked ≈. Plan detection now allows more time for a slow CLI startup.

**Upgrading**　Check for updates in Settings on 2.1.1 or later. On 2.1.0 or earlier, manually replace your existing copy once. Your settings carry over.

Build 80 runs on Apple silicon and Intel Macs with macOS 12 or later. Native widgets require macOS 14 or later. AgentTick is ad-hoc signed and has not been notarized by Apple. Verify the source and checksum before opening.

[Privacy](https://github.com/qingtan-labs/AgentTick/blob/v2.1.7/PRIVACY.md) · [Notices](https://github.com/qingtan-labs/AgentTick/blob/v2.1.7/NOTICE.md) · [All releases](https://github.com/qingtan-labs/AgentTick/releases)

## [AgentTick 2.1.6](https://github.com/qingtan-labs/AgentTick/releases/tag/v2.1.6)

[下载通用版 DMG](https://github.com/qingtan-labs/AgentTick/releases/download/v2.1.6/AgentTick-2.1.6-Universal.dmg) · [ZIP](https://github.com/qingtan-labs/AgentTick/releases/download/v2.1.6/AgentTick-2.1.6-Universal.zip) · [SHA-256](https://github.com/qingtan-labs/AgentTick/releases/download/v2.1.6/SHA256SUMS)

### 菜单栏配色和刷新

- 菜单栏进度条与下拉菜单统一配色。Codex（CX）用青绿色，Claude（CL）用橙红色，Antigravity（AG）用蓝色。剩余额度不超过 20% 时变橙，降至 10% 及以下时变红。保留上次读数时，百分比变淡，进度条仍为连续实线。
- 点击菜单里的刷新按钮或按 ⌘R，会检查所有已启用的服务，包括没有固定在菜单栏上的服务。后台正在同步时也可以刷新，重复点击不会叠加请求。
- 只使用 Antigravity 客户端时，授权后或手动刷新时若用量页仍在加载，请保持「设置 → 用量」可见。AgentTick 会显示「即将自动重试」，最多再读取 3 次。读取成功、暂停同步或撤销授权后停止重试。

**升级**　2.1.1 及以上版本可从「设置 → 更新与关于」检查更新。2.1.0 或更早版本需要手动下载替换一次。原有偏好设置会保留。

构建 79 支持 macOS 12 及以上的 Apple 芯片和 Intel Mac。原生桌面组件需要 macOS 14 及以上。应用使用临时签名，未经 Apple 公证，首次打开前请核对来源和校验值。

### Menu bar colors and refresh

- The bars match the dropdown. Codex (CX) uses teal, Claude (CL) terracotta and Antigravity (AG) blue. At 20% or less the bar turns orange. At 10% or less it turns red. A cached reading dims the number and keeps the bar solid.
- Refresh or ⌘R in the menu checks all enabled services, including those hidden from the menu bar. A background check no longer blocks a manual refresh. Repeated clicks share the work in progress.
- If you use Antigravity without the CLI and Usage is still loading after you grant access or refresh manually, keep Settings → Usage visible. AgentTick shows “Retrying soon” and retries up to three times. Retries stop on success, when you pause sync or when you revoke access.

**Upgrading**　Check for updates in Settings on 2.1.1 or later. On 2.1.0 or earlier, manually replace your existing copy once. Your settings carry over.

Build 79 runs on Apple silicon and Intel Macs with macOS 12 or later. Native widgets require macOS 14 or later. This build is ad-hoc signed and has not been notarized by Apple. Verify the source and checksum before opening.

[Privacy](https://github.com/qingtan-labs/AgentTick/blob/v2.1.6/PRIVACY.md) · [Notices](https://github.com/qingtan-labs/AgentTick/blob/v2.1.6/NOTICE.md) · [All releases](https://github.com/qingtan-labs/AgentTick/releases)

## [AgentTick 2.1.5](https://github.com/qingtan-labs/AgentTick/releases/tag/v2.1.5)

[下载通用版 DMG](https://github.com/qingtan-labs/AgentTick/releases/download/v2.1.5/AgentTick-2.1.5-Universal.dmg) · [ZIP](https://github.com/qingtan-labs/AgentTick/releases/download/v2.1.5/AgentTick-2.1.5-Universal.zip) · [SHA-256](https://github.com/qingtan-labs/AgentTick/releases/download/v2.1.5/SHA256SUMS)

### 改善 Antigravity 客户端额度读取

AgentTick 可以直接读取 Antigravity 客户端的额度，CLI 仍为可选。新版能识别分开展示的剩余百分比和嵌套的模型组。未安装 CLI 时，菜单会区分授权未生效、未找到用量页和未识别到额度等情况。

1. 在 Antigravity 打开「设置 → 用量」，保持百分比可见。支持简体中文和英文界面。
2. 在 AgentTick 菜单中点击刷新。首次使用时点「前往授权」，在 macOS 辅助功能中允许 AgentTick。此前选过「稍后」可点「连接 Antigravity 客户端」。
3. 如果开关已开，菜单仍显示「检查 Antigravity 授权」，点进去选择「定位应用并打开设置」。确认访达选中的是已安装的应用。若旧授权未生效，在辅助功能中仅移除原来的 AgentTick，再拖入选中的应用并开启权限。
4. 授权后重新打开 AgentTick 菜单或点击刷新。即使超过两分钟，也能在打开菜单时检测到新授权。

后台同步不会弹出授权请求。关闭用量页后，AgentTick 会尝试已登录的官方 CLI，再按保留期限显示旧数据。「≈」表示估算的倒计时。

**升级**　2.1.1 及以上版本可从「设置 → 更新与关于」检查更新。2.1.0 或更早版本需要手动下载替换一次。原有偏好设置会保留。

构建 78 支持 macOS 12 及以上的 Apple 芯片和 Intel Mac。原生桌面组件需要 macOS 14 及以上。应用使用临时签名，未经 Apple 公证，首次打开前请核对来源和校验值。

### More reliable Antigravity desktop quota readings

The CLI remains optional. AgentTick recognizes remaining percentages split across labels and nested model groups. Without the CLI, the menu now distinguishes missing access, a missing Usage panel and unrecognized quota values.

1. Open Settings → Usage in Antigravity and keep the percentages visible. English and Simplified Chinese are supported.
2. Click Refresh in the AgentTick menu. Choose Request Access and allow AgentTick in macOS Accessibility. If you chose Later, select Connect Antigravity Desktop.
3. If the switch is on but Check Antigravity Access still appears, choose it, then Show App and Open Settings. Verify that Finder selected your installed copy. If the existing permission did not take effect, remove only the old AgentTick entry from Accessibility, drag in the selected copy and enable it.
4. Reopen the AgentTick menu or click Refresh. Opening the menu detects newly granted access even after the two-minute wait has ended.

Background sync never prompts. When the panel is closed, AgentTick tries the signed-in CLI, then falls back to retained data. The ≈ symbol marks estimated countdowns.

**Upgrading**　Check for updates in Settings on 2.1.1 or later. On 2.1.0 or earlier, manually replace your existing copy once. Your settings carry over.

Build 78 runs on Apple silicon and Intel Macs with macOS 12 or later. Native widgets require macOS 14 or later. This build is ad-hoc signed and has not been notarized by Apple. Verify the source and checksum before opening.

[Privacy](https://github.com/qingtan-labs/AgentTick/blob/v2.1.5/PRIVACY.md) · [Notices](https://github.com/qingtan-labs/AgentTick/blob/v2.1.5/NOTICE.md) · [All releases](https://github.com/qingtan-labs/AgentTick/releases)

## [AgentTick 2.1.4](https://github.com/qingtan-labs/AgentTick/releases/tag/v2.1.4)

[下载通用版 DMG](https://github.com/qingtan-labs/AgentTick/releases/download/v2.1.4/AgentTick-2.1.4-Universal.dmg) · [ZIP](https://github.com/qingtan-labs/AgentTick/releases/download/v2.1.4/AgentTick-2.1.4-Universal.zip) · [SHA-256](https://github.com/qingtan-labs/AgentTick/releases/download/v2.1.4/SHA256SUMS)

### 直接从菜单连接 Antigravity

不用再逐层查找 Mac 的授权入口。已安装 Antigravity 客户端时，可以按以下步骤查看额度。

1. 在 Antigravity 打开「设置 → 用量」，保持该页打开。支持简体中文和英文界面。
2. 在 AgentTick 菜单中点击刷新，或勾选 Antigravity。首次提示时点「前往授权」，按 macOS 提示允许 AgentTick 访问辅助功能。
3. 两分钟内完成授权会自动刷新。若已选过「稍后」或拒绝授权，在菜单中点「连接 Antigravity 客户端」即可重试。

后台同步不弹窗。仅使用已登录的官方 CLI 无需授权。用量页不可读时会尝试 CLI，再按保留期限显示旧数据。「≈」表示估算的倒计时。

**升级**　2.1.1 及以上版本可从「设置 → 更新与关于」检查更新。2.1.0 或更早版本需要手动下载替换一次。原有偏好设置会保留。

构建 77 支持 macOS 12 及以上的 Apple 芯片和 Intel Mac。原生桌面组件需要 macOS 14 及以上。应用使用临时签名，未经 Apple 公证，首次打开前请核对来源和校验值。

### Connect Antigravity from the menu

1. Open Settings → Usage in Antigravity and keep the panel open. English and Simplified Chinese are supported.
2. Click Refresh or select Antigravity in the AgentTick menu. Choose Request Access when prompted and allow AgentTick in macOS Accessibility.
3. Allow access within two minutes for an automatic refresh. If you chose Later or declined, select Connect Antigravity Desktop in the menu to try again.

Background sync never prompts. The signed-in official CLI works without Accessibility. When the panel is unavailable, AgentTick tries the CLI, then falls back to retained data. The ≈ symbol marks estimated countdowns.

**Upgrading**　Check for updates in Settings on 2.1.1 or later. On 2.1.0 or earlier, manually replace your existing copy once. Your settings carry over.

Build 77 runs on Apple silicon and Intel Macs with macOS 12 or later. Native widgets require macOS 14 or later. This build is ad-hoc signed and has not been notarized by Apple. Verify the source and checksum before opening.

[Privacy](https://github.com/qingtan-labs/AgentTick/blob/v2.1.4/PRIVACY.md) · [Notices](https://github.com/qingtan-labs/AgentTick/blob/v2.1.4/NOTICE.md) · [All releases](https://github.com/qingtan-labs/AgentTick/releases)

## [AgentTick 2.1.3](https://github.com/qingtan-labs/AgentTick/releases/tag/v2.1.3)

[下载通用版 DMG](https://github.com/qingtan-labs/AgentTick/releases/download/v2.1.3/AgentTick-2.1.3-Universal.dmg) · [ZIP](https://github.com/qingtan-labs/AgentTick/releases/download/v2.1.3/AgentTick-2.1.3-Universal.zip) · [SHA-256](https://github.com/qingtan-labs/AgentTick/releases/download/v2.1.3/SHA256SUMS)

### 从 Antigravity 客户端查看额度

只安装了 Antigravity 桌面版，也可以查看套餐、模型组余量和重置倒计时。使用客户端读取时需保持用量页打开，支持简体中文和英文界面。

1. 在 Mac「系统设置 → 隐私与安全性 → 辅助功能」中添加并允许 AgentTick。
2. 打开 Antigravity 的「设置 → 用量」，保持该页打开。
3. 点击 AgentTick 菜单中的刷新按钮。来源显示「Antigravity 客户端」即表示读取成功。

客户端只显示取整后的时长，菜单和组件会用「≈」标明估算值。用量页不可用时，会尝试已登录的官方 CLI。已有 CLI 的用户可以继续使用，无需开启辅助功能。两个来源都不可用时，仍按保留期限显示旧数据和上次更新时间。

**升级**　2.1.1 及以上版本可从「设置 → 更新与关于」检查更新。2.1.0 或更早版本需要手动下载替换一次。原有偏好设置会保留。

构建 76 支持 macOS 12 及以上的 Apple 芯片和 Intel Mac。原生桌面组件需要 macOS 14 及以上。应用使用临时签名，未经 Apple 公证，首次打开前请核对来源和校验值。

### Read quota from Antigravity Desktop

You can now check your plan, model-group quotas and reset countdowns without installing the CLI. The desktop reader supports the English and Simplified Chinese interfaces.

1. On your Mac, add and allow AgentTick under System Settings → Privacy & Security → Accessibility.
2. Open Settings → Usage in Antigravity and keep the panel open.
3. Click Refresh in the AgentTick menu. Look for “Antigravity desktop” as the source.

The menu and widgets mark estimates from rounded countdowns with ≈. When the panel is unavailable, AgentTick tries the signed-in official CLI. CLI users can leave Accessibility off. If both sources are unavailable, cached quota keeps its original observation time and follows your retention preference.

**Upgrading**　Check for updates in Settings on 2.1.1 or later. On 2.1.0 or earlier, manually replace your existing copy once. Your settings carry over.

Build 76 runs on Apple silicon and Intel Macs with macOS 12 or later. Native widgets require macOS 14 or later. This build is ad-hoc signed and has not been notarized by Apple. Verify the source and checksum before opening.

[Privacy](https://github.com/qingtan-labs/AgentTick/blob/v2.1.3/PRIVACY.md) · [Notices](https://github.com/qingtan-labs/AgentTick/blob/v2.1.3/NOTICE.md) · [All releases](https://github.com/qingtan-labs/AgentTick/releases)

## [AgentTick 2.1.2](https://github.com/qingtan-labs/AgentTick/releases/tag/v2.1.2)

[下载通用版 DMG](https://github.com/qingtan-labs/AgentTick/releases/download/v2.1.2/AgentTick-2.1.2-Universal.dmg) · [ZIP](https://github.com/qingtan-labs/AgentTick/releases/download/v2.1.2/AgentTick-2.1.2-Universal.zip) · [SHA-256](https://github.com/qingtan-labs/AgentTick/releases/download/v2.1.2/SHA256SUMS)

### Antigravity 额度与重置时间

- 下拉菜单和中、大号额度组件会显示 Google 官方 CLI 识别到的套餐，例如 Google AI Pro。
- 下拉菜单和大号组件按 Gemini 和 Claude / GPT 分组。两个周期都有数据时，左边是 5 小时额度，右边是 7 天额度。
- 即使余量为 100%，只要 Google 返回重置时间，对应周期就会显示倒计时。若同组两个周期都缺少时间，只提示一次，仍可查看各自的余量。

**升级方式**　2.1.1 用户可在「设置 → 更新与关于」中检查更新。使用 2.1.0 或更早版本时，请先退出应用，再手动下载安装并替换原有应用。原有设置会保留。

构建 75 支持 macOS 12 及以上的 Apple 芯片和 Intel Mac。原生桌面组件需要 macOS 14 或更高版本。应用采用临时签名，未经 Apple 公证，首次打开前请核对下载来源和校验值。

### Antigravity quotas and reset times

- The menu and medium and large quota widgets show your plan, such as Google AI Pro, when the Google CLI identifies it.
- The menu and large widget group limits by Gemini and Claude / GPT. When both periods are available, the five-hour limit is on the left and the weekly limit is on the right.
- Each period shows a countdown whenever Google provides its reset time, even at 100% remaining. If neither time is available, a single notice appears for the group and both percentages stay visible.

**Upgrading**　On 2.1.1, check for updates in Settings. On 2.1.0 or earlier, quit the app and manually replace your existing copy with this download. Your preferences carry over.

Build 75 runs on Apple silicon and Intel Macs with macOS 12 or later. Native widgets require macOS 14 or later. The app is ad-hoc signed and has not been notarized by Apple. Verify the download source and checksum before opening.

[Privacy](https://github.com/qingtan-labs/AgentTick/blob/v2.1.2/PRIVACY.md) · [Notices](https://github.com/qingtan-labs/AgentTick/blob/v2.1.2/NOTICE.md) · [All releases](https://github.com/qingtan-labs/AgentTick/releases)

## [AgentTick 2.1.1](https://github.com/qingtan-labs/AgentTick/releases/tag/v2.1.1)

[下载通用版 DMG](https://github.com/qingtan-labs/AgentTick/releases/download/v2.1.1/AgentTick-2.1.1-Universal.dmg) · [ZIP](https://github.com/qingtan-labs/AgentTick/releases/download/v2.1.1/AgentTick-2.1.1-Universal.zip) · [SHA-256](https://github.com/qingtan-labs/AgentTick/releases/download/v2.1.1/SHA256SUMS)

**从 2.1.0 或更早版本升级，请手动下载一次。** 退出菜单栏中的应用，打开 DMG，用 AgentTick 替换原来的应用。若旧应用仍叫 AgentReadout，请只保留一份应用。原有设置会保留。

本版修复 GitHub 仓库更名后应用内检查更新失败的问题。安装 2.1.1 后，可以继续在「设置 → 更新与关于」中检查更新。下载前会核对仓库、版本标签和文件名，安装前会校验 SHA-256、应用标识、版本和签名完整性。

构建 74 支持 macOS 12 及以上的 Apple 芯片和 Intel Mac。原生桌面组件需要 macOS 14 或更高版本。应用采用临时签名，未经 Apple 公证，首次打开前请核对下载来源和校验值。

### English

**Upgrading from 2.1.0 or earlier requires one manual download.** Quit the menu bar app, open the DMG and replace the existing app. If your old copy is named AgentReadout, keep just one installation. Your preferences carry over.

This release fixes in-app update checks after the GitHub repository rename. Once you install 2.1.1, you can check for updates in Settings again. The updater verifies the repository, tag and filename before downloading, then checks SHA-256, the bundle identifier, version and code-signing integrity before installation.

Build 74 runs on Apple silicon and Intel Macs with macOS 12 or later. Native widgets require macOS 14 or later. The build is ad-hoc signed and has not been notarized by Apple. Verify the source and checksum before opening.

[Privacy](https://github.com/qingtan-labs/AgentTick/blob/v2.1.1/PRIVACY.md) · [Notices](https://github.com/qingtan-labs/AgentTick/blob/v2.1.1/NOTICE.md) · [All releases](https://github.com/qingtan-labs/AgentTick/releases)

## [AgentTick 2.1.0](https://github.com/qingtan-labs/AgentTick/releases/tag/v2.1.0)

[Download for Mac · DMG](https://github.com/qingtan-labs/AgentTick/releases/download/v2.1.0/AgentTick-2.1.0-Universal.dmg) · [ZIP](https://github.com/qingtan-labs/AgentTick/releases/download/v2.1.0/AgentTick-2.1.0-Universal.zip) · [SHA-256](https://github.com/qingtan-labs/AgentTick/releases/download/v2.1.0/SHA256SUMS)

AgentReadout 现已更名为 **AgentTick**。本版支持 macOS 12 及以上的 Apple 芯片和 Intel Mac，原生桌面组件需要 macOS 14 及以上。主程序与组件的构建号均为 73。

- 在菜单栏勾选 Codex、Claude 和 Antigravity，任选一到三个服务并排显示。剩余额度组件可以跟随同一选择。
- 支持通过已登录的 Antigravity CLI 查看各模型组的剩余额度、重置时间、24 小时趋势和低额度提醒。
- 下拉菜单和组件优先使用本机客户端图标。新增环形与进度条切换，改善小尺寸文字、每日 Token 日期与组件刷新。
- Claude 读取本机桌面缓存，也可在「设置 → 服务 → Claude → 管理」接入 Claude Code 状态栏。旧额度默认展示三个月，可自定义期限。

首次安装请打开 DMG，将 AgentTick 拖入「应用程序」。从旧版升级时，请先退出应用，再用下载包替换原有安装，保留设置。安装包采用临时签名，尚未经过 Apple 公证。请核对下载来源和 SHA-256，首次打开时 macOS 可能提示安全确认。

### English

AgentReadout is now **AgentTick**. This Universal release runs on Apple silicon and Intel Macs with macOS 12 or later. Native widgets require macOS 14 or later. The app and widget both use build 73.

- Show any combination of Codex, Claude and Antigravity in the menu bar. The quota widget can follow your selection.
- Get Antigravity quota and reset times by model group through the signed-in CLI, with optional 24-hour trends and low-quota alerts.
- Use local client icons, choose rings or bars, and see clearer reset times and dates on compact widgets. Quota and Daily Tokens refresh independently.
- Read Claude quota from local Desktop data or connect the optional Claude Code status line in Settings → Services → Claude → Manage. Cached quotas remain visible for three months by default, with adjustable retention.

For a new installation, open the DMG and drag AgentTick into Applications. To upgrade from an older version, quit it and replace your existing installation. Settings are preserved. The downloads use ad-hoc signing and have not been notarized by Apple. Verify the source and checksum before opening. macOS may prompt for confirmation.

[Privacy](https://github.com/qingtan-labs/AgentTick/blob/v2.1.0/PRIVACY.md) · [Changelog](https://github.com/qingtan-labs/AgentTick/blob/v2.1.0/CHANGELOG.md) · [Third-party notices](https://github.com/qingtan-labs/AgentTick/blob/v2.1.0/NOTICE.md)

## [AgentReadout 2.0.2](https://github.com/qingtan-labs/AgentTick/releases/tag/v2.0.2)

Daily Token widgets now use their own refresh schedule and advance the seven-day chart at midnight. Quota updates no longer consume the Daily Token refresh budget. This release also recognizes the Codex CLI bundled inside newer ChatGPT installations.

The upgrade preserves settings, widget identifiers and usage data.

The app, native widget, and optional launcher use build 38. AgentReadout is an independent third-party utility, not affiliated with or endorsed by OpenAI or Anthropic.

## [AgentReadout 2.0.1](https://github.com/qingtan-labs/AgentTick/releases/tag/v2.0.1)

This update restores the relative reset countdown in the menu for both Codex and Claude. Progress-bar cards show the time remaining alongside the reset date; ring cards prioritize the countdown within their smaller layout. Unknown or elapsed reset times are not guessed, and the full timestamp remains available on hover.

The app, widget, and optional launcher use build 36. Existing settings and widget identifiers remain unchanged. Claude can show a countdown only when its data source supplies a valid future reset time.

AgentReadout is an independent third-party utility, not affiliated with or endorsed by OpenAI or Anthropic.

## [AgentReadout 2.0.0](https://github.com/qingtan-labs/AgentTick/releases/tag/v2.0.0)

Gauge for Codex is now **AgentReadout**: one native macOS view for Codex and Claude quota, daily Token activity, and desktop widgets.

### Highlights

- Redesigned menu bar, settings, quota cards, and small/medium/large quota widgets; optional ring style alongside the default bars.
- Codex and Claude plan labels, clear disconnected/stale states, low-quota alerts, and manual fallback for either service.
- Daily Token activity from Codex's existing daily aggregates, with its five cumulative metrics and small/medium/large Token widgets. Claude daily activity is shown only when an existing client statistics cache is available.
- Optional 24-hour quota trends, system-following appearance and language with overrides, and a login-startup switch.
- New bilingual AgentReadout website with a lighter design, draggable signal detail, responsive previews of small/medium/large and Daily Token widgets, and reduced-motion support.
- The application, launcher, website logo, and favicon use the approved 01 deep-blue refined icon. GitHub project and website paths are now named AgentReadout.
- Menu quota cards again show the time remaining until reset alongside the date. Codex and Claude use the same display rule; an unknown or expired reset time is never guessed.

### Upgrade notes

The bundle identifier, widget identifier, URL scheme, and preferences domain stay the same, so existing settings and widgets can migrate. Existing automatic updates keep the application's current filesystem location. New downloads contain `AgentReadout.app`. If a much older build cannot auto-update, install this release manually.

The release is ad-hoc signed and **not Apple notarized**. Verify the SHA-256 checksums from this release before installation. macOS 12+ is supported; native WidgetKit desktop widgets require macOS 14+.

AgentReadout is an independent third-party utility, not affiliated with or endorsed by OpenAI or Anthropic.

## [Gauge for Codex 1.0.1](https://github.com/qingtan-labs/AgentTick/releases/tag/v1.0.1)

This release adds a native macOS desktop quota widget and in-app update checks.

### Desktop widget

- On macOS 14 or later, launch Gauge once, then right-click the desktop, choose **Edit Widgets**, search for **Gauge for Codex**, and add the small or medium native widget.
- The native WidgetKit widget uses the system's desktop background and wallpaper-aware tint. Keep Gauge running to update the quota; the last successful snapshot remains visible if the app is temporarily unavailable.
- On macOS 12–13, choose **Desktop Widget → Show on Desktop** for the draggable floating widget. On newer systems this is available under **Floating Widget (Legacy)**; hide it after adding the native widget if you do not want both.
- Small layout shows the most constrained quota window, progress, reset countdown, and exact local reset time.
- Medium layout shows both the 5-hour and 7-day windows, each with its own reset time, when both are available.
- The compact title mark matches the Windows edition; small and medium sizes align with macOS widget proportions.
- The legacy floating widget uses a neutral translucent background; unlike the native widget, its wallpaper tint cannot perfectly match macOS widgets.
- Respects the macOS Reduce Transparency accessibility setting with an opaque system background.
- The legacy floating widget can be dragged; its visibility, size, and position persist across launches.
- For the floating fallback, Finder/desktop focus uses the system window background; other foreground apps use a translucent material treatment.
- The floating fallback works across Spaces and recovers to the main display if a saved monitor is disconnected.
- The menu-bar app and floating fallback support macOS 12 or later. Native WidgetKit requires macOS 14 or later.

### Updates

- Manual update checks are available from the menu.
- Automatic checks run once a day by default and can be disabled.
- Automatic installation verifies SHA-256, bundle identity, version, and code-signing integrity before replacement and relaunch.

### Installation note

This consolidated package is version 1.0.1 (build 8). If you installed any earlier 1.0.1 build or the withdrawn 1.0.2/1.0.3 builds, download and install this package again. The app cannot automatically move from those builds to the consolidated 1.0.1 release.

Public builds are ad-hoc signed and are not Apple-notarized. After dragging the app to Applications, Control-click it and choose **Open** on first launch. Do not disable Gatekeeper.

## [Gauge for Codex 1.0.0](https://github.com/qingtan-labs/AgentTick/releases/tag/v1.0.0)

The first public release of Gauge for Codex.

### What is included

- Native macOS menu-bar percentage and progress display.
- Multiple usage windows with most-constrained-window selection.
- Localized reset countdowns and exact local reset times.
- Automatic refresh, wake refresh, cached values, and stale-data warnings.
- Compact display and manual fallback.
- Universal 2 support for Apple silicon and Intel Macs.
- English, Simplified Chinese, Japanese, and Spanish.

### Installation note

This build is ad-hoc signed and is not Apple-notarized. After dragging the app to Applications, Control-click it and choose **Open** on first launch. Do not disable Gatekeeper.

### Independence

Gauge for Codex is an unofficial third-party utility. It is not affiliated with or endorsed by OpenAI.
