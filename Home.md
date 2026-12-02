# About CubeEvil4

**CubeEvil4** is an unofficial, native Android port of *Resident Evil 4* for the Nintendo GameCube.

It is **not** a remake and **not** an emulator. The app runs the original game code, compiled for ARM from the complete decompilation in this repository. Only the GameCube platform layer (graphics, video timing, OS, disc, controller, sound, memory card, ARAM, movies) is replaced by Android code.

CubeEvil4 contains **no game data**. You need your own images of your game discs.

> **Status: Release 1.1.0.** The whole game can be played from start to finish. Bugs can still occur, because the port is based on the source code of a debug build that dates several months before the release version.

**Quick links:** [Install](#what-do-i-need-to-install-the-game) · [Supported discs](#which-discs-are-supported) · [Basic features](#what-are-the-basic-features) · [Extra features](#what-are-the-additional-features) · [Performance](#which-features-need-more-performance) · [Known issues](#known-issues-and-notes) · [Prototype vs. final game](Debug-Prototype-vs-Final-Game) · [Discord](https://discord.gg/AB3WVBqD5G) · [Releases](https://github.com/Andiweli/CubeEvil4-Android/releases)

---

## Contents

1. [What do I need to install the game?](#what-do-i-need-to-install-the-game)
2. [Which discs are supported?](#which-discs-are-supported)
3. [First start in 3 steps](#first-start-in-3-steps)
4. [What are the basic features?](#what-are-the-basic-features)
5. [What are the additional features?](#what-are-the-additional-features)
   - [Start page](#start-page) (instant save, performance profiles, benchmark, game language)
   - [Display](#display)
   - [Audio](#audio)
   - [Controls](#controls)
   - [Touch controls in detail](#touch-controls-in-detail)
   - [Performance](#performance)
   - [Cheats & Mods](#cheats--mods) (cheats, HD textures)
   - [Management](#management)
   - [How options affect each other](#how-options-affect-each-other)
6. [Which features need more performance?](#which-features-need-more-performance)
7. [Known issues and notes](#known-issues-and-notes)
8. [License](#license)
9. [Legal](#legal)

Separate page: [Debug prototype vs. final game](Debug-Prototype-vs-Final-Game): what the 2004 debug build does differently, which of its bugs CubeEvil4 fixes, and what stays as it is.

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
| **Gyroscope** | – | Optional, for gyro aiming (in the device, or in a controller on Android 12 and later) |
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
| **Retail release** `G4BJ08` | **JP** (NTSC-J) | Japanese | 2 | ISO, GCM or RVZ |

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

- **Press SELECT** (keyboard: **F1**, touch controls: **MENU**) to open the app menu **"CubeEvil4 Options"**. **B** goes back, **SELECT** or **START** returns to the game. Every option is explained [below](#what-are-the-additional-features).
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

Everything below lives in the app menu **"CubeEvil4 Options"**. It describes version **1.1.0**.

**Opening and using the menu**

- Open it with **SELECT** on a controller, **F1** on a keyboard or **MENU** (☰) on the touch controls. The game pauses while it is open.
- With a controller or keyboard: the **D-pad** (arrow keys) moves between the cells, **A** (Enter) chooses or steps a value forward, **L1 / R1** (Q / E) change a value back and forth, **B** goes back, **SELECT / START** returns to the game.
- On touch: tap a cell. Cells with **‹ ›** step through their values; dots show the steps. A cell is golden while its value is not Off.
- Every choice is saved at once. A few need a restart and ask first: **Renderer**, **Game language** and **Clear shader cache**. The **Resolution** applies when the menu closes.
- Each option also has a short help text under it in the menu.

### Start page

| Option | What it does | Values (default) |
|---|---|---|
| **Photo mode** (button at the top) | Starts photo mode on touch. Only shown while the option [Photo mode](#display) (Display → Optional) is on. | – |
| **Update** / **Up to date** (button at the top) | Shows whether a newer release is on GitHub. **Update** opens the release page; download and install the APK there. The installed version is shown next to it. | – |
| **Back to the game** | Closes the menu. | – |
| **Instant save** → **Save** / **Load** | One extra save slot you can use at any time, next to the typewriter saves. Shows chapter, play time and date. | – |
| **Performance profile** | Sets several performance options at once for this device (see [below](#performance-profiles-and-benchmark)). | **Custom**, **Low**, **Medium**, **High**; the benchmark marks one "★ recommended" |
| **Benchmark** (green button) | Measures your device and suggests a profile (see [below](#performance-profiles-and-benchmark)). | – |
| **Settings & management** | The six pages: **Display**, **Audio**, **Controls**, **Performance**, **Cheats & Mods**, **Management**. | – |
| **Game language** | Language of the game's texts and subtitles. Only with the European discs. Confirm with A or a tap on the middle; a change restarts the game. | **Device language** (your phone's language if the game has it, English otherwise), English, Deutsch, Français, Español, Italiano |
| **Source and updates** | Opens the official project page, where the releases are. CubeEvil4 is only available there. | – |

**Instant save notes:** saving is not possible on the boat, on a ladder, in a boss fight, in The Mercenaries and in similar situations; loading still works. Loading replaces your unsaved progress. The instant save is part of the ZIP export of your player data.

#### Performance profiles and benchmark

- **Benchmark:** the game goes to the lake's dock (rain, water, fog) and the view turns around the player. It takes about 2–3 minutes with the sound off; afterwards you are back where you were. B / Back cancels. It starts from the title menu or while you play freely (not in a cutscene, menu or boss fight).
- The result says which **resolution** holds 30 and 60 FPS on your device and what holds it back: **the graphics chip** (GPU), **the processor** (CPU) or **nothing noticeable**. A level only counts when the graphics chip keeps a reserve, so the result also holds in heavier places.
- **Apply** checks the suggestion with a second, short measurement (about 1 minute). If the suggestion takes too much, it steps back step by step (MSAA 4× to 2× to FXAA to off, then the texture filter). **Ignore** keeps your settings.
- A **profile** sets: resolution (always **Dynamic**), 60 FPS, frame skip, MSAA, FXAA, texture filter, performance cores, the Potato mode switches, view distance and bloom. Picture format, filters, depth of field, lens flares, renderer, real-time shadows and the experimental switches stay yours.
- Changing one of a profile's settings by hand makes it **Custom**. Custom is kept: you can try a profile and go back to Custom later.

| Profile | When it is suggested | What it sets |
|---|---|---|
| **Low** | 30 FPS did not hold at 1.5×, or less than about 2.8 GB RAM, or the processor is the limit | Dynamic resolution, no 60 FPS, **Frame skip Auto**, no anti-aliasing, texture filter off, all four Potato switches (weather and special effects off, particles Less, shadows & light off), **view distance Short**, no bloom |
| **Medium** | 30 FPS held at 1.5× or more | Dynamic resolution; 60 FPS only if 60 held at 2× or more; frame skip Normal (Aggressive when the processor is near its limit, Off with 60 FPS); FXAA or 2× MSAA and 4×–8× texture filter where there is room; all effects on; view distance Normal (Medium when the processor is near its limit) |
| **High** | 60 FPS held at 1.5× or more | as Medium, but 60 FPS when it held at 1.5×, up to 4× MSAA and 16× texture filter where there is room, and bloom Light where the chip holds more than the screen's resolution |

- In all three, **performance cores** are on.
- MSAA is only used where the graphics chip holds more than the screen's own resolution; up to that, a higher resolution looks better for the same work.
- 60 FPS is never set on a screen that cannot show it evenly (for example 90 Hz) or when the processor is busy.
- A profile one step lower is suggested when the processor is near its limit.
- Without a benchmark, the profiles guess from the graphics chip's name.

### Display

**Graphics**

| Option | What it does | Values (default) | Best for / interacts with |
|---|---|---|---|
| **Renderer** | How the game draws: OpenGL ES or Vulkan. If Vulkan does not start, the game goes back to OpenGL ES by itself. A change restarts the game. | **OpenGL ES**, Vulkan | Vulkan needs Android 10 and Vulkan 1.1. It can be faster on some devices, above all with **Mali** graphics. It greys out *Merge draw calls* and *Vertex ring buffer* and enables *Save bandwidth (Vulkan)*. |
| **Picture** | The picture format. | 4:3 (GC), 4:3, **16:9**, Native, Stretched | **Native** fills your whole screen with a real widescreen view (19.5:9, 20:9 …); menus, the rifle scope and movies stay 16:9. With **4:3**, cutscenes keep their letterbox. |
| **Resolution** | The resolution of the game's 3D picture. 1× is the GameCube's own; the line under it shows the pixels. | **Dynamic**, 1×, 1.5×, 2×, 2.5×, 3×, 3.5×, 4× | The biggest cost for the graphics chip. **Dynamic** goes one level lower while the GPU cannot keep up and back up after about 10 s once the chip has room, but never above the level the **benchmark** measured (the 30 or 60 FPS level, whichever applies). Without a benchmark it goes up to 2× at most. It cannot help when the processor is the limit. |
| **Benchmark** | The same button as on the start page. | – | – |
| **Display resolution** | The size of the picture sent to the screen; the screen stretches it. A little softer. | **Native**, 1080p, 900p, 720p | Faster on phones with very sharp screens (above 1080p), above all with **CRT**, **bloom**, **FXAA** or **Sharpen**. The Resolution above stays as it is. |
| **Upscaler** | How the game's picture is enlarged when the resolution is lower than the screen's. | **Off** (plain, soft stretch), SGSR (light), FSR (strong) | **SGSR** (Qualcomm Snapdragon Game Super Resolution): sharper edges, light work; recommended. **FSR** (AMD FidelityFX Super Resolution 1): sharpest, about twice the work of SGSR. Does nothing when the picture is already as large as its place on the screen, and nothing with the **CRT** filter. Works with OpenGL ES and Vulkan; drivers that only have OpenGL ES 3.0 shaders get the plain stretch. |
| **MSAA anti-aliasing** | Smooths jagged edges by drawing more samples per pixel. Since 1.1.0 it also smooths the edges of foliage, fences and hair. | **Off**, 2×, 4× (only what your GPU supports) | Costs graphics work and memory. Use it only when the chip has room left above the screen's resolution; otherwise prefer a higher Resolution or FXAA. |
| **FXAA anti-aliasing** | Smooths jagged edges in a last step; the picture gets slightly softer. | **Off**, On | Cheap. Works with or without MSAA. |
| **Texture filter** | Anisotropic filtering: floors and walls stay sharp at a slant. | **Off**, 2×, 4×, 8×, 16× (up to your GPU's limit) | The most effective setting for sharp floors seen at a slant. Costs a little graphics work. |
| **Sharper menu text** | Draws the game's own menu words with crisp edges at high resolutions, in every language. | Off, **On** | Menus only. |

**Post-processing: Effects**

| Option | What it does | Values (default) | Best for / interacts with |
|---|---|---|---|
| **Depth of field** | Blurs the background around what you look or aim at. | Off, **Light**, Strong | Costs graphics work. |
| **Lens flares** | **Lens flares:** faint coloured rings from the brightest lights. **Halos + lens flares:** also a soft glow at candles, torches and lamps. | **Off**, Lens flares, Halos + lens flares | – |
| **Bloom** | The brightest parts (lamps, fire, sunlight) glow softly; dark rooms stay dark, HUD and menus stay sharp. | **Off**, Light, Strong | **Off while any Potato mode switch is on** and while *View distance* is Medium, Short or None. The High profile turns it to Light on strong devices. |
| **Real-time shadows** | Leon, his companions and the enemies cast real shadows from the game's own lights (torches, lamps, sky, lightning) instead of round spots. **Characters and objects** adds doors, crates, barrels and other moving things. Cutscenes keep the game's own shadows. | Off, Characters, Characters and objects | Default **Characters and objects** only on capable devices (a strong graphics chip, a benchmark with 3× at 30 or 2× at 60 FPS, the processor not at its limit, 4 GB RAM); **Off** on others, with a line why. You can switch it on anyway. Needs Potato mode's **Shadows & light** on. OpenGL ES and Vulkan. |

**Post-processing: Filters** (they change the look of the whole picture and can be combined)

| Option | What it does | Values (default) | Interacts with |
|---|---|---|---|
| **GameCube TV filter** | The GameCube's own softening for the TV. | **Off**, On | – |
| **Retro pixel filter** | The 3D drawn as an older console would have shown it. | **Off**, On | – |
| **Sharpen** | Brings back texture detail that gets soft when the picture is enlarged (mostly in the wide formats). Movies stay as they are. | **Off**, Light, Strong | Costs more on very sharp screens; *Display resolution* helps. |
| **CRT** | The picture as an old tube TV showed it: lines, a curved screen and a soft glow. Touch controls and the minimap stay sharp. | **Off**, Light, Strong | Switches the **Upscaler** off. Costs more on very sharp screens; *Display resolution* helps. |
| **Colour** + **Strength** | **Warm film** brings out browns and golds; **Survival horror** pales the colours and hardens the contrast. | **Off**, Warm film, Survival horror; Strength **Light** or Strong | – |

**Optional**

| Option | What it does | Values (default) | Notes |
|---|---|---|---|
| **Minimap** | The current room's outline at the bottom left, turning with the player. | **Off**, On | – |
| **Photo mode** | Freezes the game and frees the camera (details below). | **Off**, On | While on, **L3** and **P** belong to photo mode. |
| **Information HUD** | A small line with **FPS game / display**, **Display Hz**, **Resolution** and **H:M:S since game start** (each can be ticked off). | **Off**, Bottom left, Bottom centre, Top left, Top centre | H:M:S is the game's own play time, kept in every save. The FPS also show the pictures on the screen when frame skip leaves some out. |
| **Skip intro** | The game starts straight at its title menu, without the logos and the health warning (from the next start). | **Off**, On | – |

**Photo mode:** start it with **L3** (press the left stick), **P** on a keyboard, or the **Photo mode** button at the top of the app menu. Not in cutscenes, films, menus or while saving. Take the picture with your device's screenshot.

| | Controller | Keyboard and mouse | Touch |
|---|---|---|---|
| Move | left stick, D-pad up/down | WASD, E/Q up/down, Shift fast, Alt slow | drag on the left half; second finger up/down |
| Look | right stick (turn, tilt) | mouse | drag on the right half |
| Camera effect (Normal, Wide angle, Telephoto, Dolly zoom, Dutch angle, Orbit) | L / R | wheel or 5 / 6 | ◆ |
| Hide HUD / Leon / Ashley / enemies | X / Y / A / Z | 1 / 2 / 3 / 4 | – |
| Reset / app menu / exit | START / SELECT / B or L3 | R / F1 / Esc or P | – / – / ✕ |

The camera moves through the whole room and stops at walls. The app menu (SELECT) can be opened in photo mode for filters and effects while the game stays frozen.

### Audio

| Option | What it does | Values (default) |
|---|---|---|
| **Music** (slider) | Volume of the background music. | 0–100 % in steps of 5 (**100 %**) |
| **Sound effects** (slider) | Volume of everything else (shots, voices, steps). | 0–100 % (**100 %**) |
| **Mute: Music** / **Sound effects** | Switches the music or the effects off entirely; the slider keeps its value. | **On** (sound plays) |

Movies keep their own sound.

### Controls

**Touch controls**

| Option | What it does | Values (default) |
|---|---|---|
| **Touch Controls** | **Auto:** shown without a controller, a tap shows them, a button hides them. **Force:** always shown. **Suppress:** hidden while a controller is connected. | **Auto**, Force, Suppress |
| **Button style** | Look of the touch buttons: RE shows symbols for what each button does; GC, PS2 and XBOX show those controllers' buttons. The style button in the editor (gear) does the same. | **RE**, GC, PS2, XBOX |

**Motion Controls**

| Option | What it does | Values (default) | Notes |
|---|---|---|---|
| **Gyro-Aiming** | Turn the device (or controller) to move the aim, only while Leon raises a weapon, looks through a scope or aims the harpoon. | **Off**, On | Greyed out ("no gyroscope") when the device has none. |
| **Gyro sensitivity** | How far the aim moves. | 0.5×–3× (**1×**) | – |
| **Gyro from** | Which gyroscope aims. **Auto:** the controller's when it has one (for example DualSense or DualShock 4), otherwise the device's. | **Auto**, Device, Controller | A controller's gyroscope needs **Android 12 or later**. |
| **Invert vertical** / **Invert horizontal** | Turns the gyro's directions round. | **Off**, On | Gyro only. |

**Comfort Controls**

| Option | What it does | Values (default) | Notes |
|---|---|---|---|
| **Alternate Controls** | A second layout: L1 knife, L2 aim (aim with the right stick), R1 inventory, R2 fire / use the knife, Y map; A, B, X (Ashley) and START as before. In the rifle scope the left stick up/down zooms. | **Off**, On | Keeps its own layout: **Button Mapping** for the controller applies once it is off. |
| **Knife by Swipe** | A quick swipe across the picture draws the knife and slashes; swipe up or down to slash high or low. | Off, **On** | Touch. |
| **Latch L and R** | One press (button or touch) holds L or R until the next press. With R latched, Leon keeps the weapon ready. | **Off**, On | – |
| **Latch B** | One press holds B until the next press: Leon keeps running. | **Off**, On | – |
| **Auto aim** | When you raise your weapon, the aim jumps to the nearest enemy in front of you and follows it for a moment (the game's own lock-on). | **Off**, On | – |
| **Always run** | Leon runs whenever you move; hold the run button (for example B) to walk. | **Off**, On | – |
| **Invert vertical** + **Aim speed** | Up/down of the aim and the aim's speed, for aiming by touch or with a controller (not the gyro). | Off; **1×** (0.5×–3×) | Invert vertical applies to the mouse too and sets the game's own option. |
| **Turn Leon with mouse / look area** | Moving the mouse or swiping the touch look area sideways turns Leon himself; up and down moves the camera. Aiming is unchanged. | **Off**, On | Mouse and touch. |
| **Gentler QTEs (Professional)** | Quick-time events on Professional give as much time and need as many presses as on Normal; damage and enemies stay Professional's. | Off, **On** | Only Professional. A finger on the picture presses a prompt's buttons at once, in every difficulty. |

**Touch Aiming**

| Option | What it does | Values (default) |
|---|---|---|
| **Touch Aiming** | What aims while L or R holds a weapon. **Move Stick:** as on the GameCube. **Touch Area:** swipe on the right half. **C Stick:** the touch C stick (add it with the gear). | **Move Stick**, Touch Area, C Stick |

The **AIM** and **KNIFE** sticks (added with the gear) work with any of these: a finger on them holds R or L, their tilt aims. Zoom the scope or binoculars by dragging up or down on the right half or on the touch C stick, or add the zoom buttons + and −.

**Player View**

| Option | What it does | Values (default) |
|---|---|---|
| **Far camera** | Keeps the shoulder camera a little further behind Leon; when aiming and in tight spots it comes close as before. | **Off**, On |
| **Field of view (FoV)** | Widens (+) or narrows (−) the shoulder camera. Cutscenes, the scope and the binoculars stay as they are. | −15° … +15° (**0°**, the game's own) |
| **Laser Sight** | Colour of the laser beam and dot. | **Default (Red)**, Blue, Green, Yellow |

**Controller, Keyboard and Mouse**

| Option | What it does | Values (default) |
|---|---|---|
| **Stick dead zone** | Small movements around the centre are ignored (for a drifting stick). | 0–30 % (**0 %**) |
| **Stick range** | A stick pushed this far counts as pushed all the way, so Leon walks and runs reliably. | 50–100 % (**100 %**) |
| **Vibration** | Where you feel the vibration. **Auto:** in a controller with its own motors, otherwise the device. | **Auto**, Device, Controller, Off |

- The sticks' settings do not affect the touch controls.
- Vibration in a controller's own motors needs **Android 12 or later**. Since 1.1.0 the game's own vibration option follows this setting.
- If a controller's stick makes Leon stutter while walking, try a higher **Stick range** or **Stick dead zone**.

**Map buttons and keys → Button Mapping** (enabled while a controller or keyboard is connected)

- Choose **Device: Controller** or **Keyboard & Mouse**, then an action, then press its key. Actions of two keys (fire, reload, slash) ask for the key to hold first. A key taken from another action gives that one your old key. **Default Layout** resets the page.
- Fixed keys: on a controller the left stick moves, the right stick looks, the D-pad stays the D-pad; on a keyboard the arrows are the D-pad, Enter confirms, Backspace goes back. The game's menus and prompts keep the GameCube buttons.

| Option | Shown with | What it does | Values (default) |
|---|---|---|---|
| **Force controller detection** | Controller | For gamepads Android does not detect or lists as a keyboard: every key of an external device counts as a controller button, and you can assign it. The device's own buttons, the touch controls and the volume keys stay as they are. | **Off**, On |
| **Reload without aiming** | Keyboard & Mouse | The reload key alone (R by default) reloads, without raising the weapon first. | **Off**, On |
| **Mouse Sensitivity** | Keyboard & Mouse | Speed of the camera and aim with the mouse (Android 8 and later). The wheel zooms the scope and binoculars; F1 frees the pointer. | 0.25×–3× (**1×**) |

- **Force controller detection** makes a real keyboard count as a controller too. Switch it off to play with keyboard and mouse; the mouse keeps working.
- **Ashley stuck somewhere?** Press her button (Wait / Follow) twice quickly: she appears right behind Leon and follows him.

### Touch controls in detail

- On screen: A, B, X, Y, Z, L, R, START, MENU (= SELECT), D-pad, a move stick and a look zone (the C stick).
- The editor (gear) moves and resizes buttons and can add an **aim stick**, a **knife stick**, zoom buttons and R3.
- **Inventory:** tap items, files and the map; swipe left or right to change the tab.
- **Quick-time events:** tap the prompt (or anywhere on the picture) to press its buttons. Tap repeatedly to mash.

### Performance

**Performance**

| Option | What it does | Values (default) | Best for / interacts with |
|---|---|---|---|
| **Default** / **Use performance cores** | **Use performance cores:** the game runs on the device's fastest cores at higher clocks, with Android's performance hint where the phone offers one. **Default:** Android decides. | **Default**, Use performance cores | Smoother on many phones, but the device gets warmer. **Every performance profile turns it on.** Since 1.1.0: on phones with only two fast cores (for example Helio G85 or G81) the game's helper threads move to the slower cores; on phones that hold a fast core back while warm, the picture thread moves to the cores that may run faster; phones whose small cores clock higher than the big ones (for example Snapdragon 460) are recognised. Phones with only one kind of core are not changed by it. |

**Potato mode** (each switch saves graphics work on weaker devices; hits, hints and the laser always stay)

| Option | What it does | Values (default) | Interacts with |
|---|---|---|---|
| **Weather effects** | Off leaves out fog banks, rain and water spray. | **On**, Off | Off switches **Bloom** off. |
| **Special effects** | Off leaves out steam, heat shimmer and water effects. | **On**, Off | Off switches **Bloom** off. |
| **Particle effects** | **Less** draws half of them; **None** keeps only fire and explosions (blood, dust, smoke, splashes and sparks go). | **Normal**, Less, None | Less or None switch **Bloom** off. |
| **Shadows & light** | Off removes shadows (also in cutscenes), lens glows and light shafts; the rooms keep their lighting. | **On**, Off | Off switches **Bloom** and **Real-time shadows** off. |
| **View distance** | **Medium**, **Short** and **None** bring the distance fog nearer and leave out what lies behind it. **Far** moves the fog further away: you see further, but it costs the most. Rooms without distance fog stay as they are. | Far, **Normal**, Medium, Short, None | Medium, Short and None switch **Bloom** off. It helps slower phones at a low resolution; at high resolutions it gains little. |

**Experimental** (the side label is "Options")

| Option | What it does | Values (default) | Best for / interacts with |
|---|---|---|---|
| **Frame skip** | **Normal:** while the graphics chip lags, a finished picture is left out so the game keeps its normal speed. **Aggressive:** the game itself leaves out up to every second picture while it falls behind. **Auto:** nothing is left out at full speed; only when the game stays under 30 pictures a second for about half a second do both kinds help (the game's own only under 24 for two seconds, and more gently than Aggressive), until it has run at full speed for two seconds again. | **Off**, Auto, Normal, Aggressive | Normal helps a **GPU-limited** phone; Aggressive and Auto help a **CPU-limited** phone (much faster on phones with a slow processor). **Frame skip and 60 FPS exclude each other:** switching one on switches the other off. The **Low** profile uses Auto. |
| **60 FPS** | Extra in-between pictures; the game logic stays at 30 frames a second. Falls back to an even 30 for a while when the device cannot keep up. | **Off**, On | Needs a strong GPU and every picture in time from the processor. Best on 60 Hz and 120 Hz screens. On a screen 60 does not divide evenly (for example 90 Hz) a line warns that it may stutter and that 30 FPS runs smoother there. Turns frame skip off. |
| **Even frame pacing** | **On:** holds a picture back where needed so that every picture stays on the screen equally long (a steady 30, and 60 on screens faster than 60 Hz). **Off:** each picture is shown as soon as it is ready, as in older versions: a little more direct, but less even. | Off, **On** | Matters most on screens faster than 60 Hz. With Vulkan, even 60 FPS on 120 Hz screens needs a driver with present timing; others stay as before. |
| **Save bandwidth (Vulkan)** | Saves memory bandwidth on Mali and Adreno chips; the picture stays the same. | **Off**, On | Vulkan only (greyed out with OpenGL ES). A gain on a real device has not been reported yet. |
| **Merge draw calls** | Merges several objects into one call to the graphics driver. | **Off**, On | OpenGL ES only (greyed out with Vulkan, your choice comes back with OpenGL ES). Can help phones with a slow driver (for example Mali GPUs). **No effect with 60 FPS.** On an Adreno 650 it measured a small loss. |
| **Vertex ring buffer** | Sends the vertex data through one buffer that stays mapped instead of a new one every picture; uses a little more graphics memory. | **Off**, On | OpenGL ES only (greyed out with Vulkan). Can save time on Mali GPUs; on an Adreno 650 it measured a small gain. |

### Cheats & Mods

Cheat switches stay on until you switch them off; saves do not keep them. The buttons change your game once: weapons, the case and the money stay in your next save. The buttons work only while Leon plays, not in the case, the map or a movie.

**Player** (side label "Options")

| Cheat | What it does | Values (default) |
|---|---|---|
| **Infinite health** | Leon does not lose health. Some attacks still kill at once (chainsaw, grab, boulder). | **Off**, On |
| **Infinite ammo** | Ammo does not run out. | **Off**, On |
| **Invisibility** | Enemies ignore you; bosses and scripted scenes do not. | **Off**, On |
| **One-hit kill** | Enemies die from one hit. | **Off**, On |
| **Steady aim** | The laser sight and the scope do not sway. | **Off**, On |
| **Costumes** | **Leon's jacket:** Leon keeps his brown jacket for the whole game. **Special:** Leon and Ashley in their special outfits. | **Normal**, Leon's jacket, Special |

**Weapons** (buttons: each puts the weapon at its highest levels into the case, or raises one you own)

- **Basic weapons:** Handcannon, Killer7, Matilda, Chicago Typewriter.
- **Explosives:** Mine Thrower, Rocket Launcher.

**General & inventory**

| Cheat | What it does | Values (default) |
|---|---|---|
| **Automatic QTEs** | Quick-time events are pressed for you. | **Off**, On |
| **Unlock extra games** (button) | Adds Assignment Ada and The Mercenaries (Professional as well) to the title menu after a restart. | – |
| **Attaché case L** (button) | Gives you the attaché case of size L. | – |
| **+1,000,000 PTAS** (button) | Adds money. | – |
| **Stack ammo** | Ammo stacks up to 250, 500 or 999 in one slot (Standard: the game's own limits). Grenades, recovery items and treasures stay as in the game. A smaller choice later keeps larger stacks; they are used up one by one, and new pick-ups take a new slot. | **Standard**, 250, 500, 999 |
| **Refill ammo** (button) | Fills every ammo stack in the case up to the **Stack ammo** value (Standard: its type's normal maximum). No new ammo; the weapons' loaded rounds stay. | – |

**Enemies and world**

| Cheat | What it does | Values (default) |
|---|---|---|
| **Random items** | Ammo, herbs, grenades, pesetas and treasures in the story's rooms are dealt anew; keys, weapons and story items stay. A room keeps its items until you switch this off and on again. Not in Assignment Ada and The Mercenaries. | **Off**, On |
| **Random enemies** | Ordinary Ganados start at random places in the room, big groups get one or two more or fewer. Bosses, special enemies, fixed roles and waves stay. From the next room; not in Assignment Ada, The Mercenaries and Ashley's part. | **Off**, On |
| **Enemy health bars** | A small bar above each enemy within about 15 m: green, yellow below a quarter, red below a tenth. Not in cutscenes and menus, not through walls or closed doors. | **Off**, On |
| **More enemies** | About 40 % more of a room's ordinary Ganados at random places, on every difficulty; from the next room. Bosses, special enemies and waves stay; story only. | **Off**, On |

**Player character**

| Option | What it does | Values (default) |
|---|---|---|
| **Main character** / **Mercenaries** | The character takes Leon's place at once (the room loads again where you stand). Leon's case, life and money stay; cutscenes and radio calls still show Leon, Ashley's part stays Ashley's, your saves always keep Leon. Krauser brings his bow and Wesker his silencer. | **Leon**; Ada, HUNK, Krauser, Wesker |

Characters other than Leon are not made for the main game: a warning comes first, and bugs will occur with them.

**Mods: HD textures**

CubeEvil4 can load an HD texture pack in the Dolphin format **that you obtained yourself**. Convert it with the **CubeEvil4 Texture Packer** (Windows or Android, files of their own on the release page) and import the `.c4tex` file. **CubeEvil4 includes no textures, offers none and links to none.** The import never changes your discs or saves.

| Option | What it does | Values (default) |
|---|---|---|
| **Import texture pack** / **Delete texture pack** | Imports a `.c4tex` file (Cancel while it runs) or deletes the pack; discs, saves and memory cards stay. | – |
| **HD textures** | Uses the pack or the game's own textures. | **On** once a pack is imported, Off |
| **Sharpness** | **Half** needs less graphics memory. | **Full**, Half |
| **Costumes** | **Original** keeps the game's own textures of the playable characters (Leon, Ashley, Ada, HUNK, Krauser, Wesker), even with a pack. | **Texture pack**, Original |
| **Weapons** | **Original** keeps the game's own textures of the weapons, even with a pack. | **Texture pack**, Original |

- The game's own menu words and font always stay.
- The Texture Packer makes three sizes: **256** for weak devices (about 0.3 GB), **512** recommended (about 0.7 GB) and **1024** for strong devices (about 2.3 GB).

### Management

| Option | What it does | Values (default) |
|---|---|---|
| **Export Player Data (.gci)** | Your saves as `.gci`, for Dolphin or a GameCube. | – |
| **Export Player Data (.zip)** | Everything in one file: saves, instant save, RetroTouch layout and settings. | – |
| **Import Player Data (.gci, .zip, .raw)** | Brings saves back. Also takes a whole Dolphin card (`.raw`, `.gcp`) and European saves. If the ZIP comes from another device, this device keeps its own resolution, renderer and performance settings. | – |
| **Delete All Data** | Empties the memory card and the instant save (asks first, cannot be undone). The touch layout, discs, HD textures and the app's settings stay. The game restarts. | – |
| **Import other discs** | Ends the game and opens the start screen to import both discs of another version. Saves, memory card and settings stay. | – |
| **Record the error log** | Records an app report, also after a crash or a hang; it holds this run and the one before. | Off, **On** |
| **R3 = Graphics capture** | R3 saves a graphics capture for bug reports. | **Off**, On |
| **Send report …** / **Save report …** | Sends or saves the error report. | – |
| **Clear shader cache** | Deletes the built shaders and restarts the game. Only needed if graphics errors appear after an update; the first scenes may stutter once afterwards. | – |
| **Load shaders at start** | Each start first prepares every known shader with a progress screen, so rooms and effects do not stutter the first time. The first time takes about a minute with Vulkan and up to several minutes with OpenGL ES on slow phones, later only seconds. It cannot be skipped. | **Off**, On |
| **Source and updates** | As on the start page. | – |

- **Load shaders at start** needs **4 GB RAM or more**; below that it is greyed out and shows how much the device has.
- The shader cache survives Android's "Clear cache". With Vulkan, the app also builds the pipelines of all rooms in the background after the first start.

### How options affect each other

| Option | Affects or excludes | What happens |
|---|---|---|
| **60 FPS** | **Frame skip** | They exclude each other: switching one on switches the other off. |
| **60 FPS** | **Merge draw calls** | Merge draw calls has no effect while 60 FPS is on. |
| **60 FPS** | 90 Hz screens | 60 cannot be shown evenly; the menu warns, and profiles never set 60 FPS there. |
| **Renderer: Vulkan** | **Merge draw calls**, **Vertex ring buffer** | Greyed out and shown Off; your choice comes back with OpenGL ES. |
| **Renderer: OpenGL ES** | **Save bandwidth (Vulkan)** | Greyed out and shown Off. |
| **Any Potato mode switch**, or **View distance** Medium / Short / None | **Bloom** | Bloom is off while any of them is set. Far and Normal keep bloom. |
| **Shadows & light** Off | **Real-time shadows**, lens glows, light shafts | No real-time shadows while it is off. |
| **CRT** | **Upscaler** | The upscaler does nothing with CRT. |
| **Upscaler** | **Resolution**, **Display resolution** | The upscaler only works when the game's resolution is lower than its place on the screen. A lower Display resolution makes that place smaller, so there is less to enlarge. |
| **MSAA anti-aliasing** | foliage, fences, hair | With MSAA on (2× or 4×), their cut-out edges are smoothed too; without MSAA nothing changes. |
| **Resolution: Dynamic** | **Benchmark** | Dynamic never goes above the level the benchmark measured (for 30 or 60 FPS, whichever is on). Run the benchmark again after big changes. |
| **Performance profile** | resolution, 60 FPS, frame skip, MSAA, FXAA, texture filter, performance cores, Potato mode, view distance, bloom | A profile sets all of them at once. Changing one by hand makes the profile **Custom**. **Low** (since 1.1.0) = Frame skip Auto + View distance Short. |
| **Use performance cores** | Android's performance hint, helper threads | Uses the hint and the fastest cores; on phones with only two fast cores the helper threads go to the slower cores. |
| **Even frame pacing** | 90 / 120 Hz screens | On keeps pictures equally long on the screen (60 on 120 Hz); Off shows them sooner but less evenly. |
| **Real-time shadows** default | benchmark, GPU, processor, RAM | On by default only on capable devices with 4 GB RAM after a benchmark. |
| **Load shaders at start** | RAM | Needs 4 GB RAM or more. |
| **HD textures** | **Costumes** / **Weapons** (Mods) | *Original* keeps the game's own textures for the playable characters or the weapons while the rest uses the pack. |
| **Force controller detection** | keyboard | A real keyboard then counts as a controller: switch it off for keyboard and mouse. |
| **Reload without aiming** | Button Mapping | Only on the **Keyboard & Mouse** page, only for the keyboard. |
| **Alternate Controls** | Button Mapping (controller) | Alternate Controls keep their own layout; the controller mapping applies once they are off. |
| **Stack ammo** | **Refill ammo** | Refill fills up to the Stack ammo value (Standard: the normal maximum). |
| **Gyro from: Controller** | Android version | A controller's gyroscope needs Android 12 or later. |
| **Vibration: Controller** | Android version | A controller's motors need Android 12 or later. |
| **Invert vertical** (Comfort Controls) | mouse, the game's own option | Applies to touch, controller and mouse, and sets the game's own option; not to the gyro. |
| **Photo mode** | L3, P | While the option is on, L3 and P belong to photo mode. |

---

## Which features need more performance?

The base game runs natively and is the same on every device. How demanding it is depends mostly on the options you switch on. Two different parts of a phone can be the limit:

- **GPU-limited** (the graphics chip): the picture is too heavy. Lowering the **resolution** helps a lot.
- **CPU-limited** (the processor): the game's logic and the drawing commands take too long. Lowering the resolution helps little.

**How to tell which one you have**

- Run the **benchmark** (start page). Its result says **"Limited by: the graphics chip"**, **"the processor"** or **"the graphics chip, the processor close to its limit"**.
- Or set the resolution to **1×** for a moment. If the game is still slow, the processor is the limit.
- The **Information HUD** shows the game's FPS and the pictures on the screen.

**Cost of each option**

| Feature | Cost | Mostly on | Notes |
|---|---|---|---|
| **Resolution** above 1× (2× – 4×) | 🔴 High | GPU | Grows quickly with the number of pixels. Too high a level slows the whole game and makes the sound crackle (for example 3.5× or 4× on a Mali-G57): use **Dynamic** or the benchmark's level. |
| **60 FPS** | 🔴 High | GPU and CPU | Twice the pictures; every one must be ready in time. |
| **Real-time shadows** | 🔴 High | GPU | On by default only on capable devices. |
| **MSAA anti-aliasing** 2× / 4× | 🟠 Medium to high | GPU, memory | Worth it only when the chip holds more than the screen's resolution. |
| **View distance Far** | 🟠 Medium to high | CPU and GPU | Draws more of each level; the most expensive view distance. |
| **Depth of field** | 🟠 Medium | GPU | |
| **Bloom** | 🟠 Medium | GPU | More on very sharp screens. |
| **CRT**, **Sharpen**, **FXAA**, bloom on sharp screens | 🟡 Grows with the screen's pixels | GPU | **Display resolution** 1080p or 900p makes them cheaper on screens above 1080p. |
| **Upscaler** | 🟡 SGSR low, FSR about twice SGSR | GPU | Only when the resolution is lower than the screen's. |
| **Texture filter** 8× / 16× | 🟡 Low to medium | GPU | |
| **HD textures** | 🟡 Memory and loading | memory | Choose the pack size for your device; **Sharpness Half** needs less graphics memory. |
| **More enemies**, **Random enemies** | 🟡 Varies | CPU and GPU | Busy rooms get busier. |
| Generated mipmaps (automatic since 1.1.0) | 🟢 Low | memory | About 2 MB of graphics memory per room; distant floors shimmer less. |
| Information HUD, picture format, minimap | 🟢 Very low | | |
| Controls (gyro, swipe, latching, Alternate Controls, touch, keyboard and mouse) | 🟢 Very low | | Input only. |
| Most cheats, memory card import / export, error report | 🟢 None while playing | | |
| **Load shaders at start** | 🟢 None while playing | | A longer start instead of stutter later; needs 4 GB RAM. |
| **Potato mode**, **frame skip**, shorter **view distance**, lower **Display resolution** | ⬇️ Saves performance | | For weaker devices. |

**Try first on a GPU-limited phone**

1. **Resolution: Dynamic** (after a benchmark), or a lower fixed level.
2. **MSAA anti-aliasing** Off; use **FXAA** instead if you want smoother edges.
3. **Real-time shadows** Off, then **Depth of field** and **Bloom** Off.
4. On a screen above 1080p with CRT, bloom, FXAA or Sharpen: **Display resolution** 1080p or 900p.
5. Keep the **Upscaler** at Off or **SGSR**; FSR costs about twice as much.
6. **60 FPS** Off, or **Frame skip Normal**.
7. Try **Renderer: Vulkan**, above all with Mali graphics.

**Try first on a CPU-limited phone**

1. **Use performance cores** (Performance page; on in every profile).
2. **Frame skip Auto** (or **Aggressive** on a very slow processor). Normal helps only when the graphics chip lags.
3. **View distance Short** (or **None**): the game draws less of the far scene. In a PC measurement of the busiest view of the cable car ride, Short left out about a sixth of the drawing and None about two thirds.
4. **Potato mode:** Particle effects Less or None.
5. **60 FPS** Off: it needs every picture in time.
6. With OpenGL ES, **Merge draw calls** and **Vertex ring buffer** are experiments for phones with a slow driver (for example Mali). Vulkan does not need them.
7. **More enemies** and **Random enemies** Off.

Phones with only small processor cores (for example Samsung Galaxy A13) run the game slower than normal. Frame skip Normal cannot help there; Auto or Aggressive may.

**Recommended settings per device class**

These are starting points. The benchmark and its profile fit your device better. The project's [README](https://github.com/Andiweli/CubeEvil4-Android#readme) has a table of chips and how well they run.

| Class | Examples | Start with | Notes |
|---|---|---|---|
| **Strong** | Adreno 740 – 845 (Snapdragon 8 Gen 2 and newer), Immortalis, Mali-G1 | Profile **High** (60 FPS, Dynamic, FXAA or MSAA), **Real-time shadows** Characters and objects, **Load shaders at start** On, HD pack 512 or 1024 | Long play can make some phones hold their processor back even without a heat warning. If 60 FPS falls to 30 after a while, try a smaller HD pack, Dynamic instead of a fixed high level, view distance Normal, bloom and sharpen Light. |
| **Mid** | Adreno 619 – 735 (Snapdragon 7 series, 865 – 888, 8 Gen 1), Mali-G68 / G610 | Profile **Medium** (30 FPS, or 60 if the benchmark allows), Dynamic, FXAA, texture filter 4× – 8×, HD pack 512 | Real-time shadows only if the benchmark reached 3× at 30 or 2× at 60 FPS. The older chips of this class run best at a reduced resolution. |
| **Weak** | Mali-G52 / G57, Adreno 610 and older, PowerVR; phones with little RAM | Profile **Low** (Dynamic, Frame skip Auto, Potato mode, view distance Short, no 60 FPS), HD pack 256 or Sharpness Half, or no pack | Mali-G52 / G57 phones usually manage 1× – 2.5× at 30 FPS and 1× at 60. Try **Vulkan** on Mali. An Adreno 610 phone (Snapdragon 680) reached a steady 30 at 1× with Potato mode. PowerVR GE8320 and older Snapdragon 4 series are not recommended. |

**Graphics chip families**

- **Adreno** (Snapdragon): OpenGL ES is the default. For the real-time shadow default the app counts Adreno 640 and newer as strong, Adreno 610 and older as weak.
- **Mali** (many MediaTek and some Exynos and Tensor chips): try **Vulkan**; it can be faster there. *Vertex ring buffer*, *Merge draw calls* (OpenGL ES) and *Save bandwidth (Vulkan)* are aimed at Mali, but their gain is not measured on a Mali device yet. The app counts Mali-G52 / G57 as weak and Mali-G610 and newer as strong.
- **PowerVR:** counts as weak; use the Low profile.

**Screen refresh rate**

- **60 Hz:** 30 and 60 FPS both run evenly.
- **90 Hz:** 30 FPS runs evenly (three refreshes a picture); 60 FPS cannot be shown evenly, so 30 FPS (60 FPS off) is smoother.
- **120 Hz:** 60 FPS runs evenly with **Even frame pacing** on. The app asks the screen for 60 Hz when you return to the game. If 60 FPS still looks uneven (more likely with Vulkan on drivers without present timing), set the screen to 60 Hz in Android's display settings, or compare with OpenGL ES.

**Memory**

- **2 GB** is the minimum; **4 GB or more** is recommended.
- Below 4 GB: **Load shaders at start** is not available and **Real-time shadows** are not on by default.
- With less than about 2.8 GB, the benchmark suggests the **Low** profile.
- HD texture packs need memory: use 256 or **Sharpness Half** on weak devices.

**Shaders and first-time stutter**

An effect can stutter briefly **the first time it appears** while its shader is built. The app prepares the shaders it already knows ahead of time; with Vulkan this happens in the background right after installing (about a minute). With 4 GB RAM or more, **Load shaders at start** (Management) prepares all of them before you play.

---

## Known issues and notes

- **Debug source:** the whole game is playable, but bugs can still occur. The game is based on the source code of a debug build that dates several months before the release version. What differs from the final game, and which of the prototype's bugs CubeEvil4 fixes: [Debug prototype vs. final game](Debug-Prototype-vs-Final-Game).
- **First-time stutter** of effects while shaders are built (see [performance](#which-features-need-more-performance)). With 4 GB RAM or more, **Load shaders at start** (Management) avoids it.
- **60 FPS** (experimental): big torch flames can still flicker now and then.
- **Player characters** other than Leon (Ada, HUNK, Krauser, Wesker) are not made for the main game: bugs will occur with them.
- **Infinite health** does not stop the instant deaths of some attacks (chainsaw, grabs, boulders). **Invisibility:** bosses and scripted attacks still happen.
- A **resolution** higher than the graphics chip manages slows the whole game down and makes the sound crackle: use Dynamic or the level the benchmark found (Display → Resolution).
- Phones with only small processor cores run the game slower than normal: try **Frame skip Auto** or **Aggressive** (Performance).
- If a black strip stays on the camera's side of the screen, let CubeEvil4 use the full screen in the phone's own display settings ("Camera cutout" or "Full screen apps").

The full list is in the notes of each [release](https://github.com/Andiweli/CubeEvil4-Android/releases).

Found a bug? Keep "Record the error log" on (app menu → Management → Error log, on by default) and send the report right away (app menu → Management → **Send report**) on [Discord](https://discord.gg/AB3WVBqD5G) or in the [issues](https://github.com/Andiweli/CubeEvil4-Android/issues).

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
