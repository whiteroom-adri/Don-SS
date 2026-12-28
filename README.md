# Don SS

A Minecraft screenshare tool for server staff. It looks for cheats in the open game, in files and in the traces left on the computer, then shows a report to read together.

**[Download the latest version](https://github.com/whiteroom-adri/Don-SS/releases/latest)** for Windows 10 and 11 (64-bit) or Mac (macOS 13 or later).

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

## Updates

From version 5.0 Don SS looks for a newer version when it opens and shows *Update and restart*. It never updates on its own or during a check. It accepts only files listed in `update.txt`, which is signed. Older versions must be replaced by hand.

## What it reads and what it sends

It only reads: it does not change or delete files. It looks at Minecraft while it is open (from version 4.6 on Windows, as soon as Don SS is opened), mods, programs, archives, scripts and logs, traces of programs run and deleted files, and a list of cheat sites in the browser history. The full list is on its first screen, under *What it reads, in detail*.

| Sent to | What |
|---|---|
| GitHub | from version 5.0, when the window opens: a request for the list of versions, with nothing about the player or the PC |
| Licence server | the code, the version of Don SS, Windows or Mac |
| Modrinth | fingerprints of the mods and mod ids, only if the option is on |
| VirusTotal | the fingerprint of one file, only when someone presses its button in the report |

The report is not sent anywhere: the player decides whether to share it.

## Limits

- No tool finds everything, and an empty report does not prove that a computer is clean. Always watch the live screen too.
- What appears under *To check* is a clue, not proof.
- Version 4.3 was run on Windows 11 in a virtual machine and on one real gaming PC. The checks on screens and the TPM chip were only tried with made-up data.
- Versions 4.4, 4.5, 4.6, 4.7, 4.9, 5.0 and 5.1 are betas. 4.7, 4.9 and 5.0 were run on a real Windows PC, 5.1 not yet.
- Cheats on a second PC or on a DMA card do not open the game, so they are much harder to find.

## Check your download

| Version | File | SHA-256 |
|---|---|---|
| 4.3 | `DonSS.exe` | `6507b0a9fb65b7c8ca924702b46161ed179c979a7a5e4fa1f51a831af982e607` |
| 4.3 | `DonSS-mac.zip` | `72e83c208f5df07b92e8a533237c89e7bdd8348d4b594edd835d826b34c7706c` |
| 4.4 beta | `DonSS.exe` | `645d9a3385641f216aed22cade1c382889da75b12d9196dfb48c883a3cd6b2c4` |
| 4.4 beta | `DonSS-mac.zip` | `1c788d4de347c70901c22a2f0f76e7eb0b71e2ca78199a3c9931dcb3a85a52ad` |
| 4.5 beta | `DonSS.exe` | `dd3e493e81cdc4aaf140be244f4d53edda8f730972e6eeabff72f237e1510772` |
| 4.5 beta | `DonSS-mac.zip` | `99ef209bec8bab287e2a1793c60ffd605cc70ad6727eceaaac8c6b8a0816710a` |
| 4.6 beta | `DonSS.exe` | `66ac36469f726230484d693e9764fd1bca46b31481801688fbc6500788ef5341` |
| 4.6 beta | `DonSS-mac.zip` | `b371eff73c18ea534083ba2cdfdad3f7de48088e3f30b4906d63c4912f767159` |
| 4.7 beta | `DonSS.exe` | `e71ef007e46ee282f34fe786430787208040666b0b548190f935272f8b7d95f9` |
| 4.7 beta | `DonSS-mac.zip` | `4ff7314b5718b0fc66fce50fb8196f07e6f3834c45cb3879834ac15dd02c909b` |
| 4.9 beta | `DonSS.exe` | `7b18de9535419b6a174664aa25257de54fdc42eaf487ef00db2d40431b48090f` |
| 4.9 beta | `DonSS-mac.zip` | `54b4450b53156008b03016bcfd29d69ce99908981e59e8e9d2bca99431fb68db` |
| 5.0 beta | `DonSS.exe` | `7751e5e565b9fdc59803910cfc5b2f859fa4ab75b94064c15b8e9c6d3db27675` |
| 5.0 beta | `DonSS-mac.zip` | `1d9295807e13edd7471042569481f88d7db14809ab250324f0693ab81ebc2216` |
| 5.1 beta | `DonSS.exe` | `2cba64dd4ec5cdea2934c286324ea0d378a49cb2d2c6f54305c54e87c7a82872` |
| 5.1 beta | `DonSS-mac.zip` | `288efcdbf414ad1162736bcdcddb608a533e95b1dbb46375f8482efdd402324b` |

Download it only from this page. The source code is not public. All rights reserved.
