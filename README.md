# Massive black hole binaries for LISA

Interactive web pages about massive black hole binaries (MBHBs) as sources for LISA, driven by IMRPhenomTHM waveforms computed with [phenomxpy](https://pypi.org/project/phenomxpy/).

**Live site: [perretjules.com/mbhb](https://perretjules.com/mbhb/)**

| Page | Content |
|---|---|
| [`index.html`](https://perretjules.com/mbhb/) | Main page: ray-traced binary, spacetime grid, LISA arm deformation, waveform, characteristic strain and SNR, science text. |
| [`zoom.html`](https://perretjules.com/mbhb/zoom.html) | Zoom from the binary's wave field into a lattice of free test masses (TT-gauge deformation). |
| [`sky.html`](https://perretjules.com/mbhb/sky.html) | LISA time- and frequency-dependent TDI response, sky SNR map, and animated pre-merger sky localization with the eight degenerate sky modes. |

## Layout

```
docs/             the static site (served by GitHub Pages from main:/docs)
  index.html      main page
  zoom.html       3D test-mass lattice
  sky.html        sky response and localization
  data/           precomputed waveform data (generated, do not edit)
scripts/          phenomxpy scripts that generate docs/data/
requirements.txt  Python dependencies for the scripts
```

## View locally

The pages are plain static HTML; they load three.js, MathJax and fonts from CDNs.

```
python3 -m http.server -d docs 8000
```

then open <http://localhost:8000>. Opening `docs/index.html` directly in a browser also works.

## Regenerate the data

- `docs/data/thm_data.js`: time-domain IMRPhenomTHM modes and orientation-averaged h_c(f) on a (q, χ) grid, from `scripts/gen_thm.py`.
- `docs/data/thm_fdmodes.js`: frequency-domain modes and t(f) on the same grid, from `scripts/gen_fd.py`.

```
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python scripts/gen_thm.py
.venv/bin/python scripts/gen_fd.py
```
