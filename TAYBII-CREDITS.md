# Taybii Terminal: attribution and source

Taybii Terminal is an independently customized fork of [Termux](https://github.com/termux/termux-app), based on [Termux v0.118.3](https://github.com/termux/termux-app/tree/v0.118.3). The native terminal emulator and PTY engine are not rewritten or owned by TaybiiApps. All upstream copyright notices and component licences are retained. See upstream LICENSE.md, the GPLv3-only license text in LICENSE.GPL-3.0.txt, and the individual licence files in the modules.

The ARM64 native libraries are incorporated unchanged from the official v0.118.3 ARM64 release. The corresponding upstream C source, module build configuration and pinned Termux bootstrap download recipe are included in this source snapshot. See TAYBII-NATIVE-PROVENANCE.txt. Termux packages are developed separately at https://github.com/termux/termux-packages and retain their individual licenses.

The TaybiiApps additions are the Android chat presentation, command workspace, related Java tests, and branding. Public releases must include their corresponding source and preserve the upstream attribution. This fork is not endorsed by or affiliated with the Termux project or Apple. The package identifier remains com.termux for in-place updates of earlier Taybii Terminal builds. Official Termux uses a different signing certificate, so this fork cannot install over or alongside the official com.termux app on the same Android profile. Do not uninstall a working official Termux installation without backing up important files first.

The private signing key is retained separately and is not included in the source archive.
