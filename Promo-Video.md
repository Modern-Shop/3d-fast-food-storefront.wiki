# Promo Video

<p align="center"><img src="https://raw.githubusercontent.com/modern-shop/3d-fast-food-storefront/main/docs/media/intro.jpg" alt="Promo intro card" width="80%"></p>

The 55-second promo (1920×1080, 30 fps, H.264 + AAC) is recorded from the real app. Download it from the [latest release](https://github.com/modern-shop/3d-fast-food-storefront/releases/latest).

## Re-record it

```bash
npm run dev      # terminal 1
npm run promo    # terminal 2
```

Output: `promo/out/jelly-bites-promo.mp4` and `poster.jpg`.

## Pipeline

1. **`promo/record.mjs`** launches headless Chrome on the GPU, pre-warms shaders and thumbnails, injects `promo/overlay.js` (cursor, captions, title cards, zoom), then plays the storyboard while capturing frames with the DevTools screencast. Every click and pop is logged with a timestamp.
2. **`promo/music.mjs`** synthesises a 112 BPM I–V–vi–IV groove (pad, plucked arpeggio, bass, light drums) and places pop, ding, click and whoosh effects on the logged timestamps, with a small Schroeder reverb.
3. **`promo/build-video.mjs`** turns the variable-rate frames into constant 30 fps video with ffmpeg and muxes the soundtrack.

Environment variables: `CHROME` (Chrome path), `FFMPEG` (ffmpeg path), `PROMO_URL` (default `http://localhost:5173/`).
