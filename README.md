# The Convent

*An upgraded version of the original "Dead Corridors" horror maze game — reskinned, restyled, and rebuilt with proper first-person stealth-horror atmosphere.*

A first-person 3D horror maze game built with plain HTML, CSS, and JavaScript, using Three.js (r128) for rendering.

## Play

Open `index.html` in a browser (desktop or mobile — supports both mouse/keyboard and touch controls).

**Desktop:** WASD to move, mouse to look (click to lock pointer), ESC to release.
**Mobile:** drag the left half of the screen to move (fixed joystick, bottom-left), drag the right half to look.

## Story

You snuck back into St. Agatha's after hours to find 6 hidden hall passes locked away in the classrooms — proof the school covered up what happened here. But Sister Agnes still walks these halls at night, and she does not tolerate students out of bed.

## What's new in this version

- Reskinned from an industrial facility to a convent school setting
- Original antagonist model — a robed, hooded figure with a lit cross, built from primitive geometry (not a copy of any existing commercial character)
- Procedurally generated brick wall and stone floor textures (canvas-based, no external image files)
- Wall-mounted lantern props with warm glow sprites, replacing the old flat point-light setup
- Rebalanced lighting — moody pools of lantern light with real shadow between them, instead of either a flat-lit FPS look or unplayable pitch black
- Fixed on-screen joystick (bottom-left, always visible) for mobile, replacing the old touch-anywhere joystick
- No handheld flashlight — visibility now comes entirely from the environment's lantern lighting

## Objective

Find all 6 hidden hall passes scattered through the school, then reach the glowing green exit door. Sister Agnes patrols the halls — avoid her or she'll catch you.

## Tech

- Three.js r128 (loaded via CDN, no build step)
- Procedural canvas-generated textures for brick and stone surfaces
- Procedural WebAudio ambience and jump-scare stinger
- Single self-contained HTML file — no dependencies to install
