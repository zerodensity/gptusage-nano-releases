# Usage Nano for Windows

**Version 0.5.0** · Portable desktop widget and tray indicator

[Download the latest release](https://github.com/zerodensity/gptusage-nano-releases/releases/latest)

See your remaining weekly Codex allowance beside the clock. The desktop card adds a five-hour session row when your plan provides one. Each bar turns orange at 50% and red at 20%.

## Get started

1. Install the [Codex CLI](https://developers.openai.com/codex/cli/) and sign in with your own ChatGPT account using `codex login`. The app requires Windows, .NET Framework 4.8, internet access and an available weekly limit.
2. Download `UsageNano-v0.5.0.zip` from Releases and extract it into a writable local folder. Keep the name `UsageNano.exe`.
3. Run the EXE. Double-click the tray number to toggle the widget. Single-click for details or right-click for sizes, startup and notification settings.

## Updates and privacy

Version 0.5.0 and later check public GitHub releases on launch and every five minutes. No GitHub account or GitHub CLI is required. For an older installation, exit the app and replace the EXE manually once. Preferences are retained.

The updater checks the ZIP checksum and executable version, then restarts the app. It keeps a recovery copy until the new window loop is ready. The EXE is unsigned. SHA-256 checksums verify integrity and do not authenticate the publisher.

Usage data comes from your local Codex CLI session. No login is bundled. A question mark means the app could not confirm current usage. Check the tray menu for details. Avoid sharing screenshots that show your account information.

This repository distributes binaries and documentation only. Use the versioned ZIP under Releases. GitHub's automatic source archives contain documentation only.

Usage Nano is independent and is not endorsed by OpenAI. ChatGPT and its logo belong to OpenAI.
