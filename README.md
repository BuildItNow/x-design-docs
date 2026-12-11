# github-docs

Documentation site for the x-design toolchain: Markdown reference pages under `docs/`, interactive
pages under `demos/`, and the images/GIFs both of them include under `assets/`.

Nothing here is a build output — every page is written by hand and renders as-is on GitHub.

## Layout

| Path | Nature |
|---|---|
| `docs/<topic>/<page>.md` | Markdown reference pages; one subject per file. GitHub renders them in place |
| `demos/<name>.html` | Standalone interactive pages, no build step, openable straight from the file system |
| `assets/<demo>/` | One directory per demo: frames named `<NN>-<slug>.jpg` in call order, plus the assembled GIF |
| `assets/models/<md5(design id)>/<md5(meshId)>/` | The GLB artifacts the pages load — `3d.glb` + `2d.png` + `model.json`, same layout the converter writes |
| `.agents/AGENTS.md` | Conventions for AI agents working here; not user-facing documentation |

## Adding a page

- A **document** goes in `docs/<topic>/<page>.md`. Because it sits two levels below the repo root, links from
  there are `../../assets/...` and `../../README.md`, while this README uses `assets/...`. Getting this wrong
  yields links that resolve to nothing, so check both after adding a page.
- An **interactive page** goes in `demos/<name>.html` and must work with no server: these are opened as
  plain files and also served by GitHub Pages. Never reference an absolute path or a dev-server port.
- Asset links are relative to the file that contains them, which is why a doc page writes two levels up
  (see above) while this README writes one.
- Link the new page from this README, otherwise it is unreachable.

## Model assets

Pages that render 3D load them from `assets/models/`, which mirrors the converter's structure exactly:
one directory per design (md5 of the design id), one subdirectory per model (md5 of the mesh id), each holding
`3d.glb`, `2d.png` and `model.json`. Only the models a page actually references are copied here — not the
whole source library. Display names live only inside the json files, never in a path.

## Pages

| Page | Subject |
|---|---|
| [docs/cpq-demo/cpq-demo.md](docs/cpq-demo/cpq-demo.md) | The CPQ configurator demo: what it does, its embed contract, which model assets it loads |
| [demos/index.html](demos/index.html) | Section index for the interactive pages |

## Status

The model assets the CPQ demo loads are in place under `assets/models/`; the interactive demo pages are not
written yet.
