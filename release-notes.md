Exports match the screen, Undo works in every editor, and Bloom and angle colors are smooth · 2026-12-29

- **Command-line rendering** accepts `--type-defaults` with a saved project. Missing attractor coefficients, center coordinates and zoom come from the selected fractal type. Explicit values, including zero, take precedence.
- **Undo after New** brings back the previous picture and its Data Seed mappings together on the first press.
- **Simulation framing** keeps the same Gray-Scott, Gierer-Meinhardt, Life and Cyclic CA patterns as 7.17.4 in every window. The picture fills the frame. Wide windows show the middle rows and tall windows show the middle columns. If the export has a different shape, it shows the center of the visible picture. By default, a simulation layered over a fractal keeps the whole composition in view.
- **Simulation exports** keep the settled preview’s cells at any output size. Cell boundaries stay sharp. Gray-Scott and Gierer-Meinhardt interpolate the field before applying color.
- **Command-line export** waits for the drawing worker and any pending layer. If a pending export times out, the error identifies the layer and stage. Direct PNG, JPEG and WebP canvas captures reject a single solid color before writing.
- **PNG sequences** keep the frames that fit when a ZIP reaches its 4 GiB limit and report how many were saved.
- **Fractal Flame** edits have their own Undo steps. Undo preserves the preceding edit even when Auto-Cycle advances the colors between clicks.
- **Unsaved work** prompts appear above the Gallery and protect pending edits, including Data Seed text. Playback alone keeps the picture clean. Edits during playback remain recoverable.
- **Recovery** checks for newer decisions from other tabs before offering a saved copy.
- **Data Seeds** keeps your mapping in the project so it travels with the file.
- **Newer projects** open with a warning. Save asks for a new name to protect settings this version cannot read.
- **Gallery cards** show the fractal or geometry icon beside the type name.
- **Bloom** fades smoothly around fine bright lines on screen and in exports. Existing pictures with Bloom may show softer halos.
- **Angle coloring and angular opacity** blend across the seam. Existing pictures can change in the last 2% of a turn and near the seam in pixel fields. Attractor pixels with several hits use the average direction.

© 2026 [7th Frontier, Inc.](https://www.7thfrontier.com/) All Rights Reserved.
