<p align="center">
  <a href="docs/README.es.md">Español</a> · <strong>English</strong> · <a href="docs/README.zh.md">简体中文</a> · <a href="docs/README.ja.md">日本語</a> · <a href="docs/README.ko.md">한국어</a> · <a href="docs/README.hi.md">हिन्दी</a> · <a href="docs/README.ru.md">Русский</a> · <a href="docs/README.fr.md">Français</a> · <a href="docs/README.de.md">Deutsch</a> · <a href="docs/README.tr.md">Türkçe</a> · <a href="docs/README.pt.md">Português</a>
</p>

<a href="https://yakotoshi.github.io/radeon-7800-xt-3d/?lang=en"><img src="cover.en.png" width="100%" alt="AMD Radeon RX 7800 XT · Interactive 3D teardown"></a>

<p align="center">
  <strong><a href="https://yakotoshi.github.io/radeon-7800-xt-3d/?lang=en">Open 3D model</a></strong> · <a href="https://github.com/yakotoshi/radeon-7800-xt-3d/raw/refs/heads/main/index.html">Download HTML</a> · <a href="#controls">Controls</a> · <a href="#sources">Sources</a>
</p>

## What’s under the fans?

Lift off the shroud and heatsink to find the Navi 32 GPU surrounded by eight memory chips. Flip the board and zoom in on the tiny capacitors directly behind the GPU.

Select, remove and rotate any of the **2,133 parts**. Each part comes with a short explanation and a deeper look under “How it works”.

<a href="https://yakotoshi.github.io/radeon-7800-xt-3d/?lang=en&amp;view=exploded"><picture><source media="(prefers-reduced-motion: reduce)" srcset="explore.png"><img src="teardown.webp" width="100%" alt="Exploded view, GPU and components on the back of the PCB"></picture></a>

### Try it in a minute

1. Select **Start tour**. The silent tour lasts 2 minutes and 17 seconds.
2. Pause around [**0:42**](https://yakotoshi.github.io/radeon-7800-xt-3d/?lang=en&t=42) as the heatsink lifts off.
3. Open **Parts** and search for [**0408**](https://yakotoshi.github.io/radeon-7800-xt-3d/?lang=en&t=42&part=0408). Select the ceramic capacitor to zoom in.
4. Choose **Detach**. A dotted line shows where the part belongs. Use **Isolate** to see its contacts up close.
5. Select **Resume**. The capacitor goes back in place and the heatsink continues moving from the same point.

<a id="controls"></a>
## Controls

| Action | Phone | Desktop |
| --- | --- | --- |
| Rotate | Drag with one finger | Left-drag or use the arrow keys |
| Zoom | Pinch or spread | Scroll over the area |
| Pan | Drag with two fingers | Right-drag or middle-drag |
| Roll | Twist two fingers | Shift + drag or Q / E |
| Focus a part | Double-tap | Double-click or F |
| Flip the card | Flip button | B |
| Fit to view | Frame button | Home |

### Getting started

Open the model in a WebGL browser on your phone or computer. Use the globe to change the language. On desktop you can also download and open `index.html` offline.

The scene, geometry, explanations, all 11 languages, [Three.js](https://threejs.org/) and [Manrope](https://github.com/sharanda/manrope) are included in one HTML file, along with the library and font licenses. No build or server is required.

<a id="sources"></a>
## Model accuracy

Based on the **Radeon RX 7800 XT Made by AMD** reference design. Both sides of the board, the cooler and the fasteners were reconstructed from photographs. Dimensions, hidden surfaces, traces and some small components are approximate. Part notes flag unconfirmed ratings and circuit functions.

Even soldered parts can be removed virtually. This educational model shows how the card works. For repair procedures, consult the documentation for your exact board.

- Reference card specifications — [AMD](https://www.amd.com/en/products/graphics/desktops/radeon/7000-series/amd-radeon-rx-7800-xt.html)
- PCB and power delivery — [Igor’sLAB](https://www.igorslab.de/en/radeon-rx-7800xtx-and-rx-7700xt-review/4/)
- Cooling system — [Igor’sLAB](https://www.igorslab.de/en/radeon-rx-7800xtx-and-rx-7700xt-review/5/)
- Teardown photographs — [TechPowerUp](https://www.techpowerup.com/review/amd-radeon-rx-7800-xt/3.html) · [Hardware Busters](https://hwbusters.com/gpu/amd-radeon-rx-7800-xt-rx-7700-xt-performance-power-analysis-noise-output/5/)
- Exterior, ports and dimensions — [LanOC](https://lanoc.org/review/video-cards/amd-radeon-rx-7800-xt?start=2)
