# RDPilot

A fast macOS connection manager for Windows computers over Remote Desktop (RDP).

RDPilot brings your connections from **Microsoft Remote Desktop** and **Remote Desktop Manager** into one
place, keeps them in sync, and opens sessions in its own windows, with settings tuned for slow sites.

**[Download the latest installer](../../releases/latest)** (`RDPilot-<version>.pkg`, signed and notarized
by Apple).

> **Security reviewed.** In December 2026 RDPilot went through a full security review of its code: the
> connection engine, the clipboard, how passwords are stored and passed on, imports, updates and the build
> scripts, plus the whole project history for leaked secrets. Every high-severity finding was fixed in
> [version 0.2.1](../../releases/tag/v0.2.1), with automated tests that guard each fix. See
> [Security](#security) below.

## What it does

**Connections**
- Imports and syncs connections from Microsoft Remote Desktop, Remote Desktop Manager (its database or an
  `.rdm` export) and `.rdp` files. Sync only adds what is missing, updates what changed in the source app,
  and never deletes anything without asking. RDPilot only reads the other apps' data, never changes it.
- Groups and subgroups (`Customers/Site A`), favorites, search, and connecting a whole group at once.
- A credentials list: named user name and password pairs, one of them the default. Each connection uses
  the default, a chosen credential, its own, or asks when connecting. Passwords stay in the macOS Keychain.

**Sessions**
- Sessions open in RDPilot's own windows: windowed sessions as tabs of one window, full-screen sessions
  each in their own Space (swipe between them with three fingers). In full screen, the title bar and the
  menu bar appear only when the pointer reaches the top of the screen.
- Sharp text on Retina screens: Windows draws at full resolution with 200% scaling.
- Copy and paste of text, images and files in both directions. Files copied in Windows are downloaded when
  you paste them in Finder.
- Mac folders shared as drives on the remote computer, for every connection or per connection.
- The keyboard behaves like a Mac's: left ⌘ acts as Ctrl (⌘C, ⌘V), right ⌘ is the Windows key.
- The window resizes the remote desktop to fit, and sound plays on the Mac.
- The title bar shows live traffic, the ping to the server and how long the session has been connected.
  After a network drop the session reconnects by itself.
- Connection History: every session with its connected time, data and how it ended, open sessions live,
  and totals per connection.
- Clear explanations when a connection fails (wrong password, server unreachable, session taken over…)
  with the next step to take.

**Slow sites**
- Speed profiles: Auto, Fast network, Balanced, Slow site, Very slow site, or your own (graphics codec,
  colour depth, wallpaper and animations, sound, and more).
- "Test Connection Speed" measures the link to a server and suggests a profile; the tortoise button
  connects once with a lighter profile without changing the saved one.

## Security

RDPilot handles passwords and the screens of your work computers, so security is checked, not assumed.

**The review (December 2026)** covered:
- the connection engine and its handling of data sent by the server, including a server that may be
  hostile (memory safety, the clipboard, files, certificates);
- passwords: where they are stored, how they reach the connection, and whether they could leak into logs,
  files, the command line or error messages;
- imported connections, the update check, code signing, the installer and the build scripts;
- the full project history, for leaked passwords, keys or tokens (none were found).

**What it found and what changed in 0.2.1:**
- An imported connection could hide extra connection options in its name or address (for example, to
  share your whole disk with the server). Imported values are now cleaned before use.
- An attacker on the network could downgrade a connection to the old RDP security layer, which has no
  certificate, to skip the certificate check. RDPilot no longer allows that layer.
- Whatever you copied on the Mac was offered to the server, even while you worked in another app. The
  clipboard is now shared only while the session window is in front, and password managers' private
  copies are never sent.
- The updater would open any installer the release data pointed to. It now downloads only from GitHub and
  opens only installers signed by RDPilot's developer.
- Closing a session at the wrong moment could crash RDPilot; session shutdown is now safe.

**How RDPilot protects you:**
- Passwords live in the macOS Keychain and are never written to files, logs or the command line; session
  logs hide them.
- Server certificates are checked: the first one is remembered and a changed one is refused.
- RDPilot sends nothing anywhere except to your own servers and, for the update check, to GitHub. No
  analytics, no accounts.
- Every installer is signed with RDPilot's Developer ID and notarized by Apple.
- Each fix is covered by automated tests that run on every change.

Further hardening is planned, such as shipping FreeRDP inside the app instead of using Homebrew's copy.
To report a security problem, open an issue in this repository without sensitive details, and RDPilot's developer will
follow up privately.

## Requirements

- A Mac with Apple silicon (M1 or later) and macOS 14 Sonoma or later.
- FreeRDP 3, installed with [Homebrew](https://brew.sh): `brew install freerdp`

## Install

1. Install FreeRDP: `brew install freerdp`
2. Download the latest `.pkg` from [Releases](../../releases/latest) and open it. Installer puts RDPilot in
   your Applications folder and asks for your Mac password.
3. Open RDPilot. To import from Microsoft Remote Desktop, RDPilot needs Full Disk Access: System Settings >
   Privacy & Security > Full Disk Access > + > RDPilot, then reopen RDPilot. (macOS does not let any
   installer grant this; on managed Macs IT can grant it through the device management system.)
4. Import your connections in Settings > Sync, or add them by hand.

## Updates

RDPilot checks this page once a day, or any time from Settings > Updates. When a new version is out, it
shows what changed, downloads the installer and opens it. Nothing is installed without your confirmation.

## Where RDPilot keeps your data

- Connections, settings and the Connection History: `~/Library/Application Support/RDPilot`
- Passwords: the macOS Keychain
- Session logs (passwords hidden, the newest 30): `~/Library/Logs/RDPilot`

## Known limits

- Passwords saved in Remote Desktop Manager are encrypted with its own key and cannot be imported; enter
  them once in RDPilot.
- Sign-in with Microsoft Entra ID (Azure AD) accounts only may not work; domain and local accounts do.
- Intel Macs are not supported.

## Version history

Full notes for every version are on the [Releases](../../releases) page.

- **[0.2.4](../../releases/tag/v0.2.4)**: a notice with Reconnect when the server stops answering;
  reconnecting no longer waits for every retry; pasting files copied in Windows into Finder works;
  right-click an open connection to disconnect it; faster drawing, paused while hidden; memory leak fixed.
- **[0.2.3](../../releases/tag/v0.2.3)**: Connection History, with open sessions live and totals per
  connection; traffic, ping and connected time shown apart in the title bar; Reconnect and several
  full-screen sessions opened together stay full screen; Dock menu lists each session once.
- **[0.2.2](../../releases/tag/v0.2.2)**: no white or grey screen before the desktop appears; a failed
  login in full screen no longer leaves a black screen; session logs are saved for troubleshooting.
- **[0.2.1](../../releases/tag/v0.2.1)**: security update (safer imports, no fallback to old RDP security,
  private clipboard, signed updates only); full screen uses the whole screen; one-line window title.
- **[0.2.0](../../releases/tag/v0.2.0)**: sessions inside RDPilot's own windows, as tabs or full-screen
  Spaces; sharp text on Retina screens; copy and paste of images and files; live traffic and Reconnect.
- **[0.1.1](../../releases/tag/v0.1.1)**: full screen by default; ⌘ keys as Ctrl and the Windows key;
  connection errors explained in RDPilot; shared folders; notarized installer.
- **[0.1.0](../../releases/tag/v0.1.0)**: first release: import and sync, groups, favorites, credentials
  list, speed profiles, sign-in sheet and update checks.

## Credits

RDPilot connects through [FreeRDP](https://www.freerdp.com), the open-source RDP implementation (Apache
License 2.0), installed separately from Homebrew. Microsoft Remote Desktop and Remote Desktop Manager are
trademarks of their owners; RDPilot is not affiliated with them.

This repository holds the installers only; RDPilot is by Shmilovitz.
