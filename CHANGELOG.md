# Changelog

All notable changes to the Kyber Linux Port are recorded in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Versioning tracks upstream Kyber, with port-specific patches noted separately.

## [7.0.13-beta10.3] - 2027-01-01 - Design and Join Fixes

### Fixed

- While a server waited for its mods to download, the launcher checked the mods
  of the server selected in the list instead. With another server selected it
  joined the waiting one without its mods and failed with "Bad state: No
  element" (#51). It checks the waiting server now. Joining another server ends
  the wait.

- The search for the running game process is repeated every second for up to 20
  seconds. Before, one search without a result ended the start (#29, #49). An
  error of the search helper itself still ends it at once.

### Changed

- When the game process is not found, a dialog says so and offers TRY AGAIN. It
  showed the "inject failed" dialog before.

- The interface font is Roboto Condensed instead of Barlow Condensed. The title
  bar badge uses it for all three texts.

- The window has rounded corners and a softer shadow. Maximized, tiled, in full
  screen and under gamescope it stays square.

- The subtitle on the COLLECTIONS page shrinks to fit on one line.

## [7.0.12-beta10.3] - 2026-12-31 - Security Hardening

### Security

- Connecting Nexus Mods wrote the API key and the connection token to
  `log.txt`, also with debug logs off, and SAVE ZIP kept them (#50). The
  answer is not logged now, with debug logs on either. Both values are removed
  from an existing `log.txt` at start. Log zips and copies made with 7.0.11 or
  older can still contain them.

- Login tokens, license and session keys and the `key`, `code` and `token`
  parameters of links are replaced before a line is written to `log.txt`.
  Until now this happened only on export.

- Log lines and errors sent to Sentry go without these tokens and without the
  home folder path. The EA name and id are still sent, as in upstream Kyber.
  Sentry starts after the settings are loaded and does not start when it is
  opted out.

- The local server the game module talks to listens on 127.0.0.1 only, in the
  launcher and in `kyber_cli`. It listened on all network interfaces before.

- Links in mod descriptions and pages embedded there, in Nexus profiles and in
  player reports open only with http or https. A collection import skips
  direct download links without https.

- A `kl://` link that joins a server or starts the game shows a dialog with the
  server or collection name first. The game starts after a click on START.

- Deleting a collection skips entries that point outside the mods folder.

- The cache folder in the temp directory is set to mode 700. The start request
  for `kyber_cli` is written to a private temp folder, and the download of the
  older game executable is unpacked in the Maxima folder instead of `/tmp`.

- Maxima sets `auth.toml` to mode 600 when it writes the file and leaves the
  refresh token out of the error text.

- Ten root certificates of TrustCor, E-Tugra and emSign are removed from the
  bundled list. The system certificates are used as before.

- An `APPIMAGE` variable inherited from another program is ignored, so self
  install and update do not touch a foreign AppImage.

### Changed

- Debug lines are only logged with Launcher Debug Mode on. The switch takes
  effect without a restart.

- The app icon and the title bar badge are the regular ones again.

- The plugin libraries carry no build path in their RUNPATH, and the tar.gz is
  packed without the name of the build account.

- `pubspec.lock` and the launcher's `Cargo.lock` are tracked.

## [7.0.11-beta10.3] - 2026-12-27 - Support and Updates

### Added

- The BUG REPORT tab is now called SUPPORT and has a second page, DIAGNOSE
  (EXPERIMENTAL). RUN CHECKS reads the Proton build, the Wine prefix, the Steam
  client, the umu runtime, the game folder, the free disk space, what
  `localhost` resolves to and the logs of the last game start. Each line ends
  as OK, WARNING, PROBLEM or SKIPPED. Nothing is changed and nothing is sent.
  COPY RESULT copies the list. The page does not show every problem.

- The check results go into the bug report when "Diagnose" is ticked. The
  system table of the report also lists the graphics cards, the Force DX11
  setting and whether the umu runtime is installed. A "Disconnected from
  server" line with its reason from the game log counts as a problem line.

- The launch error dialog has an "Open diagnostics" button that opens the
  SUPPORT tab.

- A call to the Kyber API that the server answers with an error is written to
  the launcher log with the method name and the status.

### Changed

- A new launcher version is offered as a card in the bottom right corner with
  a short sound, in place of the dialog that blocked the start. The start does
  not wait for the update check. Card and sound stay off while the game runs.
  The download shows its progress in the card and ends after 60 seconds
  without data. RESTART NOW replaces the AppImage and restarts the launcher.

- The module update dialog and the start dialog do not close on a click next
  to them. In the start dialog Esc is locked during the module update, the
  download of the game executable and the start steps. After the DLL handshake
  the title reads "Game is loading..." and Esc closes the dialog, the game
  keeps running.

- A game start is refused while the previous one is still running. The lock
  covers the normal start and the start through `kyber_cli`.

- The launcher hands the module folder, the game folders and a mod folder
  given as an absolute path to the game container
  (`PRESSURE_VESSEL_FILESYSTEMS_RW`), also for the start through `kyber_cli`.

- The launcher data folder and the Maxima folder are set to mode 700 at start.

- Reports and exported logs replace the Linux user name in paths (taken from
  `HOME` and `USER`), the hardware hash and player names with their ids. The
  replacement runs in the background.

- The GitHub sign-in of the SUPPORT tab sends the client id in the request
  body.

- Downloads started on the Nexus website: when the download link carries no
  file name, the name comes from the response of the Nexus server.

- A zip that is empty, cannot be read or unpacks only in part counts as
  failed. The temporary folder is removed, the archive stays and the message
  names the file. Downloading the same file again replaces the earlier one.

- The request for the file name and size of a download has a timeout (10 s to
  connect, 30 s for the answer).

- Maxima checks the GE-Proton download against a pinned SHA-256 before
  unpacking. On a mismatch the file is deleted and the start ends with a
  message. Runtime downloads without https are refused, and so are archive
  entries that point outside the target folder.

- Module sources match upstream Kyber 2.0.0-beta10.4. The module itself comes
  from the Kyber servers, the launcher does not ship it.

### Fixed

- The launcher aborted at start when no sound server was reachable
  (`al::backend_exception` from the bundled OpenAL behind GStreamer). The
  OpenAL sink is ranked out now.

- The line "umu runtime" in the report said "downloads on first launch" with
  Proton builds that use the newer Steam runtime, although the runtime was
  installed.

- A failed write of the last seen version at start is caught and logged.

## [7.0.10-beta10.3] - 2026-12-13 - Setup and Reports

### Fixed

- Pressing SKIP in the first setup before the EA login closed the whole
  launcher (`Option::unwrap()` on `None` in `maxima.rs`). The friends list and
  the presence stream asked Maxima before it was started. Both wait for Maxima
  now. After SKIP the friends list stays empty until the next start.

- Exporting a mod collection, a Frosty collection or a map rotation passed the
  save location from file_picker 12 as a URI path instead of a file path.
  Upstream fix #98.

### Changed

- A download of the Kyber game executable that ends early reports that the
  download did not complete and restarts on the next start, instead of a CRC
  mismatch.

- The BUG REPORT tab asks to save and attach the zip from SAVE ZIP every time,
  also when the report goes to GitHub. The report footer and the success
  message say the same.

- `tools/flutter-revision` points to Flutter 3.50.2, the version the releases
  are built with.

### Added

- When the lookup of the game process fails or times out, Maxima writes
  `pid-diag.log` next to the Wine prefix: kernel, NTSync device, prefix, the
  wineserver folders in `/tmp/.wine-<uid>` and the Wine, Proton runtime and
  game processes with their namespaces. No command lines or tokens. The file is
  part of SAVE ZIP and shows up as "PID lookup diag" in the BUG REPORT tab.

## [7.0.9-beta10.3] - 2026-12-12 - Custom Game Paths

### Fixed

- Battlefront II installed without Steam (Lutris, the EA App or a copy you made
  yourself) did not start on 7.0.8: the launcher said it could not find the game
  and asked for the game path again, however often you set it. The install check
  reads a registry entry that only a Steam installation has, and 7.0.8 moved that
  check in front of the game path. Every step of the start uses the path you set
  now. Regression from 7.0.8.

- The game executable Kyber needs (about 220 MB) was not kept up to date on
  such a copy, so the launch would have failed at the game update of 9 December
  instead. It is fetched next to your copy now.

- A dialog that closed within its opening animation crashed with a null check
  error and lost its own message.

- The custom game path dialog accepted any text and only failed later at launch.
  It rejects a path that is missing or is not `starwarsbattlefrontii.exe` now.

- "Use CLI Launch" in the inject failure dialog started the current game
  executable instead of the one Kyber needs since the game update of 9 December.
  It starts the Kyber executable now.

- When the launcher could not find the game process, the inject failure dialog
  said the game had been stopped, but it kept running without Kyber. "Use CLI
  Launch" then started a second game in the same Wine prefix. The game is
  stopped before the dialog opens now.

- A custom game path whose folder is gone (unmounted drive) failed only after
  the download of about 220 MB. The start stops before the download with a
  message now.

- The remaining links in the launcher (GitHub sign-in and the sent report in the
  BUG REPORT tab, EA logout, mod descriptions, Nexus profile, credits and setup
  links, folder buttons) still opened through the AppImage environment, which
  starts Discover instead of the browser on SteamOS and KDE. All of them use the
  clean environment from 7.0.8 now.

- A GStreamer without the plugin for WAV files threw uncaught errors on every
  start (party invite sound, credits music). The sounds stay off and one warning
  goes to the log instead.

### Changed

- The error list in a bug report no longer fills up with harmless messages from
  the graphics and Proton runtime, and lines with ERROR, SEVERE or panic come
  before warnings.

- The footer of a report states that the zip from SAVE ZIP holds the full logs,
  and the success message points at it.

- `wrapper-diag.log` keeps its newest 400 lines instead of being emptied once it
  passes 64 KB, so the minutes before a failed start survive.

- The game log starts with the date and the launch ID of the attempt, so a log
  can be matched to the right start.

### Added

- The GAME NOT FOUND dialog searches your home, the Wine prefixes and the Steam
  library folders for Battlefront II and offers what it finds. This includes an
  EA App that was added to Steam as a non-Steam game.

- README section for installs that did not come from Steam, with the path
  through Settings -> Mods / Proton / Wayland -> "Custom Game Path". Kyber logs
  in to EA itself, Lutris and the EA App do not have to run.

## [7.0.8-beta10.3] - 2026-12-10 - Game Update Support

### Fixed

- Battlefront II did not start after the game update of 9 December 2026: the
  Origin language dialog appeared and the launch ended before Kyber connected.
  The launcher now installs the game executable Kyber needs next to the game
  (216 MB, once) and starts that one. Upstream fix (Kyber 2.0.0-beta10.3).

- The PID lookup at game start waited for up to ten minutes on `wine-helper`,
  while the game stops waiting for the Kyber handshake after about 30 seconds.
  The lookup now gives up after 20 seconds, says so in the launcher log and the
  launch continues without a PID. The long bound stays for the first start
  with a new Proton build, which has to download its runtime.
  Override with `KYBER_WINE_PID_TIMEOUT_SECS`.

- Player names and EA account IDs reached the bug report. The redaction now
  also covers the name of the logged-in user, the names and IDs of friends,
  persona IDs and avatar IDs, in the launcher log as well as in the game
  logs. Words that are also ordinary log words (Kyber, error, server) stay
  readable.

- A report or log export stopped halfway when a single log file could not be
  read and left a broken zip behind. The zip is removed and the error is
  shown instead.

- Links from the launcher opened the software store instead of the browser
  on KDE and SteamOS, because xdg-open inherited the AppImage environment.
  They all start in a clean environment now: the Nexus login, the EA logout,
  the Discord link and "open the mod page".

- EA logout now looks for auth.toml under `XDG_DATA_HOME` and no longer
  fails silently when the file cannot be deleted.

- The log export looked for Windows crash dumps on Linux, where they do not
  exist. It no longer does.

### Changed

- `wrapper-diag.log` and `last-game-launch.log` are part of the bug
  report and the log export now, each as its own block, so a failed game
  start can be read without asking for extra files.

- The launcher log no longer deletes itself once it reaches 5 MB. It keeps
  the newest 3 MB, so the start of a problem is still in the log.

- `user.reg`, `system.reg` and the EA Desktop `user.ini` are written
  atomically. A crash or a full disk during a write no longer leaves a
  truncated file that breaks the Wine prefix.

- The Maxima login timer is cleared on every error path, so a failed login
  does not keep a second timer running.

- Clearing the web cookies does not throw on systems without the in-app
  web view anymore.

- The title bar badge and the app icon have a Christmas look: Santa Tux,
  lights and MERRY CHRISTMAS. The AppImage build picks the logo through
  `ICON_VARIANT` (`christmas`, the default, or `default` for the plain icon).

- The What's-new dialog after an update shows a short curated list - icon,
  headline and one or two sentences per entry - instead of the changelog
  section. Versions without entries still fall back to the changelog.

## [7.0.7-beta10] - 2026-12-03 - Launch Error Logging

### Fixed

- When the launcher could not find the game's PID, the log only said
  "failed to run wine command" with an empty message. It now shows the end
  of the Wine error output, so a failed start can be traced from the log.

- kyber_cli was built against an older Maxima than the launcher, without
  the GE-Proton11-14 pin, the lutris.net timeout and the check for a
  removed Proton build from 7.0.6. Both use the same Maxima now.

### Changed

- `wrapper-diag.log` records the exit code and error output of the PID
  lookup and of the locale registry writes before the game starts.

- A `MAXIMA_WINE_COMMAND` from the environment is still replaced by the
  bundled wrapper, but the launch log now says so.

## [7.0.6-beta10] - 2026-12-02 - In-App Bug Reports

### Added

- A BUG REPORT tab. Pick the area, describe the problem and choose which
  logs go along: the launcher log, the game start log and the newest Kyber
  game log, plus the System section from the settings. SEND REPORT opens an
  issue on this repository. The first time it shows a short code to enter
  at github.com/login/device on a phone or any browser, so it also works
  in Game Mode on the Steam Deck. The issue holds the description, a system
  table, the last errors and warnings of each log and the end of each log.

- COPY REPORT puts the same text on the clipboard, for anyone without a
  GitHub account. SAVE ZIP exports the full logs as before.

- A hint in the bug report when the launcher or module debug logs are off,
  with a button that turns them on.

- The first start with a new Proton build shows a notice in the launch
  dialog: Proton sets up the game files first, so that start takes longer,
  and the first matches can stutter while the shaders are built.

### Changed

- New installs download GE-Proton11-14 instead of GE-Proton10-34. An
  existing GE-Proton10-34 is kept, no forced download.

### Fixed

- The Steam copy of Battlefront II waited five minutes for the game to
  connect when Steam was not running. The launcher now says right away that
  Steam has to be open. EA app and other non-Steam copies are not affected.

- A launch could hang without end when lutris.net did not answer. The
  runtime check now gives up after 10 seconds and starts with the
  installed runtimes.

- A Proton build deleted while the launcher was running made every launch
  fail with "custom proton path invalid" until a restart. It is detected
  again now.

- A failed module update left the update dialog stuck on installing. It
  shows the error and can be retried.

- Downloading a server's missing mods stopped when one of them did not
  match the server list exactly. That mod is skipped now.

- The log export only looked for game logs and crash dumps under the
  Windows APPDATA path, so on Linux the zip held just the launcher log. It
  now takes them from the Wine prefix.

- Logs in the zip and in a bug report no longer carry sign-in tokens, the
  Kyber join token, the game license, EA account IDs, mail addresses or
  the user name in paths. The launcher log had the EA access token in
  plain text.

## [7.0.5-beta10] - 2026-11-14 - Launch Steps and Fixes

### Added

- The start dialog shows what the launch is doing instead of a bare
  spinner: installing the umu and EAC runtimes, preparing the Wine prefix
  on the first launch, writing the registry (n/13), requesting the game
  license, waiting for the game and for the Kyber handshake. A clock shows
  the elapsed time, and the hint no longer promises "a few seconds" during
  a first launch that takes a minute or two.

- Errors when starting the game open a dialog with a plain explanation, a
  button that copies the full error and, for Proton problems, a button to
  the Proton setting. They used to be a toast that was gone after a few
  seconds.

- After an update the launcher shows once what changed, taken from this
  changelog.

- Settings > Logs & Activity has a System section: launcher version and
  package type, distribution, desktop session, Proton build, kind of Wine
  prefix, umu runtime and GameMode, with a button that copies all of it
  for a bug report.

- The Proton build dialog shows which build the next launch uses.

- Mod and Proton downloads show their progress on the dock icon in
  dash-to-dock, dash-to-panel and KDE Plasma.

- The menu entry has an "Open Logs Folder" action on right-click.

- AppStream metadata, so software centers and AppImage managers such as
  Gear Lever show a description and links.

### Fixed

- The launcher stopped before its first window when xdg-user-dirs was
  missing, as on some minimal window-manager setups, because it could not
  find the documents folder. The AppImage and the tar.gz bring a stand-in
  for xdg-user-dir that is only used when the system has none; the AUR and
  bin packages depend on xdg-user-dirs.

- On the Steam Deck and other screens narrower than 1400 pixels the window
  reached past the screen edge. Its size and minimum size now stay within
  the primary display.

- Another Wine program running next to Kyber, such as a Steam game or
  Lutris, no longer forces the slow registry check before every launch.
  Only a Wine server for Kyber's own prefix counts now. On a fresh prefix
  the registry is written in one step, which cuts that part of the first
  launch from about 40 seconds to about 6.

- When a game launch failed with an error the launcher had no special
  message for, the whole window went blank except for the background, with
  no navigation and no window buttons, until a restart. The launch dialog
  closed twice and the second close took the page with it. It now closes
  once and the error shows as a message.

- A Proton build that was picked in the settings and later deleted or
  replaced gets its own dialog now. It shows the missing path and opens the
  Proton build setting. The old message said "no wine64 found", which was
  wrong for most of these cases.

- When EA rejected the saved sign-in and there was no saved session left to
  throw away, the launcher kept trying to log in again. It shows the error
  instead.

- The Proton build list in the settings also finds builds under
  `~/.steam/root/compatibilitytools.d`, like the automatic detection already
  did.

- With `XDG_DATA_HOME` set, the game did not start: the umu wrapper looked
  for `umu-run` and the Proton build under `~/.local/share/maxima`, while
  maxima keeps them under `XDG_DATA_HOME`, so the registry setup failed with
  "8 critical entries failed". The registry, EA ini and voice chat patches
  also went to the wrong prefix. All of them use the same folder now.
  Without `XDG_DATA_HOME` nothing changes.

- Applying a new Proton build no longer freezes the window for up to three
  seconds while the old Wine server stops.

- The source link for the CLI payload in the AppImage's `source-url.txt`
  pointed to a page that does not exist.

### Changed

- Dialogs are as tall as their content instead of always taking the full
  height.

- The question whether to add Kyber to the applications menu, the Steam
  Deck note about the EA login and the note about optional Arch packages
  are launcher dialogs now. The AppImage no longer needs zenity or kdialog
  for them, and the Arch note has a button that copies the pacman command. The question comes before the first EA login, because the menu
  entry also brings the handler the login returns through.

- The Kyber fork carries the upstream 2.0.0-beta10.2 release, which only
  touches the game module and the Windows build. The game module still comes
  from Kyber's download, so the launcher behaves the same.

- Removed code that never ran on Linux: the tarball self-update from the
  Kyber server (the AppImage updates through GitHub, the AUR package through
  pacman), the old EA login helpers from the kyber-bf2 tarball, and the
  manual install and uninstall scripts in `tools/`. The self-install on
  first start and the AppImage updater are unchanged.

## [7.0.4-beta10] - 2026-10-25 - SteamOS 3.9 and Downloads

### Fixed

- The launcher starts again on SteamOS 3.9 and openSUSE Tumbleweed, and on
  Fedora 45 once it is out. These systems moved to nettle 4.0, which only
  ships `libnettle.so.9`, so 7.0.3 stopped right away with "libnettle.so.8:
  cannot open shared object file". The AppImage now carries nettle 3 in a
  folder of its own and uses it only when the system has nettle 4 and no
  nettle 3. Systems with nettle 3 keep using their own copy. 7.0.3 cannot
  start on these systems to update itself, so download 7.0.4 by hand once.

- Arch and CachyOS no longer need the `nettle3` package for the AppImage,
  the tar.gz or the release PKGBUILD, and the startup dialog that asked for
  it is gone.

- DOWNLOAD MODS sometimes did nothing at all. When the Kyber backend no
  longer knew the selected server, the check before the download failed
  without a message. It now says "Server not found! Refresh the server
  list.".

- When looking up a mod download failed, the DOWNLOAD MODS button stayed
  greyed out until a restart, and a running download stayed paused. The
  button comes back with an error message now, and a mod whose Nexus page
  cannot be read no longer stops the other downloads.

- After a failed Kyber inject, Battlefront II kept running in the background
  although the dialog said it had been stopped. The launcher now stops the
  game's whole Wine prefix, including the Wine helper processes that stayed
  behind with ntsync and kept running until a reboot.

- A mod update that could not be installed now shows its error. The message
  used to get lost in the background download process.

- The crash reporter's helper no longer looks for libraries in the folder
  the launcher was started from.

### Changed

- The Kyber fork carries the upstream 2.0.0-beta10.2 module sources. The
  game module itself still comes from Kyber's download, so nothing changes
  in the launcher.

## [7.0.3-beta10] - 2026-10-15 - Server Switching and Beta10.1

### Changed

- Joining another server while Battlefront II runs works again, without a
  restart. Kyber's game module used to keep the join token from the game
  start and ignore a new one, so every later join ended in "KYBER failed to
  authenticate". Since 0.1.0-beta.6.4.14 the launcher therefore asked for a
  restart instead. Kyber fixed the module in beta10.1, and the launcher now
  hands the join to the running game like the Windows launcher does. The
  fixed module is downloaded on the next Play.

- When your party moves to a server and your game runs with different mods,
  the launcher still asks you to close Battlefront II and join again from the
  party window. It does not stop the game itself.

- The Kyber fork is updated to upstream 2.0.0-beta10.1 (#90). The upstream
  client version in Settings reads 2.0.0-beta10.1.

### Added

- Two experimental toggles from upstream under Settings, Ingame Settings:
  "Disable Force DX11" and "Disable Force No HDR". They are off by default
  and untested on Linux.

### Fixed

- The Credits List page in Settings stayed on its loading spinner while
  battlefront.plus is unreachable, which is the case right now. It now shows
  the credits without the Battlefront Plus contributor list.

These fixes come from Kyber 2.0.0-beta10.1:

- Mod archives with an upper-case extension such as `.ZIP` are extracted.

- The download manager keeps showing the extraction progress, and the
  progress bar no longer runs past its end.

- When the server list fails to load, its error message shows instead of an
  empty area.

Fixes in Kyber's game module from the same release, among them ModLoader
fixes for asset hash collisions and shader priority and joining servers with
a password, arrive with the module download and need no launcher update.

## [7.0.2-beta10] - 2026-10-12 - Stability and New Logo

### Changed

- The Linux port has its own icon: Tux in the Kyber hexagon. The menu entry,
  the dock and the AppImage use it, so the port is no longer mixed up with
  the Windows launcher. The icon in the menu changes on the first start of
  this version.

- The title bar reads KYBER, LINUX PORT and UNOFFICIAL instead of OPEN BETA,
  with Tux in place of the K mark.

- The launcher log notes when a server is full and the join goes into the
  queue, and when a reserved queue spot starts the join. Before, a join
  waiting in the queue looked the same in the log as one that never started.

### Fixed

These fixes come from Kyber's `fix/launcher-stability` branch by Liam and are
taken over before they reach a Kyber release.

- Switching the in-game view or the server moderation view to another server
  while the previous one was still connecting could leave the old connection
  running. It then kept writing into the new view or cleared it when it
  closed. Each load now ignores everything from an older one. A second load
  of the same server while the first is running is still skipped.

- Party events sent while the session connection was closed raised an error.
  They are now skipped.

- Updating a mod collection reused an installed mod when its file name and
  version matched. It now also checks that the file has the same size as in
  the archive and, while updating, the same CRC32. A damaged or changed file
  is downloaded again instead of kept. Large collections take a little longer
  to compare.

- Servers in a region the launcher has no icon or proxy for no longer cause
  errors in the server list and the server details.

- Pausing or resuming a download no longer fails on tasks that cannot be
  paused.

- Smaller errors when writing the log file, on the Stats page without an EA
  login, when creating a collection from selected mods, and when reading the
  screenshots of a collection, which left the file open.

## [7.0.1-beta10] - 2026-10-11 - Join and Mod Fixes

### Fixed

- Joining could stop working until the launcher was restarted. When a Kyber
  proxy accepted the ping connection but never answered, the proxy check
  waited on it forever, and every join waits for that check. Such a proxy now
  counts as failed like any other. The ping code is new in Kyber beta10
  ([ArmchairDevelopers/Kyber#85](https://github.com/ArmchairDevelopers/Kyber/pull/85)).

- A join no longer waits on the public IP lookup. The launcher asks
  checkip.amazonaws.com for your address to recognise a server hosted on your
  own machine. That request had no time limit, and if it failed the join was
  cancelled. It now gives up after five seconds and joins by the server
  address.

- The Sync button in the Mods tab also finds updates for mods that came in
  through "Download mods" on a server, through a party, or as an archive
  dropped onto the launcher. Those carry no Nexus file id, so they were still
  unpacked loose into the mods folder. They now go into a folder named after
  the Nexus archive, which holds the mod id and upload time the check needs.
  Mods installed that way before this release have to be installed once more.

- A party leader hosting the party's server could be asked to close
  Battlefront II. The Linux check for a running game came before the check
  for the leader's own server.

- Deleting a mod that was unpacked by hand removes its whole folder. Such
  mods often sit one folder deeper, and only the inner folder was removed,
  which left an empty one behind in the mods folder.

### Changed

- The launcher log notes when the server browser starts a join after the
  missing mods finished downloading.

## [7.0.0-beta10] - 2026-10-10 - Party System

### Added

- Kyber beta10 with parties and server queues. A party follows its leader
  onto a server, and a full server can put you in a queue. See the upstream
  change in
  [ArmchairDevelopers/Kyber#81](https://github.com/ArmchairDevelopers/Kyber/pull/81).

- Mod collections such as Battlefront Plus update incrementally: when a new
  version comes out, only the mods that changed are downloaded. This comes
  with Kyber beta10, and Kyber can switch it off on its side, then
  collections download in full.

- Mods packed as RAR (including RAR5) or 7z install on Linux. Until now only
  ZIP worked, RAR and 7z went through Windows-only tools and the download
  ended without a message. They are unpacked with libarchive, which the
  AppImage already carries for its video playback; the AUR package uses the
  one from the system. An archive that tries to write outside the mods folder
  is refused.
  ([#24](https://github.com/simonlinuxcraft/kyber-linuxport-unofficial/issues/24))

### Fixed

- The Sync button in the Mods tab finds updates for mods the launcher
  downloaded from Nexus. Downloads were unpacked loose into the mods folder,
  and the check only reads Nexus ids from folder names, so it never found an
  update for them. Nexus downloads now land in `nexus-<modId>-<fileId>`
  folders, and an update replaces the old files instead of leaving both
  versions installed. With a free account the folder follows the file you
  picked in the browser. Mods installed before this release have to be
  removed and downloaded again before the check sees them.

- Opening the credits closed the launcher on systems without
  gst-plugins-base. The audio library ends the whole process when GStreamer
  cannot play sound. The launcher now checks for GStreamer's playbin first and
  stays silent without it. The new party invite sound is covered the same
  way.

- Nexus downloads whose link carries no file name get the name from the
  download server. Nexus hands out such links for some files, and the file
  was saved without an extension and never unpacked. This comes from upstream
  ([ArmchairDevelopers/Kyber#83](https://github.com/ArmchairDevelopers/Kyber/pull/83))
  and now also covers the Linux download path.

- The browser's "Open with" dialog lists the Kyber NXM Handler once, with the
  Kyber icon. The AppImage self-install wrote a second handler next to the one
  the launcher writes, and both had a generic icon. The self-install and
  install-appimage.sh no longer write their own and remove the old one. The
  launcher removes it as well, which covers users who moved from the AppImage
  to the AUR package.

### Changed

- With a free Nexus account the launcher opens the "Slow download" page of
  the file in the browser. One click there hands the download to the
  launcher. Before, it opened the file list, where you had to pick "Mod
  manager download" first, and "Manual download" put the file into the
  browser's downloads where the launcher never saw it. Nexus requires free
  accounts to start each download on its website, so the browser step stays.

- New version numbers. The major version now follows the Kyber beta, so 7 is
  beta10 and the next Kyber beta will be 8. 7.0.0-beta10 counts as newer than
  0.1.0-beta.6.4.15, so the in-app updater offers it as usual.

- The AUR package follows the new numbers (pkgver 7.0.0_beta10, release asset
  7.0.0_beta10.tar.xz) and keeps its name kyber-launcher-unofficial-appimage.
  It now depends on gst-plugins-base and libarchive. The PKGBUILD on the
  release page depends on gst-plugins-base as well.

- Picking a server instance works the upstream way now. The info box pages
  through the instances with arrows and Join uses the one shown. The clickable
  instance rows from the Linux port are gone, and so is the instance selector
  in the join dialog, which upstream removed.

- The Kyber fork is merged with upstream ver/beta10 at 182ca6e (#81 to #86),
  the state Kyber released as 2.0.0-beta10. Build changes that came with it:
  the webview stub follows desktop_webview_window 0.3.0, which
  flutter_web_auth_2 6 needs, and still links no webkit. The CLI resolves its
  Dart packages on its own again, as upstream does.

### Known issues

- Joining a server while Battlefront II is already running still asks you to
  restart the game. The game module ignores a join token sent after startup,
  and beta10 does not change that. When your party moves to a server while
  the game runs, the launcher asks you to close it and join again from the
  party window. It does not stop the game itself.

- Parties and queues have only been tested with one player on Linux so far.

## [0.1.0-beta.6.4.15] - 2026-10-05 - NXM and Login

### Fixed

- Mod Manager downloads from Nexus start while the launcher is running. The
  link handler hands the link over by renaming a temp file onto the response
  file, and the launcher's watcher only looked for create and modify events on
  that file, so it missed the rename. The link waited until the next launcher
  start.

- kl:// links open the launcher on Linux. The plugin that registers them has no
  Linux part, so the redirect after linking Discord and links from the Kyber
  website ended in "no application" in the browser. The account link itself was
  already stored by the server; only the return to the launcher was missing.
  The launcher's own link handler now covers kl:// next to nxm://.

- Distro packages keep their own nxm:// and kl:// handlers. The launcher wrote
  its handler on every start and made it the default again. It now leaves the
  handlers alone when KYBER_NO_AUTO_INSTALL is set, which the linuxport-bin
  package and the distrobox setup do. AppImage, tarball and the AUR package
  are unchanged. MAXIMA_PACKAGED cannot be used for this, the AppImage sets it
  for its own qrc:// handler.

- The EA sign-in waits 15 minutes for the browser to return instead of 5,
  enough for a 2FA mail that arrives late. If it still runs out, the message
  now says to click Try again and, if the browser does not come back, to paste
  the qrc:// link into the field on the login screen.

- uninstall-appimage.sh also removes the handler the launcher writes for
  nxm:// and kl://, so those links no longer point at a launcher that is gone.

### Changed

- The field "Browser didn't return to the launcher?" opens right away and
  expanded once you click Login with EA or Try again. It used to appear
  collapsed after six seconds. The silent token check at startup still waits,
  so the field does not flash on every start.

- The handlers installed by linuxport-bin and the distrobox setup cover kl://
  as well as nxm://.

- The Kyber fork is merged with upstream ver/beta10 (September 2026). Nothing
  changes for the Linux launcher: the upstream launcher fixes it contains
  already shipped with 6.4.5, the rest is server, game module and Windows
  build code.

## [0.1.0-beta.6.4.14] - 2026-09-17 - Joins and Mod Updates

### Fixed

- Joining a server from the launcher while Battlefront II is already running
  no longer ends in "KYBER failed to authenticate your connection". The game
  reads the join token once at startup and ignores one sent later, and the
  server accepts each token only once. The launcher now asks you to restart
  the game and leaves the token the game holds alone.

- A slow first launch keeps a valid join token. Tokens expire 15 minutes after
  Join, and the module update, a Proton download and the cold start all count
  against that. A token older than 8 minutes is replaced right before the game
  reads it. If the replacement fails, the launch stops and the game is closed,
  since the server may already have dropped the old token.

- The mod update check finds mods downloaded in the current Nexus folder
  format. Those were skipped, so the check kept reporting no updates.

- Presence replies carry your own EA account id instead of a fixed one that
  upstream Maxima has had since its first commit. Nothing changes in game.

- Battlefront II no longer inherits the launcher's frame cap. The AppImage sets
  __GL_MaxFramesAllowed=1 so its own window stays responsive, and the NVIDIA
  driver applied that to the game as well, which cost frames in play. The
  variable is dropped before the game starts.

- The fallback launch offered by the recovery dialog works again. Since the Dart
  update the command line helper shipped without the library that holds its
  code, so it started a bare runtime and exited, at the exact moment the normal
  launch path had already failed. It also carried 55 MB of unused symbols,
  which every download paid for.

### Changed

- With Nexus Premium, updating a mod replaces the installed version instead of
  adding a second copy next to it. The new files are moved in first, the old
  folder is removed only after that worked.

- Mods with an update are highlighted in the list, and the update button shows
  how many there are.

- The native Wayland toggle is no longer marked experimental.

## [0.1.0-beta.6.4.13] - 2026-08-15 - Launch Recovery

### Fixed

- Starting a game works again on Debian and Ubuntu systems. 6.4.12 gave the
  game its own hostname on every launch where the machine name resolves to
  something other than 127.0.0.1, which is the 127.0.1.1 line those installers
  write by default. On Ubuntu 26.04 the game then started, never connected back
  to the launcher and never exited, so "Starting Game..." stayed on screen
  until the launcher was killed. Two user logs show seven such launches and not
  one of them reaching the game. Only a hosted server needs that hostname, so
  only hosting asks for it now; joining a server does not.

- A launch that never reports back gives up after five minutes and says so,
  instead of leaving the dialog spinning with nothing written to the log.

- Proton auto-detection accepts the build a machine already has again. 6.4.12
  narrowed it to GE-Proton10-34 alone, so anyone carrying GE-Proton11,
  proton-cachyos or Valve's own Proton was sent through a roughly 516 MB
  download for a Proton that already worked, and a GE release newer than this
  port would have been rejected the same way. GE-Proton10-34 stays the build
  Kyber prefers and installs by default; what makes a build usable is now
  whether it actually contains a Wine, not what it is called. Valve's Proton is
  found as well, which lives in the Steam library folder rather than among the
  compatibility tools.

- Mods and games kept outside the home directory work again. The game runs
  inside the Steam runtime container, which only shows it a fixed set of
  locations, so a mod folder on a second drive (mounted at /HDD, for example)
  was not there at all once the game started. Battlefront II then loaded no
  mods and dropped into the normal game menu, with nothing in the log to
  explain it, because as far as the game was concerned the folder was empty.
  The game, mod and module directories are now handed to the container
  explicitly, wherever they live.

- Mod downloads started from the browser reach the launcher again. The
  nxm:// handler was registered with a path inside the running AppImage, and
  that path is different on every start, so a browser that had it from an
  earlier session pointed nowhere and the download waited three minutes for a
  reply that could not arrive. The handler now lives in a fixed location.

- Closing the file download dialog while a download is being prepared no longer
  throws, and opening the mod browser before it has loaded no longer throws.

- The launcher no longer dies mid-session with "failed printing to stdout"
  when it was started in a way that leaves its output going nowhere.

- The message shown when the game exits without connecting no longer claims
  Valve's Proton is at fault. It works for other players, so it is listed as
  the first thing to check rather than a known defect.

## [0.1.0-beta.6.4.12] - 2026-08-13 - Mod Management and Proton Pin

### Added

- The Proton row in settings shows which build the next launch will use, for
  example "Proton Build   GE-Proton10-34 (managed by Kyber)", with the origin
  being one of custom path, found on this system, managed by Kyber, or
  downloads on next launch. It replaces the row that only said whether a custom
  path was set, which is how a directory named GE-Proton10-34 could sit in
  compatibilitytools.d as a symlink into Lutris' rolling "Proton-GE Latest",
  hold GE-Proton11-3, and go unnoticed.

- Better Sabers works on Linux. The plugin ships as a Windows .NET
  application, which the launcher cannot load the way it does on Windows, so
  the entry was hidden and dropping the plugin into the Plugins folder did
  nothing. The plugin file turns out to carry the saber manager as a complete
  application inside it; that is now unpacked into the Wine prefix the game
  already uses and started from there. The manager finds the game on its own,
  because the launcher writes the configured game path into the prefix before
  starting it, and the generated saber mod comes back into the collection just
  like on Windows. Setting this up downloads the .NET desktop runtime into the
  prefix once, about 60 MB. The plugin is also found when the Nexus archive was
  unpacked into a subfolder instead of dropped into Plugins directly. It builds
  on the Wine runtime that Kyber installs for the game, so the game has to have
  been started once before the manager can open; until then the button says so
  instead of claiming the plugin is missing.
- The mod list can check Nexus for newer versions. A button in its header runs
  the check, mods with a newer file are marked, and the mark opens the download
  for premium accounts or the mod page for everyone else. Mods that were copied
  in by hand and Frosty collections cannot be checked, since their folder name
  carries no Nexus reference. The check runs on demand rather than on its own:
  it needs one request per mod, and the Nexus daily limit is finite.
- Collections can be imported, not only exported. The button next to the
  collections list takes both shapes a collection is passed around in: the bare
  `.kbcollection` definition, and the tar archive written by "export collection
  tar", which carries the mod files with it. Mods already installed are kept as
  they are rather than being replaced.
- The import screen finishes the job. It used to list the mods of a collection
  behind a button that did nothing, so a shared collection could be inspected
  but never added. It now adds the collection whether or not every mod is
  present; missing ones stay listed and marked, so a collection can be set up
  first and completed later.
- The Better Sabers button is always there now, not only once the plugin is
  installed. That was backwards: someone who has never installed it had no way
  of learning that the Plugins folder exists, and that is exactly where people
  got stuck. Without the plugin the button explains where the file belongs and
  offers to open the folder, creating it first if a fresh install has none.
- The mod filter can list duplicates: mods installed more than once under the
  same name and version, no matter which folder they sit in. Removing them
  stays manual through the delete button, since which copy to keep is not
  something to guess.
- The install section of the README now links the Distrobox guide, which is the
  way to run the launcher on hosts whose glibc is older than the AppImage needs.

### Fixed

- The game stopped launching after GE-Proton11-4 was published on 2026-08-11.
  The launcher took the newest GE-Proton release and looked for an asset named
  `GE-Proton<major>-<minor>.tar.gz`; that release renamed the asset to
  GE-Proton11-4-x86_64.tar.gz and added an aarch64 build, so nothing matched
  and the launch ended with "couldn't find suitable wine release".
  Installations that already had a working Proton on disk were hit as well,
  because the validity check compared against the newest release and a failed
  update aborted the launch. Two users on different distributions reported it
  as a blank launcher screen when joining a server. Proton is now pinned: that
  tag is fetched directly, the asset is matched by shape instead of by an
  exact-version pattern so the aarch64 build and the checksum file are never
  picked, and the validity check runs with no network call at all, so a GitHub
  outage or rate limit can no longer influence a launch. A failed update no
  longer aborts the launch when a usable Proton is already installed.
- A launch that fails inside the launch path shows the error again. That branch
  closed the launch dialog, opened an error dialog, and then ran into the
  shared close below, which took the error dialog straight back down, so the
  launcher stopped with no message at all.
- Quitting the launcher on NVIDIA no longer ends in a segfault. Every normal
  quit left a crash dump of roughly 650 KB in the working directory. The fault
  sits in the driver's own exit handlers and happens after everything of the
  launcher's own is already finished, so the launcher now flushes and exits
  without running the exit handler chain.
- Auto-detection reads the release tag from a Proton build's own version file
  instead of its directory name. Ranking by name would have picked a symlink
  named GE-Proton10-34 that actually holds GE-Proton11-3 and run it while every
  log line claimed otherwise. Builds that ship no version file, such as
  Proton-EM or hand-built directories, still fall back to the directory name. A
  managed Proton that was moved aside for a custom Proton is now counted as
  present too, so clearing the custom path gets back to it.
- Starting a game no longer rebuilds a locale inside the game container that
  nothing uses. It ran on every single launch.
- A launch that dies before the game connects back no longer leaves the
  launcher on "GAME LAUNCHING" forever. The wait had exactly one way out, the
  handshake the game performs once it is up, so anything that killed the game
  on the way there (an unsupported Proton version, a damaged Wine prefix,
  missing game files, the game being killed for running out of memory) left the
  launcher waiting with no error and no way to tell what went wrong. It now
  ends the wait when the launch is over and says what happened, naming the
  Proton version as the most likely cause. The existing grace window still
  applies, so a slow cold start on a Steam Deck is not cut short.
- A mod collection can no longer write outside the mod directory. Entry names
  inside the downloaded zip were joined onto the target path unchecked, so a
  crafted collection could place files anywhere the launcher can write.
  Absolute paths and parent-directory steps are now rejected, on both path
  separators. Collections with subfolders keep working.
- Deleting mods no longer looks broken. Mods are selected by clicking their
  icon, which is easy to miss because clicking anywhere else in the row opens
  the info panel instead, and with nothing selected the delete button did
  nothing and gave no reason. It now says what to do.
- Deleting a mod removes the folder it unpacked into, once nothing is left in
  it. Only collections did that before, so every mod that came from Nexus left
  an empty folder behind.
- Regenerating sabers no longer piles up copies. Every generated pack carries a
  random stamp in its file name, so a second run left the first pack in place:
  two entries with the same name and version in the mod list, and a collection
  that listed the same pack three times over. The existing cleanup never worked,
  because it removed at most one entry and went through a path that returns
  immediately unless the collection is in edit mode. Older packs of the same
  name are now removed after a run, in the mods folder as well as in the
  manager's own output folder inside the prefix, and a collection drops its
  stale entries regardless of edit mode. Packs of other names are left alone,
  so per-collection sabers still coexist.
- The saber manager no longer comes up empty because of a single mod. It builds
  a preview for every mod it loads and decodes images through the Windows
  Imaging Component, whose Wine version has no WebP decoder, so one mod with a
  WebP screenshot took the whole load down with it rather than just itself.
  Those mods are now left out of the list handed to the manager, which costs
  their sabers and keeps everything else working.
- Importing a collection archive compares against the files already in the mods
  folder by name and size, instead of only checking the target path, so an
  archive no longer adds a second copy of a mod that arrived some other way.
- The update check reports what it found, not only what it missed. Mods whose
  Nexus page cannot be read, which is what hidden or removed mods answer with,
  used to be the entire message, so a run that checked ninety mods and found
  nothing outdated looked like a failed check. Every mod is asked on its own,
  so the others were checked either way and their result now stands on its own.
- A game launch no longer fails while lutris.net is unreachable. Maxima asks
  that API on every launch to compare the installed umu and EAC runtime
  versions against the current ones, and an outage there aborted the launch
  even for users who had both runtimes installed already. The launcher now
  logs a warning and starts with what is on disk; only a fresh install, which
  has nothing to fall back to, still stops. Version checks and runtime updates
  resume on their own once the API answers again, so the
  MAXIMA_DISABLE_WINE_VERIFICATION workaround is no longer needed. That
  variable also skipped the Wine and Proton checks, which this fallback does not.
- Systems with glibc 2.38 get the "unsupported system" notice instead of a
  window that never appears. The check admitted 2.38, but one bundled library
  has required 2.39 since at least May, so those systems failed to load it and
  aborted before the first frame with nothing but a line on stderr. Nothing
  that ran before is turned away: every current target sits at 2.39 or higher,
  and everything below 2.38 was already stopped.

### Changed

- Proton is pinned to GE-Proton10-34. The launcher no longer follows whatever
  GE-Proton released last, so a rename or a broken build on their side cannot
  take a launch down with it, and every machine runs the same build.
- Automatic detection accepts only that build. A system that carries some other
  GE-Proton or a proton-cachyos build no longer has it picked up; GE-Proton10-34
  is downloaded once instead, about 500 MB. Ranking across candidate builds is
  gone with it. Anyone who wants a different build sets the custom Proton path,
  which still takes precedence and is not checked against the pin.
- Wine and Proton log in English regardless of the desktop language, so
  submitted logs stay readable.
- The launcher no longer rescans every process on the system 40 times a second
  while a game is running. The scan that checks whether the game is still alive
  sat on the 25ms update loop and refreshed far more than it reads: every hwmon
  sensor (on AMD each read is a firmware round-trip to the GPU), a statvfs on
  every mount including FUSE ones, and `/proc/<pid>/io` for every process. It now
  refreshes processes only, and at most once every two seconds. Detecting that
  the game has stopped can lag by that much as a result, which is well inside
  the existing grace window.

## [0.1.0-beta.6.4.11] - 2026-07-07 - Self-Update Fix

### Fixed

- The AppImage self-updater never detected new releases. It fetched the update
  manifest, but GitHub serves release assets as application/octet-stream, so the
  launcher left the JSON undecoded and rejected it. It now reads the manifest as
  text and parses it, so a newer AppImage is detected and offered. Because the
  broken updater shipped in every prior build, update to this one by hand once;
  from there on the in-app updater works.

## [0.1.0-beta.6.4.10] - 2026-07-07 - Hosting Hint & Fixes

### Added

- A warning before hosting when the machine hostname resolves to a loopback
  address other than 127.0.0.1 (common on Debian, Ubuntu, and Calamares-based
  installs such as CachyOS). In that state a hosted server connects to itself
  by name and the game crashes shortly after the map loads. The launcher now
  detects this on the Start Server click and shows the exact /etc/hosts fix
  instead of letting the host crash with no hint. Joining servers is unaffected.

### Fixed

- NXM mod downloads: fixed a race condition and several wrong or duplicated
  toast messages when starting a download from the mod browser or an nxm:// link.

### Changed

- Server communication errors now show the real reason (network, TLS, or
  backend message) instead of a generic "An error occurred" toast, so a failed
  server list, preview, or join is easier to diagnose.
- The AppImage self-updater only runs for standalone AppImage installs now.
  AUR and other package-manager installs update through the package manager
  instead of the in-app updater.

## [0.1.0-beta.6.4.9] - 2026-06-28 - Non-Steam Support

Battlefront II no longer has to come from Steam. A copy installed through
Lutris, the Epic Games Store, or the EA app can be launched by pointing Kyber
at a custom game path, and Proton is now found in more places.

### Added

- Non-Steam launch path. When BF2 is not a Steam copy (no Steam compatdata
  prefix exists), setting a custom game path now lets Kyber build its own Wine
  prefix and launch the game instead of failing with "No Proton prefix found".
  The Steam path is unchanged: a normal Steam install keeps using its existing
  prefix, and a Steam user who simply never launched BF2 through Steam still
  gets the "launch once through Steam" hint, so nothing regresses. Proton must
  already be on disk; the launcher fails with a clear message rather than
  starting a large cold download.
- Proton auto-detection now recognises GE-Proton 11.x and proton-cachyos in
  addition to GE-Proton 10.x, and also looks in Heroic and Lutris runner
  directories, not only Steam's compatibilitytools.d. A newer GE-Proton is
  preferred when several builds are present.
- AppImage self-update. The AppImage build now checks GitHub on start and, when
  a newer launcher version is available, offers to download and restart into it
  (classic check / download / restart prompt). Only the launcher container
  updates this way; mods, the Kyber module and live events keep coming from
  Kyber. The self-update is off in the AUR package, which the package manager
  updates.

### Fixed

- Saving a custom Proton path failed with "No such file or directory
  (os error 2)" for users who set it before ever launching BF2. The Wine
  directory is now created before the routing symlink, so the save succeeds.

## [0.1.0-beta.6.4.8] - 2026-06-25 - Steam Deck & Launch Fixes

Launch reliability across the board: the launcher no longer hangs forever on a
stuck Wine helper, no longer crashes windowless on a too-old system, no longer
refocuses over a still-loading game, and no longer panics when the configured
game directory is missing.

### Fixed

- Launch could hang forever on the Steam Deck when a Wine helper call (registry
  setup, inject, or DIP) stalled on a hung wineserver, umu.lock contention, or
  an unfinished umu/SteamLinuxRuntime download. These calls are now bounded
  (default 600s, override with KYBER_WINE_HELPER_TIMEOUT_SECS) and fail with a
  clear error instead of leaving the user on an endless spinner. The bound is
  generous on purpose so a fresh Deck's legitimate first-run runtime download is
  not cut off; the game launch itself is never timed.
- The app crashed on start with no window on systems older than glibc 2.38
  (SteamOS 3.6, Ubuntu 22.04, Debian 12), showing only "GLIBC_2.38 not found" on
  stderr. AppRun now checks glibc first and, on a too-old system, shows a dialog
  explaining the requirement and aborts cleanly instead of crashing silently.
  Bypass with KYBER_NO_GLIBC_GATE.
- Starting the game could crash the launcher (a panicked worker thread reporting
  "Failed to start child") when the resolved game directory did not exist, for
  example a custom game path pointing at a moved folder or an unmounted drive.
  The launch now checks the game directory up front and on a spawn failure
  returns a clear error instead of panicking.

### Changed

- The post-launch grace window before the launcher considers the game stopped is
  raised from 120s to 300s. A slow Steam Deck (cold prefix, BF2 on an SD card,
  first GE-Proton unpack) could take over two minutes to reach its first
  connection, and the launcher refocused over the still-loading game.

## [0.1.0-beta.6.4.7] - 2026-06-20 - libmpv Load Fix

Fixes a first-start crash on the intro video for fresh installs running on a host
that has a system libmpv installed. The intro video is kept on all distributions.

### Fixed

- Crash right after login on the first launch (an mpv m_config_cache_from_shadow
  assertion) on systems that carry an unversioned system libmpv.so, such as the
  symlink shipped by libmpv-dev. The bundled media player resolved libmpv by bare
  name and loaded the host libmpv as a second copy next to the bundled one; mpv's
  option lookup then crossed between the two images and aborted on the intro
  video. AppRun now pins the bundled libmpv through LIBMPV_LIBRARY_PATH, so the
  host libmpv is never loaded and a single libmpv image is used regardless of
  what the host has installed.

## [0.1.0-beta.6.4.6] - 2026-06-18 - Native Wayland Toggle

Adds an in-app toggle to run the launcher on the native Wayland backend instead
of X11/XWayland. X11 stays the default; the toggle only appears on a Wayland
session and takes effect after a restart.

### Added

- Settings -> Mods / Proton / Wayland: "Native Wayland (Experimental)" toggle.
  It records a backend preference that the AppImage applies before GTK starts,
  so the launcher comes up on native Wayland after a restart. Hidden on X11
  sessions, where forcing the Wayland backend would only fail to start. Turn it
  off (or remove ~/.config/kyber-linuxport/backend) to go back to X11.

### Changed

- The AUR package is now `kyber-launcher-unofficial-appimage` (was the older
  `-inofficial-` spelling). The pacman-managed `/opt` install no longer triggers
  the AppImage self-install, so it stops duplicating the image into
  `~/Applications`.

## [0.1.0-beta.6.4.5] - 2026-06-15 - Mod Downloads & Fixes

A batch of upstream launcher fixes backported into the Linux port, plus AppImage
robustness work. Mods packed inside a subfolder of a download now install, a
single unreachable proxy no longer empties the proxy list, and a possible
startup crash on minimal systems without a system librsvg is fixed.

### Fixed

- Mods packed inside a subfolder of a downloaded archive were silently skipped;
  they now install (nested-archive detection).
- A single unreachable proxy left the whole proxy list empty. Failed pings are
  now handled, and joining a server waits for the proxy pings to finish instead
  of erroring with no proxy available.
- The server browser search now clears when switching tabs, so servers no longer
  appear missing because of a stale filter.
- Corrupted mod collections now show a warning, and a working copy is preferred
  over a corrupted one when joining a server.
- The launcher window can be dragged across the full width of the title bar.
- AppImage: fixed a possible startup crash on systems without a system librsvg.
  The bundled SVG pixbuf loader could not reach the bundled librsvg (its RUNPATH
  was only its own directory); usr/lib is now on the loader's RUNPATH. Dropped
  the now orphaned libavif and collapsed duplicate librsvg copies to symlinks.
- Steam Deck: corrected a login hint that still mentioned webkit2gtk.
- Arch/CachyOS: when libnettle.so.8 is missing, the launcher no longer shows a
  second, irrelevant GStreamer dialog after the nettle warning.

### Added

- Support for the bypass player limit entitlement.

## [0.1.0-beta.6.4.4] - 2026-06-12 - Registry Fast Path

Follow-up to the 6.4.3 Deck testing round. A Deck tester log showed the
launch never reaching the game: every registry call before the launch stalled
for about five minutes, and the full setup batch needed over 90 minutes. The
registry state is now verified by reading the prefix files directly, which
needs no Wine call at all, and the launch flow records enough diagnostics to
tell where it stalls if it still does. It also keeps the first launch from
downloading umu's Steam Linux Runtime on the Deck by reusing the copy Steam
already ships there.

### Fixed

- Steam Deck: the launch could sit in the pre-launch registry setup for over
  an hour. The setup verified and wrote registry keys through wine/umu calls
  that each stalled for minutes on the Deck. The launcher now reads
  user.reg/system.reg directly and skips the whole batch when the values are
  already in place, so a warm launch does not touch Wine for the registry
  setup at all. The same applies to the locale re-lock that runs right before
  the game spawns.
- The direct registry file patch only covered the 64-bit view of the Origin
  client keys. 32-bit readers inside the prefix now find them too, matching
  what a real registry write would have produced.
- Steam Deck: the first game launch still had umu download its own copy of the
  Steam Linux Runtime (around 300 MB), which loops on a slow or unstable Deck
  connection and never lets the game start. Before the first launch the launcher
  now mirrors the SteamLinuxRuntime_sniper that Steam already keeps on the Deck
  into umu's runtime directory; umu validates that copy and downloads nothing.
  It falls back to umu's own download when no Steam copy is found, and does
  nothing on systems that are not a Deck.

### Added

- Launch diagnostics: the log now names the wine runner used for registry
  calls, warns when a helper call takes longer than a minute, and reports
  when a leftover umu lock from a previous session is blocking the launch.
  The wine wrapper records its routing decisions (Deck detection inputs,
  resolved wine binary, exit codes and durations) to
  `~/.local/share/maxima/wine/wrapper-diag.log` for bug reports.

## [0.1.0-beta.6.4.3] - 2026-06-10 - Steam Deck Launch & Browser

Steam Deck focused follow-up to beta.6.4.2. Runs the launch-time registry
setup directly through Wine on the Deck so the first launch no longer hangs on
umu's runtime download, opens the NexusMods sign-in in the real browser instead
of the software store, stops the launcher from giving up on a game that is
still loading, and captures the Proton output when a launch ends without the
game appearing. Still a test/pre-release; beta.6.3 stays the safe fallback.

### Fixed

- Steam Deck: the first game launch could get stuck on "downloading umu
  runtime" on slow or unstable connections. The registry setup that runs before
  a launch went through umu, which forced umu to download its own copy of the
  Steam Linux Runtime on the first call. That setup now runs directly through
  Wine on the Deck, so it no longer triggers the runtime download, and umu is
  told not to re-check its runtime.
- Steam Deck: the NexusMods sign-in opened the KDE software store (Discover) on
  the Firefox page instead of launching the browser. It now opens through the
  same sanitized path the EA sign-in already uses, which reaches the real
  default browser. The EA sign-in was unaffected.
- Steam Deck: the launcher could report a game as stopped a few seconds after
  pressing Play while it was still cold-loading. The helper that starts Proton
  exits early by design, and the game process is not visible to the host-side
  check inside the Steam container. A grace window now keeps the launch active
  until the game connects.
- Setup: the NexusMods step could be skipped during first-time setup. After the
  EA sign-in the walkthrough sometimes stayed on the EA step and never moved on,
  so finishing setup skipped NexusMods. The step now follows the actual sign-in
  state and appears as soon as EA is signed in.
- Steam Deck: the sign-in code box flashed on the login screen at every start
  while the saved session was being re-checked, as if the launcher was asking
  for a code. It now appears only after a sign-in has been waiting a few
  seconds, so a normal start no longer shows it.
- The launcher now stops with a clear message when Battlefront II has no Steam
  Proton prefix (the game was never launched through Steam, or a custom game
  path points at a non-Steam copy). Battlefront II runs inside the prefix Steam
  creates for it, and without it the launch could only fail with a cryptic
  Origin error. The message explains what to do instead of failing silently.

### Added

- When a game launch ends without the game appearing, the launcher folds the
  Proton/Wine output into the exported log, so the reason is visible in a log
  export instead of being discarded.

## [0.1.0-beta.6.4.2] - 2026-06-08 - Proton Download & libmpv

Follow-up to beta.6.4.1. Makes the first-launch GE-Proton download survive
slow links and closed windows, opens the EA sign-in in the real browser
instead of the software store on SteamOS, and fixes a startup crash on
distributions that do not ship libmpv. Still a test/pre-release; if it
misbehaves, beta.6.3 stays a safe fallback.

### Fixed

- The launcher crashed on startup on distributions without a system libmpv
  (SteamOS, minimal Fedora) with "libmpv.so.2: cannot open shared object
  file". libmpv is bundled, but the media_kit video plugin could not find it,
  because its library path still pointed at a build-machine directory that does
  not exist on the target. The plugin's RUNPATH now points at the bundled copy.
- The launcher also failed to start on a fresh install with "libjack.so.0:
  cannot open shared object file". media_kit's libmpv is built with JACK output
  support, so it needs libjack, which no consumer distro installs by default
  (the dev machine had it, which hid the gap). libjack and its libdb dependency
  are now bundled.
- The first-launch GE-Proton download (about 516 MB) read the whole archive
  into RAM and only wrote it to disk at the end, with no progress shown. On
  Steam Deck and slow connections the launch flow looked frozen, and closing
  the apparently-stuck window discarded everything, so the next Play press
  re-downloaded from the start every time. The download now streams to disk in
  1 MB chunks and resumes an interrupted file with an HTTP Range request.
- On SteamOS the EA sign-in opened the KDE Discover software store instead of
  the default browser, because the AppImage's bundled GTK environment leaked
  into the browser launch. The sign-in URL now opens with a cleaned environment
  (Flatpak browser export dirs included), so the real default browser opens.

### Added

- The start-game dialog shows a progress bar and byte counter during the
  first-launch Proton download instead of looking frozen.
- A system GE-Proton 10.x in compatibilitytools.d is auto-detected and routed
  to, which skips the 516 MB download on first launch.

### Changed

- On SteamOS the package-install hint is skipped, since pacman is not usable on
  the immutable read-only root and changes would be wiped on the next image
  update.

### Known limitations

- On rolling Arch/CachyOS with nettle 4.0 (libnettle.so.9) the launcher does not
  start until the nettle3 compatibility package (which provides libnettle.so.8)
  is installed: `sudo pacman -S nettle3`. The launcher now shows a dialog
  pointing this out. A self-contained fix is planned for a later build.
- Distributions older than glibc 2.38 (Ubuntu 22.04, Debian 12, SteamOS 3.6)
  cannot run this build. Tested on Ubuntu 24.04+, Fedora, SteamOS 3.7+ and
  Bazzite.

## [0.1.0-beta.6.4.1] - 2026-06-06 - Steam Deck Fixes

Follow-up to beta.6.4. The launcher still failed to start on Steam Deck and
SteamOS after the webkit fix, this time with a crypto library mismatch, and
the manual paste login could silently do nothing. Also fixes two Linux-only
auth paths that broke session recovery. Still a test/pre-release; if it
misbehaves, beta.6.3 stays a safe fallback.

### Fixed

- The launcher still crashed on startup on Steam Deck/SteamOS after beta.6.4,
  now with "undefined symbol: nettle_rsa_oaep_sha384_decrypt". The AppImage
  bundled its own gnutls/nettle/hogweed, but an older hogweed than rolling
  distros ship. The system's newer gnutls then bound against the bundled older
  hogweed and aborted before the UI. These crypto libraries are no longer
  bundled, so the whole TLS stack comes from the system as a consistent set.
- The manual sign-in code field could sit on "Submitting sign-in code..."
  forever. The code is delivered to the login flow's local callback, which only
  runs while a login is in progress; pasting with no active login hit a closed
  port and was silently ignored. The field now tells you to start the login
  first instead of appearing to hang.
- Session recovery did nothing on Linux. The "invalid grant" re-login and the
  "expired session" exit button both deleted the stale auth file at a hardcoded
  Windows path, which on Linux pointed nowhere, so the stale token was never
  cleared and the expired-session restart never ran. Both now use the correct
  per-platform path.
- The login could get stuck on the loading spinner if EA returned an "invalid
  grant" while no stored auth file was present; it now surfaces the error
  instead of hanging.
- EA sign-in errors are now shown in plain language with what to do next, and
  the full error text is selectable and scrollable instead of being cut off in
  the dialog.

### Changed

- The "Mod Configuration" settings tile is now labelled "Mods / Proton", since
  the custom Proton path setting lives there and Proton is Linux-specific.

## [0.1.0-beta.6.4] - 2026-06-04 - Steam Deck Support

Makes the launcher start on Steam Deck and SteamOS by dropping the bundled
webkit2gtk dependency, which was unused on Linux but crashed startup on
systems without a system webkit. Also shrinks the AppImage by about 47 MB
and makes the manual paste login easy to find on the Deck. A test/pre-release
hotfix; if it misbehaves, beta.6.3 stays a safe fallback.

### Fixed

- The launcher failed to start on Steam Deck/SteamOS with a "missing
  libwebkit2gtk" error. webkit2gtk (122 MB) was pulled in only by an unused
  webview plugin; the EA login uses the external browser, so webkit is never
  used on Linux. It also looks for helper processes at a hardcoded path that
  does not exist on immutable systems, so the process crashed before the UI.
  The webview plugin is now stubbed out on Linux and webkit is no longer
  bundled.

### Changed

- On Steam Deck/SteamOS the EA login's manual code field is shown expanded by
  default, with a hint, and can be reopened from the error screen if the first
  attempt times out. The Deck's Flatpak browser does not hand the qrc://
  callback back to the launcher, so pasting the code is the reliable path.
- Settings shows the unofficial Linux-port version next to the upstream Kyber
  client version.
- GTK input-method warnings on minimal systems are quieted.
- GDK_BACKEND can be set to wayland for native Wayland (default stays x11).

### Added

- A one-time hint on first launch on SteamOS/Steam Deck pointing at the paste
  login and the Distrobox alternative.

## [0.1.0-beta.6.3] - 2026-06-03 - Login Reliability

Fixes the EA login hanging forever on sandboxed browsers and Steam Deck,
adds a manual code fallback for when the browser callback never arrives,
and makes a silently-failing game launch finally report why it stopped.
If beta.6.3 misbehaves, beta.6.2 stays a safe fallback.

### Fixed

- EA login could hang forever with no feedback. Sign-in opens the system
  browser and waits for EA to hand the auth code back to a local callback
  server. If that callback never arrived, the launcher waited on the socket
  indefinitely and the login spinner never stopped. The wait now times out
  after 5 minutes with a clear error that names the workaround, and the
  local callback port is released so the next attempt can rebind it.

- The qrc:// login handler went stale after the first launch on installed
  AppImages. The launcher re-registered the handler on every start at the
  AppImage's temporary mount path, which changes each run, overwriting the
  stable handler the installer had set up. From the second launch on, the
  handler pointed at a dead path and the EA login callback silently failed.
  Packaged builds now keep the installer's stable handler instead of
  re-pointing it at the mount.

- A game launch that exited immediately logged only "Game stopped" with no
  reason, which made the recent "launches but nothing happens" reports
  impossible to diagnose. The launcher now logs the launch helper's exit
  status, so the log shows whether umu/Proton failed to start or the game
  itself exited right away.

- Two harmless exceptions were thrown on every Linux start and sent to crash
  tracking: a MissingPluginException from the protocol-handler plugin (which
  has no Linux backend; nxm:// links are handled by a separate watcher) and
  a gRPC "Invalid token" error from a module-version check that ran before
  login. Both are now guarded, so they no longer clutter the log or crash
  reports.

### Added

- Manual code entry for EA login. EA redirects the signed-in browser to a
  qrc:// link that the system is supposed to hand back to the launcher. A
  sandboxed browser (the default Flatpak build of Zen, for example, and most
  Steam Deck setups) routes that link through the desktop portal, which does
  not deliver an unregistered scheme like qrc:// to a host application, so
  the launcher never got the code. When the automatic callback does not
  arrive, the login screen now offers a field to paste the sign-in link or
  code straight from the browser. It is fed to the same local callback, so
  login completes without depending on the browser handing the link back. A
  native (non-sandboxed) default browser, or signing in to the EA app first,
  still works automatically.

## [0.1.0-beta.6.2] - 2026-05-27 - Custom Steam Path Detection

A hotfix on top of beta.6.1 for users whose Steam library lives outside
the default locations. If beta.6.2 misbehaves, beta.6.1 stays a safe
fallback.

### Fixed

- BF2 launches were silently broken on systems where Steam is installed
  in a non-standard path (for example `~/Games/Steam` instead of
  `~/.steam/steam`, `~/.local/share/Steam`, or `/mnt/Games/SteamLibrary`).
  The compatdata symlink setup probed a hardcoded list of library roots
  and missed those installs, even though Steam itself had BF2 registered
  via `libraryfolders.vdf`. Maxima's wine prefix then pointed at an empty
  directory and the launch hung with no UI feedback. Detection now reuses
  the same `libraryfolders.vdf` resolver that already finds the BF2
  install directory, and derives the compatdata path arithmetically from
  there. The hardcoded list stays as a fallback for environments where
  the vdf chain is missing. Users who set `STEAM_LIBRARY_ROOT` as a
  workaround on earlier releases can unset it.

## [0.1.0-beta.6.1] - 2026-05-25 - Wineserver Hotfix

A hotfix on top of beta.6 for one problem around switching Proton
versions, found from CachyOS bug reports on the day of the release.
If beta.6.1 is unstable on your machine, beta.6 stays a safe fallback.

### Fixed

- Switching Proton via Settings > Mod Configuration could silently leave
  BF2 unable to launch when a wineserver from the previous BF2 session
  was still attached to the Maxima prefix. The stale wineserver and the
  newly-routed Wine binary then fought over the prefix and the next
  launch hung with no UI feedback. The dialog now detects this case
  before writing the sidecar, shows a "Wineserver still running"
  confirmation, and offers a "Kill wineserver and retry" action. The
  kill is prefix-scoped, so wineservers belonging to other Wine games
  are never touched. No-op Save with the same Proton path is never
  blocked.

## [0.1.0-beta.6] - 2026-05-25 - Custom Proton Support

Adds an experimental custom Proton path option and automatic shader cache
invalidation when switching Proton versions. If beta.6 is unstable on your
machine, beta.5.1 stays a safe fallback.

### Added

- Custom Proton path setting under Settings > Mod Configuration. Point the
  launcher at any Proton build (GE-Proton, Proton-EM, proton-cachyos, etc.)
  instead of the bundled GE-Proton. Routing goes through a wine/proton symlink
  so save games and EA App login stay shared across Proton versions. The setting
  carries a visible warning that it leaves the tested-stable path. Verified
  working with GE-Proton 10.x, Proton-EM Latest, and proton-cachyos 11.x.
- Shader cache invalidation on Proton switch. BF2's vkd3d-proton.cache is
  cleared automatically when the active Proton version changes, preventing the
  yellow-stripe and shadow-flicker artifacts that appear when an old cache built
  against a different Wine/DXVK pipeline is reused. A manual "Clear shader
  cache" button in the Custom Proton dialog is also available.

## [0.1.0-beta.5.1] - 2026-05-22 - Launch Hotfix

A hotfix on top of beta.5 for three problems around starting BF2,
found from Discord bug reports. If beta.5.1 is unstable on your
machine, beta.5 stays a safe fallback.

### Fixed

- BF2 failed to inject on the first launch after a fresh install. The
  vivoxsdk.dll link into the Wine prefix was created before the prefix
  existed, so the first injection failed with Wine loader error 126.
  The link is now also placed right before injecting, when the prefix
  is guaranteed to exist. The second launch always worked; now the
  first one does too.
- The manual game-path override from beta.5 was ignored at launch.
  Install checks in the launcher and in Maxima still ran and rejected
  a hand-set BF2 path as not installed. Both are now skipped when an
  explicit path is set.
- The EA Desktop language patch never applied on a Maxima-managed Wine
  prefix. It looked under prefix/pfx/drive_c while the real location is
  prefix/drive_c, so on non-English hosts BF2 could still raise the
  Origin language-entitlement error.

## [0.1.0-beta.5] - 2026-05-22 - Stability and Voice

Fixes from the days after beta.4, mostly off CachyOS bug reports on
Discord.

### Fixed

- Starting BF2 could kill the launcher itself. When the game PID
  could not be resolved the launcher ran `killPid(0)`, which signals
  its own process group. Guarded now, and it routes to the recovery
  dialog instead.
- Connection drops. A 2-minute refresh timer checked the wrong thing
  and dropped a live session to Normal every two minutes. Also a
  DLL-connect grace window, stale-instance cleanup when gRPC goes
  unavailable, and a server-select race guard.
- Voice settings crashed in-game. The push-to-talk key could hold a
  value too large for a 32-bit field, which threw on every tick and
  flooded the log. The key is clamped now and unsupported keys are
  rejected in the picker.
- Proximity chat showed "no devices found" on Linux. The device list
  is pulled from the running game now, so input and output devices
  can be picked while in a match.

### Added

- Manual game-path override for BF2 installs that Steam
  auto-detection misses. In Settings and in the game-not-found
  dialog.
- CachyOS startup hint and a Vulkan pre-flight check, bundled as
  AppRun hooks. Warns when the system only has software rendering
  (llvmpipe) before the game launches into a crash.
- The game runs under feral gamemode when `gamemoderun` is on PATH,
  so the CPU governor stays on performance for the match. Wraps only
  the game launch, not the launcher. `KYBER_DISABLE_GAMEMODE=1` opts
  out.

### Changed

- Maxima: `KYBER_DISABLE_WINEGSTREAMER` is opt-in now, and wine
  stderr is captured on failure so bug reports carry more.
- The installer keeps downloaded mods, plugins and mod collections
  across an update now. cli/, locale/ and module/ still get
  refreshed, mods/ and launcher/ are left alone.

## [0.1.0-beta.4] - 2026-05-18 - Inject Path Fixed

Two inject bugs that aderius tracked down on Discord, both fixed now.

### Fixed

- wine-helper now runs through host wine64 directly. The old D-Bus
  container routing in `umu-wrapper.sh` only matched hex AppIDs, but
  BF2 is decimal 1237950, so it never worked. Diagnosed by aderius.
- `vivoxsdk.dll` gets symlinked into Wine's `system32` before each
  launch. Without it, Wine couldn't resolve `Kyber.dll`'s static
  import and the inject failed with OS error 126. Diagnosed by aderius.

### Added

- Recovery dialog when the inject fails. Was a silent notification
  before. Now you get Retry and "Use CLI Launch" buttons, plus the
  raw error to copy for bug reports. BF2 is killed cleanly before
  the retry.
- `--playmode` flag on the AppImage. Skips the launcher and starts
  BF2 directly through Steam. Last resort if nothing else works.

### Changed

- First-start dialog is English everywhere now (German systems were
  getting "Ja/Nein" against an English prompt).
- Self-install no longer re-extracts the AppImage on every launch.
  A marker inside the extract dir plus `cp -p` for mtime preserve
  keeps things in sync.
- `notify-send` fires before and after the extract so the launcher
  doesn't look frozen during that step.
- Icon isn't stretched anymore. The Kyber SVG is 166x144, the build
  script used to force it into a square box.

### Internal

- `umu-wrapper.sh` checks `wine64` exists before exec.
- `kyber-self-install.sh` guards its `--appimage-extract` call against
  recursive triggering on FUSE3-only distros.
- CLI fallback (`startGameViaCli`) is now public, only invoked from
  the recovery dialog. The CLI path doesn't run the full locale lock,
  so BF2's Origin language dialog can still show up there.


## [0.1.0-beta.3] - 2026-05-17 - Fresh-Prefix BF2 Detection Fix

Quick follow-up release because CachyOS testers (and anyone with a
fresh-out-of-the-box Steam-Proton install) were hitting a "GAME NOT
FOUND" dialog even though BF2 was clearly installed and the Proton
prefix was sitting right there.

### Fixed

- Launcher now writes the `Software\EA Games\STAR WARS Battlefront II`
  Wine registry section itself on every game launch, instead of relying
  on the EA installer having run at some point. On Linux, Steam-Proton
  never runs the EA installer, so on a clean prefix that registry key
  simply does not exist, and Maxima's `is_installed()` check fails. The
  install directory is resolved from Steam's library metadata
  (`read_game_path("bf2")`), formatted as a Wine `Z:`-path, and written
  to both the regular and `WoW6432Node` versions of the key. Behaviour
  for users with an already-existing entry is unchanged.
- A few diagnostic loglines that were silently swallowed now actually
  show up at `WARN` level when the Steam-library lookup can't find BF2
  - useful if your setup needs `STEAM_LIBRARY_ROOT` to point at a
  non-default library path.

### Internal

- README rewritten in a less corporate tone, with the install/build
  sections trimmed down to what actually matters. AI-flavoured comments
  in `linux_setup.rs` and the Maxima registry helpers got cleaned up
  in the same pass.
- Spelling pass: "unofficial" instead of the older "inofficial"
  everywhere in the source tree (README, in-app strings, build scripts).

## [0.1.0-beta.2] - 2026-05-09 - Locale Lock, Cold-Start, Bazzite/Fedora Compat

### Added
- **Steam game-path auto-detection** - `read_game_path()` is now
  implemented for Linux in the bundled Maxima patch set. The previous
  `todo!()` stub caused the launcher's `get_game_dir(slug)` FFI call to
  return an empty string on Linux, blocking any feature that needed the
  installed BF2 directory. The new implementation maps known BF2 slugs
  (`bf2`, `swbf2`, `starwarsbattlefront2`, `STAR WARS Battlefront II`,
  …) to Steam app id `1237950`, walks the Steam library candidates in
  the same order as `linux_setup.rs` (with `STEAM_LIBRARY_ROOT` env
  override and Flatpak Steam added), parses `libraryfolders.vdf` and
  the per-game `appmanifest_<id>.acf` with a small inline regex parser
  (no new Cargo dependency), and returns
  `<library>/steamapps/common/<installdir>/`. macOS keeps a separate
  `todo!()` stub. Inline unit tests cover the slug map and both
  parsers.
- **AppImage container self-update (configurable endpoint)** - new
  `AppImageUpdateService` updates the AppImage file itself, not just
  the in-app module bundle. Runs only when launched from an AppImage
  (`$APPIMAGE` env present) and an update endpoint is configured via
  `KYBER_UPDATE_URL` (no default - Source repo is private, so the
  classic `gh-releases-zsync` flow does not apply yet). Manifest format
  is JSON `{version, download_url, sha256}`. The service downloads to
  `${APPIMAGE}.new.<tag>`, verifies SHA-256, `chmod 0755`, atomic
  renames over the running file, and exec's into it. Version comparison
  uses semver via the existing `version` package - bare string equality
  was insufficient because `PackageInfo.buildNumber` is undefined on
  Linux/AppImage builds and would have either masked legitimate updates
  or triggered them on every boot. `$APPIMAGE` is canonicalised through
  `resolveSymbolicLinksSync()` so the rename hits the real file even
  when the user invokes the AppImage via a symlink. Before exec'ing the
  new binary the service verifies it is executable (`test -x`) - on
  `noexec` mounts (`~/Applications/` on a data partition) chmod sets
  the inode bit but `execve()` still fails, so the running launcher
  aborts the restart and survives instead of leaving the user with no
  process. Original `Platform.executableArguments` are forwarded to the
  new instance so `--server` and protocol-handler invocations
  (`kyber qrc://...`) survive the restart. Wired through
  `injection_container.dart` and called from
  `app_initialization_service.dart` ahead of the existing in-app
  module update check, so a freshly downloaded image hands off to the
  new launcher version on first boot. The legacy
  `LinuxSelfUpdateService` keeps handling in-app module updates and is
  not affected by this change.

### Fixed
- **BF2 "language not entitled" entitlement error** - the layered Wine
  registry locale-lock (`maxima-lib/src/unix/wine.rs`) now writes
  `HKCU\Environment\LANG`/`LC_ALL=en_US.UTF-8`, propagates an explicit
  English locale on the `maxima-bootstrap` spawn (`core/launch.rs`),
  and re-applies the four locale-critical keys
  (`HKCU\Control Panel\International\{Locale,LocaleName,sLanguage}`,
  `HKCU\Software\Valve\Steam\language`) just-in-time before the BF2
  spawn. A new `verify_locale_is_english()` probe queries the live
  registry values via `reg query` so a regression now leaves a paper
  trail in the launcher log instead of being a silent prefix-state
  mystery. Critical-failure entries (BF2 catalog, Origin Games,
  Control Panel\International, Valve\Steam) abort the launch hard
  with a typed error rather than `Ok(())` after a swallowed warning.
  Verified live: all four critical keys read back as English at spawn
  time on a German-locale host (`LANG=de_DE.UTF-8`).

### Performance
- **Verify-first locale skip** - `setup_wine_registry()` and the
  pre-spawn JIT lock now run a four-key `reg query` pre-flight via
  `verify_locale_is_english()` and short-circuit both write paths
  when the prefix is already in the desired English state. On warm
  launches (the common case once a previous launch succeeded) this
  avoids 19 sequential `reg add` calls through umu-run +
  pressure-vessel - measured launch overhead drops from ~73s to ~24s
  (-49s, -67%). Cold launches and tampered prefixes fall through to
  the full write path unchanged. Each individual umu-run call is
  ~3s of pressure-vessel container spawn dominated; the optimisation
  works by removing redundant calls, not by changing how each call
  works.
- **Pre-spawn verify removed** - the four-key `reg query` probe in
  `Kyber/ThirdParty/Maxima/maxima-lib/src/core/launch.rs` (between
  `setup_wine_registry()` and the bootstrap spawn) was a strict
  duplicate of the pre-flight verify already performed at the top of
  `setup_wine_registry()`, with license-fetch / cloud-sync between the
  two not touching the Wine registry. Removing it saves ~14s of
  umu-run round-trips on every game launch (warm and cold). If the
  language-entitlement regression ever returns the recovery path is a
  single-key probe of `HKCU\Software\Valve\Steam\language` (the only
  key Steam itself sometimes rewrites between launches) - see the
  comment block at the spawn site for the recipe.
- **Launcher window refocus on game exit** - `IngameViewCubit.unloadServer()`
  in `lib/features/server_browser/providers/ingame_view_cubit.dart`
  now calls `windowManager.restore() + .show() + .focus()` after the
  LSX stream completes. BF2 takes the foreground when it launches and
  on a typical Linux DE the launcher window stays minimised in the
  task bar after the game exits - the user landed on the desktop
  instead of back in the launcher. Refocusing is gated to Linux and
  Windows; macOS retains its own window-management semantics. Errors
  from `windowManager` are swallowed and logged at warning level so a
  flaky Wayland implementation cannot block the cubit's normal
  cleanup path.

- **Cold-start direct-file registry patch** -
  `Kyber/Launcher/rust/src/linux_setup.rs` now ships
  `patch_wine_registry_for_bf2()` which writes the BF2 locale-critical
  keys (`HKCU\Control Panel\International`, `HKCU\Software\Valve\Steam`,
  `HKCU\Environment`, `HKLM\Software\Electronic Arts\EA Desktop`,
  `HKLM\Software\Origin`, `HKLM\Software\Origin Games\1035052`,
  `HKLM\Software\WoW6432Node\Origin Games\1035052`) directly into the
  Wine prefix's `user.reg` / `system.reg` files via in-place text
  edits. Replaces (or appends) keys, replaces (or appends) entire
  sections - runs in &lt;100 ms vs. the ~45s the equivalent 15
  sequential `reg add` calls through umu-run + pressure-vessel cost
  in `setup_wine_registry()`. Combined with the verify-first skip
  above, a cold launch on an existing Wine prefix drops from ~87s
  to ~13s (-74s, -85%). The patch is invoked from `init_app()` and
  again from `start_game()` (covers the case where the prefix was
  freshly created by the bootstrap between the two calls). It
  detects a running `wineserver` via `pgrep -x wineserver` and
  skips itself when active - Wine serialises the registry on
  shutdown and would otherwise clobber our direct writes. On a
  brand-new Wine prefix where the registry files do not exist yet
  the patch is a no-op and the existing `setup_wine_registry()`
  umu-run path runs full as before; the cold-start regression is
  bounded to the very first launch on a fresh install.

### AppImage pipeline
- **Type-2 runtime for Bazzite / Fedora-atomic / Silverblue / Kinoite
  out-of-the-box support** - `tools/build-appimage.sh` now embeds the
  type-2 runtime from `AppImage/type2-runtime` (commit `3d17002`,
  `tools/type2-runtime-x86_64`, ~944 KB, statically PIE-musl-linked) via
  `appimagetool --runtime-file`. The default `appimagetool` runtime is
  FUSE2-only and silently fails to mount on immutable Fedora-based
  distributions where `libfuse2` is not installable. The type-2 runtime
  probes FUSE3 first, falls back to FUSE2, and auto-degrades to
  `--appimage-extract-and-run` when neither is available. Net effect:
  one AppImage that boots out-of-the-box on Ubuntu (incl. 24.04 with
  AppArmor caveats), Fedora (Workstation + Silverblue + Kinoite + Bazzite),
  Arch + derivatives. The runtime is musl-statically linked so glibc
  version is irrelevant - only kernel ≥ 4.x is required.
  - `xxd` of the built AppImage now shows `AI\x02` at byte offset 8
    (Type-2 magic), and `--appimage-version` reports the type-2 commit
    hash.
  - Build falls back to the bundled FUSE2-default runtime with a clear
    warning when `tools/type2-runtime-x86_64` is missing on a fresh
    checkout.
  - Verified on the maintainer's Ubuntu box via the `APPIMAGE_EXTRACT_AND_RUN=1`
    proxy test that simulates the no-FUSE path.
  - Known limitations (documentation only - no code fix possible):
    `tmpfs` on `/tmp` smaller than 2 GB will refuse the extract-mode
    fallback (workaround: `TMPDIR=$HOME/.cache/kyber-tmp ./AppImage`),
    and AppImages on NTFS / exFAT partitions hit `noexec` mounts
    (workaround: keep on the home filesystem).

### Security
- **Self-update hardening: mandatory SHA-256, path-traversal block,
  atomic lock** - three security-relevant fixes in
  `LinuxSelfUpdateService`:
  - The server's SHA-256 hash is now mandatory; tarballs without an
    advertised hash are rejected instead of being accepted with a
    warning. Combined with the previous behaviour this had been an
    unverified-download path that could chain into the issue below.
  - `_extractTarGz` now validates every archive entry before delegating
    to `extractArchiveToDisk`. Entries whose canonicalised target
    escapes the staging directory (`../../etc/...`) are refused, and
    symbolic links inside the archive are refused outright.
  - The flock acquired in `claim()` switched from
    `FileLock.blockingExclusive` to `FileLock.exclusive` (non-blocking).
    Two concurrent self-updates now fail fast on the second instance
    instead of serialising launcher boots behind an in-progress
    multi-minute download.

## [0.1.0-beta.1] - 2026-05-08 - First Private Beta

First tagged build of the unofficial Kyber Linux Port. Distributed as a
self-installing AppImage to a closed group of testers; not for general
release. Source for this tag is GPLv3 - see `LICENSE`.

### Added
- `CHANGELOG.md` (this file) as the central change history for the Linux port.
- **Self-installing AppImage** - first-run desktop integration without a
  separate install script. The AppRun now sources a new
  `apprun-hooks/kyber-self-install.sh` before `linuxdeploy-plugin-gtk.sh`
  (so dialog tools load the system GTK, not the bundled one). On first
  start it asks via zenity/kdialog whether to register Kyber as an
  application and, on confirm, copies the AppImage to `~/Applications/`,
  extracts a stable copy for the qrc:// and nxm:// URL handlers, installs
  the hicolor icon set, writes the three `.desktop` entries, refreshes
  the desktop and icon caches, and registers the MIME handlers - all
  under `$HOME`, no sudo. A marker file at
  `~/.local/share/kyber-linuxport/.installed-version` (size+mtime of the
  AppImage) makes subsequent starts a fast no-op; on version updates the
  hook silently re-installs. A separate `.declined-version` marker
  remembers a "no" choice for the same AppImage so the dialog doesn't
  reappear on every launch. Set `KYBER_NO_AUTO_INSTALL=1` to skip the
  hook (CI / packaging contexts). `tools/install-appimage.sh` is still
  shipped as the manual fallback for headless or restricted setups.

### Changed
- SPDX license identifiers in self-authored files consolidated to
  `GPL-3.0-only` (previously inconsistent: `GPL-3.0-or-later` / `GPL-3.0`).
  Vendored cli_payload scripts retain their upstream `GPL-3.0-or-later`
  headers (the headers reflect the original ACowAdonis tarball license);
  the aggregate work is conveyed under `GPL-3.0-only`, which is a permitted
  choice within an `or-later` upstream.
- `NOTICE.md`: explicit aggregation-license clause and statement of
  the vendored-file header policy.
- Replaced proprietary fonts:
  - **Univers Next Pro Medium Condensed** (Linotype/Monotype, all rights
    reserved) → **Barlow Condensed Medium / MediumItalic** (SIL OFL 1.1,
    https://github.com/jpt/barlow). The `BattlefrontUI` family name in
    `pubspec.yaml` is retained, so no Dart code change was required.
  - **Aurebesh** by Pixel Sagas Foundry (proprietary "all rights reserved")
    → **Aurebesh Rodian** by AurekFonts (MIT,
    https://github.com/AurekFonts/Aurebesh_Rodian).
  - License files (`Barlow-OFL.txt`, `AurebeshRodian-LICENSE.txt`) are
    bundled alongside the font files as required by OFL §1 and MIT.

### Fixed
- Kyber-Module debug-console window ("`KYBER (2.0.0-beta8)`") opening on
  every game launch on Linux. Fix: the launcher now sets
  `KYBER_HIDE_CONSOLE=1` in the env map of the `kyber_cli` subprocess
  (`maxima_helper.dart`). Logs continue to be written to `kyber.log` -
  only the on-screen console is suppressed, matching the Windows GUI
  default.
- Console-window suppression made effective: empirical verification via
  `/proc/<bf2-pid>/environ` showed that the BF2 process inside the
  pressure-vessel container does NOT inherit Linux-side env vars (Dart
  `Process.start` environment, kyber_cli env, umu-wrapper `export` - none
  reach BF2). Workaround: `umu-wrapper.sh` now writes
  `KYBER_HIDE_CONSOLE=1` into the Wine registry under `HKCU\Environment`
  immediately before launching BF2. Wine seeds the Win32 PEB env from
  this registry key at process start, so Kyber.dll's `std::getenv` check
  in `Program.cpp:139` finally sees the variable.
- `wine.rs::run_wine_command` (in both Maxima submodules,
  `Kyber/ThirdParty/Maxima/` and `Kyber/CLI/ThirdParty/Maxima/`):
  detached stdin (`Stdio::null()`) and silenced stderr / stdout for
  silent invocations, so Wine no longer pops up a `wineconsole` for
  console-subsystem helpers like `wine-helper.exe`.
- **Mod download leading-slash bug on Linux** - every mod download
  failed with `PathNotFoundException: Cannot open file, path =
  'home/<user>/.local/share/kyber/mods/<mod>.zip.download'` (note the
  missing leading `/`). `download_orchestrator.dart:219-220` was
  prepending `/` to the absolute base path only on macOS to compensate
  for the `background_downloader` plugin stripping the leading slash
  when `BaseDirectory.root` is used; the same compensation is required
  on Linux. Fix: extend the conditional to
  `Platform.isMacOS || Platform.isLinux`. Windows, which uses drive-letter
  absolute paths (`C:\...`), continues to need no prefix.

### Compliance
- GPLv3 pre-release audit completed (mandatory items A1-A5 plus B1-B7).
- `linux_self_update_service.dart`: SPDX header added.
- `Launcher/rust/Cargo.toml` and `CLI/rust/Cargo.toml`: `license` field
  added.
- About dialog: `applicationLegalese` updated; a Kyber Linux Port entry
  registered via `LicenseRegistry.addLicense()`; source URL linked in
  About.
- `wine-helper.exe`: §6(b) written-offer documented in
  `Kyber/CLI/cli_payload/README.md` (request via GitHub Issues).
- Maxima submodule patches committed on `linux-port-patches` branches in
  both submodule trees, with `CHANGES.md` carrying the §5(a) modification
  notice.

### AppImage pipeline (initial distribution)
- `tools/install-appimage.sh` companion script: removes stale .desktop
  entries / icons from previous source-build and `.deb` installs, copies
  the AppImage to `~/Applications/`, extracts a static copy for stable URL
  handlers, writes three `.desktop` files (main launcher + qrc handler
  for EA login redirects + nxm handler for Nexus Mods downloads), refreshes
  the desktop and icon caches, and registers the qrc/nxm scheme defaults.
  Idempotent. Wine prefix at `~/.local/share/maxima/` is left untouched.
  `tools/uninstall-appimage.sh` reverses everything except the prefix.
- `tools/build-appimage.sh` recipe: assembles the AppDir from the Flutter
  release bundle, embeds the GPL `LICENSE`, `NOTICE.md`, `CHANGELOG.md`
  and a `usr/share/doc/kyber-bf2/source-url.txt` (GPLv3 §6(d)).
- Bundled `libpixbufloader-svg.so` + `librsvg-2.so.2` + `libxml2.so.2`
  manually because `linuxdeploy-plugin-gtk` skips them (they bring in
  large extra deps). Without the SVG loader GTK crashes on first attempt
  to render `image-missing.svg` from the system icon theme. The
  `loaders.cache` is regenerated post-copy with paths relative to
  `AppDir`.
- Post-linuxdeploy `patchelf --set-rpath '$ORIGIN/lib'` step on
  `usr/bin/kyber_launcher`: linuxdeploy rewrites the Flutter binary's
  RUNPATH to `$ORIGIN/../lib`, which breaks dynamic loading of bundle-local
  Flutter plugins (rhttp, media_kit, etc.) that the Dart side opens via
  `DynamicLibrary.open('libfoo.so')` by bare filename. Restoring
  `$ORIGIN/lib` keeps the Flutter convention while still letting the GTK
  system deps in `usr/lib/` resolve via the GTK libs' own NEEDED entries.
- Source tarball (`git archive --recurse-submodules`) attached as a
  release asset alongside the AppImage.

---

[0.1.0-beta.6]: https://github.com/simonlinuxcraft/kyber-linuxport-unofficial/compare/v0.1.0-beta.5.1...v0.1.0-beta.6
[0.1.0-beta.5.1]: https://github.com/simonlinuxcraft/kyber-linuxport-unofficial/compare/v0.1.0-beta.5...v0.1.0-beta.5.1
[0.1.0-beta.5]: https://github.com/simonlinuxcraft/kyber-linuxport-unofficial/compare/v0.1.0-beta.4...v0.1.0-beta.5
