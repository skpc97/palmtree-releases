# Palmtree

Palmtree is a free Windows tool for opening up GTA VI's game files and modding them.

If you modded GTA IV or GTA V, you probably used OpenIV for the files and CodeWalker for the map. Neither
works with GTA VI, so I started building one tool that does both for the new game. You install it, it finds
your game, and the archives open like folders. No command window, nothing to set up.

Made by CPKS. There's a [full guide](GUIDE.md) that goes through everything step by step.

**Need help?** Join the [Discord](https://discord.gg/VCs5WdDtUX). **Want to support it?**
[Buy me a coffee on Ko-fi](https://ko-fi.com/cpks_).

## What it does right now

- **Browse the game's files.** Every `.rpf` archive opens like a folder, including the ones nested inside
  other archives. Files show their real names. Search one archive with Ctrl+F, or the whole game with
  Ctrl+Shift+F.
- **Extract anything.** One file, a selection, a whole archive or all of it. What comes out is byte for byte
  what's in the game.
- **Textures.** Open any texture dictionary and look through it at any zoom and mip level. Save textures as
  PNG or DDS, or swap one for your own picture.
- **Models.** Open models in a 3D viewer with their colors from the game's texture packs, and export them to
  Blender as `.glb`, textures included.
- **World map.** See every object the game places, from above. Find a model or map file by name and see
  where it sits.
- **3D world.** Fly around the whole map in 3D with the game's own models, textures, terrain, stand-ins out
  to the horizon, interiors and collisions. Change the time of day and the weather (the game's own weather
  types, with sky, sun, fog, clouds and rain). Click anything to see what it is and which file places it.
- **Map editing.** Move, rotate, scale, copy, paste, delete and add objects in the 3D world, snap them to the
  ground, and save them into the game's map files. Full undo and redo, with a history.
- **Interiors.** Browse every interior the game defines, open one on its own, and see its rooms, portals and
  entity sets.
- **Text.** Search every line the game shows (13 languages, 320,000+ lines in English) and change it.
- **Mods.** Mods are `.ptmod` files. Double-click one to see exactly what it changes before you install it,
  and uninstalling puts back only what that mod changed. You can turn your own changes into a `.ptmod` to
  share, with a name, description and icon.
- **Undo.** Every change keeps a copy of the original, and the Changes window can put any of them back.

## How to use it

1. **Install.** Grab `Palmtree_…_x64-setup.exe` from the
   [latest release](https://github.com/skpc97/palmtree-releases/releases/latest) and run it.
2. **Pick your game.** Start Palmtree from the Start menu. It looks for GTA VI itself; if it doesn't find
   it, click **Add a game folder…**. The first time, it spends a few minutes working out real file names.
3. **Look around.** **Browse game files** opens the archives. Double-click to go in, click a file to preview
   it, right-click to extract it or open it in a viewer.
4. **See the map.** **World map** shows everything from above. Press **3D world** to fly around it: W A S D
   to move, drag to look, Q and E for down and up, Shift to go fast.
5. **Change things.** Replace a texture, change a line of text, or move objects in the 3D world, then save
   into the game. Everything can be undone from **Changes**.
6. **Share it.** **Mods → Make a mod from my changes…** turns your changes into a `.ptmod` anyone can
   install with a double-click.

The [guide](GUIDE.md) covers every screen and button, with tips for modders.

The installer isn't code-signed yet, so Windows may warn you about it. Click **More info**, then
**Run anyway**. Palmtree updates itself after that.

## How editing works, and the catch

GTA VI checks a signature on each archive's table of contents, and only Rockstar can make that signature, so
a rebuilt archive won't load. Palmtree doesn't rebuild anything. It fits your change into the space the
original file had and only writes those bytes, so everything the game checks stays the same.

The catch: nobody has confirmed in game yet that it accepts files changed this way. Everything I can check
outside the game says it should, but I'd rather be upfront about it. If you try it, let me know how it went
on the [Discord](https://discord.gg/VCs5WdDtUX).

Some limits for now:
- A replacement texture has to be the same size as the original.
- A changed line of text can't be longer (in bytes) than the original. The editor counts it for you.
- A new object in the 3D world takes the slot of one you deleted from the same map file.
- Close the game before saving changes.

## Which versions

Palmtree works with the Xbox Series version of GTA VI (1.0.2.1), including running it on PC through a port
like VODKA. The official PC release will be supported when it's out. GTA V, GTA V Enhanced and Red Dead
Redemption 2 are planned after that.

A small number of textures are stored in a console-only format. Palmtree reads those using data from VODKA
if it's installed next to your game. Without it, only those textures won't show.

## What's next

Texture editing, skeletons and animations, audio, editing game data as XML, and importing models from
Blender.

## Good to know

- Palmtree ships no game files and no keys. It reads what it needs from your own copy of the game.
- It only goes online to check for updates.
- Single player only. Don't take modded files online.

## Support

Palmtree is free. If it saves you time, you can buy me a coffee on [Ko-fi](https://ko-fi.com/cpks_).

Come hang out on the [Discord](https://discord.gg/VCs5WdDtUX) for help, mods and other GTA VI stuff. Found a
bug or want something added? Ask there or open an issue here.

Palmtree isn't made by or linked to Rockstar Games or Take-Two Interactive.
