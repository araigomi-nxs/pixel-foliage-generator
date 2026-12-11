# Growth reference (`growPlant()`)

`growPlant()` is pure apart from reading `M`, `SKEL` and `stageGeom()`. It returns:

```
{ segs, roots, grass, cards, top, branches, K, tree, par, bpts, bord, limbs }
```

- `segs`: bark segments `{a, b, w, o (order), bi (branch index), j (node index)}`
- `roots`: segments `{a, b, w, o:-1}`
- `grass`: tufts `{p, sp:'grass'|'grass2', flip, ph}`
- `cards`: foliage sprites `{p, anc, gid, dir, sp, flip, ph, v (leaf variant 0–2), score, out, lf, core?, cap?, fk?, pet?, bi}`
- `par`: parent branch index per branch (−1 for roots of the graph); `bpts`/`bord`: node positions and orders per branch (used by the branch editor); `limbs`: trunk and main limbs (used by "Trace this plant")

Units: world units, roughly 1 ≈ the height of a young shrub. `G = GROW[growth-1]`, `S = size * G`.

## Seeded streams

| Stream | Seed | Drives |
|---|---|---|
| `r` | `seed*9973 + (tree ? 7 : 1)` | branches, shoots, leaves |
| `r2` | `seed*31 + 5` | inner clusters, flips, phases, leaf variants, sag |
| `rD` | `seed*53 + 11` | inner-twig sprite directions |
| `rR` | `seed*71 + 3` | roots |
| `rM` | `seed*71 + 3` | umbrella cap clusters |
| `rg` | `seed*91 + 7` | grass |
| `r3` | `500 + i*7919` per skeleton node | skeleton leaf clumps |

## Branches

- Each branch is `{nodes:[{p:[x,y,z], w}], dir, w, order, alive, phi, kids, parent, at, life?, skel?}`.
- **Start**: a tree sprouts one trunk `[0,1,0]` of width `W0+1`. A shrub sprouts `stems` ground stems turned by the golden angle (2.39996 rad), leaning `min(75°, rand(30..48)*(.6+.4*wild)*spread)`.
- `W0 = max(1, width + round((G-1) * (tree ? 3.5 : 1.2)))`, so older plants are girthier.
- Internode length `LEN[order]` (tree `[.1,.1,.08,.065,.055]`, shrub `[.1,.085,.07,.06,.055]`) × (order 0 ? `trunk` : `reach`) × `size`.
- Life `LIFE[order]` (tree `[14,5,3,2,2]`, shrub `[6,4,3,2,2]`) × (order 0 ? √trunk : reach) × `G^max(0, 1-order*.2)`.
- Sprout chance `SPROUT[order]` (tree `[.75,.45,.3,.25,0]`, shrub `[.6,.42,.3,.25,0]`) × `branchy`, for orders below `FORKS() + (G>2 ? 1 : 0)`, where `FORKS = clamp(round(1+branchy), 1, 3)`.
- Steps: `round((tree ? 15 : 8) * max(reach, trunk) * G)`, capped at `min(2500, 400*G²)` branches.
- **Each step**, each live tip: `dir += [wander*wild, up/(order ? G : 1) - down, wander*wild]`, normalised, where `down = grav * .5*sag * (leader ? .005 : .03 + .045*order)` and wander is ±.1 (×.3 on a tree leader). The new node goes `LEN*rand(.85..1.15)` along `dir`. The tip dies if it leaves the crown or passes its life.
- A tree keeps a clear trunk: no shoots off order 0 below `.45*S*trunk` (`.18` for cones).
- **Side shoots** (`shoot()`): `phi += golden angle`; lean `min(85°, (order 0 ? 48..62 : 38..52) * spread)`; floor on `dir.y` of `.2 - grav*BEND*.25`; width `max(1, min(parentW-1, round(parentW*.7)))`; parent thins by 1 after every second shoot. On a cone, limbs off the trunk get `life = max(2, round(LIFE[1] * (.3 + 2.4*f)))`, where f falls from 1 at the base tier to 0 at the top, so low tiers are long.

## Crown forms (`inside(p)`)

- **auto, tree**: a clear trunk cylinder `r < .1*G` below `.6*S*trunk`, or the ellipsoid with radius `.62*S*√reach` and half-height `.56*S` centred at `y = (.92 + .6*(trunk-1))*S`.
- **auto, shrub**: the ellipsoid with radius `.64*S*√reach` and half-height `.42*S*(.6+.4*trunk)` centred at `.36*S*(.5+.5*trunk)`, with y > 0.
- **cone** (Pine): from `y0 = .22*S*trunk` up to `top = (1.7 + .6*(trunk-1))*S`, radius `1.0*S*√reach*(1 - (y-y0)/(top-y0)) + .05*S`; trunk-only below y0.
- **umbrella** (Fantasy): a trunk cylinder below `cy = (1.05 + .55*(trunk-1))*S`, or a flat ellipsoid with radius `.95*S*√reach` and half-height `.36*S` at cy. Afterwards every card below `cy - .1*S` is removed, and `round(34*density*√G)` cap clusters (each with 1–3 leaves/sprigs) are scattered over a dome, packed toward the middle (`u = √rand`).
- **column** (Bamboo): `0 < y < 2.1*S*trunk`, radius `.1*S + .35*S*√reach * y/(2.1*S*trunk)`.
- **With a skeleton**: the crown is "within `(tree ? .34 : .24)*S` of any skeleton point".

## Skeleton (branch editor limbs)

- `K = S * (tree ? .8 : .45)` turns skeleton units into world units; skeleton points sit in the front plane (z = 0).
- Each chain of dots (following the first child) becomes a fixed branch (`skel:true`, not alive): a **Catmull-Rom** curve through the dots, subdivided at `LEN[order]`, plus a small wander (`LEN*.35*wild*sin(πt)`) in and out of the plane, easing to zero at each dot. Other children become child chains at `.7×` width, order +1 (max 3).
- Side shoots then sprout along every skeleton branch (chance `SPROUT*.7`), and every limb ends in a tip shoot, so growth fills in around the drawn limbs.
- Dots marked `c:1` get a cluster plus `2 + round(rand*3*density)` leaves and sprigs.
- Stock skeletons `SKP`: oak (broad), column (upright), lean. "Trace this plant" (`skFromPlant`) turns up to 14 trunk/main limbs, as seen at the current yaw, into dots (≤4 per limb).

## Bends and trims

- Bends (`M.bends`, `[bi, ni, dx, dy]`) are applied **after growth and before foliage**: on branch bi, nodes from ni on move by (dx, dy) in the front view, nodes below ease in by smoothstep(j/ni); every child branch inherits its parent's displacement at its attach node. y is floored at 0, and child roots are re-pinned to the parent node.
- Cuts (`M.cuts`) are applied **after everything is grown**: a cut branch and all its descendants lose their segments and cards. The rest of the plant is untouched.
- Both are cleared when `bendSig()` changes, because the branch numbering would no longer match.

## Taper

For each branch with N nodes, the start width `w0` is its own (a child is capped at `parentNodeW - 1`). Trunks and ground stems use `tp = taper`; side branches always use `tp = 1`. Node width is `max(1, min(own, w0, ceil(w0*(1 - tp*i/(N-1)) + .35*tp)))`. A child's first node takes its second node's width. The stump flare adds `round(flare*(W0+1)*.7)` to segment 1 and half of that to segment 2 of a branch that starts at the ground.

## Foliage placement

For each branch with at least 2 nodes, the last 2 nodes (3 on a tree trunk) carry one foliage group (`gid`):

- **Tip**: a `cluster` (order ≤ 1, 80% chance) or a `sprig`, pointing along the twig tilted up .5; then `round((1 + rand*2.5)*density)` leaves or sprigs within .04–.18 of the tip, each anchored at a point 30–100% along the last internode.
- **Inner twig nodes**: 70%×density chance of a sprig (60%) or leaf.
- **Flowers**: with `flowers` on, a tip gets a `blossom` card at chance `bloom`; with `flowerKind:'mixed'`, `fk` picks one of blossom/daisy/bell/star.
- **Inner clusters**: `round(core*G)` clusters placed at branch nodes in the heart of the crown (tree y in `.75S…1.05S`, shrub `.15S….45S`, within `.3S` of the axis; with a skeleton, the upper 60% of skeleton points). They are marked `core` and drawn one layer further back.
- **Score and sag**: `out` = rim distance / max rim, `hF` = height / top, `score = hw*hF + (1-hw)*out`. `sagOf(out, hF) = grav*sag*(.15 + .55*out + .35*(1-hF))*.1`, times G. Anchored cards stay pinned to their twig, and sag tips their `dir` down instead (`dir.y -= 1.2*sg/maxSag`). Hanging leaves (`droop`) get a stalk of `1 + round(rand*2 + 3*sg/maxSag)` px.
- **Cluster bands**: within each `gid`, `lf` runs 0 (lowest sprite) to 1 (highest), measured at the leaf's middle (`p.y + dir.y*.08*size`). Leaves pointing down (`dir.y < -.3`) are capped at .15, so they read as underside.

## Roots

`n = roots`. The base width comes from the ground-level order-0 segments (×`√count*.75` for multi-stem shrubs). Each root is a 7-point polyline starting at radius `.35*base*px` and height `base*px*(.25 + .45*flare)`, falling as `(1-t)^2.6`, width `base*.55*(1-t)^1.25`. Reach is `rootLen * (min(base,10) + max(0,base-10)*.3) * px * (tree ? 4.5 : 4) * rand(.65..1.15)`, so very thick trunks get short buttress roots. Angles are evenly spaced with jitter, and each step turns by up to ±.225 rad.

## Grass

Ground half-size `T = (tree ? .55 : .62)*G*.96`. Radius `Rg = min(1.35T, (tree ? .5 : .62)*S*grassR)`. Count `round(grass*(tree ? 90 : 70)*min(2.2, Rg²/.09))`. Seven clump centres; with chance `grassClump` a tuft lands within `.22*Rg` of one, otherwise it is spread uniformly. Tufts never land within `.03*S` of the stump. `grassShort` is the share of `grass2`.
