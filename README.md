# MK64 Restored OST Mod v1.0.0

A restored-soundtrack mod project for **Mario Kart 64: Recompiled v1.0.0**, targeting **Mac (Apple Silicon and Intel)** and **Windows x64**.

> **Private testing download available below.** The mod now identifies itself in-game as **MK64 Restored OST Mod v1.0.0** and includes the supplied cover. This is the renamed v0.2.2 testing build, with the same playback and timing behavior—not a completed seamless-looping soundtrack. The repository remains private; no public GitHub Release has been published.

## Download

### [Download MK64 Restored OST Mod v1.0.0 ZIP](https://github.com/bowtiey/MK64-Restored-OST-Mod/raw/refs/heads/main/downloads/MK64_Restored_OST_Mod_v1.0.0.zip)

The supplied ZIP contains **Mac and Windows folders**, each with the actual `.nrm` and matching companion, plus source files. **It does not contain the FLAC recordings or the `mk64_restored_music` folder.** Keep your existing soundtrack folder; this download alone is not a complete first-time installation.

Extract the ZIP, open the folder for your operating system, and copy its `.nrm` and companion directly into `mods`, replacing earlier versions. Keep `mk64_restored_music` beside them. The ZIP's older bundled instructions still mention v0.2.2 / Expanded Beta; use the updated name and instructions on this page.

Repository access is required while this page is private.

## Music credits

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

## Installation (current testing build)

1. Fully quit the game.
2. Remove or disable earlier Restored Music mods, including the Starting Line Prototype. Do not run multiple versions together.
3. Extract the package and select the files for your operating system.
4. Put the `.nrm`, matching companion, and the whole `mk64_restored_music` folder directly into the game's actual `mods` folder, as shown below.
5. Do **not** put their enclosing package folder into `mods`. The `.nrm` and companion must be side by side.
6. Reopen the game and enable **MK64 Restored OST Mod v1.0.0**.

```text
mods/
  MK64_Restored_OST_Mod_v1.0.0.nrm
  mk64_restored_audio.dylib       # Mac; use .dll on Windows instead
  mk64_restored_music/
    01 - Main Theme.flac
    ...the supplied soundtrack files...
```

Using the game's Install Mods button may copy only the `.nrm`; place the companion and soundtrack folder yourself.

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

## Credits and recording permissions

Built using the official **MK64 Recomp Mod Template**, **RecompModTool**, and **dr_flac**, with the corresponding third-party notices retained in the source package.

- [Mario Kart 64: Recompiled](https://github.com/sonicdcer/MarioKart64Recomp)
- [MK64 Recomp Mod Template](https://github.com/sonicdcer/MK64RecompModTemplate)
- [N64Recomp / RecompModTool](https://github.com/N64Recomp/N64Recomp)

The remastered recording creator is credited above as Clouu. Permission to redistribute the restored soundtrack must still be confirmed before any soundtrack package is made public. No recording license is asserted here. This project is unofficial and is not affiliated with Nintendo.

## Planned public release

Before publication: confirm the latest in-game timing, complete creator credits and redistribution permissions, and prepare full Mac/Windows installation packages with consistent release naming. Inclusion on the MK64 Recomp mods page requires a separate registry submission and maintainer approval; this repository is not listed there yet.
