Smooth export for simulations, and command-line renders that say when a picture lost detail · 2026-12-30

- **Smooth export** softens cell edges in Life-like CA, Cyclic CA, Lenia, Gray-Scott and Gierer-Meinhardt. Turn it on in Export or use `--smooth-export` for a raster image. It starts off and leaves the simulation and saved project unchanged.
- **Command-line rendering** accepts `--allow-blank` with `--state` for a picture that is meant to be one solid color.
- **Command-line renders** print the app's notices about reduced detail: capped samples, dropped layers and low memory. They appear even with `--quiet`.
- **Command-line renders** with `--state` refuse to write a picture that is one solid color, and leave the existing file untouched.

© 2026 [7th Frontier, Inc.](https://www.7thfrontier.com/) All Rights Reserved.
