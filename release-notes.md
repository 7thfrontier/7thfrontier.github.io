Open and Save protect unsaved work, layers keep their own colors, and deep zoom colors stay steady · 2026-12-17

- **Dialog buttons.** Warnings let clicks reach the open dialog. Update controls wait until it closes.
- **Flame Studio.** Undo and Redo now restore transform edits in both new and imported flames.
- **Imported flames.** External .flame files now use flam3 variation formulas and keep their colors at zero vibrancy. The import notice lists unknown numeric attributes. Existing projects keep their original look.
- **Layer Undo.** Undoing an edit on another layer keeps your custom Fractal Flame transforms in the picture and the saved project.
- **Opening projects.** Open, Open Recent and Load Project now ask before discarding unsaved changes and clearing Undo.
- **Saving during playback.** Recovery keeps the view from before playback. Pause the timeline to save the current frame as a project.
- **Save.** If another tab or program has changed the project file, Save now warns you to use Save As instead of overwriting those changes.
- **Undo.** A data seed that finishes loading after Undo can no longer replace the restored seed in saved projects and keyframes.
- **Project gradients.** Saving another gradient in a second tab no longer removes a project’s own colors from layers and keyframes.
- **Layer colors.** Saving a project and recovering a session now keep a layer’s color table even when the selected layer has it turned off.
- **Open.** Starting a new document cancels pending file opens so a late read cannot overwrite another project on the next Save.
- **Deep zoom.** Colors no longer jump by one step when you zoom in.
- **Phoenix.** Angle and Trap keep their interior colors past 10¹³× zoom.
- **Multibrot.** Distance Estimate follows the selected power on both WebGL and WebGPU.
- **Normal Map.** Orbit traps keep their interior tint in deep zoom.
- **Flame variations.** Saved and random flames that use Tangent or Arch will look different because previously dropped points now appear.
- **Flame import.** Möbius, Perspective and complex power now keep explicit zero coefficients.
- **Normal Map.** Fine details keep their relief as you zoom in.
- **Bookmarks.** Saving or deleting a view keeps changes already saved in another tab.
- **Bookmarks.** If the browser cannot delete a bookmark, the screen reader now announces the failure.
- **Updates.** Reload and What’s New open the latest release even if two updates arrive while the tab stays open.
- **Palettes.** Edits keep palettes saved in another tab. Confirming a deletion leaves a newer replacement intact.
- **Catalog.** The star matches the saved Favorites count when the browser refuses a change.
- **Seed links** update both seed fields, Layer Studio shows the selected pattern immediately, and the flame import count and fractal descriptions display correctly.
- **Touch screens.** The canvas hides mouse instructions when touch is the primary input.

© 2026 [7th Frontier, Inc.](https://www.7thfrontier.com/) All Rights Reserved.
