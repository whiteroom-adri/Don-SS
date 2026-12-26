# Don SS

A Minecraft screenshare tool for server staff. It looks for cheats in the open game, in files and in the traces left on the computer, then shows a report to read together.

**[Download the latest version](https://github.com/whiteroom-adri/Don-SS/releases)** for Windows 10 and 11 (64-bit) or Mac (macOS 13 or later).

![Report with example data](result.png)

## You need a code

Every check needs a code made by the staff of a server with a Don SS licence. It works once, within 15 minutes. Without a valid code the check does not start.

- **Players:** ask the staff who is checking you for the code.
- **Staff:** make codes on [don-ss.pages.dev](https://don-ss.pages.dev) with your licence key.

## How a check works

1. The player stays in game, connected to the server, and shares every screen.
2. They download Don SS and open it.
3. The staff makes a code, the player types it and presses *Accept and start*.
4. The check usually takes one to two and a half minutes. The game must stay open.
5. The report is saved on the player's computer. The staff checks that it shows the code just given, and drags the file onto their own Don SS to know whether someone altered it.

## Opening it the first time

It is not signed with a paid certificate, so the system shows a warning.

- **Windows:** *More info*, then *Run anyway*, then *Yes* to the administrator prompt.
- **Mac:** unzip it and open **Don SS**. When macOS blocks it, go to *System Settings*, *Privacy & Security*, *Open Anyway*. To see every trace, also enable it in *Full Disk Access* and reopen it.

## What it reads and what it sends

It only reads: it does not change or delete files. It looks at Minecraft while it is open, mods, programs, archives, scripts and logs, traces of programs run and deleted files, and a list of cheat sites in the browser history. The full list is on its first screen, under *What it reads, in detail*.

| Sent to | What |
|---|---|
| Licence server | the code, the version of Don SS, Windows or Mac |
| Modrinth | fingerprints of the mods and mod ids, only if the option is on |

The report is not sent anywhere: the player decides whether to share it.

## Limits

- No tool finds everything, and an empty report does not prove that a computer is clean. Always watch the live screen too.
- What appears under *To check* is a clue, not proof.
- Version 4.0 is a beta: tested on a Mac, compiled for Windows but not run there yet.

## Check your download

| File | SHA-256 |
|---|---|
| `DonSS.exe` | `b1ccd7fdffa659b2de7759c5e7317d52734e7ad14909ce5748e250c293cabdf2` |
| `DonSS-mac.zip` | `ee0bda35287dbf9b5d5ccbbabaa0937302e8580e5dd9fee35c8cefe81ed348c3` |

Download it only from this page. The source code is not public. All rights reserved.
