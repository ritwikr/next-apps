# Next School — Apps

A small collection of self-contained, browser-based learning tools built with
learners at [Next School](https://nextschool.io). Each app is a single HTML file
with no build step and no dependencies — open it in any browser and it runs.

**Live:** https://ritwikr.github.io/next-apps/

## The apps

| App | What it does |
| --- | --- |
| [Room Blocks Planner](./room-blocks-planner/) | Quickly plan a room: add furniture, work out all four wall elevations, and walk around it in 3D. |
| [Pixel Pad](./pixel-pad/) | An ultra-simple pixel-art drawing pad. Mosaic view turns the art into a real tile mosaic (Piccolo "Silk" tiles, grout, real size, tile count). Pixel Mosaic is now part of it; the old link sends you here. |
| [Cajon Groove Practice](./cajon/) | Learn cajon grooves with a beat-by-beat sequencer and an original backing band to play along with. Works offline. |
| [Climbing Wall Designer](./climbing-wall/) | Design a climbing wall: shape the panels, add holds and volumes, set routes with grades, check who can reach, and see it in 3D. |

## Optional sign-in

Every app works without an account (work saves in the browser). Learners can
optionally sign in with Google once to save their work to their **own Google
Drive**, shared across all the apps:

- `shared/next-account.js` — the sign-in + Drive saving code every app uses.
  After changing it, run `python3 tools/bump-shared-version.py`.
- `signin/` — the page Google sends learners back to.
- `helper/` — a tiny Cloudflare Worker that keeps learners signed in. Stores nothing.
- `privacy/` — the privacy policy.
- `test/` — a test copy of Pixel Pad with separate storage, for trying changes first.

## Running locally

Each app is standalone. Either open its `index.html` directly, or serve the
folder with any static server, e.g.:

```
python3 -m http.server
```

then visit http://localhost:8000.

## Contributing

These are teaching tools that grow with classroom feedback. Issues and pull
requests are welcome.

## License

[MIT](./LICENSE) — free to use, adapt, and share.
The Cajon Groove Practice backing music (`cajon/audio/`) is made with Apple Loops and used under Apple's GarageBand licence (not CC BY).
