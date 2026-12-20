# gh-render

A 3D renderer that runs inside GitHub Actions, on runners with no GPU. It draws your public
repositories and the languages they're written in as a ray-traced graph, clustered with
spectral clustering, and writes an animated AVIF for your profile README. The same renderer,
compiled to WebAssembly, can also publish an interactive WebGPU version to GitHub Pages.

<a href="https://rdesh.xyz/rohand2290/">
<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="https://github.com/rohand2290/rohand2290/raw/main/assets/code-graph-3d-still.svg">
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/rohand2290/rohand2290/raw/main/assets/code-graph-3d-dark.avif">
  <img src="https://github.com/rohand2290/rohand2290/raw/main/assets/code-graph-3d-light.avif" width="100%" alt="Animated 3D graph of a GitHub user's projects, linked to the languages they are written in and grouped into spectral clusters">
</picture>
</a>

<sub>The output for <a href="https://github.com/rohand2290">@rohand2290</a>, rendered weekly by this action. Click it for the interactive version.</sub>

## What it does

1. **Data and maths (Python + numpy).** Fetches your public repos and their language byte
   counts and builds a weighted bipartite graph of repos and languages. It clusters the graph
   with regularized spectral clustering, choosing the number of clusters k by eigengap and
   running k-means++ on the Laplacian eigenvectors. It lays the graph out in 3D: a force
   simulation seeded from the spectral embedding, rotated onto its principal axes. Inputs are
   coarsened, so ordinary pushes don't change the layout.
2. **Rendering (Rust + wgpu on Mesa lavapipe).** Nodes are ray-traced impostors (spheres for
   repos, cubes for languages). Each cluster sits in a ray-marched metaball "cell", and depth of
   field is a post pass. Everything renders at 2× and is downsampled in linear light. On a
   runner, wgpu uses lavapipe, Mesa's software Vulkan driver, so no GPU is needed.
3. **The story.** The graph grows in the order the projects were created, with a year counter.
   Then the camera tours each cluster, with its title and language labels, and returns. Labels
   are placed greedily so they don't collide, and they stay in their spot from frame to frame.
4. **Output.** Each frame is composited into a card (header, labels, legend, footer) and piped
   to ffmpeg's AV1 encoder. At 24 fps and 1200 px the result is about 1.3 MB. There is also a
   still SVG for people who prefer reduced motion.

## Use it

```yaml
# .github/workflows/code-graph.yml in your profile repo (<you>/<you>)
name: code graph
on:
  schedule: [{ cron: "17 6 * * 1" }]   # weekly
  workflow_dispatch:

permissions:
  contents: write

jobs:
  render:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: rohand2290/gh-render@v1
        with:
          config: code-graph.json   # optional, see below
      - run: |
          git config user.name "github-actions[bot]"
          git config user.email "41898282+github-actions[bot]@users.noreply.github.com"
          git add assets
          git diff --cached --quiet || { git commit -m "Update code graph" && git push; }
```

Then add the image to your README:

```html
<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/code-graph-3d-still.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/code-graph-3d-dark.avif">
  <img src="assets/code-graph-3d-light.avif" width="100%" alt="3D graph of my projects and their languages">
</picture>
```

Keep the reduced-motion source first, and don't mention the colour scheme in it. GitHub
rewrites the whole media query of any `<source>` that mentions `prefers-color-scheme` to follow
the viewer's GitHub theme, so a combined query like `(prefers-reduced-motion: reduce) and
(prefers-color-scheme: dark)` matches everyone using the dark theme. The still SVG switches
between dark and light by itself.

### Inputs

| input | default | |
|---|---|---|
| `graph` | none | a graph JSON you built yourself; the action then only renders it (see below) |
| `user` | repo owner | whose public repos to draw |
| `config` | none | JSON file choosing featured / merged / extra / hidden repos |
| `output` | `assets` | where the images, graph JSON and render stamp go |
| `fps` | `24` | frames per second |
| `scale` | `1.5` | 1 = an 800 px wide card, 1.5 = 1200 px; render time grows with its square |
| `quality` | `32` | AV1 CRF: lower is better and bigger |
| `footer` | a credit line | the card's last line of text |
| `site` | none | also build the interactive page into this directory |

The output `rendered` is `true` when the images were redrawn. The action skips the render
(minutes of software rendering) whenever the graph, the renderer and these settings are
unchanged.

### Config

```json
{
  "featured": { "my-repo": "My Repo", "other-thing": "other-thing" },
  "merge":    { "My App": ["my-app-frontend", "my-app-backend"] },
  "extra":    ["some-org/repo-you-contributed-to"],
  "hide":     ["old-tutorial", "fork-i-never-touched"]
}
```

Featured repos get large labelled nodes. Without `featured`, the 10 repos with the most code are
featured (`auto_feature` sets how many). Private repos are always skipped.

### Bring your own graph

The action has two halves: `codegraph/codegraph.py` turns a GitHub profile into a graph JSON,
and the renderer draws that JSON. To keep the graph logic in your own repo, run your copy of
the script (or anything that writes the same format) first and pass its output as `graph`:

```yaml
- run: python scripts/codegraph.py ${{ github.repository_owner }} assets/code-graph-3d.json --config code-graph.json
  env:
    GITHUB_TOKEN: ${{ github.token }}
- uses: rohand2290/gh-render@v1
  with:
    graph: assets/code-graph-3d.json
```

The JSON carries a `format` number. The renderer refuses a format it does not know, so if
gh-render changes the format, the build fails with a message instead of drawing something
wrong; update your script to match.

### The interactive page

Set `site: _site` and deploy that directory with `actions/upload-pages-artifact` and
`actions/deploy-pages`, in a job with `pages: write` and `id-token: write`. The page runs on
WebGPU and falls back to WebGL2, then to the still picture. You can drag to orbit, scroll to
zoom, click a cluster in the legend to fly to it, and click a repo to open it.

## Run it locally

```sh
python3 codegraph/codegraph.py <user> out/code-graph-3d.json [--config code-graph.json]
cargo run --release -- out/code-graph-3d.json out [--fps 24] [--scale 1.5] [--dump frames/]
./build-site.sh out site/          # needs the wasm32 target and wasm-bindgen-cli
```

You need Python with numpy, a Rust toolchain, and ffmpeg built with an AV1 encoder (SVT-AV1 or
libaom). Locally wgpu uses your real GPU; set `WGPU_BACKEND=vulkan` with Mesa installed to
render the way CI does.

## Costs and caveats

- **Render time.** Software rendering is slow. At the defaults (24 fps, 1200 px, both themes)
  a full render takes about 25 minutes on a standard runner. It only runs when something
  changed, and `scale: 1` with `fps: 15` brings it to a few minutes.
- **Browser support.** Animated AVIF plays in Chrome, Firefox 113+ and Safari 16.4+. The
  labels are drawn into the frames on purpose: an animated image inside an SVG, with SVG labels
  on top, tears and drifts in Safari.

## Licence

MIT. The bundled JetBrains Mono font is under the SIL Open Font License 1.1.
