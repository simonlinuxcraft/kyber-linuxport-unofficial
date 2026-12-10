<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/kyber-linux-port-logo-dark.svg">
    <img src="assets/kyber-linux-port-logo-light.svg" alt="Kyber Linux Port - Unofficial" width="640">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/simonlinuxcraft/kyber-linuxport-unofficial/releases/latest"><img src="assets/banner-badge-appimage.svg" alt="AppImage" height="32"></a>
  &nbsp;
  <a href="https://aur.archlinux.org/packages/kyber-launcher-unofficial-appimage"><img src="assets/banner-badge-aur.svg" alt="AUR" height="32"></a>
  &nbsp;
  <a href="#steam-deck--steamos"><img src="assets/banner-badge-steam-deck.svg" alt="Steam Deck" height="32"></a>
</p>

<p align="center">
  <img src="assets/banner-label-for.svg" alt="for" height="16"><br>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-battlefront.svg">
    <img src="assets/banner-battlefront-light.svg" alt="Star Wars Battlefront II" width="280">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/simonlinuxcraft/kyber-linuxport-unofficial/releases/latest"><img src="https://img.shields.io/github/v/release/simonlinuxcraft/kyber-linuxport-unofficial?label=release&color=f8b133" alt="Latest release"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-GPLv3-blue" alt="GPLv3"></a>
  <img src="https://img.shields.io/badge/glibc-2.39%2B-lightgrey" alt="Requires glibc 2.39 or newer">
</p>

<p align="center">
  <a href="https://github.com/simonlinuxcraft/kyber-linuxport-unofficial/releases/latest"><b>Download the AppImage</b></a>
  &nbsp;·&nbsp;
  <a href="#install">Install</a>
  &nbsp;·&nbsp;
  <a href="#distro-support">Distro support</a>
  &nbsp;·&nbsp;
  <a href="#steam-deck--steamos">Steam Deck</a>
  &nbsp;·&nbsp;
  <a href="CHANGELOG.md">Changelog</a>
</p>

Unofficial Linux build of the [Kyber](https://kyber.gg) mod launcher for
Star Wars: Battlefront II (2017). The upstream launcher is Windows only,
so this just packages the existing source from
[ArmchairDevelopers/Kyber](https://github.com/ArmchairDevelopers/Kyber)
and [ArmchairDevelopers/Maxima](https://github.com/ArmchairDevelopers/Maxima)
into an AppImage that runs on Linux.

This is a community fork. Not endorsed by the Kyber team, ArmchairDevelopers,
EA, Lucasfilm, or Disney. If you're on Windows, use the
[official launcher](https://kyber.gg). Bugs in this Linux build go here,
not to upstream Kyber. The BUG REPORT tab in the launcher sends one with
the logs attached, or see [collecting logs](docs/collecting-logs.md).

> [!IMPORTANT]
> The build needs **glibc 2.39 or newer**. Ubuntu 22.04, Debian 12 and
> SteamOS 3.6 cannot run it. See [Install](#install) for the supported
> systems and the Distrobox workaround.

<p align="center">
  <img src="assets/screenshot-home.jpg" alt="Server browser" width="900">
</p>

<p align="center">
  <img src="assets/screenshot-ingame.jpg" alt="Battlefront II running on Linux at 152 FPS through Proton and DXVK, joined to a Kyber server" width="900">
</p>

<details>
<summary>More screenshots</summary>

<p align="center">
  <img src="assets/screenshot-mods.jpg" alt="Mod browser" width="900">
  <img src="assets/screenshot-settings.jpg" alt="Mods, Proton and renderer settings" width="900">
</p>

</details>

## Latest release

v7.0.8-beta10.3 is the current build, and the in-app updater offers it.

- Battlefront II starts again after the game update of 9 December: the
  launcher installs the game executable Kyber needs next to the game
  (216 MB, once) and starts that one. Based on upstream Kyber 2.0.0-beta10.3.
- The What's-new dialog after an update shows a short list of what changed
  instead of the changelog text.
- Bug reports and the log export now carry `wrapper-diag.log` and the game
  start log, and they remove player names and account IDs from the logs.
  The launcher log keeps the newest 3 MB instead of wiping itself.
- A game start no longer waits ten minutes on a stuck `wine-helper`: the PID
  lookup gives up after 20 seconds, says so in the log and the launch goes on.
- Links open in the browser again on KDE and SteamOS: the Nexus login, the
  EA logout, the Discord link and "open the mod page".
- `user.reg`, `system.reg` and the EA Desktop `user.ini` are written
  atomically. A crash during a start does not break the Wine prefix anymore.
- Christmas look for the title bar badge and the app icon.

- A failed PID lookup at game start now puts the Wine error into the
  launcher log instead of an empty message.
- kyber_cli uses the same Maxima as the launcher again.
- New BUG REPORT tab: sends a report with the logs as a GitHub issue, or
  copies it for anyone without a GitHub account.
- The log export takes the game logs from the Wine prefix and removes
  tokens, account IDs and the user name.
- New installs get GE-Proton11-14. The first start with a new Proton build
  says that it takes longer and that the first matches can stutter.
- The Steam copy of BF2 says right away when Steam is not running, instead
  of waiting five minutes for the game.
- The start dialog shows each launch step and the elapsed time instead of
  a bare spinner. Launch errors explain themselves in a dialog.
- New System section under Settings > Logs & Activity to copy into bug
  reports, download progress on the dock icon, and a short "what's new"
  after each update.
- A failed game launch no longer leaves a blank window. A Proton build that
  was deleted or replaced gets a dialog that leads to the Proton setting.
- The Proton build list also finds builds under `~/.steam/root`.
- Starts on SteamOS 3.9 and openSUSE Tumbleweed, which ship nettle 4.0.
  7.0.3 cannot start there to update itself, so download the current build
  by hand once. Arch and CachyOS no longer need the `nettle3` package.
- DOWNLOAD MODS no longer does nothing or stays greyed out when the server
  or a mod lookup fails, it shows the error instead.
- After a failed inject the launcher really stops Battlefront II and the
  Wine processes around it.
- Based on Kyber 2.0.0-beta10.2 with the Party System: parties and server
  queues.
- Joining another server while Battlefront II runs works again, without a
  restart.
- New icon and title bar: Tux in the Kyber hexagon, marked as unofficial.
- Fixes from upstream Kyber for switching servers, parties, collection
  updates, the server list and the download manager.
- Joining no longer gets stuck until a restart when a Kyber proxy stops
  answering.
- The Sync button in the Mods tab finds Nexus updates for mods from the mod
  browser, a server's "Download mods", a party, or an archive dropped onto the
  launcher.
- RAR and 7z mods install, not only ZIP.
- With a free Nexus account the browser opens the "Slow download" page
  directly, one click there sends the download to the launcher.
- The major version follows the Kyber beta, 7 is beta10.

If you are still on 6.4.10 or older, update by hand once: the broken updater
shipped in every build before 6.4.11, so those versions cannot fetch the fix
themselves. After that the in-app updater works.

Older releases are listed in [`CHANGELOG.md`](CHANGELOG.md).

## Heads up

> [!WARNING]
> This is a beta and a one-person port, so expect rough edges. The inject
> works on the common setups now, but voice chat is not fully proven yet,
> Nexus mod downloads can still fail, and some distro or GPU combinations
> do not work at all (a VM without GPU passthrough will not run BF2, for
> example).

It assumes a healthy system underneath. A working Steam-Proton or
Lutris install of BF2, a real GPU with proper Vulkan drivers, and a
normal desktop audio stack. The launcher cannot fix a broken Proton
prefix or missing graphics drivers. A well set up system is the
baseline here, not something the AppImage brings along.

## Dependencies

The AppImage bundles most of its libraries but still needs the system
GTK stack. A missing one of these is the most common reason a fresh
install misbehaves, so pull them in up front.

Debian, Ubuntu, Mint:

```bash
sudo apt install libgtk-3-0 fuse3 librsvg2-2 libnotify4 gstreamer1.0-plugins-base gstreamer1.0-plugins-bad gstreamer1.0-plugins-ugly gstreamer1.0-libav zenity gamemode
```

Arch, CachyOS:

```bash
sudo pacman -S --needed gtk3 fuse3 librsvg libnotify gst-plugins-base gst-plugins-bad gst-plugins-ugly gst-libav zenity gamemode
```

Fedora: the equivalent gtk3, fuse3, librsvg2, libnotify and gstreamer1
plugin packages.

| Package | What it does | Needed |
| --- | --- | --- |
| gtk3, librsvg, libnotify | The launcher window itself | Required, will not start without them |
| fuse3 (or fuse2) | Mounts the AppImage | Recommended. Without it the AppImage unpacks itself on every start, which is slower |
| gstreamer plugins (base) | Launcher sounds, party invites and credits | Optional, silent without them |
| gstreamer plugins (bad, ugly, libav) | Plays the EA login splash video | Optional, silent without them |
| zenity | Warning dialogs when the system cannot run the launcher (old glibc, no Vulkan) | Recommended, preinstalled on most distros |
| gamemode | Keeps the CPU governor on performance | Optional, smoother frames |

webkit2gtk is no longer needed: the in-app webview is unused on Linux, so
it was dropped to fix startup on systems without a system webkit such as
the Steam Deck. libmpv is bundled inside the AppImage, you do not install
it yourself. nettle3 is no longer needed either: on systems that ship only
nettle 4.0 (libnettle.so.9) the AppImage uses the nettle 3 it carries.

## Install

You need BF2 already installed via Steam-Proton (or Lutris). The launcher
doesn't bootstrap Wine itself.

```bash
mkdir -p ~/Applications
mv ~/Downloads/KyberLinuxPort-x86_64.AppImage ~/Applications/
chmod +x ~/Applications/KyberLinuxPort-x86_64.AppImage
~/Applications/KyberLinuxPort-x86_64.AppImage
```

On first start the launcher asks if you want it in your app menu. Say
yes: that also sets up the handler the EA login returns through.

Tested on Ubuntu 26.04 with an Nvidia RTX 3060. Other distros should work
since the AppImage bundles its own runtime, but I haven't verified every
one personally. The build needs glibc 2.39 or newer, so older releases
(Ubuntu 22.04, Debian 12, SteamOS 3.6) cannot run it; use 24.04+, Fedora,
SteamOS 3.7+ or Bazzite. To keep an old host as-is, run the AppImage inside
an Ubuntu 24.04 Distrobox container (glibc 2.39); see
[`docs/running-in-distrobox.md`](docs/running-in-distrobox.md).

On Arch or CachyOS you can install from the AUR instead:

```bash
yay -S kyber-launcher-unofficial-appimage   # or: paru -S kyber-launcher-unofficial-appimage
```

The AUR package is a native binary build (contributed by Yilmaz4), not the
AppImage, and pulls in its own dependencies. The manual pacman step above is
only needed if you run the downloaded AppImage directly. The package keeps the
`-appimage` name for now. It is built from the same release and updated
together with it.

## Distro support

No guarantees. This is what reports and testing actually showed, not a
compatibility promise.

| Distro | Status |
| --- | --- |
| Ubuntu 24.04+ | Runs. Every release is tested on 26.04 |
| Fedora, Nobara | Runs. Community-tested, no open reports |
| Arch, CachyOS | Runs. Since 7.0.4 without the `nettle3` package |
| openSUSE Tumbleweed | Starts in a container test with 7.0.4, no user reports yet |
| Bazzite | Runs without extra packages; one report of AMD instability during play |
| Steam Deck, SteamOS 3.7+ | Launcher runs; the first game start can stall while umu fetches its runtime. SteamOS 3.9 needs 7.0.4 or newer |
| SteamOS 3.6, Ubuntu 22.04, Debian 12 | Does not run, glibc too old. The launcher says so instead of crashing |

A few notes on the entries that changed:

- **Arch, CachyOS, SteamOS 3.9 and openSUSE Tumbleweed** ship nettle 4.0
  (`libnettle.so.9`), the build needs `libnettle.so.8`. Up to 7.0.3 the
  launcher did not start there without the `nettle3` package, which SteamOS
  cannot install. Since 7.0.4 the AppImage brings nettle 3 along and uses it
  only on these systems.
- **Bazzite** no longer needs a FUSE2 layer. The AppImage carries the type-2
  runtime, which speaks FUSE3, falls back to FUSE2 and extracts itself when
  neither is there. The remaining question mark is a report of GPU instability
  on AMD during play. One cause on our side, a process scan that ran forty
  times a second, was fixed in 6.4.12; whether that settles it is unknown.
- **Steam Deck** was measured on SteamOS 3.7.7: glibc 2.41, the launcher starts.
  SteamOS 3.9.5 (glibc 2.43, nettle 4.0) was checked with 7.0.4 against its
  package versions in a container, not yet on a real Deck. A Deck that has
  never run a Proton game has no Steam runtime to reuse, so the first game
  start pulls one down and can take a long time.

**Test rig:** Ubuntu 26.04, Ryzen 7 5800X, RTX 3060, 32 GB DDR4, BF2 through
Steam-Proton with GE-Proton. DX12 does not work on it, DX11 gives 60 to 80 FPS
on Ultra.

> [!TIP]
> If BF2 runs rough, the [FPS Booster](https://www.nexusmods.com/starwarsbattlefront22017/mods/12086)
> mod on Nexus is worth adding to your collection.

## Steam Deck / SteamOS

Use Desktop Mode. The AppImage runs on SteamOS like on any other distro;
the webkit dependency was dropped, so it starts without extra packages.

The catch is the EA login. The launcher opens EA sign-in in your browser,
and on the Deck that is usually a Flatpak browser, which does not hand the
`qrc://` callback back to the launcher, so the automatic login never
completes. To finish login manually:

1. Press "Login with EA" and sign in in the browser that opens.
2. After signing in, the browser tries to open a `qrc://...` link and
   shows an error or blank page. Copy that link (or just the `code=...`
   value from it).
3. Back in the launcher, paste it into the field under "Browser did not
   return to the launcher?" on the login screen and submit.

On a detected Steam Deck that paste field is shown expanded by default.

Alternative: run the launcher inside a Distrobox container that has a
normal (non-Flatpak) browser, where the callback can work automatically.

## Advanced (optional)

### Custom Proton path

The default flow downloads GE-Proton11-14 into
`~/.local/share/maxima/wine/proton/` and runs BF2 from there. That version
is pinned, so a new GE release neither changes what you run nor triggers a
re-download. It is the recommended default for most users. Installs that
already have GE-Proton10-34 from an older version keep it.

Advanced users can override the Proton build used for BF2. Settings ->
Mods / Proton / Wayland -> "Custom Proton Path (Experimental)" opens a dialog
that browses for or scans the standard Steam compatibility-tools folders.
Verified to work in testing: GE-Proton 10.x and 11.x, Proton-EM Latest,
proton-cachyos 11.x.

> [!TIP]
> To get those builds onto your system, [ProtonPlus](https://flathub.org/en/apps/com.vysp3r.ProtonPlus)
> is the easiest route. It downloads GE-Proton, Proton-EM and others into the
> folders the scan already looks at, so they show up in the dialog right after.

Equivalent power-user env var:

```bash
KYBER_PROTON_PATH="$HOME/.steam/steam/compatibilitytools.d/Proton-EM Latest" \
  ~/Applications/KyberLinuxPort-x86_64.AppImage
```

Resolution order is env var first, then a sidecar file at
`~/.local/share/maxima/custom_proton_path` (written by the UI), then the
auto-managed default.

Implementation: when a custom path is active, the launcher transparently
swaps `~/.local/share/maxima/wine/proton` for a symlink to the chosen
build (originals are moved aside to `proton.maxima-backup`). The Wine
prefix itself stays the shared BF2 Steam compat-prefix, so save games and
EA App login survive switching between default and custom. "Reset to
default" in the dialog restores the symlink instantly without re-download.

Switching Proton also clears BF2's vkd3d-proton.cache automatically, so
the first match after a switch will recompile shaders for one or two
minutes and then settle smooth. A manual Clear shader cache button is
in the dialog for cases where the auto-purge cannot find your BF2
install (Custom Game Path setups).

Close BF2 fully before switching Proton. The dialog detects a stale
wineserver from a previous BF2 session and offers a one-click "Kill
wineserver and retry" action, but cleanly exited beats forced-kill.

### Native Wayland

The launcher runs on X11 (XWayland) by default. On a Wayland session you can
switch to the native backend under Settings -> Mods / Proton / Wayland
("Native Wayland"). It applies after a restart. The toggle only appears on a
Wayland session; on X11 there is no Wayland display to use, so it is hidden.

If the native backend glitches or crashes, turn the toggle back off (or remove
`~/.config/kyber-linuxport/backend`) and it falls back to X11. The manual
override still works too:

```bash
GDK_BACKEND=wayland ~/Applications/KyberLinuxPort-x86_64.AppImage
```

## Build

Build on Ubuntu 24.04, a container is fine. The release floor is glibc
2.39, and `tools/build-appimage.sh` refuses a build that needs more. You need
Flutter (master channel, see below), rustup (the Rust toolchains are pinned in
the `rust-toolchain.toml` files), GTK 3 dev packages, protobuf-compiler, a
JDK, patchelf and librsvg dev tooling.

```bash
git clone --recurse-submodules https://github.com/simonlinuxcraft/kyber-linuxport-unofficial.git
cd kyber-linuxport-unofficial/Kyber
(cd CLI && dart pub get && dart build cli)
(cd ThirdParty/Maxima && cargo build --release -p maxima-bootstrap --target x86_64-unknown-linux-gnu)
(cd Launcher && flutter build linux --release)
cd .. && tools/build-appimage.sh
```

Skip the CLI and maxima-bootstrap steps and the AppImage still builds, but it
cannot start BF2.

Output ends up in `tools/KyberLinuxPort-x86_64.AppImage`. First build
takes a few minutes (cargo fetch, Rust compile, Flutter bundle).
Subsequent builds are usually around 30 seconds. AppImage packaging
itself adds about a minute.

The master channel moves fast and engine defaults change with it, so the
tested SDK revision is recorded in `tools/flutter-revision`. The build
script warns when your checkout differs; to match it exactly:

```bash
git -C "$(dirname "$(dirname "$(readlink -f "$(command -v flutter)")")")" checkout "$(cat tools/flutter-revision)"
```

## License

GPLv3, see [`LICENSE`](LICENSE). This is a derivative work of the
upstream Kyber and Maxima codebases, both GPLv3. Linux-port changes are
GPLv3-only.

For binary distributions, the corresponding source is this repo at the
release tag. The AppImage embeds a `source-url.txt` pointing back here.
The bundled `wine-helper.exe` from ACowAdonis has its own source offer
in `Kyber/CLI/cli_payload/README.md`.

See [`NOTICE.md`](NOTICE.md) for the full list of third-party components
shipped in the AppImage.

## Contributing

Small one-person project supported by AI as part of a learning process. If you hit a Linux-specific bug, open an issue
here. Don't report Linux-specific bugs to the upstream Kyber team, they
didn't write this part. If you're not sure whether something is
Linux-specific, file it here anyway and I'll redirect if it turns out to
be upstream.
