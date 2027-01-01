Command-line renders refuse an unknown fractal type · 2026-12-31

- Command-line renders now report an unknown fractal type instead of producing the wrong picture.
- Check large files, including the changelog, for leftover merge markers.
- Select tests that read a renamed file's old path or a removed page element.
- Stop the landing and verification tests if their scratch clone fails.
- Verify that the pre-push hook refuses non-fast-forward pushes.
- Run stored-picture checks when drawing code changes in shared fractal sections.
- Require a fresh export walk before marking the nightly full run clean.
- Use the final shell test tally when checking evidence for a release.
- Skip render sweeps for comment-only edits to drawing files.
- **A running gate keeps its browser lock.** When no Chrome had run for 15 minutes, the gate's first browser test could take the lock over and leave the rest of the gate without one. The lock now lasts as long as the gate itself.
- **`browser-lock.mjs live-probe stop` ends only your own probe.** It refuses to stop another agent's probe and names its holder; `REACTOR_LOCK_RELEASE_FORCE=1` stops it anyway. A notice that a probe gave way is kept for the agent it belongs to.

© 2026 [7th Frontier, Inc.](https://www.7thfrontier.com/) All Rights Reserved.
