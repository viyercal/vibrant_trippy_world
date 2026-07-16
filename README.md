# HYPERBLOOM — an infinite hallucination

A single-file, zero-dependency world-generation experience: an infinite, seeded,
procedurally generated surrealist universe rendered entirely in one WebGL2
fragment shader, with a fully procedural WebAudio soundtrack.

## Run

```sh
open index.html        # macOS — everything is inline, file:// works
```

Any modern browser with WebGL2 (Chrome/Edge/Firefox/Safari 16+). No build, no
server, no network.

## Play

| Input | Effect |
|---|---|
| Click | enter the world / send a shockwave pulse |
| WASD + mouse | fly / look (pointer lock; drag works too) |
| Space / C | rise / sink |
| Shift | boost (FOV surge + afterimage trails) |
| N | generate a new world |
| K | kaleidoscope mode |
| T | cycle feedback-trail intensity |
| M | mute · H hud · Q quality (auto/lo/hi) |

Somewhere in every world a ring hums — the hum is spatialized, so steer by ear.
Flying through it regenerates reality. Share a world by copying the URL
(`#seed` is the world). Every world you visit becomes a star in all later skies.

## What's inside

- **Renderer** — raymarched SDF world: domain-warped fbm terrain, gyroid
  lattices, breathing jelly-orbs, crystal↔mushroom morphing growths, water with
  sun-glitter, a hollow gyroid moon you can fly into, twin colored suns, a
  ringed planet, nebulae, aurora, and a portal torus. Low-res HDR scene pass →
  additive mote particles → full-res post (spiral bloom, chromatic aberration,
  feedback zoom trails, kaleidoscope fold, seeded split-tone grade).
- **Worldgen** — mulberry32-seeded: 6 archetypes, cosine palettes with
  mud-test rejection sampling, spatial biome blending, rare black-sun eclipse
  anomaly, procedural names.
- **Audio** — drone chords (per-world root + scale), speed-coupled wind,
  pentatonic bells through a cross-feedback delay network, spatialized portal
  hum, click-pulse chords. Bells paint traveling pulses into the aurora; dense
  chords softly fold the screen into a mandala.
- **Immersion** — 14-second world "breath" LFO shared by geometry, bloom and
  the drone filter; banking roll; boost FOV kick; terrain-collision via a JS
  mirror of the shader's noise; adaptive render resolution targeting 60 fps.

Entry point: `index.html` (modules are sectioned inline: util / noise /
worldgen / shaders / gl / renderer / audio / input / hud / loop).
