# Jupiter

A scrolling arcade shooter in Rust and [WebAssembly](https://webassembly.org/).
You crash-landed on the top cloud deck of Jupiter, and so did everyone else —
scavenge fuel and supplies from the ships you destroy, then climb home and
launch before your rivals do.

**Play it:** <https://jecooke.github.io/jupiter-demo/>

This repository holds **only the compiled web build** — no source code.
Click the page once so the canvas takes keyboard focus, then:

| Action | Keys |
| --- | --- |
| Turn | Arrow keys, or `A` / `D` |
| Thrust | `Up` or `W` |
| Dive | `Down`, `S`, or left `Shift` |
| Climb a layer | `C` |
| Bullets | `Z` or `J` |
| Rocket | `X` or `K` |
| Confirm a menu | `Enter` |

The game runs entirely in your browser. There is no backend, no account, and
nothing you do is sent anywhere.

## Files

- `index.html` — page shell, canvas scaling, and the miniquad loader call
- `jupiter.wasm` — the compiled game
- `js/gl.js` — miniquad's WebGL and audio loader, vendored from the miniquad
  0.3.16 crate source
- `js/audio.js` — the quad-snd audio plugin, vendored from quad-snd 0.2.8

Both JS files are vendored rather than pulled from a CDN: the CDN copies are
unpinned and have drifted ahead of the versions this build was compiled
against, which fails at startup with a version-mismatch error.

## Running it locally

Fetching a `.wasm` needs a real origin, so opening `index.html` from the
filesystem (`file://`) will not work. Serve the folder over HTTP instead:

```
python -m http.server 8000
```

then open <http://localhost:8000/>.