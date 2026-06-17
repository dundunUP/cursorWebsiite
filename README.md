# Cursor Camp Sandbox

An interactive browser companion for [Neal.fun's Cursor Camp](https://neal.fun) — built with zero game engines, just Canvas 2D, SVG, and TypeScript.

**[▶ Play Now](https://www.cursorcamp-sandbox.com)** | No signup, no download, free forever.

## What is this?

A fan-made sandbox world where 55 AI campers wander around a procedurally-generated campground. Dynamic weather, spatial audio, hidden secrets — all running in your browser at 60fps.

## Features

- **55 AI campers** with a 5-phase movement state machine (idle → accelerate → cruise → decelerate → overshoot)
- **8000×5000 procedurally-generated world** with oceans, rivers, roads, soccer field, running track, and vegetable garden
- **Dynamic weather** — rain and snow with particle effects and wind
- **Spatial audio** — 11 independent sound sources that fade with distance (DJ booth, campfire, ocean, river)
- **17 hidden seashells** to collect, unlocking the Clothes Shop
- **Interactive elements** — kick a soccer ball, enter houses, sit on benches, swim, explore the treehouse
- **Zero dependencies** — no game engines, no physics libraries, just React, Next.js, and raw Canvas 2D

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | Next.js 14 |
| Rendering | Canvas 2D + inline SVG |
| Physics | Hand-rolled velocity/acceleration |
| Audio | Native HTMLAudioElement (11 channels) |
| AI | Custom state machine (55 bots) |
| Weather | Canvas particle system |
| State | useRef (game loop) + useState (UI) |

## Architecture

The game runs on a dual-canvas rendering pipeline:

```
Layer 1 (Terrain Canvas) → ground, trees, structures, bots, vehicles
Layer 2 (Cursor Canvas) → weather particles, custom cursor, accessories
↑ React SVG overlays  → DJ stage, lake, gym, houses (CSS animated)
```

Camera uses a dead-zone system: only pans when cursor reaches screen edges, giving natural feel without rigid centering.

## Why This Exists

I stumbled on Neal Agarwal's Cursor Camp one afternoon and couldn't stop thinking about it. It's a tiny ambient experience — dozens of cursors wandering a campground, no goals, no signup. I wanted to build a version that felt like a place you could return to.

Three months and 6,000 lines of TypeScript later, here it is.

## Screenshots

| | | |
|:---:|:---:|:---:|
| ![Enter Camp](public/image.png) | ![Campground](public/image1.png) | ![DJ Stage](public/image2.png) |
| *Enter Camp screen* | *Campground overview* | *DJ stage area* |
| ![Soccer Field](public/image4.png) | ![House Interior](public/image5.png) | ![Beach](public/image6.png) |
| *Soccer field* | *House interior* | *Ocean beach* |
| ![Watch TV](public/image7.png) | ![Gym](public/image8.png) | ![Campfire](public/image3.png) |
| *Watching TV* | *Gym area* | *Campfire at night* |

## Credits

- Original Cursor Camp concept by [Neal Agarwal](https://neal.fun)
- All camp assets hand-crafted as inline SVGs
- Sound effects from royalty-free sources

## License

This is a fan project. Not affiliated with Neal.fun. Free to play, not for commercial use.
