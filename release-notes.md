Ammann-Beenker no longer turns black, Lenia draws faster, and print exports keep their size · 2026-12-16

- **Ammann-Beenker no longer turns black.** In a large or high-resolution window its glow could overload the graphics card, freeze the page for a second and leave an empty canvas. The whole tiling now shares one glow.
- **Pinwheel, Hyperbolic Tiling and Penrose P1, P2 and P3 draw at every Detail.** At the highest Detail they could freeze a large or high-resolution window, Pinwheel for over half a minute, and leave it black. When a picture would need thousands of separate glows, the whole figure now shares one. The default pictures are unchanged while Fill is off.
- **Lenia draws a new field faster** when you change its grid, seed or kernel radius. The simulation keeps the same steps and cell values.
- **Cassini Ovals have no gaps.** The curves now meet at the center of the figure eight and at both ends of each smaller oval.
- **Oversized projects keep the previous save.** Save, Save As and download show the project size and what to shorten when a file would exceed the 10 MB opening limit.
- **Every Inspector tab works on a phone during the first visit.** The Getting started guide and its small progress button no longer cover the open Inspector, and both return when you close it.
- **Slider bars match their knobs.** After you pick a figure or a fractal, or load a saved state, the colored part of every slider ends at its knob instead of at the previous value.
- **PNG exports keep the selected print size.** Export replaces any density supplied by the encoder with the selected DPI.
- **Metric print sizes survive reopening.** Projects and share links keep physical dimensions in the selected unit, including A4 in millimetres.
- **Small prints keep their shape.** When a side needs the 64-pixel minimum, export raises the density on both axes to preserve the requested print size.
- **Screen Colors warns when SVG drops Glow.** The Vector pane shows the notice before export.
- **The 7.13.0 notes said too much about WebM.** They said WebM video that Reactor encodes itself records everything needed to reopen the piece. It carries a short summary only, so save the .aeon project to reopen an animation.
- **Deep zoom repairs itself on the graphics card at every window width.** At most widths the repair of badly computed areas failed, and Reactor drew the picture again more slowly on the processor.

© 2026 [7th Frontier, Inc.](https://www.7thfrontier.com/) All Rights Reserved.
