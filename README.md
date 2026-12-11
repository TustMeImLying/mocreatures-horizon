# Mo’ Creatures for Horizon

**Wildlife, mythical mounts, and monsters for Minecraft 26.3 on Horizon.**

[**Download v0.11.0 (.hmod)**](https://github.com/TustMeImLying/mocreatures-horizon/releases/download/v0.11.0/mocreatures_horizon-0.11.0.hmod) · [Install](#install) · [Full gallery](gallery/README.md) · [Release notes](https://github.com/TustMeImLying/mocreatures-horizon/releases/tag/v0.11.0)

![In-game lineup of elephants, birds, wyverns, and other Mo’ Creatures forms](gallery/04-ground.png)

An unofficial port of [DrZhark’s Mo’ Creatures](https://www.curseforge.com/minecraft/mc-mods/mo-creatures), based in part on [Mo’ Creatures Extended](https://github.com/Elite-Modding-Team/MoCreaturesExtended/tree/d98aa8773c25026e404421168d5e53280aef2ba6).

## What’s in the mod

- **Wildlife on land and in water.** Bears, elephants, birds, dolphins, jellyfish, and more.
- **Fantasy creatures and mounts.** Find wyverns, fairy horses, and other forms alongside classic mobs such as wraiths.
- **289 registered living mob and form IDs**, including colors, variants, and alternate forms.

## From the game

| Life underwater | Fantasy mounts and wildlife |
| :-- | :-- |
| [![Dolphins, fish, and jellyfish in a shallow pool](gallery/01-water.png)](gallery/01-water.png) | [![Zebras, wyverns, wolves, and other creatures](gallery/10-ground.png)](gallery/10-ground.png) |

These are real in-game screenshots from the Windows standalone test. [See all 10 images and find each mob in the roster](gallery/README.md).

## Install

1. Use the Horizon launcher with native mod support for **Minecraft 26.3**, engine revision **`8f83e5c`**.
2. Download [`mocreatures_horizon-0.11.0.hmod`](https://github.com/TustMeImLying/mocreatures-horizon/releases/download/v0.11.0/mocreatures_horizon-0.11.0.hmod) and add it as a native Horizon mod. The launcher builds it with the matching signed SDK.
3. Launch the game. No All The Vibes pack is required. Standalone keeps the default spawn weights.

This is a native source package, not a Forge, Fabric, or NeoForge JAR. Native mods run with your permissions. [Horizon registry submission](https://github.com/horizon-rust/horizon-mods/pull/1980).

<details>
<summary>Compatibility and test notes</summary>

- **Windows standalone:** Clean one-mod client and server started. Join, all 289 summons, and save/restart persistence verified.
- **All The Vibes:** Same source in release 1796860019; targeted join, save, and Wild Turkey spawn verified.
- **Not yet verified:** Linux standalone and full upstream behavior parity.
- **Known difference:** Wild Turkey has 6 health instead of 8, movement speed 0.29 instead of 0.25, and stock chicken sound events.

Exact Horizon revision: `8f83e5c85ae3b9a117f742e8d91170c5c9080a06`.

</details>

## Credits and license

Original mod by DrZhark and the Mo’ Creatures team. See the [full upstream and contributor credits](CREDITS.md), including Daveyx0’s Primitive Mobs / Filch Lizard and Malcolm Riley’s raw venison icon. The port source is [GPLv3](LICENSE); the separately licensed icon is [CC BY 4.0](NOTICE-CC-BY-4.0.txt). Unofficial fan port, not affiliated with Mojang or the Horizon project.
