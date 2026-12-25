# Usage Nano for Windows

**Version 0.6.11** · Portable desktop widget and tray indicator

[Download the latest release](https://github.com/zerodensity/gptusage-nano-releases/releases/latest)

See your remaining weekly Codex allowance beside the clock. The desktop card adds a five-hour session row when your plan provides one. Each bar turns orange at 50% and red at 20%.

Right-click the widget and open **Settings** to see each account with a current usage reading. If a provider omits the email, you can still check the source and remaining limits.

## Get started

1. Install the [Codex CLI](https://developers.openai.com/codex/cli/) and sign in with your own ChatGPT account using `codex login`. The app requires Windows and .NET Framework 4.8. Codex readings require internet access and an available weekly limit.
2. Download `UsageNano-v0.6.11.zip` from Releases and extract it into a writable local folder. Keep the name `UsageNano.exe`.
3. Run the EXE. Double-click the tray number to toggle the widget. Single-click for details or right-click for sizes, startup and notification settings.

## Updating older installations

Version 0.6.5 enables TLS 1.2 for GitHub downloads. If an earlier version cannot check for updates, exit Nano and replace UsageNano.exe once with the latest release. Keep the same file name and installation folder.

## Widget position

Restarts and updates restore your preferences without rewriting them. Only dragging the widget or moving it with the arrow keys changes its saved position. If the widget needs more room, it stays within the available screen area and returns to your chosen coordinates when space permits.

## Right-click menu

The version beside **Exit** shows the installed build. Right-click the tray icon or widget to see the weekly Codex balance and reset time. Use **Usage details** for the last check, **Refresh now** for a new reading or **Show widget** / **Hide widget** for visibility.

- **Appearance** controls the card, size, position lock and always-on-top mode.
- **Settings** contains low limit alerts, startup, **Codex account** and update status. Select the update status to check again. An available update installs automatically.

## Accounts in one executable

Right-click the tray number or widget and choose **Settings > Accounts**. The account manager is part of **UsageNano.exe**. No companion app, browser extension, developer mode or folder selection is needed. If Hermes is absent, choose a provider or **Skip to usage**. Opening Accounts never signs you in automatically.

| Provider | Where to sign in | How to check |
| --- | --- | --- |
| ChatGPT / Codex | Codex CLI or the official web page | Check uses the local CLI. Web snapshots stay in Accounts to avoid mixing accounts. |
| Gemini | Gemini Usage in your browser | Read tab, Paste rows or Desktop |
| Claude | Claude Usage in your browser | Read tab, Paste rows or Desktop. A redirect to Upgrade provides no reading. |
| Antigravity | Official AGY CLI | Check for the current model groups. A missing client offers a download link. |

Choose **Continue with Google** on the provider page when offered. Each service manages its own session and may skip sign-in. The browser, desktop app, CLI and Hermes can use different accounts. Check the selected account before comparing readings. Nano does not collect passwords, cookies or OAuth tokens.

**Read tab** lists open Chrome and Edge window titles locally. Select the window with the English usage page active and press **Read usage**. The reader checks the usage address and reads accessible text once. It cannot read closed tabs or refresh a website in the background. If the page layout is unsupported, use **Paste rows** with only the English limit labels and percentages. Never paste a password or code.

Gemini and Claude snapshots can fill missing widget rows for up to five minutes. A live reading takes precedence and clears the snapshot. The menu and widget tooltip identify the source. Snapshots are kept in memory only. Automatic checks of existing sources still run every five minutes.

## Optional Hermes reports

Right-click Nano and enable **Settings > Use Hermes as fallback** to fill missing Codex or Claude readings. This is off by default. Nano looks for an existing Windows Hermes Agent CLI with a working `hermes usage --json` command. The app does not install Hermes or sign you in.

Direct readings take priority. Nano checks Hermes only when a Codex check fails or the Claude desktop panel has no reading. An empty or unsupported report adds no placeholder. A Codex report requires a weekly percentage and a future reset. Claude uses account windows only. Gemini and Antigravity keep their existing sources.

Hermes selects its own account, which may differ from the one in your desktop app. Check the source under **Settings**. Nano never combines windows from different sources. Low-limit alerts are suppressed for Hermes Codex reports because these reports may omit account identity. Hermes may contact its providers or refresh its own session. Nano does not import credentials.

## Google Antigravity

Install the [Antigravity CLI](https://antigravity.google/docs/getting-started/?tab=cli) 1.5.22 or later and sign in with your own Google account. Verify [agy usage](https://antigravity.google/docs/cli/commands/usage/) prints percentage rows. Nano checks the default Windows CLI directory and PATH. No open quota panel is needed.

Every five minutes Nano displays the model group with the lowest remaining percentage in either window. Both bars come from that group. Hover for all groups. A bullet marks the displayed group. The compact tile prioritizes its weekly percentage. Missing CLI, sign-in errors, unsupported output or count-only limits leave no tile or section. Nano never reads Google credentials. Tested with simulated CLI output.

## Optional desktop limits

Open **Settings > Usage limits** in Gemini for Windows or **Settings > Usage** in Claude for Windows. Leave that page open and choose **Refresh now** in the tray menu or wait for the next five-minute check. Nano reads the percentages the desktop app currently displays. It cannot refresh the provider page or check a closed panel.

The desktop widget shows one card with an equal section for each readable provider. Choose **Appearance > Widget size** once for both views. Each provider uses the same height as a compact tile (32, 36 or 48 logical pixels). Logos, labels, bars and percentages line up even when one provider has only a weekly limit. A single reading is centered. A second reading fits within the same height.

Unreadable providers disappear, including Codex if neither source returns a usable weekly window. An empty card hides until a reading returns. A card you hid yourself stays hidden.

Compact mode adds a tile for each readable provider, showing weekly remaining when available and session remaining otherwise. Hover for labels. The tray number, alerts and details remain tied to Codex. Missing desktop apps and unreadable panels leave no gaps.

This feature uses Windows accessibility in the current desktop session. It supports English labels and reads no cookies or sign-in files. Gemini was tested with a live panel. Claude support is experimental and was tested with simulated readings only. Plans without a usage panel, translated labels and changes to app layouts can prevent detection.

## Updates and privacy

Version 0.5.0 and later check public GitHub releases on launch and every five minutes. No GitHub account or GitHub CLI is required. For an older installation, exit the app and replace the EXE manually once. Preferences are retained.

The updater checks the ZIP checksum and executable version, then restarts the app. It keeps a recovery copy until the new window loop is ready. The EXE is unsigned. SHA-256 checksums verify integrity and do not authenticate the publisher.

By default, Codex usage data comes from your local Codex CLI session. No login is bundled. A question mark means the app could not confirm current usage. Check the tray menu for details. Avoid sharing screenshots that show your account information.

This repository distributes binaries and documentation only. Use the versioned ZIP under Releases. GitHub's automatic source archives contain documentation only.

Usage Nano is independent and is not endorsed by OpenAI. ChatGPT and its logo belong to OpenAI.
