# Troubleshooting

Problems that came up more than once in the issues, and what fixed them there.
Update to the latest release first, several of these were fixed in the
launcher.

If nothing here fits, open the SUPPORT tab and send a report, see
[collecting logs](collecting-logs.md).

## The launcher does not start

- "Unsupported system" dialog: the build needs glibc 2.39. Check yours with
  `ldd --version`. On an older system use the
  [Distrobox setup](running-in-distrobox.md).
- No window and no dialog: start the AppImage from a terminal and read the
  last lines. A missing GTK library shows up there, see
  [Dependencies](../README.md#dependencies).

## GAME NOT FOUND before the start

Kyber needs the folder that holds `starwarsbattlefrontii.exe`.

1. With a Steam copy, start the game once without Kyber.
2. If the dialog lists your copy under FOUND ON THIS SYSTEM, pick it.
3. Otherwise press SET GAME FOLDER and choose the folder yourself.

A library on an external drive has to be mounted at the same path as before.
One report came down to a dead symlink left over from a drive that was
unplugged.

## "Steam is not running"

The Steam copy of Battlefront II needs the Steam client open and logged in.
Start Steam, then try again. Copies from the EA App or Lutris do not need it.

## The game starts, then closes again

The dialog says GAME NOT FOUND (7.0.13 and newer) or "Failed to find PID of
the game process" (older releases).

- Update first. Since the Battlefront II update of December 9, 2026 Kyber needs
  a different game executable, which 7.0.8 and newer download once (about
  220 MB). Older releases fail with this error or with "The title is installed
  in a language that you are not entitled to play".
- Close Battlefront II fully and press Try again. 7.0.13 and newer also search
  for the game for up to 20 seconds.
- Turn off your VPN for a test. In one report on Arch the start only worked
  with the VPN and IPv6 both off. The cause is not known, so treat it as a test
  and not as a fix. IPv6 can be turned off until the next reboot:

  ```bash
  sudo sysctl -w net.ipv6.conf.all.disable_ipv6=1 net.ipv6.conf.default.disable_ipv6=1
  ```

- On NixOS or another unusual setup, wine-helper may miss 32-bit libraries.
  The launcher log then has a line with `/lib/ld-linux.so.2: could not open`.

If it still fails, attach `pid-diag.log` to your report. SAVE ZIP includes it.

## "Offer is not owned"

EA refuses the download of the game executable for the account you are logged
in with. Check that it is the account that owns the game, for a Steam copy the
one linked to Steam. One report is still open although both accounts match.

## EA login does not return to the launcher

Common with Flatpak browsers and on the Steam Deck.

1. Press "Login with EA" and sign in in the browser.
2. Copy the address of the page you end up on. It starts with `qrc://` and
   contains `code=`.
3. Paste it into the field "Browser didn't return to the launcher?" on the
   login screen.

Do not restart the launcher in between. It waits 15 minutes for the sign-in.

## Nexus Mods login opens Discover (SteamOS, KDE)

Fixed in 7.0.8. If it still happens, check the version in the settings. In one
report an older copy of the launcher was still the one being started.

## Mod downloads open the browser

Nexus Mods requires that for accounts without Premium. Click "Slow download"
on the page that opens, the launcher takes over from there.

## Kicked a few seconds after joining

Seen on a campus network whose web proxy broke the connection to the Kyber
proxy. The same PC could connect through a VPN. Try a VPN or a phone hotspot
to find out whether your network is the cause.
