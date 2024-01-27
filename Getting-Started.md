Preparing the game:

1. Install [Unofficial Patch](https://www.moddb.com/mods/vtmb-unofficial-patch/downloads) (preferably without Plus Patch)
  * No Plus Patch - Vanilla experience.
  * With Plus Patch - Additional restored content.

Enabling RTX Remix Runtime:

1. Install Remix Runtime in main folder with the game's executable. Unlike other Source engine games, this will be outside of the Bin folder.
    * Copy from: `C:\Users\"Your User"\AppData\Local\ov\pkg\rtx-remix-2024.1.1\deps\remix_runtime\runtime`
2. Set launch args to `-game Unofficial_Patch -dxlevel 70 +mat_dxlevel 70 -window` on Steam.
3. Drop [`rtx.conf`](https://github.com/CattoSalad/VTMB-RTX-Remix/blob/main/rtx.conf) in the main directory to import the settings.