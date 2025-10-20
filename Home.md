# GridZone®

A modern 3D take on Pong with cinematic visuals, weighty audio, and a smooth feel. This is my first web development project, built with Three.js and pure JavaScript.

## Live
- Game: https://gridzone.online
- Repo: https://github.com/stellanjoh2/gridzone

## Table of Contents
- Overview
- Features
- Tech Stack
- Controls
- Gameplay Systems
- Visual & Audio
- Performance
- Recent Updates
- Roadmap

## Overview
GridZone blends classic arcade gameplay with modern rendering, camera, and post-processing. It focuses on feel: responsive paddles, impactful hits, clean UI, and celebration moments that land.

## Features
- Core: Classic Pong vs AI, multi-ball, bonus pickups (2x width)
- Camera: Smooth tracking, tilt, shake, and seamless transitions
- Particles: Volumetric field, impact bursts, item highlight
- Celebrations: Wall waves (player cyan, enemy magenta), synced light+sound
- UI: Message queue with override, non-overlapping big texts
- Input: Gamepad (analog) + keyboard (smoothed tilt ramp)
- Audio: Spatialized hits, celebration cues, adaptive ambience

## Tech Stack
- Three.js + WebGL (rendering)
- Vanilla JavaScript (game loop, state, systems)
- Web Audio API (SFX/music, spatialization)
- HTML/CSS (UI, vignettes, transitions)
- GitHub Pages (hosting)

## Controls
- Keyboard: A/D or ←/→ (move), Space (start), Esc (pause), J or F11 (fullscreen)
- Gamepad: Left stick/D-pad (move), Start/Any button (start), Select (pause)

## Gameplay Systems
- Multi-ball: Spawns after a streak; camera and timing tuned to stay readable
- Bonus Pickup (2x): Temporary width boost; clean yellow vignette cue
- Stuck-ball Recovery: Detects rapid collisions; frees ball instantly without side effects
- Message System: Queue with hard override (e.g., “YOU DIED!” clears others)
- Pause: Hides all in-game messages; dedicated pause camera

## Visual & Audio
- Lighting: Overheads, paddle/ball lights, celebratory wall illumination
- Particles: Field near camera, size/spread tuned; opacity boosts on impact
- Post: Custom bloom, lens flare ghosts, RGB split (win/bonus moments)
- Audio: Impact and wall hits, celebration sounds; volume/position tuned

## Performance
- Frame-skipping for non-critical systems
- Memory cleanup after big events (wins/deaths)
- Bloom optimization to reduce cost while preserving look
- Safe toggles for heavy passes (e.g., DoF fully disable-able)

## Recent Updates
- Message override: New big message clears current one immediately
- Pause hygiene: Hides “YOU DIED!” and all in-game messages during pause
- Keyboard camera: Smooth ramp-up/down; 75% less tilt intensity
- Particles: Size, spread, and opacity boosts tuned near camera

## Roadmap
- QoL: Options menu (graphics/audio), high score, polish passes
- Modes: Time Attack, Survival, Practice
- Content: More power-ups, arenas, lighting themes
- Tech: WebXR exploration, PWA, analytics, mobile touch tuning

---

Built with ❤️ using Three.js and WebGL. Best experienced in fullscreen with a gamepad.