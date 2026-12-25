# MK64 Restored OST Mod v1.0.0

A restored-soundtrack mod project for **Mario Kart 64: Recompiled v1.0.0**, targeting **Mac (Apple Silicon and Intel)** and **Windows x64**.

> **Private testing download available below.** The mod now identifies itself in-game as **MK64 Restored OST Mod v1.0.0** and includes the supplied cover. This is the renamed v0.2.2 testing build, with the same playback and timing behavior—not a completed seamless-looping soundtrack. The repository remains private; no public GitHub Release has been published.

> **This is NOT the final build.** This mod is still in development and may contain bugs or unfinished features. Future updates are planned to fix bugs, make changes, and improve the mod.

## Download

### [Download MK64 Restored OST Mod v1.0.0 ZIP](https://github.com/bowtiey/MK64-Restored-OST-Mod/blob/main/downloads/MK64_Restored_OST_Mod_v1.0.0.zip)

The link opens the ZIP's GitHub file page. While signed in to an account with repository access, use **Download raw file** (the downward-arrow download control) to save the ZIP. GitHub's raw-file server returned a 503 error during testing; if that happens again, retry later. Opening this page is not a guarantee that the raw-file service has recovered.

The supplied ZIP contains **Mac and Windows folders**, each with the actual `.nrm` and matching companion, plus source files. **It does not contain the FLAC recordings or the `mk64_restored_music` folder.** Keep your existing soundtrack folder; this download alone is not a complete first-time installation.

Extract the ZIP, open the folder for your operating system, and copy its `.nrm` and companion directly into `mods`, replacing earlier versions. Keep `mk64_restored_music` beside them. The ZIP's older bundled instructions still mention v0.2.2 / Expanded Beta; use the updated name and instructions on this page.

Repository access is required while this page is private.

## Credits

**Mod made by [bowtiey](https://github.com/bowtiey).**

### Remastered music by Clouu

**The remastered songs are by Clouu, not the creator of this mod.** This project integrates Clouu’s recordings into Mario Kart 64: Recompiled; it does not claim authorship of the remastered music.

- [Clouu’s YouTube channel](https://www.youtube.com/@CloouMusic)
- [Mario Kart 64 remasterings playlist](https://youtube.com/playlist?list=PLjgYLlBR8GBW5wRRuXleh7oIuiEMPDR_l&si=CuL8XQrvbuGIqYyU)

Please support and credit Clouu for the remastered soundtrack. This credit does not imply endorsement or permission to redistribute the recordings.

## About the mod

The mod plays restored FLAC recordings in response to the game's music requests, through the game's existing audio output. It is designed to preserve sound effects, game-controlled music changes, fades and pause behavior.

The current testing build has **32 candidate recording mappings** covering menus, race music, starting-line and final-lap cues, all three finish themes, results, Star Power, and selected ceremony/ending music. The supplied soundtrack set contains **35 unchanged FLAC recordings**; three remain unassigned.

### Requested timing changes

- The three restored finish themes wait **one second** after their cue reaches the audio output. Pausing freezes that delay.
- Winning and losing results target **one second earlier**, by shortening an eligible final finish-script wait for a result the game already queued.
- Short waits cap the advance; incompatible or looping scripts are left unchanged. This can cut off the finish recording's tail.
- These adjustments have automated coverage but still need in-game timing confirmation.

## What you need

- Your own working installation of **Mario Kart 64: Recompiled v1.0.0** and the original game required by that project.
- The mod's **`.nrm`** file.
- The matching native companion: **`mk64_restored_audio.dylib`** on Mac or **`mk64_restored_audio.dll`** on Windows.
- The **`mk64_restored_music`** folder containing the supplied FLAC files.

**The `.nrm` alone is not a complete installation.** No game ROM or game executable is provided by this project.

## Installation

**Both platforms:** this ZIP contains the mod and companion files, but **no soundtrack files**. You must already have the `mk64_restored_music` folder containing the required FLAC recordings. Keep it unchanged. Fully quit the game and remove or disable older Restored Music NRMs before installing; do not enable two versions together.

### macOS — Apple Silicon and Intel

1. Download and extract the ZIP, then open **MK64 Restored OST Mod v1.0.0 → Mac**.
2. Copy **`MK64_Restored_OST_Mod_v1.0.0.nrm`** and **`mk64_restored_audio.dylib`** directly into the game's actual `mods` folder, replacing earlier versions. Do not copy the enclosing Mac folder into `mods`.
3. Keep your existing **`mk64_restored_music`** folder directly beside these two files.
4. Start the game and enable **MK64 Restored OST Mod v1.0.0**.

**macOS security warning:** macOS may block the downloaded companion because it is not Apple-notarized. If macOS shows a blocked-file warning, only approve it if you trust this download:

1. After the warning appears, open **Apple menu → System Settings → Privacy & Security**.
2. Scroll to **Security**. Look for the warning about the blocked file, and choose **Open Anyway** if available.
3. Confirm the prompt and authenticate if requested, then fully quit and reopen the game. Apple says this option is available for about an hour after the attempt. See [Apple's security-override instructions](https://support.apple.com/guide/mac-help/open-an-app-by-overriding-security-settings-mh40617/mac).

A companion-library loading error does not always produce an **Open Anyway** button. If no button appears, first confirm the `.dylib` is directly beside the NRM. For a trusted file, use the specific-file quarantine steps under Troubleshooting below. Do not disable Gatekeeper or bypass a warning that identifies malware.

```text
mods/
  MK64_Restored_OST_Mod_v1.0.0.nrm
  mk64_restored_audio.dylib
  mk64_restored_music/
    ...required FLAC recordings...
```

### Windows — x64

1. Download and extract the ZIP, then open **MK64 Restored OST Mod v1.0.0 → Windows**.
2. Copy **`MK64_Restored_OST_Mod_v1.0.0.nrm`** and **`mk64_restored_audio.dll`** directly into the game's actual `mods` folder, replacing earlier versions. Do not copy the enclosing Windows folder into `mods`.
3. Keep your existing **`mk64_restored_music`** folder directly beside these two files.
4. If Windows blocks this trusted DLL, right-click it → **Properties** → select **Unblock**, if shown → **Apply**. Do not disable antivirus.
5. Fully restart the game and enable **MK64 Restored OST Mod v1.0.0**.

```text
mods/
  MK64_Restored_OST_Mod_v1.0.0.nrm
  mk64_restored_audio.dll
  mk64_restored_music/
    ...required FLAC recordings...
```

Using the game's Install Mods button may copy only the `.nrm`; place the companion and soundtrack folder yourself. Neither platform can play restored music with the NRM alone.

### Updating from an earlier test

Keep the existing `mk64_restored_music` folder. Replace the old `.nrm` and matching companion with the update's files, then fully restart the game. Small timing-update packages do not contain the soundtrack files and are not suitable as a first installation. The v1.0.0 naming/cover revision uses the same companion as v0.2.1/v0.2.2; users already on either version can replace only the `.nrm`.

## Troubleshooting

**Failed to load mod library:** check that the correct companion for your operating system is directly beside the `.nrm`, not inside another folder. Restart the game after fixing placement.

**Mac blocks a trusted downloaded companion:** remove quarantine only from that specific file. In Terminal, type `xattr -d com.apple.quarantine `, drag `mk64_restored_audio.dylib` into Terminal to supply its real path, then press Return. “Attribute not found” means it has no quarantine attribute. Do not disable Gatekeeper or remove quarantine from unrelated files.

**Windows blocks the companion:** if its Properties window shows **Unblock**, select it and Apply for the trusted file. Do not disable antivirus.

## Known limitations and testing status

- **Seamless restored looping is not implemented.** Recordings play once; if the game sequence remains active at the recording's end, original music resumes. The handoff may be audible.
- The two combined Awards Ceremony recordings and **What a Pity!** are preserved but unassigned.
- Four supplied fast race variants are mapped. Courses without a supplied fast variant retain original final-lap race music.
- Expanded mappings and transitions still need systematic in-game checks. User testing has reported expanded finish/results timing issues; the latest corrections have not yet been confirmed in-game.
- The one-track Starting Line prototype was reported working on Mac and Windows. Mac countdown sounds and normal race-music handoff were confirmed.
- The latest build passed **14 Python tests and the C game-hook test**. Tests cover decoding, finish delay, queued results advance, pause, restart, sound-effect isolation and fallback. Native companions were cross-compiled and checked; that is not a substitute for platform gameplay testing.
- Linux delivery is not currently planned.

## Framework credits and recording permissions

Built using the official **MK64 Recomp Mod Template**, **RecompModTool**, and **dr_flac**, with the corresponding third-party notices retained in the source package.

- [Mario Kart 64: Recompiled](https://github.com/sonicdcer/MarioKart64Recomp)
- [MK64 Recomp Mod Template](https://github.com/sonicdcer/MK64RecompModTemplate)
- [N64Recomp / RecompModTool](https://github.com/N64Recomp/N64Recomp)

The remastered recording creator is credited above as Clouu. Permission to redistribute the restored soundtrack must still be confirmed before any soundtrack package is made public. No recording license is asserted here. This project is unofficial and is not affiliated with Nintendo.

## Planned public release

Before publication: confirm the latest in-game timing, complete creator credits and redistribution permissions, and prepare full Mac/Windows installation packages with consistent release naming. Inclusion on the MK64 Recomp mods page requires a separate registry submission and maintainer approval; this repository is not listed there yet.
