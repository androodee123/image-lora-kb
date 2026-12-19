# Inventory summary (T2I LoRAs)

Source: read-only Hugging Face listings of every repo under `Octavian123` (22 repos; weight files seen: **31947**), matched to CivitAI by file SHA256.

Availability: **on Graydient** = file in `Octavian123/civit`, `civit2`, `civit3`, `civit4` or `private` (or identical sha to such a file). **HF repo only** = file only in another Octavian123 repo (flag: needs adding to Graydient).

| family | on Graydient (slugs) | on Graydient, distinct files (excl. duplicate shas) | of which verified by CivitAI hash | other HF repo only | candidates (not available) |
|---|---:|---:|---:|---:|---:|
| illustrious | 10767 | 10499 | 8533 | 14 | 5777 |
| sdxl | 645 | 641 | 640 | 0 | 2050 |
| pony | 2420 | 2376 | 2146 | 7 | 1966 |
| anima | 6541 | 6402 | 5816 | 0 | 2637 |
| krea2 | 5617 | 5502 | 4961 | 3 | 2965 |
| moss | 1520 | 1514 | 1293 | 0 | 1553 |
| **total** | **27510** | **26934** | **23389** | **24** | **16948** |

## Row reliability (all families)

| reliability | rows | meaning |
|---|---:|---|
| verified | 23936 | file hash matched on CivitAI; family/triggers from source |
| name-only | 3411 | no CivitAI hash match; family from file-name token or legacy 2026-09-09 enrichment |
| family-guess | 77 | family guessed from `-xl` suffix (no hash match); treated as Illustrious, unverified |
| epoch-only | 86 | only an intermediate training-epoch file exists (mostly Andrew's own trained LoRAs in `private`/`mcb`); concept slug unverified |
| manual-unverified | 24 | slugs from the owner's minekrea / kromoss skills; no matching HF file name, so 'on Graydient' is inferred |
| duplicate (same sha as another slug) | 576 | extra names for an identical file; ignored by recipes |

Note: `Octavian123/private` holds training-epoch files, and the matching Graydient concept slugs often differ from the file names, so 'on Graydient' is inferred for that repo.

Unclassifiable files (no family determinable): **229** (see `data/unclassified.jsonl`).

## Excluded (data/excluded.jsonl)

| reason | count |
|---|---:|
| out of scope family | 2090 |
| intermediate epoch | 1934 |
| checkpoint, not a LoRA | 155 |
| minors/forbidden identity (inventory) | 23 |
| not a plain weight file (zip/partial download) | 6 |
| candidate rejected: minor-coded term | 4 |
| zero-byte placeholder | 1 |

## Weight files per HF repo

| repo | weight files | on Graydient |
|---|---:|---|
| Octavian123/civit2 | 10526 | yes |
| Octavian123/civit | 10169 | yes |
| Octavian123/civit3 | 9985 | yes |
| Octavian123/private | 530 | yes |
| Octavian123/civit4 | 481 | yes |
| Octavian123/mcb | 116 | no |
| Octavian123/base | 96 | no |
| Octavian123/mine | 28 | no |
| Octavian123/video | 8 | no |
| Octavian123/pixai | 5 | no |
| Octavian123/roxyraye | 2 | no |
| Octavian123/bigclit | 1 | no |

Ignored non-weight files (txt/readme/etc): 1325
