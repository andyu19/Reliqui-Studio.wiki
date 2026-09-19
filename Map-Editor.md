# Map Editor

The **Maps** tab replaces RPG Maker XP's map editor. It writes the same `Data/MapXXX.rxdata` files,
so your project stays compatible either way.

Four modes across the top: **Tiles**, **Events**, **World** and **Common events**.

## Tiles

### Tools

| Tool | What it does |
|---|---|
| 🖌 Brush | Paint one cell at a time. Hold and drag to paint a stroke. |
| 🪣 Paint bucket | Fill a connected area. |
| ▭ Rectangle | Drag a box and release: the whole area is painted in one go. One Ctrl+Z undoes all of it. |
| ▦ Select | Drag to mark an area, then Ctrl+C / Ctrl+V to copy it somewhere else. |

Right-clicking the map picks up whatever tile is under the cursor (eyedropper). The toolbar shows
the **coordinates of the cell under your cursor** while you work.

### Layers

The game engine draws three layers; the editor gives you **up to eight**. When you save, the extras
are flattened for the game (layer 1 is the ground, and the two topmost non-empty layers of each cell
go into the map file), while the full version is kept beside the map so the editor always shows your
real work. Nothing is lost.

Pick a concrete layer to paint; **All** is for viewing only.

### Palette blocks

Drag across the palette to grab a block of tiles — a whole house, a tree, a fence — and paint with
it. The block repeats from wherever you started the stroke, so it tiles cleanly. Autotiles calculate
their own borders as you paint.

### Autotiles and the tileset

The seven round slots above the palette are the tileset's autotiles. The **🧱 Tileset** button opens
a dialog where you can change:

- the tileset's **name**,
- the **graphic** it uses, from whatever is in `Graphics/Tilesets`,
- each of the **seven autotile slots**, from whatever is in `Graphics/Autotiles`, with a preview.

**To add a brand-new autotile:** copy its PNG into your project's `Graphics/Autotiles` folder and
pick it here. No RPG Maker XP involved.

Only the name, graphic and autotile names are rewritten — the passage, priority and terrain-tag data
of the tileset is left exactly as it was. `Tilesets.rxdata` is backed up before writing, and a
graphic name that isn't really on disk is refused (such a name boots fine and then crashes the game
when the map opens).

### Shortcuts

- **Ctrl+Z** undo · **Ctrl+S** save · **right click** eyedropper
- **Ctrl+C / Ctrl+V** copy and paste a selection (▦ tool), **Esc** cancels

## Events

Double-click an empty cell (or click a cell and press **＋ Event here**) to open the recipe picker.
Double-click an existing event to edit it.

### Recipes

One click builds a working event you only have to retouch:

| Recipe | What you get |
|---|---|
| 🪧 Sign | A message box. |
| 🧍 NPC | A character with dialogue. |
| 🔴 Item (Poké Ball) | A pickable item, with a self switch so it's taken once. |
| 🎁 Give a Pokémon | Pick species and level, write the greeting; a self switch keeps it one-time. |
| ⚔ Trainer | Intro, battle and post-battle line, wired to a trainer type. |
| 💊 Nurse | A working Pokémon Center heal. |
| 🛒 Shop | A shop with its item list. |
| 🚪 Teleport | Warp to another map, and the return warp is created for you. |
| 🚢 Harbor | Inter-region travel through `pbTravelToRegion`. |

### Moving and duplicating

- **Drag** an event to move it to another cell. The move is saved straight away; if the write fails
  the event snaps back where it was, so what you see always matches the file.
- **Ctrl+C** copies the event on the selected cell and **Ctrl+V** pastes it as a **new** event with
  its own id.
- Neither dragging nor pasting will land on a cell that already has an event.

## Autosave (optional, off by default)

**Home → 💾 Map editor autosave.** With it off — the default — a map is saved only when you press 💾
or Ctrl+S. Turn it on and pick an interval (30 s to 10 minutes) and the open map saves itself
whenever it has changes.

It stays out of your way: it skips saving while you're mid-stroke, mid-drag or mid-paste, does
nothing outside the Maps tab, and if the map changed outside the Studio it tells you and switches
itself off rather than overwriting someone else's work.

This is a tool preference, stored with the Studio. It is **not** the same as the in-game silent
autosave, which lives in ⚙ Game settings → Quality of life.

## World mode

A free canvas where you drag maps around to lay out your region; edges that line up become real
connections in `connections.txt` when you save. Mouse wheel zooms, Ctrl+Z undoes, and a green edge
means "this will be written as a connection" while red means the maps overlap.

## Safety

- Every save backs up the original file first (rotating, last 30 per file).
- **Close RPG Maker XP before editing here.** If RMXP saves afterwards it will overwrite your work.
