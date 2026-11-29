# Sharing your maps

[← Wiki home](README.md)

Maps you make or fix only reach other players once they're added to the Da-Maps repository. Lichborne downloads its maps from there, so a map added here reaches every player **without a new Lichborne release**.

## Before you send a map

Run through this quick list:

1. **Titles and descriptions** are copied from the game exactly. They're how Da'Maps knows where a player is.
2. **The map's panel says ✓ nothing to fix.** Click empty space to see its **Check** section. Fix anything it lists: rooms without titles, exits to rooms that don't exist, rooms with no exits, room numbers used twice.
3. **Rooms match Lich.** The map's panel says how many rooms matched Lich's map; **Show unmatched** finds the rest. Fix the titles and descriptions you can.
4. **Doorways** point at the right maps.
5. **The picture is up to date**, if the map has one. Saving keeps it up to date; if the panel still says it's older than the map, click **🖌 Make picture**.
6. **The link name and map id** are unchanged, if you edited an existing map. Doorways on other maps depend on the link name.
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
