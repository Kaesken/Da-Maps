# Room details

[← Wiki home](README.md)

Click a room with the **Select** tool and the side panel shows everything about it.

<img src="images/room-panel.png" alt="A room's panel" width="378">

## Title and description

These two matter most. **Da'Maps finds where a player is by matching the room they're standing in against these**, so copy them from the game exactly.

- **Title:** the room title as the game shows it, **without the square brackets**. In the game you see `[Riverbend, Market Road]`; type `Riverbend, Market Road`.
- **Description:** the room description, as the game shows it. If the room has more than one (a different description by day and by night, say), put each one **on its own line**.

Spelling, capitals and punctuation all count. Copying straight from the game window is the safest way.

> When you place a new room, the cursor goes straight into its Title box, so you can type the title and move on.

## Colour

The coloured squares give a room a meaning on the map, using the same colours as the Genie map community and Lichborne's map legend. Hover over a swatch to see what it means. The first swatch (with the red slash) means *no colour*.

| Colour | Means |
|---|---|
| Magenta | Transport (portal, ferry…) |
| Bright green | Interesting room |
| Orange | Guildleader |
| Teal | Auto-healer |
| Red | Shop |
| Yellow | Stat training |
| Blue | Water (swimming) |
| Navy | Underwater (drowning) |
| Amber | Obstacle (roundtime) |
| Brown | Mining |
| Green | Lumberjacking |
| Tan | Ranger trailhead |
| Cyan | Player housing |
| Lavender | Shrine (pilgrim badge) |
| Dark purple | Depart room |
| Purple | Favor altar |

## Position

- **X** and **Y:** where the room sits on the map. Rooms are usually 20 apart. Dragging the room changes these for you.
- **Floor:** 0 is the ground floor, 1 is upstairs, -1 is below. Changing it moves the room to that floor. See [Floors](Floors.md).

## Extra

- **Other names:** other names people search for this room by, one per line. A shop's name is a good one: *general store* for *Mirela's General Store*.
- **Attach to Map:** attaches the square to **another map** (it gets a pink dashed outline), and players click it to open that map. Pick the map from the list, which shows the maps in your maps folder by name. **Open** jumps straight to that map. A map you don't have shows as *(not in your map folder)*. It still works for players, the editor just can't open it for you. Attaching keeps the square's **Lich room #**: it's still matched (or set by hand) like any room, and Lichborne uses it to walk players there with go2.

  <img src="images/doorway.png" alt="A doorway room" width="378">

- **Lich room #:** leave this **blank**. Da'Maps matches every room to Lich's own map by itself, and the number it matched shows here in grey, with the Lich room's title underneath. Only type a number if Da'Maps picked the wrong Lich room: what you type overrides the match. See [Lich room numbers](#lich-room-numbers) below.

- **Indoor / Outdoor:** what Lichborne's Room panel says about the room. **Automatic** (the default) takes it from Lich's map when the room is matched to a Lich room, and otherwise from the room's roof: a room with a roof is indoor. The Automatic choice says which it's using, e.g. *Automatic: Indoor (it has a roof)*. Pick **Indoor** or **Outdoor** only if that's wrong. Select several rooms to set them all at once.

## Lich room numbers

Da'Maps finds every room's place in Lich's own map, so it can walk you there with `;go2` and show what Lich knows about it. The editor shows you the result:

- **The small number on each room** is the Lich room it matches. It's worked out exactly the way Lichborne does it, from the room's title, description and exits, so what you see in the editor is what players get.
- **A ? with a dashed amber outline** means the room didn't match any Lich room. Usually its title or description doesn't quite match the game; fix that and the number appears. If Lich itself doesn't know the room, it will stay a ?, and that's fine: players still see it, they just can't `;go2` to it.
- **An amber number** is one you typed into **Lich room #** yourself.
- **The room's panel** says it in words: *Matched to Lich room #752: The Crossing, Lunat Shade Road.*

![Lich room numbers on the rooms of the Crossing, with a few unmatched rooms](images/lich-numbers.png)

<img src="images/lich-room-panel.png" alt="A room's panel with its matched Lich room" width="366">

The map's panel (click empty space) shows how many rooms matched, and **Show unmatched** selects the ones that didn't.

The editor reads Lich's map straight from your Lich install (usually `C:\Ruby4Lich5\Lich5`). It only ever reads it. If Lich is somewhere else, use **File → Choose Lich folder…**. **View → Show Lich room numbers** hides the numbers when you want a clean view.

Nothing about this is saved into the map. The numbers are worked out fresh, so if Lich's map gains a room later, players get the new match without the map changing.

## Picture

- **Roof:** puts a roof on the room in the map's picture.
- **Raise roof / Lower roof:** shown when Roof is ticked. Raise gives the room its own roof, standing on top of the roof it joins; raise again for another storey. Lower brings it down a storey.
- **Path to #N:** one list per room this room is linked to, setting what the path between them is drawn as: plain link (not drawn), Road, Dirt path, Bridge (wood), Bridge (stone) or River. Hover over it to see which room #N is.

All of this is explained on the [Pictures](Pictures.md) page.

## Exits

At the bottom of the panel is the room's exits table, one row per way out of the room.

<img src="images/exits.png" alt="A room's exits" width="378">

| Column | What it is |
|---|---|
| **Way** | The direction or kind of exit: north, northeast, east, southeast, south, southwest, west, northwest, up, down, out, go, or climb. |
| **Command** | What the player types to take it, e.g. `east`, `go door`, `climb ladder`. |
| **To #** | The room number it leads to. **0** means somewhere not on this map. Hover to see the room's title. A red border means there's no room with that number. |
| **👁** | **Hidden:** tick it for a real exit that shouldn't be drawn as a line on the map. |
| **✕** | Removes the exit. |

The **Link** tool fills this table in for you. Use it by hand for the special exits: doors, ladders, stairs, gates, "go river". **+ Add exit** adds a row. Changing the **Way** also updates the **Command**, unless you'd typed your own command.

Exits only go one way. If you add *go door* from the street into a shop by hand, add *out* (or similar) from the shop back to the street too.

**Delete room** at the bottom deletes the room and every exit leading to it.
