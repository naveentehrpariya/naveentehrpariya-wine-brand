# Wine — Nocturne landing page

Single-file premium 3D landing page: `index.html`. No build step.

## Stack
- Tailwind Play CDN (config inline: colors ink/wine/gold/bone/smoke; fonts Fraunces display, Instrument Sans body, IBM Plex Mono)
- Three.js 0.160 via importmap (jsdelivr) — procedural bottle (LatheGeometry: glass MeshPhysical + wine + foil + canvas-texture label), RectAreaLight studio setup, RoomEnvironment reflections
- GSAP 3.12 + ScrollTrigger via CDN

## Architecture
- Fixed full-screen canvas (z-10); scroll content overlays (z-30); layered fixed divs: hero title z-0, dawn z-4, flood z-5, ring/veil z-20, grain z-50, cursor z-100
- Scroll choreography: GSAP master timeline scrubbed over `#content`, tweens a `state` object; render loop applies it (x clamped by aspect `xFactor`, scale 0.78 + y+0.45 on narrow screens)
- Beats: hero → pour-tilt right → red "inside the glass" flood (terroir) → label close-up (vintage) → marquee → dawn finale (veil + warm horizon + exposure up)
- Signature devices: scroll-tied night clock 23:58→05:51 (`#clock`, section eyebrows synced to progress), 3D moon arcing/setting, velocity-reactive outlined marquee, rotating moonlight ring, custom gold cursor (pointer:fine only)
- prefers-reduced-motion: float/parallax/marquee/entrance disabled

## Conventions
- Brand: Nocturne — night-harvest Nerello Mascalese, Etna Nord. Copy voice: quiet, specific, no marketing filler
- Preview: `python3 -m http.server` (file:// blocked for module imports)
