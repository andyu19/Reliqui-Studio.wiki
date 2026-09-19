# Battle Animation Editor

`Animations.rxdata` was the last file that still forced you back into RPG Maker XP. The
**Pokédex → 🎬 Animations** tab edits it directly.

## What an animation is

An animation is a list of **frames**, played in order. Each frame holds any number of **cells**: one
piece of the animation's sprite sheet, placed somewhere on screen with its own position, size,
rotation, opacity and blend mode. That is the whole model — a frame is a snapshot, a cell is one
graphic inside it.

## The editor

- **Animation list** — every animation in the project, searchable. Pick one to load it.
- **Timeline** — the frames, in order. Click one to edit it; the frame you are on is what the canvas
  shows.
- **Canvas** — the battle scene with the target sprite behind, so you can see where the effect
  actually lands. Drag a cell to move it.
- **Cell properties** — which tile of the sprite sheet it uses, X and Y, zoom, angle, opacity,
  blend mode (normal, add, subtract) and mirroring.
- **Preview** — plays the animation at the same speed the game uses, so what you see is what the
  battle shows.

## Working with frames and cells

- **Duplicate a frame** to build movement: copy it, nudge the cells a little, repeat. That is how
  most official animations are made.
- **Insert** puts a new frame between two existing ones; **delete** removes the current one.
- Cells can be duplicated and deleted the same way inside a frame.

## Notes

- The sprite sheet comes from `Graphics/Animations`. Drop a new sheet in that folder to use it.
- Timing is frames, not seconds: the engine plays them at a fixed rate, so more frames = slower.
- `Animations.rxdata` is backed up before every save, like every other file the Studio writes.
- Close RPG Maker XP before saving here.
