# Inventory summary (T2I LoRAs)

Source: read-only Hugging Face listings of every repo under `Octavian123` (22 repos; weight files seen: **29125**), matched to CivitAI by file SHA256.

Availability: **on Graydient** = file in `Octavian123/civit`, `civit2`, `civit3` or `private` (or identical sha to such a file). **HF repo only** = file only in another Octavian123 repo (flag: needs adding to Graydient).

| family | on Graydient (slugs) | on Graydient, distinct files (excl. duplicate shas) | of which verified by CivitAI hash | other HF repo only | candidates (not available) |
|---|---:|---:|---:|---:|---:|
| illustrious | 9077 | 8859 | 8533 | 14 | 5955 |
| sdxl | 644 | 641 | 640 | 0 | 2055 |
| pony | 2219 | 2178 | 2146 | 7 | 1971 |
| anima | 6190 | 6061 | 5816 | 0 | 2676 |
| krea2 | 5458 | 5349 | 4961 | 3 | 2999 |
| moss | 1430 | 1424 | 1293 | 0 | 1567 |
| **total** | **25018** | **24512** | **23389** | **24** | **17223** |

## Row reliability (all families)

| reliability | rows | meaning |
|---|---:|---|
| verified | 23877 | file hash matched on CivitAI; family/triggers from source |
| name-only | 1026 | no CivitAI hash match; family from file-name token or legacy 2026-09-09 enrichment |
| family-guess | 29 | family guessed from `-xl` suffix (no hash match); treated as Illustrious, unverified |
| epoch-only | 86 | only an intermediate training-epoch file exists (mostly Andrew's own trained LoRAs in `private`/`mcb`); concept slug unverified |
| manual-unverified | 24 | slugs from the owner's minekrea / kromoss skills; no matching HF file name, so 'on Graydient' is inferred |
| duplicate (same sha as another slug) | 506 | extra names for an identical file; ignored by recipes |

Note: `Octavian123/private` holds training-epoch files, and the matching Graydient concept slugs often differ from the file names, so 'on Graydient' is inferred for that repo.

Unclassifiable files (no family determinable): **181** (see `data/unclassified.jsonl`).

## Excluded (data/excluded.jsonl)

| reason | count |
|---|---:|
| out of scope family | 2024 |
| intermediate epoch | 1726 |
| checkpoint, not a LoRA | 155 |
| minors/forbidden identity (inventory) | 16 |
| not a plain weight file (zip/partial download) | 6 |
| candidate rejected: minor-coded term | 4 |
| zero-byte placeholder | 1 |

## Weight files per HF repo

| repo | weight files | on Graydient |
|---|---:|---|
| Octavian123/civit2 | 10526 | yes |
| Octavian123/civit | 10169 | yes |
| Octavian123/civit3 | 7644 | yes |
| Octavian123/private | 530 | yes |
| Octavian123/mcb | 116 | no |
| Octavian123/base | 96 | no |
| Octavian123/mine | 28 | no |
| Octavian123/video | 8 | no |
| Octavian123/pixai | 5 | no |
| Octavian123/roxyraye | 2 | no |
| Octavian123/bigclit | 1 | no |

Ignored non-weight files (txt/readme/etc): 1101
