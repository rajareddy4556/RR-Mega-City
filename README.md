# RR Japan City

A mobile-first Three.js free-roam city prototype.

## Run
Enable GitHub Pages for this repository using **Settings → Pages → Deploy from a branch → main → /(root)**. Open the published Pages URL in Chrome on Android. The game needs an internet connection because Three.js and the GLB assets are streamed from public CDNs/repositories.

## Controls
- Touch joystick: move
- Hold RUN: sprint
- VIEW: toggle first-/third-person camera
- JUMP: jump
- MAP: show district names
- Desktop: WASD / arrow keys; hold Shift to run

## 3D asset provenance
The current build streams a small, mobile-conscious starter set of 10 GLB models from the public [Shooter Asset Library](https://github.com/Touhid-HZ/shooter-asset-library). Its README identifies the collection as CC0 / public domain and lists Kenney and Quaternius as source creators. The game loads only a few selected models rather than all 3,300+ at once, to avoid overwhelming mid-range phones.

Selected GLBs include Quaternius downtown buildings and nature props, plus Kenney sedan, taxi, delivery vehicle and SUV models. The source manifest is at:
https://raw.githubusercontent.com/Touhid-HZ/shooter-asset-library/main/assets/manifest.json

**Important:** These GLBs are streamed at runtime; they have not been copied into this repository. An internet connection is required, and third-party hosting availability can change. Before a release build, vendor the selected GLBs into this repository, keep their license/attribution records, and test the complete build on the target Android device.

## Current scope
This is an early playable prototype, not a finished AAA game. The environment still includes procedural placeholder buildings, roads, trees and shrine elements. Remote GLB loading is best-effort and logs failed model requests in the browser console. No claim is made that all assets have been visually verified on-device.
