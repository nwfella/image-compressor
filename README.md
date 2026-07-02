# 🖼️ Image Compressor & Format Converter

> **100% client-side.** Zero uploads. Everything stays in your RAM.

A private, local-first image converter that processes everything in your browser. No sketchy online converter websites — just drag, drop, compare, and download.

**[→ Open Live Site](https://nwfella.github.io/image-compressor/)**

---

## Features

- **Drag & drop** — Drop PNG, JPEG, or WebP images onto the zone (or click to browse)
- **Quality slider** — 1% to 100% with real-time estimated output file size
- **Split comparison** — Drag a divider across the image to compare **Original (left)** vs **Compressed (right)** side by side
- **Format conversion** — Convert between JPEG, PNG, and WebP on the fly
- **Smart download** — Preserves your original filename, just swaps the extension to match the output format
- **Privacy first** — No uploads, no servers, no third-party APIs. Everything runs on `<canvas>` in your browser's memory.

## How to use

1. Open [the live site](https://nwfella.github.io/image-compressor/) or open `index.html` locally
2. Drag an image onto the drop zone
3. Adjust the **quality slider** and watch the compressed preview update instantly
4. Drag the **split handle** left/right to compare quality differences
5. Switch **format** (JPEG / PNG / WebP) if needed
6. Click **Download** — your file saves with the original name and the new extension

## Tech

Single `.html` file — zero dependencies, zero build tools, zero frameworks. Uses the standard [HTML5 Canvas API](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API) (`canvas.toBlob()`) for encoding and `clip-path` for the split comparison slider.

## Deploy

```bash
# Just serve the file — any static host works
npx serve .
# Or open directly in your browser
start index.html
```
