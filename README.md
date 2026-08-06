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
* macOS support through an Apple-Silicon workaround
* Experimental Linux/Proton support
* Experimental Voice changer e.g. change Voice-Speed, hall etc. (Press F8)

## Current Language Support

Currently available:

* German (`_de`)
* English (`_en`)

Other languages are currently not planned. If active development of this project stops at some point, the source code and/or required project information may be made available so that others can continue the work or add additional languages.

## Platform Support

### Windows

Tested with:

* Official Windows version through Steam
* BepInEx 5.x for Windows x86
* Unity runtime shown by the game log: **Unity 2022.3.62**

### macOS

MoMTTS has been confirmed to work with the official Steam version on an **Apple-Silicon Mac**.

The plugin itself works without special changes. However, the current BepInEx 5 setup is complicated on Apple Silicon because:

* the game must be locally re-signed to allow Doorstop injection;
* BepInEx must run through the `x86_64` part of the game under Rosetta;
* one BepInEx runtime-patch option must be disabled.

A tested installation guide is included below.

### Linux

Linux/Proton support is experimental and has not yet been tested.

The plugin is made for the official app and the official scenarios/adventures. It is not guaranteed to work with modified versions of the game.

## Valkyrie Mod Support

A TTS version for the **Valkyrie** mod/tool is currently not planned.

This plugin is designed for the official Mansions of Madness application and is not guaranteed to work with Valkyrie.

# Installation

## Windows

Thankfully, this one is easy:

1. Install **Mansions of Madness: Second Edition** through Steam and start it once.
2. Download **BepInEx 5.x for Windows x86** from the [official BepInEx releases](https://github.com/BepInEx/BepInEx/releases).
3. Extract BepInEx into the game folder containing `Mansions of Madness.exe`.
4. Start the game once so BepInEx creates its folders and configuration.
5. Download the MoMTTS plugin package and at least one language package from this repository's **Releases** section.
6. Extract both archives directly into the game folder and allow the existing `BepInEx` folders to merge.
7. Start the game. Done.

Do **not** use the Windows x64 package or BepInEx 6.

## macOS

You can actually just follow the [official BepInEx guide](https://docs.bepinex.dev/master/articles/user_guide/installation/unity_mono.html), since the TTS plugin itself has nothing to do with the complicated BepInEx setup.

If you still need a step-by-step guide that has been proven to work on an Apple-Silicon Mac:

<details>
<summary><strong>Show the tested Apple-Silicon installation guide — Oh boy... okay, here we go.</strong></summary>

This setup was successfully tested on an Apple-Silicon Mac using:

* the official macOS Steam version of *Mansions of Madness: Second Edition*;
* BepInEx 5.4.23.5 for macOS;
* the experimental macOS MoMTTS package;
* Rosetta and the `x86_64` part of the universal game application.

> **Important:** The complicated part is BepInEx on Apple Silicon, not MoMTTS itself.

### 1. Install and start the game once

Install the official macOS Steam version and start it once without mods.

Then close the game.

### 2. Open the game folder

In Steam, open the local files for Mansions of Madness.

The standard folder is:

```text
~/Library/Application Support/Steam/steamapps/common/Mansions of Madness
```

Open Terminal and change to that folder:

```bash
cd "$HOME/Library/Application Support/Steam/steamapps/common/Mansions of Madness"
```

When a different Steam library is used, replace the path accordingly.

The folder must contain:

```text
Mansions of Madness.app
```

### 3. Install BepInEx

Download **BepInEx 5.4.23.5 for macOS** from the [official BepInEx releases](https://github.com/BepInEx/BepInEx/releases).

Do not use:

* BepInEx 6;
* a Windows package;
* an IL2CPP package;
* a mixture of files from different BepInEx versions.

Extract the archive directly into the folder containing `Mansions of Madness.app`.

The structure should include:

```text
Mansions of Madness/
├── Mansions of Madness.app
├── run_bepinex.sh
├── libdoorstop.dylib
└── BepInEx/
    └── core/
```

BepInEx belongs **next to** the `.app`, not inside its `Contents` folder.

### 4. Configure the BepInEx start script

Open `run_bepinex.sh` in a text editor and change:

```bash
executable_name=""
```

to:

```bash
executable_name="Mansions of Madness.app"
```

Then run:

```bash
chmod u+x run_bepinex.sh

xattr -dr com.apple.quarantine \
  run_bepinex.sh \
  libdoorstop.dylib \
  BepInEx \
  2>/dev/null || true
```

### 5. Create a backup of the game app

This workaround changes the local code signature of the game application.

Create a backup first:

```bash
APP="$PWD/Mansions of Madness.app"

ditto \
  "$APP" \
  "$PWD/Mansions of Madness.backup.app"
```

The backup requires additional disk space but makes recovery easy.

### 6. Add the required Doorstop entitlement

The game uses Apple's Hardened Runtime. Doorstop requires permission to use `DYLD_INSERT_LIBRARIES`.

Run:

```bash
APP="$PWD/Mansions of Madness.app"
BIN="$APP/Contents/MacOS/Mansions of Madness Second Edition"
ENT="/tmp/mom-bepinex-entitlements.plist"

codesign -d --entitlements :- "$BIN" 2>/dev/null > "$ENT"

plutil -lint "$ENT"
```

Add the missing entitlement while keeping the existing ones:

```bash
/usr/libexec/PlistBuddy \
  -c "Add :com.apple.security.cs.allow-dyld-environment-variables bool true" \
  "$ENT" 2>/dev/null \
|| /usr/libexec/PlistBuddy \
  -c "Set :com.apple.security.cs.allow-dyld-environment-variables true" \
  "$ENT"
```

Remove possible quarantine attributes:

```bash
xattr -dr com.apple.quarantine \
  "$APP" \
  libdoorstop.dylib \
  BepInEx \
  run_bepinex.sh \
  2>/dev/null || true
```

Locally re-sign the application:

```bash
codesign \
  --force \
  --sign - \
  --options runtime \
  --entitlements "$ENT" \
  "$APP"
```

Verify the signature:

```bash
codesign --verify --deep --strict --verbose=2 "$APP"
```

Expected messages include:

```text
valid on disk
satisfies its Designated Requirement
```

If signing fails because of nested Unity components, use this fallback:

```bash
codesign \
  --force \
  --deep \
  --sign - \
  --options runtime \
  --entitlements "$ENT" \
  "$APP"
```

Then verify the signature again.

### 7. Check or install Rosetta

BepInEx currently needs the game to run as `x86_64` on Apple Silicon.

Test Rosetta:

```bash
/usr/bin/arch -x86_64 /usr/bin/uname -m
```

Expected output:

```text
x86_64
```

If macOS reports `Bad CPU type in executable`, install Rosetta:

```bash
softwareupdate --install-rosetta --agree-to-license
```

### 8. Create the permanent x64 launcher

The normal `run_bepinex.sh` may start the native ARM64 part of the game. Create a separate launcher that always starts the entire game and BepInEx as `x86_64`.

Run this complete block from the game folder:

```bash
cat > run_mom_bepinex_x64.sh <<'SH'
#!/bin/bash

set -e

cd "$(dirname "$0")"

APP="$PWD/Mansions of Madness.app"
BIN="$APP/Contents/MacOS/Mansions of Madness Second Edition"
DOORSTOP="$PWD/libdoorstop.dylib"
PRELOADER="$PWD/BepInEx/core/BepInEx.Preloader.dll"

if [[ ! -f "$BIN" ]]; then
    echo "Error: Game binary not found:"
    echo "$BIN"
    exit 1
fi

if [[ ! -f "$DOORSTOP" ]]; then
    echo "Error: libdoorstop.dylib not found:"
    echo "$DOORSTOP"
    exit 1
fi

if [[ ! -f "$PRELOADER" ]]; then
    echo "Error: BepInEx.Preloader.dll not found:"
    echo "$PRELOADER"
    exit 1
fi

exec /usr/bin/arch -x86_64 \
    -e DOORSTOP_ENABLED=1 \
    -e DOORSTOP_IGNORE_DISABLED_ENV=1 \
    -e DOORSTOP_TARGET_ASSEMBLY="$PRELOADER" \
    -e DYLD_INSERT_LIBRARIES="$DOORSTOP" \
    "$BIN" "$@"
SH

chmod +x run_mom_bepinex_x64.sh
```

### 9. Start BepInEx once

Run:

```bash
./run_mom_bepinex_x64.sh
```

The first start may still stop in the BepInEx preloader. It should nevertheless create:

```text
BepInEx/config/BepInEx.cfg
```

Close the game if necessary.

### 10. Disable the problematic BepInEx runtime patches

Back up the configuration:

```bash
cp \
  BepInEx/config/BepInEx.cfg \
  BepInEx/config/BepInEx.cfg.backup
```

Change the setting:

```bash
sed -i '' \
  's/^ApplyRuntimePatches = true$/ApplyRuntimePatches = false/' \
  BepInEx/config/BepInEx.cfg
```

Verify it:

```bash
grep -A8 '^\[Preloader\]' BepInEx/config/BepInEx.cfg
```

Expected value:

```ini
[Preloader]

ApplyRuntimePatches = false
```

### 11. Test BepInEx without MoMTTS

Run the x64 launcher again:

```bash
./run_mom_bepinex_x64.sh
```

Wait until the main menu appears, then close the game normally.

A successful BepInEx start should create:

```text
BepInEx/config/BepInEx.cfg
BepInEx/LogOutput.log
```

Depending on the BepInEx build, the log may instead be named:

```text
BepInEx/LogOutput.txt
```

Typical successful log lines include:

```text
Chainloader initialized
Chainloader startup complete
```

### 12. Install MoMTTS and a language package

Download from this repository's **Releases** section:

1. `MoMTTS_Plugin_v0.28_Mac_Beta.zip`
2. at least one language package, such as German or English

Extract both archives directly into the folder containing `Mansions of Madness.app`.

Allow the archives to merge with the existing `BepInEx` folder.

The final structure should look like this:

```text
Mansions of Madness/
└── BepInEx/
    └── plugins/
        └── MoMTTS/
            ├── MoMTTS.dll
            ├── NVorbis.Core.dll
            └── tts/
                ├── _de/
                │   ├── localization_de.momtts
                │   └── ...
                └── _en/
                    ├── localization_en.momtts
                    └── ...
```

### 13. Start the game with MoMTTS

Always start this setup through the x64 launcher:

```bash
./run_mom_bepinex_x64.sh
```

MoMTTS does not require any additional configuration.

It speaks supported text events and story windows. Normal background music on the board does not mean the plugin has stopped working.

### Quick troubleshooting

#### The game starts, but there is no `BepInEx/config` folder or log

Doorstop was probably not injected.

Check:

* the added `allow-dyld-environment-variables` entitlement;
* the local application signature;
* quarantine attributes;
* that BepInEx is next to the `.app`.

#### A config exists, but no normal BepInEx log is created

If a preloader log contains terms such as:

```text
ConsoleSetOutFix.Apply
MonoMod.RuntimeDetour
NullReferenceException
```

make sure:

```ini
ApplyRuntimePatches = false
```

is set and that the game is started through:

```bash
./run_mom_bepinex_x64.sh
```

#### Steam updated or verified the game files

A Steam update or file verification may restore the original game app and remove the local signature and entitlement.

If MoMTTS stops loading afterward, repeat the signing and entitlement steps.

</details>

## Linux through Proton

Linux support is currently untested.

Because Mansions of Madness runs as a Windows game through Proton, use **BepInEx 5.x for Windows x86**, not the native Linux package.

Set the Steam launch option to:

```text
WINEDLLOVERRIDES="winhttp.dll=n,b" %command%
```

Then install the normal plugin and language packages into the Windows game folder used by Proton.

## Plugin and Language Package Structure

The release archives already contain the correct folder structure. Do not move the individual files manually.

After extracting the plugin and desired language packages into the game folder, the structure should look like this:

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

## Audio Package Protection

The sound files are not distributed as loose audio files. They are packaged and protected so that they are only intended to work with this plugin and the official Mansions of Madness application. This is meant to prevent direct casual extraction, redistribution, or reuse of the individual sound files outside the intended plugin environment.

The goal of this protection is also to avoid making game-related content available as a standalone audio archive. The audio packages are not meant to be used outside this plugin and are only useful together with the official Mansions of Madness application.

## Notes

This is an unofficial fan-made project.

It is not affiliated with, endorsed by, sponsored by, or approved by Fantasy Flight Games, Asmodee, or any other rights holder of Mansions of Madness. Mansions of Madness and all related names, scenarios, texts, trademarks, and assets belong to their respective owners.

This plugin requires the official application to be useful and does not replace the original game.

Due to the way some in-game texts are structured, certain spoken lines may sound slightly awkward or less natural. This is especially noticeable in the English version with terms such as "right" and "left". Some texts use placeholders and must therefore be assembled from multiple separate audio files during playback.
