# OpenType SVG Graffiti Notes

Design and rendering notes on generating crisp, single-letter-editable street lettering in the browser directly from OpenType (`.otf`/`.ttf`) font outlines rather than raster AI image diffusion.

## Live Reference

- Interactive editor: [Graffiti Maker](https://graffiti-maker.com/) (12 commercial-free street styles, per-letter color/outline/rotation controls, instant PNG & SVG export)
- Font & rendering notes: [OpenType graffiti font studio](https://graffiti-maker.com/about/)

## Why Vector Outlines Beat Raster Diffusion for Lettering

1. **Exact spelling fidelity**: Text comes straight from real glyph contours with zero garbled characters.
2. **Individual glyph transforms**: Each letter can be rotated, scaled, nudged for overlap, and styled with independent fills and drop shadows.
3. **Resolution-independent SVG**: Clean `<path>` geometry scales cleanly for apparel prints, stickers, banners, and video overlays.

## License

MIT

- [Bubble Letter Bezier Tension & Optical Kerning](https://fenglq02.github.io/opentype-svg-graffiti-notes/bubble-letter-bezier-spacing.html) — Notes on cubic handle ratios, counter sizing, and SVG stroke/fill layering.
