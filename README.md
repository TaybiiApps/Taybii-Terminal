# Taybii Terminal

**A real Android terminal, reimagined for touch.**

A chat-style interface for your Linux workflow, with the original native Termux shell and terminal emulator available one tap away.

[Download APK](https://github.com/TaybiiApps/Taybii-Terminal/releases/latest) · [Source archive](https://github.com/TaybiiApps/Taybii-Terminal/releases/latest) · [Report an issue](https://github.com/TaybiiApps/Taybii-Terminal/issues)

![Taybii Terminal — Developer Edition](feature-graphic.png)

## Screenshots

<p align="center">
  <img src="01-chat.png" alt="Chat command interface" width="220">
  <img src="02-developer-tools.png" alt="Developer tools" width="220">
  <img src="03-packages.png" alt="Package center" width="220">
</p>
<p align="center">
  <img src="04-tracked-command.png" alt="Tracked command with live output" width="220">
  <img src="05-sessions.png" alt="Session manager and per-session options" width="220">
</p>

Actual Taybii Terminal 3.0.2 Android screens, framed for presentation; device status/navigation bars cropped.

## Highlights

- **Chat-style shell:** send commands and read real terminal output in a clean, scrollable conversation.
- **Native terminal:** switch to the original interactive terminal for full-screen and interactive programs.
- **Developer tools:** browse the local APT package inventory, access home files, and edit text/source files.
- **Offline command suggestions:** use installed commands, recent history and local paths; suggestions fill the draft without running it.
- **Workspaces and sessions:** open, rename, switch between or close shells; save encrypted workspace metadata locally.
- **Tracked commands:** review and run a separate non-interactive command, see actual exit status, duration and output, and optionally receive a completion notification.
- **Neutral glass UI:** refined translucent controls and consistent glass panels, designed for a phone.

Package installations and upgrades still require network access to the chosen package repositories and execute only when you send a reviewed command.

## Install

1. Download the ARM64 APK from [Releases](https://github.com/TaybiiApps/Taybii-Terminal/releases/latest).
2. Install the APK from a trusted source. The first shell launch may initialize the Termux bootstrap.
3. Use the command composer, or choose **Terminal** to open the native shell.

Android 7.0+ (64-bit ARM). Package `com.termux`. Taybii Terminal is signed with its own release certificate, so it **cannot update an official Termux installation in place**. Back up any important Termux files and configuration before changing installations. Existing Taybii Terminal users can update directly with the same signing key. Do not uninstall an existing working installation without a backup.

## Source, licenses and credits

Taybii Terminal is an independently customized fork of [Termux v0.118.3](https://github.com/termux/termux-app/tree/v0.118.3), not an official Termux release. It retains the original Termux native terminal and PTY engine. All upstream copyright notices and component licenses are retained. Licensed under GPL-3.0-only; see the included license files and component notices for details. The release includes the corresponding source snapshot and build documentation, with native bootstrap provenance documented alongside it. All developer signing material is excluded; the public source uses Android's default debug signing for local builds. See [LICENSE](LICENSE) and [upstream license exceptions](LICENSE.md).

Made by **TaybiiApps**. Credit to the Termux developers and contributors.

## Privacy

Local shell workflows do not require AI or a cloud account. Commands can alter files and network connections just as they can in Termux. Review commands before running them.


