# The Palmtree guide

How to use everything in Palmtree. Each part covers the basics first, with tips for modders at the end.

Questions or problems? Ask on the [Discord](https://discord.gg/VCs5WdDtUX). Like Palmtree? Support it on
[Ko-fi](https://ko-fi.com/cpks_).

**Contents**
1. [Words you'll see](#1-words-youll-see)
2. [Install and first start](#2-install-and-first-start)
3. [The home screen](#3-the-home-screen)
4. [Browsing the game's files](#4-browsing-the-games-files)
5. [Extracting files](#5-extracting-files)
6. [Textures: view, save and replace](#6-textures-view-save-and-replace)
7. [3D models: view and export to Blender](#7-3d-models-view-and-export-to-blender)
8. [The world map](#8-the-world-map)
9. [The 3D world](#9-the-3d-world)
10. [Changing the game's text](#10-changing-the-games-text)
11. [Undoing changes](#11-undoing-changes)
12. [Mods: install, uninstall and make your own](#12-mods-install-uninstall-and-make-your-own)
13. [When the game updates](#13-when-the-game-updates)
14. [Settings and updates](#14-settings-and-updates)
15. [Keyboard shortcuts](#15-keyboard-shortcuts)
16. [Problems and fixes](#16-problems-and-fixes)

---

## 1. Words you'll see

- **Archive (`.rpf`)**: a big file that holds many other files, like a ZIP. GTA VI keeps almost everything
  in archives, and many archives sit inside other archives.
- **Texture**: a picture the game paints onto things: a wall, a car, a shirt, a sign.
- **Texture dictionary (`.ztd`)**: a file that holds a set of textures.
- **Texture pack (`.ttpf`)**: a big file holding thousands of textures that models share.
- **Model (`.zdr`, `.zft`, `.zdd`)**: the 3D shape of something in the game: a prop, a car part, a person.
- **Text table (`.zldbmt`)**: a file of lines the game shows on screen, in one language.
- **Mip levels**: smaller copies of a texture the game uses when something is far away.
- **Hash name**: a file whose real name Palmtree doesn't know yet, shown as a number like `hash_6ac1…`.
- **Mod (`.ptmod`)**: a file holding someone's changes, ready to install with Palmtree.

## 2. Install and first start

1. Open the [latest release](https://github.com/skpc97/palmtree-releases/releases/latest) and download
   `Palmtree_…_x64-setup.exe`.
2. Run it. If Windows says "unknown publisher", click **More info**, then **Run anyway** (Palmtree isn't
   code-signed yet).
3. Start Palmtree from the Start menu.

On first start Palmtree looks for GTA VI on all your drives and lists every install it finds. If it finds
yours, you're done. If not, click **Add a game folder…** and pick the folder that holds the game.

Got more than one install (say, a clean copy and a modded copy)? Palmtree lists them all. Click **Use this**
on the one you want. You can switch any time from the home screen, and **Forget** removes one from the list
(it doesn't delete anything on your disk).

**Real file names.** The game doesn't store most of its file names. The first time you use an install,
Palmtree works them out from the game's own files. This takes a few minutes, runs in the background, and is
saved, so it only happens once (and again by itself after a game update).

## 3. The home screen

The home screen shows your game and a list of tasks:

- **Browse game files**: open the archives and look around. Start here.
- **Extract an archive**: pick an `.rpf` and copy every file in it to a folder.
- **Change the game's text**: search every line the game shows and change it.
- **World map**: see everything the game places, from above or in 3D.
- **Real file names**: shows how many names Palmtree knows. Click it to look again.
- **Mods**: install, uninstall and make mods.
- **Light or dark**: choose how Palmtree looks.

On the right, **Recent** lists archives you opened, so you can jump straight back in.

## 4. Browsing the game's files

Click **Browse game files**. Palmtree works like Windows Explorer:

- **Double-click** a folder or archive to go in. Archives open just like folders, even archives inside
  other archives.
- **Back**, **Forward** and **Up** work as in Explorer (also Alt+Left, Alt+Right and Backspace).
- The **path bar** at the top shows where you are. Click any part of it to jump back there.
- **Search**: press **Ctrl+F** and type part of a name. It searches the whole archive you're in, folders
  included. **Ctrl+Shift+F** searches every archive in the game at once.
- **Click** a file to preview it on the right: text tables as readable lines, text files as text, anything
  else as raw bytes. Textures and models get a button to open their viewer.
- **Right-click** a file for its options: extract it, copy its name, or open it in a viewer.
- Select several files with **Ctrl+click** or **Shift+click**, or all of them with **Ctrl+A**.

> **Tip for modders:** Copy name gives you the file's full path inside the archives, which is handy for
> notes, bug reports and mod descriptions.

## 5. Extracting files

Extracting copies files out of the game into a normal folder on your PC. It never changes the game.

- **One file or a few:** select them, right-click, **Extract…**, and pick a folder.
- **A whole archive:** right-click it and choose **Extract all…**, or use **Extract an archive** on the
  home screen.
- **Everything:** select every archive at the top level and extract them. This takes a while and needs a lot
  of free space.

Big jobs run in the background with a progress bar, so you can keep browsing. If any file couldn't be
extracted, Palmtree tells you which ones and why at the end.

> **Tip for modders:** extracted files are byte for byte what's in the game, the same as other GTA VI tools
> produce, so you can compare results between tools.

## 6. Textures: view, save and replace

### Viewing

Open a texture dictionary (`.ztd`): double-click it, or click it and press **Open texture viewer**.

- The **list on the left** shows every texture inside, with its size and format.
- Zoom with the **+** and **-** buttons (or keys), from 1/8 up to 16x. **Fit** fits the window, **1:1**
  shows real size.
- Switch **mip levels** to see the smaller copies.
- Switch the **background** (dark checks, light checks, black, white) to check see-through parts.
- Press **Esc** to go back to the files.

### Saving

- **Export as PNG…** saves the full-size picture: best for looking at or editing in any image editor.
- **Export as DDS…** keeps the game's own compressed format and every mip level: best for texture tools.
- **Export all as PNG…** / **Export all as DDS…** save every texture in the dictionary at once.

### Replacing

1. Open the texture you want to change and press **Replace…**.
2. Pick your picture, as a PNG or DDS. **It must be the same width and height** as the texture (the size is
   shown in the list). If it isn't, Palmtree tells you the size to resize it to.
3. Wait a minute or two while Palmtree converts your picture into the game's format and writes it back.

A message confirms it worked, with a button to the **Changes** window where you can undo it any time.

> **Tips for modders**
> - Export the original as PNG first, edit that, and replace with it: the size will be right.
> - A PNG is converted to the texture's own format for you. A DDS lets you control the compression and mips
>   yourself.
> - Close the game before replacing.

## 7. 3D models: view and export to Blender

### Viewing

Click a model file (`.zdr`, `.zft` or `.zdd`) and press **Open model viewer**.

- **Drag** to turn the model, **right-drag** (or Shift+drag) to move it, **scroll** to zoom,
  **double-click** or **Reset view** to start over.
- **Shaded** shows the model normally. **UV checker** shows how textures wrap around it. **Normals** shows
  which way each surface faces.
- **Textures** paints the model with its real colors from the game's texture packs.
- **Wireframe** shows the triangles. **Grid** shows the floor grid.
- The two squares switch the background between dark and light.

### Exporting to Blender

Press **Export for Blender…** in the viewer, or right-click one or more model files and pick
**Export for Blender…**. Palmtree saves `.glb` files with the model's color textures included.

In Blender: **File → Import → glTF 2.0 (.glb/.gltf)** and pick the file.

> **Tips for modders**
> - Exporting many models at once runs in the background. Palmtree lists any that couldn't be exported.
> - The colors come from the game's shared texture packs. A few of those are stored in a console-only format
>   that Palmtree reads using data from VODKA, if VODKA is installed next to your game. Without it, those few
>   models export without color.

## 8. The world map

On the home screen click **World map** (or find it in the menus). It shows every object the game places,
seen from above, colored by how detailed it is.

- **Drag** to move, **scroll** or **+** / **-** to zoom, **Whole map** to see everything.
- **Show** on the left turns each kind on or off: **Full detail**, **Standalone**, **Low detail** and
  **Lower detail** (the simple stand-ins the game draws far away).
- **Click** anything to see what it is on the right: its model, where it is, and which map file places it.
  From there you can open the model, find it in the files, or press **See it in 3D**.
- **Find a model or map file**: type part of a name in the box at the top to list every match and jump to
  it.
- **Interiors** lists every interior the game defines (see [the 3D world](#9-the-3d-world)).
- **3D world** opens the same spot in 3D.

## 9. The 3D world

Open it with **3D world** on the world map, or **See it in 3D** on any object. You see the game's real
models, textures and terrain, with stand-ins out to the horizon, just as the game builds the map.

### Moving around

Pick a **Camera** under **View** on the left:

- **Fly**: **W A S D** to move, **Q** / **E** for down and up, hold **Shift** to go fast, **drag** to look,
  **scroll** to set your speed.
- **Orbit**: drag to turn around the middle, scroll to move in and out. Good for looking at one object.
- **Top-down map**: looks straight down with north up, as map makers check a layout.

In any mode, **F** (or **Look at the selected object**) brings the selected object into view. Type a
position, a marker name or a model name in the box at the top right to go straight there. The camera's
position shows in the bottom corner; click it to copy it.

### Time of day and weather

- Drag the **Time of day** slider, or tick **Let time pass** and pick how fast. **Right-drag sets the time**
  lets you drag the sun across the sky in the view.
- **Weather** lists the game's own weather types (Sunny, Rain, Thunderstorm, Fog and more), then every weather
  that actually plays in the game, grouped by season, plus mission weathers. Sky, sunlight, fog, clouds and
  rain follow the game's own settings for each hour.
- **Area** switches between the game's **Countryside** and **City** settings.
- **Clouds**, **Clouds move with the wind** and **Rain** turn each part on or off.

### What's shown

- **Show**: **Full detail** objects, **Standalone** ones, and the far-away **Stand-ins**.
- **Collisions**: **Show collisions** draws what the player and cars bump into, out to the **Range** you set.
  **Hide the models** shows only collisions.
- **Interiors**: **Show interiors**, **Show entity sets** (the optional parts of an interior, like a shop's
  stock) and **Show rooms and portals**. **Every interior…** opens a list of all of them, placed in the map
  or not, so you can open any one on its own.
- **Game content**: turn each content pack on or off, or pick **Content up to** a pack to see the map as it
  was at that point.
- **Draw distance**, **Field of view**, **Textures** (and their detail), **Wireframe** and **Haze in the
  distance** change how much you see and how it looks.
- **Render** colors the world by detail level or content pack, or shows normals, vertex colors or texture
  coordinates, with a key underneath.

### Finding out what something is

**Click** an object. The right side shows its model, position, rotation, scale, detail level, the map file
that places it and the content pack it comes from, with buttons to open the model, find it in the files,
copy its position or go to it. The **Select** list on the toolbar picks what a click selects: the object, its
stand-in, one part of the model, the whole map file, or a collision.

### Editing the map

1. Pick a tool on the toolbar: **Select** (1), **Move** (2), **Rotate** (3) or **Scale** (4).
2. Drag the colored handles in the view, or type exact numbers on the right. **World axes** and the grid
   list change how moving and turning snap. **Ground** (or **G**) rests the object on the surface under it.
3. **Ctrl+C** / **Ctrl+V** copy and paste objects, **Delete** removes one, and **Add…** places any model.
   A new object takes the slot of one you deleted from the same map file.
4. **Undo** and **Redo** (Ctrl+Z, Ctrl+Y) step through your edits. **History** lists every step so you can
   jump straight to one.
5. Press **Save to game** to write the edits into the game's map files. **Copy changes** copies every edited
   placement as text, and **Revert all** puts everything back where the game had it.

Saved edits show up in **Changes**, where you can undo them like any other change.

### Markers

Right-click in the view to drop a marker, or use **Add here** and **Add the selected object** under
**Markers**. Each game install keeps its own markers. Click one in the list to go there. **As text…** shows
them as `x, y, z, name` lines you can copy, paste or change. **Show markers** draws pins in the view.

> **Tips for modders**
> - Use **Content up to** and the **Render → content pack** colors to see which pack adds or changes a
>   place.
> - **Every interior… → Only ones not placed** lists interiors the game defines but never puts on the map.
> - Close the game before saving map edits.

## 10. Changing the game's text

### Finding a line

1. On the home screen click **Change the game's text**.
2. Type words you saw in the game, such as a mission name or a phone message.
3. Palmtree searches every line the game has, over 320,000 in English alone, and shows the matches with
   their language.
4. Click a match to open it in the text editor at that line.

You can also open any text table from the file browser with **Open text editor**.

### Changing a line

1. Click the line, type your new text and press **Enter**.
2. Press **Save into game** when you're done.

The counter shows how much room is left. **A new line can't be longer, in bytes, than the old one.** Letters
like é or emoji take more than one byte, and the counter takes care of that for you.

> **Tips for modders**
> - The game ships 13 languages. Palmtree shows which language each table is in, so you can change one
>   language or all of them.
> - Keep special codes (like `~` markers or `{0}`) in place: the game fills them in with buttons, names or
>   numbers.

## 11. Undoing changes

Every change Palmtree makes (text, textures, installed mods) is recorded, together with a copy of the
original bytes.

Open **Changes** (on the toolbar, or the button that shows after each change) to see them all:
- **Undo** on one change puts back what the game had there,
- **Undo all mine** puts back every change you made yourself (installed mods stay),
- a change the game itself replaced (after an update or repair) gets **Forget**, to drop it from the list.

Undo puts back exactly what the game had, byte for byte.

## 12. Mods: install, uninstall and make your own

Palmtree mods are `.ptmod` files. Older `.palm` mods still open and install too.

### Installing a mod

1. **Double-click** the `.ptmod` file, or go to **Mods** on the home screen and press **Install a mod…**.
2. Palmtree shows what's in it before anything happens: who made it, what it does, and every change it
   makes.
3. If it changes the same thing as a mod you already have, Palmtree warns you first.
4. Press **Install**.

### Uninstalling

Open **Mods**, find the mod and press **Uninstall**. Palmtree puts back exactly what that mod changed and
nothing else, so your own changes and other mods stay as they are.

### Making your own mod

1. Make your changes with Palmtree: change some text, replace some textures.
2. Open **Mods** and press **Make a mod from my changes…**.
3. Give it a name and a description, and optionally **Choose an icon…** (a PNG).
4. Press **Save mod…** and choose where to save the `.ptmod`.

Share that file. Anyone with Palmtree can install it with a double-click and remove it just as easily.

> **Tip for modders:** a `.ptmod` stores your changes, not whole game files, so mods stay small and don't
> include Rockstar's files.

## 13. When the game updates

When GTA VI is updated or its files are repaired, Palmtree notices the next time you open it:

- **"GTA VI has been updated"**: Palmtree finds the real names of any new files by itself (until it's done,
  they show as hash names).
- **"Put your changes back?"**: an update or repair replaces the files you changed. Your changes and mods are
  still saved, and **Put them back** applies them again. **Not now** leaves the game as it is. You can put
  them back later.

## 14. Settings and updates

Open **Settings** for:
- **Light or dark**, or follow Windows.
- **Your games…**: add, switch or forget installs.
- **Find names again**: look for real file names again.
- **Check now**: check for a new Palmtree version.

Palmtree checks for updates when it starts. When there's a new version, a card shows what's new. Press
**Update now**, or **Later** to be asked next time.

## 15. Keyboard shortcuts

**File browser**

| Key | Does |
| --- | --- |
| Enter | Open the selected file or folder |
| Backspace | Up one level |
| Alt+Left / Alt+Right | Back / Forward |
| Ctrl+F | Search this archive |
| Ctrl+Shift+F | Search the whole game |
| Ctrl+A | Select everything |
| Up / Down, Home / End | Move the selection |
| F5 | Refresh |
| Esc | Clear the search, close a menu |

**Texture viewer:** + and - zoom, Up / Down pick a texture, Esc goes back.

**Model viewer:** drag turns, right-drag or Shift+drag moves, scroll zooms, double-click resets, Esc goes back.

**3D world**

| Key | Does |
| --- | --- |
| W A S D / arrows | Move |
| Q / E | Down / up |
| Shift | Go fast |
| Drag | Look around |
| Scroll | Set speed (Fly), move in and out (Orbit), zoom (Top-down map) |
| F | Look at the selected object |
| 1 / 2 / 3 / 4 | Select / Move / Rotate / Scale |
| G | Snap to ground |
| Ctrl+C / Ctrl+V | Copy / paste objects |
| Delete | Delete the selected object |
| Ctrl+Z / Ctrl+Y | Undo / redo |
| Right-click | Drop a marker |

## 16. Problems and fixes

**Palmtree didn't find my game.** Click **Add a game folder…** and pick the folder that holds the game
(the one with the `game` folder or the game's `.exe` in it).

**Files show as `hash_…` names.** Palmtree hasn't finished working out names yet, or the files are new
after an update. Wait for it to finish, or press **Real file names** on the home screen.

**A texture says it can't be shown.** A few textures (some sky and reflection textures) use types Palmtree
can't read yet. Others are stored in a console-only format: install VODKA next to your game and restart
Palmtree.

**"Resize it to … first."** Your replacement picture is a different size from the texture. Resize it to the
size shown and try again.

**A line of text won't fit.** Shorten it until the counter is happy. Longer lines aren't possible yet.

**A change didn't show up in the game.** Close the game before saving changes, then start it again. And
please tell us on [Discord](https://discord.gg/VCs5WdDtUX) or in an issue: confirming in-game results helps
everyone.

**Windows blocks the installer.** Click **More info**, then **Run anyway**.

**The 3D world is slow.** Lower the **Draw distance**, set **Textures** to **Low detail**, or turn off
**Stand-ins** and **Collisions**.

Still stuck? Ask on the [Discord](https://discord.gg/VCs5WdDtUX) or open an issue. Palmtree is free; if it
helps you, you can support it on [Ko-fi](https://ko-fi.com/cpks_).
