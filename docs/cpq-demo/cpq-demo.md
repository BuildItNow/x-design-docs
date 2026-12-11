# CPQ demo — modular grandstand configurator

A Configure–Price–Quote demo: a 3D scene whose configuration turns into a priced line-item quote you can
download as a PDF. The point is not the viewer — it is that changing the model changes the price and the
document.

This page documents the demo **as built**. The earlier written plan for it (`CPQ-DEMO.md` in the source
repository) proposed procedural parametric geometry; the implementation took a different route and that plan
is now stale, so trust this page and the code over it.

---

## What it does

| Capability | How it works |
|---|---|
| Product selection | Two products in the catalog: a tiered bleacher block (hero, ~48 seats/block) and a 4-abreast seat bench. Colour is a **model swap**, not a tint — these GLB materials are textured, so recolouring washes them out |
| Live geometry | Unit count per product drives placement around the chosen base layout; each added unit adds actual geometry |
| Pricing | Seat-count based: `priceConfiguration(catalog, lines)` returns a `PriceBreakdown` of `QuoteLine`s |
| Quote document | "Get quote" opens a self-contained quote page (no download at that click). Inside it, **Download PDF** saves a real `.pdf` — `renderQuotePdfBytes(breakdown, meta)` writes the file with no PDF library and no embedded font, so the bundle stays embeddable |

The PDF is written by hand rather than produced through the browser's print dialog on purpose: that dialog's
default target is whatever printer the visitor has installed, so "Save as PDF" is one buried dropdown away —
not something a button labelled *Download* can promise. There is no Print button for the same reason.

Two base layouts are offered: an arena floor plate and a football pitch. Both are real converted GLBs, not
placeholders.

---

## Demo values are marked as demo values

No real price list exists for this client, so every rate is a placeholder — stated on the quote itself:

> Indicative pricing for demonstration only — the rates shown are placeholder values and do not constitute a
> quotation.

The guarantee line reads `Structural guarantee: 5 years` with no company attribution, so it cannot imply any
specific firm's published terms.

---

## Known limitation: PDF text is Latin-script only

The quote PDF uses PDF's standard Helvetica with WinAnsi encoding — no font file is embedded, which is what keeps
the bundle small. That codepage has no Chinese/Japanese/Korean characters, so a customer name or product label in
CJK renders as **blank** (the file stays valid; the text is simply absent).

Supporting CJK is a scope item with three realistic routes, priced differently:

| Route | Cost |
|---|---|
| Embed a CJK font (`FontFile2` + Identity-H encoding + CID/width tables) | ~1–10 MB per document if subset; not shippable inside an embeddable bundle |
| Server-side PDF renderer (fonts already present on the host) | adds a backend to a project that currently has none |
| Keep quotes Latin-script | free, and what this demo does |

Raise it before scoping, not after — it changes the estimate.

---

## Embedding it

The deliverable is an embeddable bundle, because the target site is WordPress + Elementor with no build
pipeline. `pnpm build` emits (measured 2026-12-11):

```text
dist/cpq-demo.js    665.90 kB │ gzip: 174.67 kB
dist/cpq-demo.css     5.45 kB │ gzip:   1.53 kB
```

`cpq-demo.js` is an IIFE exposing a global `CPQDemo`. Both names — and the quote download name,
`quote-<reference>.pdf` — are deliberately generic: nothing the client's site loads may carry their identity,
and a branding test asserts over the built bundle to keep that true. Mount contract:

```html
<div id="cpq-app"></div>
<script src="/path/cpq-demo.js"></script>
<link rel="stylesheet" href="/path/cpq-demo.css">
<script>CPQDemo.mount(document.getElementById('cpq-app'));</script>
```

The stylesheet is imported from the embed entry on purpose, so one build emits both files and they cannot
drift apart.

---

## Model assets

The catalog loads GLBs from `assets/models/` in this repository, mirroring the converter's layout (see
`../../README.md`). Only the models this demo references are shipped — nine of them: two base-layout plates and
the seat/bleacher variants. The rest of the source library is not copied.

Two artifacts were deliberately excluded: a large grandstand whose dimensions dwarf the base plate, and an LED
screen that has a third-party club crest modelled into its mesh (a trademark problem, not an aesthetic one).

### Licence

The models are **for demonstrating and evaluating the demo only — no commercial use**. They are derived works of an
existing product catalogue, so this repository cannot grant the usual open terms: see
[`assets/LICENSE.md`](../../assets/LICENSE.md). In short — view and evaluate freely; do not ship them in a product,
rehost them, or feed them to a dataset. The demo's pricing is placeholder too (see "Demo values are marked as demo
values" above), so nothing on that page reads like a real quotation.

---

## Verification

The demo carries its own test suite in the source repository — 241 tests across 14 files covering catalog,
layout, interaction, scene, pricing and quote domains (`pnpm test`). A change to this page's claims about
behaviour should be checked against that suite, not asserted.
