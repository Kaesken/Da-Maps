# Troubleshooting

[← Wiki home](README.md)

### Windows says it "protected your PC" and won't open the installer

The editor isn't code signed, so Windows SmartScreen doesn't recognise it. Click **More info**, then **Run anyway**. See [Installing](Installing-and-Updating.md#windows-protected-your-pc).

### An update keeps coming back

You click **Update now**, the editor closes and reopens, and it offers the same update again. Something else had the editor's files open while it tried to update, so the update couldn't replace them. Close any other program that might be looking at the editor's install folder (another Electron-based app looking at that folder can do this), then **Help → Check for updates…** and update again.

### I deleted my desktop shortcut

Find **DaMaps Editor** in the Start menu (or search for it). The program itself is in `%LOCALAPPDATA%\Programs\DaMaps Editor`.

### Where are my maps?

`Documents\DaMaps`. **File → Show saved maps folder** opens it. Pictures are in the `art` folder inside it.

### I pressed Delete and nothing happened

Delete removes the selection unless the cursor is in a box with text in it; then it edits that text. Click empty space on the map (or press **Esc**) to leave the box, then press Delete. Or use the **Delete room** button in the panel.

### Make picture says "Nothing to draw yet"

A picture is only painted for floors with at least one path that has a surface (Road, Dirt path, Bridge, River) or one room with a roof. Plain links aren't drawn. See [Pictures](Pictures.md).

### My picture says it's older than the map

You've moved rooms or changed paths or roofs since you made it. Click **Make picture** again.

### Two buildings next to each other got one roof

Linked rooms with a roof share one roof. Make sure the two buildings' rooms aren't linked directly to each other. Or, if one is an upper storey, click **Raise roof** on it. See [Roofs](Pictures.md#roofs).

### Latest maps didn't replace a map I changed

That's on purpose. A map you've changed is only replaced if you choose **Update and replace my changed maps**. See [Latest maps](Getting-Maps.md#-latest-maps).

### Attach to Map says "(not in your map folder)"

The square is attached to a map you don't have. It still works for players. Run **⇩ Latest maps** to get the official maps, and the doorway's map will appear in the list.

### A room shows a ? instead of a Lich number

It didn't match any room in Lich's map. Compare its **Title** and **Description** with the game, character for character, and fix any difference; the number appears a moment later. Some rooms Lich simply doesn't have, and they stay a ?. They still work on the map, but players can't `;go2` to them. See [Lich room numbers](Room-Details.md#lich-room-numbers).

### No Lich numbers show at all

The map panel's **Lich room numbers** section says why. Usually Lich isn't in `C:\Ruby4Lich5\Lich5`: click **Choose Lich folder…** and pick the folder with `lich.rbw` in it. Also check **View → Show Lich room numbers** is ticked.

### Da'Maps puts me in the wrong room in Lichborne

Find the room in the editor and look at its Lich number. If it's wrong, first check its **Title** and **Description** match the game exactly. If they do and Da'Maps still picks the wrong Lich room, type the right Lich room number in the room's **Lich room #** box.

### The editor's help says something different from this wiki

**Help → Check for updates…**. The wiki describes the newest version.

### Nothing is saved in the art folder

The picture is painted when you save, a moment after the map itself (look for **✓ Picture saved**). If the map uses a hand-painted picture (like the Crossing), saving asks first; if you clicked **Cancel**, nothing is written until you click **🖌 Make picture** in the toolbar. The pictures go in the **art** folder beside your maps (**Show art folder** at the bottom of the map's panel opens it).
