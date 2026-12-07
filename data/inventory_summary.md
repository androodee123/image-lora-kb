# Inventory summary (T2I LoRAs)

Source: read-only Hugging Face listings of every repo under `Octavian123` (22 repos; weight files seen: **25651**), matched to CivitAI by file SHA256.

Availability: **on Graydient** = file in `Octavian123/civit`, `civit2`, `civit3` or `private` (or identical sha to such a file). **HF repo only** = file only in another Octavian123 repo (flag: needs adding to Graydient).

| family | on Graydient (slugs) | on Graydient, distinct files (excl. duplicate shas) | of which verified by CivitAI hash | other HF repo only | candidates (not available) |
|---|---:|---:|---:|---:|---:|
| illustrious | 7144 | 6978 | 6671 | 14 | 5810 |
| sdxl | 595 | 592 | 591 | 0 | 1940 |
| pony | 1886 | 1848 | 1820 | 7 | 1825 |
| anima | 5620 | 5517 | 5276 | 0 | 2536 |
| krea2 | 5226 | 5152 | 4766 | 3 | 2808 |
| moss | 1292 | 1286 | 1156 | 0 | 1393 |
| **total** | **21763** | **21373** | **20280** | **24** | **16312** |

## Row reliability (all families)

| reliability | rows | meaning |
|---|---:|---|
| verified | 20653 | file hash matched on CivitAI; family/triggers from source |
| name-only | 1001 | no CivitAI hash match; family from file-name token or legacy 2026-09-09 enrichment |
| family-guess | 24 | family guessed from `-xl` suffix (no hash match); treated as Illustrious, unverified |
| epoch-only | 85 | only an intermediate training-epoch file exists (mostly Andrew's own trained LoRAs in `private`/`mcb`); concept slug unverified |
| manual-unverified | 24 | slugs from the owner's minekrea / kromoss skills; no matching HF file name, so 'on Graydient' is inferred |
| duplicate (same sha as another slug) | 390 | extra names for an identical file; ignored by recipes |

Note: `Octavian123/private` holds training-epoch files, and the matching Graydient concept slugs often differ from the file names, so 'on Graydient' is inferred for that repo.

Unclassifiable files (no family determinable): **181** (see `data/unclassified.jsonl`).

## Excluded (data/excluded.jsonl)

| reason | count |
|---|---:|
| out of scope family | 1852 |
| intermediate epoch | 1717 |
| checkpoint, not a LoRA | 123 |
| minors/forbidden identity (inventory) | 12 |
| not a plain weight file (zip/partial download) | 6 |
| candidate rejected: minor-coded term | 4 |
| zero-byte placeholder | 1 |

## Weight files per HF repo

| repo | weight files | on Graydient |
|---|---:|---|
| Octavian123/civit2 | 10526 | yes |
| Octavian123/civit | 10169 | yes |
| Octavian123/civit3 | 4170 | yes |
| Octavian123/private | 530 | yes |
| Octavian123/mcb | 116 | no |
| Octavian123/base | 96 | no |
| Octavian123/mine | 28 | no |
| Octavian123/video | 8 | no |
| Octavian123/pixai | 5 | no |
| Octavian123/roxyraye | 2 | no |
| Octavian123/bigclit | 1 | no |

Ignored non-weight files (txt/readme/etc): 1091
