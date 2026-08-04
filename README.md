# MoM TTS Plugin

**MoM TTS** is an unofficial TTS audio plugin for the desktop version of **Mansions of Madness: Second Edition**.

The plugin adds pre-rendered voice audio to the game by playing prepared sound files when matching in-game text events appear. It is designed for the official application and supports the official scenarios/adventures included in the app.

This project does **not** generate speech in real time. All voice lines are pre-baked and distributed as packaged audio files.

## Features

* TTS-style voice playback for in-game text events
* Pre-rendered audio files for supported official scenarios
* German and English voice packages
* Language-based audio package structure
* Packed audio files
* BepInEx-based plugin
* Windows support
* Experimental macOS beta support

## Current Language Support

Currently available:

* German (`_de`)
* English (`_en`)

Other languages are currently not planned. If active development of this project stops at some point, the source code and/or required project information may be made available so that others can continue the work or add additional languages.

## Platform Support

### Tested

* Official Windows version through Steam
* BepInEx 5.4.23.4
* Unity runtime shown by the game log: **Unity 2022.3.62**
* Windows game build using Windows x86 BepInEx

### Experimental

* Official macOS version through Steam
* macOS support is currently a beta and has not yet been fully tested

The plugin is made for the official app and the official scenarios/adventures. It is not guaranteed to work with modified versions of the game.

## Valkyrie Mod Support

A TTS version for the **Valkyrie** mod/tool is currently not planned.

This plugin is designed for the official Mansions of Madness application and is not guaranteed to work with Valkyrie.

## Installation

### 1. Install Mansions of Madness

Install the official version of **Mansions of Madness: Second Edition**, for example through Steam.

Start the game once before installing BepInEx and MoMTTS, then close it again.

### 2. Download BepInEx

Download **BepInEx 5.4.23.5** from the official BepInEx release page:

[Download BepInEx releases](https://github.com/BepInEx/BepInEx/releases)

Do **not** use BepInEx 6 unless this plugin explicitly states support for it.

Choose the package matching your platform:

* **Windows:** Use the **Windows x86** package. The Windows x64 package does not work with the current Windows game build.
* **macOS beta:** Use the **macOS x64** package.
* **Linux through Proton:** Use the **Windows x86** package, not the native Linux package. Linux/Proton support is currently untested.

Extract BepInEx directly into the Mansions of Madness game folder.

On Windows, this is the folder containing:

```text
Mansions of Madness.exe
```

On macOS, this is the folder containing:

```text
Mansions of Madness.app
```

### 3. Complete the BepInEx Setup

#### Windows

Start Mansions of Madness normally through Steam once. BepInEx should create its configuration and log files automatically.

#### macOS beta

The macOS version requires a one-time BepInEx start configuration:

1. Make `run_bepinex.sh` executable.
2. Configure Steam to launch the game through `run_bepinex.sh`.
3. Start the game once through Steam so BepInEx can create its files.

Official BepInEx instructions:

* [Installing BepInEx on Mono Unity](https://docs.bepinex.dev/master/articles/user_guide/installation/unity_mono.html)
* [Running BepInEx through Steam](https://docs.bepinex.dev/master/articles/advanced/steam_interop.html)

This additional setup is required only once. MoMTTS itself uses the same folder structure as on Windows.

#### Linux through Proton

Configure the Steam launch options with the BepInEx DLL override:

```text
WINEDLLOVERRIDES="winhttp.dll=n,b" %command%
```

Linux/Proton support is currently experimental and has not yet been tested.

### 4. Download MoMTTS

Open the GitHub **Releases** section and download:

* the MoMTTS plugin package for your platform
* at least one language package, such as German (`_de`) or English (`_en`)

The release archives already contain the correct folder structure. Do not move the individual files manually.

### 5. Extract the Plugin and Language Packages

Extract the plugin archive and all desired language-package archives directly into the Mansions of Madness game folder.

Allow the archives to merge with the existing `BepInEx` folder.

The final structure should look like this on every supported platform:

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

### 6. Start the Game

Start Mansions of Madness through Steam.

On macOS, keep the BepInEx launch option configured in Steam.

If everything is installed correctly, the plugin should load automatically and play the matching voice lines during the game.

## Audio Package Protection

The sound files are not distributed as loose audio files. They are packaged and protected so that they are only intended to work with this plugin and the official Mansions of Madness application. This is meant to prevent direct casual extraction, redistribution, or reuse of the individual sound files outside the intended plugin environment.

The goal of this protection is also to avoid making game-related content available as a standalone audio archive. The audio packages are not meant to be used outside this plugin and are only useful together with the official Mansions of Madness application.

## Notes

This is an unofficial fan-made project.

It is not affiliated with, endorsed by, sponsored by, or approved by Fantasy Flight Games, Asmodee, or any other rights holder of Mansions of Madness. Mansions of Madness and all related names, scenarios, texts, trademarks, and assets belong to their respective owners.

This plugin requires the official application to be useful and does not replace the original game.

Due to the way some in-game texts are structured, certain spoken lines may sound slightly awkward or less natural. This is especially noticeable in the English version with terms such as "right" and "left". Some texts use placeholders and must therefore be assembled from multiple separate audio files during playback.
