# Coil

Coil is a neon, grid-locked serpent game built with Canvas 2D and a deterministic fixed-timestep simulation. Snake sprites and the WAV/MIDI audio bed are committed production assets under `assets/`.

## Run

```sh
npm ci
npm run dev
```

Build the self-contained static site with `npm run build`; it is written to `dist/` and can be served from any base path.

## Controls

Arrow keys or WASD steer. `P`/`Esc` pauses, `M` toggles sound, and `` ` `` toggles the diagnostic overlay. Menus use Up/Down and Enter/Space.

The browser automation surface is available as `window.__coil`; see `specs/instrumentation.md` for the complete API.
