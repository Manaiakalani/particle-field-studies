<div align="center">
  <img src="assets/logo.svg" alt="Particle Field Studies logo" width="96" />
  <h1>Particle Field Studies</h1>
  <p><strong>Two pointer-reactive Canvas 2D particle studies in one dependency-free HTML file.</strong></p>
  <p>
    <a href="./LICENSE"><img src="https://img.shields.io/badge/license-MIT-2865e8" alt="MIT license" /></a>
    <img src="https://img.shields.io/badge/built%20with-Canvas%202D-e85d55" alt="Built with Canvas 2D" />
    <img src="https://img.shields.io/badge/dependencies-none-e3aa32" alt="No dependencies" />
  </p>
  <p>
    <a href="#demos">Demos</a> ·
    <a href="#run-locally">Run locally</a> ·
    <a href="#features">Features</a> ·
    <a href="#license">License</a>
  </p>
  <img src="assets/hero.png" alt="Particle Field Studies page showing the fluid field study" width="800" />
</div>

Two self-contained experiments in pointer-reactive particles, built with plain HTML, CSS, and Canvas 2D. Everything lives in one `index.html`: no dependencies, no build step, and no network requests.

## Demos

- **Fluid field**: a loose, colorful cloud of 310 particles (150 on small screens) that gathers and disperses around the pointer. Particles drift on their own, then get pushed by a soft ring-and-core pulse that eases in and out as the pointer moves or is pressed.
- **Antigravity field**: a denser constellation arranged on a spacing grid (up to 900 points), with layered ambient motion and a cursor-driven ripple. The Antigravity-inspired demo is an independent Canvas 2D approximation. It does not use Antigravity's source code or require Three.js.

Both fields use blue, vermilion, and marigold palettes on a warm paper background, with the page copy, captions, and footer describing each study.

<p align="center">
  <img src="assets/antigravity-field.png" alt="The Antigravity field variation with its cursor-driven ripple" width="800" />
</p>

## Run locally

Open [`index.html`](./index.html) in a browser. There are no dependencies, build steps, or network requests.

To serve it over HTTP instead:

```bash
python3 -m http.server 8000
# then open http://localhost:8000/
```

## Features

- **Pointer and touch input**: `pointermove`, `pointerdown`, `pointerleave`, and `pointercancel` events drive both canvases, so mouse, pen, and touch work.
- **Performance-aware rendering**: each canvas resizes to its stage with `ResizeObserver`, caps particle counts on narrow screens (`max-width: 700px`), and stops its `requestAnimationFrame` loop when the stage scrolls out of view or the tab is hidden.
- **Reduced motion**: when `prefers-reduced-motion: reduce` matches, both studies stop animating, clear the pointer strength, and draw a single still frame. The media query is watched live, so toggling the OS setting updates the page without a reload.
- **Accessible structure**: semantic `header`/`main`/`section`/`footer` landmarks, labelled sections, and canvases marked `aria-hidden` because they are decorative.
- **No external assets**: fonts use the system stack (`Avenir Next`, `Avenir`, `Segoe UI`, sans-serif) and every color is defined inline.

## Project structure

```
.
├── assets/      # Logo and README screenshots
├── index.html   # Markup, CSS, and both Canvas 2D studies
├── LICENSE      # MIT license
└── README.md
```

Inside `index.html`, each study is an IIFE that owns its own canvas, pointer state, particle array, resize handling, visibility/intersection observers, and draw loop. The two studies are independent and do not share state.

## Testing and CI

There is no automated test suite or CI workflow in this repository. The page has no build or lint command; verify changes by opening `index.html` and checking both fields with a mouse or touch device, resizing the window, scrolling each stage out of view, hiding the tab, and enabling reduced motion in the OS/browser.

## Troubleshooting and limitations

- **Nothing moves**: check whether `prefers-reduced-motion` is enabled in your OS or browser; the page intentionally renders a still frame in that mode.
- **Canvas is blank**: confirm JavaScript is enabled and that you are opening the repository's `index.html`. No network requests are needed, so a blank page is not a CDN or font issue.
- **Pointer effects stop near the edges**: the effect follows pointer coordinates inside each canvas and eases back to rest on `pointerleave`; leaving the stage intentionally settles the field.
- **Scope**: this is a visual study, not a configurable library. Particle counts, colors, and motion constants are inline in `index.html`.

## Contributing

Issues and pull requests are welcome. There is no build step. Open `index.html`, make your change, and check both studies with mouse and touch.

## License

MIT. See [LICENSE](./LICENSE).
