---
name: pixel-foliage-system
description: Design, extend or port Nexus's Pixel Art Foliage Generator — layered pixel-art shrubs and trees built from a branch graph and ramp-indexed leaf sprites. Use when making foliage sprites, settings JSON, or porting the system to a game engine.
---

# Pixel Art Foliage System

The reference implementation is `index.html` in this repo, a single file with all logic inside one `<script>`. When the user asks for changes to the tool itself, edit that file. When they ask for new assets or a port, follow the rules below so the output matches the tool.

## Sprite format

- A sprite is `{ W, H, g }`. `g` is a string of `W*H` characters, row by row from the top-left.
- `.` is transparent. `0`–`f` (hex) index a **16-slot ramp**, never a fixed colour:
  - 0 outline, 1–6 blade shades from dark to light, 7 midrib, 8 side vein, 9 stem, a–f free brush colours.
- Fixed sizes: leaves (`leaf`, `leaf2`, `leaf3`) 18×18; `droop` 16×20; `sprig` 30×30; `cluster` 38×44; `blossom`, `daisy`, `star` 15×15 / 13×13; `bell` 11×14; `grass` 16×16; `grass2` 14×9; `vleaf` 10×10. A loaded sprite must match its size exactly or it is rejected.
- Light comes from the upper left. Put shade 1–2 at the lower right and 5–6 at the upper left. Every leaf gets a lower-right crease of outline so it separates cleanly from the leaf behind.
- Anchors (fraction of W, H) say where a sprite attaches: leaves `[.2,.85]`, sprig/cluster/grass `[.5,1]`, flowers `[.5,.5]`, bell `[.5,.03]`.

## Colour pipeline (in this order)

1. **Depth ramp**: `back`, `mid` or `front` (10 colours, padded to 16). Back is darker and about 16° cooler. Front is about 20% lighter and warmer.
2. **Height level** from −3 to +3, where `score = hw*height + (1-hw)*rimDistance`. Negative levels move toward the cool hue, lose lightness and gain a little saturation. Positive levels move toward the warm hue and gain lightness. An optional gradient map replaces this step.
3. **Layer filter**: a colour + blend mode (hue, color, multiply, soft light, screen) + strength.
4. **Scene tint**, then **light**: the lit side goes warmer and lighter, the shadow side cooler and darker. Lightness above 0.7 is soft-kneed.
5. **Cluster shade**: top, middle and underside bands, with the underside desaturated and darkened.
6. **Look**: a whole-image grade (sat, con, gamma, shadow/highlight tint, lift, vignette, glow, cel bands).

## Growth rules

- A plant is a list of branches, each a chain of `{p:[x,y,z], w}` nodes.
- Every step, each live tip adds one internode: `dir += wander*wild + up - droop`, then normalises.
- Side shoots: golden-angle phyllotaxis (137.5°), a lean of 38–62° × spread, child width ≈ 0.7 × parent, and the parent thins after every second shoot.
- A tip dies when it leaves the crown outline (ellipsoid / cone / umbrella / column) or runs out of life.
- Foliage goes on the last 2–3 nodes of each twig: a cluster or sprig at the tip, leaves round it, inner clusters in the heart of the crown.
- Every random system has **its own seeded stream** (`mulberry32`-style). Keep it that way so one change doesn't reshuffle the rest of the plant.

## Pixel rules (don't break these)

- Never scale a sprite. Only rotate in 45° steps and mirror horizontally.
- Snap screen positions to whole pixels. Sag and wind move in whole-pixel steps.
- Draw order: layer (back → mid → front), then far to near within a layer.

## Settings JSON

`{ m: {...modifiers}, skel: [{x,y,p,c}], ramps: {back,mid,front,pinkBack,pink}, sprites: {name:{W,H,g}} }`. Hex colours must be `#rrggbb`, and values are clamped on load. Check the `adopt()` function in `index.html` for the allowed keys and ranges before writing one.
