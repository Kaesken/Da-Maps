# A tour of the editor

[← Wiki home](README.md)

![The whole window](images/overview.png)

The window has four parts: the **toolbar** across the top, the **map** in the middle, the **side panel** on the right, and the **status bar** along the bottom of the map.

## The toolbar

![The toolbar](images/toolbar.png)

From left to right:

| Control | What it does |
|---|---|
| **⬚ Select** (V) | Click rooms to edit them, drag to move them, drag on empty space to select several. |
| **■ Room** (R) | Click to place a room. Shift-click places one linked to the room you had selected. |
| **╱ Link** (L) | Drag from one room to another to link them. Ctrl-drag unlinks. |
| **A Label** (T) | Click to put a place name on the map. |
| **as** | What new links are drawn as in the picture: plain link, Road, Dirt path, Bridge (wood), Bridge (stone) or River. Remembered between sessions. |
| **Floor** | Which floor you're looking at, with its room count, e.g. *Ground floor (35)*. |
| **+ Floor** | Starts a new, empty floor above the highest one. |
| **Snap** | Rooms snap to this grid when you place or move them: Off, 5 (to start with), 10 or 20. Your choice is remembered. Hold **Alt** to place freely. |
| **⤢ Fit** (F) | Zooms to show the whole floor. |
| **🖼 Picture** (P) | Shows or hides the painted picture under the rooms. |
| **🖌 Make picture** | Paints every floor again. Saving already paints the floors that changed. See [Pictures](Pictures.md). |
| **🌳 Materials** (M) | Trees, plazas, docks, ships, lakes and cemeteries to place on the map. See [Materials](Pictures.md#materials). |
| **👁 Preview** | Opens the map the way Lichborne shows it. See [Preview](#preview) below. |
| **Find room # or name** | Type a room # on this map, a Lich room #, or part of a title (or press **Ctrl+F**). Pick a result to jump to that room. A number no room on the map has finds the exits that lead to it, so you can track down a missing room. |
| **⇩ Latest maps** | Downloads the newest official maps. See [Getting maps](Getting-Maps.md). |
| **↶ ↷** | Undo (Ctrl+Z) and redo (Ctrl+Y). |
| **Save** | Saves the map (Ctrl+S). |

The tool you're using is lit up in gold.

## The map

This is where you draw. What you see:

- **Squares** are rooms. A coloured square has a room colour (a shop, a healer…). See [Room details](Room-Details.md#colour).
- **A blue outline** means the room is selected.
- **A pink dashed outline** is a square attached to another map (**Attach to Map**).
- **▲ and ▼** inside a room mean it has an exit up or down to another floor.
- **Solid lines** are exits both ways. **Dashed lines** go one way only.
- **Line colours** match Lichborne's: **grey** for compass moves (n, ne, e…), **orange** for a climb, **green** for any other move (go, up, down, out, swim…). With Light background on, climbs are blue.
- **Gold text** is a place name (label).
- **A small number on a room** is the Lich room it's matched to; a **?** in a dashed amber outline means no match. See [Lich room numbers](Room-Details.md#lich-room-numbers).
- **Underneath** is the map's picture: roads, rivers, bridges and roofs (when 🖼 Picture is on).

**Getting around:** the mouse wheel zooms in on the pointer. Drag with the **right** or **middle** mouse button, or hold **Space** and drag, to move the map. Press **F** to fit the floor to the window.

## The side panel

The panel shows whatever you've selected, and changes as you click:

| You've selected | The panel shows |
|---|---|
| Nothing (click empty space) | **The map's own settings**: its name, map id, a health check, and the picture controls. |
| One room | **That room**: title, description, colour, position, extras, picture, and its exits. See [Room details](Room-Details.md). |
| Several rooms | **Things to do to all of them**: colour, floor, paths, roofs, linking, unlinking, deleting. |
| A place name | Its text and position, and a delete button. |

![The map panel](images/map-panel.png)

The map panel's **Check** section reads your map for problems: room numbers used twice, rooms with no title, exits leading to rooms that aren't on the map, and rooms with no exits at all. Each problem has a **Show** button that selects the rooms it means and brings them into view (going to their floor if they're on another one). A room with a problem also says so at the top of its own panel. When the map is happy it says **✓ N rooms, nothing to fix**.

Below that, **Lich room numbers** says how many rooms are matched to Lich's map, with **Show unmatched** and **Choose Lich folder…** buttons.

## The status bar

Along the bottom of the map: how many rooms are on this floor, how many in the whole map, how many are selected, the map position under your pointer, and the zoom. Messages also show here briefly, like "Saved" or download progress.

## The menus

| Menu | Items |
|---|---|
| **File** | New map · Open… · Import Genie map… · Get latest maps… · Save · Save as… · Save as Genie map (.xml)… · Show saved maps folder · Choose Lich folder… · Quit |
| **Edit** | Undo · Redo · Select all rooms on this floor · Delete selected |
| **View** | Fit map to window · **Light background** · **Show Lich room numbers** · **Preview in Lichborne…** · full screen · developer tools |
| **Help** | How to use the editor · Check for updates… · About DaMaps Editor |

**Help → How to use the editor** opens a short built-in guide (it also opens each time you start the editor). Click **Got it** to close it, and tick **Don't show this again** first if you'd rather it didn't open at start. You can always open it again from the Help menu.

![The built-in help](images/help.png)

### Light background

**View → Light background** switches the whole editor to a light look. The map's picture is shown brightened, the same way Lichborne shows it to players who use a light theme, so you can see how your roads and roofs will look for them. **It only changes what you see**: pictures are always saved the normal way. The editor remembers your choice.

![The light background](images/light.png)

### Preview

**👁 Preview** (or **View → Preview in Lichborne…**) opens a second window showing your map exactly as Lichborne's Da'Maps would show it if the map were added to the official maps: Lichborne's own map view, its labels and room colors, and a freshly painted picture. Unsaved changes are included.

- It follows your background: Lichborne's dark theme normally, its light theme with **Light background** on.
- It's for **looking only**. Clicking rooms doesn't walk anywhere.
- After changing the map, click **Update** in the preview to see the change.
- It opens on a room Da'Maps matched to Lich. A brand-new area with no matched rooms is opened through **Global**, the way a player would find it, and its rooms show as **?** until they match.

![The preview](images/preview.png)
