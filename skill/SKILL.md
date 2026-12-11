---
name: pixel-foliage-system
description: Design, extend or port Nexus's Pixel Art Foliage Generator: layered pixel-art shrubs and trees grown as a branch graph and covered in ramp-indexed leaf sprites, with species presets, crown forms, bark textures, roots, grass, flowers, gradient maps, scenes, looks, a branch editor with bends and scissor trims, a forest plot, a vine crawler and PNG/turnaround/GLB/OBJ export. Use when editing index.html, making foliage sprites or leaf sets, writing or validating settings JSON, or porting any part of the system to a game engine.
---

# Pixel Art Foliage System

The reference implementation is `index.html` at the repo root. It is one file with every system inside one `<script>`, no build step and no dependencies. When the user asks for a change to the tool, edit that file. When they ask for new assets, settings or a port, follow the rules here so the result matches what the tool does.

The reference files go deeper. Open only the one you need:

| File | Read it when |
|---|---|
| [references/settings.md](references/settings.md) | You are writing, validating or explaining settings JSON, or adding a modifier. Lists every `M` key, its range and default, and every preset table (species, leaf sets, leaf colours, flowers, barks, scenes, looks). |
| [references/growth.md](references/growth.md) | You are touching the branch graph, crown forms, trunk/taper/roots, foliage placement, grass, flowers, sag, bends or trims, or porting growth. |
| [references/rendering.md](references/rendering.md) | You are touching colour, layers, light, shadows, outlines, sprite rotation, wind or draw order, or porting the renderer. |
| [references/tools.md](references/tools.md) | You are touching the branch editor, gradient bar, scissors, sprite editor, forest plot, vine crawler, downloads/3D export, storage or boot. |

## Map of index.html

Search for these section banners (`/* ---------- name ---------- */`) instead of reading the whole file:

`palettes and sprites` → `colour maths` → `modifiers` (GROUPS, LOOKS, SCENES, DEF) → `state` (`adopt()`) → `hue shift by height` → `layer filters and cluster shading` → `the plant: a branch graph` (`growPlant()`) → bark textures (`barkTexel`, `pixLine`) → `stage` (`draw()`, outlines, view) → `modifier controls` (LEAFSETS, FLOWERCOLS, SPECIES, LEAFCOLS, BTEX, TABS) → gradient map and layer dividers → `colour-by-height grid` → `gravity chart` → `sprite editor` (ICONS) → `colour picker` → `core shape editor` (branch editor, bends) → `settings in and out` → `boot` → `downloads` (turnaround, zip, GLB/OBJ) → `forest plot` → `vine crawler`.

## Sprite format

- A sprite is `{ W, H, g }`. `g` is a string of `W*H` characters, row by row from the top left.
- `.` is transparent. `0` to `f` (hex) index a **16-slot ramp**, never a fixed colour:
  - `0` outline, `1`–`6` blade shades from dark to light, `7` midrib, `8` side vein, `9` stem, `a`–`f` free brush colours.
  - Flower ramps use the same slots, with the flower centre in `7`.
- Sprites and fixed sizes (a loaded sprite must match exactly or it is rejected):

| Sprite | Size | Anchor `[x,y]` | Natural direction (`NAT`) |
|---|---|---|---|
| `leaf`, `leaf2`, `leaf3` | 18×18 | `[.2,.85]` | 45°, 50°, 35° |
| `droop` (hanging leaf) | 16×20 | `[.45,0]` | — (hangs from its topmost pixel) |
| `sprig` | 30×30 | `[.5,1]` | 90° |
| `cluster` | 38×44 | `[.5,1]` | 90° |
| `blossom`, `daisy` | 15×15 | `[.5,.5]` | — |
| `star` | 13×13 | `[.5,.5]` | — |
| `bell` | 11×14 | `[.5,.03]` | — |
| `grass` (tall) | 16×16 | `[.5,1]` | — |
| `grass2` (short) | 14×9 | `[.5,1]` | — |
| `vleaf` | 10×10 | `[.05,.95]` | 45° |

- Light comes from the upper left. Put shades 1–2 at the lower right and 5–6 at the upper left. Every leaf gets a lower-right crease of outline so it separates cleanly from the leaf behind.
- Anchors are fractions of W and H, and mark where the sprite pins to its twig (the orange mark in the sprite editor).
- A **leaf set** is three 18×18 leaves. `droop`, `sprig` and `cluster` are rebuilt from them (`composeFoliage`) for every set except Classic, so one leaf shape reaches every sprite on the plant. See `growth.md`.

## Pixel rules (don't break these)

- Never scale a sprite. Rotate only in 45° steps (right angles exactly, diagonals RotSprite-style: two Scale2x passes, then sampling) and mirror horizontally.
- Snap every screen position to whole pixels. Sag, wind and plot nudges move in whole-pixel steps.
- Outlines are a deep blue-green taken from the pixel they touch, never black. The outer outline leaves one-pixel slits between parts open.
- The look grade is applied pixel by pixel after drawing, so it never blurs.
- Draw order: layer (back → middle → front) first, then far to near inside each layer.

## Colour pipeline (in this order)

1. **Depth ramp**: `back`, `mid` or `front` (10 colours, padded to 16). Flowers use `pinkBack` (back layer) and `pink`. Back is darker and about 16° cooler than mid; front is about 20% lighter and warmer (`derive()`).
2. **Height level** from −3 to +3, from `hw*heightSeen + (1-hw)*rim`. Negative levels move toward the `cool` hue, lose lightness and gain a little saturation; positive levels move toward `warm` and gain lightness. A **gradient map** (`M.grad`, 2–12 stops) replaces this step. `capLv` stops level, layer and light stacking: front caps at +1 and back floors at −2 unless a gradient is set.
3. **Layer filter**: a colour, a blend mode (`hue`, `color`, `multiply`, `soft`, `screen`) and a strength per layer.
4. **Scene tint**, then **light**: the lit side goes warmer (toward the scene's light colour) and lighter, the shaded side cooler and darker. Lightness above 0.7 is soft-kneed.
5. **Cluster shade**: top, middle and underside bands, with the underside desaturated and darkened.
6. **Look**: a whole-image grade (saturation, contrast, gamma, shadow and highlight tint, lift, vignette, glow, cel bands), mixed by `lookAmt`.

Full formulas are in `rendering.md`.

## Determinism

Every random system has its **own seeded stream** (`rng(seed)`, mulberry32-style) built from `M.seed`: branches, sprite directions, inner clusters, roots, grass, the umbrella cap, skeleton clusters, bark texture hashes, vines. Keep it that way, so changing one setting leaves the rest of the plant exactly where it was. Bends and cuts are stored against branch and node numbers and are cleared when `bendSig()` (the settings that renumber branches) changes.

## Settings JSON

```
{ m: {...modifiers}, skel: [{x,y,p,c}], ramps: {back,mid,front,pinkBack,pink}, sprites: {name:{W,H,g}} }
```

- Hex colours must be `#rrggbb`. Ramps are 10 or 16 colours. Every value is type-checked and clamped by `adopt()`, and anything unknown is dropped.
- `skel` is the branch-editor skeleton: node 0 is the root `{x:0,y:0,p:-1}`, every other node's parent `p` comes before it, at most 200 nodes, `x` in −1.2…1.2, `y` in 0…2.2, `c:1` marks a leaf clump.
- `m.bends` is `[branch, node, dx, dy]` (dx and dy within ±3), `m.cuts` is a list of branch indices, and `m.bendSig` must match or both are thrown away.
- The full key list with ranges is in `settings.md`. Check it, or `adopt()`, before writing one.

## When porting to an engine

- Port in this order: sprite decode and ramps → `growPlant()` (pure, seeded, no DOM except `stageGeom()` for root width) → palette pipeline → `draw()` ordering and projection → optional extras (outlines, look, shadows).
- Keep sprites as index grids and recolour at runtime or bake per (sprite, ramp, level, layer, shade, light, rotation) like the `spr()` cache does.
- Projection is orthographic: yaw about Y, then a pitch tilt (`M.pitch`, default 0.52 rad). Height, layer and hue level are taken from **height as seen on screen**, not world Y, so the top of the picture stays light when you tilt.
- For a 3D engine, the 3D export (`model3d()`) is the reference: crossed upright quads for sprites, six-sided tubes for limbs, unlit materials, nearest filtering, alpha clip 0.5.
