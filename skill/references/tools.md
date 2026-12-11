# Tools reference: editors, plot, vines, export, storage

## Page layout

- **Stage** (left): the live plant, with a floating **Branch editor** panel (top left, can be minimised), a **Full view** button (Esc leaves it), view tools (Scissors, Spin, Wind sway, Colour-code layers, Show the sun), **layer chips** (Back, Middle, Front, Branches toggles), a **Restore N trims** button, and **Download** buttons (only when the runtime offers downloads).
- **Settings** (right): "Start from" species buttons and a dice for a new seed, the Age slider with stage ticks, then three tabs. Each tab has plain controls and a "More … settings" fold.
  - **Shape**: Form and Branching presets, Bark swatches, a Base/Top bark blend with Reset, Texture buttons (each shows a stub of trunk), sliders size, trunk, width, taper, reach, branchy, grav, roots. More: spread, sag, up, wild (Branches); stems, flare, rootLen (Trunk and roots).
  - **Leaves**: Leaf shapes (with previews), Leaf colours, the Flowers toggle with flower shapes (and Mixed), flower colours and Bloom; sliders density, hue, cShade (with a top/middle/underneath preview); the hue strip. More: core, skin, cLift.
  - **Scene**: Scene buttons, the "Leaves and clusters cast shadows" checkbox, Look buttons, Outlines (Outer edge, Every leaf, None); sliders light, swayAmp, grass, lookAmt. More: grassR, grassShort, grassClump (Grass); fBack, fMid, fFront, each with a colour and blend mode (Layer filters).
- Below: the **Sprite editor**, **Colour by height** grid, **Gravity distribution** chart with "Copy or load settings", **Forest plot**, **Vine crawler**, and a 12-part **How it works** section.

## Stage controls

Drag to turn and tilt (pitch 0…π/2; dragging stops spin). Scroll or pinch to zoom about the pointer. Right-drag, middle-drag or Shift-drag to pan. Double-click (or `0`) to fit. Arrow keys turn and tilt, `+`/`−` zoom. Drag the sun handle to set `sunA` (angle about the stage centre) and `sunE = clamp((1 - dist/R)/.7, 0, 1)`. The moon replaces the sun at night.

## Branch editor (`#skel`, front view, x −1.2…1.2, y −.15…2.25)

- **Tools**: Move dots / bend branches, Draw a limb, Leaf clump on a dot, Delete a dot (and its subtree; the root stays), Undo (up to 100 snapshots of skeleton, bends and cuts), Face front (yaw 0, pitch .52, spin off).
- **Move**: drag a dot to move it. Drag any grown branch (nearest node within 10 px) to add or adjust a bend `[bi, ni, dx, dy]`, clamped ±3. A bend dragged back to zero is removed. Double-click a line to insert a dot (it goes just before its child so parents still come first).
- **Draw**: drag out from a dot to add a child, or select a dot and click empty space to extend it.
- **Shape buttons**: Trace this plant's limbs, Broad (oak), Upright (column), Leaning, Free growth (root only), Straighten bends (clears `M.bends`).
- The editor draws the grown plant's segments, marks where hue levels change (dashed lines) and the two layer splits, and shows a handle on the branch under the pointer plus a square on every bent node.

## Colour bar (`#strip`, beside the branch editor)

- It shows the gradient map from the lowest leaves (bottom) to the highest (top). Until it is touched, it shows the plant's two auto end colours (`shifted('mid', ±3)[4]`).
- Click the bar to add a stop (a colour picker opens). Click a stop to recolour it, drag it to move it, double-click it to remove it (at least 2 stay). **Reset** clears `M.grad`.
- Two white **dividers** set `backShare` (lower) and `frontShare` (upper), within .1….6 and keeping at least .08 for the middle layer. Arrow Up/Down nudge by .02.

## Scissors

Toggle with the scissors button (Esc stops). Hovering picks the nearest segment or card (`scisPick`, within `max(3, 6/K)` px, ties go to the nearer item) and outlines that branch and its descendants in white. A click pushes undo, stamps `bendSig`, and adds the branch to `M.cuts`. On a tree, the trunk (a branch with no parent) can't be cut.

## Sprite editor

- Sprites: Leaf 1–3, Sprig, Cluster, Blossom, Daisy, Bell, Star flower, Tall grass, Short grass (`NAMES`). `droop` and `vleaf` exist but aren't listed.
- Tools: Pencil (B), Eraser (E), Fill (G), Pick (I); Mirror left to right (live symmetry), Flip, Undo/Redo (Ctrl+Z / Ctrl+Y or Ctrl+Shift+Z, 100 steps), Clear, Restore the original. Keys 0–9 pick a slot.
- 16 slot buttons for the current **Ramp** view (Middle, Back or Front for leaves; Pink or PinkBack for flowers).
- **Wheel** (hue ring plus saturation×value square; arrow keys, Page Up/Down for hue; hex field). In *Brush colour* mode it picks a colour to paint with. When painted, that colour becomes an exact slot match, or the first brush slot a–f that no sprite uses (its back and front versions are derived), or the nearest slot if all six are used. In *Slot colour* mode it recolours the selected slot everywhere, and with "Back and front follow the middle ramp" checked it re-derives back and front.
- Previews show the sprite as back/low, middle and front/high (flowers: back, low, middle, high), with the anchor marked in orange.
- **Reset all sprites and colours** restores every sprite, ramp, leaf set and leaf colour. It can be undone for 15 seconds.

## Forest plot (`#plot`, 960×600)

- **Add this plant**: `capturePlant()` draws the plant alone (no sky, ground or look, spin and sway off, pitch .52) at the current yaw, crops it to its pixels, and records the stem foot as the anchor.
- **Add 5 variations**: 5 random seeds and yaws, each randomly flipped.
- Plants sit on a ground diamond (half-width `.46*PW`, `GHH = GHW*sin(.52)`), each with a dithered shadow, drawn by ascending y (far to near). Drag to move (clamped to the diamond). Pixel-accurate hit testing. Keys: Delete removes, arrows nudge (Shift ×8), F flips. **Flip selected**, **Remove selected**, **Clear plot** (needs a second click within 4 s). Scene sky and ground plus the Look apply to the whole plot. **Download plot PNG** saves at 2×.

## Vine crawler (`#vine`, 560×380, orthographic, `VSC = 64`, ground half-size `VT = 2.6`)

- **Shapes** `{t, x, z, w, h, d, r, m}`, at most 24: `box`, `wall`, `pillar` (capped cylinder), `boulder` (ellipsoid), `arch` (box minus cylinder and slot), `step` (3 stacked boxes). All are signed distance fields; the ground is `y`. Materials: stone `#9e98b0`, brick `#b8664c`, wood `#94683e`, moss `#7e9070`, plaster `#ddd4c2`, slate `#6a7a8e`, each flat-shaded in 5 tones (darker tones cooler, toward hue 230). Scene presets: Ruins, Garden wall, Tower.
- The scene is ray-marched into colour, depth, hit-point and shape-id buffers, only when the view or a shape changes. A coarse pass (step 3) runs while dragging.
- **Move shapes** mode: click to select, drag to move on the ground, drag the red (x) or blue (z) arrow to move along one axis, drag the ground ring to turn (Shift snaps to 15°). Delete removes. Width, height, depth and material sliders. Dragging sideways on empty space turns the view.
- **Plant vines** mode: a click on a surface adds a seed (at most 40), offset `VOFF = .012` along the normal.
- **Growth** (`V.p`, defaults `climb .6, branch .5, leafy .6, droop .3, len 1, speed 1`): each tip steps `VSTEP = .028` along the surface. Its direction is projected onto the tangent plane, given a side wander of ±.45, pulled upward by `climb*.9`, and, on the ground, pulled toward the nearest wall. A tip more than .09 from the surface falls back toward it. Leaves bud every `max(4, round(11 - 6*leafy))` steps (chance `.55 + .4*leafy`), alternating sides. Branches spawn at `.018*branch` (×.6 past order 0, max order 3). Hanging tendrils spawn at `.006*droop` above y .25 and fall for `12 + 30*droop` steps. The total is capped at 9000 steps, and the random stream is `rng(seed*131 + seeds*7 + 1)`.
- **Drawing**: stems in ramp slot 9 (main) or 3 (branches), 2 px once old. Leaves are the plant's three leaf sprites halved (each 2×2 block keeps its most common non-outline colour), shown as a 1 px bud for 24 steps, then rotated in 45° steps toward their growth direction. Layer comes from height/top versus the shares, level from height, light from the surface normal. Everything is depth-tested, then the Look is applied.
- Controls: Pause/Play, Regrow from the start, Grow fully, Plant 4 at random, Clear vines, Download PNG.

## Downloads (Claude artifact runtime only)

`DL = await window.claude.use('downloads')`. The buttons stay hidden unless it resolves. `DL.save({filename, data})` can fail with `declined`, `rate_limited` or `host_unavailable`, each shown as a message. Filenames use `stamp() = <kind>-<stage>-seed<seed>`.

- **PNG**: the offscreen picture at 1×. **PNG 4×**: nearest-neighbour ×4.
- **Turnaround**: 8 frames 45° apart in one row, at 2×.
- **3D model** (`model3d()`) is an uncompressed zip (`zip()` with CRC-32) holding:
  - `atlas.png`: 48 px cells, columns `leaf, leaf2, leaf3, sprig, cluster, blossom, grass, grass2`, rows back, middle and front layer colours at level 0.
  - Each card becomes two crossed upright quads (rotated by `atan2(dir.z, dir.x)`), sized at 1 px = `1/SC` world units, pinned at the sprite's anchor, with UVs into the atlas cell for its layer. Grass uses the middle row.
  - Branches and roots become six-sided tubes, radius `w*px/2` tapering by .5 px (roots .7), in three bark materials by layer.
  - `plant.glb` (glTF 2.0, one buffer with foliage, bark and the PNG; `KHR_materials_unlit`; foliage uses alpha MASK .5, double-sided, nearest filtering and clamp-to-edge), `plant.obj` and `plant.mtl` (same geometry; `map_Kd`/`map_d atlas.png`), and `README.txt`.
- In a plain browser these buttons are hidden. A fallback would need `<a download>` with `URL.createObjectURL(blob)`.

## Storage and boot

- `localStorage` keys: `layered-pixel-plants-v2` (the settings JSON), `…-tab` (open tab), `…-pip` (branch editor minimised), `…-plot` (forest plot: PNG data URLs plus anchor, position, flip and name for each plant), `…-vine` (`{shapes, seeds, p, yaw}`, validated on load).
- `save()` runs on every change and marks the plot and vines dirty.
- Boot: `start(data)` adopts the hot-reload snapshot if one is given, otherwise the saved settings. It registers `window.claude.hot.snapshot(() => exportObj())`. The page calls `window.claude.hot.ready(start)` when the runtime has it, and `start({})` otherwise.
- **Copy or load settings**: Copy writes the JSON to the clipboard (or selects it). Load runs `adopt()` and rejects anything that isn't from this page. Reset all restores the defaults, the root-only skeleton, and the stock sprites and ramps.
- Reduced motion turns spin and sway off by default.
