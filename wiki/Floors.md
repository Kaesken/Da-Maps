# Floors

[← Wiki home](README.md)

Rooms that sit on top of each other (the upstairs of an inn, a cellar, the levels of a tower) go on **floors**. You look at one floor at a time; rooms on other floors are hidden.

![The upstairs of the Silver Swan Inn](images/upstairs.png)

## Floor numbers

| Floor | Shown as |
|---|---|
| 0 | Ground floor |
| 1, 2, 3… | Up 1, Up 2, Up 3… |
| -1, -2… | Down 1, Down 2… |

## Moving between floors

- Use the **Floor** list in the toolbar. Each floor shows how many rooms it has, e.g. *Up 1 (2)*.
- Or press **Page Up** and **Page Down**.
- The view stays where it is when any of the new floor is on screen, so a floor drawn over the one you were on lines up with it. If none of it is on screen, the view slides (same zoom) to centre that floor. Lichborne will do the same once this reaches a release.

## Adding a floor

**+ Floor** starts a new, empty floor above the highest one and takes you there. Place rooms on it like on any other floor.

To start a floor **below** the ground floor, select a room and type **-1** in its **Floor** box (or select several rooms and use **Floor → Move to**).

## Moving rooms and place names to another floor

- **One room or place name:** type the floor number in its **Floor** box.
- **Several:** select them (rooms, place names or both), then pick a floor in **Floor → Move to**. Everything selected moves together. The list includes the floors just above and below the one you're on, even if they're still empty.

## Linking floors together

Stairs and ladders are exits like any other, with **Way** set to **up** or **down**:

1. Select the room at the bottom of the stairs, and add an exit in its exits table: **Way** *up*, **To #** the room upstairs.
2. Select the room upstairs and add the way back: **Way** *down*, **To #** the room below.

A room with an exit up shows **▲**, and one with an exit down shows **▼**, so you can see where the stairs are from either floor.

> **Floors or raised roofs?** Floors are for rooms that really are on top of one another. If you just want a building's upper storey to *look* taller in the picture, use a [raised roof](Pictures.md#raised-roofs) instead.
