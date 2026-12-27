# Mythos Controller - downloads

Turn a **second physical keyboard** into a dedicated macro keyboard on Windows 10 / 11, without
drivers. Your normal keyboard (Keyboard 1) is never touched; every key of the second keyboard
(Keyboard 2) can type text, paste a snippet, send a shortcut, open a program or a website, run a
command or your own Python / PowerShell code, or switch profiles and pages.
Since 1.3.0: **MYTHOS SEQUENCER** (reusable sequences of keys, nested sequences, delays), **MYTHOS MOUSE ENGINE**
(record, edit and replay the mouse and the keyboard) and **MYTHOS TARGET MEMORY** (teach each key where its action runs:
a learned position, a screen, a window or a UI element).
Since 1.5.0: **MYTHOS PROFILE SWITCHER** (optional, Settings → Profile Switcher): a small floating toolbar of profile
buttons just above the taskbar next to the Windows clock; one click activates that profile, the toolbar stays.
Since 1.6.0: **MYTHOS INTERRUPT** (on by default): moving the real mouse, clicking, pressing a key or starting
another action stops the running action, sequence or mouse playback at once.
Since 1.7.0: **updates from the application** (Settings → Mises à jour): a daily check, a notice when a newer release
exists, and a verified install (signature and SHA-256) that keeps your current version to come back to.
Since 1.8.0: **image buttons** on the Profile Switcher toolbar: Profile 1, 2, 3 show a picture, the active one is ringed in
white, and **button 0** is the Standard profile (Keyboard 2 as a normal keyboard, like OFF).
Latest: **2.0.1** (same features as 2.0.0, simpler release signing). Since 2.0.0 (V2): a simpler interface in **French, Arabic (right to left) and English**, one « Outils » menu, Settings in
5 sections with a search box, **several macro keyboards** (each with its own profiles), one « Appareils connectés » page
(BRIDGE, Search Node, remote devices), code and commands run only after « Activer ». Same release for Linux.
1.4.1 (bug fixes): image targets refuse an image shown twice on screen and find a single image wherever it is;
Profile Switcher icons recover by themselves if their window stops.

This repository only distributes the **released builds**, the install instructions and the changelog.
The source code is developed in a private repository.

## Download

**[Latest release](https://github.com/othoth77/mythos-controller-releases/releases/latest)** - its downloads include:

| File | What it is |
|---|---|
| `MythosController-<version>-win64-setup.exe` | **Installer** (recommended). Per-user, no administrator rights needed. |
| `MythosController-<version>-win64.zip` | Portable build: unzip and run `MythosController.exe`. |
| `mythos-controller-linux-<version>.tar.gz` | Linux edition (releases 2.0.0 and later), with its checksum in `...tar.gz.sha256`. |
| `SHA256SUMS-all.txt` | Checksums of the three files above (2.0.1). In 2.0.0 and earlier the file is `SHA256SUMS.txt` and covers the two Windows files. |

No GitHub account or permission is needed to download.

## Install

1. Download the installer from the latest release.
2. *(Recommended)* Check it: in PowerShell, `Get-FileHash .\MythosController-<version>-win64-setup.exe` must print the same
   SHA-256 as the matching line of `SHA256SUMS-all.txt` (`SHA256SUMS.txt` in 2.0.0 and earlier).
3. Run the installer. Windows SmartScreen may say the publisher is unknown, because the files are **not
   code-signed**: choose **More info -> Run anyway** only if the checksum matched.
4. Start **Mythos Controller** from the Start menu. In **Devices**, click **Use as Keyboard 2** on your second keyboard,
   then click a key on the on-screen keyboard and choose what it does. Drag a key onto another key to copy its setting.

**Update**: run the newer installer; it installs over the old version. **Uninstall**: Windows Settings -> Apps.
Your settings, backups and logs live in `%APPDATA%\MythosKeyboardController` and are **never** touched by an
install, update or uninstall (delete that folder yourself if you want them gone).

## Install on Linux

Built for Ubuntu with XFCE (X11). Needs Python 3.11 or newer and Chrome or Chromium (the interface opens in its window).

1. Download `mythos-controller-linux-<version>.tar.gz` and its `.sha256` file from the latest release.
2. In the download folder:

   ```bash
   sha256sum -c mythos-controller-linux-<version>.tar.gz.sha256
   tar -xzf mythos-controller-linux-<version>.tar.gz
   bash mythos-controller-linux-<version>/packaging/install.sh
   ```

It installs for your user only, without `sudo`. A USB Keyboard 2 plugged into the Linux machine also needs read
permission: see the `README.md` inside the archive (that one step uses `sudo`).

**Update**: the archive's own `update.sh` does not work for public users, nor do the `gh` download commands in its
`README.md`. The update check inside the Linux application does not work for them either, so watch the releases page.
To update by hand: download the newer `.tar.gz` and `.sha256` and run the three commands above. Closing the window does
not stop Mythos Controller, so end it with this command, then open it again from the menu:

```bash
pkill -u "$(id -u)" -f 'mythos-controller/[^ ]*/mkc_linux/__main__.py'
```

## Requirements (Windows)

- Windows 10 or 11, 64-bit.
- Microsoft Edge **WebView2 Runtime** (included with Windows 11 and with Microsoft Edge on Windows 10).
- Python (or the `py` launcher) **only** if you use Python *Custom Code* keys; PowerShell code works as is.

## Known limitations and security notes

- **Not code-signed**: SmartScreen may warn on first run; some antivirus tools are cautious about any program that installs a
  keyboard hook (this one is a documented `WH_KEYBOARD` hook used to tell the two keyboards apart).
- The hook does not reach **elevated (administrator) windows** or Microsoft Store (UWP) apps: there, a Keyboard 2 key
  types normally and its action does not run.
- With Keyboard 2 switched ON every key of Keyboard 2 is swallowed; keys without a setting do nothing.
- **Custom Code** runs with your user rights and is not sandboxed. It only runs after you have checked and *activated* it key by key.
- By default logs contain no typed text and no tokens, and links are reduced to `scheme://host` (typed text is logged only if you switch "log sensitive" on).
- Tested on Windows 10 Pro 22H2. Windows 11 is expected to work but was not tested.
- Going back to 1.0.0 is not supported if you use Custom Code keys (back up `%APPDATA%\MythosKeyboardController` first).
- Since 1.3.0 the configuration is version 5: an older version cannot read it and starts with defaults. Before going back,
  restore `config.pre-v5.json` (kept by 1.3.0 in `%APPDATA%\MythosKeyboardController`) as `config.json`.
- **Updates** (Windows): since 1.7.0, Settings → « Mises à jour » can check, verify (signed manifest and SHA-256) and
  install a newer release. From 1.x or 2.0.0, run the 2.0.1 installer once; later updates are then offered in the
  application.

See [CHANGELOG.md](CHANGELOG.md) for what changed in each version and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)
for the open-source components (the full license texts are installed in the `licenses` folder next to the program).

## Support

Open an [issue](https://github.com/othoth77/mythos-controller-releases/issues). Do not paste configuration files, logs or
credentials into a public issue.

## License

Mythos Controller is released under the [MIT License](LICENSE).
