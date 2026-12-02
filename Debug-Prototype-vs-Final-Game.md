# Debug prototype vs. final game

CubeEvil4 runs the code of a **debug build of Resident Evil 4** for the GameCube, dated **25 November 2004** (disc ID G4BE08). The code was decompiled so exactly that, built for the GameCube, it gives the very same program as on the debug disc, byte for byte.

That build is not the finished game. It was made shortly before release and still has developer tools inside, plus a number of things that were changed or fixed before the game went on sale. This page sums up what we know so far:

1. [What the prototype does differently from the final game](#1-what-the-prototype-does-differently), and what CubeEvil4 adapts so that the retail discs run with the prototype code
2. [Bugs of the prototype that CubeEvil4 fixes](#2-bugs-of-the-prototype-that-cubeevil4-fixes)
3. [What cannot be fixed, or is left as it is on purpose](#3-what-cannot-be-fixed-or-is-left-as-it-is)

**Words used on this page**
- **Patch:** a small, checked change to the original code, with a number (for example 0146). The original code itself stays untouched.
- **Debug discs:** the two discs of the prototype (G4BE08).
- **Retail discs:** the finished game from the shop: European (EU, G4BP08), American (US), Japanese (JP), and the Korean fan translation (KR) that is based on the Japanese release.

**How CubeEvil4 handles this:** CubeEvil4 always runs the prototype's code, also with retail discs. From the retail discs it only takes the data (rooms, models, texts, sound, movies). The debug discs stay the reference and play as the prototype does. Where the final game differs, CubeEvil4 follows the retail values **only with retail discs**. Bugs of the prototype that the final game does not have are fixed **for all discs**.

---

## 1. What the prototype does differently

### Weapons and merchant

- **Handcannon unfinished.** Its firepower is a placeholder (shown as "0.00" at the merchant), and the exclusive tune-up gives no infinite ammo. The retail game has real values and infinite ammo. *Fixed (patch 0146).*
- **Chicago Typewriter.** In the prototype it has 50 rounds and upgrades; in the EU release it has infinite ammo from the start. Finishing Assignment Ada also unlocked the wrong weapon (Handcannon instead of Typewriter). *Fixed (0162, 0154).*
- **Mine Thrower.** Level 4 (homing mines) showed firepower "0.0". *Fixed (0180).*
- **Merchant prices and stock.** The prototype has its own prices. Some examples (prototype → US → EU):

  | Item | Prototype | US | EU |
  | --- | --- | --- | --- |
  | Attaché Case XL | 60,000 | 73,000 | 73,000 |
  | Treasure maps | 10,000 each | 10,000 each | 3,000 / 6,000 / 9,000 |
  | TMP | 13,200 | 13,800 | 8,800 |
  | Mine Thrower | 23,000 | 23,000 | 4,800 |
  | First Aid Spray | 10,000 | 10,000 | 5,000 |

  The prototype also sells treasure maps outside their area and has its own restock for a second round. *Retail values are used with retail discs (0187).*
- **Weapon damage.** The retail releases have different damage tables. For example, in the EU release the Red9, the Blacktail and the rifle's exclusive are stronger, and the TMP does +40 % against Ganados. *Used with retail discs (0187).*
- **Merchant's "high price" line.** In the prototype (and the US release) it only comes from 30,000 pesetas after stage 1; the EU release always uses 10,000. *Matched to EU (0207).*
- **Doors.** In the prototype, magnums break a wooden door plank by plank, and thrown eggs act like explosives. In the final game a magnum breaks a wooden door with one shot, and eggs do nothing. *Fixed (0210).*
- **Silencer.** The prototype has a silencer item, but only the debug menu gives it. With it, nobody heard the Handgun at all, while the Punisher and the Blacktail stayed as loud as without it. CubeEvil4 offers it on the cheat page since 1.2.3. Version 1.2.4 makes it properly quiet: only enemies and birds within about 4 m hear the shot (our own addition, patch 0273).

### Enemies and Ashley

These are prototype bugs; see [part 2](#2-bugs-of-the-prototype-that-cubeevil4-fixes) for the fixes:
- A legless Regenerator's floor bite.
- Ganados falling silently when shot off roofs with heavy weapons.
- Kicked Ganados flying through doors.
- The dragon targets in r222.
- Ashley calling for help at the shooting range.

Two more differences:
- **Ashley's skirt reaction.** The prototype only checks whether Leon stands below her. The retail releases need Leon to actually look up. *Matched to retail for all discs (0217).*
- **The Mercenaries enemies.** The retail discs have rebuilt enemy lists. EU/JP send respawned Ganados in with a new way of moving, and the water world r402 was reworked with a new wave. *Used with retail discs (0165–0167).*

### Rooms

- **r101 (village, iron door):** after using the key, the prototype shows the wrong message, and the US release has the same bug. *Fixed for all discs (0127).*
- **Shooting gallery (r22c):** unfinished in the prototype, with debug keys left in. *Fixed, now as in the final game (0246, 0247).*
- **EU difficulty branches:** in r20b, r203, r211 and r214 the EU room data has walls, levers and items for Easy/Normal that the prototype doesn't know. Without an adaptation, some paths were blocked with EU discs. *Adapted (0138, 0141, 0145).*
- **r20e (Ashley and the armor statues):** the retail discs give the statues walls; the debug data has none. *See part 3.*
- **r11e (huts at the first El Gigante):** EU/JP place the items twice (table and floor). *Used with those discs (0182).*
- **r224 (lava hall):** EU/JP/KR show a "locked" note at the gate. *Used with those discs (0216).*

### The Mercenaries and playable characters

These are prototype bugs, all fixed:
- The stage select showed the locked characters' pictures (0158).
- Two clocks appeared after the first inventory (0160).
- "50PTASsec." was shown instead of "30sec." (0161).
- The title screen flashed after a round (0163).
- Leon started with the wrong pistol model (0184).
- Several problems with Krauser's arm (0173).
- Heads and hair at deaths by chainsaw or scythe (0175, 0185).
- Ada used Leon's camera (0177).
- A crash when closing the case in rooms with many lights (0190).

### Difficulty and censorship

- **Difficulty.** The prototype starts "New Game" on Normal right away. The EU release always asks (Professional / Normal / Easy), gives a shotgun from the start on Easy, and many rooms branch on it. The US release has no Easy, like the prototype. *Difficulty select, Easy shotgun and the room branches are built in with EU discs (0138–0141, 0148).*
- **Gore.** The prototype cuts gore only for the Japanese country code. CubeEvil4 plays JP and KR discs with the US gore (0147, 0212).

### Developer leftovers (only in the prototype)

- **Debug menu** with 34 tools: room jump, flags, weapons, life and more. In CubeEvil4 it opens by holding SELECT for 1 second, cut down to two tools, and only with debug discs.
- **Room select** on every new game, also with character and costume choice.
- **Editors** in the sub-screens (item maker, case maker), only with the debug displays on.
- **Lock-on aim**, which is a debug-menu option. CubeEvil4 offers it as "Auto aim".
- **Special costumes** directly selectable. CubeEvil4 has them as a cheat.
- **Unfinished parts:** a slow-motion mode, a silenced TMP and an unused player model (pl02). See part 3.

### Data and files

| | Debug prototype | Retail discs |
| --- | --- | --- |
| Disc ID | G4BE08 | US G4BE08 too, EU G4BP08, JP/KR G4BJ08 |
| Program | about 2.55 MB, with developer tools | about 2.17–2.19 MB |
| Debug-only files | debug font, room list, config, tool modules | missing |
| Text table | 2 placeholders "aaa" | 15 more texts (action button labels like HOP DOWN, FIRE) |
| Map goal places | 10 | 12 (EU/JP/KR one more) |
| Merchant map markers | 7 | 8 |
| Life meter name plates | empty | with names |
| "EMPTY" plate | one picture | EU: one per language |
| Chapter end enemy count | 3 digits | 4 digits |
| Opening movie | no subtitles | EU and JP with subtitles |

**Save games:** the EU save format is the same as the prototype's. That is why saves can move between debug and EU discs. US and debug discs use the same disc ID anyway.

### Menus, texts and languages

- **Title menu:** the prototype and US have START, LOAD and OPTIONS. EU adds "LANGUAGE SELECT"; in CubeEvil4 you choose the language in the app menu instead.
- **Radio screen, map, life meter, merchant text:** the retail releases changed their layout data. CubeEvil4 adapts each with retail discs, otherwise bars, pictures or the map would be missing.
- **Languages:**
  - The prototype is US English only. It has no cutscene subtitles, and its sub-screens are English only.
  - EU has English, German, French, Spanish and Italian. Its English has no cutscene subtitles either.
  - US is English, JP is Japanese.
  - KR is a fan translation of the JP discs.

  The language packs (Brazilian Portuguese, Russian, Arabic, Japanese and Korean for EU discs) are a feature of CubeEvil4, not a difference between the versions.

### What CubeEvil4 adapts so retail discs run

The debug and retail discs run side by side, and the debug disc stays unchanged. Every adaptation checks which disc is in:
- **Recognising the disc:** debug and US share an ID, so they are told apart by where the file table lies on the disc. Mixed discs (for example US disc 1 with debug disc 2) are refused.
- **Running without the debug files:** room for the larger EU core archive, debug text off, and a stand-in for the room list on a new game (0117–0119).
- **Reordering data on load:** Krauser's archive and Ada's rifle.
- **Texts and menus:** about 20 patches (0120–0129, 0132, 0135, 0136, 0142, 0150, 0164, 0168).
- **Rooms, difficulty, The Mercenaries, retail values:** see above.

In total, about 39 patches adapt CubeEvil4 to retail data.

---

## 2. Bugs of the prototype that CubeEvil4 fixes

These 32 patches fix bugs that the finished game does not have. They apply with **all discs**. "Since" is the first release that mentions the fix.

### Enemies

| Patch | What was wrong | Where | Since |
| --- | --- | --- | --- |
| 0095 | A legless Regenerator biting from the floor let go of Leon at once but kept biting: life dropped to 1, "SHAKE OFF" without a hold, then the kill bite. | Island, Regenerators | 0.42.0 |
| 0109 | Ganados shot off roofs, the cable car or walls with a shotgun, magnum or rifle fell without a scream. | Cable car r10f, roofs | 0.90.0 |
| 0115 | A kicked Ganado flying through the air passed through closed doors. | r100 house, The Mercenaries barn | 0.91.0 |
| 0152 | A chainsaw Ganado needed five Handcannon shots (each hit was capped). | Chainsaw enemies | 0.96.0 |
| 0155 | The dragon statues over the lava seemed unbreakable: their targets had 7,000 instead of 2,000 HP. | Castle, r222 | 0.96.1 |
| 0176 | A knee kick that didn't kill made only a dull thud instead of the hit sound and pain cry. | Kneeling Ganados | 0.96.7 |

### Ashley, rooms and doors

| Patch | What was wrong | Where | Since |
| --- | --- | --- | --- |
| 0110 | Ashley kept calling "Help!" in the shooting range's anteroom, because the targets counted as enemies. | Castle, r22c | 0.90.0 |
| 0210 | Magnums broke wooden doors plank by plank and only the hit lock of iron doors; thrown eggs acted like explosives. | All doors | 0.98.5 |
| 0246 | Shooting gallery unfinished: the second game came only in two levels, the special cap never came, the set bonus counted wrong, and debug keys were left in. | r22c | 1.1.0 |

### Weapons

| Patch | What was wrong | Where | Since |
| --- | --- | --- | --- |
| 0146 | Handcannon: firepower "0.00", no infinite ammo after the exclusive tune-up. | Merchant | 0.95.2 |
| 0154 | After Assignment Ada, the Chicago Typewriter never appeared at the merchant. | Merchant | 0.96.1 |
| 0162 | Chicago Typewriter with 20 or 50 rounds instead of infinite. | Merchant | 0.96.3 |
| 0172 | Krauser's bow showed a "0" in the case. | The Mercenaries | 0.96.7 |
| 0180 | Mine Thrower level 4 showed firepower "0.0"; wrong table with the scope. | Merchant | 0.96.8 |
| 0184 | In The Mercenaries, Leon held the story pistol's model instead of the Blacktail. | The Mercenaries | 0.96.9 |

### Menus and texts

| Patch | What was wrong | Where | Since |
| --- | --- | --- | --- |
| 0123 | The language blocks were mixed up (German radio lines in a French game). Only matters with EU discs. | Radio, texts | 0.92.0 |
| 0127 | After using the key, a text about a shelf appeared instead of "You used …". The US release has the same bug. | r101 iron door | 0.92.0 |
| 0144 | Leon's model in the inventory had no knife on his chest without the jacket. | Inventory | 0.95.1 |
| 0158 | The Mercenaries stage select showed the characters' pictures while they were still locked. | The Mercenaries | 0.96.2 |
| 0161 | Time items showed "50PTASsec. extended!"; now "30sec." as in the EU release. | The Mercenaries | 0.96.3 |
| 0163 | The title screen flashed briefly after a round. | The Mercenaries | 0.96.3 |
| 0183 | The tune-up sound was missing on a weapon's last tune-up. | Merchant | 0.96.9 |
| 0207 | The merchant's "high price" line only came above 29,999 pesetas from stage 2 on. | Merchant | 0.98.4 |
| 0247 | In the bottle cap display, X on an empty slot gave its cap (debug key). | Sub-screen | 1.1.0 |
| 0261 | A crash in the "no room in the case" question when buying. Only reachable with CubeEvil4's "Stack items" cheat. | Merchant | 1.1.5 |

### Characters, camera, The Mercenaries

| Patch | What was wrong | Where | Since |
| --- | --- | --- | --- |
| 0160 | Two clocks after the first inventory. | The Mercenaries | 0.96.3 |
| 0173 | Krauser's arm: no glow in the intro, could stay locked, a groan when cancelling, the intro froze at the hint. | The Mercenaries | 0.96.7 |
| 0175 | Chainsaw/scythe death: Krauser's head vanished; Ada kept her head while a white one fell. | The Mercenaries | 0.96.7 |
| 0177 | Ada used Leon's camera; her view was narrower than in the final game. | Ada | 0.96.7 |
| 0178 | Grabbed while zoomed with a rifle or binoculars: the camera stayed looking at the sky. | Everywhere | 0.96.7 |
| 0185 | When beheaded, Ada's hair stayed on the falling body. | The Mercenaries | 0.97.0 |
| 0190 | Crash when opening or closing the case in rooms with more than ten lights. | The Mercenaries barn, castle | 0.98.0 |

**Also fixed, though the final game has them too:**
- The Ganados' rockets looked broken with Ada, Krauser or Wesker (0211).
- Values the original code never set, which only the port made visible: an elevator crash (0101), and black X-ray monitors before the last boss (0224).

---

## 3. What cannot be fixed, or is left as it is

### Fixed in the picture or the data

- **English lines in the opening movie** ("1998 …", "Six years later …"). They are part of the movie picture itself, in every release; only the subtitles translate them.
- **No opening movie subtitles with debug and US discs.** Only the EU and JP movies have a subtitle track.
- **No English cutscene subtitles.** The prototype and the US release play English without subtitles, and the EU release shows none for English either. CubeEvil4 does the same.
- **Movies and cutscenes stay 4:3 with bars.** Movies are fixed pictures, and the cutscene bars belong to the original picture.
- **Ashley walks through the armor statues in r20e with debug discs.** The prototype data has no walls there. Fixing it would mean inventing walls. With retail discs it is correct.
- **Debug discs:** no arrow picture for Krauser's bow in the weapon wheel, and no own examine text for exclusive weapons. These pictures and texts don't exist on the debug disc.
- **Items floating about 5 cm above crates** (for example r227). The height is in the room data, and the original does the same.

### Only in the final game's code, not taken over

- **Many fine details of the EU Easy mode:** fewer or later enemies in several castle rooms, other timings in the r11c siege, the r214 lever shortcut on Easy, and more. What *is* taken over with EU discs:
  - the difficulty select,
  - every place where a path would otherwise be blocked,
  - the Easy shotgun,
  - the merchant values.
- **Balance differences between the versions** (ammo drops, mine fuse time, Matilda burst and others) are not taken over yet.
- **The EU confirmation question after choosing the difficulty.** Its texts exist only in Japanese; the EU languages have "aaa" there.
- **The EU result screen closing by itself** at the end of the game. A closes it, as in the prototype.
- **The Assignment Ada ending movie** alternates with each run, as in the prototype.
- **The JP title menu.** JP discs show the prototype's title menu.
- **US discs have no Easy**, like the original US release.
- **Debug discs keep the prototype's prices, damage, camera tables and The Mercenaries enemies, on purpose.** The debug disc stays the reference. Only the bug fixes of part 2 apply to it.

### Unfinished parts of the prototype

- **Slow motion:** no game code turns it on, and motions are missing.
- **Silenced TMP and player model pl02:** not reachable in the game, or they fit no character (loading hangs or crashes).
- **Ada has no knife:** the prototype has the knife button only for Leon and Krauser. Adding it would need own poses and motions for Ada.
- **Super Magnum reload with debug-menu levels:** the cartridges fly on their own. The debug menu allows a reload level that the game never gives; with levels from the merchant it does not happen.
- **Nine items 7 m below the start of r100:** a leftover without effect. The minimap hides them.

### Original behaviour that stays

- **"Infinite health" cannot stop some instant deaths** (chainsaw, grabs, boulders). The original code sets life to 0 directly in about 50 places.
- **Button mashing in QTEs on Professional** is as hard as in the original. The option "Gentler QTEs" makes it easier.

---

*This page sums up what the CubeEvil4 project found while porting, from the patch notes, the release notes and comparisons with the retail releases. It can be incomplete. If you know a difference that is missing here, tell us on [Discord](https://discord.gg/AB3WVBqD5G) or in an [issue](https://github.com/Andiweli/CubeEvil4-Android/issues).*
