---
title: "SNES Dragon Ball Z: Super Saiyan Densetsu — Same Game, HD Screen"
date: 2026-12-09
draft: false
tags: ["SNES", "HD remaster", "Snes9x", "libretro", "AI agent", "Claude Code"]
summary: "The original emulator keeps running the game logic; only the screen is redrawn with HD art. Notes from building the first island and Kame House."
cover:
  image: "01-before-after.jpg"
  alt: "The original SNES first island and the same island redrawn in HD"
  relative: true
  hiddenInSingle: true
ShowToc: true
---

![Original and HD first island](01-before-after.jpg "Left: the original SNES screen. Right: the same game, running, redrawn in HD")

On the left is the opening screen of **Dragon Ball Z: Super Saiyan Densetsu**, a 1992 Super Famicom game, running with a Korean fan translation. On the right is the same game at the same moment. The game logic still runs frame by frame in the original emulator. Only the screen is redrawn with HD art.

As in my previous post ([PS2 Dragon Quest VIII, native on Android](/en/posts/dq8-android-recomp/)), an AI coding agent (Claude Code) did most of the work. I wrote the instructions for each phase, read the reports and looked at the running game, then approved the next step. It's only the first island so far, but the direction is settled, so here are some notes from the halfway point.

## 1. The goal

### Between a remaster and an emulator

There are usually two ways to make an old game look better:

- **Remake:** rebuild the game from scratch. It looks great, but hit detection and event order tend to drift from the original.
- **Emulator filters:** scale up and smooth the original image. It plays exactly like the original, but 256×224 pixel art stays pixel art no matter how much you filter it.

This project sits in between. The emulator runs the untouched game, and **only when the screen is drawn** do HD images replace the original graphics. The original game decides where Goku stands, when he walks into a house, and what dialogue appears. The HD side only watches and draws along.

### Rule: not one byte may differ from the original

Every phase ran the same check. With the same input, HD mode on or off, these must match:

- **Original image:** the frame the emulator draws (RGB565)
- **Game state:** the whole game state, serialized as a save state

If both match on every frame, the HD layer had no effect on the game. The emulator runs exactly once per frame; nothing re-runs a frame to build the HD image.

### Starting point

- **Emulator:** the [Snes9x](https://github.com/snes9xgit/snes9x) libretro core, pinned to one commit.
- **Game:** the Japanese ROM with the v1.3 Korean patch by **노아의방주**. The ROM is only read, never modified.
- **Art:** the HD images (Goku, Kame House, palm trees, island terrain) were made with an image-generation AI.
- **Runtime:** for now, a Python prototype on Windows. The goal is to move to an Android handheld later.

## 2. First wall: erasing just the original character

An SNES screen is built from layers:

- **Background layers (BG):** sea, island
- **Sprites (OBJ):** Goku, the house, palm trees

To swap in an HD Goku, you need a screen with only the original Goku sprite removed. But all the emulator hands out is one finished, composited frame. There is no way to know the color of the grass behind Goku.

So I had a small patch made to Snes9x's sprite drawing function (Phase 0.2):

1. Draw the original screen as usual.
2. In the same frame, draw a second screen without the target sprite.
3. Also pass out a mask of the pixels where that sprite was actually visible.

The original output is untouched. For 94 frames, the original image and game state were byte-identical to the stock DLL.

![HD Goku size comparison](02-hd-goku-sizes.jpg "Original sprite (top left) and HD Goku at 1×, 1.5× and 2×. 1.5× became the default")

Next, the Goku art sheet (4 directions × walking and standing) was cleaned into 12 master images, then into 36 images in different sizes (Phase 0.4). The original Goku is closer to two heads tall; the HD Goku is about 6.5. So the feet are the anchor point. If the HD Goku's feet land where the original sprite's feet were, the taller character doesn't look out of step with the collision.

## 3. Backgrounds: replace tiles, or paint the whole island?

### Tile-by-tile replacement (Phase 0.5-A to F)

The first approach classified the original background tiles by material and gave each one an HD texture: sea, grass, sand, cliff.

- Per-pixel material from the original tile number and palette
- A static layer fixed in world coordinates, not screen coordinates
- When the camera moves, only the newly visible tile columns are updated
- Shore foam moves in step with the game's own palette cycling (the effect that animates the water)

![Phase 0.5-C and 0.5-D](03-phase-0.5c-0.5d.jpg "Left: 0.5-C, the first version with the real art. Right: 0.5-D, with refined cliff, sand and shore layers")

The sea and grass improved quickly. The cliffs did not. On the original island the cliff is a thin strip only 4–10 pixels tall. Swapping textures on that strip never produced the tall rock cliffs from the concept art. Scaled up, it went blurry or grew column-like stripes. Building separate cliff pieces and stitching them together left visible seams.

### One painting of the whole island (Phase 0.5-G/H)

So the approach changed: paint the entire island as one HD image, then fit that image onto the original terrain.

The catch is that the painting is not exactly the shape of the original terrain. There must be no grass in the painting where the game won't let you walk, and no sea in the painting where the game lets you walk.

Two things were measured:

- **Original terrain:** where the island's top surface is, from the background tiles
- **Actual walkable area:** Goku was walked in every direction inside the game, and every spot his feet reached was recorded

The painting was moved, rotated and scaled to fit those results (an affine transform), and the remaining error was nudged out with a constrained displacement field. The top-surface overlap (IoU) is 0.907.

![Phase 0.5-F and 0.5-H](04-phase-0.5f-0.5h.jpg "Left: 0.5-F, cliffs assembled from tiles. Right: 0.5-H, one fitted painting of the whole island")

### Sea and shore (Phase 0.5-I)

Sea color comes from the distance to the shoreline: shallow teal near the shore, deeper blue farther out. Foam rolls in and out along the shore on a 1.2-second cycle, with a different phase at each point.

A set of 32 foam images was tried and dropped, because on the shore they looked like scratches. Instead, foam is generated from the shore distance data. The display scale changed too: 125% by default, with the camera framing the island in the middle of the screen.

## 4. Moving Kame House (Phase 0.5-J)

![0.5-I and 0.5-J](05-phase-0.5i-0.5j.jpg "Left: Kame House in the middle of the island (0.5-I). Right: Kame House moved to the sandy yard at the upper right (0.5-J)")

In the original game, Kame House sits in the middle of the island. I wanted it at the upper right, as in the concept art. But moving only the picture gives you this:

- An invisible wall in the middle of empty grass
- A door that opens on bare ground, not at the house
- Goku stepping out of the house in the wrong place

The instructions said so plainly: an implementation where only the visuals move, out of line with the existing door and collision checks, would not be accepted. So the house had to move inside the game too.

### Where the house position lives

The agent read the game's work RAM (WRAM) while moving Goku around, looking for addresses whose values followed him. The answer was simpler than expected:

- Goku's coordinates are at `$7E01A2`/`$7E01A4`.
- Kame House is one 6-byte entry at `$7E1000` (2 bytes type, 2 bytes x, 2 bytes y).
- **That single entry decides the house sprite position, the collision box, the door check, and where you appear when you leave (house y + 16).**

Changing just that entry moved the sprite, the walls and the door together. One problem remained: every time the map loads, the entry is copied again from a table in the ROM. Walking out of the house put it back in its old spot.

### ROM file untouched; patch in memory only

The rule was not to modify the ROM file. So the libretro cheat feature does the work: it changes only the house coordinate bytes of the ROM data loaded in memory, while the game runs.

1. Of the 4 coordinate bytes in the ROM table, only the 2 that actually change (the low bytes of x and y) are overridden.
2. If the map is already loaded, the WRAM entry is fixed too, for example after loading a save state made by an older version.
3. If Goku is standing where the house is about to go, the switch waits until he steps away, so he can never end up trapped inside the walls.

The K key switches between the old and new positions. In the old position, 48 frames of walking and 320 frames of entering and leaving match the previous version in both image and state.

![Measured collision and door area](06-collision-door.jpg "Measurements over the running game. Yellow: where the feet can reach. Light blue: door check. Pink: collision box of the moved house")

After the move, the walkable area was measured again from scratch. The old house spot became walkable ground, and the new spot is blocked. On the old spot there is now a sand path that narrows as it runs southwest from the new door. Every pixel of the path lies inside the area you can actually walk.

![Walking through the old house spot](08-old-spot-walk.jpg "Walking north through the spot where Kame House used to be")

![Interior and exit](07-interior-exit.jpg "Inside the house, entered through the new door (original screen), and Goku standing at the new door after leaving")

Pressing up at the new door enters the house on frame 34. Master Roshi, Bulma and Krillin inside match the previous version for 225 of 225 frames. On the way out, Goku stands at the new door.

## 5. How the AI agent was run

### Phase instructions and approval

Same as the DQ8 project. Each phase gets instructions covering the goal, what is forbidden, what to verify and what to deliver. The agent implements, verifies, and returns screenshots from the running game along with a report. I look at the screen and decide whether to move on. From 0.1 to 0.5-J that was about fourteen round trips.

A few lines go into every set of instructions:

- "Do not declare completion with placeholder geometric graphics."
- "Keep the layout mock-up separate from the actual running result."
- "Mark anything not verified as unconfirmed."

In graphics work, concept art and real screenshots get mixed up easily, so every comparison image is labeled either "actual run" or "concept".

### Technically done is not visually done

Passing every check doesn't mean it's finished if it looks bad. Reports separate the two, as in "technical implementation complete, graphics quality partially complete". For 0.5-D, every check passed, yet the report said the cliffs fell short of the concept. Reports like that piled up, and that is what led to the one-painting approach.

### Times the agent got it wrong

- **Clearing the cheat made the house disappear.** At first all 4 coordinate bytes went into the cheat. But when this DLL clears a cheat, any byte that had been "changed" to its original value gets reset to 0x7F. The house coordinates broke and the house vanished. It turned up in a test that switched K back and forth repeatedly: only 198 of 320 frames of the door sequence matched. Now only the bytes that actually change go into the cheat.
- **A one-frame ghost.** At the moment of the move, the HD house moved immediately. The original sprite, however, is drawn one frame later, so the original pixel-art house showed up in the old spot for one frame. This was caught by looking at the comparison images; the numbers alone would have missed it. Now the HD house moves on the same frame as the original.
- **Progress reports in English.** All reports were supposed to be in Korean, but during long sessions the agent slipped back into English a few times. Each time it was pointed out, it switched back.

## 6. Wrapping up

### Performance and open issues

| Item | Value |
|---|---|
| Compositing one frame (125%) | about 37 ms; short of 60 fps (16.7 ms) |
| Memory | about 290 MiB |
| Match with the original | Original image and game state identical every frame; the only difference is the intended house coordinate |

- It's slow because it's still a Python prototype. Moving it to the GPU is the next stage.
- The HD Kame House (about 42 px) is wider than the original collision box (29 px), so behind the left side of the house Goku looks slightly sunk into the wall.
- Other events on the island, battles and in-game saving are not tested yet.
- Above all, it's still **just the first island**.

### About distribution

This is a personal research project. I don't distribute the ROM, the Korean patch, graphics taken from the game, this project's executables or the HD art, and won't provide them on request.

### Credits

- [Snes9x](https://github.com/snes9xgit/snes9x) — the SNES emulator that actually runs the game (non-commercial license)
- [libretro](https://www.libretro.com/) — the API used to drive the emulator core
- **노아의방주** — Korean patch v1.3 for Dragon Ball Z: Super Saiyan Densetsu. This post does not distribute the patch.
- Claude Code (Anthropic) — the AI coding agent that did most of the implementation
- HD art — made with an image-generation AI

Dragon Ball and *Dragon Ball Z: Super Saiyan Densetsu* belong to their respective rights holders. Game screens in this post are shown for comparison.
