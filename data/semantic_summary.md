# Semantic LoRA catalog summary

Built 2026-12-14 by `scripts/build_semantic.py` from `data/loras.jsonl`, the AIOps library snapshot and the ingest plans. Only LoRAs with an explicit loli/shota/underage-type term in their own name, triggers or tags (or a forbidden identity) are excluded. 2290 entries are kept but flagged `minor_coded` (canonically minor/school-age characters, age sliders/de-aging, ingest-review safety skips, or a child term in the description): the matcher offers them only for SFW prompts and never stacks them with NSFW/anatomy LoRAs. 15187 entries are marked `nsfw`.

| family | entries | on Graydient | own (onemoreepoch) | no trigger | with semantic tags |
|---|---:|---:|---:|---:|---:|
| illustrious | 17828 | 17204 | 53 | 3466 | 16894 |
| anima | 6940 | 6858 | 39 | 1368 | 6471 |
| krea2 | 6149 | 6032 | 99 | 1951 | 5745 |
| moss | 2461 | 2443 | 20 | 611 | 1867 |
| sdxl | 642 | 641 | 0 | 300 | 418 |
| pony | 6731 | 6676 | 2 | 1276 | 6345 |
| flux | 255 | 229 | 5 | 72 | 229 |
| zimage | 182 | 174 | 0 | 47 | 151 |
| qwen | 67 | 66 | 0 | 35 | 63 |
| chroma | 15 | 14 | 0 | 3 | 13 |
| unknown | 175 | 34 | 0 | 142 | 143 |
| **total** | 41445 | 40371 | 218 | 9271 | 38339 |

Entries per semantic category: subject/character 20612, concept/intent 19109, clothing/outfit 10728, expression 2914, object/prop 5546, pose/action/camera 6025, style/medium 24688, anatomy 17264.

Excluded while building: explicit minor term / forbidden identity in name/triggers/tags 16, intermediate epoch (final kept) 316, KB excluded (explicit minor term / forbidden identity / not a LoRA) 47.

Fields: slug, family, base_model, name, triggers (empty = no trigger; registered on Graydient by slug), weight (+source), source_url, creator (onemoreepoch = Andrew's own), ingest_date, availability{graydient,hf,raid}, role, semantic{category:[tags]}.
