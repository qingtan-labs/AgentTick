# Privacy

## Windows 0.1.9

AgentTick reads quota information through supported local clients, caches and optional status-line input. Clients can contact their own providers. Preferences, quota snapshots, optional alerts and trend history, and update preferences and timing are stored under the current user's local AgentTick application data. The Windows widget edition can also store summary data for its widgets. AgentTick does not send quota, login or conversation data to GitHub.

By default AgentTick requests public release metadata from GitHub every six hours while running. The per-user MSI can also download checksums and installer files from GitHub and its release asset servers. These services receive standard web request information including the IP address. Portable ZIP and MSIX users download updates manually. Choose 设置 → 更新 → 手动 to stop scheduled checks.

Windows 版通过本机客户端、缓存和可选的状态栏输入读取额度。客户端可能自行联网。设置、额度快照、可选的提醒与趋势记录和更新状态保存在本机。启用 Windows 小组件时还会保存展示摘要。默认每 6 小时向 GitHub 查询公开版本信息，安装版还可下载安装包和校验文件。GitHub 及其下载服务会收到 IP 地址等常规网络请求信息。更新请求不会上传额度、登录凭据或聊天内容。选择「设置 → 更新 → 手动」可关闭定时检查。

## macOS 2.1.11

This section covers AgentTick for macOS 2.1.11. The previous release, AgentTick 2.1.10, has a [separate privacy notice](https://github.com/qingtan-labs/AgentTick/blob/v2.1.10/PRIVACY.md).

## Data the app reads

**Optional Antigravity desktop access.** If Antigravity is running, choosing it in the menu bar or refreshing manually may show a one-time explanation. Request Access and Request Again ask macOS for permission. Show App and Open Settings selects the running app in Finder and opens Accessibility settings. If the settings page cannot open, AgentTick asks macOS to show the permission prompt instead. You control which copy has access. It remembers that you deferred or requested access on this Mac. Background sync does not prompt you.

When Antigravity sync is enabled and you have granted AgentTick macOS Accessibility access, it can inspect the running Antigravity app’s accessibility tree to find Settings → Usage. macOS grants broad access. AgentTick limits its lookup to this client and uses the visible plan, model groups, remaining quota and approximate countdowns from its Usage panel. It does not automate clicks, copy conversations or retain raw interface text. You can revoke access in System Settings → Privacy & Security → Accessibility. An unavailable panel falls back to the existing CLI path. Without the CLI, AgentTick can retry the local panel up to three times after a permission grant or a manual refresh. Pausing sync or revoking access stops these retries.

The app locates a Codex executable already installed on the Mac and requests the account rate-limit summary through the local `app-server` stdio interface. The response is normalized to usage percentages, reset timestamps, window durations, and an explicit plan label when available.

AgentTick reads five-hour and seven-day quota samples from Claude Desktop’s local `plan-usage-history.json`. Optionally, Claude Code can send the `rate_limits` fields of its documented status line to the bundled AgentTickStatusLine helper. The app selects the newest valid observation from either source. Each window and its available reset time come from that observation. The sample time remains visible when the data ages.

Pausing Claude quota sync stops new reads and prevents the status-line helper from writing new samples. A previous observation can remain visible as old data for the selected retention period. To disconnect the optional helper, restore your previous `statusLine` command or remove the added setting in Claude Code.

## Data the app stores

AgentTick saves your Antigravity menu bar group selection in local preferences. Choosing which groups to show does not change which quota data the app reads or what appears in widgets and alerts.

When the desktop Usage panel cannot be read, AgentTick checks for the separately installed Google Antigravity CLI, which supplies quota with `agy usage --json` and manages its own Google sign-in. You can pause sync under Settings → Services → Antigravity → Manage. The host saves model-group labels, reported percentages, exact or estimated reset times and the latest successful refresh in local preferences, including while sync is paused. It reads the documented `plan_tier` field with a session-only CLI configuration. The session sends no prompt and the app does not keep its terminal output or the other status fields. The host holds recognized plan names in memory and includes them in the widget snapshot, which the extension caches locally.

Codex membership labels come from the quota response. For Claude Desktop, the app compares the sample’s organization with the local profile in `~/.claude.json` and shows an available plan only when the organizations match and the profile is less than seven days old. The status-line input carries no plan. Account identifiers are compared in memory only.

The following values are stored in the app's macOS UserDefaults domain:

- normalized usage-window percentages;
- recognized membership labels (not account identifiers or emails);
- reset timestamps and window durations;
- the last successful refresh time;
- the selected menu-bar and desktop-widget display modes;
- the selected provider and any explicit pause or resume choice for Codex, Claude, and Antigravity quota sync;
- the shared quota display retention setting. AgentTick keeps one normalized quota snapshot per service. The setting hides old automatic values after the selected period, three calendar months by default.
- the update mode, last successful check, retry timing, available version and build, and the target version and build of the last installation attempt and whether it was confirmed manually.
- up to 24 hours of normalized quota samples (provider, observed time, period, remaining percentage, reset time), in five-minute buckets. Antigravity samples include the model group with the lowest remaining quota for each period. This recording can be disabled or cleared independently;
- low-quota notification preferences and per-window threshold deduplication state, including the model group for Antigravity. Notifications are off by default and require system authorization. No sound is requested.

## Daily Token activity

While AgentTick is running, it requests `account/usage/read` through the locally installed Codex app-server at launch, about every 30 minutes, and on manual refresh, so the Daily Token desktop widget can update without opening the statistics window. Only official daily token buckets and five numeric summary fields are retained: lifetime tokens, peak daily tokens, longest single turn duration, current streak and longest streak. Thread-level details are discarded. This request can contact OpenAI using the existing Codex sign-in.

When the statistics window is open, the page reads only an existing Claude Code `stats-cache.json` under `CLAUDE_CONFIG_DIR` or `~/.claude`, limited to 8 MB and the `dailyModelTokens` aggregate. Background widget updates do not read this Claude cache. AgentTick does not create or rebuild it. Its coverage follows the source's local records and may include previous accounts on this Mac; it is not an account-wide Claude total. No session logs are scanned. Missing, malformed or unavailable source data stays unavailable, rather than becoming a fabricated zero. Dates and update coverage are shown as supplied by the source. AgentTick does not save a separate daily usage history; the WidgetKit extension may cache one latest normalized snapshot for offline display. No prices are shown and no cache-hit ratio is inferred from daily totals. The separate, optional 24-hour quota trend still uses AgentTick's own samples and is off by default for new installs.

Login startup is controlled by a per-user LaunchAgent property list. Fresh installs default to off; upgrades preserve the existing RunAtLoad choice. Changing it affects the next login and does not terminate the currently running app.

## Data the app does not collect

AgentTick does not collect prompts or conversation history, look up subscription credentials, or read browser cookies, passwords or API keys. The optional status-line helper extracts only numeric quota fields. An existing status-line command can still receive its usual input. AgentTick has no analytics, advertising, crash-reporting service or developer-operated backend.

## Network behavior

While running, AgentTick checks the public GitHub Releases API for `qingtan-labs/AgentTick` about every six hours and reads `update.json` when available. Failed requests may retry sooner. These requests identify the app and version. They do not include your quota data or provider credentials.

Automatic installation is the default for new installations and upgrades with scheduled checks enabled. When AgentTick is idle it downloads the release ZIP and `SHA256SUMS` from GitHub. Before an automatic installation it checks the published archive digest, manifest, checksums, bundle identity, version, build, macOS compatibility and signature integrity. It restarts itself after installation.

In Settings → Updates & About, choose check-only to approve each download or manual updates to disable scheduled checks. Previously disabled checks stay disabled. A check you start manually always asks before downloading an update.

On macOS 14+, native widgets ask the running menu-bar app for normalized data over `127.0.0.1:38429`. The server listens only on the local loopback interface and serves quota percentages, window durations, reset timestamps, last-update time, recognized membership labels, the latest seven Codex daily Token aggregates and the five numeric official summary metrics. It does not serve credentials, account identifiers, email addresses, prompts, conversation content, or raw Codex responses. Other programs running under the same Mac may reach this local endpoint, so these quota and Token aggregates should not be treated as secret data.

The locally installed Codex component may communicate with OpenAI using the account already configured on the Mac in order to return current usage data. That communication is governed by the user's OpenAI agreement and settings.

Choosing Install Antigravity CLI requests the macOS release manifest from Google's Antigravity updater on `run.app` and downloads the matching package from `storage.googleapis.com`. These requests use an ephemeral session without stored cookies or credentials. AgentTick checks the SHA-512 digest and Google Developer ID signature before installing `~/.local/bin/agy`. This optional installation leaves existing files and shell settings unchanged. Google sign-in takes place in the CLI.

The locally installed Antigravity CLI may communicate with Google when querying quota. AgentTick shares normalized model quota data and a recognized plan name with its local widget extension.

AgentTick reads Claude quota entirely on the Mac. Claude Desktop records usage at its own cadence and omits reset times. Eligible Claude Code sessions may include percentages and reset times after their first API response. The helper writes only the observation time and available quota fields to `~/Library/Application Support/AgentTick/claude-statusline.json` with owner-only permissions. Users can remove the file after disconnecting the helper. Details of the upstream fields are in [Claude Code’s status-line documentation](https://code.claude.com/docs/en/statusline).

## Manual values and removal

Manual quota values stay in the same local UserDefaults domain. Uninstalling the application does not automatically erase preferences. Remove them separately with:

```bash
defaults delete com.qingtanlabs.gaugeforcodex
defaults delete group.com.qingtanlabs.gaugeforcodex
```
