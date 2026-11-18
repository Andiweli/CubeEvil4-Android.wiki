# About CubeEvil4

**CubeEvil4** is an unofficial, native Android port of *Resident Evil 4* for the Nintendo GameCube.

It is **not** a remake and **not** an emulator. The app runs the original game code, compiled for ARM from the complete decompilation in this repository. Only the GameCube platform layer (graphics, video timing, OS, disc, controller, sound, memory card, ARAM, movies) is replaced by Android code.

CubeEvil4 contains **no game data**. You need your own images of your game discs.

> **Status: Release 1.0.0.** The whole game can be played from start to finish. Bugs can still occur, because the port is based on the source code of a debug build that dates several months before the release version.

**Quick links:** [Install](#what-do-i-need-to-install-the-game) · [Supported discs](#which-discs-are-supported) · [Basic features](#what-are-the-basic-features) · [Extra features](#what-are-the-additional-features) · [Performance](#which-features-need-more-performance) · [Known issues](#known-issues-and-notes) · [Discord](https://discord.gg/AB3WVBqD5G) · [Releases](https://github.com/Andiweli/CubeEvil4-Android/releases)

---

## Contents

1. [What do I need to install the game?](#what-do-i-need-to-install-the-game)
2. [Which discs are supported?](#which-discs-are-supported)
3. [First start in 3 steps](#first-start-in-3-steps)
4. [What are the basic features?](#what-are-the-basic-features)
5. [What are the additional features?](#what-are-the-additional-features)
6. [Which features need more performance?](#which-features-need-more-performance)
7. [Known issues and notes](#known-issues-and-notes)
8. [License](#license)
9. [Legal](#legal)

---

## What do I need to install the game?

| | Minimum | Recommended |
|---|---|---|
| **Android** | 7.0 | 10.0 or later (needed for Vulkan) |
| **Processor** | ARM, 32- or 64-bit | 64-bit |
| **Graphics** | OpenGL ES 3.0 | – |
| **RAM** | 2 GB | 4 GB or more |
| **Free storage** | about 3 GB (to import both discs), more for an HD texture pack | – |
| **Input** | Game controller (built in, USB or Bluetooth), keyboard and mouse, **or** touch screen | Game controller |
| **Gyroscope** | – | Optional, for gyro aiming |
| **Game data** | Your own disc images (ISO, GCM or RVZ) of **both** discs of a [supported version](#which-discs-are-supported) | – |

**Also needed:**

- The APK from the [Releases page](https://github.com/Andiweli/CubeEvil4-Android/releases): `CubeEvil4-<version>-Android.apk`, or `CubeEvil4-<version>-Android-sideload.apk` if you want to keep the game data in a folder of your choice (for example on an SD card).
- Your own disc images. They are **not** included and will never be distributed with the app.

---

## Which discs are supported?

CubeEvil4 supports the following retail versions of *Resident Evil 4* for the GameCube:

| Version | Region | Languages | Discs | Image formats |
|---|---|---|---|---|
| **Retail release** `G4BP08` | **EU** (PAL) | English, German, French, Spanish, Italian (chosen in the app menu) | 2 | ISO, GCM or RVZ |
| **Retail release** `G4BE08` | **US** (NTSC-U) | English | 2 | ISO, GCM or RVZ |
| **Retail release** `G4BJ08` | **JP** (NTSC-J) | Japanese (also the Korean fan translation) | 2 | ISO, GCM or RVZ |

- **Both discs** of your version are required. The game starts only once both discs are imported.
- Use images of **one** version for both discs. Do not mix discs of different versions.
- The import checks every file against the original disc and reports a damaged image right away.
- Images are imported into the app, so you need enough free storage (about 3 GB).

The port's code comes from the decompilation of the debug build `G4BE08` (prototype, November 2004). CubeEvil4 still starts with the discs of that debug build, which keeps its debug menu (hold SELECT); it is meant for research and testing, the retail releases are the way to play.

---

## First start in 3 steps

1. Install the APK and open **CubeEvil4**.
2. Choose **Import Disc 1** and **Import Disc 2** and pick your image files.
3. Choose **Start game**.

If your controller's face buttons are labelled the other way round, tick **"Swap A/B and X/Y"** on the start screen.

On the first start CubeEvil4 offers a short **benchmark** and then recommends a performance profile for your device.

---

## What are the basic features?

**Game and code**

- The complete original game code (all 114 REL modules) runs natively as ARM32 (`armeabi-v7a`) and ARM64 (`arm64-v8a`) in one APK.

**Graphics**

- The game's own GX commands are translated to **OpenGL ES 3** (the default) or **Vulkan** (Android 10 or later): logos, menus, rooms, characters, effects and subtitles.
- Rendering at 1080p and above.

**Sound and movies**

- Sound uses the original SDK sound libraries with an emulated DSP.
- Movies play through the original CRI middleware, with picture and ADX sound.

**Saving**

- The memory card is a file inside the app. Save at the typewriter as in the original.
- You can also use [Instant Save](#instant-save).

**Controls**

- **Controller:** works like the GameCube pad, including vibration where the game uses rumble.
- **Keyboard and mouse:** a ready-made layout (WASD to move, mouse to aim), every key can be changed.
- **Touch controls:** appear on their own when no controller is connected. Touch also works in the inventory.

**App menu**

- **Press SELECT** (touch controls: **MENU**) to open the app menu. **B** returns to the game.
- Available in the phone's language where a translation exists: Arabic, Chinese (simplified), French, German, Hindi, Indonesian, Italian, Portuguese, Russian and Spanish. English otherwise. On Android 13 and later the language can also be set per app under *Settings → Apps → CubeEvil4 → Language*.
- With the European discs, the **game language** is chosen here too (default: the phone's language; a change restarts the game).

### Default controller layout

| Controller | GameCube | In the game |
|---|---|---|
| A, B, X, Y | A, B, X, Y | by their labels |
| Left stick | Control stick | move |
| Right stick | C stick | look, zoom in the scope |
| D-pad / START | D-pad / START | as on the GameCube |
| R2 | R | ready weapon |
| L2 | L | knife |
| R1 | Z | map |
| SELECT | – | app menu |

---

## What are the additional features?

### Instant Save

Instant Save stores your progress at any time, so you do not have to reach a typewriter first (app menu → **Instant save** → Save / Load). There is one instant save; it works next to the normal memory card saves and is included in the ZIP export of your player data.

### Performance (app menu → Performance)

| Option | What it does |
|---|---|
| **Benchmark** | Measures your device on the lake's dock and returns you to where you were. |
| **Performance profile** | Low, Medium, High or Custom; the benchmark marks the recommended one. |
| **Renderer** | OpenGL ES (default) or Vulkan; with a shader cache that can be cleared. |
| **60 FPS** | Experimental. Falls back to an even 30 FPS for a while when the device cannot keep up. |
| **Frame skip** | Off, Normal or Aggressive, for weak processors. |
| **Force Performance** | Default or "Use performance cores". |
| **Potato mode** | Weather effects, special effects, particle effects (Normal / Less / None), shadows & light. |
| **View distance** | Far, Normal, Medium, Short or None. |

### Graphics options (app menu → Graphics)

| Option | Choices / notes |
|---|---|
| **Resolution** | Dynamic or 1× – 4× in half steps |
| **Anti-aliasing** | MSAA levels or FXAA |
| **Texture filter** | anisotropic filtering |
| **Picture format** | 4:3 (GC), 4:3, 16:9 or Stretched |
| **Depth of field** | Off, Light or Strong |
| **Real-time shadows** | Off, Characters, or Characters and objects; on by default only on strong devices |
| **Bloom** and **lens flares** | optional |
| **Sharper menu text** | the game's own menu words drawn sharper at high resolutions (on by default) |
| **Information HUD** | FPS (game / display), display Hz, play time; position selectable |
| **Minimap** | optional |
| **Laser sight colour** | Red, Blue, Green or Yellow |
| **Field of view** | widens or narrows the shoulder camera by up to 15°; cutscenes, scope and binoculars stay as they are |
| **Far camera** | keeps the shoulder camera a little further behind Leon |

### Filters

Filters change the look of the picture and do not change the game itself:

- **Sharpen**
- **CRT** (Light or Strong)
- **Colour**: Warm film or Survival horror, with a strength setting
- **Retro pixel filter**
- **Original GameCube TV filter**

### HD textures (app menu → Cheats & Mods → Mods)

CubeEvil4 can load an HD texture pack in the Dolphin format **that you obtained yourself**. Convert it with the **CubeEvil4 Texture Packer** (Windows or Android, files of their own on the release page) and import the `.c4tex` file. **CubeEvil4 includes no textures, offers none and links to none.**

- HD textures on or off, sharpness Full or Half, delete the pack.
- **Costumes** and **Weapons**: keep the game's own textures for the playable characters or the weapons.
- The game's own menu words and font always stay.

### Cheats (app menu → Cheats & Mods)

Cheats are optional and can be switched off again at any time.

| Kind | Cheats |
|---|---|
| **Player** | Infinite health, Invisibility, Steady aim, Costumes (Normal / Leon's jacket / Special), Player character (Leon, Ada, HUNK, Krauser, Wesker) |
| **Weapons and fighting** | Infinite ammo, One-hit kill, Automatic QTEs, and fully upgraded weapons into the case: Killer7, Handcannon, Chicago Typewriter, Rocket Launcher, Mine Thrower, Matilda |
| **Game and inventory** | Random items, Random enemies, Unlock extra games, Attaché case L, +1,000,000 PTAS |

Player characters other than Leon are not made for the main game: bugs will occur with them.

### Control options (app menu → Controls)

| Option | What it does |
|---|---|
| **Touch Controls** | **Auto** (shown without a controller, a tap shows them, a button hides them), **Force** (always shown) or **Suppress** (hidden while a controller is connected). |
| **Button style** | RE (symbols, the default), GC, PS2 or XBOX. |
| **Alternate Controls** | Second layout: aim with the right stick while L1 or L2 is held. R2 fires, L2 readies the weapon, R1 opens the inventory, L1 readies the knife, X calls Ashley, Y opens the map. |
| **Gyro aiming** | Turn the device to move the aim while aiming a gun, looking through a scope or aiming the harpoon on the lake. Sensitivity and inversion included. |
| **Touch aiming** | Aim with the move stick, the touch area or the C stick; aim speed and inversion. |
| **Knife by swipe** | A quick swipe across the picture draws the knife and slashes. Swipe up or down to slash high or low. |
| **Latch L and R** | One press holds L or R until the next press. With R latched, Leon keeps the weapon ready. |
| **Latch B** | One press holds B until the next press. Leon keeps running. |
| **Auto aim**, **Always run** | optional |
| **Turn Leon with mouse / look area** | moving the mouse or swiping the look area turns Leon directly. |
| **Gentler QTEs (Professional)** | quick-time events on Professional as forgiving as on Normal (on by default). |
| **Button Mapping** | controller and keyboard & mouse: every function on another key; stick dead zone and range; vibration on the device or the controller. |

### Touch controls in detail

- On screen: A, B, X, Y, Z, L, R, START, MENU (= SELECT), D-pad, a move stick and a look zone (the C stick).
- The editor (gear) moves and resizes buttons and can add an **aim stick**, a **knife stick**, zoom buttons and R3.
- **Inventory:** tap items, files and the map; swipe left or right to change the tab.
- **Quick-time events:** tap the prompt (or anywhere on the picture) to press its buttons. Tap repeatedly to mash.

### Memory card and player data (app menu → Management)

- Export and import saves as `.gci`, compatible with Dolphin and the GameCube; imports also take a whole Dolphin card (`.raw`, `.gcp`) and European saves.
- **Export Player Data (.zip)**: memory card, instant save and settings in one file, importable again.
- **Delete All Data** (asks first).
- **Import other discs**.

### Error report (app menu → Management → Error log)

- Send or save a report for bug reports.
- **R3 = graphics capture** (only when this option is switched on).

### Update check

The app menu shows the installed version and checks GitHub for a newer release (**Update** / **Up to date**).

---

## Which features need more performance?

The base game runs natively and is the same on every device. How demanding it is depends mostly on the **graphics options** you switch on. The **benchmark** (app menu → Performance) measures your device and recommends a profile. The table below is a rough guide; the real impact depends on your device.

| Feature | Performance impact | Notes |
|---|---|---|
| Resolution **above 1×** (2× – 4×) | 🔴 High | The load grows quickly with the number of pixels. |
| **60 FPS** (experimental) | 🔴 High | The device has to produce more frames per second. |
| **Real-time shadows** | 🔴 High | On by default only on strong devices. |
| **Anti-aliasing** (MSAA) | 🟠 Medium to high | FXAA is cheaper. |
| **Depth of field** | 🟠 Medium to high | |
| **Bloom** | 🟠 Medium | |
| **View distance Far** | 🟠 Medium | Draws more of each level. |
| **HD textures** | 🟡 Memory | Sharpness "Half" saves memory on weak devices. |
| **Anisotropic texture filter** | 🟡 Low to medium | |
| **Filters** | 🟡 Depends on the filter | |
| **Dynamic resolution** | 🟡 Varies | Adapts the picture to the device. |
| Information HUD, picture format | 🟢 Very low | |
| Controls (gyro, swipe, latching, Alternate Controls, touch, keyboard and mouse) | 🟢 Very low | Input only. |
| Cheats, memory card import / export, error report | 🟢 None while playing | |
| **Potato mode**, **frame skip**, shorter **view distance** | ⬇️ Saves performance | For weak devices. |

**Tips for weaker devices**

- Run the benchmark and use the recommended profile, then change one option at a time.
- Resolution, 60 FPS and real-time shadows have the biggest effect on speed; try these first if the game stutters.
- A device with **4 GB RAM or more** is recommended.
- An effect can stutter briefly **the first time it appears** while its shader is built. The app prepares the shaders it already knows ahead of time; with Vulkan this happens in the background right after installing.

---

## Known issues and notes

- **Debug source:** the whole game is playable, but bugs can still occur. The game is based on the source code of a debug build that dates several months before the release version.
- **First-time stutter** of effects while shaders are built (see [performance](#which-features-need-more-performance)).
- **60 FPS** (experimental): big torch flames can still flicker now and then.
- **Player characters** other than Leon (Ada, HUNK, Krauser, Wesker) are not made for the main game: bugs will occur with them.
- **Infinite health** does not stop the instant deaths of some attacks (chainsaw, grabs, boulders). **Invisibility:** bosses and scripted attacks still happen.
- A **resolution** higher than the graphics chip manages slows the whole game down and makes the sound crackle: use Dynamic or the level the benchmark found.
- Phones with only small processor cores run the game slower than normal: try **Frame skip Aggressive**.
- If a black strip stays on the camera's side of the screen, let CubeEvil4 use the full screen in the phone's own display settings ("Camera cutout" or "Full screen apps").

The full list is in the notes of each [release](https://github.com/Andiweli/CubeEvil4-Android/releases).

Found a bug? Keep "Record the error log" on (app menu → Management → Error log) and send the report right away (app menu → Management → **Send report**) on [Discord](https://discord.gg/AB3WVBqD5G) or in the [issues](https://github.com/Andiweli/CubeEvil4-Android/issues).

---

## License

| What | Whose | License |
|---|---|---|
| The Android port CubeEvil4 in `port/` (app, renderer, runtime, patches, Texture Packer, tools, documents) | Andiweli | GPL-3.0-or-later, with an additional permission for the game code ([port/LICENSE](https://github.com/Andiweli/CubeEvil4-Android/blob/master/port/LICENSE)) |
| The decompilation's own tools, configuration and documentation | the decompilation's authors | CC0 1.0 ([LICENSE](https://github.com/Andiweli/CubeEvil4-Android/blob/master/LICENSE)) |
| The game code, the GameCube SDK and the CRI middleware | Capcom, Nintendo, CRI Middleware | none of these: their property |
| Game data | Capcom | not included: you need your own copy of the game |

Whoever shares a modified build of CubeEvil4 must share its source code too, under the same license. Code published before 1.0.0, including earlier branches on GitHub, stays under the terms it was published with (CC0 for the project's own work).

---

## Legal

CubeEvil4 is an unofficial, non-commercial fan project. It is not affiliated with, endorsed by, sponsored by or approved by Capcom, Nintendo or CRI Middleware. *Resident Evil* is a trademark of Capcom and is named here only to say which game the port runs.

The reconstructed game and SDK source remains the property of Capcom, Nintendo and CRI Middleware and is published for research, interoperability and preservation only. No game data, disc images or texture packs are included or distributed; you need your own discs. The app is provided "as is", without any warranty.

If you enjoy CubeEvil4, please consider buying Capcom's *Resident Evil 4* (2023) remake: [residentevil.com/re4](https://www.residentevil.com/re4/)

If you represent Capcom, Nintendo or CRI Middleware and have concerns about this project, please open an [issue](https://github.com/Andiweli/CubeEvil4-Android/issues); we will respond promptly.

---

*Back to the [Home](https://github.com/Andiweli/CubeEvil4-Android/wiki) page · [Source code](https://github.com/Andiweli/CubeEvil4-Android)*
