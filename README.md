# shinobi-rx-assets

> **Part of the Game Factory ecosystem** — see the [Game Factory Handbook](https://github.com/bsommers/game-factory-handbook) ([this repo's page](https://github.com/bsommers/game-factory-handbook/blob/HEAD/handbook/02-repos/shinobi-rx-assets.md)) for how this repo fits with the others.

Shared asset library for **Mam's Club: Shinobi Rx** and **Mam's Club: Pallet Runner**.

Reusable game assets in the [game-factory](https://github.com/bsommers/game-factory) asset-library format. Browse [INDEX.md](INDEX.md) or [INDEX.json](INDEX.json).

License: [Apache-2.0](LICENSE). Library and asset descriptors use SPDX `Apache-2.0` with `licenseInfo.status: self-owned`.

## Layout

```
library.json            manifest
assets/<id>/asset.json  descriptor (character | look | …)
assets/<id>/…           plates, bible.json / look.json, preview
INDEX.json, INDEX.md    generated
tools/library/          standalone validator (Node 22+)
spec/                   shared cast/look notes + Gemini export
```

## Asset types

| Type | Purpose |
|---|---|
| `character` | Named cast with `bible.json` + reference plate |
| `look` | Reusable art style / armor / clothing / uniform packs without baking a face |

Compose looks: `look.inked-feudal-character-art` + `look.mams-club-cyber-shinobi-uniform` (or `look.shogun-samurai-armor`).

## Validate

```sh
node tools/library/validate-cli.mjs validate .
node tools/library/validate-cli.mjs index .
```

Related: [bsommers/shinobi-rx](https://github.com/bsommers/shinobi-rx), [bsommers/pallet-runner](https://github.com/bsommers/pallet-runner), [bsommers/game-factory](https://github.com/bsommers/game-factory) (`look` asset type).
