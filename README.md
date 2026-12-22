# Palmtree

Palmtree is a free Windows tool for looking inside GTA VI's game files and changing them. If you
modded GTA IV or GTA V, you probably used OpenIV. OpenIV doesn't open GTA VI's archives, so I
started building the tool I wanted to have: something that works the way OpenIV does, for the new
game.

It's a normal Windows app. You install it, pick your game folder, and the game's archives open
like folders in Explorer. There's no command window and nothing to set up.

Made by CPKS.

## What it does right now

**Finds your game.** On first start Palmtree looks for GTA VI on your drives (Steam, Epic,
Rockstar Launcher and Xbox app folders) and shows every install it finds. If you have more than
one, you can switch between them. You can also add a folder by hand.

**Opens the archives.** GTA VI keeps almost everything inside `.rpf` archives, many of them nested
inside other archives. Palmtree reads them all and shows them as a folder tree. Double-click to go
in, use Back and Up like in Explorer, and search a whole archive by name with Ctrl+F.

**Works out file names.** The game doesn't store most of its file names, only a number made from
each name. Palmtree can go through the game's own files and recover the real names, so you see
`Global.zldbmt` instead of `hash_6ac1…`. It takes a few minutes the first time and gets saved.

**Previews files.** Click a file to see what's in it: text tables as readable lines, text files as
text, and anything else as raw bytes.

**Extracts anything.** One file, a selection, a whole archive, or everything at once. What comes
out matches, byte for byte, what other GTA VI tools pull from the same archives.

**Shows textures.** Texture dictionaries (`.ztd`) open in a viewer with every texture inside, every
mip level and zoom up to 16x. You can export any texture, or the whole dictionary, as PNG or DDS.

**Lets you change the game's text.** This is the first kind of editing Palmtree can do. Open a text
table, click a line, type something else and save. "Find text" searches every line in the game
(over 320,000 in English) so you can find what you saw on screen and jump straight to it. The game
ships 13 languages and Palmtree tells you which one each file is in.

**Installs mods.** Mods come as `.palm` files. Double-click one and Palmtree shows you what's in
it: who made it, what it does, and every line it changes. Click Install and it's in. Uninstall
puts back exactly what that mod changed and nothing else, so your own edits and other mods stay.
If two mods change the same line, Palmtree tells you before you install. You can also turn your
own changes into a `.palm` to share, with a name, a description and an icon. For now a mod can
change text; more kinds of files will follow.

## How editing works, and the catch

GTA VI checks a signature on each archive's table of contents when it loads it. Only Rockstar can
make that signature, so an archive that's been rebuilt won't load. That's the reason most tools
can only read GTA VI files so far.

Palmtree doesn't rebuild anything. It packs your change into exactly the space the original file
had and writes only those bytes, so every table the game checks stays identical. Before writing,
Palmtree saves the original bytes, and the Changes window can put them back exactly, one change or
all of them at once.

The catch: nobody has confirmed in the game yet that it accepts a file changed this way. Everything
I can check outside the game says it should, but I'd rather tell you that up front. If you try it,
please let me know what happened.

Two more limits for now. A changed line can't be longer (in bytes) than the original line, and the
editor counts that for you as you type. And close the game before saving a change.

## Compared with OpenIV

Palmtree copies the parts of OpenIV people liked: the Explorer-style layout, opening archives like
folders, previews, extracting, and editing files in place. It's not finished. Here's where it
stands:

| | Palmtree today |
| --- | --- |
| Browse, search and extract archives | Yes |
| Real file names | Yes, recovered from the game's files |
| Texture viewer and export | Yes (PNG and DDS) |
| Text editing | Yes, with undo |
| Replace textures | Not yet |
| Model viewer and export to Blender | Not yet |
| Audio | Not yet |
| Mod packages | Yes, `.palm` (text for now), with uninstall |
| Mods folder for add-on cars and maps | Not yet |

Those are next, roughly in that order.

## Which versions

Palmtree works with the Xbox Series version of GTA VI (1.0.2.1). The PC version will be supported
when it comes out. GTA V, GTA V Enhanced and Red Dead Redemption 2 are planned for after the GTA VI
side is finished.

## Download

1. Open the [latest release](https://github.com/skpc97/palmtree-releases/releases/latest).
2. Download `Palmtree_…_x64-setup.exe` and run it.
3. Start Palmtree from the Start menu. It looks for your game on its own; if it can't find it,
   click "Add a game folder…".

Windows may say the installer is from an unknown publisher, because it isn't code-signed. Click
"More info", then "Run anyway".

Palmtree updates itself. When a new version is out, it offers to install it the next time you open
it.

## Good to know

- Palmtree ships no game files and no keys. It reads what it needs from your own copy of the game.
- It only goes online to check for updates.
- Mod single player only. Don't take changed files online.

## Support

Palmtree is free. If it saves you time, you can buy me a coffee on
[Ko-fi](https://ko-fi.com/cpks_).

Come hang out on the [Discord](https://discord.gg/VCs5WdDtUX) for help, mods and other GTA VI
stuff.

Found a bug or want something added? Open an issue here.

Palmtree isn't made by or linked to Rockstar Games or Take-Two Interactive.
