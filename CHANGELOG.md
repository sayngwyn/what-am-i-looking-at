# Changelog

## 1.1.2

Skyrim only; Fallout 4 is unchanged.

- Fixed: the card now shows when Theo's Render Pipeline frame generation is used with ENB. Before, it was drawn but never appeared on screen.
- Fixed: clicks on trees that sway in the wind, and on characters' bodies and clothes, no longer pass through to whatever is behind them.

## 1.1.1

- Skyrim, fixed: the card now shows with Community Shaders' HDR (and frame generation); it was drawn but covered up.
- The license and notes now sit inside the mod's own folder, so they no longer clash with other mods' files (seen with Faster HDT-SMP).
- Installed by hand over an earlier version? The old LICENSE, SOURCE.txt and THIRD-PARTY-NOTICES.txt in your Data folder can go if they came from this mod; other mods use the same names, so check first. Mod managers handle this for you.

## 1.1.0

Fallout 4 gets the source of each part. Both games get two fixes.

- Fallout 4: each part now shows the mesh file it comes from, where that file lives (an archive or a mod folder) and which mod adds it.
- Fallout 4: weapon mods are listed with the plugin that adds them, and a plugin that changes a weapon mod is named too.
- Fixed: mod archives with upper-case .BA2 or .BSA names are now read, on both games.
- Fixed: long archive and mod names no longer run into the next texture row.

## 1.0.0

First release, for Skyrim SE/AE and Fallout 4.

- Open the console and left-click an object, bare ground, water or the sky to see what you hit on a card you can move and resize.
- The card marks the exact part you clicked and shows its textures as thumbnails, with each file's name, size, mip count and the archive it came from.
- It also shows the shader, flags, glossiness, vertex data and mesh size, and on Fallout 4 the material file.
- Bare ground shows its texture layers and how much of each shows. Water shows its type, colors and wave textures.
- The arrows in the card's header (or `lookingat next` in the console) step to the next thing along the same line of sight.
- Click a person or creature to see its skin and armor parts the same way.
- A red warning appears when a part has a problem the card can spot, such as a missing texture or a normal map with no mip levels.
- Every pick is saved to `last-pick.json` with everything on the card and more.
- Works on Skyrim SE 1.5.97, AE 1.6.1170 and 1.7.104, and Fallout 4 1.10.163, 1.10.984 and 1.11.240 (one file for all three).
