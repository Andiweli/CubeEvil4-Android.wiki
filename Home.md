# About CubeEvil4

**CubeEvil4** is an unofficial, native Android port of the GameCube debug build of *Resident Evil 4* (`G4BE08`, the "Nov 25 2004" prototype on two discs).

It is **not** a remake and **not** an emulator. The app runs the original game code, compiled for ARM from the complete decompilation in this repository. Only the GameCube platform layer (graphics, video timing, OS, disc, controller, sound, memory card, ARAM, movies) is replaced by Android code.

CubeEvil4 contains **no game data**. You need your own images of both debug discs.

> **Status: Beta.** The whole game can be played from start to finish.

**Quick links:** [Install](#what-do-i-need-to-install-the-game) · [Supported discs](#which-discs-are-supported) · [Basic features](#what-are-the-basic-features) · [Extra features](#what-are-the-additional-features) · [Performance](#which-features-need-more-performance) · [Known issues](#known-issues-and-notes) · [Discord](https://discord.gg/AB3WVBqD5G) · [Beta releases](https://github.com/Andiweli/CubeEvil4-Android/releases)

---

## Contents

1. [What do I need to install the game?](#what-do-i-need-to-install-the-game)
2. [Which discs are supported?](#which-discs-are-supported)
3. [First start in 3 steps](#first-start-in-3-steps)
4. [What are the basic features?](#what-are-the-basic-features)
5. [What are the additional features?](#what-are-the-additional-features)
6. [Which features need more performance?](#which-features-need-more-performance)
7. [Tested devices](#tested-devices)
8. [Known issues and notes](#known-issues-and-notes)
9. [Legal](#legal)

---

## What do I need to install the game?

| | Minimum | Recommended |
|---|---|---|
| **Android** | 7.0 | 10.0 (Vulkan) |
| **Processor** | ARM, 32- or 64-bit | 64-bit |
| **Graphics** | OpenGL ES 3.0 | - |
| **RAM** | 2 GB | 4 GB or more |
| **Free storage** | about 3 GB (to import both discs) | – |
| **Input** | Game controller (built in, USB or Bluetooth) **or** touch screen | Game controller |
| **Gyroscope** | – | Optional, for gyro aiming |
| **Game data** | Your own disc images (ISO or GCM) of **both** discs of the `G4BE08` debug build | – |

**Also needed:**

- The APK from the [Releases page](https://github.com/Andiweli/CubeEvil4-Android/releases).
- Your own disc images. They are **not** included and will never be distributed with the app.

> **32-bit-only devices:** some of them cannot start the game. One device with Android 14 showed the error *"core not started: MEM1 … is taken in this process"*: Android keeps its own memory at the address the game needs. This does not depend on the amount of RAM. A device that runs 64-bit apps is recommended.

---

## Which discs are supported?

CubeEvil4 supports **one specific version only**:

| | |
|---|---|
| **Game** | Resident Evil 4, GameCube **debug build** (prototype) |
| **Build ID** | `G4BE08` |
| **Build date** | November 25, 2004 |
| **Discs** | **Two discs, both required** |
| **Image formats** | ISO or GCM |

- **Disc 1** contains `main.dol` and most of the game modules (RELs).
- **Disc 2** contains the four modules for the island stages.
- The game starts only once **both** discs are imported.

The port is built from the decompilation of exactly this build. Other versions of the game (for example retail releases) are therefore not supported.

---

## First start in 3 steps

1. Install the APK and open **CubeEvil4**.
2. Choose **Import Disc 1** and **Import Disc 2** and pick your image files.
3. Choose **Start game**.

If your controller's face buttons are labelled the other way round, tick **"Swap A/B and X/Y"** on the start screen.

---

## What are the basic features?

**Game and code**

- The complete original game code (all 114 REL modules) runs natively as ARM32 (`armeabi-v7a`) and ARM64 (`arm64-v8a`) in one APK.

**Graphics**

- The game's own GX commands are translated to OpenGL ES 3: logos, menus, rooms, characters, effects and subtitles.
- Rendering at 1080p and above.

**Sound and movies**

- Sound uses the original SDK sound libraries with an emulated DSP.
- Movies play through the original CRI middleware, with picture and ADX sound.

**Saving**

- The memory card is a file inside the app. Save at the typewriter as in the original.

**Controls**

- **Controller:** works like the GameCube pad, including vibration where the game uses rumble.
- **Touch controls:** appear on their own when no controller is connected. Touch also works in the inventory.

**App menu**

- **Press SELECT** (touch controls: **MENU**) to open the app menu. **B** returns to the game.
- Available in the phone's language where a translation exists: Arabic, Chinese (simplified), French, German, Hindi, Italian, Portuguese, Russian and Spanish. English otherwise. On Android 13 and later the language can also be set per app under *Settings → Apps → CubeEvil4 → Language*.

### Default controller layout

| Controller | GameCube | In the game |
|---|---|---|
| A, B, X, Y | A, B, X, Y | by their labels |
| Left stick | Control stick | move |
| D-pad / START | D-pad / START | as on the GameCube |
| R2 | R | ready weapon |
| L2 | L | knife |
| R1 | Z | map |
| SELECT | – | app menu (hold: debug menu) |

---

## What are the additional features?

### Graphics options (app menu → Graphics)

| Option | Choices / notes |
|---|---|
| **Resolution** | Dynamic or 1× – 4× |
| **Anti-aliasing** | optional |
| **Texture filter** | anisotropic filtering, optional |
| **Picture format** | 4:3 (GC), 4:3, 16:9 or Stretched |
| **Depth of field** | optional |
| **FPS display** | optional |
| **60 FPS** | experimental |

### Control options (app menu → Controls)

| Option | What it does |
|---|---|
| **Alternate Controls** | Second layout: aim with the right stick while L1 or L2 is held. R2 fires, L2 readies the weapon, R1 opens the inventory, L1 readies the knife, X calls Ashley, Y opens the map. |
| **Gyro aiming** | Turn the device to move the aim while aiming a gun, looking through a scope or aiming the harpoon on the lake. Sensitivity slider included. |
| **Knife by swipe** | A quick swipe across the picture draws the knife and slashes. Swipe up or down to slash high or low. |
| **Latch L and R** | One press holds L or R until the next press. With R latched, Leon keeps the weapon ready. |
| **Latch B** | One press holds B until the next press. Leon keeps running. |
| **Touch Controls** | **Auto** (shown without a controller, a tap shows them, a button hides them), **Force** (always shown) or **Suppress** (hidden while a controller is connected). |

Latching works on touch controls and on a controller.

### Touch controls in detail

- On screen: A, B, X, Y, Z, L, R, START, MENU (= SELECT), D-pad, a move stick and a look zone (the C stick).
- **Inventory:** tap items, files and the map; swipe left or right to change the tab.
- **Quick-time events:** tap the prompt (or anywhere on the picture) to press its buttons. Tap repeatedly to mash.

### Memory card (app menu → Memory card)

- Export and import saves as `.gci`, compatible with Dolphin and the GameCube.

### Error report (app menu → Error log)

- Send or save a report for bug reports.
- **R3 = graphics capture** (only when this option is switched on).

### Debug menu

- **Hold SELECT for about a second** to open the game's own debug menu (for example to choose rooms). See [Known issues and notes](#known-issues-and-notes) before using it.

---

## Which features need more performance?

The base game runs natively and is the same on every device. How demanding it is depends mostly on the **graphics options** you switch on. The table below is a rough guide; the real impact depends on your device.

| Feature | Performance impact | Notes |
|---|---|---|
| Resolution **above 1×** (2× – 4×) | 🔴 High | The load grows quickly with the number of pixels. |
| **60 FPS** (experimental) | 🔴 High | The device has to produce more frames per second. |
| **Anti-aliasing** | 🟠 Medium to high | |
| **Depth of field** | 🟠 Medium to high | |
| **Anisotropic texture filter** | 🟡 Low to medium | |
| **Dynamic resolution** | 🟡 Varies | Meant to adapt the picture to the device. |
| FPS display | 🟢 Very low | |
| Picture format (4:3, 16:9, Stretched) | 🟢 Very low | |
| Gyro aiming, knife by swipe, latching, Alternate Controls, touch controls | 🟢 Very low | Input only. |
| Memory card import / export, error report | 🟢 None while playing | |

**Tips for weaker devices**

- Start with the default settings and raise one option at a time.
- Resolution and 60 FPS have the biggest effect on speed; try these first if the game stutters.
- A **64-bit device with 4 GB RAM or more** is recommended.
- An effect can stutter briefly **the first time it appears** while its shader is built. The app prepares the 4266 shaders it already knows (village, lake, much of the castle, the island finale) ahead of time; the rest follows from testers' reports.

---

## Tested devices

- Retroid Pocket Flip 2 (Android 13)
- POCO X7 Pro (Android 16)
- Samsung Galaxy S10 (SCV40, Android 10): played from the village to the end credits

Played through on a 64-bit phone: title, movies, every chapter up to the jet ski ride and the end credits. Saving at the typewriter and loading was tested on 32- and 64-bit devices.

Have you tested another device? Report it on [Discord (The Lair)](https://discord.gg/AB3WVBqD5G) or open an [issue](https://github.com/Andiweli/CubeEvil4-Android/issues).

---

## Known issues and notes

- **Beta status:** the whole game is playable, but bugs can remain.
- **The game is a debug build.** Its internal debug menu is still switched on (hold SELECT). It is the developers' internal tool from 2004. Some of its options can hang or crash the game or leave the game, and a save made afterwards, in an odd state. Such problems come from the debug build itself, not from the port.
- **32-bit-only devices** may not start the game (see [requirements](#what-do-i-need-to-install-the-game)).
- **First-time stutter** of effects while shaders are built (see [performance](#which-features-need-more-performance)).

---

## Legal

CubeEvil4 is an unofficial fan project. It is not affiliated with or endorsed by Capcom, Nintendo or CRI Middleware. *Resident Evil* is a trademark of Capcom and is named here only to say which game the port runs.

The reconstructed game and SDK source is the property of Capcom, Nintendo and CRI Middleware and is published for research and preservation only. No game data is included or distributed; you need your own discs. The build scripts, tools, configuration and documentation written for this project are released under CC0.

---

*Back to the [Home](https://github.com/Andiweli/CubeEvil4-Android/wiki) page · [Source code](https://github.com/Andiweli/CubeEvil4-Android)*
