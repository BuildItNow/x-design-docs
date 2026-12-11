# assets

Two kinds of content, one directory each:

```
assets/<demo>/
├── <NN>-<slug>.jpg    Frames, named in call order so alphabetical == chronological
└── <demo>.gif         Assembled from the frames (acting demos only)

assets/models/<md5(design id)>/
├── plan.json          { id, name } — id is the directory name itself
└── <md5(meshId)>/     3d.glb + 2d.png + model.json

assets/LICENSE.md      terms for models/: evaluation only, no commercial use
```

A demo directory appears only together with the page that includes it, and every file in it must come from a
real run of the tool being documented. Model directories are copied from the converter's output unchanged —
see `.agents/AGENTS.md` for why their names and bytes must not be edited.

**The models are not free to use.** They are derived from someone else's product catalogue, so `LICENSE.md` limits
them to demonstrating and evaluating the demo and forbids any commercial use. Keep that notice next to them whenever
they are copied.
