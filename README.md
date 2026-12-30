# AgentTick

[简体中文](README.zh-Hans.md) · [Website](https://qingtan-labs.github.io/AgentTick/) · [All releases](https://github.com/qingtan-labs/AgentTick/releases)

Check your remaining Codex, Claude and Antigravity quotas from the Mac menu bar or Windows system tray.

## Windows 0.1.9 · x64 preview

**[MSI](https://github.com/qingtan-labs/AgentTick/releases/download/windows-v0.1.9/AgentTick-0.1.9-win-x64-UserSetup.msi)** · [ZIP](https://github.com/qingtan-labs/AgentTick/releases/download/windows-v0.1.9/AgentTick-0.1.9-win-x64-Portable.zip) · [MSIX](https://github.com/qingtan-labs/AgentTick/releases/download/windows-v0.1.9/AgentTick-0.1.9-win-x64-Widgets.msix) · [SHA-256](https://github.com/qingtan-labs/AgentTick/releases/download/windows-v0.1.9/SHA256SUMS.txt)

Exit 0.1.8 or earlier and upgrade manually once. The MSI checks every six hours by default and installs when idle. Portable and widget editions check only. Choose one package. All are unsigned. The interface is in Simplified Chinese. [Upgrade instructions](https://github.com/qingtan-labs/AgentTick/releases/tag/windows-v0.1.9)

## Download 2.1.11 for macOS

**[Download the Universal DMG](https://github.com/qingtan-labs/AgentTick/releases/download/v2.1.11/AgentTick-2.1.11-Universal.dmg)** · [ZIP](https://github.com/qingtan-labs/AgentTick/releases/download/v2.1.11/AgentTick-2.1.11-Universal.zip) · [SHA-256](https://github.com/qingtan-labs/AgentTick/releases/download/v2.1.11/SHA256SUMS)

Apple silicon and Intel · macOS 12 or later · Native desktop widgets on macOS 14 or later.

**New in 2.1.11**  Countdown labels now align with each quota ring. Widgets and menus round percentages consistently. Daily Tokens distinguishes missing records from zeros. This update fixes early refresh completion, missed startup alerts and duplicate alerts when Antigravity changes sources.

**Automatic updates**  AgentTick checks every six hours by default. When idle, it downloads, verifies and installs new releases, then restarts itself. To approve each update or disable scheduled checks, choose Settings → Updates & About → Update mode. Previously disabled checks stay disabled.

**Two Antigravity groups**  In `AG 84/0%`, Gemini has 84% left and Claude / GPT has reached one of its limits. Each group shows the lowest remaining percentage across its periods. Open Settings → General → Antigravity model groups to choose either group or both. This setting affects only the menu bar.

Menu bar colors match the dropdown. CX is teal, CL is terracotta and AG is blue. At 20% or less the bar turns orange, and at 10% or less it turns red. Refresh or ⌘R checks every enabled service.

**Optional CLI installation**  Choose Settings → Services → Antigravity → Manage → Install Antigravity CLI. AgentTick downloads and verifies the Google package, installs it at `~/.local/bin/agy`, and leaves existing installations and shell settings alone. If sign-in is needed, run `~/.local/bin/agy login` in Terminal and refresh.

**Antigravity without the CLI**  Leave Settings → Usage open in Antigravity (English or Simplified Chinese). Click Refresh in the AgentTick menu, choose Request Access and allow AgentTick in macOS Accessibility. If you chose Later, select Connect Antigravity Desktop. Reopen the menu or click Refresh after granting access.

If the switch is on but the menu still shows Check Antigravity Access, choose it, then Show App and Open Settings. Verify the copy selected in Finder. If the existing permission did not take effect, remove only the old AgentTick entry from Accessibility, drag in the installed copy and enable it. Background sync never requests permission.

AgentTick refreshes automatically if you grant access within two minutes. Otherwise reopen the menu or click Refresh. If the CLI is absent and Usage is still loading, keep the panel open for up to three automatic retries. The ≈ symbol marks estimated countdowns. When the panel is unavailable, AgentTick tries the signed-in official CLI, then falls back to retained data. CLI users can leave Accessibility off. Use the same account in both clients.

The menu and large widget group Antigravity’s five-hour and weekly limits by Gemini and Claude / GPT. Each period has its own countdown when Google provides a reset time. The menu and medium and large widgets also show recognized plans such as Google AI Pro.

**Upgrading to 2.1.11**  If automatic installation is enabled on 2.1.10, wait for the next scheduled check. On 2.1.1–2.1.9, check for updates in Settings → Updates & About and confirm this installation once. On 2.1.0 or earlier, quit the old app, download the DMG and drag AgentTick into Applications to replace the old version.

This build is ad-hoc signed and has not been notarized by Apple. Verify the download and its checksum before opening.

This repository hosts documentation and downloads. Use the DMG or ZIP listed above to install the app. GitHub’s automatic “Source code” archives contain documentation only.

[Release notes](CHANGELOG.md) · [Privacy](PRIVACY.md) · [Notices](NOTICE.md)
