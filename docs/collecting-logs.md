# Collecting logs for a bug report

Reproduce the problem once before you report it.

## The SUPPORT tab

The launcher has a SUPPORT tab, called BUG REPORT up to 7.0.10. It opens on
DIAGNOSE, an experimental page with a few read-only checks. ADD TO BUG REPORT
there puts the check results into the report. Switch to BUG REPORT at the
top, pick the area, describe what happened and leave the logs ticked.

- SEND REPORT opens an issue here. The first time it shows a code to enter
  at github.com/login/device, on your phone or any browser.
- COPY REPORT puts the same text on the clipboard if you have no GitHub
  account. Paste it where you ask for help.
- SAVE ZIP exports the full logs, debug lines included.

Tokens, account IDs, mail addresses and your user name are removed from all
three. Keep an eye on the issue afterwards, questions and fixes are posted
there.

If debug logs are off, the tab says so. Turn them on, reproduce the problem
again and then send the report.

## By hand

If the launcher does not start far enough to use the tab, grab these files.

### 1. Launcher log

```
~/.local/share/kyber/launcher/log.txt
```

The raw file contains your EA `access_token` in plain text. Don't post it in
a public channel or issue. Send it privately, or delete every line that
contains `access_token=` first.

A file written by 7.0.11 or older can also contain your Nexus Mods API key,
if you connected Nexus Mods in the launcher. Delete every line that contains
`api_key` or `connection_token` as well. The launcher removes the key from
the file at its next start from 7.0.12 on.

### 2. Game start log

```
~/.local/share/maxima/wine/last-game-launch.log
```

The Proton/Wine output of the last game start. It is overwritten on every
start, so copy it right after the failed attempt.

### 3. PID log

```
~/.local/share/maxima/wine/pid-diag.log
```

Only there if the launcher could not find the running game. It lists the Wine
processes at that moment. Every failed search overwrites it, so copy it right
away. The file is not redacted. It can contain your user name in paths.

### 4. Kyber game logs

The newest `kyber_*.log` from the BF2 Wine prefix:

- Steam copy of BF2:
  `<SteamLibrary>/steamapps/compatdata/1237950/pfx/drive_c/users/steamuser/AppData/Roaming/ArmchairDevelopers/Kyber/Logs`
- EA app copy:
  `~/.local/share/maxima/wine/prefix/drive_c/users/steamuser/AppData/Roaming/ArmchairDevelopers/Kyber/Logs`

If the folder is missing or empty, the game never got far enough to load
Kyber. That is useful to know too.

### 5. System info

Say which distro you use, whether BF2 is the Steam or EA app copy and which
Proton build is set.
