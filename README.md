# MoM TTS Plugin

**MoM TTS** is an unofficial TTS audio plugin for the desktop version of **Mansions of Madness: Second Edition**.

The plugin adds pre-rendered voice audio to the game by playing prepared sound files when matching in-game text events appear. It is designed for the official application and supports the official scenarios/adventures included in the app.

This project does **not** generate speech in real time.
All voice lines are pre-baked and distributed as packaged audio files.

## Features

* TTS-style voice playback for in-game text events
* Pre-rendered audio files for supported official scenarios
* Language-based audio package structure
* Packed audio files
* BepInEx-based plugin for Windows
* Experimental macOS beta support

## Current Language Support

Currently available:

* German (`_de`)
* English (`_en`)

Other languages are currently not planned. If active development of this project stops at some point, the source code and/or required project information may be made available so that others can continue the work or add additional languages.

Tested with:

* **Mansions of Madness: Second Edition**
* Official Windows version
* **BepInEx 5.4.23.4**
* Unity runtime shown by the game log: **Unity 2022.3.62**
* Windows 64-bit game with Windows x86 BepInEx

Experimental support:

* Official macOS version through Steam
* macOS support is currently a beta and has not yet been fully tested

The plugin is made for the official app and the official scenarios/adventures. It is not guaranteed to work with modified versions of the game.

## Valkyrie Mod Support

A TTS version for the **Valkyrie** mod/tool is currently not planned.

This plugin is designed for the official Mansions of Madness application and is not guaranteed to work with Valkyrie.

## How to Use

### 1. Install Mansions of Madness

Install the official version of **Mansions of Madness: Second Edition**, for example through Steam.

Start the game once before installing BepInEx and the plugin, then close it again.

### 2. Install BepInEx

Do **not** use BepInEx 6 unless this plugin explicitly states support for it.

#### Windows

Download **BepInEx 5.4.23.4 or newer BepInEx 5.x x86** from the official BepInEx release page:

[Download BepInEx releases](https://github.com/BepInEx/BepInEx/releases)

Use the Windows x86 version. The Windows x64 version does not work with the current Windows game build.

Extract BepInEx into the Mansions of Madness game folder.

#### macOS beta

Install the BepInEx 5 build for macOS/Unix and extract it into the folder containing:

```text
Mansions of Madness.app
```

For the initial BepInEx setup, configure `run_bepinex.sh` for `Mansions of Madness.app`, make the script executable and configure Steam to launch the game through that script.

Official instructions:

* [Installing BepInEx on Mono Unity](https://docs.bepinex.dev/master/articles/user_guide/installation/unity_mono.html)
* [Running BepInEx through Steam](https://docs.bepinex.dev/master/articles/advanced/steam_interop.html)

This BepInEx setup is required only once. Installing MoMTTS and its language packages afterwards uses the same folder structure as on Windows.

### 3. Download the Plugin and Language Package

Download the latest plugin release from the GitHub **Releases** section.

You need:

* the plugin package for your platform
* at least one language package, for example German (`_de`)

The release packages already contain the correct folder structure.

### 4. Extract the Plugin and Sound Packages

Extract the plugin package and the desired language package directly into the Mansions of Madness game folder.

On Windows, this is the folder containing:

```text
Mansions of Madness.exe
```

On macOS, this is the folder containing:

```text
Mansions of Madness.app
```

The final structure is the same on both platforms:

```text
Mansions of Madness/
└─ BepInEx/
   └─ plugins/
      └─ MoMTTS/
         ├─ MoMTTS.dll
         ├─ NVorbis.Core.dll
         └─ tts/
            ├─ _de/
            │  ├─ localization_de.momtts
            │  ├─ scenario_escape_from_innsmouth_mad20_de.momtts
            │  ├─ scenario_cycle_of_eternity_mad20_de.momtts
            │  ├─ scenario_shattered_bonds_mad20_de.momtts
            │  ├─ scenario_rising_tide_mad20_de.momtts
            │  └─ ...
            └─ _en/
               ├─ localization_en.momtts
               └─ ...
```

### 5. Start the Game

#### Windows

Start Mansions of Madness normally through Steam.

#### macOS beta

Start Mansions of Madness through Steam using the BepInEx launch configuration created during the one-time BepInEx setup.

If everything is installed correctly, the plugin should load automatically and play the matching voice lines during the game.

## Audio Package Protection

The sound files are not distributed as loose audio files.
They are packaged and protected so that they are only intended to work with this plugin and the official Mansions of Madness application. This is meant to prevent direct casual extraction, redistribution, or reuse of the individual sound files outside the intended plugin environment.

The goal of this protection is also to avoid making game-related content available as a standalone audio archive. The audio packages are not meant to be used outside this plugin and are only useful together with the official Mansions of Madness application.

## Notes

This is an unofficial fan-made project.

It is not affiliated with, endorsed by, sponsored by, or approved by Fantasy Flight Games, Asmodee, or any other rights holder of Mansions of Madness.
Mansions of Madness and all related names, scenarios, texts, trademarks, and assets belong to their respective owners.

This plugin requires the official application to be useful and does not replace the original game.

Due to the way some in-game texts are structured, certain spoken lines may sound slightly awkward or less natural. This is especially noticeable in the English version with terms such as "right" and "left". Some texts use placeholders and must therefore be assembled from multiple separate audio files during playback.
