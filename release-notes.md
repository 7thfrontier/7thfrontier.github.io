Save keeps to the right file, Record recovers after a failed start, and exports keep the visible layer · 2026-12-16

- **Save no longer writes over the wrong file.** If you open another project or choose Reset All while Save As finishes, the next Save writes to the opened file or asks where to save the reset artwork.
- **Open Recent opens the file you clicked,** even if another tab has reordered the list.
- **Record recovers after a failed start.** Studio recording now reports capture and codec startup errors and lets you retry without reloading. A failed fractal recording restores the previous color-flow state, and completed recordings release their captured data after creating the download.
- **A video export stops when a frame fails.** Frame-Exact and Record Video now stop at the first rejected frame and show the encoder error without saving an incomplete video.
- **Exports keep the visible layer.** Video and PNG sequence exports keep the only visible artwork when the selected layer is hidden and the frame size changes.
- **Imported color tables grade correctly.** Imported .cube color tables now use their declared range for each channel and reject invalid bounds.
- **Times-Table Circle no longer goes blank.** It shows its points when every chord ends where it starts, including at multiplier 1.

© 2026 [7th Frontier, Inc.](https://www.7thfrontier.com/) All Rights Reserved.
