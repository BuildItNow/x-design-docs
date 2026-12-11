# AGENTS.md — github-docs

Repository documentation site for the x-design toolchain. This file is for **AI agents working here**:
what the repo is, its conventions, and the pitfalls that make its output wrong. User-facing documentation
lives in `README.md` and `docs/`; this file does not repeat it.

---

## 1. What this repository is

A hand-written documentation site: Markdown reference pages plus standalone HTML pages, with no build
pipeline and no test suite. GitHub renders the Markdown directly and serves the HTML as-is, so whatever
is committed is what a reader sees.

| Path | Nature |
|---|---|
| `docs/<topic>/<page>.md` | Reference pages, one subject per file |
| `demos/<name>.html` | Standalone interactive pages; must work from `file://` **and** from GitHub Pages |
| `assets/<demo>/` | One directory per demo: `<NN>-<slug>.jpg` frames in call order, plus the assembled GIF |
| `assets/models/` | GLB artifacts the pages actually load, mirroring the converter's directory structure |

This repository is **not** part of the x-design pnpm workspace. It has no package.json on purpose: adding
one would imply a build step that nothing here needs.

---

## 2. Non-negotiable rules

### Every claim comes from a real run

Any screenshot, GIF, command output or measurement in this repo must come from an actual run of the tool
being documented. When writing an example, use a value a tool actually returned. If a number is
illustrative rather than measured, say so in the sentence.

### Judge from tool returns, not from claims

When documenting what happened, cite the return value that proves it — a summary line, a file listing, an
error message. A sentence saying "it worked" with no quoted evidence is not acceptable here.

### Keep one subject in one file

Per-tool detail belongs to that tool's page; `README.md` keeps the overview and the links. Do not fork a
second copy of an explanation — cross-reference instead, and refer to tools by their **full name**.

---

## 3. Asset conventions

```
assets/<demo>/
├── <NN>-<slug>.jpg    Frames, named in call order so alphabetical == chronological
└── <demo>.gif         Assembled from the frames (acting demos only)
```

- Frames are written **by the tool call they show**: pass the output path in that same call, so the image
  and the tool log cannot disagree. There is no separate screen recorder.
- Scratch output goes to a temp directory, never into the repo.

### Relative paths depend on document depth

A page lives at `docs/<topic>/<page>.md`, i.e. **two** levels below the repo root, so it references
`../../assets/...` and `../../README.md`. The README itself uses `assets/...`. Getting this wrong yields links
that look plausible and resolve to nothing, which is exactly how a broken reference survives here — there is
no CI to catch it. Check both render whenever a file moves.

### Model artifacts

```
assets/models/<md5(design id)>/
├── plan.json                 { id, name } — id is the directory name itself
└── <md5(meshId)>/
    ├── 3d.glb                geometry
    ├── 2d.png                plan-view symbol
    └── model.json            { id, name, "3d", "2d" } — display names exist only here
```

- **The structure is not ours to change.** It is what the converter writes and what the viewer and the
  demo's generated catalog read by literal path (`<md5(did)>/<md5(meshId)>/3d.glb`). Copying from
  `database/assets/models` therefore keeps every name as-is; display names live only in the json, so a
  rename never touches a path.
- **Only copy what a page loads.** The source library holds every model of a design (22 for the current
  plan); a repo page needs the handful its catalog references. Copying the rest makes the repository large
  without making any page work better.
- **`3d.glb` is copied byte-for-byte; `2d.png` is resized.** Geometry is left exactly as the converter
  wrote it — its embedded textures are already JPEG and its size is mesh data, so there is nothing to fix
  without changing the model itself. The symbols are different: they arrive as 2000–3000 px unoptimized RGBA,
  while the viewer shows them at panel width (`#symbol img { max-width: 100% }`, measured 318 px) with
  `image-rendering: pixelated`. Keeping full resolution stores pixels no display ever shows. The two
  oversized symbols here were resized to a 1024 px long side (Retina-safe at that panel width), cutting the
  symbol set from ~19 MB to 2.3 MB with no visible difference at the rendered size — verified by compositing
  the candidates through the same 318 px fit plus 3x nearest upscale and comparing them, not by trusting a
  byte count. Symbols already under that size are left untouched.
- **Resize only; never change the format or the name.** `2d.png` stays PNG with its alpha channel (colour
  type 6, verified: transparent-pixel rate identical before and after) and keeps its file name, because
  `model.json`'s `"2d"` field is a literal and the triple's names are fixed by convention. WebP measured
  smaller again but renames the artifact and breaks that contract for no visible gain here.
- **Fix oversized artifacts in the converter, not here.** If symbols keep arriving huge, resize them in
  `mesh-convert` so every consumer gets the small version; a copy resized only inside this repository is a
  divergence to record, not a pattern to repeat silently.
- **These are third-party geometry.** They come from a converted vendor catalog, so treat publishing them
  as a licensing question, not a packaging one — see `packages/demos/AGENTS.md` in the source repo.

---

## 4. Editing conventions

- Markdown style follows the existing pages: `---` between sections, tables over prose for comparisons,
  fenced blocks tagged `bash` / `jsonc` / `js` / `text`.
- Mixed CN/EN is expected: site labels stay Chinese, prose stays English.
- No trailing whitespace, no stray blank line at EOF.
- Commit message style: `# <module> - <summary>: <details>`.

---

## 5. Verification before committing

There is **no CI and no test suite** here; local checks are the only line of defense.

```bash
# every asset path referenced from README *and* the doc pages must exist on disk
# (the `grep -v '\.\.\.'` step drops placeholder spellings like `assets/...`, which are prose examples
#  of how to write a link, not links themselves)
grep -ohE 'assets/[A-Za-z0-9_./-]+' README.md docs/*/*.md assets/README.md 2>/dev/null \
  | grep -v '\.\.\.' | sort -u | while read -r f; do [ -e "$f" ] || echo "MISSING $f"; done

# code fences must balance — an unbalanced fence silently swallows the rest of a section
grep -cE '^```' README.md docs/*/*.md 2>/dev/null   # every count must be even

# HTML pages must not depend on a dev server or an absolute path
grep -n '127\.0\.0\.1\|localhost\|/Users/' demos/*.html   # must report nothing

# every relative markdown/html link target must resolve, from the depth of the file containing it.
# this is the check that catches `../README.md` written in a page two levels down — plausible, and dead
for f in README.md docs/*/*.md; do
  grep -ohE '\]\(([^)]+)\)' "$f" | sed 's/](//;s/)//' | while read -r l; do
    case "$l" in http*|'') continue ;; esac
    ( cd "$(dirname "$f")" && [ -e "$l" ] || echo "DEAD $f -> $l" )
  done
done
for f in demos/*.html; do
  grep -ohE 'href="[^"]+"' "$f" | sed 's/href="//;s/"//' | while read -r l; do
    case "$l" in http*|'#'*) continue ;; esac
    ( cd demos && [ -e "$l" ] || echo "DEAD $f -> $l" )
  done
done

git add -A && git diff --cached --check; echo "ws=$?"   # must be ws=0
```

Use plain `grep` plus `[ -e ]` for asset-path checks — a complex `sed` pipeline produces false-positive
broken reports. Placeholder spellings (`assets/...`) must be filtered out: prose that explains the link
convention otherwise reads as a broken reference, which is exactly the noise that makes a check untrusted.
Links inside fenced code blocks are placeholders too (`href="/path/cpq-demo.css"` in a documented embed snippet
is not a link) — resolve only what sits outside fences.
If no check covers a change, **say so** rather than implying it was verified.

---

## 6. Pitfalls

1. **Do not link the deleted-or-not-yet-written page.** Grep for the path before adding a link; an
   unreachable page and a dead link look identical on GitHub until someone clicks it.
2. **`.DS_Store` is gitignored**; if one shows up in `git status`, it was tracked before the ignore rule
   and needs `git rm --cached`.
3. **A demo page that only works through a dev server is broken.** Verify with `file://` as well as over
   HTTP, since GitHub Pages serves files without any of the dev-server plumbing.
4. **Built bundles are exempt from whitespace checks, on purpose.** `.gitattributes` marks
   `demos/**/cpq-demo.{js,css}` as generated (`-whitespace`): a minified three.js bundle carries trailing spaces
   inside its GLSL shader strings, and stripping them would change the artifact that was copied from the build.
   Source files are still checked — verify by probing one if you doubt it.
5. **Model assets are licence-restricted.** `assets/LICENSE.md` limits everything under `assets/models/` to
   demonstrating and evaluating the demo, with no commercial use; they are derived from a third party's product
   catalogue, so this repo cannot grant open terms. Keep the notice beside them when copying.
