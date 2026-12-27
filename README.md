# MaaNTE MapSource

Static Leaflet map assets for [MaaNTE-Map](https://github.com/Maa-NTE/MaaNTE-Map).

The `tiles/{z}/{x}/{y}.jpg` pyramid contains the expanded map in 512px JPEG
tiles, zoom levels `-6` through `0`, compressed at quality 88. MaaNTE-Map
serves this repository's tiles locally and bundles both layers into its
GitHub Pages build. Keep source captures and composites outside Git.

## Layout

- `tiles/`: standard map, published as `mapsource-tiles/`.
- `ortho/{z}/{x}/{y}.webp`: 4,723 orthophoto tiles, levels `-6` to `0` (512 px).
- `ortho/1/{x}/{y}.avif`: 13,755 detail tiles (780 px per 512 CSS pixels).

## Orthophoto

The 101,632 × 81,172 capture starts at game coordinates `(-458200, -406390)`
in centimeters, with X increasing east and Y south at 10 cm per pixel.
The pyramid uses the standard map's Leaflet grid. Negative X and Y indices
cover the west and north extensions; areas outside the capture are transparent.
The eight levels total about 611 MB. To regenerate them, use
`scripts/generate-orthophoto.py` in the sibling MaaNTE-Map checkout with
the original local PNG tiles and preview. Publish `ortho/` here before
triggering the MaaNTE-Map Pages workflow.

## Native source

Refreshed on 2026-11-25 from the exported game textures under
`/Game/UI/UI/minimap/13-bigworldmap-1/`. FModel MCP confirmed the active
`XL_map_bigworld_test` row in `/Game/DataTable/MiniMap/DT_LevelMiniMap` uses
this texture set.

The source contains 2,601 opaque 512px PNGs, `map_bigworld_10001` through
`map_bigworld_12601`, arranged in row-major order as a 51 by 51 grid.
Its full extent is 26,112 by 26,112 pixels. The generated pyramid contains
3,516 tiles across zoom levels -6 through 0, using bicubic downsampling,
JPEG quality 88, and RGB `(14, 28, 29)` padding outside the image extent.
The extent and orientation match the existing MaaNTE-Map coordinate frame.
