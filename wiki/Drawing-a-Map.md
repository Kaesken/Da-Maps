# Drawing a map

[← Wiki home](README.md)

![A map with rooms, links and place names](images/canvas-plain.png)

A Da'Maps map is **rooms** (the squares), **links** between them (the lines, which are the room's exits), and **place names**. Four tools do all the drawing. Pick one in the toolbar or with its key.

## ⬚ Select (V)

The everyday tool.

- **Click a room** to select it and edit it in the side panel.
- **Click empty space** to select nothing and see the map's own settings.
- **Drag a room** to move it. If several rooms are selected, dragging any of them moves them **all**, and they all stay selected.
- **Drag on empty space** to draw a box. Every room inside it is selected, and so is every **place name** the box touches, even just part of a word, so you can move a whole area, names and all.
- **Shift-click** (or **Ctrl-click**) a room or a place name to add it to the selection, or take it out again. **Shift-drag** a box to add more rooms to what's already selected.
- **With several selected, click one of them** (without dragging) to keep just that one. Click a selected place name that way to edit its text.
- Selected rooms and place names move, nudge (arrow keys) and delete together.
- **Esc** selects nothing.
- **Ctrl+A** selects every room on the floor you're looking at.

## ■ Room (R)

- **Click empty space** to place a new room. It's selected straight away, with the cursor in its **Title** box so you can type the title.
- **Shift-click** to place a room **already linked** to the room you had selected. Keep shift-clicking and you draw a whole street room by room.
- **Click a room that's already selected** to deselect it. With several selected, the click keeps just that one, as with Select.
- You can also drag rooms to move them with this tool.

New rooms get the next free room number, shown as **Room #N** at the top of the side panel.

## ╱ Link (L)

- **Drag from one room to another** to link them. That adds an exit each way, named by the direction you dragged: drag east and you get an *east* exit, plus a *west* exit coming back.
- Hold **Shift** while dragging for a **one-way** exit, drawn as a dashed line.
- Hold **Ctrl** while dragging to **unlink** two rooms. Both exits between them are removed.
- If the two rooms are on different floors, the exits are *up* and *down*.

New links take the surface chosen in the toolbar's **as** list (plain link, Road, Dirt path, Bridge, River), so you can draw a whole road in one go. See [Pictures](Pictures.md).

## A Label (T)

- **Click empty space** to put a place name there. It starts as *Place name*, with the text ready for you to type over.
- **Drag a place name** to move it (with any tool but Link).
- **Click a place name** to edit its text or position, or delete it, in the side panel.
- **Place names look the same as in Lichborne**: the same size and letters, so if two names don't overlap in the editor, they won't overlap for players.

## Doing things to several rooms at once

Select several rooms and the side panel offers:

![The panel with several rooms selected](images/multi-panel.png)

| Section | What it does |
|---|---|
| **Colour for all** | Gives every selected room the same colour, or none. |
| **Floor → Move to** | Moves them all to another floor, including one just above or below. |
| **Picture → Path between them** | Sets what every path between the selected rooms is drawn as. Shows *(mixed)* when they differ. |
| **Give them a roof / No roof / Raise their roof / Lower their roof** | Roofs for all of them. See [Pictures](Pictures.md#roofs). |
| **Link them in a row** | Links each room to the next, in the order you selected them. |
| **Unlink them** | Removes every exit between the selected rooms, both ways. Exits to other rooms stay. |
| **Delete N rooms** | Deletes them, and every exit leading to them. |

## Moving things precisely

- **Snap** (toolbar): rooms and labels snap to a 5, 10 or 20 grid when placed or moved. 5 is the default, and the editor remembers what you pick; rooms are 8 across and usually 20 apart. Hold **Alt** while placing or dragging to ignore the grid.
- **Arrow keys** nudge the selection by one grid step. **Shift+arrow** nudges five steps.
- In a room's panel you can type an exact **X** and **Y**.

## Deleting

Select rooms or a place name and press **Delete** (or **Backspace**), or use the panel's **Delete** button. Deleting a room also removes every exit that led to it.

**Delete** works even right after placing a room, while the cursor is still in its empty Title box. In a box with text in it, Delete edits the text as usual.

## Undo and redo

Everything can be undone. **Ctrl+Z** undoes, **Ctrl+Y** (or **Ctrl+Shift+Z**) redoes, as do the ↶ ↷ buttons in the toolbar.
