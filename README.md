# Da'Maps

The maps behind **Da'Maps**, the hand-drawn DragonRealms map view in
[Lichborne](https://github.com/Kaesken/lichborne).

Da'Maps is built on the [Genie Maps](https://github.com/GenieClient/Maps), the
work of the Genie Maps team and everyone who has contributed to them over the
years. They're open source, and we're grateful they are: without them, Da'Maps
wouldn't exist.

Lichborne downloads this folder from GitHub, so a map fixed here reaches
players without a new Lichborne release.

## What the DaMaps Editor does

📖 **[The DaMaps Editor Wiki](https://github.com/Kaesken/Da-Maps/wiki)** has the full guide, with screenshots: every tool, room details, floors, pictures, sharing your maps, shortcuts and troubleshooting.

**DaMaps Editor** is a small Windows program for making and changing the maps
behind Da'Maps.

- **Draw maps:** place rooms, link them with exits, add place names, and add
  floors for upstairs and downstairs.
- **Room details:** give each room its in-game title and description, which is
  how Da'Maps knows where you are. Rooms can also be doorways onto other maps.
- **Pictures:** draw links as roads, dirt paths, bridges or rivers, and give
  buildings roofs. **Make picture** turns that into the image players see
  under the map.
- **Light background:** View → Light background lets you work in a light look,
  and shows pictures the way Lichborne shows them on a light theme. Saved
  pictures are the same either way.
- **Genie maps:** File → Import Genie map… starts a map from an existing Genie
  map.

**⇩ Latest maps**

- Downloads the newest official maps from this repository into your map
  folder.
- A map you've changed yourself is only replaced if you say yes.
- If an official map was renamed here, your copy follows the new name.

**Help → Check for updates…**

- Looks here for a newer version of the editor. It also checks on its own a
  few seconds after the editor opens.
- If there is one, **Update now** downloads it, closes the editor, installs the
  update and reopens the editor, usually within a few seconds.
- Most updates are small and quick. Occasionally one needs the full installer,
  which the editor downloads and runs for you.

**Sharing a map**

- Save the map (a `.damap` file) and its picture.
- Send them to whoever looks after the maps, so they can be added to Da'Maps
  for everyone.

## What's here

- `maps/` holds one `.damap` file per map, made and changed in the DaMaps
  Editor.
- `maps/index.json` lists every map with its git blob id. The DaMaps Editor
  reads it to see which maps changed. A GitHub workflow rewrites it on every
  push, or you can run `node tools/make-index.mjs` yourself.
- `art/` holds the painted pictures shown under the rooms: roads, bridges,
  rivers and roofs. The DaMaps Editor makes them (**Make picture**) and names
  each one in its map's `art` list, so a map and its picture change together.
  Push the `.damap` and its picture in the same commit.

## Installing the DaMaps Editor

Download the newest **DaMaps Editor** from
[Releases](https://github.com/Kaesken/Da-Maps/releases) (`DaMaps-Editor-Setup-<version>.exe`).
It installs for your Windows user, and Settings → Apps uninstalls it. Once
installed, it checks for new versions itself (Help → Check for updates) and
can update in place. Your maps, kept in `Documents\DaMaps`, are never touched
by installing, updating or uninstalling. Windows may warn that it doesn't
recognise the program, because it isn't code signed: click **More info** →
**Run anyway**.

To publish a new editor version: raise `version` in
`tools/damaps-editor/package.json` on Lichborne's `damaps` branch, then here open
**Actions → Publish DaMaps Editor → Run workflow**. GitHub builds the editor,
makes the release with the installer, and commits `editor/` (the small update
installed editors pick up by themselves). `editor/` is left out of Lichborne's
maps download.

## Getting the maps in Lichborne

Open the map panel, pick **Da'Maps**, and click **Download Da'Maps**. To pick
up changes later, click **Update** in the same view. Lichborne keeps its copy
in its own data folder and replaces it only once a new copy has downloaded
and checked out, so a failed download leaves the maps you had.

Pictures aren't part of that download (`.gitattributes` leaves `art/` out of
the zip). Lichborne fetches a map's picture the first time you open the map,
from the same commit as your maps, and keeps it until the next Update. The 🖼
button in the Da'Maps toolbar turns pictures off, and then nothing more is
downloaded.

Da'Maps also needs Lich's map database, because every square on the map is
matched to a Lich room. That match is made on your computer, against your own
Lich map, each time the maps or Lich's map change.

## The .damap format

Plain JSON, one room per line, so a change reads as a normal diff.

- `file` is the map's link name. It identifies the map, and it is what
  doorways on other maps point at.
- `includes` lists the old link names of side maps folded into this one, so
  doorways to those still arrive here.
- A room's `linksTo` makes it a doorway to another map, by that map's link
  name.
- A room's optional `lich` number overrides the automatic match to a Lich
  room.
- An exit's optional `surface` (`road`, `dirt`, `bridge`, `bridge-stone`,
  `river`) is what the path is drawn as in the picture, and a room's optional
  `building` puts it under a roof: linked rooms with a roof share one (the
  value itself isn't used). A room's optional `raised` (how many storeys up,
  1 to 9; older files wrote `true`, meaning 1) gives it its own roof, drawn
  standing on top of the roof it joins. A room's optional `indoor` (`true` or
  `false`) is set by hand in the editor and beats Lich's map; absent, Lichborne
  uses Lich's map, or the roof for a room Lich doesn't have.
- `art` lists each floor's picture: the file in `art/`, where its top-left
  corner sits in map units (`x`, `y`), its pixels per map unit (`scale`), its
  size, and a `stamp` the editor uses to tell when the picture is older than
  the map. A picture painted outside the editor (the Crossing's, by hand in
  Clip Studio) has no stamp, and the editor leaves it alone.
- `materials` lists pictures placed on the map from the editor's materials
  (trees, plazas, docks, ships, lakes, cemeteries): `item` (e.g.
  `trees/tree-grove`), its centre `x`/`y`, floor `z`, an optional `scale`
  (1 is its own size) and `rot` (degrees clockwise). Only the editor reads
  them, to paint the picture; Lichborne just shows the picture.

The file's own name doesn't matter; `file` inside it does.

## Credits

These maps started as the community Genie maps from
[GenieClient/Maps](https://github.com/GenieClient/Maps), exported on
2026-11-23 exactly as Da'Maps showed them, with each town's side maps folded
in. Thanks to everyone who drew and kept those maps up to date. They are
maintained here by Damiza, who also made the brushes the pictures are painted
with and painted the Crossing's picture by hand.
