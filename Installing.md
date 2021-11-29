This mod works on PC/Mac/Linux/Android

# Singleplayer

## PC/Mac/Linux

To install this mod, you must first install [Minetest](https://www.minetest.net/) and [MineClone2](https://git.minetest.land/):

Follow the official installation guide for your system on the officials websites.

For installing this modpack, you have two options:

Clone this repository in your mod folder using [git](https://git-scm.com/) and checkout the latest release if you don't want to test newest beta features.

```sh
git clone https://github.com/minetest-palamod/palamod
# Optional
git checkout vX.X
```

You can also download the modpack as a zip archive.

## Android

Git isn't available on Android, so you will be forced to manually download the [latest zip archive](https://github.com/minetest-palamod/palamod/archive/refs/heads/master.zip).

# Server

Hosting a real server require some extra steps.

I recommend using a Linux dedicated server to host this.

You should first compile the minetest in server only mode by following the [official guide](https://github.com/minetest/minetest#compiling-on-gnulinux).

Some extra mods are intended to improve the multiplayer gameplay:

Economy: [minetest-palamod/mc_economy](https://github.com/minetest-palamod/mc_economy)

Faction: [minetest-palamod/mc_faction](https://github.com/minetest-palamod/mc_faction)

Drawers: [minetest-mods/drawers](https://github.com/minetest-mods/drawers)

WorldEdit: [Uberi/Minetest-WorldEdit](https://github.com/Uberi/Minetest-WorldEdit)

Build Limit: [AFCMS/mcl_build_limit](https://github.com/AFCMS/mcl_build_limit)

Some of this mods are more complex to setup, so be sure to checkout the installation guide of each of them.

# Playing

Just open minetest, create a world with the MineClone2 game, select `Configure` or `Select Mods` button.
Then, search `palamod` in the list and check `enabled`.
You can now click `Play Game` and enjoy playing.
