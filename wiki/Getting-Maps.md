# Getting maps

[← Wiki home](README.md)

There are four ways to get a map in front of you: download the official ones, open one you have, start a new one, or import a Genie map.

## ⇩ Latest maps

Click **⇩ Latest maps** in the toolbar (or **File → Get latest maps…**). The editor checks the Da-Maps GitHub, compares the official maps with the ones in your maps folder, and tells you what it found before changing anything.

**If you're already up to date**, it says *Your maps are up to date* and stops.

**Otherwise** it lists, in up to three groups:

- **New maps:** official maps you don't have yet.
- **Updated maps:** maps you have, unchanged by you, that have a newer official version.
- **You've changed these, and they also have a newer official version:** maps you've edited yourself.

and asks what to do:

| Button | What happens |
|---|---|
| **Update** | Adds the new maps and updates the others. (Shown when you haven't changed any of them.) |
| **Update, keep my changed maps** | Adds and updates everything **except** the maps you've changed. Your versions stay as they are. |
| **Update and replace my changed maps** | Updates everything, **including** your changed maps, which are replaced by the official versions. |
| **Cancel** | Changes nothing. |

When it's done it tells you how many maps were updated and where they are.

### How it knows which map is which

People rename their `.damap` files, so the editor doesn't go by file name. It goes by a hidden **link key** stored inside each map (for older maps it looks like `Map1_Crossing.xml`, a name kept from the Genie maps they came from). The editor doesn't show it and you never need to touch it. And it remembers what each official map looked like when you downloaded it, which is how it can tell a map **you** changed from one that was only changed on GitHub.

### When an official map is renamed

If an official map's file is renamed on GitHub (say `The_Crossing.damap` becomes `Crossing.damap`), your copy is renamed to match the next time you get the latest maps. If that map is open in the editor, the editor follows it to its new name, so saving doesn't recreate the old file. Your copy is left alone if you've changed it, or if a different file already has the new name.

### If the map you have open gets updated

The editor reloads it straight away. If you had unsaved changes it leaves them on screen and tells you; saving then replaces the update with your version.

## Opening a map

**File → Open…** (Ctrl+O) opens a `.damap` file. The dialog starts in your maps folder.

## Starting a new map

**File → New map** (Ctrl+N) gives you an empty map called *New map* and switches to the **Room** tool, ready to place your first room. Before anything is cleared you're asked whether to save changes to the map you had open.

## Importing a Genie map

**File → Import Genie map…** reads a Genie map file (`.xml`) and turns it into a Da'Maps map: rooms with their titles and descriptions, positions, exits, colours, other names, doorways and place names. It opens as a new, unsaved map, so save it somewhere when you're happy. This is a good starting point for an area that has a Genie map but no Da'Maps map yet.

## Saving

- **Save** (Ctrl+S, or the gold **Save** button) saves to the file you opened. A map that's never been saved asks where to put it, starting in your maps folder and suggesting a file name from the map's name.
- **Save as…** (Ctrl+Shift+S) always asks.

After saving, the status bar says *Saved*, or *Saved. Worth a look:* followed by anything the map's health check noticed.

Saves are safe: the editor writes a temporary file first and only then replaces the old one, so a failed save never leaves you with half a map.

If you close the editor with unsaved changes it asks: **Save**, **Don't save** or **Cancel**.

## The map's own settings

Click empty space on the map to see the map's settings in the side panel:

| Setting | What it is |
|---|---|
| **Name** | The map's name as players see it, e.g. *Riverbend*. |
| **Map id** | A short id Lichborne uses behind the scenes to tell maps apart and to remember where you were on each one. Players never see it or need to know it. Every map needs a different one. |

You can rename the `.damap` file and change the map's **Name** however you like. **On an existing map, leave the map id as it is.** A new map is given its own hidden link key when you first save it, so squares on other maps can be attached to it.
