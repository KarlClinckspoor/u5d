# How Ultima V works as a program

This document describes Ultima V: Warriors of Destiny for MS-DOS as software: how the
program is built, how it starts, how it keeps time, where it keeps its data and how the
pieces talk to each other. The game's rules (combat formulas, spells, prices, karma) are in
[MECHANICS.md](MECHANICS.md). How the decompilation was matched byte for byte is in
[MATCHING.md](MATCHING.md), the state of the work in [PLAN.md](PLAN.md), and what the work
taught in [LESSONS-DECOMPILATION.md](LESSONS-DECOMPILATION.md).

## Conventions

- Everything here was read from the source in this repository: `src/*.c`, `src/asm/*.ASM`,
  the headers, `src/u5d.lnk`, `tools/names.tsv` and the docs. **Nothing was checked in the
  running game.** No doc in the repository says the game was played to test a claim.
- A citation names the file and the function, then the original's module and offset, for
  example `party.c` EndTurn (ULTIMA 2ae8). ULTIMA offsets are in the resident code segment;
  an overlay offset is from the start of that overlay's file (MATCHING.md, "The layout of
  the binary"). Data addresses are DGROUP offsets (DS:xxxx). The names and addresses come
  from `tools/names.tsv` and the comments in the source.
- **(inferred)** marks a conclusion the code does not state. **(outside knowledge)** marks
  a fact that does not come from this repository.
- `RandomRange(a, b)` returns a value from a to b *inclusive*, and `Random(n)` returns 0 to
  n inclusive (n+1 values). See "Random numbers" below. Many comments in the source assume
  the upper bound is exclusive; where that changes a number, MECHANICS.md says so.
- The source uses two styles of name: descriptive (`EndTurn`) and address-based
  (`ULTIMA_20C8_Delay`, `D_5893_map_id`). Both are kept here as the source spells them.

## At a glance

| Topic | Short answer | Where |
|---|---|---|
| Language | C (MSC 5.1 and 5.0) plus hand-written 8086 assembly (MASM) | MATCHING.md, "Two compilers" |
| Memory model | in effect small: one code segment, one data segment, near calls, Pascal calling (`/Gc`) | MATCHING.md, "The layout of the binary" |
| Program size | `ULTIMA.EXE` plus 23 code overlays, `FLAMES.OVL` and `DATA.OVL` | `src/u5d.lnk` |
| Overlays | four overlay areas inside the one code segment, loaded by Phoenix PLINK86's overlay manager | `src/asm/PLMGR.ASM` |
| Copy protection | Origin's wrapper around the linked program, checking a key disk; the GOG release replaced it with a stub | `src/asm/PLSTART.ASM` |
| Video | loadable drivers `CGA.DRV`, `EGA.DRV`, `T1K.DRV`, `HER.DRV`, called through one far pointer | `src/asm/A0DE0.ASM`, `A0878.ASM` |
| Sound | PC speaker only, through PIT channel 2 | `src/asm/A2192.ASM` |
| Timing | a busy-wait loop calibrated against the 18.2 Hz BIOS tick | `src/asm/A0DE0.ASM`, `A2056.ASM` |
| World | 256x256 overworld and underworld in 16x16 chunks; 32x32 town maps; 8x8x8 dungeons | `outsubs.c`, `town.c`, `mainout.c` |
| Save | `SAVED.GAM` is a straight copy of DGROUP DS:55a6-6606 (0x1060 bytes) | `cast2.c` SaveGame (CAST2 10fe) |
| RNG | one 16-bit seed, rotate-and-xor step, seeded from the DOS clock | `src/asm/A2056.ASM` |

## Build and structure

### Source tree

| Path | What it holds |
|---|---|
| `src/ultima.c` | `main` (ULTIMA 0000) and the big tables: monster stats, spells, equipment, shops, the talk word table, file names |
| `src/*.c` (resident) | `logo.c`, `print.c`, `pollkey.c`, `waitkey.c`, `backspc.c`, `ustrlen.c`, `diskswap.c`, `swdisks.c`, `fileio.c`, `party.c`, `commands.c`, `world.c`, `view.c`, `visible.c`, `battle.c`, `lighthse.c` (MATCHING.md, "The resident C files") |
| `src/*.c` (overlays) | one or more files per overlay, for example `town.c` and `town2.c` for TOWN, `cmds.c`, `cmds2.c` and `cmdsb.c` for CMDS |
| `src/asm/*.ASM` | the routines that were hand-written assembly in the original, plus three that are assembly here only for the GOG target or because the C does not match yet |
| `src/vars.h`, `vars.c` | declarations of the shared variables; the data itself lives in the modules that own it |
| `src/structs.h` | record layouts: party members, actors, NPCs, schedules, monster stats, combatants |
| `src/funcs.h`, `macros.h`, `tiles.h` | prototypes, accessor macros, tile numbers |
| `src/u5d.lnk` | the link command file: processing order, overlay areas and sections, library |
| `tools/` | the build, link and compare tools (`dosbuild.py`, `u5link.py`, `match.py`, `check.py`) |
| `research/` | the measured rules for stack slots and memory (`research/RULES.md`) |

### Compilers and linker

The original was built with two compilers, MSC 5.1 and MSC 5.0, because some modules were
never recompiled after an upgrade. Five overlays contain one object from each. The assembly
modules were built with MASM. MATCHING.md, "Two compilers", lists how the two compilers'
output differs. The original was linked with Phoenix PLINK86plus 2.24; u5d links with its
own OMF linker, `tools/u5link.py`, from `src/u5d.lnk` (MATCHING.md, "The link").

### Two targets

`--target gog` (the default) builds the GOG release, a January 1992 patch of version 1.16.
`--target 1988` builds the October 1988 release, 1.16 for 720K disks. The differences in
code are small:

- The disk-swap prompt `DiskSwapMessage` (ULTIMA 2322): GOG takes the default drive instead
  of asking for a disk (`src/asm/A2322.ASM`, header comment).
- The start of the Ultima IV import `TransferFromU4` (INTRO 132a): GOG changes the map id and
  drives and skips a disk prompt (`src/asm/AINTRO2.ASM`, header comment).
- The first 35 bytes of the copy-protection wrapper (`src/asm/PLSTART.ASM`).
- One byte in `ULTIMA_1EF7_ConvertDriveLetter`: the highest drive letter accepted is E in
  1988 and Z in GOG (`src/asm/A1EAC.ASM`, header comment).

The C side switches with `RELEASE_1988`.

### The resident code, in address order

The resident code segment is laid out as follows (from `src/u5d.lnk` and the assembly
headers). Each line is one object of the original.

| CS range | Module | Holds |
|---|---|---|
| 0000 | `ultima.c` | `main` |
| 017e-0878 | runtime | 17 modules of `SLIBCR.LIB` and `LIBH.LIB` (MATCHING.md) |
| 0878-0d72 | `A0878.ASM` | video driver glue, the `vdp` parameters (DS:52ba) |
| 0d72 | `logo.c` | the Origin logo animation |
| 0de0-1850 | `A0DE0.ASM` | video detection and driver loading, timer set-up, resource loading and decompression, text windows |
| 1850 | `print.c` | `PrintString`, `PrintNumber` |
| 1b16-1b38 | `A1B16.ASM` | `ClearKbdBuffer` |
| 1b38 | `pollkey.c` | `PollKeyWithCursor` |
| 1b94-1dda | `A1B94.ASM` | text windows, charsets, `PollKey` |
| 1dda | `waitkey.c` | `WaitForKeystroke`, `IntroGetString` |
| 1eac-1fa0 | `A1EAC.ASM` | default drive, drive letters, text colours |
| 1fa0 | `backspc.c` | `Backspace`, `ToUpper` |
| 2056-216c | `A2056.ASM` | time, random numbers, delays |
| 216c | `ustrlen.c` | the game's `strlen` |
| 2192-2320 | `A2192.ASM` | PC speaker sound |
| 2320-256e | `diskswap.c`, `A2322.ASM`, `swdisks.c` | disk prompts, `SwitchDisks` |
| 256e | `fileio.c` | `ReadFileFromDisk`, `WriteFileToDisk` |
| 266c | `party.c` | party rows, damage, `EndTurn`, walkable tiles, wind, traps |
| 3072 | `commands.c` | `ProcessCommand` and the saved-game data |
| 400c | `world.c` | ring regeneration, ambient sound, animation, moongates, sky, `AdvanceTime` |
| 51a0 | `view.c` | `PutActorsInView`, `IsEnemy`, `DrawMap`, `UpdateFrame` |
| 5a28 | `visible.c` | `BuildVisibilityMap`, `BuildView`, `BuildLightMap` |
| 5f86 | `battle.c` | `SpecialMapHandler`, `Combat`, `Camping`, combatants |
| 6f1e-7040 | `A6F1E.ASM` | `CompareWord`, tile animation, distance |
| 7040 | `lighthse.c` | the lighthouse beams |
| 71aa-72e0 | `A71AA.ASM` | clock tiles, text scrolling, `ReadFile`, `WriteFile` |
| 72e0-7780 | `PLMGR.ASM` | PLINK86's overlay manager and start-up |
| 81d0-86f0 | `PLSTART.ASM` | Origin's copy-protection wrapper (overwritten by overlay area 1 once it has run) |

### Overlays

Overlays are raw code images with no header (INTRO is the exception, with a 16-byte
relocation header) loaded into one of four areas of the same code segment
(MATCHING.md, "The layout of the binary"; `src/u5d.lnk`):

| Area | Base | Overlays |
|---|---|---|
| 1 | 0x81d0 | TOWN, MAINOUT, DUNGEON, INTRO (base 0x81c0) |
| 2 | 0xa290 | FLAMES, NPC, COMBAT, BLCKTHRN, LOOKOBJ, DNGLOOK, OUTSUBS, SHOPPES, ENDGAME |
| 3 | 0xbf80 | SJOG, CMDS, CAST, TALK |
| 4 | 0xe1e0 | CAST2, ZSTATS, COMSUBS, SHOPPES2, SHOPPES3, FONT |

What each overlay does, from its functions:

| Overlay | Job |
|---|---|
| INTRO | title sequence, main menu, Ultima IV import |
| FONT | character creation (the gypsy), the intro story, justified text |
| MAINOUT | the overworld main loop, movement, vehicles, monster spawning and movement |
| OUTSUBS | overworld helpers: chunk loading, apparitions (level-up), shards, hazard tiles |
| TOWN | town, castle, keep and dwelling main loop, guards, Shadowlord effects |
| NPC | NPC schedules and pathfinding |
| DUNGEON | the dungeon main loop and first-person movement |
| DNGLOOK | dungeon drawing assets and the dungeon View command |
| COMBAT | combat rounds, monster AI, to-hit and damage |
| COMSUBS | combat helpers: missiles, melee blows, monster specials, aiming |
| CMDS | rest and camping, boarding, cannons, torches, yell, mix |
| CAST, CAST2 | spells, potions, scrolls, shrines, the Codex, saving the game |
| SJOG | search, jimmy, get, chests and turn upkeep |
| TALK | conversations |
| LOOKOBJ | Look and View on the surface, the sky |
| SHOPPES, SHOPPES2, SHOPPES3 | shops, pubs, shipwright, inns |
| ZSTATS | the Ztats screen and equipping |
| BLCKTHRN | capture at Blackthorn's palace, death and resurrection |
| ENDGAME | the ending screens and certificate |
| FLAMES | two tiny routines whose return address is used as a scratch buffer (`AFLAMES.ASM`) |

A call into an overlay goes through a 12-byte stub in the resident code: a far call to the
overlay manager `$OVLYV` (072e:02ec), the overlay number, and a far jump to the target.
Numbers count from 1 in the order of the file-name table: TOWN 1, MAINOUT 2, ... FONT 23,
DATA 24 (MATCHING.md). `tools/u5link.py` writes these stubs.

Because overlays of one area share memory, a routine in area 2 cannot call one in another
area-2 overlay and expect both to stay loaded **(inferred)** from the layout. The split of
COMBAT (area 2) from COMSUBS (area 4) and of CAST (area 3) from CAST2 (area 4) fits that.

### DATA.OVL

`DATA.OVL` is a 16-byte header followed by the whole data segment from DS:0000. All string
literals are in it. Each module's strings and static data sit at a fixed DS offset in link
order (MATCHING.md). The program reads it at start-up **(inferred)** from it being DGROUP;
the loading code is in PLINK's start-up in `PLMGR.ASM`, which this document did not trace.

## Boot

The order of events from the EXE entry point to the first turn:

1. **Origin's wrapper** (`PLSTART.ASM`, CS:81d0). In the 1988 release it decrypts itself,
   checks the key disk and reads the real entry point and stack (072e:0322 and 1b38:0800)
   before jumping there (MATCHING.md, "Origin's wrapper and its stack"). In the GOG release
   the first 35 bytes are a stub that sets that stack and returns to PLINK's start-up, so
   the rest of the wrapper never runs (`PLSTART.ASM` header).
2. **PLINK86 start-up** (`PLMGR.ASM` `PLINK_START`, 072e:0322) prepares the overlay manager
   and passes control to the Microsoft C start-up, which calls `main` **(inferred)** from
   the names; this document did not trace `PLMGR.ASM`.
3. **`main`** (`ultima.c`, ULTIMA 0000):
   - reads the first command-line argument's first letter: `C`, `H`, `T` or `E` forces the
     CGA, Hercules, Tandy or EGA driver;
   - sets the disk-swap handler to `DiskSwapMessage`;
   - takes the default drive; a drive of `C` or higher means a hard disk, otherwise floppies;
   - calls `INTRO_0986_Main` (INTRO 0986).
4. **`INTRO_0986_Main`** (`intro2.c`):
   - fills `tileFrames` with the identity mapping;
   - `DetectVideo` (ULTIMA 0de0) and `InitTimer` (ULTIMA 1158);
   - forces CGA on a Tandy with `memorySize < 0x170` (from INT 12h);
   - `LoadVideoDriver` (ULTIMA 0e94) until it succeeds, then `InitializeVideoDriver`;
   - on CGA and Hercules, renames every `*.16` entry of `fileNames` to `*.4`;
   - allocates the page buffer (`GRAP_06_AllocPageBuffer`), exiting if that fails;
   - loads the two charsets (`ibm.ch`, `runes.ch`, or `.hcs` for Hercules);
   - unless `J` was already pressed, plays the Origin logo, the Lord British animation and
     the title (`DisplayTitle`, INTRO 05b0) and the story (`PlayIntroStory`, FONT 04a4);
   - seeds the random generator from the clock;
   - shows the main menu: Journey Onward, Create, Transfer, Introduction,
     Acknowledgements, Return to the View.
5. **Journey Onward** loads `SAVED.GAM` into DS:55a6, refuses if the first party name is
   empty ("No active game"), loads `SAVED.OOL` and splits it into `BRIT.OOL` and
   `UNDER.OOL` on the Britannia disk (`intro2.c`, around 0ead-0f26).
6. Back in `main`, the main game loop starts.

A side detail: the intro reads `BRITISH.PTH` (the Lord British animation path) into the
saved-game area DS:55a6 as a scratch buffer, before any saved game is loaded (`intro2.c`).

## Main loop and timing

### The outer loop

`main` (ULTIMA 00b8-016e) dispatches on `mapId` (DS:5893):

| mapId | Loop |
|---|---|
| 0 | `MainoutEntry` (MAINOUT 0d22), which runs `MainoutMainLoop` (MAINOUT 0a84) |
| 1-0x20 | `TownEntry` (TOWN 11f0) then `TownMainLoop` (TOWN 141e) |
| 0x21 and up | `SwitchDisks(2)` then `DungeonMainLoop` (DUNGEON 0e2e) |

When a town or dungeon loop returns, `main` switches to disk 1, waits for `BRIT.DAT` to be
present and rereads the overworld actors from `BRIT.OOL` or `UNDER.OOL`
(`GetWorldSavefile`, OUTSUBS). If the party is now on the underworld it switches to disk 5,
waits for `UNDER.DAT` and writes those actors back. The loop ends, and the program restores
the video mode and exits, when `MainoutEntry` returns with `mapId` still 0. Why the actors
are read and then written to the same file is not explained in the code; see open questions.

Combat is not a separate `mapId` loop. `Combat` (ULTIMA 6150), `SetUpCombat` (ULTIMA 6bc2)
and `CombatMainLoop` (COMBAT 0b94) are called from inside the other loops. During combat
`mapId` is set to 0xff, and any `mapId` above 0x7f counts as combat for spells
(`cast.c` CastSpellCmd, CAST 0dba).

### Inside a mode loop

Each mode loop reads a key, runs the command, and ends the turn. The shared pieces:

- `ProcessCommand` (`commands.c`, ULTIMA 3178) handles the letters A to Z and the control
  keys common to every mode: Ctrl-B toggles the key buffer, space passes.
- Each mode adds its own commands; the overworld, town and dungeon loops handle Ctrl-K
  (show karma), Ctrl-E (exit), Ctrl-V (prints "1.16") and Ctrl-S (sound).
- `EndTurn` (`party.c`, ULTIMA 2ae8) applies poison, food and regeneration, then
  `AdvanceTime` (`world.c`, ULTIMA 4f7c) moves the clock. MECHANICS.md has the rules.
- `UpdateFrame` (`view.c`, ULTIMA 5910) and `DrawMap` (ULTIMA 56ac) redraw.

There is no fixed frame rate. The game waits for a key, animating tiles while it waits.
Delays are measured in BIOS ticks or calibrated busy loops (below).

### Timer calibration

`InitTimer` (`A0DE0.ASM`, ULTIMA 1158):

- installs handlers for INT 24h (critical error) and INT 23h (Ctrl-C);
- calls `ULTIMA_11B4_CalibrateTimer`, which counts how many passes of a loop fit into a BIOS
  timer tick (INT 1Ch) and scales the count into `timerCalibration`;
- reads the memory size with INT 12h into `memorySize`.

`WaitTicks` (`A2056.ASM`, ULTIMA 20fa) hooks INT 1Ch and waits for a number of ticks. It is
skipped for a one-tick wait when `timerCalibration` is 0xF0 or less (a slow machine).
`ULTIMA_20C8_Delay` is a busy loop scaled by the calibration, used for short waits and for
sound. `WaitFrames` (`commands.c`, ULTIMA 3ae6) redraws the map a given number of times,
one tick apart, and does nothing while the view is off.

The main menu sets `timerCalibration` to 0x113 while it polls for a key and puts the
measured value back afterwards (`intro2.c`, around 0d4d). This keeps the menu animation's
speed the same on every machine **(inferred)**.

## Memory and data structures

### The data segment

DGROUP is laid out by module, in link order. The big regions:

| DS range | What |
|---|---|
| 0000-55a6 | strings, tables, module data (monster stats at 13bc, flags 153c, map names 1e3a, moon phases 1eda, talk word table 24ea, file names 25ea, video parameters 52ba, text windows 535e) |
| 55a6-6606 | **the saved game** (`saveStart` to `saveEnd`), written whole to `SAVED.GAM` |
| 6608-6a08 | the 1 KB map buffer `D_6608_map` |
| 6a08 and up | working buffers: saved actors (a9fc), view tiles (ab02), view actors (ac64), combat or light map (ad14), search grid pointer (b11c), tile frames (b11e), scratch (b21e), item counts (b9ee), combatants (ba14) |

`vars.h` lists every shared variable with its address and, for the saved game, the offset
the Ultima Codex gives (the comment at the top of `vars.h` says the Codex was used where
the code does not say).

### The saved game block

Because the save is one block copy, every variable that must persist sits between DS:55a6
and DS:6606. The main ones (`tools/names.tsv`, `vars.h`):

| DS | Name | What |
|---|---|---|
| 55a8 | `party` | 16 party records of 32 bytes (`S_55a8` in `structs.h`) |
| 57a8 | `food` | food |
| 57aa | `gold` | gold |
| 57c0 | `equipment` | counts of each equipment item |
| 57f0 | `mixedSpells` | mixed spells per spell |
| 5850 | `D_5850_reagents` | the eight reagents |
| 585b | `partyCount` | members in the party |
| 5874 | `year` | year; month 587d, day 587e, hour 587f, minute 5881 |
| 587a | `statusIcon` | party-wide spell status letter (P, Q, T, C, N, ...) |
| 587b | `activePlayer` | the active member, or 0xff for all |
| 587c | `partyTile` | the party's shape |
| 5888 | `karma` | karma |
| 588b | `turnCount` | turns, capped at 255 |
| 588e | `protectTurns` | turns left on the party status |
| 5892 | `windDir` | wind direction |
| 5893, 5895, 5896 | `mapId`, `mapLevel`, `mapX` (mapY at 5897) | where the party is |
| 595a | `dungeonMap` | 0x200 bytes: the current dungeon, 8 levels of 8x8 |
| 5b5a | `npcKilled` | which NPCs are dead |
| 5c5a | `actors` | 32 actors of 8 bytes (`ActorFmt`) |
| 5d5e | `npcSchedules` | the current town's NPC schedules |
| 5f5e | `npcs` | the current town's NPCs (`NpcFmt`, 16 bytes) |
| 659e | `npcTypes` | the current town's NPC types |

The party record (`S_55a8`) holds name, gender, class, status letter, the four stats, HP,
max HP, experience, level, months at an inn, a `defense` byte, six equipment slots (helm,
armour, two hands, ring, amulet; 0xff for none) and the inn map where a left-behind member
waits.

### Actors

An actor (`ActorFmt`, `structs.h`) is 8 bytes: base tile, animated tile, x, y, level, a
value byte (hull for a ship, HP for a monster in combat, the item for an object), an
animation state byte and an extra byte (skiffs aboard a frigate). Actor 0 is the party.
Monsters, ships, horses and objects on the overworld are all actors.

The overworld actors are not part of the saved block. They live in `BRIT.OOL` (surface) and
`UNDER.OOL` (underworld), 32 actors each (0x100 bytes), and are swapped in and out of
`actors` when the party enters or leaves a map (`main`, `mainout.c` LoadDungeon,
MAINOUT 0790). `SAVED.OOL` is the two files back to back (0x200 bytes).

During combat the map's actors are copied to `savedActors` (DS:a9fc) and `actors` holds the
combatants **(inferred)** from the name and the comment "actors during combat" in `vars.h`.

### Combatants

`combatants` (DS:ba14) is a list of 8-byte `CombatEntity` records: HP, dexterity, flags
(0x80 player, 0x40 monster), the index into the party or monster tables, and the actor
index (`structs.h`). `curCombatant` holds whose turn it is.

## World representation

### Map ids

| mapId | Place |
|---|---|
| 0 | the overworld; `mapLevel` 0 is Britannia's surface, above 0x7f the underworld |
| 1-8 | `TOWNE.DAT` maps |
| 9-16 | `DWELLING.DAT` maps |
| 17-24 | `CASTLE.DAT` maps |
| 25-32 | `KEEP.DAT` maps |
| 0x21 and up | dungeons (`mapId` = dungeon index + 1 from `DUNGEON.DAT`) |
| 0x40 | set after the intro, before a game is loaded |
| 0x41 | set by Journey Onward |
| 0xff | combat and rest |

For town maps, the file is chosen by `(mapId - 1) >> 3` and the record by the map's level
offset plus `mapLevel`; each level is 1 KB, 32x32 tiles (`town.c` LoadTownMap, TOWN 0408).
The table `mapNames` (DS:1e3a) is not indexed by `mapId` in any simple way, so this
document does not name maps by number.

### The overworld

The overworld is 256x256 tiles in 16x16 chunks. `BRIT.DAT` and `UNDER.DAT` hold the
chunks; for the surface a chunk index of 0xff means a chunk of all water (tile 1)
(`outsubs.c` LoadChunk, OUTSUBS 0098). Only four chunks are in memory at once, as a 32x32
window in `D_6608_map` (union `S_6608_Map`: `overworld[4][16][16]` or `town[32][32]`).
`LoadViewChunks` (OUTSUBS 01b4) reloads the window as the party moves.

Some tiles are changed as they are loaded: sealed dungeon entrances and destroyed shrines
get other tiles **(inferred)** from the special cases in `LoadChunk`.

### Towns

A town map is one 32x32 level loaded into `D_6608_map` (`LoadTownMap`, TOWN 0408), with its
NPC file (`npc.c` LoadNpcFile, NPC 0000): 0x200 bytes of schedules, 0x20 of NPC types, 0x20
of dialog numbers for the eight maps of that file. `SwapDayNightTiles` (TOWN 0170) changes
tiles by the hour.

### Dungeons

`DUNGEON.DAT` holds one 0x200-byte record per dungeon, read into `dungeonMap`
(`mainout.c` LoadDungeon, MAINOUT 0790): 8 levels of 8x8 cells. A cell's high nibble is its
kind and the low nibble a detail (MECHANICS.md, "Dungeons"). Rooms are separate maps in
`DUNGEON.CBT` loaded by `EnterRoom` (DUNGEON 0000). Combat maps for the overworld come
from `BRIT.CBT`.

### Tiles

Tiles are bytes. `IsWalkableTile` (`party.c`, ULTIMA 2c4c) decides passability by the
moving thing's move type (`moveType[tile >> 2]`): normal, sea monster, flying, horse,
ghost, skiff, frigate, rotworm, corpser, whirlpool, sand trap. Tile numbers used in code
are in `src/tiles.h`.

## Rendering

### Video drivers

`DetectVideo` (`A0DE0.ASM`, ULTIMA 0de0):

- reads the machine id byte at F000:FFFE: FD and FF give machine type 0, FC gives 2, others 6;
- for FF only, searches the BIOS area for "Tandy" and, if found, sets machine type 3 and
  the Tandy driver (FD, the PCjr, jumps past the other tests to code at 0e83);
- asks INT 10h AH=12h for an EGA;
- checks port 3BAh for a Hercules card.

The driver ids are 0 CGA, 1 EGA, 2 Tandy, 3 Hercules (`structs.h` `VideoDriverParams`).
`LoadVideoDriver` (ULTIMA 0e94) loads `CGA.DRV`, `EGA.DRV`, `T1K.DRV` or `HER.DRV` and
stores its entry in `DRIVERENTRY`. Every graphics call (`GRAP_xx_...` names, such as
`GRAP_51_PutTile` at ULTIMA 10e0) goes through that far pointer with a function number in a
register **(inferred)** from the call sites in `A0878.ASM` and `AINTRO.ASM`.

Colours depend on the driver: on EGA and Tandy the C code sets 16-colour values; on CGA
and Hercules it keeps the 4-colour defaults (`intro2.c`, 0a1a). On CGA and Hercules the
picture files are the `.4` versions.

### Resources

`LoadResourceFile` (ULTIMA 0fae) and `LoadTileset` (ULTIMA 0ff4) load pictures.
`ULTIMA_1588_IsFileCompressed` checks a name against `fileNames` (DS:25EA): the files in
that table are compressed and are expanded through a second memory segment,
`LZWSEGMENT` (`A0DE0.ASM`). The method is LZW **(inferred)** from that name and from the
constants 0x102 and 0x200 noted next to the reader's variables in `vars.h`.

### The tile view

On the overworld and in towns the screen shows an 11x11 tile view
(`visible.c` BuildView, ULTIMA 5d0a):

1. `BuildLightMap` (ULTIMA 5e4a) marks the cells lit by lamps, fires and moongates into a
   32x32 light map (`combatMap` outside combat).
2. `BuildVisibilityMap` (ULTIMA 5a28) does a breadth-first walk out from the party with a
   256-entry queue. `IsTransparentTile` (ULTIMA 5dfe) decides what blocks sight; door-like
   tiles are transparent only at distance 1.
3. Hidden cells get 0xff in `viewTiles` (0x20 bytes a row).
4. `PutActorsInView` (ULTIMA 5394) places the party and actors, choosing sitting, sleeping
   and climbing shapes from the tile under them.
5. `DrawMap` (ULTIMA 56ac) draws the view through `tileFrames`, the table that maps each tile
   to the frame drawn this moment, which is how water and fields animate.

The light level comes from `AdvanceTime` and the light spells and torches (MECHANICS.md,
"Time and light"). `AnimateLighthouse` (`lighthse.c`) turns the beams of the lighthouse
lamps in the dark.

### The dungeon view

The dungeon is drawn in first person by `DrawView` (DUNGEON 1a90) from images loaded by
`LoadDungeonImages` (DNGLOOK 109e) out of `DNG1.16` to `DNG3.16`. This document did not
trace the drawing routine in detail.

### Text

Text goes into numbered text windows (`textWindows`, DS:535e, 8 bytes each: edges, cursor,
colours, flags) through `PrintChar` (ULTIMA 16ba) and `PrintString`. Control characters
clear a window and centre text (`CTRL_CHAR_CLEAR_WINDOW`, `CTRL_CHAR_CENTER_TEXT`). Two
charsets are loaded, the normal one and runes; talk scripts can switch to runes
(`talk.c`, code 0x8e). `PROPORT.PCS` holds a proportional font used by `DrawJustifiedText`
(FONT 0000) **(inferred)** from its place first in `fileNames` and FONT's use of glyph images.

## Input

`PollKey` (`A1B94.ASM`, ULTIMA 1d5e) reads the BIOS keyboard. Arrow keys are translated
through `ARROWKEYCODES` and `SPECIALKEYTABLE`. `PollKeyWithCursor` (`pollkey.c`) shows a
cursor while it waits; `WaitForKeystroke` (`waitkey.c`) waits for any key. The key buffer
can be switched off with Ctrl-B; when it is off, `ClearKbdBuffer` (`A1B16.ASM`) empties the
BIOS buffer **(inferred)** from the names. The game starts with the buffer off
(`keyBufferOff = 1` in `main`).

## Sound

All sound is the PC speaker, driven through PIT port 42h and the speaker gate at port 61h
(`A2192.ASM`):

| Routine | CS | What |
|---|---|---|
| `AudioPulse` | 2192 | a timed pulse |
| `AudioWhiteNoise` | 223c | noise |
| `AudioTone` | 22c0 | a tone of a given frequency and length |
| `PCSpkOn`, `PCSpkOff` | | the speaker gate |

The C code builds effects from these: footsteps, the Blackthorn fanfare (four tables of
frequencies and lengths in `blckthrn.c`), the clock chimes in `AdvanceTime`, and ambient
sounds in `world.c`. `soundOn` (Ctrl-S) turns sound off.

## File I/O and formats

### Low level

`ReadFile` and `WriteFile` (`A71AA.ASM`, ULTIMA 7234 and 7296) use DOS functions 3Dh (open),
42h (seek), 3Fh (read), 3Ch (create), 40h (write) and 3Eh (close). They return 0 on failure.

`ReadFileFromDisk` (`fileio.c`, ULTIMA 256e) loops until a read succeeds. When the current
disk is 3 and no drive is set for it, it first calls `DiskSwapMessage`. `WriteFileToDisk`
waits for the file to exist, sets the error handler to `WriteError` ("Your disk may be
write-protected. Try again.") for the write, and puts `DiskSwapMessage` back.

### Disks

The game thinks in disk numbers. `SwitchDisks` (`swdisks.c`, ULTIMA 251e) maps disks 2 and
5 to disk 1, records the current disk and sets the DOS default drive from `diskDrives[]`.
From the call sites: disk 1 holds the Britannia data, disk 2 the dungeons, disk 3 the saved
game, disk 5 the underworld (`main`, `cast2.c` SaveGame, `mainout.c` LoadDungeon). That disks
2 and 5 share disk 1 suggests one layout where those files sit together **(inferred)**.

### Files

| File | Read or written by | Contents |
|---|---|---|
| `SAVED.GAM` | intro (Journey Onward), `SaveGame`, character creation, U4 import | DS:55a6-6606 |
| `SAVED.OOL` | the same | `BRIT.OOL` + `UNDER.OOL` |
| `BRIT.OOL`, `UNDER.OOL` | `main`, MAINOUT | 32 actors each |
| `INIT.GAM`, `INIT.OOL` | character creation | the starting game |
| `BRIT.DAT`, `UNDER.DAT` | OUTSUBS | overworld chunks; for the surface a chunk index |
| `TOWNE`, `DWELLING`, `CASTLE`, `KEEP` `.DAT` | TOWN | 32x32 maps, 1 KB per level |
| the same names `.NPC` | NPC | schedules, types, dialog numbers |
| the same names `.TLK` | TALK | a count, then (dialog number, offset) pairs, then the scripts (`talk.c` StartTalk comment, citing the Ultima Codex) |
| `DUNGEON.DAT` | MAINOUT | 0x200 bytes per dungeon |
| `DUNGEON.CBT`, `BRIT.CBT` | DUNGEON `EnterRoom`, `battle.c` | room and combat maps, 0x160 bytes each |
| `LOOK2.DAT` | LOOKOBJ | Look descriptions |
| `SIGNS.DAT` | LOOKOBJ | sign texts |
| `KARMA.DAT` | OUTSUBS, BLCKTHRN | the apparition's speeches |
| `SHOPPE.DAT` | SHOPPES | shop texts |
| `STORY.DAT` | INTRO | the intro story |
| `END.DAT`, `ENDMSG.DAT` | ENDGAME | ending texts |
| `QUESTION.DAT` | FONT | the gypsy's questions |
| `MISCMAPS.DAT`, `MISCMSG.DAT` | BLCKTHRN, CAST2, ENDGAME, FONT (maps); BLCKTHRN, CAST2 (messages) | small maps and messages |
| `BRITISH.PTH` | INTRO | the Lord British animation path |
| `PARTY.SAV` | INTRO | an Ultima IV saved party for import |
| `*.16` / `*.4`, `*.BIT`, `PROPORT.PCS` | resident loaders | pictures, tiles, fonts |

The owners in the second column come from where each name appears in `src/`; the
contents column for the less used files is inferred from the routines that read them.

### Saving

`SaveGame` (`cast2.c`, CAST2 10fe) asks "Save game?", reads `UNDER.OOL` and `BRIT.OOL` into
`scratch`, rewrites `UNDER.OOL` if needed, switches to disk 3 and writes `SAVED.GAM` (DS:
55a6, 0x1060 bytes) and `SAVED.OOL` (0x200 bytes). Character creation (`font.c`
CreateCharacter, FONT 0b0a) and the U4 import (`intro2.c` TransferFromU4, INTRO 132a) write
`SAVED.GAM` the same way.

## Conversation and scripting

### Talk scripts

`TalkToNpc` (`talk.c`, TALK 031e) looks at the NPC's dialog number:

| Number | Meaning |
|---|---|
| 0 | no response |
| 1-0x7f | an entry in the map's `.TLK` file |
| 0x81-0x88 | a merchant (open only in the right schedule slot) |
| 0xfd | "Don't hurt me" |
| 0xfe | "Begone" |
| 0xff | the tribute collector (password "IMPE") |

`StartTalk` (TALK 127e) reads the script into `scratch` and runs it. Bytes below 0x81 index
the word table `wordTable` (DS:24ea, 0x80 common words such as "which", "since" and
"need"; `SHOPPE.DAT` uses the same table from 0x80, `vars.h`); higher bytes are codes:

| Code | Effect |
|---|---|
| 0x81 | the Avatar's name |
| 0x82 | end |
| 0x83 | pause |
| 0x84 | join the party (`Join`, TALK 080a) |
| 0x85 | pay gold (three ASCII digits follow; `PayGold`, TALK 05b6) |
| 0x86 | give an item (`ReceiveItem`, TALK 0682) |
| 0x87 | "or" |
| 0x88 | ask the player's name |
| 0x89, 0x8a | karma +1, -1 |
| 0x8b | call the guards |
| 0x8c | if the NPC has met the party, go to the label in the next byte (0xff: ask what to talk about) |
| 0x8e | switch to the rune charset |
| 0x8f | wait |
| 0x91-0x9f | labels |
| 0xfe | two bytes follow: go to the label in the second if karma is at least the first |
| 0xff | ask what the player wants to talk about (`AskInterest`, TALK 0b04) |

The table above is from the `switch` in `ProcessChar` (TALK 0f32), `ProcessCodeArgument` and
their comments.

### Cutscene scripts

`RunScript` (`blckthrn.c`, BLCKTHRN 00be) plays short scripted scenes at Blackthorn's palace:
the threat, the guards entering, the release, Blackthorn leaving. Scripts are byte arrays
(`scriptThreat`, `scriptGuardsEnter`, `scriptRelease`, `scriptBlackthornLeaves`). Move codes
0x10-0x23 pick an actor and a direction (`MoveActorOf`). Other codes print text or play the
fanfare.

## AI

### Overworld monsters

`MonstersTurn` (MAINOUT 1a60) calls `ActorTurn` (MAINOUT 198c) for each moving actor.
An actor in range (`InChaseRange`, MAINOUT 14ea) moves toward the party
(`MoveTowardParty`, MAINOUT 17d4), otherwise moves at random (`MoveRandomly`, MAINOUT
16fc). Pirate ships fire (`PirateFire`, MAINOUT 1168); adjacent monsters attack
(`ActorAttack`, MAINOUT 131a), which starts combat. New monsters appear through
`SpawnChance` (MAINOUT 0d8c), `PickWeighted` (0e04), `MonsterForTile` (0e4e) and
`SpawnMonster` (0fc4).

### NPC schedules

Each town NPC has a schedule (`NpcScheduleFmt`, 16 bytes): three entries of type, x, y and
level, and four times. `ScheduleSlot` (`ANPC.ASM`, NPC 12e0) picks the entry in force for
the hour; its header notes that the answer for the fourth time is 1, not 3, in the original.
`MoveNpcs` (NPC 0db4) runs every NPC; `ActBySchedule` (NPC 0d00) stands still, wanders near
or freely, follows, or pursues or flees the Avatar. Pathfinding is `BuildSearchGrid` (NPC
01d2), `SearchPath` (NPC 032c) and `BuildMoveList` (NPC 04ac) over `searchGrid`, which points
into `scratch`. `PursueOrFlee` (NPC 06e4) handles guards and fleeing NPCs.

### Combat AI

`MonsterTurn` (COMBAT 03f4) chooses a target (`ChooseTarget`, COMBAT 0d30), moves
(`MonsterMove`, COMBAT 0ee4), attacks in melee (`MonsterAttack`, COMBAT 0226) or at range
(`MonsterRanged`, COMBAT 014e), or uses a special (`MonsterSpecial`, COMSUBS 00f4). A
wounded monster may flee (`WoundLevel`, COMBAT 1a5c). Missiles are traced cell by cell
(`TracePath`, COMSUBS 0e26; `FlyMissile`, COMSUBS 12de).

## The rules engine as code

The game rules are spread over the modules rather than kept in one place:

| Rule area | Main routines |
|---|---|
| Turn upkeep | `EndTurn` (ULTIMA 2ae8), `AdvanceTime` (ULTIMA 4f7c); in combat, per combatant, `TurnUpkeep` (SJOG 2012: ring, fading fields, the protection count) |
| Damage | `DamagePlayer` (ULTIMA 2a52), `DamageParty` (ULTIMA 2aa8), `SpringTrap` (ULTIMA 2fd0) |
| Combat | `RollToHit` (COMBAT 14d6), `RollDamage` (COMBAT 12b0), `ApplyDamage` (COMBAT 1574), `QueryStat` (COMBAT 13e2) |
| Magic | `CastSpellCmd` (CAST 0dba), `CastEffect` (CAST2 0000), `MixCmd` (CMDS 1ad8) |
| Levels | `Apparition` (OUTSUBS 0658), `HoleUpRest` (CMDS 0000) |
| Shops | SHOPPES, SHOPPES2, SHOPPES3 |
| Equipment | `EquipOrRemove` (ZSTATS 0c5c) |
| Death | `Death` (BLCKTHRN 0910) |

Data tables in `ultima.c` drive most numbers: `D_13bc_enemyStats` (8 bytes per monster:
str, dex, int, defense, attack, max HP, maximum group size, treasure), `enemyFlags`, the
spell tables (`spellUsability`, reagent masks), and the equipment tables (weight, defense,
attack, range, price). The comment above `EnemyStats` in `structs.h` cites Prima's official
guide as its reference for the field meanings.

Party-wide spell effects are one status letter, `statusIcon` (DS:587a), with a counter,
`protectTurns`. Only one such effect can be active at a time (MECHANICS.md, "Magic").

## Random numbers

`A2056.ASM` holds the generator:

- `RandomRange` (ULTIMA 2092) steps the seed: `seed = ror3(seed + 0x9248) xor 0x9248`, then
  adds 0x11 (the exact order is in the assembly). It returns
  `(seed & 0x7fff) mod (b - a + 1) + a`, so the result runs from a to b inclusive. Pascal
  calling pushes the arguments left to right, which is why the bounds read as (a, b) in C.
- `Random(n)` (ULTIMA 3aae) is `RandomRange(0, n)`: 0 to n inclusive.
- `Random1To30` (ULTIMA 3abe) is `Random(60) / 2` with 0 turned into 1, so 1 to 30 with
  uneven odds (MECHANICS.md, "Conventions").
- `GetTime` (ULTIMA 2056) mixes the DOS time; `SeedRandom` (ULTIMA 207e) sets the seed.

`SeedRandom` is called at the start (`intro2.c`, with `GetTime()`), on an ambush in
`cmds.c`, in `talk.c`, and in `town.c` `BlightLand` (TOWN 0212), which seeds with the day,
uses the generator, and then reseeds with the time. Seeding with the day makes the blight
pattern repeat for a given day **(inferred)**.

## Memory management

- The page buffer for the screen is allocated once (`GRAP_06_AllocPageBuffer`); the program
  exits if that fails.
- `LZWSEGMENT` is a second segment for decompression.
- `scratch` (DS:b21e) is shared by many users: the talk script, the search grid
  (`searchGrid = scratch` in `main`), shop text (`shopTextOut = scratch + 1500`), the actor
  files while saving. Two users must never need it at once **(inferred)**.
- `PlayIntroStory` loads a different tile set; `SaveVideoPage` and `RestoreVideoPage`
  (`AFONT.ASM`) save the first 0x3000 bytes of the page buffer into the code segment around
  it, at an address in overlay area 2 that `FLAMES_0000_ReturnAddress` (`AFLAMES.ASM`)
  returns. FLAMES exists to supply a free stretch of code memory **(inferred)** from those
  two header comments.
- The saved-game area doubles as a buffer for `BRITISH.PTH` during the intro.

## Copy protection and platform specifics

- **Key disk.** Origin's wrapper (`PLSTART.ASM`) decrypts itself, checks track 6 of the key
  disk and reads the real start address from it (MATCHING.md, "Origin's wrapper and its
  stack"). The GOG release replaces the first 35 bytes with a stub that skips all that.
- **Disk prompts.** `DiskSwapMessage` (ULTIMA 2322) asks for a disk when a file is missing;
  the GOG patch takes the default drive instead.
- **Hard disk.** A default drive of `C` or above means a hard disk install; `diskDrives` is
  set from it (`main`).
- **Machines.** IBM PC, PCjr, Tandy 1000 (the "T1K" driver), EGA and Hercules are told
  apart at start-up (`DetectVideo`). A Tandy with too little memory falls back to CGA.
- **Ultima IV import.** `TransferFromU4` (INTRO 132a) reads `PARTY.SAV` and converts it
  (`ConvertU4Savegame`, INTRO 1016; `ScaleU4Stat`, INTRO 12ea).

## Lineage

- The project's README names u4-decompiled as its inspiration and the Exodus Project's
  annotated disassembly and the Ultima Codex wiki as references.
- PLINK86 and its overlay manager come from Phoenix; the C runtime is Microsoft's
  (MATCHING.md, "The layout of the binary").
- The saved game holds a field read once in combat (`party.defense`) and an Ultima IV
  structure for the import (`S_bc88_U4Party` in `structs.h`); how much of the engine was
  carried over from Ultima IV is not stated in the repository. "Changes since Ultima IV" below
  lists what the two decompilations show in common.

## Changes since Ultima IV

How Ultima V differs from Ultima IV as a program, read from both decompilations. "U4:" points
into the Ultima IV decompilation (repository u4-decompiled-port): a section of its
`docs/ENGINE.md`, or a file in it. "here:" points into this repository. "Lineage" above notes
that how much of Ultima IV's engine was reused is not stated; "What carried over" below lists
only what the two codes show. The rules of play are compared in MECHANICS.md under the same
title.

The largest changes: one program with 23 overlays instead of two programs, a newer compiler and
an overlay linker, a single block-copy save, a game clock, compressed talk scripts, NPC
schedules with pathfinding, speaker tones through the timer chip, and a real key-disk check.

### Platform and toolchain

- **Changed: compiler and linker.** Ultima IV: Microsoft C 4.00 with MASM 3.00 and LINK 3.51,
  packed with EXEPACK (U4: ENGINE.md section 1, "Build chain"; `SRC/MAKEFILE`). Here: MSC 5.1 and
  MSC 5.0 mixed, MASM, and Phoenix PLINK86plus 2.24 (here: "Compilers and linker"; MATCHING.md
  "Two compilers").
- **Kept: the pascal calling convention by default** (`/Gc`) and near calls in one code and one
  data segment (U4: ENGINE.md sections 1, 4; here: "At a glance", "Memory model").
- **New: Hercules.** Ultima IV loads `CGA.DRV`, `EGA.DRV` or `TANDY.DRV` (U4: ENGINE.md section
  1, `U4_INIT.C` GameInit). Here `CGA.DRV`, `EGA.DRV`, `T1K.DRV` and `HER.DRV`, with a port 3BAh
  test for a Hercules card (here: `A0DE0.ASM` DetectVideo).
- **Kept: adapter detection** by the machine byte at F000:FFFE, a search for "Tandy" and INT 10h
  AH=12h for an EGA (U4: ENGINE.md section 15, `LOW.ASM` low_gra; here: DetectVideo). **New:** a
  Tandy with too little memory falls back to CGA (here: "Boot", `intro2.c`).
- **Changed: disks.** Ultima IV asks for a PROGRAM and a PLAYER disk (U4: ENGINE.md section 15,
  `U4_INIT.C` AskForDisk). Here disks are numbered 1, 2, 3 and 5, and a default drive of C or
  above means a hard disk (here: "Disks", `swdisks.c` SwitchDisks).

### Program structure and size

- **Changed: one program.** Ultima IV is `TITLE.EXE` (title, story, gypsy) and `AVATAR.EXE` (the
  game), linked by exit codes and a launcher that is not in the repository (U4: ENGINE.md
  section 1, open question 1). Here one `ULTIMA.EXE` runs everything; title, creation and the
  import are the INTRO and FONT overlays (here: "Overlays").
- **Changed: size.** Ultima IV's game is 40 modules in one code segment, its addresses running
  past E6DF (U4: ENGINE.md section 1, module table). Here the resident code ends at 86F0, and 23
  code overlays share four areas above 81D0 (here: "The resident code", "Overlays"), so not all
  of the code can sit in the one code segment at the same time **(inferred)**.
- **Kept: a loop per kind of place.** Ultima IV has `main` (world and towns), `DNG_main` and
  `COM_main`, combat entered from commands (U4: ENGINE.md section 3). Here `main` dispatches on
  `mapId` to the overworld, town and dungeon loops, and combat runs from inside them (here: "The
  outer loop").

### Memory and overlays

- **New: overlays.** Ultima IV has none; it splits into two programs, loads one driver and pages
  maps in 1 KB pieces (U4: ENGINE.md section 13). Here PLINK86's overlay manager loads code into
  four areas through 12-byte stubs (here: "Overlays", `PLMGR.ASM`), and the data segment comes
  from `DATA.OVL` (here: "DATA.OVL").
- **Kept: one 1 KB map buffer** for the world window or a town level (U4: ENGINE.md section 4,
  `struct tArea`; here: `D_6608_map`, "The data segment"). **Changed:** Ultima IV's buffer also
  holds a dungeon; here the dungeon has its own 0x200 bytes in the saved block, `dungeonMap`
  (here: "The saved game block").
- **Changed: far memory.** Ultima IV allocates shape, charset and driver blocks with DOS 48h (U4:
  ENGINE.md section 4, `U4_DOS.ASM` dalloc). Here one page buffer, an `LZWSEGMENT`, and a free
  stretch of code memory found through FLAMES (here: "Memory management", `AFLAMES.ASM`).

### Data files and formats

- **Changed: the world map.** Ultima IV: `WORLD.MAP`, 8x8 chunks of 32x32 tiles, 64 KB (U4:
  ENGINE.md section 5, `U4_MAP.C` LoadMapChunk). Here `BRIT.DAT` and `UNDER.DAT` of 16x16
  chunks, and for the surface a chunk index where 0xff means all water (here: `outsubs.c`
  LoadChunk). **Kept:** a 32x32 window of four 16x16 pieces around the party (both sections).
- **Changed: towns.** Ultima IV: one `.ULT` file per town, 500h bytes of map and NPCs (U4:
  ENGINE.md section 5, "Places"). Here four files (`TOWNE`, `DWELLING`, `CASTLE`, `KEEP` `.DAT`)
  of eight maps each, 1 KB per level and several levels per map, with NPCs and schedules apart in
  `.NPC` files (here: "Towns", "Files").
- **Changed: talk.** Ultima IV: `.TLK` records of 120h bytes, three bytes and 12 plain strings
  (U4: ENGINE.md section 10). Here a count, a table of offsets and scripts packed through a
  128-word table and control codes (here: "Talk scripts", `talk.c` StartTalk).
- **Changed: dungeons and combat maps.** Ultima IV: one `.DNG` file per dungeon (200h map, then
  100h rooms) and 14 `.CON` combat maps of C0h bytes (U4: ENGINE.md section 5). Here one
  `DUNGEON.DAT` of 0x200 per dungeon, and rooms and combat maps of 0x160 bytes in `DUNGEON.CBT`
  and `BRIT.CBT` (here: "Dungeons", "Files").
- **Changed: compression.** Ultima IV's game reads its shapes uncompressed and only `TITLE.EXE`
  decodes LZW (U4: ENGINE.md section 6, `SRC-TITLE/INFLATE.ASM`). Here the resident loader expands every
  file listed in `fileNames` (LZW **(inferred)**, here: "Resources").
- **Changed: texts move to data files.** Ultima IV keeps visions, Lord British and the ending as
  strings in the programs (U4: ENGINE.md section 10). Here `LOOK2.DAT`, `SIGNS.DAT`, `KARMA.DAT`,
  `SHOPPE.DAT`, `STORY.DAT`, `END.DAT` and others (here: "Files").

### World and map representation

- **Kept: the sizes.** A 256x256 world, 32x32 towns and 8x8x8 dungeons with the kind in the high
  nibble (U4: ENGINE.md section 5; here: "World representation"). **New:** the underworld as a
  second 256x256 map, chosen by `mapLevel` (here: "Map ids").
- **Changed: the location number.** Ultima IV's `_loc`: 0 outdoors, buildings, dungeons, shrines
  (U4: ENGINE.md section 4). Here `mapId`: 0, towns 1-32 by file, dungeons from 0x21, 0xff for
  combat (here: "Map ids").
- **Kept: 32 movers of 8 bytes, parked in a file outdoors.** Ultima IV: `struct tNPC`, eight
  arrays of 32, saved to `OUTMONST.SAV` while inside (U4: ENGINE.md section 4). Here 32
  `ActorFmt` records of 8 bytes, swapped with `BRIT.OOL` and `UNDER.OOL` (here: "Actors"). The
  layout changes from arrays of fields to an array of records.
- **Kept: tiles as the type system**, tile ranges deciding what can move where (U4: ENGINE.md
  section 12, `U4_MAP.C` IsWalkable; here: "Tiles", `party.c` IsWalkableTile with a `moveType` table).

### Rendering and video modes

- **Kept: the 11x11 tile view** (U4: ENGINE.md section 6; here: "The tile view").
- **Changed: line of sight.** Ultima IV casts eight recursive rays (U4: ENGINE.md section 6,
  `U4_ANIM.C` ComputeVisibility, CastRay). Here a breadth-first walk with a 256-entry queue (here:
  `visible.c` BuildVisibilityMap).
- **New: a light map** from lamps, fires and moongates (here: `visible.c` BuildLightMap), needed
  by the night that Ultima IV does not have.
- **Changed: the dungeon view.** Ultima IV draws walls as filled quadrilaterals and lines (U4:
  ENGINE.md section 6, `U4_3D.C` Render3D). Here it is drawn from images in `DNG1.16` to
  `DNG3.16` (here: "The dungeon view"; not traced).
- **Changed: the driver call.** Ultima IV jumps through a table of 25 hooks at the start of the
  driver file (U4: ENGINE.md section 6, `U4_GRAPH.ASM` CallDriver). Here every `GRAP_xx` call goes
  through one far pointer with a function number **(inferred)** (here: "Video drivers").
- **Changed: text.** Ultima IV has one 8x8 charset on a 40x25 grid (U4: ENGINE.md section 6). Here
  numbered text windows, a rune charset and a proportional font (here: "Text").

### Input and timing

- **Kept: BIOS keyboard polling** (U4: ENGINE.md section 7, `UTIL2.ASM` u_kbhit; here: "Input",
  `A1B94.ASM` PollKey). **New:** Ctrl-B switches the key buffer on and off, and the game starts
  with it off (here: "Input"). Ultima IV's poll also advances the random generator and redraws
  (U4: ENGINE.md section 7); that was not seen in `PollKey`.
- **Changed: what time means.** Ultima IV moves the moons, wind and balloon with screen redraws,
  scaled by `speed_info` (U4: ENGINE.md section 3). Here game time is the clock moved by
  `AdvanceTime`, and a calibrated busy loop and BIOS-tick waits pace the screen (here: "Timer
  calibration", `A2056.ASM` WaitTicks).

### Sound

- **Changed: the timer chip.** Ultima IV only toggles the speaker bit at port 61h and never
  programs ports 40h-43h (U4: ENGINE.md section 8, `U4_SOUND.ASM`). Here tones are set through
  PIT channel 2 at port 42h (here: "Sound", `A2192.ASM` AudioTone), for effects such as the clock
  chimes and Blackthorn's fanfare.

### Save format

- **Changed: one block.** Ultima IV saves `PARTY.SAV` (1F6h), `MONSTERS.SAV` and in a dungeon
  `DNGMAP.SAV`, raw images of three structures, and refuses to save in towns (U4: ENGINE.md
  section 9, `U4_Q_N_V.C` CMD_Quit). Here `SAVED.GAM` is the whole DGROUP range DS:55a6-6606
  (0x1060 bytes), town NPCs and schedules included, plus `SAVED.OOL` (here: "Saving", `cast2.c`
  SaveGame).
- **New: reading Ultima IV's save.** The import reads the first character at offset 8 and the
  virtues at offset 0x146 of `PARTY.SAV` (here: `structs.h` S_bc88_U4Party, S_bb1c;
  `intro2.c` ConvertU4Savegame), matching Ultima IV's `struct tParty` (U4: ENGINE.md section 4).

### Scripting, AI and random numbers

- **New: cutscene scripts** at Blackthorn's palace (here: `blckthrn.c` RunScript). Ultima IV's
  only byte script drives the title view (U4: ENGINE.md section 6, `SRC-TITLE/TITLE_0.C` StepViewScript).
- **New: schedules and pathfinding.** Ultima IV has no schedules and no pathfinding, only greedy
  steps (U4: ENGINE.md section 11). Here `ScheduleSlot`, `ActBySchedule` and a path search over
  `searchGrid` (here: "NPC schedules", `npc.c` SearchPath).
- **Changed: the generator.** Ultima IV: two generators over a 16-byte seed from the DOS time and
  date, advanced on every key poll (U4: ENGINE.md section 14, `UTIL2.ASM` u_rand_a). Here one
  16-bit seed with a rotate-and-xor step, returning a range with both ends included, reseeded
  at an ambush, in talk and by the day for the blight (here: "Random numbers", `A2056.ASM`
  RandomRange).

### Copy protection

- **Changed: a real check.** Ultima IV reads track 9 of the floppy but ignores the result (U4:
  ENGINE.md section 15, `UTIL2.ASM` u_diskcheck). Here Origin's wrapper decrypts itself, checks
  track 6 of the key disk and takes the real entry point from it; the GOG release replaces it
  with a stub (here: "Copy protection and platform specifics", `PLSTART.ASM`).

### What carried over

No shared source file is shown; the compilers, linkers and file formats all differ. What both
codes have in common, and so suggests a shared design **(inferred)**:

- a 1 KB map buffer and a 32x32 window over a 256x256 world (U4: ENGINE.md sections 4, 5; here:
  "The overworld");
- 32 movers of 8 bytes swapped to a file while inside a place (U4: ENGINE.md section 4; here:
  "Actors");
- status letters G, P, S, D, to which Ultima V adds C (U4: ENGINE.md section 4; here: `macros.h`
  STATUS_LIST);
- one party-wide spell effect letter with a turn counter (U4: ENGINE.md section 12,
  `spell_effect`; here: `statusIcon`, `protectTurns`);
- the mixture spent before the MP check in casting (U4: `U4_SPELL.C` CMD_Cast; here: `cast.c`
  CastSpellCmd);
- the same experience doubling for levels (U4: `U4_LB.C` LB_LevelUp; here: `outsubsb.c`
  Apparition).

## Open questions

1. **Actor files after a town or dungeon.** `main` reads the overworld actors from
   `GetWorldSavefile()` and, on the underworld, writes the same buffer back to the same
   file after switching to disk 5 (`ultima.c`, 0116-016e). Whether that is a copy to the
   other disk or a no-op is not clear from the code.
2. **Who loads DATA.OVL.** This document assumed PLINK's start-up loads DGROUP from
   `DATA.OVL`; the routine was not traced.
3. **The video driver interface.** The function numbers behind `GRAP_xx` and `DRV_xx` names
   are visible in the names, but the drivers themselves are not in the repository.
4. **Stale comments in the source.** `vars.h` says `fileNames` is at "~2626", but
   `tools/names.tsv` gives DS:25ea. About 21 comments in `src/` still say "NOT MATCHING"
   (for example `font.c` near line 691, `talk.c` near lines 1166 and 1177, `world.c` near
   line 252) while the README says every C function matches.
5. **Docs describe a port that is gone.** LESSONS-DECOMPILATION.md speaks of a build "for
   modern systems", of "the `matching` branch", of `tools/nativecheck.py` and of
   `RETURN_AX` in `common.h`; none of these exist in the tree now (PLAN.md, the row of
   2026-11-18, says the native port was removed). MATCHING.md also still mentions the
   `matching` branch.
6. **PLAN.md counts.** PLAN.md gives 245 dead references for TOWN_0f02 and 72 for
   CMDS_0000; `docs/HANDOFF-TOWN.md` says 276 for TOWN_0f02, and `cmds.c` has 85.
7. **Dungeon drawing.** `DrawView` and the dungeon image formats were not traced.
