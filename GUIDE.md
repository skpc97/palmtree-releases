# The Palmtree guide

Everything Palmtree can do, step by step. You don't need to know anything about modding to follow it: each
part starts with the basics, and the tips at the end of each part are for people who want to go further.

**Contents**
1. [Words you'll see](#1-words-youll-see)
2. [Install and first start](#2-install-and-first-start)
3. [The home screen](#3-the-home-screen)
4. [Browsing the game's files](#4-browsing-the-games-files)
5. [Extracting files](#5-extracting-files)
6. [Textures: view, save and replace](#6-textures-view-save-and-replace)
7. [3D models: view and export to Blender](#7-3d-models-view-and-export-to-blender)
8. [Changing the game's text](#8-changing-the-games-text)
9. [Undoing changes](#9-undoing-changes)
10. [Mods: install, uninstall and make your own](#10-mods-install-uninstall-and-make-your-own)
11. [When the game updates](#11-when-the-game-updates)
12. [Settings and updates](#12-settings-and-updates)
13. [Keyboard shortcuts](#13-keyboard-shortcuts)
14. [Problems and fixes](#14-problems-and-fixes)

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
  included.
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

## 8. Changing the game's text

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

## 9. Undoing changes

Every change Palmtree makes (text, textures, installed mods) is recorded, together with a copy of the
original bytes.

Open **Changes** (on the toolbar, or the button that shows after each change) to see them all:
- **Undo** on one change puts back what the game had there,
- **Undo all mine** puts back every change you made yourself (installed mods stay),
- a change the game itself replaced (after an update or repair) gets **Forget**, to drop it from the list.

Undo puts back exactly what the game had, byte for byte.

## 10. Mods: install, uninstall and make your own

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

## 11. When the game updates

When GTA VI is updated or its files are repaired, Palmtree notices the next time you open it:

- **"GTA VI has been updated"**: Palmtree finds the real names of any new files by itself (until it's done,
  they show as hash names).
- **"Put your changes back?"**: an update or repair replaces the files you changed. Your changes and mods are
  still saved, and **Put them back** applies them again. **Not now** leaves the game as it is. You can put
  them back later.

## 12. Settings and updates

Open **Settings** for:
- **Light or dark**, or follow Windows.
- **Your games…**: add, switch or forget installs.
- **Find names again**: look for real file names again.
- **Check now**: check for a new Palmtree version.

Palmtree checks for updates when it starts. When there's a new version, a card shows what's new. Press
**Update now**, or **Later** to be asked next time.

## 13. Keyboard shortcuts

**File browser**

| Key | Does |
| --- | --- |
| Enter | Open the selected file or folder |
| Backspace | Up one level |
| Alt+Left / Alt+Right | Back / Forward |
| Ctrl+F | Search |
| Ctrl+A | Select everything |
| Up / Down, Home / End | Move the selection |
| F5 | Refresh |
| Esc | Clear the search, close a menu |

**Texture viewer:** + and - zoom, Up / Down pick a texture, Esc goes back.

**Model viewer:** drag turns, right-drag or Shift+drag moves, scroll zooms, double-click resets, Esc goes back.

## 14. Problems and fixes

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

Still stuck? Ask on the [Discord](https://discord.gg/VCs5WdDtUX) or open an issue.
