<p align="center"><img src="banner.png" alt="S0A Mod Manager for Ghost Recon Breakpoint" width="100%"></p>

<p align="center">
  <a href="https://github.com/One-0n3/S0A-Mod-Manager/releases/latest"><b>DOWNLOAD LATEST</b></a>
  &nbsp;|&nbsp; <a href="https://github.com/One-0n3/S0A-Mod-Manager/releases">CHANGELOG</a>
  &nbsp;|&nbsp; <a href="S0A_Mod_Manager_Guide.pdf">PLAYER GUIDE (PDF)</a>
  &nbsp;|&nbsp; <a href="https://discord.com/invite/x6eD7E5N7U">TROUBLESHOOTING</a>
</p>

Install, order, switch off and remove mods for **Tom Clancy's Ghost Recon Breakpoint**. One exe, no unpacking of game archives, no manual repacking.

## Features

| Module | What it does |
| :-- | :-- |
| **Library** | Every installed mod in one place. Switch off, uninstall, change the install order, save profiles. |
| **Install** | Drop a ZIP, RAR, 7z or addon file. It is checked before anything is written. |
| **Game items** | Browse the game's gear with pictures, tables, models, textures and IDs. |
| **Customize** | Your own item names, hair and eye colours, gear without mud. |
| **Mod editor** | Export meshes to GLB and textures to PNG or DDS, edit, put them back. |
| **Build addon** | New gear in its own menu slot, next to the original items. |
| **Check & fix** | Scans the game files, explains what is wrong and repairs what is safe. |
| **Modding guide** | 18 chapters, from the first texture to a finished release. |

## Setup

1. Download `S0A_Mod_Manager.exe` from the [latest release](https://github.com/One-0n3/S0A-Mod-Manager/releases/latest).
2. Put it in any folder and start it. There is no installer.
3. Select your Ghost Recon Breakpoint folder if it is not found by itself.
4. Close the game, drop a mod into **Install** and confirm.

Requires 64-bit Windows and the PC version of the game.

Every view and button is explained in the [player guide (PDF)](S0A_Mod_Manager_Guide.pdf).

## How it works

```text
Ghost Recon Breakpoint\
  mods\<mod>\        each mod in its own archive
  mods\_merged\      shared game tables, rebuilt after every change
  grb_plugins\       plugin loader and mods port
  .grb_addons\       manager data and saved copies
```

- **The game's own archives stay untouched.** Mods load from the `mods` folder, so removing one leaves nothing behind. The only exceptions are sound mods and the optional *Required files*. The manager saves your files before it replaces them.
- **Conflicts are visible.** When two mods change the same item, you choose which one wins.
- **Shared tables are merged.** Mods that edit the same game table can work side by side.

## Updates

From version 3.1.7 the manager tells you about a new release and installs it when you click. Every update is signed (RSA-3072, SHA-256) and checked before it replaces the old version.

`S0A_update.json` in a release belongs to this check. You do not need to download it.

## Troubleshooting

| Problem | Solution |
| :-- | :-- |
| No mod shows in the game | **Check & fix > Check game**, then **Fix what is safe** |
| The wrong mod shows on an item | Change the order in **Install order** |
| Anything else | Run **Check game** and send the report on the S0A Discord |

## Credits

Created by **One_0n3** / S0A. Plugin Loader and Mods Port by **fox77x**.

<sub>Fan-made tool. Not affiliated with or endorsed by Ubisoft. Tom Clancy's Ghost Recon is a trademark of Ubisoft Entertainment.</sub>
