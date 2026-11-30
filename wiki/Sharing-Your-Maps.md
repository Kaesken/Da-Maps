# Sharing your maps

[← Wiki home](README.md)

Maps you make or fix only reach other players once they're added to the Da-Maps repository. Lichborne downloads its maps from there, so a map added here reaches every player **without a new Lichborne release**.

## Before you send a map

Run through this quick list:

1. **Titles and descriptions** are copied from the game exactly. They're how Da'Maps knows where a player is.
2. **The map's panel says ✓ nothing to fix.** Click empty space to see its **Check** section. Fix anything it lists: rooms without titles, exits to rooms that don't exist, rooms with no exits, room numbers used twice.
3. **Rooms match Lich.** The map's panel says how many rooms matched Lich's map; **Show unmatched** finds the rest. Fix the titles and descriptions you can.
4. **Squares attached to other maps** (Attach to Map) point at the right maps.
5. **The picture is up to date**, if the map has one. Saving keeps it up to date; if the panel still says it's older than the map, click **🖌 Make picture**.
6. **The map id** is unchanged, if you edited an existing map.
7. **Look at it in 👁 Preview**, in both the dark and the light background. That's how players will see it.
8. **Save.**

## What to send

| File | Where it is |
|---|---|
| The map: `YourMap.damap` | Your maps folder, `Documents\DaMaps` (**File → Show saved maps folder**) |
| Its picture(s), if it has any: `YourMap.webp`, `YourMap@1.webp`… | The `art` folder inside your maps folder (**Show art folder** in the map's panel) |

Send them to the Da'Maps maintainer. If you're comfortable with GitHub, you can open a pull request instead: the map goes in the repository's `maps/` folder and its pictures in `art/`, **in the same commit**, so the map and its picture always change together.

## After it's added

- **Players** get it the next time they click **Update** in Lichborne's Da'Maps view (or **Download Da'Maps** the first time).
- **Other editors** get it through **⇩ Latest maps**.
- **You** get the official copy through **⇩ Latest maps** too. If your copy matches, nothing changes; if the maintainer adjusted it, you'll see it listed as updated.

## Using a map in Genie

**File → Save as Genie map (.xml)…** saves the map as a Genie client map, ready for Genie's **Maps** folder. It's named after the map's link key (for example `Map1_Crossing.xml`) so it replaces Genie's own copy of that map, but you can pick any name.

What's in it: every room with its title, descriptions, other names, colour, position, floor and exits; the place names; and squares attached to other maps (Genie opens those maps from them). What isn't: the picture (roads, roofs, bridges, materials) and the Lich room numbers, which Genie doesn't use. Your `.damap` isn't changed.
