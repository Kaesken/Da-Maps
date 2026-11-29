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
| **Snap** | Rooms snap to this grid when you place or move them: Off, 5, 10 (the usual) or 20. Hold **Alt** to place freely. |
| **⤢ Fit** (F) | Zooms to show the whole floor. |
| **🖼 Picture** (P) | Shows or hides the painted picture under the rooms. |
| **⇩ Latest maps** | Downloads the newest official maps. See [Getting maps](Getting-Maps.md). |
| **↶ ↷** | Undo (Ctrl+Z) and redo (Ctrl+Y). |
| **Save** | Saves the map (Ctrl+S). |

The tool you're using is lit up in gold.

## The map

This is where you draw. What you see:

- **Squares** are rooms. A coloured square has a room colour (a shop, a healer…). See [Room details](Room-Details.md#colour).
- **A blue outline** means the room is selected.
- **A pink dashed outline** is a doorway to another map.
- **▲ and ▼** inside a room mean it has an exit up or down to another floor.
- **Solid lines** are exits both ways. **Dashed lines** go one way only.
- **Gold text** is a place name (label).
- **Underneath** is the map's picture: roads, rivers, bridges and roofs (when 🖼 Picture is on).

**Getting around:** the mouse wheel zooms in on the pointer. Drag with the **right** or **middle** mouse button, or hold **Space** and drag, to move the map. Press **F** to fit the floor to the window.

## The side panel

The panel shows whatever you've selected, and changes as you click:

| You've selected | The panel shows |
|---|---|
| Nothing (click empty space) | **The map's own settings**: its name, link name, map id, a health check, and the picture controls. |
| One room | **That room**: title, description, colour, position, extras, picture, and its exits. See [Room details](Room-Details.md). |
| Several rooms | **Things to do to all of them**: colour, floor, paths, roofs, linking, unlinking, deleting. |
| A place name | Its text and position, and a delete button. |

![The map panel](images/map-panel.png)

The map panel's **Check** section reads your map for problems: room numbers used twice, rooms with no title, exits leading to rooms that aren't on the map, and rooms with no exits at all. When it's happy it says **✓ N rooms, nothing to fix**.

## The status bar

Along the bottom of the map: how many rooms are on this floor, how many in the whole map, how many are selected, the map position under your pointer, and the zoom. Messages also show here briefly, like "Saved" or download progress.

## The menus

| Menu | Items |
|---|---|
| **File** | New map · Open… · Import Genie map… · Get latest maps… · Save · Save as… · Show saved maps folder · Quit |
| **Edit** | Undo · Redo · Select all rooms on this floor · Delete selected |
| **View** | Fit map to window · **Light background** · full screen · developer tools |
| **Help** | How to use the editor · Check for updates… · About DaMaps Editor |

**Help → How to use the editor** opens a short built-in guide (it also opens the first time you start the editor). Click **Got it** to close it.

![The built-in help](images/help.png)

### Light background

**View → Light background** switches the whole editor to a light look. The map's picture is shown brightened, the same way Lichborne shows it to players who use a light theme, so you can see how your roads and roofs will look for them. **It only changes what you see**: pictures are always saved the normal way. The editor remembers your choice.

![The light background](images/light.png)
