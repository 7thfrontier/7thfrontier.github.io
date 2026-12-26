Command-line renders use the app's workers and show its warnings, and share links keep exact colors · 2026-12-26

- **Command-line renders** start the app's geometry and CPU fractal workers, as the app does, instead of running on the main thread because the page was opened from a file.
- **Command-line renders** print each warning the app logs to standard error, so a problem during a render is visible. A warning does not change the exit code.
- **Share links** keep a scene's color offset, phase, repeat and warp at full precision, so a link renders exactly like the project it came from. A link for such a scene is up to about 60 characters longer.

© 2026 [7th Frontier, Inc.](https://www.7thfrontier.com/) All Rights Reserved.
