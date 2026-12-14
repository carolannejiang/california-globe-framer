# California Globe Framer

Frame an oblique, from-orbit view of California on a 3D globe and export it at print resolution, for magazine cover work.

**Live:** https://carolannejiang.github.io/california-globe-framer/

- Drag to orbit, scroll to zoom, shift-drag to move the target, alt-drag to roll.
- Switchable render styles (Night lights, Daylight, Blueprint, Ultramarine, Halftone), defined in [`styles.js`](styles.js). Add a style by copying an entry there; the file documents every option.
- The side panel is a stack of collapsible sections (Presets, Camera, Frame, Style, Camera position) that remember whether you left them open; Export stays pinned at the bottom.
- Each style shows its own groups of dials (map, surfaces, glow, linework, finish), with a colour picker for the background, the globe and every layer. Optional layers (lat/long grid, ocean and land texture, dots, horizon lines, horizon layers, circle pattern) each have a tick on their group: tick it to switch the layer on and show its dials.
- Double-click a dial's name to put it back to the style's default. Undo and redo (⌘Z / ⇧⌘Z, or the arrows by the title) step back through everything: dials, camera, frame, style switches, resets and looks.
- Adjustments are saved in your browser and survive reloads and new versions. "Copy settings" copies your tuned values in `styles.js` format; "Reset style" restores the defaults.
- Frame: pick a page ratio or type any W : H. "Frame size" widens or tightens the crop from the same camera, so perspective is unchanged; "Fit whole globe" finds the size that shows the entire globe (backing the camera away along its line of sight when part of the globe would be behind it).
- Book wrap: adds a spine and back cover beside the front. The front stays exactly as framed and the same view carries on across the spine, so the globe reads as one image over the whole jacket; export gives the full spread.
- Move the view centre anywhere with the Target sliders, Shift-drag, or the "Drag moves the view centre" option.
- Export PNG at any height (3300 px = 8.5 × 11 in at 300 dpi); the exact pixel size of the file is shown beside the height.
- "Copy Google Earth view" puts a KML camera on the clipboard; paste it into Google Earth Pro's Places panel to fly to the same view.

Built with [CesiumJS](https://cesium.com/platform/cesiumjs/). Imagery: NASA GIBS (public domain; credit NASA). State boundary: [us-atlas](https://github.com/topojson/us-atlas).
