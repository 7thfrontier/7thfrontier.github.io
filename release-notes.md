Saved work is kept, and exports name what is missing · 2027-01-02

- **Saving a new palette with a name you already use now keeps both palettes.** Undo restores saved colors after an edit, and deleting a palette updates keyframes that used it.
- **Saved settings survive reopening.** Projects and recovered sessions keep imported color tables even when switched off, when space allows. Shared star polyhedra keep the Fill faces setting. The 2D and 3D editors warn and skip edits longer than 4,096 characters.
- **Opening a bookmark or dropped PNG asks before replacing unsaved work.** Gallery and bookmark saves tell you how many layers they leave out. Gallery and Save State keep a single layer’s position, opacity, blend and transparent background.
- **Undo keeps your Fractal Flame edits when you switch back.** You can now undo a setting on another fractal type without losing the flame you edited.
- **PNG sequences report missing frames.** A slow render can no longer save an unfinished picture as a completed frame. The sequence pauses while the tab is hidden.
- **Projects warn about missing palettes.** When saved colors are unavailable, the warning names the missing palette.
- **Cancel stops layered GPU exports between tiles.** You can also see which tile is rendering.
- **Command-line exports** now flag solid frames and stills across raster formats, explain the 4 GiB ZIP limit and suggest a longer wait when a render times out.
- **Slider values.** Screen readers now get the value shown beside the slider on each key press.
- **Command palette.** Geometry now shows Save bookmark, Toggle Julia morph animation and both zoom history commands as unavailable.
- Report the number of version stamps updated when a file contains several stamps.
- Distinguish version reservation errors from an existing claim.
- Avoid false merge guard test failures when a reader stops early.
- Keep the browser lock until Chrome has exited, and keep the cooldown after a dead hold is cleared.
- Refuse a second browser run while a gate or an investigation holds the browser lock.
- Give the test queue and the browser lock one answer on whether a run is alive.
- Report browser lock failures and recheck queued gates before starting a probe.

© 2026 [7th Frontier, Inc.](https://www.7thfrontier.com/) All Rights Reserved.
