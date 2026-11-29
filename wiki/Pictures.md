# Pictures

[← Wiki home](README.md)

Every Da'Maps map can have a **picture**: a painted background of roads, dirt paths, bridges, rivers and roofs that players see under the rooms. You don't paint it by hand. You tell the editor what each path **is** and which rooms are **buildings**, and it paints the picture for you with a set of hand-made brushes.

![A village's picture in the editor](images/canvas-picture.png)

Press **🖼 Picture** (or **P**) to show or hide the picture while you work. It redraws a moment after every change.

## Paths: roads, dirt, bridges and rivers

Every link between two rooms can be drawn as one of:

| Surface | Looks like |
|---|---|
| **plain link** | Nothing. Just the line on the map. This is the default. |
| **Road** | Cobbled stone road |
| **Dirt path** | A rutted earth track |
| **Bridge (wood)** | Wooden planks |
| **Bridge (stone)** | A stone arch |
| **River** | Flowing water |

Linked rooms with the same surface become **one smooth curve** through all of them, not a string of straight pieces. Where roads meet, the straightest pair carries on through.

**Roads and dirt paths turn sharply on the grid.** A stretch of road that runs north, south, east or west is always dead straight, and where it turns onto another of those directions it makes a clean corner, like a city street. A stretch that runs at an angle curves smoothly into and out of the straight stretches beside it. Rivers always curve.

![Road, wooden bridge and river, close up](images/bridge-dark.png)

There are three ways to set a surface:

1. **Before drawing:** pick the surface in the toolbar's **as** list, then draw links with the **Link** tool. Every new link gets that surface. This is the fastest way to lay down a whole road.
2. **For a stretch:** select the rooms (a box drag works well for a street), and choose a surface in the panel's **Path between them**.
3. **One path at a time:** select a room and use its **Path to #N** lists in the Picture section.

A bridge over a river: draw the river as its own chain of rooms passing under the road, and give the road's links across it **Bridge (wood)** or **Bridge (stone)**. Bridges are drawn above rivers, roads and dirt paths.

**Bridges don't curve.** A bridge goes straight from room to room and turns at an angle, like a real one built of straight spans.

## Roofs

Tick **Roof** on a room to put a roof on it. **Linked rooms with a roof share one roof**, shaped to all of them, with its ridge running from room to room. That's how a four-room inn gets one big roof instead of four little ones.

- To roof several rooms at once, select them and click **Give them a roof**. **No roof** takes the roofs off.
- To keep two buildings that stand side by side **separate**, make sure their rooms aren't linked to each other. Use the street, or a door room with no roof, between them.

## Raised roofs

For an **upper storey**, like a tower or a taller wing, click **Raise roof** on its rooms (it appears once Roof is ticked). Those rooms:

- get **their own roof**, drawn standing **on top of** the roof they join, with a deeper shadow so it looks taller;
- **stay linked** to the rest of the building;
- sit **on** the lower roof, which carries on underneath them, so there's never a gap.

Click **Raise roof** again for **another storey**: a tower on top of an upper floor, up to 9 storeys. Each one stands on the one below with a deeper shadow. **Lower roof** brings it down a storey; at the bottom it shares the roof of the rooms it joins again. The panel says how many storeys up the roof is.

| Dark | Light background |
|---|---|
| ![Raised roof, dark](images/roofs-dark.png) | ![Raised roof, light](images/roofs-light.png) |

The Silver Swan Inn above has a four-room roof and a raised stair tower on its right. To do several rooms at once, select them and click **Raise their roof** or **Lower their roof**; each click moves them all one storey.

<img src="images/raised-panel.png" alt="A raised room's panel" width="378">

## Materials

**🌳 Materials** (or **M**) opens a panel of pictures you can put on the map: the ones from the Da'Maps Clip Studio pack.

| Group | What's in it |
|---|---|
| **Water** | Lakes, ponds and a soft pool, with soft edges that fade into the ground |
| **Plaza** | Plazas (one with a fountain), market stalls, tents and a cart |
| **Docks** | Piers and docks of every shape |
| **Other** | Cemeteries |
| **Trees** | Single trees, a grove, an autumn tree and two treehouses |
| **Transportation** | A ship, a ferry, an airship, a dirigible and a balloon |

![Materials in the editor](images/materials.png)

- **Click one, then click the map** to put it there. **Shift-click** to keep placing the same one (handy for trees). **Esc** stops.
- With the **Select** tool, **drag** it to move it, drag a **corner** to resize it, and drag the **round handle** above it to turn it, in 15° steps (hold **Alt** to turn it freely). **[** and **]** turn it too, and the panel on the right has its size, turn and position as numbers.
- **Copy and paste** keeps a material's size and turn: select it, press **Ctrl+C**, point where you want the copy and press **Ctrl+V**. Paste as many as you like, on any floor or even another map. **Duplicate** (or **Ctrl+D**) puts a copy right beside it. **Bring to front** and **Send to back** decide which one is painted on top when two overlap.
- Where they're painted: **water, plazas, docks and cemeteries go under the roads**, so a road can run across a plaza. **Trees and market stalls go over the roads**, under the roofs. **Ships and airships go on top** of everything.
- To draw a selection box over a material, hold **Shift** while you drag.
- With **🖼 Picture** off, materials show as dashed outlines.

They become part of the picture, so make the picture again after placing or changing them. Lichborne only ever sees the finished picture.

## Making the picture

When it looks right, **save** (**Ctrl+S**). The picture is made for you: a moment after the map is saved, every floor whose roads, roofs or materials changed is painted and saved in the **art** folder, and a note says **✓ Picture saved**. A big map like the Crossing takes a few seconds.

- If the map uses a **hand-painted picture** (like the Crossing), saving asks once whether to replace it with the editor's. Say **OK** and it does, now and every time you save. Say **Cancel** and the hand-painted picture stays until you click **🖌 Make picture**.
- **🖌 Make picture** (toolbar or **File** menu) paints every floor again, changed or not.

The editor paints **every floor** that has paths or roofs and saves one picture per floor:

| | |
|---|---|
| **Where** | An `art` folder beside your maps (`Documents\DaMaps\art`). If your map is in the Da'Maps repository's `maps` folder, it's the repository's own `art` folder. **Show art folder** opens it. |
| **Named** | After the map's `.damap` file: `Riverbend.webp`, or `Riverbend@1.webp`, `Riverbend@-1.webp`… when there are several floors. |
| **Format** | WebP, transparent wherever nothing is drawn, so the map's background shows through. Small enough for players to download quickly. |

The map remembers its pictures. Save the map afterwards (the editor does this for you).

### Is my picture up to date?

The map panel's **Picture** section tells you, floor by floor:

| It says | Meaning |
|---|---|
| **no picture yet** | You haven't made one. |
| **✓ picture up to date** | The picture matches the map. |
| **⚠ picture is older than the map. Make it again.** | You've moved rooms or changed paths or roofs since. Click **Make picture** again. |
| **✓ has a picture painted outside the editor** | Someone painted this picture by hand (like the Crossing's). The editor leaves it alone, and asks before ever replacing it. |
| **⚠ has a picture but nothing to draw any more** | The floor lost all its paths and roofs. Making pictures again removes the old one. |

## The light background

Some players use Lichborne in a light theme, and on a light background Lichborne shows pictures **brightened**, with their colours strengthened, so roads, bridges, rivers and roofs still stand apart.

**View → Light background** lets you see exactly that while you work: the editor turns light, and the picture is shown brightened the same way.

| Dark | Light background |
|---|---|
| ![Bridge, dark](images/bridge-dark.png) | ![Bridge, light](images/bridge-light.png) |

**This only changes what you see.** **Make picture** always saves the normal picture, whichever background you're working on, and Lichborne brightens it for light-theme players by itself.
