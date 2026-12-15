# Lily Point-Lines

Single-file WebGL animations of flowers rendered entirely with thousands of tiny points and thin lines against a black background.

Built with native HTML, CSS, JavaScript, and WebGL, without external libraries or a build process.

## Outputs

### `lily.html`

Three blooming lilies, a wilted lily, a bud, and leaves, surrounded by a sunflower, red and coral anemones, pink and white cosmos, lavender spikes, a cream plume, and eucalyptus branches.

![lily.html output](outputs/lily.png)

### `lily2.html`

A variation with two lilies, a wilted lily, a bud, and leaves, accented by a sunflower, anemones, cosmos, and a vintage paper wrap at the base.

![lily2.html output](outputs/lily2.png)

## Run It

Open `lily.html` or `lily2.html` in a modern browser with WebGL support.

No installation, dependencies, or build step is needed.

If your browser restricts certain operations when opening files directly, serve the folder locally:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000/lily.html` or `http://localhost:8000/lily2.html`.

## Controls

| Input          | Effect                                     |
| -------------- | ------------------------------------------ |
| Move the mouse | Gently rotates the whole plant             |
| Move a finger  | Rotates the plant on touch-enabled devices |
| `Space`        | Pause / resume the animation               |

## What's in the Scene

- **Blooming lilies:** Six curved petals per flower in two layers, with pink and crimson gradients, pale edges, and detailed markings.
- **Wilted lily:** Drooping petals in faded yellow-pink tones.
- **Flower bud:** A ribbed, closed bud with green and yellow color transitions.
- **Sunflower:** Yellow ray florets around an amber-brown seeded disc with a green bract collar.
- **Anemones:** Six-petaled poppy anemones with dark seeded center domes and stamens.
- **Cosmos:** Eight-petaled blooms with yellow center discs.
- **Lavender:** Tapered purple spikes with whorls of florets and fine tips.
- **Plume grass:** A cream bunny-tail plume with soft hair tips.
- **Eucalyptus:** Branching stems with rounded blue-green silver-dollar leaves.
- **Leaves and stems:** Procedurally generated from individual points.
- **Connecting lines:** Subtle lines between nearby surface points for depth.
- **Organic animation:** Slow breathing-like movement, surface ripples, and grain shimmer.

## Tweaking It

All settings and scene-generation logic live inside each HTML file.

| What                       | Where                                              |
| -------------------------- | -------------------------------------------------- |
| Randomized layout          | `_s` seed at the start of the script               |
| Flower positions and sizes | `F` array inside `buildScene()`                    |
| Extra flowers              | `seeded(77123, ...)` block inside `buildScene()`   |
| Wilted flower              | `wilt` object inside `buildScene()`                |
| Bud position and size      | `bud` object inside `buildScene()`                 |
| Leaf positions and sizes   | `addLeaf()` calls inside `buildScene()`            |
| Color palette              | `C` object                                         |
| Petal shape and curvature  | `petalSurface()` and `petalOpts()`                 |
| Stamens and anthers        | `addStamens()`                                     |
| Point density              | Point counts in `addPetal()`, `addLeaf()`, `addBud()`, and `addStem()` |
| Connecting lines           | Connection-generation section inside `buildScene()` |
| Wobble and shimmer         | `flow()` in the vertex shader                      |

## Project Structure

```text
.
├── lily.html
├── lily2.html
├── outputs
│   ├── lily.png
│   └── lily2.png
├── preview.png
└── README.md
```
