<p align="center">
  <img src="assets/banner.svg" alt="RustHook: mods for GTA IV, written in Rust" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/GTA%20IV-Complete%20Edition%201.2.0.59+-1f6f54?style=flat-square&labelColor=12141b" alt="GTA IV Complete Edition 1.2.0.59 and newer">
  <img src="https://img.shields.io/badge/platform-Windows-1f6f54?style=flat-square&labelColor=12141b" alt="Windows">
  <a href="#the-native-trainer"><img src="https://img.shields.io/badge/trainer-included-1f6f54?style=flat-square&labelColor=12141b" alt="Native Trainer included"></a>
  <a href="https://docs.rusthook.org"><img src="https://img.shields.io/badge/docs-docs.rusthook.org-1f6f54?style=flat-square&labelColor=12141b" alt="Docs"></a>
</p>

<p align="center">
  <a href="https://github.com/NovalogicHolding/rusthook-releases/releases/latest"><b>Download</b></a> ·
  <a href="#install"><b>Install</b></a> ·
  <a href="#the-native-trainer"><b>Native Trainer</b></a> ·
  <a href="#updates"><b>Updates</b></a> ·
  <a href="#make-your-own-mods"><b>Make mods</b></a> ·
  <a href="https://docs.rusthook.org"><b>Docs</b></a>
</p>

**RustHook** loads mods into **GTA IV: The Complete Edition**. Mods are small `.dll` files
written in Rust: drop one in a folder and it runs in your game, even while you play. RustHook
comes with a trainer, fixes some of the game's old bugs, and keeps itself and your mods up to
date from the pause menu.

<p align="center">
  <a href="https://github.com/NovalogicHolding/rusthook-releases/releases/latest"><img src="https://img.shields.io/badge/Download%20the%20latest%20RustHook-1f6f54?style=for-the-badge&labelColor=12141b" alt="Download the latest RustHook"></a>
</p>

## Why RustHook

<table>
<tr>
<td width="50%" valign="top">

### It doesn't crash your game

Mods run on a safe layer that checks everything before it touches the game. A mod that goes
wrong stops on its own; your game keeps running.

</td>
<td width="50%" valign="top">

### It updates itself

The pause menu's **Mods** tab shows when RustHook or a mod has a new version. One choice
installs it, and you can always go back to the version you had.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### A trainer included

The **Native Trainer** comes with it: press **F5** for the player, vehicles, weapons,
teleports and the world.

</td>
<td width="50%" valign="top">

### Plays well with others

RustHook runs next to ScriptHook, ScriptHookDotNet (also CE), aCompleteEditionHook and
FusionFix without getting in their way. [More](#runs-next-to-the-mods-you-already-have)

**Highly recommended:** [FusionFix](https://github.com/ThirteenAG/GTAIV.EFLC.FusionFix/releases/latest), for the best
experience of GTA IV with RustHook.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Mods load while you play

Put a mod in the folder and it starts; replace it with a new version and RustHook swaps it in
a second. No restart.

</td>
<td width="50%" valign="top">

### Fixes old game bugs

Small fixes for bugs GTA IV has had since release, such as car washes standing in odd places.
[More](https://docs.rusthook.org/guide/game-fixes.md)

</td>
</tr>
</table>

## Runs next to the mods you already have

RustHook runs alongside every mod loader GTA IV already has. Keep what you use:

| Already installed | With RustHook |
|---|---|
| **ScriptHook** (the C++ script hook) | keeps running, with the mods made for it |
| **ScriptHookDotNet**, **ScriptHookDotNet CE** | keeps running, with its .NET scripts |
| **aCompleteEditionHook** | keeps running |
| **FusionFix** | keeps running; RustHook takes it into account |
| **Any ASI loader** | loads `RustHook.asi` next to your other .asi mods |

When the game starts, RustHook notices them and writes in `GTAIV\RustHook.log` which ones it
runs alongside.

## Install

1. **Get [FusionFix](https://github.com/ThirteenAG/GTAIV.EFLC.FusionFix/releases/latest) (highly recommended).** It gives you
   the best experience of GTA IV with RustHook: it fixes many of the game's own problems, such
   as the frame rate and the trees, and it comes with the ASI loader RustHook needs. Without
   FusionFix, any other ASI loader for GTA IV works too.
2. **Download** `RustHook-<version>.zip` from the
   [latest release](https://github.com/NovalogicHolding/rusthook-releases/releases/latest).
3. **Unpack it** into the folder with `GTAIV.exe`.
4. **Start the game.** Mods go in `GTAIV\RustHook\mods`, each in a folder of its own.

Every step in detail, from finding your game folder to adding mods:
[Install RustHook](https://docs.rusthook.org/guide/install).

What the zip puts in your game folder:

```text
GTAIV\
├── GTAIV.exe                    your game
├── RustHook.asi                 RustHook itself
└── RustHook\
    ├── updater.exe              installs updates when you choose one
    ├── LICENSE.txt
    ├── fonts\
    └── mods\                    every mod in a folder of its own
        └── native_trainer\
            └── native_trainer.dll   the Native Trainer: F5
```

Something not working? `GTAIV\RustHook.log` says what happened, and
[Troubleshooting](https://docs.rusthook.org/guide/troubleshooting.md) helps with the rest.

## The Native Trainer

Press **F5** in the game. Arrow keys move, Enter chooses, left and right change a value,
Backspace goes back; the mouse works too.

| Page | What you can do |
|---|---|
| **Player** | heal, invincible, never wanted, wanted level, money, unlimited sprint, fast reload, ignored by everyone, no ragdoll |
| **Vehicle** | invincible, repair, wash, flip upright, boost, doors, siren, colour, delete |
| **Spawn a vehicle** | every car, bike, boat and helicopter in the game, by name, also the ones other mods add |
| **Weapons** | a full set, one weapon at a time, unlimited ammo, no reloading |
| **Teleport** | the waypoint, every neighbourhood of Liberty City and Alderney, places you save yourself |
| **World** | the hour, freeze time, weather, slow motion, traffic, people, no gravity |

Names come from the game itself, in the language you play in. Don't want it? Delete
the folder `GTAIV\RustHook\mods\native_trainer`. More on the
[Native Trainer page](https://docs.rusthook.org/guide/native-trainer.md).

## Updates

Open the pause menu (Esc) and go to the **Mods** tab. RustHook is at the top, your mods below
it. When one has a new version, choose **Update**. Nothing is installed without you choosing
it, and **Roll back** puts the version before back. An update that doesn't start is rolled back
on its own. [How updates work](https://docs.rusthook.org/guide/updates.md)

Each release is one file, `RustHook-<version>.zip`: everything for a new install, and what the
in-game updater installs RustHook and the Native Trainer from.

## Requirements

| | |
|---|---|
| **Game** | GTA IV: The Complete Edition, 1.2.0.59 and newer |
| **System** | Windows |
| **Also needed** | an ASI loader (FusionFix has one) |
| **Highly recommended** | [FusionFix](https://github.com/ThirteenAG/GTAIV.EFLC.FusionFix/releases/latest), for the best experience of GTA IV with RustHook |

## Make your own mods

Mods are written in Rust with the free RustHook SDK (MIT licence): peds, vehicles, the
player, missions, menus, the phone, the HUD, and every native of the game. A mod template
gets you from nothing to a mod in your game in minutes, and AI coding assistants know how to
use it.

**[Get started at docs.rusthook.org →](https://docs.rusthook.org/guide/getting-started.md)**

## Licence

RustHook is free to use, to play with mods and to make them. You may share it, also bundled
with your own mod, as long as it's unaltered, free and its licence goes with it. The full terms
are in `RustHook\LICENSE.txt` in the zip. Mods belong to their authors.

<sub>The builds here are published automatically for every version of RustHook.</sub>
