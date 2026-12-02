Video exports keep every frame, and an edited project file gives one clear error · 2026-12-02

- **An edited project file gives one clear error when opened.** If a saved .aeon project was changed outside the app, Reactor shows the specific "modified outside the app" message without adding a second generic "Could not open that project file" message.
- **A video export no longer drops a frame where the browser cannot encode WebM frames directly.** In that fallback, a frame that reached the recorder just after its time slot was lost; the recorder now waits for each frame to be written before it moves on.

© 2026 [7th Frontier, Inc.](https://www.7thfrontier.com/) All Rights Reserved.
