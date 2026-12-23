# Palmtree

**Palmtree is a free Windows app for looking inside GTA VI's game files and changing them.**

Think of GTA VI's files as thousands of locked boxes. Palmtree opens them up so you can see what's inside: the
pictures the game uses, the 3D models, every line of text, and more. You can copy anything out, and you can
change some things and put them back.

If you modded GTA IV or GTA V, you probably used OpenIV. OpenIV doesn't open GTA VI's files, so Palmtree is
being built to do that job for the new game. It's a normal Windows app: install it, and it finds your game on
its own. No command windows, nothing to set up.

Made by CPKS. **New to Palmtree? Read the [full guide](GUIDE.md).**

## What you can do with it today

| You want to... | Palmtree can... |
| --- | --- |
| Look around the game's files | Open every archive like a folder in Windows Explorer, with real file names, search and previews |
| Get a file out of the game | Extract one file, a selection, a whole archive or everything, exactly as it is in the game |
| See the game's pictures | Show any texture at full size, every mip level, zoom up to 16x, and save it as PNG or DDS |
| Change a picture | Replace a texture with your own PNG or DDS |
| See the game's 3D models | Open a model in a 3D viewer, with its colors from the game's textures |
| Edit a model in Blender | Export models as `.glb` files that Blender opens directly, textures included |
| Change what the game says | Find any line of text in any of the game's 13 languages and change it |
| Share your changes | Turn your changes into a mod file (`.ptmod`) with a name, description and icon |
| Install other people's mods | Double-click a `.ptmod`, see exactly what it changes, install it, and uninstall it cleanly |
| Undo things | Put back any change, or all of them, exactly as the game had it |

## How changes work, and the catch

GTA VI checks a signature on each archive's table of contents, and only Rockstar can make that signature, so
an archive that's been rebuilt won't load. Palmtree doesn't rebuild anything. It fits your change into the
space the original file had and writes only those bytes, so everything the game checks stays the same.
Before it writes, it keeps a copy of the original bytes, so every change can be undone.

**The catch:** it hasn't been confirmed in the game yet that it accepts files changed this way. Everything
that can be checked outside the game says it should. If you try it, please tell us what happened.

A few limits for now:
- A changed line of text can't be longer (in bytes) than the line it replaces. The editor counts for you.
- A replacement picture must be the same size as the texture it replaces.
- Close the game before saving a change.

## Which versions

Palmtree works with the Xbox Series version of GTA VI (1.0.2.1), including installs run on PC through a port
such as VODKA. The official PC version will be supported when it comes out. GTA V, GTA V Enhanced and Red
Dead Redemption 2 are planned once the GTA VI side is complete.

A small number of the game's textures are stored in a special console format. Palmtree reads those using
data from VODKA, if VODKA is installed next to your game. Without it, those few textures say they can't be
shown, and everything else works as normal.

## Download

1. Open the [latest release](https://github.com/skpc97/palmtree-releases/releases/latest).
2. Download `Palmtree_…_x64-setup.exe` and run it.
3. Start Palmtree from the Start menu. It looks for your game on its own. If it can't find it, click
   **Add a game folder…**.

Windows may say the installer is from an unknown publisher, because it isn't code-signed. Click
**More info**, then **Run anyway**.

Palmtree updates itself. When a new version is out, it offers to install it.

## What's next

Roughly in this order: the last texture types (sky and reflection textures), installing other kinds of mod
files (scripts and plugins), a map view, audio, and a mods folder for add-on cars and maps.

## Good to know

- Palmtree ships no game files and no keys. It reads what it needs from your own copy of the game.
- It only goes online to check for updates.
- Mod single player only. Don't take changed files online.

## Support

Palmtree is free. If it saves you time, you can buy me a coffee on [Ko-fi](https://ko-fi.com/cpks_).

Come hang out on the [Discord](https://discord.gg/VCs5WdDtUX) for help, mods and other GTA VI stuff.

Found a bug or want something added? Open an issue here.

Palmtree isn't made by or linked to Rockstar Games or Take-Two Interactive.
