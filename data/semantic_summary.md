# Semantic LoRA catalog summary

Built 2026-11-23 by `scripts/build_semantic.py` from `data/loras.jsonl`, the AIOps library snapshot and the ingest plans. Only LoRAs with an explicit loli/shota/underage-type term in their own name, triggers or tags (or a forbidden identity) are excluded. 1623 entries are kept but flagged `minor_coded` (canonically minor/school-age characters, age sliders/de-aging, ingest-review safety skips, or a child term in the description): the matcher offers them only for SFW prompts and never stacks them with NSFW/anatomy LoRAs. 11655 entries are marked `nsfw`.

| family | entries | on Graydient | own (onemoreepoch) | no trigger | with semantic tags |
|---|---:|---:|---:|---:|---:|
| illustrious | 14535 | 13962 | 53 | 2986 | 13735 |
| anima | 5679 | 5609 | 39 | 1151 | 5276 |
| krea2 | 5387 | 5270 | 99 | 1694 | 5037 |
| moss | 1996 | 1978 | 20 | 470 | 1424 |
| sdxl | 503 | 502 | 0 | 264 | 293 |
| pony | 5752 | 5699 | 2 | 1065 | 5547 |
| flux | 255 | 229 | 5 | 72 | 229 |
| zimage | 182 | 174 | 0 | 47 | 151 |
| qwen | 67 | 66 | 0 | 35 | 63 |
| chroma | 15 | 14 | 0 | 3 | 13 |
| unknown | 128 | 34 | 0 | 95 | 99 |
| **total** | 34499 | 33537 | 218 | 7882 | 31867 |

Entries per semantic category: subject/character 17017, concept/intent 15009, clothing/outfit 8399, expression 2048, object/prop 4155, pose/action/camera 4339, style/medium 21583, anatomy 13097.

Excluded while building: explicit minor term / forbidden identity in name/triggers/tags 16, intermediate epoch (final kept) 317, KB excluded (explicit minor term / forbidden identity / not a LoRA) 45.

Fields: slug, family, base_model, name, triggers (empty = no trigger; registered on Graydient by slug), weight (+source), source_url, creator (onemoreepoch = Andrew's own), ingest_date, availability{graydient,hf,raid}, role, semantic{category:[tags]}.
