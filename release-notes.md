Preview transparent exports, see the file name until a save is done, and keep imported palettes and color grades with the project · 2026-12-16

- **Preview transparent exports.** Switch on Transparent background to see the picture over a checkerboard. Choose Update preview after changing the picture or export settings.
- **Saving shows the file name until it is done.** Closing the tab during a write asks for confirmation.
- **Imported palettes survive opening a project in a fresh session.** The artwork and its layers use the colors embedded in the file.
- **Opening an older project keeps its palette even when a newer gradient has the same name.** Its layers and keyframes use the embedded colors, and the newer palette stays available.
- **Imported color grades survive saving and recovery.** Projects keep the table and its channel ranges. If browser storage fills, recovery keeps the rest of the latest artwork and identifies the missing grade.
- **Gallery explains a missing imported color grade.** Opening a saved work tells you how to reimport its .cube file in Post-FX.
- **Project files store pasted text once.** A long Data Seeds paste now counts once toward the file size limit for the active layer.
- **Data Seeds keeps edits from other tabs.** Changing a binding now updates only the field you edited.
- **Bookmarks report omitted text.** Saving a view tells you if a long Data Seeds paste was left out.
- **Undo and Redo keep each 3D camera angle.** Orbiting a fractal and immediately pressing Undo could skip the preceding angle and lose the final angle on Redo.
- **Undo and Redo restore the gradient editor’s original stops.** Re-saving a named gradient after Undo keeps its restored colors, positions and opacity.
- **Transparent Quick PNG exports preserve palette opacity.** On devices without WebGL2, translucent palette stops and opacity fields now match Print exports.
- **Screen Colors SVG keeps opaque layers opaque.** Covered artwork stays covered, and moved layers keep their position on portrait paper.
- **SVG line weights stay the same across displays.** Exporting Golden Spiral and other figures on a high-density screen no longer thickens their strokes.
- **Hyperbolic Tiling keeps its boundary color in SVG.** When the chosen polygon settings leave only a circle, the screen and export now use the same palette color.
- **Monochrome SVG describes its black strokes and fills.** The Vector pane no longer says that filled shapes are removed.
- **Resolve color tables use their declared input range.** Imported .cube files with a custom range now map shadows and highlights as intended.
- **A second touch leaves the dragged gradient stop under your finger.** Moving or lifting the second finger preserves the first drag.
- **The timeline’s arrow keys no longer turn the camera.** Seeking with the arrow keys or Home keeps playback running.
- **The timeline slider reads the current duration.** Screen readers get precise times while paused and updates at whole-percent intervals during playback.
- **A refused keyframe move keeps focus on the same row.** The screen reader reports the actual position when a keyboard reorder cannot move the row.
- **Show control brings the suggested input into focus.** The first-visit guide opens folded sections for keyboard and touch input and respects reduced motion.

© 2026 [7th Frontier, Inc.](https://www.7thfrontier.com/) All Rights Reserved.
