# ✂️ Cutout

**Remove photo backgrounds. Nothing ever uploads.**

Live: https://tiffany-cutout.vercel.app

Free, private, no account, no watermark, no limits. Your image never leaves your device — all processing happens in the browser.

## Three engines

- **⚡ Instant** — edge-seeded flood fill with an edge guard. Best for product photos on plain backgrounds. Works offline.
- **🎯 Tap a colour** — global colour matching from sampled points. Good for patchy or multi-tone backgrounds.
- **🤖 AI** — `@imgly/background-removal` ONNX model for hair, people, pets and busy scenes. ~40MB, downloaded once and cached.

## Features

- 11 background presets (transparent, solids, gradients) plus a custom colour picker
- Crop presets: original, 1:1, 4:5, 9:16, 16:9
- Adjustable edge feathering
- Hold-to-compare against the original
- PNG (transparent) or JPG export, plus copy-to-clipboard
- Drag, click, or paste to load

## The edge-guard fix

A plain flood fill leaks through bright highlights — testing on an amber glass bottle, the fill escaped through a specular highlight and ate part of the label. The fix: build a luma gradient map and refuse to cross pixels above a gradient threshold, then run two reclaim passes to recover the thin halo the guard leaves behind. Product intact, background gone.

## Tech

Single self-contained `index.html`. No build step. Canvas + typed arrays for the local engines, dynamic ESM import for the optional AI model.
