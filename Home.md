# GridZone®

A modern 3D take on Pong with cinematic visuals, weighty audio, and a smooth feel. This is my first web development project, built with Three.js and pure JavaScript.

## Live

* Game: <https://gridzone.online>
* Repo: <https://github.com/stellanjoh2/gridzone>

## Table of Contents

* Quick Start
* Overview
* Features
* Tech Stack
* Controls
* Gameplay Systems
* Visual & Audio
* Performance
* Browser Support
* System Requirements
* Troubleshooting
* Recent Updates
* Roadmap

## Quick Start

1. Open https://gridzone.online
2. Press **Space** to start
3. Use **A/D** or **gamepad** to move
4. Press **J** for fullscreen (recommended)

## Overview

GridZone blends classic arcade gameplay with modern rendering, camera, and post-processing. It focuses on feel: responsive paddles, impactful hits, clean UI, and celebration moments that land.

## Features

* Core: Classic Pong vs AI, multi-ball, bonus pickups (2x width)
* Camera: Smooth tracking, tilt, shake, and seamless transitions
* Particles: Volumetric field, impact bursts, item highlight
* Celebrations: Wall waves (player cyan, enemy magenta), synced light+sound
* UI: Message queue with override, non-overlapping big texts
* Input: Gamepad (analog) + keyboard (smoothed tilt ramp)
* Audio: Spatialized hits, celebration cues, adaptive ambience

## Tech Stack

* Three.js + WebGL (rendering)
* Vanilla JavaScript (game loop, state, systems)
* Web Audio API (SFX/music, spatialization)
* HTML/CSS (UI, vignettes, transitions)
* GitHub Pages (hosting)

## Controls — Keyboard

* Movement: A / D or Left / Right Arrow
* Start Game: Space
* Pause: Escape
* Fullscreen: J (toggle). F11 also works via browser.
* Super-Hard Reset (while paused): R
* Performance Mode (toggle): P
* Show/Hide FPS Counter: F
* Music Previous Track: \[
* Music Next Track: \]

Notes:

* Fullscreen toggle uses an internal handler bound to J.
* Reset (R) only triggers when the game is paused, to avoid accidental resets.
* Performance Mode reduces resolution/effects based on internal `performanceSettings`.
* FPS counter is a lightweight overlay for local testing.

## Controls — Gamepad

* Move: Left Stick or D-Pad
* Start Game: Any button
* Pause: Button 9 (Select/Back)
* Rumble: Used on impacts when supported
* Fullscreen: Use keyboard (J/F11) if needed

## Music Player

* Current tracks are preloaded from the `Music/` folder.
* Controls:  
   * Previous track: \[  
   * Next track: \]
* Behavior:  
   * Remembers play/pause state across track changes  
   * Wraps across the playlist  
   * Volume tuned for in-game balance

## System / Debug

* Performance Mode (P): Toggles render scale and disables costlier passes per `performanceSettings`.
* FPS Counter (F): Shows/hides small perf overlay.
* Super-Hard Reset (R): Reloads the page to fully reset all state (only while paused).
* Console logs are suppressed automatically on the live domain.

Best Experience:

* Fullscreen (J/F11)
* Gamepad connected
* Desktop Chrome/Edge/Safari/Firefox

## Gameplay Systems

* Multi-ball: Spawns after a streak; camera and timing tuned to stay readable
* Bonus Pickup (2x): Temporary width boost; clean yellow vignette cue
* Stuck-ball Recovery: Detects rapid collisions; frees ball instantly without side effects
* Message System: Queue with hard override (e.g., "YOU DIED!" clears others)
* Pause: Hides all in-game messages; dedicated pause camera

## Visual & Audio

* Lighting: Overheads, paddle/ball lights, celebratory wall illumination
* Particles: Field near camera, size/spread tuned; opacity boosts on impact
* Post: Custom bloom, lens flare ghosts, RGB split (win/bonus moments)
* Audio: Impact and wall hits, celebration sounds; volume/position tuned

## Performance

* Frame-skipping for non-critical systems
* Memory cleanup after big events (wins/deaths)
* Bloom optimization to reduce cost while preserving look
* Safe toggles for heavy passes (e.g., DoF fully disable-able)

## Browser Support

| Browser | Status | Notes |
|---------|--------|-------|
| Chrome | ✅ Full | Recommended |
| Firefox | ✅ Full | - |
| Safari | ✅ Full | - |
| Edge | ✅ Full | - |
| Mobile | ⚠️ Limited | Touch controls available |

## System Requirements

* **WebGL 1.0+** support required
* **Modern browser** (Chrome 60+, Firefox 55+, Safari 12+)
* **2GB RAM** recommended for smooth performance
* **Gamepad** optional but recommended for best experience

## Troubleshooting

* **Low FPS**: Press **P** for Performance Mode
* **No Audio**: Check browser permissions
* **Controller Issues**: Ensure controller is connected before starting
* **Black Screen**: Try refreshing or different browser
* **Stuck Ball**: Game automatically detects and fixes collision loops

## Recent Updates

* Message override: New big message clears current one immediately
* Pause hygiene: Hides "YOU DIED!" and all in-game messages during pause
* Keyboard camera: Smooth ramp-up/down; 75% less tilt intensity
* Particles: Size, spread, and opacity boosts tuned near camera

## Roadmap

* QoL: Options menu (graphics/audio), high score, polish passes
* Modes: Time Attack, Survival, Practice
* Content: More power-ups, arenas, lighting themes
* Tech: WebXR exploration, PWA, analytics, mobile touch tuning

---

Built with ❤️ using Three.js and WebGL. Best experienced in fullscreen with a gamepad.