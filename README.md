# Pixel Art Foliage Generator

**Make systems, not games.** A browser tool by Nexus that grows pixel-art shrubs and trees for 3D pixel-art games. Each plant is a branch graph covered in flat leaf sprites, and you can paint every sprite yourself.

Artifact:https://claude.ai/artifact/LXNWGcUcaW4Vw7DcMzmyN5?sk=_kwld1B17iFIoLjw0_gUEQ

![The generator: branch editor, live plant, and settings](docs/images/hero.png)

> Still a work in progress.

## Try it

It's one HTML file with no build step and no dependencies.

- **Online:** turn on GitHub Pages for this repo (Settings → Pages → deploy from `main`, root folder) and open the link.
- **Locally:** download `index.html` and open it in any modern browser.

Your settings and sprites are saved in your browser's local storage. Nothing is sent anywhere.

## What it does

### Grow a plant of any age

Pick a starting species, then change its age from sapling to ancient. Shape, branching, bark, leaves, light and wind all have sliders.

![Starting species: Oak, Bush, Oak in autumn leaves, Pine, Bamboo, Willow](docs/images/species-gallery.png)

### Paint your own sprites

Every leaf, sprig, cluster, flower and grass tuft is a small pixel sprite painted with **ramp indices**, not fixed colours. One drawing gets recoloured for every layer and height on the plant.

![Sprite editor with pixel grid, palette slots and colour wheel](docs/images/sprite-editor.png)

### Colour by height and gravity

Low leaves come out dark and cool, high leaves light and warm. Sprites at the rim sag more than sprites near the trunk, always in whole-pixel steps.

![Colour-by-height grid and gravity distribution chart](docs/images/colour-gravity.png)

### Forest plot

Add the current plant, or five variations of it, to a ground plane and drag them into place.

![Forest plot with five shrub variations](docs/images/forest-plot.png)

### Vine crawler

Build a small scene from boxes, walls, pillars, boulders, arches and steps. Click a surface to plant a vine, and it climbs, wraps over edges, branches and grows leaves.

![Vine crawler growing over ruins](docs/images/vine-crawler.png)

## How it works (short version)

| System | Idea |
|---|---|
| Growth | A list of branches, each a chain of 3D nodes. Every step, each live tip adds a node, pulled by droop, sag and "reach for light". Side shoots turn round their parent by the golden angle (≈137.5°) and start at about 70% of its width. |
| Crown forms | An outline test every new node must pass: ellipsoid (default), cone (pine), flat umbrella (fantasy), narrow column (bamboo). |
| Foliage sprites | Flat sprites that face the camera. They are never scaled and only rotated in 45° steps, so pixels stay crisp. |
| Colour | Ten-colour ramps × three layers (back / middle / front) × seven height levels (−3…+3) shifting toward a cool or warm hue. An optional gradient map replaces this. |
| Light and look | A draggable sun, a quick shadow mask, scene tints, per-layer blend-mode filters, and a final colour grade applied pixel by pixel. |
| Determinism | Every system has its own seeded random stream, so changing one setting leaves the rest of the plant where it was. |

The full explanation is in the **How it works** section at the bottom of the app.

## Settings JSON

**Copy or load settings** (under the gravity chart) exports all settings, ramps and sprites as JSON. You can paste it into your game or share a plant.

## Using it with Claude

The [`skill/`](skill/) folder holds a Claude skill that explains this foliage system to Claude. [`SKILL.md`](skill/SKILL.md) covers the sprite format, pixel rules, colour pipeline and a map of `index.html`. Four reference files go deeper:

- [`references/settings.md`](skill/references/settings.md): every setting with its range and default, plus the species, leaf, flower, bark, scene and look presets
- [`references/growth.md`](skill/references/growth.md): the branch graph, crown forms, skeleton, bends and trims, taper, foliage, roots and grass
- [`references/rendering.md`](skill/references/rendering.md): projection, layers, the palette pipeline, light and shadows, outlines, bark textures and looks
- [`references/tools.md`](skill/references/tools.md): the branch editor, colour bar, scissors, sprite editor, forest plot, vine crawler, downloads and 3D export, and storage

With the skill added, Claude can design new sprites and leaf sets, write or check settings JSON, extend the tool, or port the generator into a game engine.

## Known limits

- The **Download** buttons (PNG, turnaround, 3D model) depend on Claude's artifact runtime, so they are hidden when the page runs on its own. Until a plain-browser download fallback is added, use **Copy settings** or take a screenshot.
- Fonts load from Google Fonts. Offline, the page falls back to system fonts.

## License

MIT. See [LICENSE](LICENSE).
