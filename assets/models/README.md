# Model artefacts

Converted 3D artifacts, one directory per design:

```
<md5(design id)>/
├── plan.json          { id, name } — id is the directory name itself
└── <md5(meshId)>/     3d.glb + 2d.png (plan-view symbol) + model.json
```

**Licence: demonstration and evaluation only — no commercial use.** See [../LICENSE.md](../LICENSE.md) for what you
may and may not do with these files, and why the terms are narrower than a normal open licence.

Directory names are md5 of ids by design; display names live only in `plan.json` / `model.json`. The bytes come from
the converter unchanged — edit the converter or its input, not these files.
