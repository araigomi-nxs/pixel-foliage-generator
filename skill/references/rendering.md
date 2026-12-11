# Rendering reference (`draw()` and the palette pipeline)

## Stage geometry

- `stageGeom()`: `zp = √G`, scale `SC = (tree ? 112 : 158) * zp / G` px per world unit.
- `regrow()` sizes the offscreen canvas as a square that holds the plant's bounding sphere (centred at half the plant's height) from any angle: `max(240, 2*ceil(R*SC + 34))`.
- Projection (orthographic turntable): `x' = x*cos(yaw) - z*sin(yaw)`, `z' = x*sin(yaw) + z*cos(yaw)`; screen `X = CX + x'*SC`, `Y = CY - (y*cos(pitch) - z'*sin(pitch))*SC`; depth `d = z'*cos(pitch) + y*sin(pitch)`.
- The view (`blit`) zooms the offscreen picture by whole steps `KSTEPS = [.2,.25,.33,.5,.67,.75,1,2,3,4,5,6,8,10,12,16]` with smoothing off. Double-click fits whatever is drawn.

## Background (skipped for plot captures, `ONLY`)

An 8-band pixel sky from `sky[0]` to `sky[1]`, plus 46 fixed stars at night. A ground diamond of half-size `T = (tree ? .55 : .62)*G` with a 4 px dark edge. A dithered contact shadow ellipse, offset away from the sun by `(1-sunE)*.55*light`.

## Height as seen, layers and levels

1. Every card is projected. `ytop`/`ybot` are the highest and lowest sprite on screen.
2. **Top edge**: the screen is split into 8 px columns. Each column's top is eased so a lone spike does not dent its neighbours: `edge[b] = min over j within 4 columns of tops[j] + |j-b|*8*.45`.
3. `hs = seenH(y, x)`: global height `g = (ybot-y)/(ybot-ytop)`, mixed by `skin` toward the local height under the column's top edge. So the whole upper skin of the crown counts as high, not just the peaks.
4. **Layer**: `band(h)`: `h < backShare` → 0 (back), `h < 1 - frontShare` → 1 (middle), else 2 (front). Cards use `hs + dn`, where `dn = (normalisedDepth - .5)*.16` blurs the band edges. Core clusters drop one layer.
5. **Level**: `level = clamp(round((hw*hs + (1-hw)*out - .5)*7), -3, 3)` when `hue > 0`, then `capLv`.
6. **Bark** uses the same bands, but colour is interpolated across them (`lx` from 0 to 2) so a cane doesn't step where a divider crosses it. Bark colour also blends by world height when `barkLo`/`barkHi` are set.

## Palette (`finalPal(name, lvl, L, sh, li)`, memoised)

1. `shifted(name, lvl)`:
   - **Gradient map** (`grad.length > 1 && hue`): `gc = gradAt((lvl+3)/6)`. Every ramp colour moves by the hue, saturation and lightness difference between ramp slot 4 and gc, scaled by `min(1, hue)`.
   - **Otherwise**: `f = |lvl|/3 * hue`. Negative: hue toward `cool` by `f*.5`, saturation `+.06f`, lightness `-.1f`. Positive: hue toward `warm` by `f*.42`, saturation `-.05f`, lightness `+.09f` (max .95).
2. **Layer filter**: `blend(c, M.c<L>, M.m<L>, M.f<L>)`. Hue keeps saturation and lightness; color keeps lightness; multiply, screen and soft light (W3C formula) work per channel; the result is mixed by strength.
3. **Scene tint**: `blend(c, sc.tint, sc.mode, sc.amt)`.
4. **Light step** `li` (−3…2) as `lf = li/2 * light`: lit means hue toward the light colour by `.3lf` and lightness `+.09lf`; shaded means hue toward `cool`, saturation down slightly, lightness ×`(1 + .25lf)`.
5. **Soft knee**: lightness above .7 becomes `.7 + (l-.7)*.45`.
6. **Cluster shade** `sh` (0, 1, 2): `shade(c, sh/2*cShade)` means saturation ×`(1-.7f)` and lightness ×`(1-.2f)`.

## Light and shadows

- Light vector `Lv = norm([cos(sunA)*(1-sunE), sin(sunA)*(1-sunE), sunE + .15])` in view space.
- **Facing** (`litOf`): the card's position on the crown relative to its centre (radius `max(20, top*SC*.6)`), dotted with Lv, ×2.4 and rounded to −2…2.
- **Cast shadows** (when `shadows` and `light > 0`): project the cards onto the plane facing the light, bucket them in a hash grid (cell `13/SC`), and for each card sum the weights of the cards nearer the light within that radius (cluster 2, sprig 1.2, leaf .6, droop .5, blossom .4). A sum above 1.2 drops one step, above 3.5 two steps. The final `li = clamp(facing - shd, -3, 2)`.
- **Ground shadows**: each card stamps an ellipse (cluster 7 px, sprig 5, other 3) where its light ray meets y = 0 (ray y component at least .25). Only ground-top pixels are recoloured, solid when `light > .45`, dithered below. Grass inside that mask is drawn at light −2.

## Draw order and items

`items` is sorted by `d = L*100 + depth (+ small biases)`:

- Grass: far quarter in layer 0, the rest in layer 1, never hidden by layer toggles. Light −2 in shadow, +1 near the viewer. Level from depth. Sway is `sin(t*1.8+ph)*swayAmp*.35`.
- Roots: layer 0, sorted by depth so near roots cross the stump.
- Bark segments: `pixLine` (Bresenham, square brush of width w, dark body plus a lit strip on the left third), then the texture pass, plus rings on every second trunk segment when `rings` is on.
- Cards: skipped if their layer is hidden. The sprite is chosen (`leaf` → `LEAVES[v]`, `blossom` → the flower kind), rotated by `orientK` (45° steps from `NAT` toward the twig's on-screen direction, mirrored if flipped), and drawn at `round(q - size*anchor) + sway`. Hanging leaves draw a 1 px stalk in ramp slot 9 first.
- **Wind**: `swayAt(p) = round(sin(t*1.6 + 2.2x + 1.7z) * swayAmp * clamp(y/top, 0, 1))`. The foot never moves.

## Sprite variants (`spr()` cache)

- Key: name, ramp, level, flip, layer, shade, rotation, outline mode, light, bands.
- With `outline !== 'all'`, slot 0 pixels are skipped (the outer outline replaces them).
- **Clusters and sprigs with `cShade`**: `spriteRows` splits rows into top, middle and underside by `cShare` (underside = bottom `cShare*.5`, middle = up to `cShare`).
- **Cluster top colour** (`cLift > 0`): the seen heights of the top, middle and bottom thirds (stretched by `cLift`) each pick their own layer and level, drawn with `spriteBands`. If all three agree, the plain path is used.

## Rotation (`rotGrid`)

Flip first (mirroring the anchor). k = 0 returns the grid as is. For odd k (diagonals), upscale ×4 with two Scale2x (`up2`) passes, then nearest-sample the rotated grid into a square of side `2*ceil(hypot(W,H)/2) + 2`. Even k samples directly. The anchor is rotated with it.

## Outlines

- `outer`: the plant draws to its own canvas `pl`. Each empty pixel touching a filled one gets a colour mixed from that neighbour and teal `[22,62,60]`: lighter above a part (m .62), mid beside it (.5), darker below it (.4). Pixels with filled neighbours on both opposite sides (a slit) stay empty.
- `all`: each sprite keeps its own slot-0 outline. `none`: neither.
- Scissors preview: the branch that would be cut and its descendants are redrawn into a mask, then given a 2 px white outline (Manhattan distance ≤ 2).

## Bark textures (`barkTexel(tex, a, i, w, seed)`)

The second pass runs one row across the limb per step (a = along, i = across). Return −1 for a dark crack (`mix(dark, #120e1c, .5)`), 1 for a lit fleck, 2–4 for moss greens `#4a7030 #7aa448 #a8cc64`, 0 for none. Limbs thinner than 3 px are skipped. The seed is `branchIndex % 7`.

- ridged: a furrow every third column, staggered by section, with gaps.
- plates: brick cracks every 5 rows and 4 columns, offset each row, with a lit fleck under each crack.
- knotty: sparse elliptical knots (dark core, lit ring) on a 9×5 grid, plus broken furrows.
- mossy: blotches in three greens over broken furrows.
- birch: short dark dashes in bands.

## Look (`applyLook`, per pixel, after outlines)

Order: glow (spill from the brightest 4-neighbour above .62) → saturation around luma (.3, .55, .15) → contrast around .5 → gamma → cel quantise (60% toward `round(l*cel)/cel`) → shadow tint `k = amt*(1-l)²` → highlight tint `k = amt*l²` → lift `k = amt*(1-l)` → vignette `k = amt*min(1, r²*1.6)^1.5`. The result is mixed with the original by `lookAmt`. Skipped in debug and for plot captures, but applied to the whole forest plot.

## Side panels

- **Colour by height grid** (`drawHgrid`): Leaf 1 drawn in 3 layers × 7 levels with `finalPal`.
- **Gravity chart** (`drawGrav`): sag in stage pixels, `round(sagOf(out, h)*SC*G)`, against height, for inner (out = 0, blue) and rim (out = 1, orange), drawn as whole-pixel steps.
- **Cluster shading preview** (`drawCPrev`): a cluster at the top (front, +2), middle (mid, 0) and underneath (back, −2).
