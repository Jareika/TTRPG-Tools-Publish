# Unreleased

- Publish maps now render collection-based text pins using their current state, including state-specific styles, section colors, links and tooltips.
- Added read-only rendering for number pins using their persisted values and preset styles.
- Dice pins on Publish now support multi-frame dice presets, including per-frame icons and formulas.
- Added Publish rendering for colorized swap pins and icon-profile shadows.
- Grid overlays can now be shown or hidden from the Publish map context menu. Hex grids configured for measurement can also be selected for snapped hex-distance measurement.
- Publish asset generation now includes note links referenced by active text-pin states.
- Improved Publish wiki-link handling for aliases and heading links.
- Publish text-layer rendering and generated raster overlays now respect baseline offsets.
- Fixed interactive drawing regions on Obsidian Publish. Invisible regions now use dedicated HTML hitboxes instead of SVG hit areas, restoring reliable tooltips, pointer/help cursors, clickable region links and Publish hover popovers.