# Settings reference

Everything here comes from `DEF`, `GROUPS`, `adopt()` and the preset tables in `index.html`. If you change any of them, update this file too.

## Slider modifiers (`m.<key>`, clamped to min…max on load)

| Key | UI label | Min | Max | Step | Default | Notes |
|---|---|---|---|---|---|---|
| `growth` | Age | 1 | 5 | 1 | 2 | Sapling, Young, Established, Mature, Ancient. Growth factor `GROW = [.6,1,1.6,2.3,3]` |
| `grav` | Droop / Gravity strength | 0 | 2 | .05 | 1 | |
| `sag` | Sag | 0 | 2 | .05 | 1 | |
| `stems` | Stems from the ground | 2 | 8 | 1 | 5 | Shrubs only |
| `width` | Trunk girth | 1 | 40 | 1 | 3 | px at base; older plants add to it |
| `taper` | Trunk taper | 0 | 1 | .05 | 1 | 0 = even column (bamboo), 1 = to a point |
| `roots` | Roots | 0 | 9 | 1 | 4 | |
| `rootLen` | Root reach | .3 | 2 | .05 | 1 | |
| `flare` | Stump flare | 0 | 1 | .05 | .5 | |
| `trunk` | Trunk length | .5 | 2 | .05 | 1 | |
| `reach` | Branch length | .5 | 1.8 | .05 | 1 | |
| `branchy` | Branching / Side shoots | 0 | 2 | .05 | 1 | |
| `spread` | Spread | .5 | 1.5 | .05 | 1 | |
| `up` | Reach for light | 0 | .2 | .01 | .07 | |
| `wild` | Wildness | 0 | 2 | .05 | 1 | |
| `size` | Size / Crown size | .7 | 1.3 | .05 | 1 | |
| `hue` | Colour shift by height | 0 | 1.5 | .05 | 1 | 0 turns levels off |
| `hw` | Height vs rim | 0 | 1 | .01 | .7 | weight of height over rim in the level score |
| `density` | Leaves / Leaf density | .3 | 2 | .05 | 1 | |
| `core` | Inner clusters | 0 | 14 | 1 | 6 | × growth factor |
| `backShare` | Back layer share | .1 | .6 | .01 | .34 | divider on the colour bar |
| `frontShare` | Front layer share | .1 | .6 | .01 | .32 | divider on the colour bar; the two always leave ≥ .08 for middle |
| `cShade` | Cluster shading | 0 | 1 | .01 | .45 | underside shade strength |
| `cShare` | Underside depth | .15 | .7 | .01 | .4 | fraction of a cluster that is underside |
| `skin` | Light the whole top | 0 | 1 | .01 | .7 | 0 = only peaks count as high |
| `cLift` | Cluster top colour | 0 | 3 | .05 | 1.5 | splits tall clusters/sprigs into 3 bands with own layer and level; 0 = off |
| `swayAmp` | Wind / Wind strength | 0 | 4 | .1 | 1.4 | px |
| `bloom` | Bloom | .1 | 1 | .01 | .6 | share of twig tips with a flower |
| `grass` | Grass | 0 | 1 | .01 | .45 | 0 = none |
| `grassR` | Grass spread | .3 | 1.6 | .05 | 1 | |
| `grassShort` | Short tufts | 0 | 1 | .01 | .5 | share of `grass2` |
| `grassClump` | Clumping | 0 | 1 | .01 | .5 | |
| `light` | Light strength | 0 | 1 | .01 | .55 | set by the scene when one is picked |
| `lookAmt` | Look strength | 0 | 1 | .01 | 1 | |
| `fBack`, `fMid`, `fFront` | Layer filter strength | 0 | 1 | .01 | .35, 0, .2 | |

## Other keys

| Key | Type / allowed values | Default |
|---|---|---|
| `kind` | `shrub` \| `tree` | `shrub` |
| `form` | `auto` (ellipsoid) \| `cone` \| `umbrella` \| `column` | `auto` |
| `species` | last species preset clicked, or `''` | `''` |
| `seed` | integer | 7 |
| `yaw` | degrees (number) | 40 |
| `pitch` | radians, clamped .1…1.25 on load (the view allows 0…π/2) | .52 |
| `barkCol` | `brown` \| `moss` \| `pine` \| `green` \| `grey` | `brown` |
| `barkLo`, `barkHi` | `#rrggbb` or `''` (base and top bark blend; `''` = the plain bark) | `''` |
| `barkTex` | `smooth` \| `ridged` \| `plates` \| `knotty` \| `mossy` \| `birch` | `smooth` |
| `rings` | boolean: bamboo-style rings on every second trunk segment | false |
| `leafSet` | `classic` \| `willow` \| `round` \| `small` \| `needle` \| `''` | `classic` |
| `leafCol` | `spring` \| `forest` \| `lime` \| `autumn` \| `golden` \| `cherry` \| `plum` \| `frost` \| `''` | `spring` |
| `flowers` | boolean | false |
| `flowerKind` | `blossom` \| `daisy` \| `bell` \| `star` \| `mixed` | `blossom` |
| `flowerCol` | `pink` \| `white` \| `yellow` \| `lilac` \| `red` \| `orange` \| `blue` | `pink` |
| `cool`, `warm` | `#rrggbb` targets for negative/positive height levels | `#3a8aa8`, `#f2d060` |
| `grad` | `[{t:0..1, c:'#rrggbb'}]`, 2–12 stops, sorted; one stop is dropped | `[]` |
| `cBack`, `cMid`, `cFront` | layer filter colours | `#3a5ad0`, `#6aa048`, `#ffc860` |
| `mBack`, `mMid`, `mFront` | `hue` \| `color` \| `multiply` \| `soft` \| `screen` | `hue`, `hue`, `soft` |
| `outline` | `outer` \| `all` \| `none` | `outer` |
| `scene` | `studio` \| `day` \| `golden` \| `dusk` \| `night` \| `overcast` | `studio` |
| `look` | `none` \| `anime` \| `dreamy` \| `moody` \| `vintage` \| `vivid` \| `pastel` \| `neon` \| `frost` \| `ember` \| `mono` | `none` |
| `sunA` | sun angle round the view (radians) | 2.3 |
| `sunE` | 0…1, how far the sun is in front (1 = straight at the viewer) | .35 |
| `sunOn` | show the draggable sun handle | true |
| `shadows` | leaves and clusters cast shadows | true |
| `spin`, `sway` | turntable spin, wind; both default off under reduced motion | true |
| `debug` | colour-code layers (blue/violet/orange ramps `DBG`) | false |
| `back`, `mid`, `front`, `branchesOn` | layer visibility | true |
| `bends` | `[[branch, node, dx, dy]]`, ≤200, dx/dy clamped ±3 (world units) | `[]` |
| `cuts` | `[branchIndex]`, ≤400 integers | `[]` |
| `bendSig` | JSON of `[seed, kind, growth, stems, form, trunk, reach, branchy, spread, up, wild, size, grav, sag, width, SKEL]` at the time of the last bend/cut | `''` |

## Quick presets (`GROUPS[].presets`)

- **Form** (Shape tab): Upright `{grav:.4, sag:.55}`, Natural `{grav:1, sag:1}`, Weeping `{grav:1.8, sag:1.8}`.
- **Branching**: Sparse `{branchy:.6, density:.7, reach:1.15}`, Balanced `{1,1,1}`, Bushy `{branchy:1.6, density:1.2, reach:.85}`.

## Species (`SPECIES`)

Clicking one resets every `SHAPEKEYS` value to its default, applies these, clears bends, cuts and the skeleton, then applies the leaf set and leaf colour.

| Species | Settings | Leaf set | Leaf colour |
|---|---|---|---|
| Oak | tree, growth 3, barkTex ridged | classic | spring |
| Bush | shrub, growth 2 | classic | forest |
| Fantasy | tree, growth 4, form umbrella, barkCol moss, barkLo `#4e3e34`, barkHi `#6e9a3e`, width 40, taper .35, flare 1, roots 8, rootLen 1.1, trunk 1.4, reach 1.3, spread 1.35, branchy 1.3, grav .6, sag .5, density 1.5, core 12, size 1.15, wild 1.2, cShade .6 | round | lime |
| Pine | tree, growth 4, form cone, barkCol pine, width 3, flare .4, roots 5, rootLen .8, trunk 1.4, reach .9, spread 1.5, branchy 1.4, core 2, grav .9, sag 1.1, up .03, wild .3, density 1.3 | needle | forest |
| Bamboo | shrub, growth 3, form column, barkCol green, rings, stems 8, width 2, taper 0, flare 0, roots 0, trunk 2, reach .6, spread .35, branchy .5, grav .4, sag .6, wild .25, up .12, density .8, hue .6, skin .35, backShare .35, frontShare .2 | willow | spring |
| Willow | tree, growth 3, grav 2, sag 2, reach 1.2, spread 1.25, trunk .9, width 4, taper .85, barkTex knotty | willow | spring |

`SHAPEKEYS`: form, barkCol, barkLo, barkHi, barkTex, rings, growth, stems, width, taper, flare, roots, rootLen, trunk, reach, spread, branchy, grav, sag, up, wild, density, core, size, cShade, hue, skin, backShare, frontShare.

## Leaf colours (`LEAFCOLS`)

Each is `rampFrom(dark, light, stem)`: slot 0 is a deep blue-green outline, slots 1–6 run dark to 82% of the way to light, then midrib = light, side vein = 70%, stem. Back and front are derived from the middle ramp (`derive(c, -1)` / `derive(c, 1)`), except Spring, which uses the stock `PAL0` ramps. Brush slots a–f keep their colours.

| Key | Dark | Light | Stem |
|---|---|---|---|
| spring | `PAL0.mid` | | |
| forest | `#0a1f18` | `#7fb070` | `#4a3a2a` |
| lime | `#14300c` | `#d8e878` | `#5a4a2a` |
| autumn | `#3a1208` | `#f0b040` | `#5a3020` |
| golden | `#3a2a08` | `#f8e080` | `#6a4a28` |
| cherry | `#3a1020` | `#f8b8c8` | `#5a3038` |
| plum | `#200c28` | `#b87ab0` | `#3a2430` |
| frost | `#0c1e28` | `#b8d8d0` | `#40484c` |

## Flower colours (`FLOWERCOLS`)

`flowerRamp(dark, light, centre)`: slot 0 a darkened outline, 1–6 dark to light petal, 7 centre, 8 light, 9 near-dark. `pinkBack` is derived darker/cooler (except Pink, which uses `PAL0.pinkBack`).

pink `PAL0.pink` · white `#5a5878→#ffffff`, centre `#f2c848` · yellow `#7a4a12→#fff27a`, `#c0661e` · lilac `#38286a→#ecd2ff`, `#f2c848` · red `#4a0c1c→#ff8a78`, `#f2c848` · orange `#5a2410→#ffc270`, `#7a3a10` · blue `#14246a→#b0d4ff`, `#f2e070`.

## Bark (`BARKS`)

Each bark is three depth layers × `[dark body, lit strip]`:

| Key | Back | Middle | Front |
|---|---|---|---|
| brown | `#2a2036 #3a2c40` | `#4a3440 #6a4a48` | `#6e4a3a #9a6a48` |
| moss | `#1e2a26 #2c3c30` | `#34482e #4e6a3a` | `#587a3a #86a64a` |
| pine | `#2a1c24 #3c2628` | `#5a2e26 #7a4030` | `#8a4a30 #b86a3e` |
| green | `#1e3a24 #2e5230` | `#3e7034 #5a9a3e` | `#7ab048 #b0d468` |
| grey | `#2a2a36 #3c3c48` | `#56566a #7a7a8a` | `#9a9aa8 #c8c8d2` |

With `barkLo`/`barkHi`, the colour at height h is `mix(lo, hi, smoothstep(h))`, worked into three depths by `barkShade()`: back = 50%/36% toward `#1c1830`, middle = 24% toward it and 6% toward `#ffe8b0`, front = the colour and 28% toward `#ffe8b0`.

## Scenes (`SCENES`)

| Key | Sky (top→bottom) | Light | Sun `[A, E]` | Light colour | Tint, mode, amount |
|---|---|---|---|---|---|
| studio | none | .55 | 2.3, .35 | `#fff0c0` | none |
| day | `#7cc0ec → #d8f0fa` | .7 | 2.1, .3 | `#fff4c8` | none |
| golden | `#e8885a → #fcd99a` | .95 | 2.9, .15 | `#ffb850` | `#ffb060` soft .4 |
| dusk | `#2c2c64 → #c07890` | .5 | .25, .1 | `#f0a0b0` | `#7a64c8` multiply .35 |
| night | `#080c26 → #24305c`, stars, moon | .45 | 2.4, .45 | `#b8ccff` | `#5468b0` multiply .55 |
| overcast | `#a8adb6 → #dcdfe4` | .12 | 1.6, .6 | `#f0f0f0` | `#9aa2aa` color .3 |

Each scene also has a ground triple `[edge, top, shadow]`. Picking a scene sets `light`, `sunA` and `sunE`.

## Looks (`LOOKS`)

Fields: `sat`, `con`, `gam` (above 1 = darker mid-tones), `sh`/`hi` `[colour, amount]` pushed into shadows/highlights, `lift` `[colour, amount]`, `vig` `[colour, amount]`, `glow` (bright pixels spill 1 px), `cel` (tone bands).

anime `{sat 1.32, con 1.14, gam .95, sh #3048b8 .28, hi #fff2d0 .18, cel 7}` · dreamy `{sat .82, con .82, gam .88, lift #e8c8f0 .22, hi #fff0fa .3, sh #8a70c8 .2, glow .35, vig #f4e4f8 .25}` · moody `{sat .72, con 1.22, gam 1.18, sh #0e3040 .42, hi #e8a868 .16, vig #10202c .5}` · vintage `{sat .62, con .9, gam 1.02, lift #4a3628 .14, hi #f4d8a0 .3, sh #5a3a30 .2, vig #3a2a20 .35}` · vivid `{sat 1.5, con 1.1, gam .97}` · pastel `{sat .58, con .78, gam .85, lift #f4eef8 .3, hi #ffffff .12}` · neon `{sat 1.35, con 1.18, gam 1.08, sh #5a1890 .55, hi #58f0e8 .5, glow .45, vig #1a0c38 .45}` · frost `{sat .55, con 1.05, gam .96, sh #2a5a8a .35, hi #e8f8ff .35, lift #a8c8e0 .1}` · ember `{sat 1.15, con 1.12, gam 1.05, sh #5a1028 .42, hi #ffb050 .5, glow .25, vig #3a0c18 .35}` · mono (Ink wash) `{sat 0, con 1.08, gam 1, sh #1c3438 .3, hi #f0ece0 .2}`.

## Adding a modifier

1. Add a row `[key, label, min, max, step, default, format]` to a `GROUPS` entry. That alone adds it to `DEF`, `ROWS` and clamping in `adopt()`.
2. Put the key in a tab's `rows` (shown up front) or `more` (under "More … settings") in `TABS`. Add a `BASIC` entry if it should show plain end labels.
3. If it only changes colour, add it to `RECOL`. If it should not regrow the plant, add it to `NOGROW`. If it renumbers branches, add it to `bendSig()`. If a species should reset it, add it to `SHAPEKEYS`.
4. Non-slider keys need a `DEF` entry and an explicit check in `adopt()`.
