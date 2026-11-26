# VISTA '94 — Landscape Synthesizer

A browser-based landscape renderer inspired by the look and feel of mid-90s 3D landscape software: fractal mountains, chrome spheres, reflective water, gradient skies and a heavy, sculpted dark interface. Everything is ray-marched live on the GPU and refines on screen in chunky blocks, just like the old days.

**One HTML file. No build step, no dependencies.**

![VISTA '94 interface](screenshots/interface.jpg)

| | |
|---|---|
| ![Chrome Sunset](screenshots/chrome-sunset.jpg) | ![Vaporwave](screenshots/vaporwave.jpg) |
| ![Alien World](screenshots/alien-world.jpg) | ![Checker Infinity](screenshots/checker-infinity.jpg) |

## Try it

Open `index.html` in a browser with WebGL2 support (any current Chrome, Edge, Firefox or Safari). It works on desktop and on phones.

To host it with **GitHub Pages**: go to *Settings → Pages*, choose *Deploy from a branch*, pick `main` and `/ (root)`. The tool will be available at `https://<your-username>.github.io/<repo-name>/](https://chrisspatschek-sudo.github.io/vista94/`.

## Features

**Rendering**
- GPU ray marcher with soft shadows, ambient occlusion and up to 4 reflection bounces
- Automatic progressive block rendering (16 → 8 → 4 → 2 → 1 px) after every change, plus an optional anti-aliasing pass
- Output sizes from "fit window" to 1920 × 1080, square and portrait

**Scene**
- **16 primitives:** sphere, cube, cylinder, cone, torus, pyramid, capsule, crystal, dome, tube, gem, star, saucer, arch, twist and a Menger sponge
- **12 materials:** matte, plastic, chrome, gold, glass (with refraction), checker, marble, neon, wood, holo, stone, tron
- **Terrain:** 8 styles (alpine, desert, mars, strata, lunar, chrome, alien, lava) and 4 shapes (valley, endless, island, square block), with ridged peaks, snow line and seeds
- **Water** with waves, shoreline foam and reflections; **ground planes** (checkerboards, sand, neon grid, mirror)
- **Sky:** gradient presets, time-of-day slider with automatic colors, haze, ground fog, clouds, stars, a planet or moon with rings, and a striped retro sun

**Interface**
- **Sky diamond sun control:** an octahedral map of the whole sky (zenith in the centre, horizon on the diamond's edge) with the camera's field of view drawn in; drag the sun (or the planet) anywhere. Tap the label to switch to the classic sun ball.
- Orbit, pan, zoom (mouse or touch), tap to select, drag to move objects
- Wireframe overlay, camera views, undo, 9 preset scenes and a dice button for random worlds
- Retro effects: 216-color dither, CRT scanlines, vignette
- Save as PNG; share or store scenes as a text "scene code"

## Controls

| Action | Mouse / keyboard | Touch |
|---|---|---|
| Orbit | drag | drag |
| Pan | right-drag or shift-drag | two-finger drag |
| Zoom | mouse wheel | pinch |
| Select object | click | tap |
| Move object | MOVE mode + drag (`M`) | MOVE mode + drag |
| Re-render | `R` | automatic |
| Wireframe | `W` | WIRE |
| Duplicate / delete | `D` / `Del` | EDIT tab |
| Undo | `Ctrl/Cmd + Z` | UNDO |
| Random world | `Space` | DICE |

## How it works

The whole scene is described by signed distance functions in a single fragment shader. Terrain is fractal value noise (optionally ridged or terraced), the sky is analytic, and objects are passed to the shader as uniform arrays (max. 10 at a time). The JavaScript side renders the image in horizontal strips at decreasing block sizes and composites them into a 2D canvas, which keeps the browser responsive and gives the characteristic progressive look.

## Credits

Some SDF primitives (capped cone, pyramid, star, Menger sponge) are adapted from the distance-function articles by [Inigo Quilez](https://iquilezles.org/articles/distfunctions/). The hash function follows Dave Hoskins' "Hash without Sine". The pixel font is [Silkscreen](https://fonts.google.com/specimen/Silkscreen) (SIL Open Font License), loaded from Google Fonts.

## License

[MIT](LICENSE) © 2026 Chris Spatschek
